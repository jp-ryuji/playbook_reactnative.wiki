https://github.com/getify/You-Dont-Know-JS

- async/await (wrapper of Promise)
- Promise
  - resolve, reject
- axios
- lodash

## immutability
### Object
- Object.assign
  ```
  var b = Object.assign({}, a, {name: "Bar"});
  ```

### 配列
- concat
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