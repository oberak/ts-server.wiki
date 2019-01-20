
## Git clone from git server
```
workspace$ git clone [your-git-repository-url\ts-server]
workspace$ cd ts-server
```
## Init git local repository
```
ts-server$ git init
```

## ESLint
```
ts-server$ yarn add eslint eslint-plugin-import eslint-config-airbnb-base eslint-friendly-formatter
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
- add script in package.json
```javascript
"script": {
    ...
    "lint": "eslint --ext .js -f ./node_modules/eslint-friendly-formatter src",
    "lint:fix": "eslint --ext .js -f ./node_modules/eslint-friendly-formatter --fix src",
    "postinstall": "npm run lint:fix"
}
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