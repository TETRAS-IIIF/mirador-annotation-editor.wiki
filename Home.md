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

The MAE plugin produces an annotation page with a list of annotation items that targets the canvas currently opened in Mirador.

Each annotation tool produce a separate annotation items that are gathered in the annotation page.
Together it looks like that (detail of each item follows):

```json
{"id":"localStorage://?canvasId=https://files.tetras-libre.fr/manifests/re_walden_cut/canvas/1","items":
	[
	{"body":{"id":"https//commentUID","type":"TextualBody","value":"<p>My value formated in HTML</p>"},"id":"https://03101cd8-b058-4882-a853-a87c47ec53a81","motivation":"commenting","target":"https://files.tetras-libre.fr/manifests/re_walden_cut/canvas/1#xywh=0,0,1280,720&t=0,20","type":"Annotation"},
	{"body":{"id":"https://files.tetras-libre.fr/media/test/test-overlay-annotation.png","type":"Image","value":"<p>My value formated in HTML</p>"},"drawingState":"{\"currentShape\":{\"fill\":\"rgba(83,162, 235, 0.5)\",\"height\":196.53040877367891,\"id\":\"9bc8bb28-064c-42d1-a1fd-624947511d01\",\"rotation\":0,\"scaleX\":1,\"scaleY\":1,\"stroke\":\"rgba(20,82,168,1)\",\"strokeWidth\":2,\"type\":\"rectangle\",\"width\":159.52143569292122,\"x\":392.42273180458625,\"y\":355.20105698529414},\"isDrawing\":false,\"shapes\":[{\"fill\":\"rgba(83,162, 235, 0.5)\",\"height\":196.53040877367891,\"id\":\"9bc8bb28-064c-42d1-a1fd-624947511d01\",\"rotation\":0,\"scaleX\":1,\"scaleY\":1,\"stroke\":\"rgba(20,82,168,1)\",\"strokeWidth\":2,\"type\":\"rectangle\",\"width\":159.52143569292122,\"x\":392.42273180458625,\"y\":355.20105698529414}]}","id":"https://03101cd8-b058-4882-a853-a87c47ec53a82","motivation":"painting","target":"https://files.tetras-libre.fr/manifests/re_walden_cut/canvas/1#xywh=0,0,1280,720&t=0,20","type":"Annotation"},
	{"body":{"id":"https://files.tetras-libre.fr/media/walden_nouvel.JPG","type":"Image","value":"image 1"},"id":"https://03101cd8-b058-4882-a853-a87c47ec53a83","motivation":"painting","target":"https://files.tetras-libre.fr/manifests/re_walden_cut/canvas/1#xywh=0,0,400,200&t=0,20","type":"Annotation"}
	],
"type":"AnnotationPage"}
```

## ![image](https://github.com/SCENE-CE/mirador-annotation-editor/assets/12066206/e7fd4902-5eda-43f6-8846-853bc51a9df8)The "comment and tags" tool 

### Comments

It produces an annotation item like the following: 

```json
{"body":{"id":"https//commentUID","type":"TextualBody","value":"<p>My value formated in HTML</p>"},"id":"https://03101cd8-b058-4882-a853-a87c47ec53a81","motivation":"commenting","target":"https://files.tetras-libre.fr/manifests/re_walden_cut/canvas/1#xywh=0,0,1280,720&t=0,20","type":"Annotation"}
```
We emphasis that the item: 
* respects the global temporal target 
* respects the global spatial target
* has `"motivation":"commenting"` so the textual body is displayed in the annotation panel on the left. 

### Tags

TODO, but should use `"motivation":"tagging"` 

## ![image](https://github.com/SCENE-CE/mirador-annotation-editor/assets/12066206/a78d44ec-8fba-4dd4-ba90-5e47f9f32168) Overlay tools

It produces an annotation item like the following: 

```json
{"body":{"id":"https://files.tetras-libre.fr/media/test/test-overlay-annotation.png","type":"Image","value":"<p>My value formated in HTML</p>"},"drawingState":"{\"currentShape\":{\"fill\":\"rgba(83,162, 235, 0.5)\",\"height\":196.53040877367891,\"id\":\"9bc8bb28-064c-42d1-a1fd-624947511d01\",\"rotation\":0,\"scaleX\":1,\"scaleY\":1,\"stroke\":\"rgba(20,82,168,1)\",\"strokeWidth\":2,\"type\":\"rectangle\",\"width\":159.52143569292122,\"x\":392.42273180458625,\"y\":355.20105698529414},\"isDrawing\":false,\"shapes\":[{\"fill\":\"rgba(83,162, 235, 0.5)\",\"height\":196.53040877367891,\"id\":\"9bc8bb28-064c-42d1-a1fd-624947511d01\",\"rotation\":0,\"scaleX\":1,\"scaleY\":1,\"stroke\":\"rgba(20,82,168,1)\",\"strokeWidth\":2,\"type\":\"rectangle\",\"width\":159.52143569292122,\"x\":392.42273180458625,\"y\":355.20105698529414}]}","id":"https://03101cd8-b058-4882-a853-a87c47ec53a82","motivation":"painting","target":"https://files.tetras-libre.fr/manifests/re_walden_cut/canvas/1#xywh=0,0,1280,720&t=0,20","type":"Annotation"}
```

We emphasis that the item: 
* respects the global temporal target 
* sets its own spatial target, covering the all canvas
* has `"motivation":"painting"` so it is displayed in overlay but NOT in the annotation panel on the left. 
* has `"drawingState"` containing the json export of the Konvas shapes so they can be loaded again when editing the overlay afterwards
* has a body with:
    * `"type":"Image"` so Mirador displays the image
    * an `"id"` with a URL pointing to or a data URL containing the overlay image
    * no `"value"`

## Media
### ![image](https://github.com/SCENE-CE/mirador-annotation-editor/assets/12066206/02fa0540-ba0d-48e3-ae8b-08e44e754191) Image

It produces an annotation item like the following: 

```json
{"body":{"id":"https://files.tetras-libre.fr/media/walden_nouvel.JPG","type":"Image","value":"image 1"},"id":"https://03101cd8-b058-4882-a853-a87c47ec53a83","motivation":"painting","target":"https://files.tetras-libre.fr/manifests/re_walden_cut/canvas/1#xywh=0,0,400,200&t=0,20","type":"Annotation"}

```

We emphasis that the item: 
* respects the global temporal target 
* sets its own spatial target, inherited from the Konvas object used in edition 
* has `"motivation":"painting"` so it is displayed in overlay but NOT in the annotation panel on the left. 
* has a body with:
    * `"type":"Image"` so Mirador displays the image
    * an `"id"` with a URL pointing to the image
    * no `"value"`


### Video

TODO

## Network annotation (with a manifest)

TODO
