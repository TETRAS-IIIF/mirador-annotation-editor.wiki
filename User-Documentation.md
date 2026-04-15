# User Documentation of Mirador Annotation Editor 

## Hotkeys

Different hotkeys can be used to speed up the annotation process.
- `A`: create new annotation
- `Backspace` / `Delete`: delete the annotation shape that is currently selected
- `Enter`: save the current annotation and close the annotation sidebar
- `Escape`: press once to unselect a shape, press again to close the annotation sidebar

## Context parameters

Several parameters can be configured in the URL or in Mirador config (under `annotation`) to set default behaviors.
- `editMode`: when set to true, all annotation shapes are visible and you can click directly on it to allow resize
- `defaultForm`: can be set to `note`, `tag`, `expert` → automatically selects the corresponding annotation form
- `defaultTags`: can be set with a list of values separated by commas → automatically add tags to the annotation. If Tag form is selected, only the first tag will be added

Resulting Mirador URL might look like: `mirador.com?editMode=true&defaultForm=tag&defaultTags=awesome,iiif`