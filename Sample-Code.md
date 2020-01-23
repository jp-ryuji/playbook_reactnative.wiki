### Property initializer syntax (instance level property) and Event handler
- see more on [property initializer syntax](https://qiita.com/takaken/items/8375247778a51f5a42ff) and [this](https://github.com/jp-ryuji/my_react_js_tutorial/pull/1/commits/afce123db2f7384f913b7f4db3919f9d5f4efe9a) and [this](https://qiita.com/TsutomuNakamura/items/72d8cf9f07a5a30be048#%E8%A3%9C%E8%B6%B3-layout-%E3%82%B3%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%8D%E3%83%B3%E3%83%88%E3%81%AEbindthis-%E3%81%A8%E3%81%84%E3%81%86%E8%A8%98%E8%BF%B0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- Maybe [this one](https://reactjs.org/docs/handling-events.html) is the best?

```js
// https://app.pluralsight.com/player?course=react-js-getting-started&author=samer-buna&name=react-js-getting-started-m1&clip=1
class Button extends React.Component {
  // old syntax
  // constructor(props) {
  //   super(props);
  //   this.state = { counter: 0 };
  // }
  //
  // modern syntax
  state = { counter: 0 };

  handleClick = () => {
    // this === component instance

    // this.setState({
    //   counter: this.state.counter + 1
    // })

    // setState is asynchronous
    // this.setState((prevState) => {
    //   return {
    //     counter: prevState.counter + 1
    //   };
    // })

    this.setState((prevState) => ({
      counter: prevState.counter + 1
    }));
  };

  render() {
    return(
      <button onClick={this.handleClick}>
        {this.state.counter}
      </button>
    );
  }
}

ReactDOM.render(<Button />, mountNode);
```

### Event handler
> The `onClick` handler needs a function reference (without ()), not a function call (with ()).
 
> (5) の実装は、public class fields syntax というもので、@babel/plugin-proposal-class-properties が必要。
>
> [qiitaの参考記事](https://qiita.com/TsutomuNakamura/items/72d8cf9f07a5a30be048#%E8%A3%9C%E8%B6%B3-public-class-fields-syntax-%E3%81%AB%E3%82%88%E3%82%8Bbind-%E3%81%AE%E8%A8%98%E8%BC%89%E3%81%AE%E7%9C%81%E7%95%A5
)

> (2) の例は↓の記事参照
>
> [qiitaの参考記事](https://qiita.com/TsutomuNakamura/items/72d8cf9f07a5a30be048#%E8%A3%9C%E8%B6%B3-arrow-function-%E3%81%AB%E3%82%88%E3%82%8Bbind-%E3%81%AE%E8%A8%98%E8%BC%89%E3%81%AE%E7%9C%81%E7%95%A5)

> `props.<fn>` でアクセス可能のは、Functional component の中だから。Class-based component の場合は、`this.props.<fn>` となる。
  ```js
   // (1)
   // wrong（即時実行されてしまう）
   onClick={props.selectNumber(number)}

   // (2)
   // correct, but it creates a new function every time it's called.
   onClick={() => props.selectNumber(number)}
   onClick={(event) => props.selectNumber(number)} // ↑は、←と同じ。

   // (3)
   // correct, but it creates a new function every time it's called.（これは嘘では？）
   onClick={props.selectNumber(number).bind(this)}

   // (4)
   // better
   constructor(props) {
     super(props);

     this.onTitleChange = this.selectNumber.bind(this);
   }
     :
   onClick={props.selectNumber(number)}
   // props.selectNumber(number) ではなく this.onTitleChange が正しい気がするので要確認。
   // 何れにしても (5) を採用すれば良い。

   // (5)
   // better
   // public class fields syntax で bind を省略可能。
   handleClick = number => props.selectNumber(number);
   onClick={this.handleClick(number)}
   ```
   ```js
   // Although region is given to the function, it's not passed. It seems it's fine with props. 
   // https://github.com/StephenGrider/AdvancedReactNative/blob/master/jobs/screens/MapScreen.js
   state = {
     mapLoaded: false,
     region: {
       longitude: -122,
       latitude: 37,
       longitudeDelta: 0.04,
       latitudeDelta: 0.09
     }
   };

   onRegionChangeComplete = (region) => { // region is given
    this.setState({ region });
   }
    
   return (
     <View style={{ flex: 1 }}>
       <MapView
         region={this.state.region}
         style={{ flex: 1 }}
         onRegionChangeComplete={this.onRegionChangeComplete} // region is not passed
       />
     </View>
   );
   ```

### Initializing state
  ```js
  // ok (with a constructor), but not recommended
  constructor(props) {
    super(props);
    this.state = {};
  }

  // better (with a property initializer)
  state = {};
  ```

### Redux
You can test the following code [here](https://stephengrider.github.io/JSPlaygrounds/) ([video](https://www.udemy.com/the-complete-react-native-and-redux-course/learn/v4/t/lecture/5744882)).
> reducer should be immutable.
>
> reducer has the application's state.
>
> `state` (the first argument) is what the last time the reducer returned. 
>
> Whenever application state changes, a mapStateToProps function will rerun and pass in a new set of props or component which causes the component to render. (In short, state change -> new props)
```js
// `Action` is a JavaScript object that tells the reducer how to change its data. It should have a `type` property.
// `Reducer (in Store)` is a function that returns some data.
// `State (in Store)` is data for our app to use.
// `Store` is an object that holds the application's data.

const reducer = (state = [], action) => {
  switch (action.type) {
    case 'split_string':
      return action.payload.split('');
    case 'add_character':
      return [...state, action.payload];
    default:
      return state;
  }
};

const store = Redux.createStore(reducer);
store.getState();

const action = {
  type: 'split_string',
  payload: 'asdf'
};
store.dispatch(action);
store.getState();

const action2 = {
  type: 'add_character',
  payload: 'a'
};
store.dispatch(action2);
store.getState();
```

### JavaScript
- Arrow function (The following three are equivalent.)
```js
const mapStateToProps = state => {
  return { libraries: state.libraries };
};

const mapStateToProps = state => ({
  libraries: state.libraries
});

const mapStateToProps = state => (libraries: state.libraries);
```


### Links
- [Error message](https://github.com/jp-ryuji/ReactNativeReduxCasts_Auth/commit/beef51698b9b84e59db00c6792c2566c58fb1e66)
- [Login form with email and password](https://github.com/jp-ryuji/ReactNativeReduxCasts_Auth/commit/0943b6be60b6eacebcfa613624ebad41a2dc3c88)
- [Spinner](https://github.com/jp-ryuji/ReactNativeReduxCasts_Auth/commit/ba476a704bbe3dafc70c08fd425d9907d2f6538a)

---

- state
影響範囲が、そのコンポーネント内の時だけ使える。

---

```
// constructor 内で bind する例。
constructor(props) {
  super(props);
  this.state = {isToggleOn: true};
  this.handleClick = this.handleClick.bind(this);
}

handleClick() {
  this.setState(state => ({
    isToggleOn: !state.isToggleOn
  }));
}

onClick={this.handleClick}


// with experimental `public class fields syntax`. This syntax is enabled by default in Create React App.
handleClick = () => {
  ...
}

onClick={(e) => this.deleteRow(id, e)}
or
onClick={this.deleteRow.bind(this, id)} // bind 内の this は null で良い？

  
// `public class fields syntax` を使わない場合、callback の中で arrow function を使うことも出来る。
// 但し、この実装の問題は、このクラスが render されるたびに異なる callback が生成される。
// ほとんどの場合、これは問題ないが、この callback が props として下位のコンポーネントに渡される場合、
// re-render 回数が多くなる可能性がある。
// constructor の中で bind するか、class fields syntax を使うことが望ましい。
<button onClick={(e) => this.handleClick(e)}>



https://stackoverflow.com/questions/48571948/pros-and-cons-of-using-reacts-life-cycle-methods-in-arrow-function-format
life cycle mothods で arrow function は使うべきではない。
arrow function が呼び出されるたびに、新しいオブジェクトが生成される。
このことは、browser が同じエレメントを何度も生成する時に、同じ function を再利用することを妨げる。


https://github.com/facebook/react/issues/10810#issuecomment-332067094
arrow function はメソッドではなく、プロパティである。
よって、prototype 中には存在しない。
なので、browser の最適化が出来ない。
TypeScript や babel with class properties plugin で、arrow function properties がサポートされているが、全て methods で書くことを推奨する（そうすれば、全て prototype の中に存在する）。
もし、引数を渡されたりJSX element's propertyとして使われるなら、constructor で this.methodName = this.methodName.bind(this) して、shared prototype method の localバージョンを作れ。


https://reactarmory.com/answers/when-to-use-arrow-functions
arrow function は、function 内で this を再評価しない。これは、callback で渡された時にその挙動を予測しやすくする。
this は、receiver object になる。
つまり、obj.someMethod() とした時、someMethod 内の this の値は obj となる。someMethod がどこで定義されているかに関わらず。単に someMethod を呼んだ場合は、this は null になる。
- bind を使うことで this を強制することが出来る。
- function が arrow function の場合、this はそれが定義された場所の値に紐付けられる。

method を callback で呼んだ場合、それがどう呼ばれるかはわからず、よって this の値も分からない。
※arrow function を使わない限りは。

arrow function 内の this は、function 内外で同じである。
よって、arrow function を component’s render や lifecycle methods の中で使った場合、this.setState をそのまま使える。

render の中で arrow function を使うと、render は呼び出されるたびに新しい function object を生成する。
もし、props 経由で子コンポーネントに渡していると、PureComponent or shouldComponentUpdate に基づいた最適化は失敗する。


https://blog.usejournal.com/arrow-functions-are-disrupting-react-components-63662d35f97b


- constructor で this.someMethod = this.someMethod.bind(this); とするのを止めて、arrow function で定義する。
- render の中で callback で呼ぶのを止めて、参照を渡す（arrow function で定義している段階で this は固定化されているので、bind には null を渡しています。参照してもらったページでは onClick={this.deleteRow.bind(this, id)} という風に this を渡していますが）。

public class property syntax を使うと、state も以下のように定義出来ます。

  // old syntax
  constructor(props) {
    super(props);
    this.state = { counter: 0 };
  }
  
  // modern syntax
  state = { counter: 0 };
```