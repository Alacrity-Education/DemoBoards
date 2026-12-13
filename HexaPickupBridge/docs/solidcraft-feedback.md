# SolidCraft feedback: issues met while building the HexaPickupBridge case

These notes were collected while modelling, in SolidCraft and driven by its MCP tools:
- the connector models (Neutrik NMJ6HCD2, Switchcraft RAPC722X);
- the UMC1820 reference rebuild;
- the 3D-printed case, `HexaPickupBridge.sc`.

The main design is about 3 900 bodies. Most of them come from the KiCad board's STEP import.

Each entry has three parts: what happened, the exact message where there was one, and the workaround used.

---

## 1. Bugs (wrong result or failure on valid input)

### 1.1 `screenshot` with `source: "model"` renders black
On the assembled design, every off-screen model render came back as a black image.

**Workaround:** set the app camera with `view.apply`, then take a `source: "window"` screenshot.

### 1.2 Fillet: the "largest radius that fits" figure is not reliable
On a ramp edge, a fillet failed with this message:

> the largest radius that fits is 1.489287 mm

Retrying at R1.45 still failed. The error was again "the fillet is larger than the faces beside its edges allow".

With `tangent_chain: false` at R1, it failed again. This time the reason given was the tangent continuation into the next edge.

So the suggested maximum radius cannot be trusted as a retry value.

Other blend failures on the same geometry came straight from the kernel:
- `SmFilletEdge::CalcFilletIntSideFace(): failure to calculate intersection of fillet surface with side face`
- `Fillet Corner Error: Unable to Compute Geometry`

### 1.3 STEP import: some faces missing, solids imported as surfaces
- **Board STEP from KiCad:** the import reported "solid #3981: imported as surfaces: face #4495: edge #4499: a closed edge on a line (+349 more)".
- **Board STEP, tolerances:** some solids carry edge gaps up to 4e-5 mm.
- **`xlr-trs.stp`:** "45 edges lie off their faces' surfaces ... up to 5.126e-1 mm" and "11 edges run against their same_sense".
- **Connector model:** the side pin holes appear to be missing faces after import, so they render as filled.

The import reports `errors: 0` in all of these cases, even though some solids came in as surfaces.

### 1.4 3MF export: mesh warning on a simple planar part
Exporting `Case Back` warned about mesh shaping on face 36. The body is a box with round and rectangular holes and plain chamfers.

---

## 2. Inconsistencies in the command API

### 2.1 Create and edit use different field names for the same feature
- `solid.extrude` takes `taper` and `distance` at the top level, but `timeline.edit` on the same feature needs `extent.taper` and `extent.distance`.
- `solid.extrude` refuses `extent` unless it is `through_all` or `to_next`: "`extent` must be through_all or to_next". The stored definition, however, keeps the distance under `extent`.
- So a value read back from a feature can't be fed back into its own create command.

### 2.2 Camera parameters have two shapes
- `screenshot` takes the camera fields flat: `{target, yaw, pitch, distance}`.
- `view.apply` refuses those same fields and wants them nested under `camera: {...}`.
  > unknown key `distance`; also unknown key `pitch`; unknown key `target`; unknown key `yaw`

### 2.3 Naming of describe commands
- The `batch` step is `describe_command`, and it takes `{id}`.
- The engine command `engine.describe` refuses `id` and needs `command`.

### 2.4 `timeline.edit` key
- The change set goes under `set`.
- `find_commands` for "timeline edit" shows a long `doc` string, but the key name is easy to miss in it.
- A schema-first listing like `params: {feature, set}` would help.

### 2.5 `inspect.interference` with `bodies` only
- Given only `bodies`, it checks pairs within that list, not each body against the rest of the design. The behaviour isn't obvious from the parameter names.
- To check the case against everything else, `skip_within: "component"` plus `exclude_pairs` was needed.

### 2.6 Extrude taper sign
- A negative taper shrank the profile inward for cuts in both directions, on two recesses whose cut directions were opposite.
- The doc does not say which way is positive for a cut, so the first attempt was inverted. It produced a 29 mm floor instead of a 24.4 mm mouth.

### 2.7 Chamfer face order
- For an unequal chamfer, `distance` runs along the "first face". By default that is "the face facing up most".
- This worked as documented, but `distance2` is easy to apply to the wrong side.
- An explicit `face` pick for the first face would be safer than relying on orientation.

---

## 3. Friction and missing features

### 3.1 Allowed-folders list changes between server runs
- The writable folder is a random `/tmp/solidcraft-mcp-<pid>-<hash>`, and it changes whenever the server restarts.
- The project folder is allowed only while a design from it is open, and not always even then:
  - In one run, a `batch` `path` inside the project folder was refused.
  - In an earlier run, an export to that same folder had been allowed.
- The agent's own scratch folder is never allowed.
- Result: every export goes to `/tmp` first and is then copied into the repo.
- `document.activate` on an already open design was also refused once: "that design is outside the folders this caller may use".

### 3.2 Replies are too large on assembly-sized designs
These calls overflowed the tool output limit and had to be grepped from disk:

| Call | Size |
|---|---|
| `inspect_design` with `timeline: "summary"`, `bodies: "names"` | 280 k characters |
| `inspect_design` with `bodies: false` | 79 k characters |
| `measure` with `names_only: true` and a `within` box | 154 k characters |
| `measure` with `summary: true` and a `within` box | 307 k characters |
| `batch` containing `inspect.interference` with `skip_within: "component"` | 436 k characters |

Feature requests:
- A `filter`/`limit` on the timeline (by name or by component).
- A `component` scope for `bodies`.
- A count-only mode for `measure`.

### 3.3 Sketch end-points do not snap
- A revolve profile failed with "2 ends of its curves touch no other curve, at (-7.2335, 14.74) and (-7.233861, 14.740165)". The two ends are 0.0004 mm apart.
- A small merge tolerance, or a `coincident` added automatically within it, would avoid this.

### 3.4 Moving parts of an imported assembly
- `occurrence.move` on a part inside the imported KiCad assembly is refused: "held in HexaPickupBridge by a rigid group ... Unlock Contents (component.unlock) first".
- The message is clear. A per-occurrence override, so the rest of the import keeps its rigid group, would be useful for fixing badly placed library models.

### 3.5 Files written next to the design
- Every save writes `<name>.sc.bak`. Here that is a full 29 MB copy.
- An open design keeps a `.~<name>.sc.lock` beside it.
- Both had to be added to `.gitignore`.

### 3.6 `.sc` size
- `HexaPickupBridge.sc` is 29 MB zipped. Inside, `cache/bodies.bin` is 145 MB and the embedded STEP blob is 37 MB.
- An option to save without the tessellation cache, or to reference the board STEP instead of embedding it, would keep the file friendlier to git.

### 3.7 Built-in font has no bold face
`sketch.text` with bold is refused: "the built-in font has no bold face". The user has to name an installed font.

---

## 4. Things that worked well

- `batch` with `dry_run`, `expect` (bbox, volume, bodies) and `report`. The before/after body report caught every wrong cut immediately.
- `body_topology`, filtered by `face_normal` or `faces: "cylinders"`. It is a cheap and exact way to check hole positions, radii and face areas after a chamfer.
- Parameter expressions in every feature field, including sketch dimensions and extrude tapers (`-atan(c_dinM / (c_tF - 2 mm))`).
- Persistent edge picks by point. They followed the parameter edits and the deleted and re-added chamfers.
- `body.print_face` together with `file.export_3mf` and `lay_on_print_faces`.
