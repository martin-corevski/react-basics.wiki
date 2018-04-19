# Step by step guide

- This wiki page is for those that want to create the repository from scratch in order to learn more about React setup.

## Install node

- Node.js for [windows](https://nodejs.org/en/)
- Node.js for [linux](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
- Node.js npm [cheat-sheet](https://gist.github.com/AvnerCohen/4051934)

## Project folder and initialization

- UNIX commands
```
mkdir "directory-name" 
cd "directory-name"
npm init
```

### Installed packages

- For Webpack setup please refer to this [wiki](https://github.com/martin-corevski/webpack-basics/wiki/DIY-repository-setup) and the [repository](https://github.com/martin-corevski/webpack-basics)

``` 
npm i -S react react-dom react-router-dom react-transition-group
```
-  i -S stands for install and save, installs packages locally in the project under dependencies

``` 
npm i -D babel-cli babel-preset-react babel-plugin-transform-class-properties babel-plugin-transform-object-rest-spread babel-plugin-syntax-dynamic-import babel-plugin-transform-regenerator
```
- i -D stands for install-save-dev, installs packages locally in the project under dev-dependencies

- Testing with [Jest](https://facebook.github.io/jest/docs/en/getting-started.html) ([identity-obj-proxy](https://github.com/keyanzhang/identity-obj-proxy)) and [Enzyme](https://github.com/airbnb/enzyme)

```
npm i -D jest jest-cli babel-jest identity-obj-proxy enzyme enzyme-adapter-react-16 react-test-renderer
```

- Linter packages installed, I am using [Atom](https://atom.io/) and I had some problems with my linters, specifically [linter-js-standard](https://atom.io/packages/linter-js-standard). In order to resolve the issues i installed the **[standard](https://github.com/standard/standard#how-do-i-use-experimental-javascript-es-next-features)** and **[babel-eslint](https://github.com/babel/babel-eslint)** packages.

```
npm i -D babel-eslint standard
```

- More on linting, [Prettier](https://prettier.io/) and ESLint (follow [this](https://eslint.org/docs/user-guide/getting-started) guide).

```
npm i -D eslint
```

- After creating your `.eslintrc` file you will need to install [prettier-eslint](https://github.com/prettier/prettier-eslint) in order to use Prettier and ESLint fix on your files.

```
npm i -D prettier-eslint
```

- There are two main [options](https://stackoverflow.com/questions/38699039/setting-complex-react-inline-styles-such-as-hover-active-on-react-components-su?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa) to choose from when working with CSS and React:
1. CSS modules with scoped classes [css-modules](https://github.com/css-modules/css-modules) and a [Webpack demo](https://github.com/css-modules/webpack-demo). With this option all the classes are local scoped by default, if we want to make them globally scoped we need to add **:global** in front of the class name. In order to enable this option please see the **webpack.config.js** update for css-loader.
2. Inline styles but since React's inline styling doesn't support some basic effects like **:hover** you need to install a library:
* [Radium](https://github.com/FormidableLabs/radium) `npm i -S radium`
* [Aphrodite](https://github.com/Khan/aphrodite) `npm i -S aphrodite`

- PropTypes is now a separate package, see [link](https://reactjs.org/docs/typechecking-with-proptypes.html)

```
npm i -S prop-types
```

PS: Local installation is recommended! If you want to install the packages globally you can use `i -g`

### Package json file

- Then update package.json or create/update .babelrc (**THIS IS HIGHLY RECOMMENDED**) file in the root directory, for the webpack setup and package.json updates please refer to this [wiki](https://github.com/martin-corevski/webpack-basics/wiki/DIY-repository-setup)

```
"babel": {
    "presets": ["react", "env", "stage-0"]
}
```

- If you installed the linter packages you need to add **standard parser** and you can add it just after scripts or wherever you please inside package.json

```
"scripts" : {
  …
},
"standard": {
  "parser": "babel-eslint",
  "globals": ["shallow", "render", "mount", "describe", "it", "expect"]
}
```

### Testing setup files

- Jest config file in root directory

```
module.exports = {
  setupFiles: [
    '<rootDir>/config/tests-setup.js'
  ],
  transform: {
    '^.+\\.(jsx|js)?$': '<rootDir>/node_modules/babel-jest'
  },
  moduleNameMapper: {
    '^.+\\.(css|scss)$': 'identity-obj-proxy'
  }
}
```

- Jest setup file for Enzyme init, this file is in a separate config folder 

```
import Enzyme, { shallow, render, mount } from 'enzyme'
import Adapter from 'enzyme-adapter-react-16'

Enzyme.configure({ adapter: new Adapter() })

// Make Enzyme functions available in all test files without importing
global.shallow = shallow
global.render = render
global.mount = mount

```

### Eslintrc file

- Parser added, space before function, jsx single quotes because of the standard js rules, generator functions spacing.

```
{
  "env": {
    "browser": true,
    "es6": true
  },
  "extends": "eslint:recommended",
  "parser": "babel-eslint",
  "parserOptions": {
    "ecmaFeatures": {
      "experimentalObjectRestSpread": true,
      "jsx": true
    },
    "sourceType": "module"
  },
  "plugins": ["react"],
  "rules": {
    "indent": ["error", 2, { "SwitchCase": 1 }],
    "linebreak-style": ["error", "unix"],
    "quotes": ["error", "single"],
    "semi": ["error", "never"],
    "space-before-function-paren": ["error", "always"],
    "jsx-quotes": ["error", "prefer-single"],
    "generator-star-spacing": ["error", {"before": true, "after": true}]
  }
}

```

### Webpack config file

- In order to use ES6-7 JS syntax (features) the [transform-class-properties](https://babeljs.io/docs/plugins/transform-class-properties/) plugin needs to be installed and added to the babel configuration. For the ability to use the spread operator for objects (example: `let itSpread = {…someObject}`) the [transform-object-rest-spread](https://babeljs.io/docs/plugins/transform-object-rest-spread/) plugin needs to be installed.
- For generator functions (function * funcName ()) to work, [transform-regenerator](https://babeljs.io/docs/plugins/transform-regenerator/) plugin needs to be installed and also [babel-polyfill](https://babeljs.io/docs/usage/polyfill) to be added `npm i -S babel-polyfill`. After adding babel polyfill you need to update the **entry** option in **webpack.config.js** `entry: ['babel-polyfill', './index.js']`
- The import() method is made available by the [syntax-dynamic-import](https://babeljs.io/docs/plugins/syntax-dynamic-import/) plugin. Enables async load of components, bonus package [react-loadable](https://github.com/jamiebuilds/react-loadable). Currently an error might appear `Uncaught (in promise) TypeError: Cannot read property 'call' of undefined` for css files inside async components when using chunks, see [issue](https://github.com/webpack-contrib/extract-text-webpack-plugin/issues/456) and [issue](https://github.com/facebook/create-react-app/issues/4130) in create-react-app also, since it's Webpack problem. Workaround until the issue is solved, inside the HOC yourComponent.js add at the beginning: 
```
require('style-loader/lib/addStyles')
require('css-loader/lib/css-base')
```
- This is how the babel loader part of the **webpack.config.js** file should look like:

```
{
 test: /\.js$/,
 include: /src/,
 exclude: /node_modules/,
 use: {
  loader: 'babel-loader',
  options: {
    presets: ['react', 'env', 'stage-0'],
    plugins: ['transform-class-properties', 'transform-object-rest-spread', 'syntax-dynamic-import', 'transform-regenerator']
  }
}
```

- [css-loader modules update](https://github.com/webpack-contrib/css-loader#modules) this is how the CSS loader should look like:

```
{
  test: /\.(css|scss|sass)$/,
  use: extractTextPlugin.extract({
    use: [
      {
         loader: 'css-loader',
         options: {
          modules: true,
          importLoaders: 2, // postcss and sass
          localIdentName: '[name]___[local]___[hash:base64:5]'
         }
      },
      'postcss-loader',
      'sass-loader'
    ],
    fallback: 'style-loader'
  })
}
```

### Js files

- Everything is documented inside the files.
- Additional docs on:
1. Babel [installation](https://babeljs.io/docs/setup/#installation), [preset-env](http://babeljs.io/docs/plugins/preset-env/) and [preset-react](http://babeljs.io/docs/plugins/preset-react/)
2. React [hash-router](https://github.com/ReactTraining/react-router/blob/master/packages/react-router-dom/docs/api/HashRouter.md) and [router-quick-start](https://github.com/ReactTraining/react-router/blob/master/packages/react-router-dom/docs/guides/quick-start.md)

### Folder structure

- The folder structure can be updated and then all the paths in `webpack.config.js` need to be updated accordingly. 
- Here are some articles on React project folder structure:
1. From [reactjs-org](https://reactjs.org/docs/faq-structure.html)
2. Blog [atomic-web-design](http://bradfrost.com/blog/post/atomic-web-design/)
3. How to structure [react-project](https://daveceddia.com/react-project-structure/)
4. How to organize [large-react-project](https://www.sitepoint.com/organize-large-react-application/)
5. **But is there a 100% correct way to structure [react-app](https://hackernoon.com/the-100-correct-way-to-structure-a-react-app-or-why-theres-no-such-thing-3ede534ef1ed)?**