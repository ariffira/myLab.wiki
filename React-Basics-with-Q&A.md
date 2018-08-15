In short, React is a descriptive JS library to make nice and smart UI for us. It explain the View.
Who made it? Facebook 📦 lol

Our outlines to learn:

* Components
* State
* Props
* LifeCycle
* Event handling 

**Q 01: What is this code about? html or string?**

`const element = <h1>I am a Programmer!</h1>;`

**Q 02: What is wrong in this code?**

```
class App extends React.Component {
   render() {
      return (
         <div>
            <h1>{i == 1 ? 'I have some data' : 'I have nothing'}</h1>
         </div>
      );
   }
}
```

**Q3: How I can use this style for the text?**

```
    render() {
      var someStyle= {
         fontSize: 100,
         color: Blue
      }
      return (
         <div>
            <h1>My Text Here</h1>
         </div>
      );
   }
```

**1. Components**

Components are 2 types: Dumb and Container/ some say Function and Class

Examples are:

Function Component: (jsx format)

```
const TestComponent = (prop) => {
    return(
       //something
   );
}
```
Class Component: (no jsx format, react will do it)

```
class TestComponent extends React.Component {
   render() {
    return(
       //something
   );
  }
}
```

> Component name must be Capital letter to avoid html tag duplicate problem or bugs
> Like <Input/> is react but <input/> is html

**Answer 1, 2, 3:**

* jsx
* declare var i
* style={someStyle}

**Q 04: What is wrong here? and what will be the result?**

```
function myName(props) {
  return <h1>My Name is: {this.props.name}</h1>;
}
const element = <myName name="Mohammad" />;
ReactDOM.render(
  element,
  document.getElementById('root')
);
```

**Q 05: Which line is wrong here?**

```
this.state.comment = 'Stefan';
this.setState({comment: 'Stefan'});
```

**Q06: Which one is correct? what we called them?**

```
1. componentDidMount();
2. componentWillMount();
3. componentCanMount();
4. componentWillReceiveProps();
```

**Answer Q04, 05, 06:**

* Components starts with Capital letter and no this.props as it is function component.
* line one, always update with setState() not manually
* 1,2,4 life cycle methods

**Q07: What is missing here?**

```
  constructor(props) {
    super(props);
    this.state = {
         value: ''
    };
  }

  handleChange(event) {
    this.setState({value: event.target.value});
  }
```

**Answer Q07:**
* this.handleChange = this.handleChange.bind(this);









