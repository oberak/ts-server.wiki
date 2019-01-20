
## Git clone from git server
```
workspace$ git clone [your-git-repository-url\ts-server]
workspace$ cd ts-server
```
## Init git local repository
```
ts-server$ git init
```
## Add ".gitignore" file
```
coverage
node_modules/
npm-debug.log
npm-debug.log.*
thumbs.db
.DS_Store
!.gitkeep
package-lock.json
yarn.lock
```

## ESLint
```
ts-server$ yarn add -D eslint eslint-plugin-import eslint-config-airbnb-base eslint-friendly-formatter eslint-plugin-html
ts-server$ ./node_modules/.bin/eslint --init
```
### Answer as follow:
```
 - How would you like to configure ESLint? 
   > Use a popular style guide
 - Which style guide do you want to follow? 
   > Airbnb
 - Do you use React? 
   > No
 - What format do you want your config file to be in?
   > Javascript
```
### Config ESLint
- Modify ESLint config file: ".eslintrc.js"
```javascript
module.exports = {
  extends: "airbnb-base",
  root: true,
  parserOptions: {
    sourceType: "module"
  },
  env: {
    browser: true,
    node: true
  },
  globals: {
    __static: true
  },
  plugins: [
    'html'
  ],
  rules: {
    "global-require": 0,
    "import/no-unresolved": 0,
    "no-param-reassign": 0,
    "no-shadow": 0,
    "import/extensions": 0,
    "import/newline-after-import": 0,
    "no-multi-assign": 0,
    semi: ["error", "never"],
    'no-console': ["warn", { allow: ["info", "warn", "error"] }],
    'linebreak-style': 0,
    // allow debugger during development
    "no-debugger": process.env.NODE_ENV === "production" ? 2 : 0
  }
};
- create main file: src\index.js
```
- add script in package.json
```javascript
  "main": "src/index.js",
  "scripts": {
    "start": "node .",
    "dev": "yarn run lint && nodemon .",
    "lint": "eslint --ext .js -f ./node_modules/eslint-friendly-formatter src",
    "lint:fix": "eslint --ext .js -f ./node_modules/eslint-friendly-formatter --fix src",
    "postinstall": "yarn run lint:fix"
  },
```
### Prettier: Code formatter
- Install VSCode extension 'Prettier'
- Setting: Workspace setting > Extensions >  Prettier > Check "Prettier: Eslint Interation"
- Add config file: ".prettierrc.js"
```javascript
module.exports = {
  tabWidth: 2,
  semi: false,
  singleQuote: true
};
```
- Usage: In Source code editor > Contents menu(Right click) > "Format Document"