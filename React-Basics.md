In short, React is a descriptive JS library to make nice and smart UI for us. It explain the View.
Who made it? Facebook 📦 lol

Our outlines to learn:

* Components
* State
* Props
* LifeCycle
* Event handling 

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

> Component name must be Capital letter to avoid html tag duplicate problem or bugs
> Like <Input/> is react but <input/> is html




