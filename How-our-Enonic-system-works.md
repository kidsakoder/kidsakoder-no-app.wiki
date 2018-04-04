Our Enonic system can handle ES6, SCSS and React apps. As we have a custom setup, this may be hard to use without examples to follow. This is how it currently works:

## ES6
All files matching this pattern: `src/main/resources/**/*.es6`, will be converted to ES5 syntax which is fully supported by Enonic. This functionality is making it easier to develop as people learning JavaScript today is more familiar to the new ES6+ syntax.

## SCSS (SASS with `{}` brackets)
Currently we only support generation of one `main.css` file with `src/main/resources/assests/css/main.scss` as entry point. The output is generated to `build/resources/main/assets/css/main.css` (with [webpack](https://webpack.js.org/)) and should be included in the header of the pages only once. If you want more SCSS entrypoints, you can make it possible through the `webpack.config.js`.

## React
It is also possible to create multiple React apps. This works by creating app entry points matching `src/main/resources/assets/js/apps/{name}.js`. They will then be converted to separated React apps in `build/resources/main/assets/js/apps/{name}.min.js` and can then be included inside the HTML through a `<script src=".../assets/js/apps/{name}.min.js>`-tag below the app container with `<div id="{name}"></div>`.

### React portals
Sometimes it is important for parts to communicate with other parts. We have solved this by using React portals that will mount children to any element in the DOM.