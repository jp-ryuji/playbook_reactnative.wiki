## ESLint and Prettier
### For node
```
echo 'node_modules' >> .gitignore
echo 'yarn-error.log' >> .gitignore
git add .gitignore
git commit -m 'Add .gitignore'

yarn init
git add package.json
git commit -m 'Add package.json'
```

- Setup
> `eslint-plugin-jsx-a11y` and `eslint-plugin-react` are needed for `eslint-config-airbnb`.
>
> See more: https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb
```
npx install-peerdeps --dev eslint-config-airbnb
rm package-lock.json
yarn add -D babel-eslint
yarn install
# or
npm i -D eslint babel-eslint eslint-config-airbnb eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-react
git add .
git commit -m 'Add eslint related packages'


yarn add -D prettier eslint-config-prettier eslint-plugin-prettier
# or
npm i -D prettier eslint-config-prettier eslint-plugin-prettier
git add .
git commit -m 'Run yarn add -D prettier eslint-config-prettier eslint-plugin-prettier'

vi .eslintrc.json
# -> See below
git add .
git commit -m 'Add .eslintrc.json'

yarn add -D lint-staged husky
# or
npm i -D lint-staged husky
git add .
git commit -m 'Add husky'

vi package.json
# -> See below
git add .
git commit -m 'Enable eslint to work on precommit'
```
- .eslintrc.json
```js
{
  "root": true,
  "env": {
    "es6": true,
    "node": true
  },
  "parserOptions": {
    "ecmaVersion": 2017,
    "sourceType": "module"
  },
  "parser": "babel-eslint",
  "extends": [
    "airbnb",
    "plugin:prettier/recommended"
  ],
  "plugins": [
    "prettier"
  ],
  "rules": {
    "prettier/prettier": [2, {
      "singleQuote": true,
      "bracketSpacing": true,
      "printWidth": 150
    }],
    "func-names": [2, "as-needed"],
    "max-len": [2, { "code": 150, "ignoreComments": true }],
    "no-console": 0,
    "no-underscore-dangle": 0,
    "no-unused-vars": [2, { "argsIgnorePattern": "^_" }],
    "prefer-destructuring": [2, { "VariableDeclarator": { "object": true, "array": false }}]
  }
}
```
- package.json
```js
  "scripts": {
    "precommit": "lint-staged",
    "lint": "eslint --fix '*.js' '**/*.js'",
    "lint": "eslint --fix --ext .js,.jsx,.ts,.tsx frontend"  // another example
  },
  "lint-staged": {
    "*.js": [
      "eslint --fix",
      "git add"
    ]
  },
```

> Add `--no-verify` to bypass: `git commit -m '<message>' --no-verify`

### For React Native
https://blog.aurity.co/creating-react-native-app-boilerplate-with-flow-jest-enzyme-prettier-and-eslint-cefdbce3b3d
- .eslintrc.json
```js
{
  "root": true,
  "env": {
    "es6": true,
    "node": true
  },
  "parserOptions": {
    "ecmaVersion": 2017,
    "sourceType": "module"
  },
  "parser": "babel-eslint",
  "extends": [
    "airbnb",
    "plugin:prettier/recommended",
    "plugin:react/recommended",
    "prettier/react"
  ],
  "plugins": [
    "prettier",
    "react"
  ],
  "rules": {
    "prettier/prettier": [2, {
      "singleQuote": true,
      "bracketSpacing": true,
      "jsxBracketSameLine": true,
      "printWidth": 150
    }],
    "func-names": [2, "as-needed"],
    "max-len": [2, { "code": 150, "ignoreComments": true }],
    "no-console": 0,
    "no-underscore-dangle": 0,
    "no-unused-vars": [2, { "argsIgnorePattern": "^_" }],
    "prefer-destructuring": [2, { "VariableDeclarator": { "object": true, "array": false }}]
  }
}
```

## Flow
```
yarn global add flow-typed
```


https://qiita.com/zaki-yama/items/3567b316f0fb62986809