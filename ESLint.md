### For node
- Setup
```js
npm i -D eslint babel-eslint eslint-config-airbnb eslint-plugin-jsx-a11y eslint-plugin-react eslint-plugin-import
git add .
git commit -m 'Add eslint related libraries'

npm i -D prettier eslint-config-prettier eslint-plugin-prettier
git add .
git commit -m 'Add prettier related libraries'

vi .eslintrc.json
# -> See below
git add .
git commit -m 'Add .eslintrc.json'

npm i -D lint-staged husky
git add .
git commit -m 'Add husky'


git add .
git commit -m 'Enable eslint work on precommit'

```
- .eslintrc.json
```js
{
  "root": true,
  "parserOptions": {
    "ecmaVersion": 2017,
    "sourceType": "module"
  },
  "env": {
    "node": true
  },
  "parser": "babel-eslint",
  "extends": [
    "airbnb",
    "prettier"
  ],
  "plugins": [
    "prettier"
  ],
  "rules": {
    "prettier/prettier": ["error", {
      "singleQuote": true,
      "bracketSpacing": true,
      "jsxBracketSameLine": true,
      "printWidth": 120
    }],
    "no-console": "off",
    "no-unused-vars": [ "error", { "argsIgnorePattern": "^_" } ],
    "func-names": ["error", "as-needed"],
    "prefer-destructuring": ["error", { "VariableDeclarator": { "object": true, "array": false }}]
  }
}
```
- package.json
```js
    "precommit": "lint-staged",
    "lint:fix-all": "eslint --fix *.js **/*.js"
  },
  "lint-staged": {
    "*.js": [
      "eslint --fix",
      "git add"
    ]
  },
```

### For React Native