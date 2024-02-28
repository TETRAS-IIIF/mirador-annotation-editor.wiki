Welcome to the mirador-annotation-editor (MAE) wiki!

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

The MAE plugin produces annotation items that targets the canvas currently opened in Mirador.

When adding an annotation, several annotation templates are presented to the user : 

## Text (`motivation:commenting, type:textualBody`)

The text template allows for complex targets using `FragmentSelector` and `SvgSelector`.

Note : the `SvgSelector` is not working in the following

```
{"id":"https://preview.iiif.io/cookbook/master/recipe/0003-mvm-video/canvas",
"items":[
	{"body":{"type":"TextualBody","value":"<p>Text (<code>motivation:commenting, type:TextualBody</code>)</p>"},
	"id":"9388bacb-77c9-4b49-826f-3edcf6e98ebd",
	"motivation":"commenting",
	"target":{
		"source":"https://preview.iiif.io/cookbook/master/recipe/0003-mvm-video/canvas",
		"selector":[
			{"type":"FragmentSelector","value":"xywh=0,0,300,300&t=10,50"},
			{"type":"SvgSelector","value":"<svg xmlns='http://www.w3.org/2000/svg'><path xmlns='http://www.w3.org/2000/svg' d='M1120.17532,721.79236c0,-148.97083 131.38754,-269.73555 293.46229,-269.73555c162.07475,0 293.46229,120.76472 293.46229,269.73555c0,148.97083 -131.38754,269.73555 -293.46229,269.73555c-162.07475,0 -293.46229,-120.76472 -293.46229,-269.73555z' data-paper-data='{&quot;state&quot;:null}' fill='none' fill-rule='nonzero' stroke='#00bfff' stroke-width='3' stroke-linecap='butt' stroke-linejoin='miter' stroke-miterlimit='10' stroke-dasharray='' stroke-dashoffset='0' font-family='none' font-weight='none' font-size='none' text-anchor='none' style='mix-blend-mode: normal'/></svg>"}]},	
	"type":"Annotation"}],
"type":"AnnotationPage"}
```

@Anthony, Is the SvgSelector even supported by our Mirador for video content ?

If not we should restrict to rectangles at first with annotations of the form :+1: 


```
{"id":"https://preview.iiif.io/cookbook/master/recipe/0003-mvm-video/canvas",
"items":[
	{"body":{"type":"TextualBody","value":"<p>Text (<code>motivation:commenting, type:TextualBody</code>)</p>"},
	"id":"9388bacb-77c9-4b49-826f-3edcf6e98ebd",
	"motivation":"commenting",
	"target":"https://preview.iiif.io/cookbook/master/recipe/0003-mvm-video/canvas#xywh=0,0,300,300&t=10,50",	
	"type":"Annotation"}],
"type":"AnnotationPage"}
```
 

## Tag (`motivation:tagging, type:textualBody`)

## Image (`motivation:commenting, type:Image`)

## Drawing (`motivation:commenting, type:Image`, 

The image is generated using the Konva drawing library.

## Manifest (`motivation:commenting, type:manifest`)

## Expert (direct edition of the annotation in json format)
