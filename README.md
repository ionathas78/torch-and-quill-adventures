# torch-and-quill-adventures
Adventure packages for Torch &amp; Quill

## Adventures

| Adventure | Setting | Open |
| --- | --- | --- |
| Blackglass Applied Systems | Shadowrun corporate extraction across three floors | [Play in Torch & Quill](https://ionathas78.github.io/torch-and-quill-display/?adventure=https%3A%2F%2Fraw.githubusercontent.com%2Fionathas78%2Ftorch-and-quill-adventures%2Fmain%2Fblackglass%2Fadventure.json) · [Manifest](blackglass/adventure.json) |
| The Hole of the Red Death | Old-school fantasy delve for two 1st-level adventurers | [Play in Torch & Quill](https://ionathas78.github.io/torch-and-quill-display/?adventure=https%3A%2F%2Fraw.githubusercontent.com%2Fionathas78%2Ftorch-and-quill-adventures%2Fmain%2Fthe-hole-of-the-red-death%2Fadventure.json) · [Manifest](the-hole-of-the-red-death/adventure.json) · [GM key](the-hole-of-the-red-death/README.md) |

## Add an adventure

1. Create a top-level folder with a lowercase, hyphenated name. Give the adventure a unique manifest ID, preferably matching the folder name.
2. Put the version 2 manifest at `<folder>/adventure.json`. Keep maps, portraits, and other artwork inside that adventure's folder. Reference them relative to the manifest, such as `./assets/reception.webp`.
3. Add a row to the catalog with a link to the manifest and a play link. Use `https://ionathas78.github.io/torch-and-quill-display/?adventure=` followed by the URL-encoded raw manifest URL from this repository's `main` branch.
4. Open the play link after publishing and check that the opening, entry tile, floor connections, and local assets load.

See the [Torch & Quill adventure authoring guide](https://github.com/ionathas78/torch-and-quill-display#build-an-adventure-from-code) for the manifest format and builder.
