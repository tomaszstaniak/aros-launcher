# Project assets

Editable originals belong in `source/`; runtime inputs start in `runtime/`.
Map runtime paths to the chosen stack rather than keeping duplicate copies.

| Collection | Editable source | Origin / notices | Export procedure | Runtime destination | Storage policy |
|---|---|---|---|---|---|
| Program and drawer icons | `icon/` | Own artwork; the drawer is GPL ([icon/README.md](icon/README.md)) | `scripts/mkicon.py` | `packaging/*.info` | Git |

Keep this published index sufficient to explain the asset pipeline.
Private planning and the internal directory map belong in private `<workspace>/docs/` outside repository Git; publish
only reviewed asset information here.
