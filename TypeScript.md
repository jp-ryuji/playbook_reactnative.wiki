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