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