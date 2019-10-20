### フロントエンド開発をする時のTips
- `Chrome DevTools`の`Console`を常に開いておく （エラーの早期発見のため）。
- REPLは、コマンドラインから`node`で使える。

### Reactの特徴
- stateが更新された時に、関連するDOMだけがupdateされる（※DOMは通常遅いので、updateする範囲を狭めたい）。

### デフォルトで設定すること
- public class fields syntax
```
npm install -D @babel/plugin-proposal-class-properties
```
https://github.com/jp-ryuji/react_js_tutorial/pull/1/commits/8c71a3b55a97207893a417f58db0cff7a873e55e
