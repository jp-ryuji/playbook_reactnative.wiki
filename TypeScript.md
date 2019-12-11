# 型
```typescript
// boolean
// number
// string
let a: boolean = true;
let b = true; // 型を省ける

// any
// void
function func(a: number, b: boolean) : number {
  return a;
}

// Array
let ary: string[] = ["a", "b"];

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
```

# コマンド
- tsc
  - TypeScriptをJavaScriptにコンパイルするためのコマンド
    ```
    npm g install typescript
    ```

- 型定義のインストール（実行時には必要ないので`--save-dev`を付ける）
  - library本体とは別にインストールが必要だが、対応しているパッケージも増えてきており、その場合は不要
    ```
    eg$ npm install --save-dev @types/node
    ```

# tsling.config
- https://palantir.github.io/tslint/rules/interface-over-type-literal/