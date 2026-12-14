# S² cell builder

An interactive page, `index.html`, for building 3-simplices of the free Kan complex on S² by hand. You start from an unrealized 3-simplex and realize it with degeneracies, 3-horn fillers and subdivisions by filled 4-horns. When the result has boundary all `*`, the page computes its class in π₃(S²) as the linking number of two fibres. The point is to experience building η simplicially, horn by horn. Status: a tool, built at the owner's request (Claude Code session, 13 Dec 2026). The checks it passes are listed below, and nothing in it is a new mathematical claim.

## Opening it

`index.html` is one self-contained file: open it in a browser. Its only network use is Google Fonts, which falls back to system fonts. A published copy, private to the owner, is at https://claude.ai/artifact/FKS7ij7JDV8veANTEqWX7z. Update that copy by republishing this file; it isn't synced on its own.

Work is saved in the browser (localStorage). So is the Library (see Operations). The "Save or load a construction" box copies a construction out as JSON text, or pastes one back in.

## The model

S² = Δ²/∂Δ²: one 0-cell `*`, one nondegenerate 2-cell `σ`, and every 1-simplex degenerate. A 2-simplex is therefore always one of:

- `*`, the fully degenerate 2-simplex;
- `σ`;
- a new 2-simplex N1, N2, … made by a 3-horn filler.

Its edges are all `*`, so any four 2-simplices are the boundary of some 3-horn or 3-simplex. No compatibility conditions arise below dimension 3.

A 3-simplex in the page is one of:

| Kind | Faces (d₀, d₁, d₂, d₃) | How it is drawn |
|---|---|---|
| s₀σ, s₁σ, s₂σ | σ at positions i and i+1, `*` elsewhere | one red solid |
| s(*) (the fully degenerate one, s³ of the 0-cell) | all `*` | dashed outline |
| filler F of Λ³ₖ | three faces set by you, dₖ = a new N | three chambers: cone from the centroid G of dₖ; the chamber over face dⱼ is a degenerate simplex collapsing the edge from vertex k to G |
| subdivided by Λ⁴ₖ | the faces of the missing face of a filled 4-horn | the tetrahedron coned from its centroid, inserted as vertex k of the 4-simplex; its four faces dⱼ, j ≠ k, are the pieces |

Faces are coloured by their value (σ red, a new N purple) on each piece, so the colours move with the pieces when the Together/Apart slider pulls them apart; the view zooms out just enough to keep them all in frame. Each face whose value is σ also carries a loop running from its vertex 0 to 1 to 2 (σ's orientation), with an arrowhead, to help locate it. Faces made by fillers (N) get no loop. The loops can be turned off with the "Orientation loops on σ" checkbox.

The subdivision is the picture in `CMS Winter 2026 talk/manim/horn_hopf.py`: the horn Λ⁴ₖ, seen from its missing face, is that tetrahedron cut into four by coning from vertex k.

## 2-simplices as subdivided triangles

Each new 2-simplex N is the missing face dₖ of the filler of a 3-horn Λ³ₖ. It is drawn as its triangle coned from the centroid, inserted as vertex k. The piece opposite vertex j (j ≠ k) is face dⱼ of the horn, subdivided in turn if it is itself an N. This is the same picture as a 3D filler's chambers, so fibres agree across shared faces.

- **In 3D**, faces with value N are drawn subdivided: their σ pieces are red and outlined in purple, with no orientation loops. Fibres run through every piece whose 2-simplex contains σ pieces, so linking numbers are computed for constructions that use N's too. The inspector's "Subdivide a face" row makes any unset or hand-set face the missing face of a filled Λ³ₖ, with pieces chosen from *, σ and existing N's.
- **The 2-simplex builder** (below the 3D view) builds a triangle T top-down. Set pieces to *, σ or an N, or subdivide a piece by Λ³ₖ into three. When every piece is set, each subdivided triangle becomes an N, so T is one, and it can be used as a face anywhere. A horn that is already filled reuses its N rather than making a new one.
- **Degree.** Every 2-simplex has its edges at *, so it is a map S² → S². Its degree comes from the horn as deg dₖ = Σ_{j≠k} (−1)^{j+k+1} deg dⱼ, with deg * = 0 and deg σ = 1. The builder also draws the points over one point of σ, filled for +1 and hollow for −1, and their signed count is the degree. Pieces beyond 20,000 triangles aren't drawn, and the page says so. The degree is still exact.

## Operations

Select a cell in the Cells list, or click a piece in the 3D view.

- **Set a face** to `*`, `σ` or an existing N. You can clear a face you set, unless a realized cell has since fixed it.
- **Assert a degeneracy:** s₀σ, s₁σ, s₂σ or s(*).
- **Fill a 3-horn Λ³ₖ:** possible once the other three faces are set and dₖ is unset. The cell is named F1, F2, …, and its face dₖ becomes N1, N2, ….
- **Subdivide by Λ⁴ₖ:** the cell gets four unrealized pieces, numbered by the face index j ≠ k of the 4-simplex, so piece C.j is face dⱼ. When all four are realized, the cell is named H1, H2, ….
- **Copy a named simplex** (an F or H) into an unrealized cell. The copy replays the whole construction and reuses the same N for a filler's new face.
- **Undo, Start over, Load η, Load η (clear view).** The clear view loads the same η with cell shading and orientation loops off and the pieces together, and draws the fibres thicker (they are drawn thicker whenever shading is off), so the two linked loops stand out.
- **Library.** Save the selected 3-cell or the selected triangle of the 2-simplex builder, finished or not, under a name. Unrealized pieces, faces you set by hand and the cell's boundary are kept. If the cell uses a new face N made by a filler outside it, that filler is saved too. The library is stored in the browser (localStorage key `s2-cell-builder-library-v1`) apart from the construction, so Undo, Start over and Load leave it alone. Each entry can be:
  - **inserted** into an unrealized cell. The entry's fillers get fresh names (F, N) in the current construction, once per entry, so inserting the same entry twice reuses the same fillers;
  - **opened**, which replaces the construction with the entry as C (Undo brings back the old one);
  - **deleted**, after a confirmation.

  **Export library** downloads the whole library as `s2-cell-library.json`, and **Import library** merges such a file in, skipping entries already present and any it can't read.

Shared faces are one record, so the 4-horn compatibility conditions dᵢyⱼ = dⱼ₋₁yᵢ hold because the faces are shared. Any choice that clashes with a face already set is refused with a message, and the state is left unchanged.

## What it computes

- **The formula** of each realized cell. For example, Load η gives `C = Λ⁴₁(s₁σ, –, Λ⁴₄(s₂σ, s₁σ, s₁σ, Λ⁴₂(s₀σ, s₀σ, –, s₂σ, s₂σ), –), Λ⁴₂(s₁σ, s₂σ, –, s₀σ, s₁σ), s₂σ)`.
- **Fibres** over two fixed interior points of σ. Each σ-piece contributes one segment, from its face i to its face i+1. Segments are oriented by comparing the piece's orientation with σ's, as `fibre_segment` in horn_hopf.py does.
- **The linking number.** If C is realized, its boundary is all `*`, and no piece uses a new N, the page checks that both fibres are closed and computes their linking number. The formula is the exact Gauss formula (solid angles, as `linking` in horn_hopf.py). The page reports it as the Hopf invariant ±n, because the sign depends on the orientation conventions.

## Checked

These were run in a browser on 13 Dec 2026.

- Load η: the boundary is (*, *, *, *), each fibre has 13 segments, and the linking number is 1.0000 (computed as 0.99999999763). The intermediate cells come out as H2 = H3 = (σ, *, *, σ) and H4 = (σ, σ, σ, σ), matching horn_hopf.py's F3, F1 and F2.
- A Λ³₃ filler with faces σ, σ, * makes the new face N1, with faces (σ, σ, *, N1).
- A clash is refused: asserting s(*) on a piece whose face d₀ is already σ gives "C.2: face d₀ is already σ, but this needs *".
- Copying H2 into a piece of a fresh subdivision rebuilds its subdivision, with faces (σ, *, *, σ).

## Limits and next steps

- **Dimensions.** Only S², only 3-cells, and edges are always degenerate (no 2-horns).
- **Degeneracies** are only s₀σ, s₁σ, s₂σ and s(*), not sᵢN.
- **Picking.** In the 3D view, clicking selects the nearest leaf piece. A subdivided parent is selected from the list.
- **Possible extensions:** Sⁿ for other n, 4-cells, and composites from several 2-cells, such as the a and b of the Eckmann–Hilton swap drawn in chat on 13 Dec.

## Files

| File | What it is |
|---|---|
| `index.html` | The page: model, 3D view and panels, in plain JavaScript with no libraries |
| `README.md` | This file |

---
*Built 13 Dec 2026 (Claude, Claude Code session) at the owner's request. Per the owner, not reviewed.*
