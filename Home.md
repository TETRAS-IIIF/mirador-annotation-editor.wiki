Welcome to the mirador-annotation-editor wiki!

# User Interface and Design

## Customize Mirador theme

You can customize Mirador theme by passing an object 'theme' into ./demo/src/index.js in `const config = {}`
```
  themes: {
    light: {
      palette : {
        type: 'light',
        primary:{
          main:'#506257'
        }
      },
      spacing:[0,4,8,12,16,20],
    }
  }
  }
```
in this example I override only 'light' theme and change main primary color and spacing.

# Structure of the produced annotations in IIIF

The MAE plugin produce an annotation page with a list of annotation items that targets the canvas currently opened in Mirador.

Each annotation tool produce a separate annotation items that are gathered in the annotation page.

## ![image](https://github.com/SCENE-CE/mirador-annotation-editor/assets/12066206/e7fd4902-5eda-43f6-8846-853bc51a9df8)The "comment and tags" tool 
It produce an annotation item like the following, that respects the global spatial target of the annotation. It is important to have `"motivation":"commenting"` in the item so the textual body is displayed in the annotation panel on the left. 

```
{"body":{"id":"https//commentUID","type":"TextualBody","value":"<p>My value formated in HTML</p>"},"id":"https://03101cd8-b058-4882-a853-a87c47ec53a8","motivation":"commenting","target":"https://files.tetras-libre.fr/manifests/re_walden_cut/canvas/1#xywh=0,0,200,100&t=0,20","type":"Annotation"},
```
