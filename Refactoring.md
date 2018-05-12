### Refactoring tools
- [react-codemod](https://github.com/reactjs/react-codemod)
  > With this, it seems you can bump react easily.
- [jscodeshift](https://github.com/facebook/jscodeshift)
- Instance Properties (ES2017)
  ```js
  class Buttons extends React.component {
    // before
    constructor(props) {
      super(props);
      this.state = { counter: 0 };
    }

    // after
    state = { counter: 0 };
    :
  }
  ```
  
