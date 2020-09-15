https://github.com/getify/You-Dont-Know-JS

- async/await (wrapper of Promise)
- Promise
  - resolve, reject
- axios
- lodash

# パッケージ管理
- CommonJS （設定ファイルで、まだ使われる）
  - module.exports / require
- ES2015
  - import / export
- Webpack
  - https://ics.media/entry/12140/

- npm
  - npx ローカルにインストールしたnpmパッケージを実行する。

# コマンド
```
npm init

npm install --save <library>

npm install --save-dev <library>

npx tsc --init

# 実行
node <js file>

webpack --watch
```

# this
- this refers to the thing which is responsible for calling a method. (e.g. accounting.describe() の時は、accounting) 
- classのmethod内では、thisはクラス全体を表す。

# immutability
※参考: https://qiita.com/TsutomuNakamura/items/a78514a61ede444bd074#imutable-javascript
> constに関して、ArrayやObjectは、referenceなので、アドレス番号が変わらなければ良い。

```
const sports = ['tennis'];
sports.push('basketball');
```

## Object
- Object.assign()
  ```
  var b = Object.assign({}, a, {name: "Bar"});
  ```

## 配列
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
https://redux.js.org/recipes/structuring-reducers/immutable-update-patterns/
  - Object.assign()
  - Array.prototype.concat() // 値を追加した配列を返す
  - Array.prototype.filter()
  - Array.prototype.map()
  - Array.prototype.reduce()

- Mutable
  - Array.prototype.ｓｐlice(id, 1) // 配列からidの位置にある値を削除する

- spread 演算子を使う
  ```
  var a = {name: "Foo", age: 35};
  var b = {...a, name: "Bar"};
  ```

- spread operator
  ```
  const person = { name: "Foo", age: 10 };
  const copiedPerson = person; // これは、referenceがコピーされている = 同じオブジェクトを見ている
  const copiedPerson = { ...person }; // コピーを作成
  ```

- キャスト
  ```
  let str = '5';
  +str; // => キャストされる
  
  something.toString();
  ```

# 正規表現

```
/^\d+$/.test(value);
```

# サンプルコード

- Rubyのtryのようなもの
https://stackoverflow.com/questions/19285422/javascript-equivalent-of-rails-try-method
```
const format = (this.model.work || {}).format || this.model.format || this.format;

const obj = { a: "a", b: { c: { d: "d" } } };
console.log((obj.b.e || {}).f);
```

# throw
```javascript
throw new Error('...');
```

# static
インスタンス化しなくても、クラスの外からアクセス可能。

# Test
- https://www.qawolf.com/
- https://github.com/checkly/headless-recorder (Headless Recorder (previously Puppeteer Recorder))

# react form
- https://formik.org/

# regular expressions
- https://github.com/francisrstokes/super-expressive

# react hooks
- https://github.com/alibaba/hooks
- https://swr.vercel.app/

# frontend validation?
- https://ealush.com/vest/#/

# Admin
https://www.npmtrends.com/admin-bro-vs-react-admin-vs-admin-lte
- https://github.com/SoftwareBrothers/admin-bro

# project guideline
- https://github.com/elsewhencode/project-guidelines

# frontend checklist
- https://frontendchecklist.io/

# NodeJS best practices
https://github.com/goldbergyoni/nodebestpractices