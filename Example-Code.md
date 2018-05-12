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