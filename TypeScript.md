# 学習するためのリソース
- https://www.typescriptlang.org/docs/home.html
- https://www.udemy.com/course/understanding-typescript

# this
- https://github.com/microsoft/TypeScript/wiki/'this'-in-TypeScript

# 型
```typescript
// boolean
// number （no differentiations between integers or floats）
// string
// 注意： The core primitive types in TypeScript are all lowercase.
let a: boolean = true;
let b = true; // 型を省ける

// any
// void
function func(a: number, b: boolean) : number {
  return a;
}

// Array
let ary: string[] = ["a", "b"];
let aryAny: any[] = ["a", 1, true];

// Object
// → interfaceの定義が必要
interface Foo {
  a: number,
  b: number | null,
  c?: number
}

let obj: Foo = { a: 10, b: null };

// undefined
// nullable

// tuple
// 要素の型が決まったArray
let role: [number, string] = [1, 'admin'];

// enum
// 値は全て大文字ある必要は*ない*
enum Role { ADMIN, READ_ONLY, AUTHOR };
enum Role { ADMIN = 5, READ_ONLY, AUTHOR };
enum Role { ADMIN = 0, READ_ONLY= 1, AUTHOR = 2 };

// literal types
resultConversion = 'as-number' | 'as-text'

// Type Aliases | Custom Types
type Combinable = number | string;
type ConversionDescriptor = 'as-number' | 'as-text';

type User = { name: string; age: number };
const u1: User = { name: 'Max', age: 30 };

// Function as Types
// 以下は、addというfunctionをCombineValuesに代入している例
let CombineValues: (a: number, b: number) => number;
CombineValues = add;

// Function Types and Callbacks
function addAndHandle(n1: number, n2: number, cb: (num: number) => void) {
  const result = n1 + n2;
  cb(result);
}

// Callback functions can return something, even if the argument on which they're passed does NOT expect a returned value.
// So the following code compiles without errors.
function sendRequest(data: string, cb: (response: any) => void) {
  // ... sending a request with "data"
  return cb({data: 'Hi there!'});
}
 
sendRequest('Send this!', (response) => { 
  console.log(response);
  return true;
});

// unknown
// never
```

# コマンド
- tsc
  - TypeScriptをJavaScriptにコンパイルするためのコマンド
    ```
    npm g install typescript

    // watch mode
    tsc <file> -w

    // tsconfig.json作成
    // https://www.typescriptlang.org/docs/handbook/tsconfig-json.html
    tsc --init
    
    // tsc --init した後に、ファイル全部をコンパイルする
    tsc
    tsc -w
    ```
  - Compiler Option
    > https://www.typescriptlang.org/docs/handbook/compiler-options.html

- tsconfig.jsonで使いそうなもの
```
  "compilerOptions": {
    // "sourceMap": true,                     /* Generates corresponding '.map' file. */
    // "outDir": "./",                        /* Redirect output structure to the directory. */
    // "rootDir": "./",                       /* Specify the root directory of input files. Use to control the output directory structure with --outDir. */
    // "removeComments": true,                /* Do not emit comments to output. */

    "noEmitOnError": false, // デフォルトはfalse。trueにすると、TypeScriptでコンパイルエラーがある時に、JavaScriptのファイルを生成しない。
    "experimentalDecorator: true,
  }
}
```

- 型定義のインストール（実行時には必要ないので`--save-dev`を付ける）
  - library本体とは別にインストールが必要だが、対応しているパッケージも増えてきており、その場合は不要
    ```
    eg$ npm install --save-dev @types/node
    ```

# tslint
- https://palantir.github.io/tslint/rules/interface-over-type-literal/
- https://stackoverflow.com/questions/37233735/typescript-interfaces-vs-types

# this
https://www.udemy.com/course/understanding-typescript/learn/lecture/16888250#overview
```
describe(this.Department) {

}
```

# Arrow Function
```
const add = (a: number, b: number) => a + b;

// default value
const add = (a: number, b: number = 1) => a + b;
```

# 関数
- typeof
  ```javascript
  typeof foo === 'number'
  ```

# debug
- `tsconfig.json`で`sourceMap: true`にして、ブラウザの`Sources`でbreak pointが打てるようになる。
> https://www.udemy.com/course/understanding-typescript/learn/lecture/16888188#overview

# VSCode Extension
## Debug
https://www.udemy.com/course/understanding-typescript/learn/lecture/16888214#overview
https://code.visualstudio.com/docs/typescript/typescript-debugging
- ESLint
- Prettier
- Debugger for Chrome

# Class
```typescript
class Product {
  private isListed: boolean;
  private employees: string[] = [];
 
  constructor(public name: string, private pr: number, public admins: string[]) {
    this.isListed = true;
  }
}
```
- private propertyは、継承先のクラスではアクセス出来ない。
- protected propertyは、継承先のクラスでアクセス出来る。

# Misc.
## readonly
## Singleton pattern
[69. Singletons & Private Constructors](https://www.udemy.com/course/understanding-typescript/learn/lecture/16888290#overview)
```typescript
class AccountingDepartment extends Department {
  private static instance: AccountingDepartment;

  private constructor(id: string, private reports: string[]) {
    super(id, 'Accounting');
    this.lastReport = reports[0];
  }

  static getInstance() {
    if (AccountingDepartment.instance) {
      return this.instance;
    }
    this.instance = new AccountingDepartment('d2', []);
    return this.instance;
  }
```

# Type vs Interface
https://www.udemy.com/course/understanding-typescript/learn/lecture/16888310#overview
- interfaceは複数のクラスでシェアするために使われる（`class Foo implements <someInterface>`）。
- structureを表現するためには、interfaceが一般的 （typeの方が union type 等を定義できてよりフレキシブルだが、interfaceの方が「型を定義する」という目的がより明確になる）。
- Interfaces describe objects (or function types) but can't store/ describe arbitrary types like union types.

# Generics

型を気にしなくできる。

## Generic Function
[94. Creating a Generic Function](https://www.udemy.com/course/understanding-typescript/learn/lecture/16894048#overview)
```typescript
function merge<T, U>(objA: T, objB: U) {
  return Object.assign(objA, objB);
}

const mergedObj = merge({ name: "Max", hobbies: ["Sports"] }, { age: 30 });

// constraints 
// generics を使う時に、type を限定する。以下の例では、T を object に制限している。  
function merge<T extends object, U>(objA: T, objB: U) {
  ...
}

// generics が length を持っていることを保証する。
// https://www.udemy.com/course/understanding-typescript/learn/lecture/16894056#overview
interface Lengthy {
  length: number;
}

// 
function countAndDescribe<T extends Lengthy>(element: T): [T, string] {
  ...
}

// 97. The "keyof" Constraint
// https://www.udemy.com/course/understanding-typescript/learn/lecture/16894062#overview
function extractAndConvert<T extends object, U extends keyof T>(obj: T, key: U) {
  return obj[key];
}

extractAndConvert({name: 'Max'}, 'name');
```