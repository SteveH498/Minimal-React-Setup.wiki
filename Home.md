Welcome to the Minimal-React-Setup wiki!

**Installing React**

`npm init`
`npm install --save react react-dom`

From <https://reactjs.org/docs/add-react-to-an-existing-app.html#installing-react> 

**Enabling ES6 and JSX**

`npm install --save-dev babel-preset-react babel-preset-env`

From <http://babeljs.io/docs/plugins/preset-react/#basic-setup-with-the-cli-> 

Create _.babelrc_ file

`{`
  `"presets": ["react","env"]`
`}`


**Create a webpack config**

`npm install --save-dev webpack-cli webpack`

From <https://webpack.js.org/guides/installation/#pre-requisites> 


**Install Loader to transpile JSX and ES6**

`npm install babel-loader --save-dev`

From <https://webpack.js.org/loaders/babel-loader/> 


**Add html injector plugin to webpack**

`npm i --save-dev html-webpack-plugin`

From <https://github.com/jantimon/html-webpack-plugin> 


**Add uglifyjs plugin to minify JavaScript**

`npm i -D uglifyjs-webpack-plugin`

From <https://github.com/webpack-contrib/uglifyjs-webpack-plugin> 
