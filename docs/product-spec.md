# Product Specification: Annotation Studio (working name)

| Field | Value |
|---|---|
| Document | Product specification (what and why) |
| Status | Draft v0.1, for review |
| Scope | Minimum Viable Product (MVP), plus a post-MVP outline |
| Location in repo | `docs/product-spec.md` |
| Consumers | Human product owners, and AI agents working in orchestrated agentic programming (OAP) cycles |

---

## 0. How to use this document

- This document says **what** the product does and **why**. Architecture and technology choices are in §8–§9. They are binding for the MVP, and any change to them must be recorded in an ADR (`docs/adr/NNNN-title.md`).
- Every requirement has a **stable ID** (`FR-…` functional, `NFR-…` non-functional). Tasks, branches, PRs, and tests must name the IDs they implement, for example `test("FR-DRAW-03: polygon closes on Enter")`. IDs are never reused. When a requirement is removed, its ID stays reserved and is marked **Withdrawn**.
- Priority tags:
  - **[M]** MVP Must: the MVP is not done without it.
  - **[S]** MVP Should: planned for the MVP, and may slip if time runs out.
  - **[L]** Later: after the MVP. Listed so the architecture does not rule it out.
- The words *must*, *should*, and *may* follow RFC 2119.
- Changes to this document are made by pull request. Agents must not change requirement text as a side effect of an implementation task.
- **How agents work** (invariants, forbidden actions, workflow, testing, reporting) is in the project constitution, `AGENTS.md`, which `CLAUDE.md` imports. If this spec and the constitution conflict, agents stop and report the conflict.
- Implementation status for each requirement ID is tracked in `docs/requirements-status.md`. The order of work orders and the audit plan are in `docs/pr-sequence.md`.

---

## 1. Product summary

Annotation Studio is a **browser-based, professional image annotation tool for computer vision projects**. Domain experts use it to draw, name, label, and organize regions on images, and the results are used as training and evaluation data for computer vision models.

It works like a **focused vector drawing tool**. The image is the background. Users draw shapes on top of it (rectangles, polygons, circles, and so on), then name, label, overlay, and arrange them into nested groups. Everything is built around **annotation throughput and accuracy**, not illustration.

It runs on **our own server**. A web server serves the front end, and a backend API stores images and annotations in a database. The backend **can be updated without disrupting users** who are in the middle of annotating.

The **MVP focuses on the front end**: a complete, ergonomic annotation workspace. The backend is the **minimum** needed to store images and annotations reliably and to support updates without downtime.

---

## 2. Users and context

### 2.1 Primary user: the domain-expert annotator
- An expert in the subject of the images, for example medicine, industrial inspection, agriculture, or remote sensing. **Not** necessarily technical.
- Spends long sessions (hours) annotating many images. Small frictions add up to large costs.
- Values precision (exact edges, vertex-level editing), speed (keyboard-driven, few clicks), and confidence that **work is never lost**.
- Uses a desktop or laptop with a mouse and keyboard, sometimes a pen tablet.

### 2.2 Secondary user: the project lead / ML engineer [M, minimal]
- Sets up a project and its label set (taxonomy), uploads images, tracks progress, and exports annotations for training.

### 2.3 Context of use
- Internal network or a VPN to our server. A modern desktop browser. No installation on the client.
- Several annotators at once, each working on **different images** (see FR-PERS-07 for the single-editor rule).

---

## 3. Goals and non-goals

### 3.1 MVP goals
1. A domain expert can open an image (upload it, or pick it from the server), annotate it fully with the shape palette, name and label every region, organize regions into nested groups, and have the work saved to the server automatically.
2. The workspace is **fast and ergonomic**. It is driven by the keyboard, with mouse precision, and meets the performance budgets in §6.1.
3. **No work is lost**: not on a browser crash, a network drop, or a backend redeploy.
4. The backend can be **redeployed with no visible disruption** to people who are annotating.
5. Annotations can be **exported** in a documented native format, and in COCO [S].

### 3.2 MVP non-goals (explicitly out of scope)
- User accounts, roles, permissions, and SSO. The MVP relies on network-level access control (see §6.6).
- Two people editing the same image at the same moment.
- Review and approval workflows, consensus, and inter-annotator agreement.
- Model-assisted or automatic pre-annotation.
- Pixel masks and brush tools, rotated boxes, keypoint skeletons, video, 3D, and multi-frame data.
- Gigapixel and tiled-pyramid images, DICOM, 16-bit, and multispectral images.
- Mobile and touch devices.
- Horizontal scaling and load balancing across multiple hosts.

All of these are kept possible by the architecture. See §12.

---

## 4. Core concepts (glossary)

| Term | Definition |
|---|---|
| **Project** | A container for images and one **label taxonomy**. |
| **Image** | A raster image stored by the backend, with known pixel width and height. Identified by an ID and its content hash (SHA-256). |
| **Annotation document** | The complete set of annotations for one image. It has a **revision** number that increases by one on every successful save. |
| **Node** | An item in the annotation document's tree. Either a **Shape** or a **Group**. |
| **Shape** (region) | A geometric annotation: rectangle, polygon, polyline, circle, ellipse, or point. Has an ID, an optional **name**, an optional **label**, **attributes**, and a **note**. |
| **Group** | A node that contains an ordered list of child nodes (shapes or groups). Has a name, an optional label, attributes, and a note. Groups can be nested. |
| **Label class** | A category from the project taxonomy, for example `Vehicle › Car`. Has a name, a color, an optional hotkey, and an optional parent (so classes can form a hierarchy). |
| **Attribute** | A key/value pair on a node, for example `occluded: true`. Can be free-form, or typed by the label class [S]. |
| **Z-order** | Drawing order. It is the depth-first order of the tree: later siblings are drawn on top. |
| **View state** | Per-user display settings that are **not** annotation data: visibility, lock, expanded/collapsed tree nodes, zoom, and image adjustments. |
| **Image coordinates** | Continuous pixel coordinates. `(0,0)` is the **top-left corner of the top-left pixel**. Pixel `(i,j)` covers `[i,i+1) × [j,j+1)`. Values are stored as floats. All geometry is stored in image coordinates and never in screen coordinates. |

---

## 5. Functional requirements

### 5.1 Workspace layout (FR-UI)
- **FR-UI-01 [M]** A single-page workspace with these areas: the **canvas** in the center (image plus overlays); a **tool palette** on the left; a **layers/hierarchy panel** and a **properties panel** on the right; a **top bar** with image navigation, save status, and image status; and a **status bar** showing cursor coordinates in image pixels, zoom level, and the size of the selection.
- **FR-UI-02 [M]** Panels can be collapsed. The canvas uses all space that panels do not use. The layout is usable at a minimum of 1366×768.
- **FR-UI-03 [M]** A neutral dark UI theme, so the interface does not affect how image colors are perceived. Annotation colors come only from label classes.
- **FR-UI-04 [M]** Annotators never see a modal dialog during the drawing and labeling loop. Modals are only allowed for project setup, import/export, and destructive confirmations outside the canvas.
- **FR-UI-05 [S]** A light theme toggle.
- **FR-UI-06 [M]** A shortcut cheat sheet overlay, opened with `?`.

### 5.2 Images (FR-IMG)
- **FR-IMG-01 [M]** Upload one or more images by drag-and-drop onto the workspace, or with a file picker. Uploaded images are stored on the backend in the current project. Formats: JPEG, PNG, WebP.
- **FR-IMG-02 [M]** Browse the images of a project from the backend (a list with thumbnails, file name, status, and annotation count) and open one.
- **FR-IMG-03 [M]** Uploads are de-duplicated within a project by content hash. Uploading an identical file again gives back the existing image.
- **FR-IMG-04 [M]** Supported image size in the MVP: up to **50 megapixels** and **50 MB** per file. Larger files are rejected with a clear message.
- **FR-IMG-05 [M]** Non-destructive display adjustments: brightness, contrast, gamma, and invert, with a one-key reset. They change only the display and never the stored image or the annotations. They are kept per user and per project.
- **FR-IMG-06 [S]** Image smoothing toggle: show individual pixels sharply when zoomed in (nearest-neighbour) versus smooth interpolation.
- **FR-IMG-07 [L]** TIFF, 16-bit, multichannel, DICOM, and tiled-pyramid (gigapixel) images.

### 5.3 Viewport and navigation (FR-VIEW)
- **FR-VIEW-01 [M]** Zoom with the mouse wheel, centered on the cursor. Zoom range from 1% to 6400%. The image stays sharp at all zoom levels (nearest-neighbour above 100% when FR-IMG-06 is on).
- **FR-VIEW-02 [M]** Pan by holding `Space` and dragging, by middle-mouse drag, or with the Hand tool (`H`).
- **FR-VIEW-03 [M]** Shortcuts: fit to window (`F` / `Shift+1`), 100% (`Shift+0`), zoom in and out (`=`/`+` and `-`), and zoom to selection (`Shift+2`). `Ctrl+digit` is avoided because browsers reserve it for switching tabs.
- **FR-VIEW-04 [M]** Annotation strokes, vertex handles, and hit areas have a **constant size on screen** at every zoom level.
- **FR-VIEW-05 [M]** While drawing, the view pans automatically when the cursor nears the edge of the canvas.
- **FR-VIEW-06 [S]** Optional full-height and full-width **crosshair guides** at the cursor.
- **FR-VIEW-07 [S]** A minimap/overview showing the viewport rectangle when zoomed in.
- **FR-VIEW-08 [M]** Trackpad support: pinch to zoom, two-finger scroll to pan.

### 5.4 Drawing tools, the shape palette (FR-DRAW)
General rules for every drawing tool:
- **FR-DRAW-00a [M]** A new shape gets the **active label** (if one is set), a unique ID, and an automatic name (`<label> <n>`, or `Shape <n>` if it has no label). The user can rename it.
- **FR-DRAW-00b [M]** Tools are **sticky**: after a shape is finished, the same tool stays active for the next shape. This can be changed in settings.
- **FR-DRAW-00c [M]** `Esc` cancels the shape being drawn. A second `Esc` deselects everything.
- **FR-DRAW-00d [M]** Shapes are clamped to the image bounds by default. This can be switched off.
- **FR-DRAW-00e [S]** After a shape is finished, an optional **quick label picker** opens at the cursor. It supports type-ahead search, then `Enter` to apply and `Esc` to skip.
- **FR-DRAW-00f [M]** The status bar shows live measurements while drawing: width and height, or radius, in pixels, plus vertex count.

Tools:

| ID | Tool | Key | Interaction | Prio |
|---|---|---|---|---|
| FR-DRAW-01 | Select / move | `V` | Click to select. Drag a box to select several. `Shift`+click adds to or removes from the selection. | M |
| FR-DRAW-02 | Rectangle (axis-aligned) | `R` | Click-drag, **or** click two opposite corners (set in settings). `Shift` makes a square. `Alt` draws from the center. | M |
| FR-DRAW-03 | Polygon | `P` | Click to place vertices. Close with `Enter`, a double-click, or a click on the first vertex. `Backspace` removes the last vertex. `Shift` limits segments to 45° steps. A polygon needs at least 3 vertices. | M |
| FR-DRAW-04 | Polyline (open path) | `L` | Same as polygon, but the path stays open. Needs at least 2 vertices. | S |
| FR-DRAW-05 | Circle | `C` | Drag from the center to set the radius. `Alt` drags from edge to edge across the diameter. | M |
| FR-DRAW-06 | Ellipse | `E` | Drag out a bounding box. Rotation can be edited afterwards. | S |
| FR-DRAW-07 | Point | `K` | A single click places a point. | M |
| FR-DRAW-08 | Hand (pan) | `H` | Drag to pan. | M |
| FR-DRAW-09 | Freehand polygon | `Shift+P` | Hold and drag to trace an outline. The path is simplified to a polygon (tolerance in screen pixels, configurable). | S |
| FR-DRAW-10 | Rotated rectangle, brush/mask, keypoint skeleton | — | — | L |

### 5.5 Selection and editing (FR-EDIT)
- **FR-EDIT-01 [M]** A selected shape shows its handles. Rectangles have 8 resize handles. Circles have a radius handle. Ellipses have axis handles and a rotation handle [S]. Polygons and polylines have one handle per vertex.
- **FR-EDIT-02 [M]** Move the selection by dragging, or with the arrow keys (1 image pixel per press, 10 with `Shift`).
- **FR-EDIT-03 [M]** Vertex editing on polygons and polylines: drag a vertex; click on an edge to **insert** a vertex; `Alt`+click a vertex, or select it and press `Delete`, to **remove** it. A shape can never go below its minimum vertex count.
- **FR-EDIT-04 [M]** Delete (`Delete` / `Backspace`), duplicate (`Ctrl+D`, offset by 10 px on screen), and copy/cut/paste (`Ctrl+C/X/V`). Pasting keeps image coordinates when you paste into another image of the same size, and otherwise pastes at the cursor.
- **FR-EDIT-05 [M]** Picking among overlapping shapes: a click selects the top-most shape under the cursor. Clicking again at the same spot **cycles** down through the shapes under the cursor. `Tab` / `Shift+Tab` cycles the selection through all shapes in z-order.
- **FR-EDIT-06 [M]** Change z-order: bring forward or backward (`Ctrl+]` / `Ctrl+[`), and to front or back (`Ctrl+Shift+]` / `Ctrl+Shift+[`), within the parent group.
- **FR-EDIT-07 [S]** Snap to existing vertices and edges within a tolerance in screen pixels. Holding `Alt` while dragging turns snapping off.
- **FR-EDIT-08 [S]** Select all (`Ctrl+A`), and select all shapes with the same label (`Alt+A`).
- **FR-EDIT-09 [L]** Boolean polygon operations (union, subtract), and splitting a polygon.

### 5.6 Labels, names, attributes (FR-LBL)
- **FR-LBL-01 [M]** Every project has a label taxonomy. Each label class has an ID, a name, a color, an optional hotkey, and an optional parent (the hierarchy is shown as `Parent › Child`).
- **FR-LBL-02 [M]** A **label palette** panel lists the classes with their color swatch and hotkey. A click, or keys `1`–`9` / `0`, either (a) applies the label to the current selection, or (b) sets the active label for new shapes when nothing is selected.
- **FR-LBL-03 [M]** Every node can have a free-text **name** (`F2`, or a double-click in the layers panel, renames it inline) and a free-text **note**.
- **FR-LBL-04 [M]** Shapes are drawn in their label color. Unlabeled shapes use a distinct neutral color with a dashed stroke, so they are easy to spot.
- **FR-LBL-05 [M]** The label taxonomy can be imported from JSON when a project is created, and edited in a simple editor (add, rename, recolor, reparent, set hotkey). A label class that is in use cannot be deleted until it is reassigned.
- **FR-LBL-06 [S]** Typed attributes defined per label class (boolean, enum, number, text). They are edited in the properties panel, and boolean and enum attributes can have their own hotkeys.
- **FR-LBL-07 [M]** Free-form attributes (key/value) on any node.
- **FR-LBL-08 [S]** On-canvas text tags that show the label and/or name next to each shape. They can be toggled and are hidden automatically when they would overlap at low zoom.

### 5.7 Groups and hierarchy (FR-GRP)
- **FR-GRP-01 [M]** **Group** (`Ctrl+G`): any selection of shapes and/or groups becomes a new group. The group takes the z-position of the top-most selected item, and the children keep their relative order.
- **FR-GRP-02 [M]** **Ungroup** (`Ctrl+Shift+G`): the group's children move up to its parent at the group's position, in order, and the group is removed. Children keep their own label, name, and attributes.
- **FR-GRP-03 [M]** Groups nest to any depth (supported and tested up to depth 16).
- **FR-GRP-04 [M]** A group can have a name, a label, attributes, and a note. Example: the group `Person 3` has the label `Person` and contains a `head` rectangle and a `torso` polygon.
- **FR-GRP-05 [M]** Selection follows the convention of mainstream vector editors. Clicking a shape inside a group selects the **outermost** group that is not locked. A double-click **enters** the group, so the next click selects inside it. `Ctrl`/`Cmd`+click selects the deepest shape directly. `Esc` leaves the entered group.
- **FR-GRP-06 [M]** Moving, duplicating, copying, or deleting a group applies to all of its descendants.
- **FR-GRP-07 [M]** **Layers panel**: a tree of all nodes in z-order (top of the list = top of the drawing). Each row shows the label color, the name, the label name, and a type icon. Rows support:
  - selection that stays in sync with the canvas in both directions, and scrolls to the selected item;
  - drag-and-drop to **reorder and to move nodes into or out of groups**;
  - inline rename;
  - visibility (eye) and lock toggles, which descendants inherit;
  - expand/collapse;
  - a search filter by name, label, or attribute value;
  - hover highlighting of the matching shape on the canvas.
- **FR-GRP-08 [M]** The panel stays responsive with 5,000 nodes. It uses a virtualized list.

### 5.8 Overlay and visibility (FR-OVL)
- **FR-OVL-01 [M]** All annotations are drawn over the image. There are global controls for **fill opacity** (0–100%), **stroke width** (in screen pixels), and **outline-only** mode.
- **FR-OVL-02 [M]** Toggle **all annotations** on and off (`O`) to compare with the raw image. Holding `` ` `` hides them only while the key is held (peek).
- **FR-OVL-03 [M]** Visibility per label class (show or hide all shapes of a class) from the label palette.
- **FR-OVL-04 [S]** "Show only selection" mode (`Shift+O`).
- **FR-OVL-05 [M]** Hover and selection highlighting must stay readable on both light and dark image content: a contrasting outline in addition to the label color.
- **FR-OVL-06 [M]** Visibility and lock are **view state**. They are kept per user (locally) and never change the exported annotations.

### 5.9 History (FR-HIST)
- **FR-HIST-01 [M]** Undo (`Ctrl+Z`) and redo (`Ctrl+Shift+Z` / `Ctrl+Y`) for every change to the annotation document. One user gesture is one history step: a whole drag is one step, not one per pixel.
- **FR-HIST-02 [M]** At least 500 history steps per image per session.
- **FR-HIST-03 [M]** Undo and redo also restore the selection that existed at that step.
- **FR-HIST-04 [S]** A history panel that lists the steps by name ("Move 3 shapes", "Group", …) and lets you jump to a step.
- **FR-HIST-05 [M]** Changes to view state (zoom, visibility, image adjustments) are **not** undo steps.

### 5.10 Persistence and saving (FR-PERS)
- **FR-PERS-01 [M]** **Autosave**. Every document change is written to local browser storage (IndexedDB) within 500 ms, and synced to the server no later than **2 s after the last change** or **10 s after the first unsaved change**, whichever comes first.
- **FR-PERS-02 [M]** A save status indicator that is always visible: `Saved` · `Saving…` · `Offline – N changes stored locally` · `Conflict`. `Ctrl+S` forces an immediate sync.
- **FR-PERS-03 [M]** If the server cannot be reached, the annotator **keeps working without interruption**. Changes queue locally and sync automatically when the connection is back, with exponential backoff capped at 30 s.
- **FR-PERS-04 [M]** **Recovery**. When an image is opened and local unsynced changes exist that are newer than the server revision (for example after a browser crash), the tool restores them and syncs them. Nothing is discarded silently.
- **FR-PERS-05 [M]** **Optimistic concurrency**. Each save sends the revision it was based on. If the server has a newer revision, the save is refused (`409`). The client then shows `Conflict`, keeps the local version, and offers "Keep mine (overwrite)" or "Load server version (my version is exported to a file first)".
- **FR-PERS-06 [M]** Every saved revision is kept on the server (append-only history). The MVP needs no UI for browsing it. It exists for recovery and audit.
- **FR-PERS-07 [M]** **Single editor per image**: opening an image takes a soft lock (a lease that renews while the editor is open and expires after 2 minutes without a renewal). A second user who opens the image sees a "being edited by X" notice and opens it **read-only**, with an explicit "take over" action.
- **FR-PERS-08 [M]** Leaving the page or switching images while changes are unsynced flushes them first, or warns if they cannot be flushed (they stay safe in local storage).

### 5.11 Image queue and status (FR-QUEUE)
- **FR-QUEUE-01 [M]** Every image has a status: `todo`, `in_progress` (set automatically on the first edit), or `done`. The status can be changed from the top bar.
- **FR-QUEUE-02 [M]** Previous and next image (`A` / `D`, or `PageUp` / `PageDown`) within the current filtered list. Unsynced changes are flushed first (FR-PERS-08).
- **FR-QUEUE-03 [M]** **Finish and advance** (`Ctrl+Enter`): sync, mark as `done`, and open the next `todo` image.
- **FR-QUEUE-04 [M]** The next image is **prefetched** in the background, so switching to it feels close to instant (see NFR-PERF-04).
- **FR-QUEUE-05 [M]** Project progress summary: counts per status, and the total number of annotations.
- **FR-QUEUE-06 [S]** Each image remembers the annotator's last viewport, and restores it on reopen.

### 5.12 Import and export (FR-IO)
- **FR-IO-01 [M]** Export the **native JSON** format (§7.3) for one image, or for a whole project as a ZIP file (one JSON per image plus `project.json` with the taxonomy and image list).
- **FR-IO-02 [M]** Import native JSON annotations for an image that already exists (matched by content hash or file name). Import replaces the document as a new revision; it never merges silently.
- **FR-IO-03 [S]** **COCO** export. Rectangles become `bbox`. Polygons become `segmentation` plus `bbox`. Circles and ellipses become a polygon approximation (vertex count configurable, default 32) plus `bbox`. Points become a single-keypoint annotation. Groups are written as a `group_path` in the annotation's extra fields. The mapping table lives in `docs/formats/coco.md`.
- **FR-IO-04 [L]** YOLO, Pascal VOC, and CVAT XML. A plugin-style exporter interface on the backend.

### 5.13 Keyboard and ergonomics (FR-KEY)
- **FR-KEY-01 [M]** **Keyboard parity**: every frequent action (tools, labels, grouping, z-order, navigation, status, save, undo/redo, visibility) has a shortcut. The design assumes **the left hand stays on the keyboard and the right hand on the mouse**.
- **FR-KEY-02 [M]** Default keymap: as listed in §5.4–§5.11, collected in `docs/keymap.md`. That file is the single source of truth, and the in-app cheat sheet is generated from it.
- **FR-KEY-03 [M]** Shortcuts never use combinations that browsers do not allow pages to override (for example `Ctrl+W`, `Ctrl+T`, `Ctrl+N`). Shortcuts are switched off while a text field has focus, except `Esc` and `Ctrl+S`.
- **FR-KEY-04 [S]** The keymap can be changed by the user (settings screen; saved per user). Conflicting assignments are detected.
- **FR-KEY-05 [M]** Common actions are also available at the cursor through a right-click context menu (label, rename, group, ungroup, z-order, delete), to reduce mouse travel.
- **FR-KEY-06 [M]** Pen tablets work through Pointer Events (pressure is ignored).

### 5.14 Projects and settings (FR-PROJ)
- **FR-PROJ-01 [M]** Create a project (name and label taxonomy), list projects, and open one. This is minimal UI with no permissions.
- **FR-PROJ-02 [M]** On first use, the annotator enters a **display name**. It is stored locally and sent with every save and lock as `annotator`. It is a label for audit, not authentication.
- **FR-PROJ-03 [M]** User settings (stored locally per browser): sticky tools, rectangle drawing mode, clamping, snapping, overlay defaults, and theme.

---

## 6. Non-functional requirements

### 6.1 Performance (NFR-PERF)
Reference client: a mid-range laptop from 2022 with integrated graphics, the latest Chrome, and a 1920×1080 screen. Reference network: LAN or VPN with RTT ≤ 30 ms.

| ID | Requirement | Target |
|---|---|---|
| NFR-PERF-01 | Frame rate while panning and zooming, with a 20 MP image and 2,000 shapes (mixed types, half of them polygons with 50 vertices) | p95 ≥ 55 fps |
| NFR-PERF-02 | Visual feedback while drawing or dragging (pointer to screen) | ≤ 1 frame (~16 ms) |
| NFR-PERF-03 | Hit-test or selection at the cursor with 5,000 shapes | ≤ 2 ms |
| NFR-PERF-04 | Switching to the next image (prefetched, 10 MB JPEG) until it can be used | ≤ 300 ms perceived; ≤ 1.5 s without prefetch |
| NFR-PERF-05 | Server save round-trip for a document of 1,000 shapes | p95 ≤ 300 ms |
| NFR-PERF-06 | First load of the app (cold cache) until it can be used | ≤ 2 s; initial JS ≤ 500 KB gzipped |
| NFR-PERF-07 | Layers panel with 5,000 nodes: scrolling and selection | No visible lag (≥ 55 fps) |

Performance is checked in **two tiers** (AGENTS.md §10):
- **CI tier:** deterministic benchmarks of core operations (hit-testing, tree operations, commands, serialization, validation) are compared with committed baselines. A regression of more than 10% fails the build.
- **Reference tier:** frame rate, frame time, and image-switch times cannot be measured reliably on headless CI runners. They are measured on the reference machine at each milestone sign-off, and the results are committed to `docs/perf/`.

An NFR-PERF target counts as met only when there is reference-tier evidence for it.

### 6.2 Reliability and data safety (NFR-REL)
- **NFR-REL-01** **No lost work** is the top non-functional priority. A change that has appeared on screen must survive a browser crash, a tab being closed, a network loss, and a backend restart or redeploy (FR-PERS-01…08).
- **NFR-REL-02** Server writes are **atomic per document revision**. A failed save never leaves a partly written document.
- **NFR-REL-03** Saves are **idempotent**. Each save carries a client-generated `mutation_id`, so a retried request is never applied twice.
- **NFR-REL-04** Daily backup of the database and the image store (a documented script; MVP target RPO 24 h). Local revision history reduces real-world loss well below that.

### 6.3 Updates with no downtime (NFR-ZDU)
- **NFR-ZDU-01** Deploying a new **backend** version must not cause any error, lost data, or forced reload for users who are working. At most, the save indicator may show `Saving…`/`Offline` for **≤ 10 s**.
- **NFR-ZDU-02** Deploying a new **front end** must not interrupt open sessions. Open sessions keep running the version they loaded. A non-blocking banner ("A new version is available – reload when convenient") appears. The app never reloads by itself while a user is working.
- **NFR-ZDU-03** **API compatibility**: within `/api/v1`, changes are **additive only**. Clients ignore unknown fields. The backend supports the current and the previous front-end release. Breaking changes require `/api/v2`, and v1 is served alongside it.
- **NFR-ZDU-04** **Database migrations** follow expand/contract: every migration is compatible with both the previous and the new backend version, because both run at the same time during a rollout.
- **NFR-ZDU-05** An automated test (§11) runs a scripted annotation session, performs a backend rollout in the middle of it, and checks NFR-ZDU-01.

### 6.4 Compatibility (NFR-COMP)
- **NFR-COMP-01** The latest two versions of Chrome, Edge, and Firefox on desktop. Safari is best-effort.
- **NFR-COMP-02** Desktop or laptop with mouse/trackpad and keyboard. Pen tablet through Pointer Events. Touch is out of scope.

### 6.5 Usability and accessibility (NFR-UX)
- **NFR-UX-01** A new domain expert can annotate a test image (10 rectangles, 5 polygons, 2 groups, with labels) after a **≤ 10-minute** introduction, without help.
- **NFR-UX-02** Panels, menus, and dialogs can be operated by keyboard, with visible focus. Text contrast meets WCAG 2.1 AA. The default label palette is chosen so that colors stay distinguishable for the common forms of color-vision deficiency.
- **NFR-UX-03** Every error message says what happened and what the user should do. No raw stack traces in the UI.

### 6.6 Security (NFR-SEC), MVP level
- **NFR-SEC-01** Deployed only on an internal network or VPN. TLS at the reverse proxy. Optional HTTP Basic Auth at the proxy as a simple gate.
- **NFR-SEC-02** Uploads are checked by their **content** (magic bytes, then decoded with an image library), not by file extension. Size limits apply (FR-IMG-04). Stored files are named by their hash, never by the file name the user supplied.
- **NFR-SEC-03** All API input is validated against a schema. Annotation documents are checked against the published JSON Schema and size limits (≤ 20,000 nodes and ≤ 20 MB per document).
- **NFR-SEC-04** Security headers (CSP, `X-Content-Type-Options`, `Referrer-Policy`) are set at the proxy.
- **NFR-SEC-05** The architecture leaves room for real authentication (OIDC) later, without any change to the data model. `annotator` becomes a user ID.

### 6.7 Observability (NFR-OBS)
- **NFR-OBS-01** Structured JSON logs from the backend, with a request ID that is passed back to the client.
- **NFR-OBS-02** Health endpoints: `/health/live` (the process is running) and `/health/ready` (the database and image store can be reached).
- **NFR-OBS-03** Front-end errors are reported to the backend (`POST /api/v1/client-errors`), rate-limited.
- **NFR-OBS-04 [S]** Basic metrics: request latency, save count and conflict count, and the share of time clients spend with pending local changes.

---

## 7. Data model

### 7.1 Server entities (MVP)

```
projects
  id                TEXT PK (UUIDv7)
  name              TEXT NOT NULL
  label_taxonomy    JSON NOT NULL      -- see 7.2
  created_at        TIMESTAMP

images
  id                TEXT PK (UUIDv7)
  project_id        TEXT FK -> projects.id
  sha256            TEXT NOT NULL      -- UNIQUE(project_id, sha256)
  original_filename TEXT NOT NULL
  mime_type         TEXT NOT NULL
  width, height     INTEGER NOT NULL
  byte_size         INTEGER NOT NULL
  status            TEXT NOT NULL      -- todo | in_progress | done
  created_at        TIMESTAMP

annotation_documents          -- current state, one row per image
  image_id          TEXT PK FK -> images.id
  revision          INTEGER NOT NULL   -- starts at 0 (empty)
  document          JSON NOT NULL      -- see 7.3
  updated_at        TIMESTAMP
  updated_by        TEXT               -- annotator display name

annotation_revisions          -- append-only history
  image_id, revision  PK
  document          JSON NOT NULL
  saved_at          TIMESTAMP
  saved_by          TEXT
  mutation_id       TEXT UNIQUE        -- idempotency key

image_locks                   -- soft single-editor leases
  image_id          TEXT PK
  holder            TEXT              -- annotator + client session id
  expires_at        TIMESTAMP
```

Image files are kept on the filesystem as `data/images/<sha256[0:2]>/<sha256>.<ext>`, with thumbnails in `data/thumbs/`. The database stores only metadata.

**Design decision (MVP):** an annotation document is stored **as one JSON document per image**, and is saved whole, with revision checking. This keeps the backend minimal and makes saves atomic. Shapes are **not** split into separate tables in the MVP. Querying across documents (for example "all shapes with label X") is done during export. Splitting into tables later (§12) does not change the API contract.

### 7.2 Label taxonomy (JSON)
```json
{
  "schema_version": 1,
  "classes": [
    { "id": "lbl_vehicle", "name": "Vehicle", "color": "#4E79A7", "parent_id": null, "hotkey": null },
    { "id": "lbl_car", "name": "Car", "color": "#59A14F", "parent_id": "lbl_vehicle", "hotkey": "1",
      "attributes": [ { "key": "occluded", "type": "boolean", "default": false, "hotkey": "W" } ] }
  ]
}
```

### 7.3 Annotation document, the native format (JSON)
```json
{
  "schema_version": 1,
  "image": { "id": "img_…", "sha256": "…", "width": 4000, "height": 3000 },
  "revision": 12,
  "root": ["n_group_person3", "n_rect_17"],
  "nodes": {
    "n_group_person3": {
      "id": "n_group_person3", "type": "group",
      "name": "Person 3", "label_id": "lbl_person",
      "children": ["n_rect_head", "n_poly_torso"],
      "attributes": {}, "note": ""
    },
    "n_rect_head": {
      "id": "n_rect_head", "type": "shape",
      "geometry": { "kind": "rectangle", "x": 120.5, "y": 80.0, "w": 64.0, "h": 72.25 },
      "name": "head", "label_id": "lbl_head",
      "attributes": { "occluded": false }, "note": "",
      "created_by": "dr.novak", "created_at": "2026-12-14T09:12:03Z",
      "updated_by": "dr.novak", "updated_at": "2026-12-14T09:14:40Z"
    }
  }
}
```

Geometry kinds, all in image coordinates (§4):

| kind | fields | constraints |
|---|---|---|
| `rectangle` | `x, y, w, h` | `w > 0, h > 0` |
| `polygon` | `points: [[x,y], …]` | ≥ 3 points; closed implicitly; no zero-length edges |
| `polyline` | `points: [[x,y], …]` | ≥ 2 points |
| `circle` | `cx, cy, r` | `r > 0` |
| `ellipse` | `cx, cy, rx, ry, rotation` (radians) | `rx, ry > 0` |
| `point` | `x, y` | — |

Invariants (checked on the client **and** on the server):
1. The structure is a tree. Every node is in exactly one place (`root` or the `children` of one group). There are no cycles and no orphan nodes.
2. Order is z-order: earlier items are drawn first (lower), later items on top.
3. Every `label_id` that is set exists in the project taxonomy.
4. Node IDs are unique and stable across revisions. The client creates them (UUIDv7 or ULID).
5. View state (visibility, lock, expanded) is **never** part of this document.

The JSON Schema for this format is generated from the backend models and committed at `schemas/annotation-document.v1.json`. It is the contract between front end, backend, and exporters.

---

## 8. Architecture

### 8.1 Overview

```
┌──────────────────────────── Browser (SPA) ─────────────────────────────┐
│  UI shell (React): panels, palette, layers tree, properties, dialogs   │
│        │ reads/dispatches                                              │
│  Editor store (Zustand + Immer): document · selection · history · view │
│        │                         ▲ commands (patches)                  │
│  Editor core (pure TypeScript, no DOM): geometry, tree ops, commands,  │
│        invariants, hit-test index (R-tree), tool state machines        │
│        │                                                               │
│  Canvas renderer (Konva, used directly): image · shapes · handles      │
│  Sync engine: IndexedDB write-ahead queue → API client (generated)     │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ HTTPS
                    ┌──────────────▼──────────────┐
                    │ Caddy (reverse proxy)       │
                    │ • static SPA (immutable     │
                    │   hashed assets)            │
                    │ • /api/* → api-a | api-b    │
                    │   (active health checks,    │
                    │    retry during rollout)    │
                    └──────┬───────────────┬──────┘
                    ┌──────▼─────┐  ┌──────▼─────┐
                    │  api-a     │  │  api-b     │  FastAPI (identical,
                    │  FastAPI   │  │  FastAPI   │  rolled one at a time)
                    └──────┬─────┘  └──────┬─────┘
                           └──────┬────────┘
               ┌──────────────────▼───────────────────┐
               │ SQLite (WAL) ─ later: PostgreSQL     │
               │ Image store: filesystem (by hash)    │
               └──────────────────────────────────────┘
```

### 8.2 Front-end architecture
The front end is split into layers with **dependencies pointing one way only** (UI → store → core). This is enforced with lint import rules.

1. **`core/` (pure TypeScript, no React, no DOM)**
   - Geometry: types, transforms, bounds, point-in-shape, distance to edge, clamping, polygon simplification.
   - Document model: tree operations (insert, remove, move, group, ungroup, reorder), invariant checks, and (de)serialization to the native format.
   - **Commands**: every change to the document is a named command (`MoveNodes`, `GroupNodes`, …) that produces Immer patches and their inverses. Undo and redo apply the inverse patches.
   - **Tools as finite state machines**: each tool implements one interface (`onPointerDown/Move/Up`, `onKeyDown/Up`, `onActivate/Deactivate`, `cursor`). Tools emit commands and a *preview* (the shape being drawn). They never change state directly.
   - Spatial index (R-tree, `rbush`) for hit-testing and box selection.
   - Goal: ≥ 90% unit-test line coverage of `core/`.
2. **`store/`**: Zustand stores. `documentStore` holds the annotation document, revision, and history. `editorStore` holds the active tool, selection, entered group, and active label. `viewStore` holds zoom, pan, visibility, lock, and image adjustments, and is kept in localStorage.
3. **`render/`**: a Konva-based renderer behind a `Renderer` interface. It is used **directly from code (not through react-konva)**, subscribed to store slices, with separate layers for **image**, **annotations**, and **interaction overlay** (handles, previews, selection box). Unchanged layers are cached, and only nodes that changed are redrawn. Keeping it behind an interface makes a later WebGL renderer (PixiJS) a local change.
4. **`ui/`**: React components for the panels. The layers tree uses `@tanstack/react-virtual` and `dnd-kit`. Accessible primitives come from Radix UI.
5. **`sync/`**: the persistence engine. Each change is written to IndexedDB (Dexie) first, then synced to the server with debouncing, retries, idempotency keys, revision checks, lock renewal, and recovery on load (FR-PERS-*).
6. **`api/`**: a typed client **generated** from the backend OpenAPI schema (`openapi-typescript` + `openapi-fetch`). Hand-written request types are not allowed.
7. **`keymap/`**: a central registry of shortcuts, read from `docs/keymap.md`/`keymap.json`. Tools and actions register by action ID, never by key.

### 8.3 Backend architecture (minimal)
- **FastAPI** application layers: `api/` (routers, request/response models) → `services/` (rules: revisions, locks, de-duplication, export) → `repositories/` (SQLAlchemy). No business logic in routers.
- **Pydantic** models are the **single source of truth** for the API and the document schema. OpenAPI and `schemas/*.json` are generated from them in CI and committed. CI fails if they are out of date.
- Image ingest: check content type (Pillow) → compute SHA-256 → store under the hash → read dimensions → create the thumbnail.
- Image bytes are served with a strong `ETag` and `Cache-Control: public, max-age=31536000, immutable`. The file name is the content hash, so the content never changes.
- Saves: `PUT /annotations` with `If-Match: <revision>` and `Idempotency-Key: <mutation_id>`. In one transaction: check the revision, validate the document, write the current row and a history row, and increase the revision by one.

### 8.4 API surface (v1, MVP)

| Method & path | Purpose |
|---|---|
| `GET /api/v1/meta` | Backend version, API version, `min_frontend_version`, limits |
| `GET /api/v1/projects` · `POST /api/v1/projects` | List or create projects |
| `GET/PATCH /api/v1/projects/{pid}` | Get or update a project (name, label taxonomy) |
| `GET /api/v1/projects/{pid}/images?status=&cursor=&limit=` | List images (paged by cursor) |
| `POST /api/v1/projects/{pid}/images` | Upload one or more images (multipart) |
| `GET /api/v1/images/{iid}` · `PATCH /api/v1/images/{iid}` | Image metadata · set status |
| `GET /api/v1/images/{iid}/file` · `/thumbnail` | Image bytes · thumbnail |
| `GET /api/v1/images/{iid}/annotations` | Current document plus `ETag: <revision>` |
| `PUT /api/v1/images/{iid}/annotations` | Save (`If-Match`, `Idempotency-Key`) → `200` new revision · `409` conflict (returns the server revision) · `422` invalid |
| `POST/DELETE /api/v1/images/{iid}/lock` | Take, renew, or release the editor lease |
| `GET /api/v1/projects/{pid}/export?format=native\|coco` | Export (ZIP or JSON) |
| `POST /api/v1/images/{iid}/annotations/import` | Import native JSON as a new revision |
| `POST /api/v1/client-errors` | Front-end error reports |
| `GET /health/live` · `GET /health/ready` | Health checks |

### 8.5 Deployment and updates with no downtime
- **Docker Compose** on one host. Services: `caddy`, `api-a`, `api-b`, with one shared volume for `data/` (the SQLite database and the image store).
- **Front end**: built static files with content-hashed names, served by Caddy with `immutable` caching. `index.html` is served with `no-cache`. A front-end deploy **only adds** new asset files and swaps `index.html`. Old asset files are kept for at least 7 days, so tabs that are already open keep working (NFR-ZDU-02). The SPA checks `/api/v1/meta` every 5 minutes and shows the update banner.
- **Backend rollout**, done by `deploy/rollout.sh`:
  1. Build the new image and run migrations (expand-only, NFR-ZDU-04).
  2. Stop `api-a` (SIGTERM → Uvicorn's graceful shutdown finishes in-flight requests). Caddy's active health check removes it from rotation, and `lb_try_duration` makes Caddy **retry** requests on `api-b`.
  3. Start `api-a` with the new version. Wait for `/health/ready`.
  4. Repeat for `api-b`.
  5. In a later release, run any *contract* migration (removing old columns).
- During the short window when two versions run side by side, both are compatible by rule (NFR-ZDU-03/04). The client's retrying, idempotent sync engine covers any request that still fails.
- **SQLite** runs in WAL mode with `busy_timeout`. Two processes on one host is a supported setup. No SQL specific to SQLite is allowed outside the repository layer, so moving to **PostgreSQL** is a configuration change and a data move, not a rewrite.

---

## 9. Technology stack

| Area | Choice | Why | Alternatives considered |
|---|---|---|---|
| Front-end language | **TypeScript** (strict) | Type safety for a large, stateful editor. Works well with code-generating agents. | — |
| UI framework | **React** + **Vite** | Mature ecosystem, the best-known option for agents, fast builds. | Svelte, Vue |
| Canvas rendering | **Konva**, used directly from code, behind a `Renderer` interface | Proven 2D scene graph with hit regions, layers, and caching, and good performance for thousands of vector shapes. | react-konva (React reconciliation costs too much at our shape counts), PixiJS (WebGL; kept as the upgrade path), plain SVG (too slow at our scale), Fabric.js |
| State | **Zustand** + **Immer** (patches) | Minimal, fast to subscribe to by slice. Immer patches give cheap, correct undo/redo. | Redux Toolkit, MobX |
| Spatial index | **rbush** | Standard R-tree for hit-testing and box selection. | — |
| UI primitives | **Radix UI** + **Tailwind CSS** | Accessible headless components, consistent styling. | MUI (heavy), Ant |
| Tree and lists | **@tanstack/react-virtual**, **dnd-kit** | Virtualization and accessible drag-and-drop for the layers panel. | — |
| Local storage | **Dexie** (IndexedDB) | Reliable write-ahead queue and crash recovery. | idb-keyval |
| API client | **openapi-typescript** + **openapi-fetch** | Types generated from the backend contract; no drift. | Hand-written client |
| Backend | **Python 3.12+**, **FastAPI**, **Pydantic v2**, **Uvicorn** | The computer vision and ML ecosystem is in Python, which makes model-assisted labeling and dataset tooling easy later. Pydantic gives schemas and OpenAPI. | Node/NestJS, Go |
| Data access | **SQLAlchemy 2.x** + **Alembic** | Supports both SQLite and Postgres; versioned migrations. | SQLModel, raw SQL |
| Database | **SQLite (WAL)** for the MVP → **PostgreSQL** later | Simplest possible operation for the MVP; a clear upgrade path. | Postgres from day one |
| Images | **Pillow** | Validation, dimensions, thumbnails. | libvips (later, for large and tiled images) |
| Reverse proxy | **Caddy** | Simple config, automatic TLS, active health checks, retries during rollout, graceful reloads. | nginx, Traefik |
| Packaging | **Docker** + **Docker Compose** | Same environment for development and server. | — |
| Package managers | **pnpm** (JavaScript), **uv** (Python) | Fast and reproducible. | npm, poetry |
| Quality | ESLint + Prettier; Ruff + mypy (strict) | Standard, and easy to enforce in CI. | Biome |
| Tests | **Vitest** + Testing Library; **Playwright** (end-to-end and performance); **pytest** + httpx | Covers the core, UI, end-to-end, and API levels. | Jest, Cypress |
| CI | **GitHub Actions** | The repository lives on GitHub. | — |

Versions: use the current stable release of each tool when the project starts, and pin them in lockfiles. Upgrades go through normal PRs.

---

## 10. Repository layout

```
/
├─ AGENTS.md                   ← project constitution (Codex CLI and all agents)
├─ CLAUDE.md                   ← imports AGENTS.md (Claude Code)
├─ docs/
│  ├─ product-spec.md          ← this document
│  ├─ requirements-status.md   ← status and evidence for every FR/NFR ID
│  ├─ pr-sequence.md           ← work-order sequence and audit plan
│  ├─ handoff.md               ← strategic-layer handoff (memory aid)
│  ├─ work-orders/             ← WO-NNN.md, one per PR
│  ├─ keymap.md                ← default shortcuts (source of truth)
│  ├─ formats/native.md, coco.md
│  ├─ perf/                    ← reference-tier performance results
│  ├─ reviews/                 ← archived audit reports
│  ├─ remediation-matrix.md    ← accepted audit findings → PRs → evidence
│  ├─ runbooks/                ← rollout, rollback, backup/restore
│  └─ adr/                     ← architecture decision records
├─ schemas/
│  ├─ annotation-document.v1.json   (generated, committed)
│  └─ openapi.v1.json               (generated, committed)
├─ frontend/
│  ├─ AGENTS.md, CLAUDE.md     ← front-end rules
│  ├─ src/core/  store/  render/  tools/  ui/  sync/  api/  keymap/
│  ├─ tests/unit/  tests/e2e/  tests/perf/
│  └─ package.json
├─ backend/
│  ├─ AGENTS.md, CLAUDE.md     ← backend rules
│  ├─ app/api/  services/  repositories/  models/  migrations/
│  ├─ tests/
│  └─ pyproject.toml
├─ scripts/                    ← setup, fixtures, keymap generation, requirements check
├─ Makefile                    ← canonical commands (AGENTS.md §9)
├─ deploy/
│  ├─ docker-compose.yml  Caddyfile  rollout.sh  backup.sh
├─ fixtures/                   ← sample images and annotation documents for tests and benchmarks
└─ .github/workflows/
```

---

## 11. Quality gates and definition of done

A task or PR is **done** only when all of these hold. They work together with the constitution's testing rules and report format (AGENTS.md §10, §14):
1. It names the requirement IDs it implements, and each one has at least one automated test whose name contains the ID. `docs/requirements-status.md` is updated.
2. Lint, type checks, and all tests pass (unit, integration, end-to-end).
3. Generated contracts (`schemas/*`) are up to date.
4. CI-tier benchmarks show no regression over 10%. Reference-tier results are recorded at milestone sign-off (§6.1).
5. Every new user-facing action has a shortcut, an entry in `docs/keymap.md`, and appears in the cheat sheet (FR-KEY-01/02).
6. Any change to the document format, the API, or the database is backward compatible (NFR-ZDU-03/04), or has an ADR plus a version bump.
7. Required end-to-end scenarios pass, including:
   - **E2E-01** Upload an image → draw one shape of every type → label → group → reload → everything is restored exactly.
   - **E2E-02** Kill the network during editing → keep editing → restore the network → everything is synced, nothing lost.
   - **E2E-03** Close the tab with unsynced changes → reopen → the changes are recovered.
   - **E2E-04** Run a backend rollout during a scripted session → no errors, no lost changes (NFR-ZDU-05).
   - **E2E-05** Two clients open the same image → the second is read-only → a stale overwrite causes a conflict, and the UI offers both choices.
   - **E2E-06** Export the project as native and COCO → validate against the schema and with `pycocotools`.

---

## 12. MVP delivery plan (increments for OAP cycles)

Each increment can be demonstrated on its own. The increments are delivered as the work orders in `docs/pr-sequence.md` (a one-day plan in two parallel lanes, WO-001…013, followed by verification, a cross-model audit, and repair work orders). Each work order refers to requirement IDs.

| # | Increment | Main IDs | Exit criteria |
|---|---|---|---|
| M0 | **Foundations**: repo scaffold, CI, lint, Compose, Caddy serving an empty SPA, FastAPI with health checks and `/meta`, OpenAPI → TypeScript pipeline, benchmark harness | NFR-OBS-02, §10, §11 | `docker compose up` gives a working app; CI is green |
| M1 | **Viewer**: open a local test image, pan and zoom, image adjustments, status bar coordinates | FR-VIEW-*, FR-IMG-05/06, FR-UI-01/02/03 | NFR-PERF-01 met with no shapes |
| M2 | **Editor core and rectangles**: document model, commands, undo/redo, select/move/resize/delete, basic layers list | FR-DRAW-00*, 01, 02, FR-EDIT-01/02/04/05, FR-HIST-01/02/03/05 | 2,000 rectangles meet NFR-PERF-01/03 |
| M3 | **Full shape palette**: polygon, circle, point (MVP Must), polyline and ellipse (Should); vertex editing; z-order | FR-DRAW-03…07, FR-EDIT-03/06 | E2E-01 (local only) passes |
| M4 | **Labels and naming**: taxonomy, palette, hotkeys, quick picker, names, notes, attributes, overlay controls | FR-LBL-*, FR-OVL-* | Draw-and-label loop entirely from the keyboard |
| M5 | **Groups and hierarchy**: group/ungroup, nesting, enter-group selection, layers tree with drag-and-drop, visibility and lock | FR-GRP-*, FR-OVL-06 | Depth-16 and 5,000-node tests pass |
| M6 | **Persistence**: database, upload, image list, annotations API with revisions, autosave, IndexedDB queue, recovery, locks, image queue, prefetch | FR-IMG-01…04, FR-PERS-*, FR-QUEUE-*, FR-PROJ-* | E2E-01/02/03/05 pass |
| M7 | **Updates with no downtime**: two API instances, rollout script, front-end update banner, migration rules in CI | NFR-ZDU-* | E2E-04 passes |
| M8 | **Export, import, and polish**: native and COCO, cheat sheet, keymap settings, performance and accessibility pass, **usability test with 3 domain experts** | FR-IO-*, FR-KEY-*, NFR-UX-* | E2E-06 passes; NFR-UX-01 confirmed |

---

## 13. After the MVP (roadmap; not committed)
- Authentication (OIDC) and roles: annotator, reviewer, admin. Assigning images to people.
- Review workflow: approve or reject with comments; QA metrics; inter-annotator agreement.
- More geometry: rotated rectangles, pixel masks and brush with a smart fill, keypoint skeletons, polygon boolean operations.
- Model-assisted annotation: pre-annotations from a model server; interactive segmentation (click to segment).
- Large and scientific images: a tiled pyramid (Deep Zoom), 16-bit and multichannel images with windowing, DICOM.
- A WebGL renderer for 50k+ shapes.
- PostgreSQL. Shapes split into their own tables for analytics. Object storage (S3-compatible) for images.
- Saving changes as patches (operations) instead of whole documents; possibly real-time co-editing.
- More export formats (YOLO, VOC, CVAT) through exporter plugins.

---

## 14. Assumptions and open questions

Assumptions made in this draft. Please confirm or correct them.

| # | Assumption | Affects |
|---|---|---|
| A1 | Images are ordinary 8-bit RGB or grayscale photographs of ≤ 50 MP. | FR-IMG-04/07, renderer choice |
| A2 | Tens of annotators at most use one server at the same time, each on a different image. | SQLite, FR-PERS-07 |
| A3 | The tool runs on an internal network; no authentication in the MVP. | NFR-SEC |
| A4 | Shapes needed for the MVP: rectangle, polygon, circle, and point; polyline and ellipse are nice to have. | FR-DRAW |
| A5 | COCO is the main export format needed by the ML pipeline. | FR-IO-03 |
| A6 | The server is one Linux machine with Docker. | §8.5 |

Open questions:
1. **Image domain**: which kinds of images, at what resolution and bit depth? Are TIFF, DICOM, or multispectral images likely soon? (This decides when tiled rendering is needed.)
2. **Label taxonomies**: roughly how many classes per project? Are attributes per class needed from the start?
3. **Shapes**: are rotated boxes, masks, or keypoint skeletons needed early?
4. **Workflow**: is a review step (a second expert checks the work) needed soon after the MVP?
5. **Data sensitivity**: are there regulatory needs (for example medical data) for audit trails, retention, or hosting?
6. **Export**: which formats does the training pipeline read today?
7. **Product name**: "Annotation Studio" is a placeholder.
