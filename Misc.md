### Latency Numbers Every Programmer Should Know
https://gist.github.com/jboner/2841832

### React Native
- [AsyncStorage](https://facebook.github.io/react-native/docs/asyncstorage.html)
- [react-native-config](https://github.com/luggit/react-native-config) Bring some 12 factor love to your mobile apps!
  - [Managing Configuration in React Native](https://medium.com/differential/managing-configuration-in-react-native-cd2dfb5e6f7b)
- [react-native-dotenv](https://stackoverflow.com/questions/33117227/setting-environment-variable-in-react-native)

### Crash report tools
- [bugsnag](https://www.bugsnag.com/)

### React.js
- [qiita 今から始めるReact入門 〜 React の基本](https://qiita.com/TsutomuNakamura/items/72d8cf9f07a5a30be048)
  - https://github.com/jp-ryuji/react_js_tutorial
- [custom-react-scripts](https://www.npmjs.com/package/custom-react-scripts)
- Progressive Web App
  - Service Worker
- [react-slingshot](https://github.com/coryhouse/react-slingshot) React + Redux starter kit / boilerplate with Babel, hot reloading, testing, linting and a working example app built in
- Async in Redux
  - redux-thunk
  - redux-saga
- [react-boilerplate](https://github.com/react-boilerplate/react-boilerplate)

### redux related
- [qiita Redux入門【ダイジェスト版】10分で理解するReduxの基礎](https://qiita.com/kitagawamac/items/49a1f03445b19cf407b7)
- [reselect](https://github.com/reduxjs/reselect)

### npm
- [peer-dependencies](https://nodejs.org/en/blog/npm/peer-dependencies/)
- [yoga](https://github.com/facebook/yoga)
- [react-native-gesture-handler](https://github.com/kmagiera/react-native-gesture-handler)

### flexbox
- [flexboxfroggy](https://flexboxfroggy.com/#ja)

### Misc
- [inferno](https://github.com/infernojs/inferno) An extremely fast, React-like JavaScript library for building modern user interfaces
- [preact](https://github.com/developit/preact) Fast 3kB React alternative with the same modern API. Components & Virtual DOM. 
- [enzyme](https://github.com/airbnb/enzyme) JavaScript Testing utilities for React
- [html to jsx](https://magic.reactjs.net/htmltojsx.htm)
- ESLint
  - [Recommended configuration](https://github.com/eslint/eslint/blob/master/conf/eslint-recommended.js)
  - [Rules](https://eslint.org/docs/rules/)
  - .eslintignore
  - `eslint-config-*`
  - `eslint-plugin-*`
  - `--print-config`
  - `node_modules/eslint/conf/environments.js`
  - [Editor integration](https://eslint.org/docs/user-guide/integrations#editors)
  - [Example](https://github.com/jp-ryuji/react-native-sample-with-tab-navigation/pull/1)
- [Scriptular](http://scriptular.com/) A javascript regular expression editor
- [jsComlete](https://jscomplete.com/repl/) REPL on the browser
- [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=ja)
- Type checking
  - [PropTypes](https://reactjs.org/docs/typechecking-with-proptypes.html)
  - Flow
  - TypeScript
- [npmtrends](http://www.npmtrends.com/)
- [Flux](https://github.com/facebook/flux) ([simple image](https://i.stack.imgur.com/hZQF2.png))
  - Action → Dispatcher → Store (model) → View → (Action ←→ API/Data)  
  - With Flux, instead of allowing the models to read and write from each other and allowing the views to read and write to all the models, it maintains a one-way flow of data.
  - Views create actions that get send directly to the API and the API will, in turn, create actions that notify the stores about data changes.
- GraphQL
  - [GraphiQL](https://graphql.github.io/swapi-graphql/)
  - [Relay vs Redux vs Apollo with GraphQL and React-Native](https://stackoverflow.com/questions/43306989/relay-vs-redux-vs-apollo-with-graphql-and-react-native?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)
    - [HOW TO GRAPHQL](https://www.howtographql.com) There're tutorials both on Relay and Apollo.
  - [Relay vs Apollo](https://blog.graph.cool/relay-vs-apollo-comparing-graphql-clients-for-react-apps-b40af58c1534)
  - [Relay](https://github.com/facebook/relay) GraphQL client
    - Relay Modern
    - [How to setup a React Native + GraphQL + Relay Modern](https://codeburst.io/how-to-setup-a-react-native-graphql-relay-modern-a6a5f6c18353)
  - [Applo GraphQL](https://www.apollographql.com/) A community building flexible open source tools for GraphQL.
  - [GraphCool](https://www.graph.cool/)
  - with Ruby
    - [graphql-rubyの話](https://qiita.com/193/items/bf9842af0e1df8fb7226)
    - [GraphQL Ruby](http://graphql-ruby.org/)
- [Falcor](https://github.com/Netflix/falcor) A JavaScript library for efficient data fetching

### JavaScript (ja)
- [async/await](https://mae.chab.in/archives/59793)