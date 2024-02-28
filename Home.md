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

The text template allows for complex targets using the 


## Tag (`motivation:tagging, type:textualBody`)

## Image (`motivation:commenting, type:Image`)

## Drawing (`motivation:commenting, type:Image`, the image is generated using the Konva drawing library)

## Manifest (`motivation:commenting, type:manifest`)

## Expert (direct edition of the annotation in json format)
