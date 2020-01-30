This check list is supposed to be used on implementation.
Also it could be copied and pasted in the description on a Pull Request.
The list should be customized for your team's needs. So you don't need to use all of them.
The goal of this is to help developers write **readable, maintainable and performant code**.

### Asynchronous procedure
  - [ ] Use `async/await` (ES7) instead of `Promise` (ES6)

### Performance
  - [ ] Use `FlatList` or `SectionList` instead of ScrollView for many (> 30) items? ([see more](http://www.reactnativeexpress.com/lists))
    > NOTE: [`ListView` is deprecated.](https://facebook.github.io/react-native/docs/listview.html)
  - [ ] Add `key` to a dynamically generated data? (In case of an object, using the object id is better? (Because it's totally identical.))
    ```js
    {Numbers.list.map((number, i) =>
      <span key={i}>{number}</span>
    )}
    ```

### Styles
  - [ ] Use `StyleSheet.create`?

### Data Management
  - [ ] Chose the best one for the app? ([see more](http://www.reactnativeexpress.com/data))
  - [ ] Store necessary data on the local instead of fetching the data from the server? ([see more](http://www.reactnativeexpress.com/persistence))

### ENV
> create-react-appを使った場合、環境変数は.envに書いておくと特に設定しなくても読み込んでくれる。ただし、変数名の前にREACT_APP_をつけておく必要がある。
>
> 例外あり: https://create-react-app.dev/docs/advanced-configuration/