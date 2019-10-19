https://github.com/getify/You-Dont-Know-JS

- async/await (wrapper of Promise)
- Promise
  - resolve, reject
- axios
- lodash

## パッケージ管理
- CommonJS （設定ファイルで、まだ使われる）
  - module.exports / require
- ES2015
  - import / export
- Webpack
  - [Webpack Tutorial - Replace Gulp/Grunt plugins with a single tool](https://www.youtube.com/watch?v=9kJVYpOqcVU)

## immutability
※参考: https://qiita.com/TsutomuNakamura/items/a78514a61ede444bd074#imutable-javascript

### Object
- Object.assign()
  ```
  var b = Object.assign({}, a, {name: "Bar"});
  ```

### 配列
- Array.prototype.concat()
  ```
  > var a = [0, 1, 2];
  undefined
  > var b = a.concat(3);
  undefined
  > a
  [ 0, 1, 2 ]
  > b
  [ 0, 1, 2, 3 ]
  ```
- Array.prototype.filter()
  ```
  > a
  [ 0, 1, 2 ]
  > var b = a.filter((val) => val !== 2)
  undefined
  > b
  [ 0, 1 ]
  > a
  [ 0, 1, 2 ]
  ```
- 新しいObjectや配列を作成する関数
  - Object.assign()
  - Array.prototype.concat()
  - Array.prototype.filter()
  - Array.prototype.map()
  - Array.prototype.reduce()

- spread 演算子を使う
  ```
  var a = {name: "Foo", age: 35};
  var b = {...a, name: "Bar"};
  ```