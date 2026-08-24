# pdf-seal Wiki

A browser-based PDF editor for preparing documents with signature form fields. Users upload a PDF, place and customize signature fields, and download or share the modified document. **pdf-seal does not cryptographically sign PDFs** — it inserts interactive AcroForm signature fields that downstream signing tools (Adobe Acrobat, DocuSign-style viewers, etc.) recognize and can later fill in with a real signature.

- Live app: https://pdf-seal-production.up.railway.app
- License: MIT
- Author: Lukas Caniga

---

## Table of contents

1. [Feature overview](#feature-overview)
2. [Tech stack](#tech-stack)
3. [Project layout](#project-layout)
4. [Architecture](#architecture)
5. [Server (`server.ts`)](#server-serverts)
6. [PdfSignatureTool](#pdfsignaturetool-libpdfsignaturetoolts)
7. [PdfRevisionTool](#pdfrevisiontool-libpdfrevisiontoolts)
8. [Frontend](#frontend-publicindexhtml--publicstylescss)
9. [Sharing (WebSocket + WebRTC)](#sharing-websocket--webrtc)
10. [Revision diffing model](#revision-diffing-model)
11. [Security conventions](#security-conventions)
12. [REST API reference](#rest-api-reference)
13. [Development](#development)
14. [Known limitations](#known-limitations)

---

## Feature overview

- Upload and preview a PDF entirely client-side (rendered with a self-hosted pdf.js build).
- Place, drag-move, resize, and remove signature form fields directly on the page.
- Edit field properties: name, required flag, read-only flag, position/size.
- Edit standard PDF metadata (title, author, subject, keywords, creator, producer, dates) plus inspect raw Info-dictionary entries, XMP metadata, embedded attachments, and the full raw PDF object graph.
- Download the modified PDF, or copy/paste the document as Base64.
- Share a document peer-to-peer with another user via a WebRTC data channel, encrypted client-side (AES-GCM) before it ever leaves the browser.
- Compare two revisions ("incremental updates") of a PDF at the raw PDF-object level: added/removed/modified signature fields, AcroForm changes, metadata changes, content-stream text/drawing diffs, and signature/integrity checks.

## Tech stack

| Layer | Technology |
|---|---|
| Server | Node.js, Express 5 |
| Uploads | Multer (disk storage, size-capped) |
| PDF manipulation | [pdf-lib](https://github.com/Hopding/pdf-lib) |
| Realtime signaling | `ws` (WebSocket) |
| Rate limiting | `express-rate-limit` |
| Language / build | TypeScript, compiled via `tsc`; `tsx` for zero-build dev runs |
| Frontend | Single-page HTML/CSS/vanilla JS, no framework, no bundler |
| PDF rendering | pdf.js, self-hosted under `public/vendor/pdfjs/` (never loaded from a CDN) |
| P2P transfer | Native browser WebRTC (`RTCPeerConnection` + data channel) with client-side AES-GCM encryption |

There is **no test suite or linter** configured. Correctness is verified with `npm run build` (TypeScript type-checking) plus manual testing against `http://localhost:3000`.

## Project layout

```
server.ts                 Express app: routes, uploads, rate limiting, WS signaling
lib/
  PdfSignatureTool.ts      Wraps pdf-lib: AcroForm signature fields + document metadata
  PdfRevisionTool.ts       Revision boundary detection + raw-object-level diffing
public/
  index.html               Single-page UI (viewer + control panel), inline <script>
  styles.css                All styling
  vendor/pdfjs/             Self-hosted pdf.js build
  assets/                   Icons / static assets
uploads/                   Multer's temp upload directory (created at runtime, gitignored)
dist/                      Compiled output of `npm run build` (gitignored)
.github/workflows/codeql.yml   CodeQL security scanning
```

## Architecture

pdf-seal is deliberately **stateless on the server** for document content: every request that mutates or inspects a PDF re-uploads the file (multipart form data), the server processes it in a temp file under `uploads/`, streams the result back, and deletes the temp files afterward. Nothing about a document persists between requests except:

- **Share sessions** — held only in server memory, expire after 15 minutes (see [Sharing](#sharing-websocket--webrtc)).
- **Revision snapshot chains** — optionally embedded *inside* the PDF itself (a custom Info-dictionary key), so a document's own edit history travels with the file rather than living in a database.

```
Browser (public/index.html)
   │  multipart/form-data (pdfDocument + params)
   ▼
Express routes (server.ts)  ──uploadLimiter──▶  Multer disk storage (uploads/)
   │
   ▼
PdfSignatureTool.open()  ──pdf-lib──▶  parse / mutate AcroForm fields + metadata
   │
   ▼
tool.save() → modified_<timestamp>.pdf → res.download() → cleanup both temp files
```

For revision diffing, `PdfRevisionTool` re-parses byte slices of the uploaded PDF (or of an embedded snapshot chain) independently through `PdfSignatureTool.fromBytes()` and diffs the resulting object graphs — see [Revision diffing model](#revision-diffing-model).

## Server (`server.ts`)

Express app responsible for:

- **Static hosting** of `public/` (the entire frontend).
- **REST endpoints** for every PDF operation (info, add/edit/remove field, revisions, revision diff, revision snapshot download).
- **WebSocket signaling** (`/signal` upgrade path) plus binary relay for the Share feature.
- **Global rate limiting**: `generalLimiter` (300 req / 15 min) applied to every route, `uploadLimiter` (60 req / 15 min) applied additionally to every route that parses/rewrites a PDF.
- **Proxy trust**: `app.set("trust proxy", 1)` — trusts exactly one hop (Railway's single reverse proxy), which is what lets `express-rate-limit` key on the real client IP without also letting a client spoof `X-Forwarded-For` to dodge rate limiting.

### Filesystem safety

Every path that is ultimately request-derived (Multer's `file.path`, a generated `modified_*.pdf` output path) is passed through `resolveUploadPath()` before any `fs.*` call:

```ts
function resolveUploadPath(candidatePath: string): string {
  const safeName = path.basename(candidatePath);
  if (!safeName || safeName === "." || safeName === "..") {
    throw new Error("Refusing to operate on an invalid file path.");
  }
  return path.join(UPLOADS_DIR, safeName);
}
```

`path.basename()` structurally cannot contain `/`, `\`, or a `..` traversal segment, so the rejoined path can never escape `UPLOADS_DIR`. `PdfSignatureTool.open()`/`.save()` re-implement the identical check (`baseDir` + `path.basename()`) since they're a second entry point onto the filesystem. **Any new route that touches `fs.*` with a request-derived path must inline this same check next to the call site.**

### Upload handling

- `multer({ dest: "uploads/", limits: { fileSize: 25 * 1024 * 1024 } })` — 25 MB cap, since `PdfSignatureTool.open()` reads the whole file into memory.
- `cleanupFiles(...)` best-effort deletes every temp file a request touched (upload + generated output), in a `finally` block or the `res.download()` callback, and never throws (cleanup errors must not mask the real error).
- Multer errors (e.g. `LIMIT_FILE_SIZE`) are caught by a dedicated error-handling middleware and turned into a `413`/`400` JSON response.

### Revision snapshot persistence

`persistRevisionSnapshot()` maintains an optional chain of base64-encoded PDF snapshots embedded directly in the document's Info dictionary (key `PdfSealRevisionChainV1`, managed by `PdfSignatureTool.getRevisionSnapshotChain()` / `setRevisionSnapshotChain()`). Every field-mutating route (`add-signature`, `edit-field`, `remove-field`) appends the pre- and post-edit bytes to this chain so the revision panel can diff *pdf-seal's own* edit history, not just whatever incremental-update structure the PDF happened to already have. If no chain exists yet, it's seeded from the file's own native incremental-update revisions.

## PdfSignatureTool (`lib/PdfSignatureTool.ts`)

A wrapper around pdf-lib providing the two capabilities pdf-lib doesn't give out of the box:

1. Creating empty (unsigned) `/Sig` form fields, with a `required` flag.
2. Reading/writing every piece of metadata relevant to those fields — document Info dictionary, XMP packet, per-field properties, attachments, the full raw PDF object graph.

### Key design note: merged Field+Widget structure

Signature fields created by `addSignatureField()` are a **single merged dictionary** that is simultaneously the AcroForm field (`/FT`, `/T`, `/Ff`) *and* the page annotation (`/Subtype /Widget`, `/Rect`, `/P`) — matching how most third-party signing tools produce single-widget signature fields. pdf-lib's own built-in helpers (`createTextField`, `PDFAcroSignature`, etc.) always build a **split** structure (parent field dict + separate child widget dict via `/Kids`), so those helpers are only used here for *reading* fields (where pdf-lib transparently handles both shapes) — never for construction.

### Public API surface

| Method | Purpose |
|---|---|
| `static open(filePath, {baseDir})` | Load a PDF from disk, path-sandboxed to `baseDir`. |
| `static fromBytes(bytes)` | Load a PDF from an in-memory buffer (no filesystem). |
| `static create()` | Start a brand-new empty PDF. |
| `addSignatureField(pageIndex, name, opts)` | Add a merged Field+Widget `/Sig` annotation; sets AcroForm `/SigFlags` bit 1. |
| `listFields()` | List every AcroForm field with type/required/readOnly/page/rect/raw dict entries. |
| `getSignatureInfo()` | Inspect fields that have actually been signed (populated `/V`): signer, reason, time, ByteRange, etc. |
| `getFieldRaw(name)` | Raw dictionary entries for one field. |
| `renameField`, `setFieldRequired`, `setFieldReadOnly`, `setFieldTooltip`, `setFieldRect`, `setFieldPage`, `removeField` | Field mutation helpers. `removeField` re-implements what pdf-lib's own `form.removeField()` does, minus its assumption that every widget has a normal appearance stream (which breaks on the unsigned fields this tool creates). |
| `getMetadata()` / `setMetadata()` | Standard Info dictionary fields (title, author, subject, keywords, creator, producer, dates, page count). |
| `getRawInfoDict()` | Every raw Info-dictionary entry, including custom/non-standard keys. |
| `getRevisionSnapshotChain()` / `setRevisionSnapshotChain()` / `addRevisionSnapshot()` | Read/write the embedded base64 revision-chain custom Info key. |
| `setCustomInfoEntry(key, value)` | Write an arbitrary key into the Info dictionary. |
| `getXmpMetadata()` | Parse the document's embedded XMP packet (regex-based, namespace-prefix-agnostic field extraction). |
| `getMetadataOverview(opts)` | Human-facing summary panel: doc info, feature flags (encrypted, PDF/A, linearized, XFA, AcroForm, JS, attachments, XMP), per-page size/orientation, attachments, XMP, document IDs. |
| `getFullRawDump()` | Walk **every** indirect object in the file plus the trailer, returned as plain JSON keyed by `"<num> <gen> R"`. This is the substrate `PdfRevisionTool` diffs against. |
| `getStreamText(ref)` | Decode a stream object's post-filter bytes (e.g. a page's FlateDecode-compressed content stream) as latin1 text — lets the revision diff compare actual content operators, not compressed byte counts. |
| `getDocumentInfoSummary(opts)` | Convenience bundle: metadata + rawInfo + fields + rawObjects + overview, meant to be spread directly into an API response. |
| `toBytes()` / `save(outputPath, {baseDir})` | Serialize; `save()` is path-sandboxed identically to `open()`. |

### Robustness notes

- `_recoverMissingCatalog()` — a byte slice of an early incremental-update revision can legitimately lack a `/Root` catalog (it's only (re)written in a later revision). Rather than let every catalog-touching call crash, this synthesizes/repairs a catalog pointing at whatever page tree can be found (or an empty one as a last resort), so partial snapshots stay inspectable.
- Loading a password-protected/encrypted PDF is turned into a clear user-facing error message instead of pdf-lib's raw exception.

## PdfRevisionTool (`lib/PdfRevisionTool.ts`)

Powers the revision history / diff panel. PDFs that have been incrementally updated (the normal way a PDF gains a signature, form-fill, or annotation after its first save) carry their own revision history inside the file: every incremental update *appends* new objects plus a fresh xref + `startxref <offset> %%EOF` trailer, without touching earlier bytes — so truncating the file right after any `%%EOF` yields a complete, independently valid PDF as it existed at that point.

### Two sources of revision history

1. **Embedded snapshot chain** (preferred when present) — the base64 chain pdf-seal itself writes via `persistRevisionSnapshot()` (see server.ts), read back with `readEmbeddedSnapshots()`. This captures pdf-seal's own edit history precisely.
2. **Native incremental-update boundaries** — found by `findRevisionBoundaries()`, which scans the raw bytes (decoded as latin1 for byte-offset-safe matching) for the `startxref <n> %%EOF` pattern. Used as a fallback for PDFs with no embedded chain (e.g. ones signed by other tools, or freshly uploaded ones that haven't been edited yet). A PDF saved only once has exactly one revision: the whole file.

### Public API

```ts
export default {
  listRevisions(bytes),               // summarize every revision (metadata, fields, signatures, byte size)
  diffRevisions(bytes, fromIndex, toIndex), // full diff between two revision indices
  findRevisionBoundaries(bytes),      // raw boundary scan (also used by server.ts for the info panel)
  getRevisionBytes(bytes, revisionIndex), // byte slice for one revision (used by the snapshot download route)
};
```

### Diff output shape (`diffRevisions` / `diffSnapshotBytes`)

```
{
  byteLengthDelta, pageCountDelta,
  metadataChanges: [{key, before, after}],
  fieldChanges: { added, removed, modified: [{name, changes}] },
  signatureChanges: { added, removed },
  objectChanges: {
    added, removed, modified,          // sorted "<num> <gen> R" keys
    addedDetails, modifiedDetails, removedDetails,  // RawObjectPreview[]
    truncated, categories, integrityIssues,
  },
  checklist: { pagesUnchanged, textUnchanged, imagesUnchanged,
               signatureFieldsUnchanged, acroFormUnchanged,
               metadataUnchanged, signatureUnchanged, ...counts },
  integrity: { ok, issues },
}
```

### Raw object diffing (`diffRawObjects` / `describeRawObject`)

Compares the two revisions' `getFullRawDump()` outputs key-by-key (JSON-stringify equality) to bucket every object into added/removed/modified, capped at 500 entries per bucket (`MAX_OBJECT_DIFF_ENTRIES`) to keep response size bounded. Each changed object is then enriched into a `RawObjectPreview`:

- **Categorization** (`classifyObjectKey`) — Page / AcroForm / Page Content / Image / Signature / Form Field / XMP Metadata / Font / Object — used both for the checklist counts and for filtering the UI.
- **Visual location** (`rects`) — where on the page this change is, so the UI can draw a highlight box instead of a whole-page pixel diff:
  - explicit `/Rect` on the object itself,
  - or, for a `Page` object, the rect of a newly attached annotation (**excluding** annotations already independently tracked elsewhere in the same diff — this is the fix for the duplicate-rectangle bug described in [AGENTS.md](AGENTS.md)),
  - or, for a content stream, rects extracted from newly added/removed drawing operators (`re` rectangles, `m…l…S` lines, `Tf…Td(...)Tj` text placements) via regex over the diffed operator text.
- **Dictionary-level before/after** (`buildDictionaryChanges`) — per-key diff (`added`/`removed`/`changed`), capped at 12 entries, formatted PDF-syntax-flavored (e.g. `/Type /Sig`, binary values summarized as `<binary, N bytes>`).
- **Content-stream diff** (`computeStreamDiff` / `diffTextUnits`) — decodes both revisions' stream bytes via `getStreamText()` and runs a classic LCS diff over line/token units (bounded at 2000 units — `MAX_STREAM_DIFF_UNITS` — beyond which it's reported as changed without a line-level breakdown), so unchanged content is never re-reported just because compression shifted `/Length`.
- **Classification tags** (`classifyChanges`) — `structural` (only `/Length` moved), `dictionary`, `content-stream`, `visual-content`, `signing` (touches ByteRange/Contents/Filter/SubFilter or a Sig/DSS/VRI/DocTimeStamp object).
- **Human name** (`humanObjectName`) — e.g. "Page 1 Content Stream", "Signature Dictionary", "Widget Annotation (Signature1)", "Document Security Store (DSS)".

### Integrity checks

- `findDanglingReferences()` — for every added/modified object, verifies every indirect ref it points to actually resolves within the same revision's object table (a dangling ref means the revision, taken standalone, is malformed).
- `checkSignatureByteRangeCoverage()` — for a newly-applied signature, verifies its `/ByteRange` actually covers the whole revision (no gap after it), i.e. the signature attests to everything in that snapshot.

## Frontend (`public/index.html` + `public/styles.css`)

A single, large monolithic HTML/CSS/inline-JS page — no build step, no framework, no bundler. Loads pdf.js from `public/vendor/pdfjs/pdf.min.js` (self-hosted per the no-CDN rule).

### Layout

- **Topbar** — upload (from computer or paste-Base64 modal), settings, share, download (PDF or copy-as-Base64) dropdown, section nav (Metadata / Signatures / Revisions / Certificates *[coming soon]*).
- **Viewer panel** (left) — canvas-rendered PDF page via pdf.js, an absolutely-positioned overlay layer for signature field boxes, page navigation, zoom, pan tool, and a "comparing revisions" banner when in diff mode.
- **Section panels** (right), switched via the section-nav:
  - **Signatures** — list of fields on the document, an "Edit Selected Field" form (name, x/y, width/height, required) with raw dict details, and "Place on Document" to start placing a new field.
  - **Metadata** — title/author/etc. editor plus the read-only overview (feature flags, per-page info, attachments, XMP, document IDs, raw object dump).
  - **Revisions** — revision list with the diff UI described above.
- **Modals** — Base64 upload/paste, Settings (toggle auto-revision-snapshotting, toggle showing raw data), Save As, Raw XMP viewer.

### Client-side responsibilities

- Rendering pages and drawing/dragging/resizing field overlays purely with pdf.js + DOM, translating between on-screen pixels and PDF point-space rects.
- Building the `multipart/form-data` requests to each `/api/*` endpoint and rendering the JSON responses (field lists, metadata overview, revision diffs).
- Driving the Share flow's WebRTC side (see below) and the AES-GCM encrypt/decrypt of the transferred PDF.

## Sharing (WebSocket + WebRTC)

Share sessions exist **only in server memory** and expire after **15 minutes** (`SHARE_SESSION_TTL_MS`), swept by a `setInterval` every 60s.

### Flow

1. Client opens a document, clicks **Share** → server (implicitly, via the client generating a session id matching `SESSION_ID_PATTERN`, `/^[a-zA-Z0-9_-]{8,32}$/`) creates a `/share/:sessionId` link.
2. Both the sender and any receiver open a WebSocket to `/signal` and send a `join` message with `{sessionId, role}`.
3. Sender encrypts the PDF client-side (AES-GCM) and streams it to the server in binary WebSocket frames alongside a `file-meta` JSON message (name, size, encryptedSize, sha256, iv, fields). The server buffers it in memory (capped by `SHARE_MAX_SESSIONS_MEMORY_BYTES` = 200 MB across all sessions) purely as a relay buffer — it never decrypts it.
4. `signal` messages (SDP offers/answers, ICE candidates) are relayed sender↔receiver by session id so the two browsers can establish a **direct WebRTC data channel**.
5. If the WebRTC connection succeeds, the PDF transfers peer-to-peer. If it fails/times out, the receiver falls back to `download` messages, and the server relays the buffered encrypted bytes over the WebSocket itself (`sendRelayFile()`), in 64 KB chunks (`SHARE_CHUNK_BYTES`) with backpressure (`waitForSocketCapacity`, capped at 512 KB buffered — `WS_HIGH_WATER_MARK`) and resume-from-offset support.
6. The receiver verifies the fully-received bytes against the sender-provided SHA-256 before decrypting and opening the file.

### Notable server-side details

- `relaySendGeneration` — a per-socket "generation" counter guards against two concurrent `sendRelayFile()` calls for the same receiver socket (e.g. a fallback timer racing a WebRTC-failure handler) interleaving chunks on the wire; only the newest call is allowed to actually finish the stream.
- `GET /api/share-config` returns the ICE server list (STUN by default — `stun:stun.l.google.com:19302` — configurable via `WEBRTC_STUN_URLS`; optional TURN via `WEBRTC_TURN_URLS`/`WEBRTC_TURN_USERNAME`/`WEBRTC_TURN_CREDENTIAL`) and the session TTL, so the client knows how to set up its `RTCPeerConnection`.
- A receiver reconnecting with the same `receiverId` closes out the stale prior socket for that id.
- On sender disconnect before upload completes, connected receivers are notified (`sender-left`); on session expiry, every connected peer is notified (`expired`) and closed.

## Revision diffing model

See [PdfRevisionTool](#pdfrevisiontool-libpdfrevisiontoolts) above for the implementation. At a glance, the panel answers seven at-a-glance questions per revision-to-revision comparison (the `checklist` object): did pages / text / images change, and what happened to signature fields, the AcroForm, document metadata, and the cryptographic signature itself — each backed by category counts derived from the raw object diff, not by re-parsing the PDF a second time per question.

## Security conventions

These are load-bearing conventions from [CLAUDE.md](CLAUDE.md) / [AGENTS.md](AGENTS.md) — follow them for any new code touching these areas:

- **Filesystem safety** — any request-derived path must be reduced to a bare filename via `path.basename()` and rejoined onto the fixed `UPLOADS_DIR` before touching `fs.*`. Inline the check next to the fs call itself (see `resolveUploadPath()` in `server.ts` and the identical pattern in `PdfSignatureTool.open()`/`.save()`).
- **Rate limiting** — every new HTTP route needs `generalLimiter` (applied globally already), plus `uploadLimiter` if it accepts a file upload.
- **No CDN scripts** — self-host third-party libraries under `public/vendor/`; pdf.js already lives there.
- **Proxy trust** — `app.set("trust proxy", 1)` is intentional for Railway's single-hop proxy; changing it (e.g. to `true`) would let clients spoof `X-Forwarded-For` to dodge rate limiting.
- CodeQL runs in CI (`.github/workflows/codeql.yml`) for automated security scanning.

## REST API reference

All PDF-mutating/inspecting endpoints accept the file as multipart field `pdfDocument` and are covered by both `generalLimiter` and `uploadLimiter`.

| Method & Path | Purpose | Key body/params |
|---|---|---|
| `GET /api/version` | App name + version from `package.json`. | — |
| `GET /share/:sessionId` | Serves the SPA for a share link (validates session id shape only). | — |
| `GET /api/share-config` | ICE server config + share session TTL for WebRTC setup. | — |
| `POST /api/info` | Full document info summary (metadata, fields, raw dump, overview, incremental-update count). | `pdfDocument` |
| `POST /api/add-signature` | Add a new signature field; returns the modified PDF as a download. | `pdfDocument`, `page`, `name`, `x`, `y`, `width`, `height`, `required`, `addRevision` |
| `POST /api/edit-field` | Rename / reposition / resize / toggle-required an existing field. | `pdfDocument`, `originalName`, `name`, `x`, `y`, `width`, `height`, `required` |
| `POST /api/remove-field` | Remove a field. | `pdfDocument`, `name` |
| `POST /api/revisions` | List every detected revision with summary data. | `pdfDocument` |
| `POST /api/revisions/diff` | Full diff between two revision indices. | `pdfDocument`, `from`, `to` |
| `POST /api/revisions/snapshot` | Download the raw byte slice for one revision (inline `application/pdf`). | `pdfDocument`, `revision` |
| `WS /signal` | WebSocket upgrade for share signaling + binary relay (see [Sharing](#sharing-websocket--webrtc)). | JSON control messages + raw binary chunks |

Every mutating endpoint responds with the modified PDF via `res.download(...)` and cleans up both the uploaded and generated temp files afterward, success or failure.

## Development

```bash
npm install     # Install dependencies
npm run dev     # Run locally via tsx (no build step)
npm run build   # Compile TypeScript to dist/ (tsc)
npm start       # Run the compiled server (node dist/server.js)
```

Then open `http://localhost:3000`.

No test suite or linter is configured — verify changes with `npm run build` (type-checking) and manual testing; add focused tests only for critical logic if truly needed.

### Where to start for common changes

| Task | Start here |
|---|---|
| PDF field operations (add/edit/remove/read fields) | `lib/PdfSignatureTool.ts` |
| Revision/diff logic | `lib/PdfRevisionTool.ts` — verify the revision panel renders correctly after any change |
| New HTTP route | `server.ts` — remember rate limiting + filesystem safety |
| Upload/cleanup behavior | `server.ts` — `cleanupFiles()` / `resolveUploadPath()` |
| UI changes | `public/index.html` **and** `public/styles.css` together |
| Share/WebRTC behavior | Server-side signaling in `server.ts`; keep in sync with the browser-side flow in `public/index.html` |

## Known limitations

- Not a digital-signature tool — it prepares documents for signing, it does not perform the cryptographic signing ceremony.
- No persistent storage/database — uploaded files exist only for the duration of a request (or, for shares, up to 15 minutes in memory).
- No automated test suite.
- Share transfer relay is capped by `SHARE_MAX_SESSIONS_MEMORY_BYTES` (200 MB total in-memory across all active sessions) and `MAX_SHARE_BYTES`/`MAX_UPLOAD_BYTES` (25 MB per file).
- Object-level revision diffs are capped at 500 entries per added/removed/modified bucket, and content-stream diffs at 2000 diffable units, to bound response size on very large/heavily-revised PDFs.
