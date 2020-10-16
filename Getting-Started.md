### Getting Started

- Read through [The Basics](https://facebook.github.io/react-native/docs/getting-started.html) part.

### Tutorial
- [React Native Express](http://www.reactnativeexpress.com/)
  >  Exercises are included.
- [Navigation on authentication sample code](https://medium.com/the-react-native-log/building-an-authentication-flow-with-react-navigation-fb5de2203b5c) with [React Navigation](https://reactnavigation.org)
  - [Sample code](https://github.com/jp-ryuji/react-navigation-auth-flow/tree/work), forked from [here](https://github.com/spencercarli/react-navigation-auth-flow)
- [Basic Course on Udemy](https://www.udemy.com/the-complete-react-native-and-redux-course/learn/v4/overview)
  > I do recommend learning by video. It's more efficient than reading a book personally, especially for something that requires lots of views.
  > 
  > 16h in total. Speed up 1.5x or 2.0x if you can.
  - [Sample Code](https://github.com/StephenGrider/ReactNativeReduxCasts)
  - [Troubleshooting](https://rallycoding.com/blog/troubleshooting-react-native-startup/)
  - Contents
    - albums ([Official Sample Code](https://github.com/StephenGrider/ReactNativeReduxCasts/tree/master/albums) / [My Sample Code](https://github.com/jp-ryuji/ReactNativeReduxCasts_Albums))
      - props (children)
        - props is for parents to child communication （親コンポーネントから、子コンポーネントへ情報を渡すためのもの）
        - readonly
      - state, setState
        - state is for components internal record keeping
        - Only class components can access the state
        - Every time a component changes its state, React re-renders it (asynchronously).
      - State Life Cycle (e.g. `componentDidMount`, `componentWillUnmount`, `componentWillMount`)
      - Functional Component, Class Component (They should return one component)
        > Use a class component when `State`, `Refs`, `Lifecycle methods` and `Child functions (for performance)` are needed. Use a function component everywhere else.
        >
        > But with React Hooks, you can access `State` in functional components.
        - Function Component
          ```js
          // 以下を import する時は、以下のように大文字で始めること。react が提供するコンポーネントが小文字始まりなので、カスタムエレメントは大文字始まりで区別する。
          // import HelloWorld from 'HelloWorld/HelloWorld';

          function HelloWorld(props) {
            return <Text>Hello {props.name}</Text>
          end

          const HelloWorld = (props) => {
            return ( // 複数行に渡る場合は、return ( ... ) とする必要がある。
              <Text>Hello {props.name}</Text>
            );
            
            // The following is same as above.
            // return <Text>Hello {props.name}</Text>;

          };
          ```
        - Class Component
          ```js
          class HelloWorld extends React.Component {
            render() {
              return <Text>Hello {this.props.name}</Text>
            }
          }
          ```
      - key (with map)
      - Flexbox
        - `flex: 1`
    - auth ([Official Sample Code](https://github.com/StephenGrider/ReactNativeReduxCasts/tree/master/auth) / [My Sample Code](https://github.com/jp-ryuji/ReactNativeReduxCasts_Auth)) ☆ OK
      - Firebase
    - tech_stack ([Official Sample Code](https://github.com/StephenGrider/ReactNativeReduxCasts/tree/master/tech_stach) / [My Sample Code](https://github.com/jp-ryuji/ReactNativeReduxCasts_TechStack)) ★ Super good
      - [Redux Boilerplate](https://github.com/jp-ryuji/ReactNativeReduxCasts_TechStack/commit/1c721b08825020494d0a1e7f2d75c88f1fb6915e)
      - [connect](https://github.com/jp-ryuji/ReactNativeReduxCasts_TechStack/commit/d800fba56ea28a3ea54dd7e6c8fdeba8a96047d3)
      - [ListView / FlatList](https://github.com/jp-ryuji/ReactNativeReduxCasts_TechStack/commit/2d709d523d2957013ddeed8c8b809e953435298b)
      - [Calling Action Creators](https://github.com/jp-ryuji/ReactNativeReduxCasts_TechStack/commit/3747e9c5c78dc1e53a16e4c8633ea1db97680570)
    - manager ([Official Sample Code](https://github.com/StephenGrider/ReactNativeReduxCasts/tree/master/manager) / [My Sample Code](https://github.com/jp-ryuji/ReactNativeReduxCasts_Manager))
      - Login using [Redux](https://redux.js.org/) and [Redux Thunk](https://github.com/gaearon/redux-thunk) (with Spinner and Error) 
      - Firebase as a DataStore
      - CRUD
      - Send Text using [React Native Communications](https://github.com/anarchicknight/react-native-communications)
      - Navigation using [React Native Router](https://github.com/aksonov/react-native-router-flux)
        > Use [React Navigation](https://github.com/react-navigation/react-navigation) instead for a new project
      - Modal（Overlay） with confirmation

- [Advanced Course on Udemy](https://www.udemy.com/react-native-advanced/learn/v4/t/lecture/6837078?start=0)
  > [`Expo XDE`](https://expo.io/) is used in this course. But you might want to take a look at [`Expo Snack`](https://snack.expo.io/).
  >
  > With Expo, you can easily test your apps with real devices, which is recommended.
  - [Sample Code](https://github.com/StephenGrider/AdvancedReactNative)
  - Contents
    - swipe ([My Sample Code](https://github.com/jp-ryuji/AdvancedReactNative_Swipe))
      - React Native Elements
    - one-time-password
      - Google Cloud Functions
    - firebase-auth
      - [React Native Elements](https://github.com/react-native-training/react-native-elements)
    - jobs
      - tutorial (loading screen)
      - [facebook authentication (with Expo)](https://docs.expo.io/versions/v28.0.0/sdk/facebook) 
        - Redux
        - AsyncStorage (to save facebook token)
      - map
      - push notification
      - make/clear list (To make list, users like/dislike (swipe) a job)
      - fetch data (using indeed API)
      - navigation with [React Navigation](https://reactnavigation.org/)
        - Use v2 instead of v1 (v1 is used in the course)
        - [Alternatives](https://reactnavigation.org/docs/alternatives.html)
        - StackNavigator

- pluralsight

### Showcases
- https://github.com/ReactNativeNews/React-Native-Apps

### References
https://facebook.github.io/react-native/docs/getting-started.html
> You should check out `Components`.

### Useful tools
- [Expo](https://expo.io/)
  - Expo provides some common features, such as [facebook authentication](https://docs.expo.io/versions/latest/sdk/facebook) and [map](https://docs.expo.io/versions/latest/sdk/map-view), with small amount of code.
  - [Docs](https://docs.expo.io/versions/v28.0.0/)
  - There's also Expo client.
- [Expo Snack](https://snack.expo.io/)
- [Genymotion](https://www.genymotion.com/) (Android app emulator (Free for personal use))
  - Better to use a mobile device instead of Genymotion. It's handy though.
  - Setting up Genymotion with Expo: https://docs.expo.io/versions/latest/workflow/genymotion
  - Make sure creating a proper Android version of a virtual device, such as 5.0 or higher, as of June in 2018.
- [Storybook](https://github.com/storybooks/storybook)
  - [Storybook for React Native](https://github.com/storybooks/storybook/tree/master/app/react-native)
  - [React Native components gallery](http://necolas.github.io/react-native-web/storybook/?selectedKind=Components&selectedStory=CheckBox&full=0&addons=0&stories=1&panelRight=0)
  - [Storybook Examples](https://storybook.js.org/examples/)

## UIKit

- [React Native Elements](https://github.com/react-native-training/react-native-elements)
- [NativeBase](https://github.com/GeekyAnts/NativeBase)
- [React Native Material Design](https://github.com/react-native-material-design/react-native-material-design)
- [React Native Material Kit](https://github.com/xinthink/react-native-material-kit)

> See: https://www.quora.com/What-is-the-best-UI-Kit-for-react-native

- [Office UI Fabric](https://developer.microsoft.com/en-us/fabric)

### Libraries

- [Awesome React Native](http://www.awesome-react-native.com/)
- [npm](https://www.npmjs.com/search?q=react-native&page=1&ranking=optimal)

### Prettier

### ESlint
https://github.com/facebook/react-native/blob/master/.eslintrc
- [ESLint + Sublime Text 3](https://www.udemy.com/the-complete-react-native-and-redux-course/learn/v4/t/lecture/5744876?start=15)
- [ESLint + VSCode](https://www.udemy.com/the-complete-react-native-and-redux-course/learn/v4/t/lecture/5744878?start=15)

### Flexbox

### Redux
> Redux is for having a single store of data that the app can share throughout it. (In other words, Redux manages the `state`.)
>
> Redux is most useful for larger complex apps.
- [Explanation](https://qiita.com/clocker/items/331f20c02cc0d01be062)
- [Combine Reducers](https://github.com/reactjs/redux/blob/master/docs/api/combineReducers.md)

### Debug
- [Official Site](https://facebook.github.io/react-native/docs/debugging.html)
```
Cmd - D
or
debugger;
```

### [Performance](https://facebook.github.io/react-native/docs/performance.html)

### Style guides
- https://www.nearform.com/blog/react-living-style-guides/