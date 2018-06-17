### Property initializer (instance level property) and Event handler
```js
// https://app.pluralsight.com/player?course=react-js-getting-started&author=samer-buna&name=react-js-getting-started-m1&clip=1
class Button extends React.Component {
  // constructor(props) {
  //   super(props);
  //   this.state = { counter: 0 };
  // }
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
  ```js
   // wrong
   onClick={props.selectNumber(number)}

   // correct, but it creates a new function every time it's called.
   onClick={() => props.selectNumber(number)}

   // correct, but it creates a new function every time it's called.
   onClick={props.selectNumber(number).bind(this}

   // better
   constructor(props) {
     super(props);

     this.onTitleChange = this.selectNumber.bind(this);
   }
     :
   onClick={props.selectNumber(number)}

   // better
   handleClick = number => props.selectNumber(number);
   onClick={this.handleClick(number)}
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