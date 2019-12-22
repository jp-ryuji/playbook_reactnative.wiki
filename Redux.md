# Reduxの概念
- Reducer
  - function
  - １つのRoot Reducerを持つ
  ```javascript
  const rootReducer = (state, action) => {

  };
  ```
- Store
  ```javascript
  const store = createStore(rootReducer);
  store.getState();
  ```
  - actions.js
- Dispatching Action
- Subscription

# 参考
- [reducerのまとめ](https://qiita.com/TsutomuNakamura/items/2ded5112ca5ded70e573#redux-%E3%81%AE%E3%81%84%E3%81%A3%E3%81%9F%E3%82%93%E3%81%BE%E3%81%A8%E3%82%81)

