# Easy App Tutorial based on React and Redux
### Initial Steps:
**1. Node js intallation:**

`node -v` //if shows version than ok if not 

`sudo apt-get update´

`curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -`  //setup_versionNumber

´sudo apt-get install nodejs`

**2. Npm install (normally its installed with nodejs)**
`npm -v` 

`npm i -g npm` //if nodejs is not installed

**3. Create a directory like react-redux-fetch or anything you like and inside that directory do this:**

`create-react-app .` // if u are not inside client then:  `create-react-app DirectoryName/. `

// if react not installed then 

`npm i -g create-react-app` //install react globally

So now we have installed our new React APP where we will use Redux and Fetch data from API and show them and also post them.;) cool. lets install redux and react-redux to connect redux with react.

`npm i --save redux react-redux`

****Start your coding part now: (happy hacking 😋 )****
**Step 01: **
delete unnecessary logo, css etc from react if you dont need it (optional)
**Step 02: **
Create a component inside src in component directory as `src/components/Posts.js`
Put this data inside Posts.js. 

```
 import React, { Component } from 'react';

 class Posts extends Component {
     render() {
       return (
       <div>
         Posts Data from Fetch API here
       </div>
     );
   }
}

export default Posts;
```

**add this Posts component inside your App.js inside render method: `<Posts />`**

**Answer me why In below code we import React and then { Component} in different way???**

**Answer**: 

React is a Default export and Component is a Named export.
Means 1 module can have 1 default but many named export and default one you can give any name but named can not.

as example:

`import React from 'react' // you can give any name for React as it is default export`

`import {Component} from 'react' // Component is named export and fixed name`


Now why redux important as a short example:
you have a state which keeps clickInfo as you click on the button. How would you track them?

```
var state = {
  clickInfo: 'no',
}
````
When clicked or updates:

`var state.clickInfo = 'yes'`

So, when you have states that you can not predict or control or send easily one components to another you need something to handle them for you. Redux one of them like flux. It is library that can help us tracking the state. Redux holds up the state within a single location. Also with Redux the logic for fetching and managing the state lives outside React. 

**Step 02: The Store (the bookstore lol)**

create a file first as: `src/store.js`
You can give any name you like. Store is easy to understand as we are making a Store to collect our states from it. Store will have all reducers(which will be our librarian who takes book for us) in it.

To create a Store we need import createStore method from redux. 
See here:

```
import { createStore } from "redux"; // we import redux method createStore
const store = createStore(someReducer); //it can take 1 reducer to create the store
export default store;
```
Now we will create a reducer for our store. Lets create a js file `reducers/index.js` and it will be root of all reducers later. 

A reducer is just a Javascript function. A reducer takes two parameters: the current state and an action. In plain React the local state changes in place with setState. In Redux you cannot do that. It will create state for you and update them.

** example simple reducer taking state and action: create this `src/reducers/index.js`
 
```
const rootReducer = (state, action) => state; // I call it rootReducer which will have all reducers in it in future
export default rootReducer;
```

Now Update your store.js file as below code:

```
import { createStore } from "redux";
// we create a reducers/index.js file as common reducer file and give a name for it as rootReducer means a root for all reducers, but now we do not have it yet.
import rootReducer from "./reducers/index"; 
const store = createStore(rootReducer); // our createStore() takes rootReducer in it and create a store for us.
export default store; // finally we export our store, which does not have anything yet
```
Here the state comes from reducers which we will store.

**Step 03: The reducer (who create the books/state)**

Now we will update our reducer little bit from the upper code which has initial state and items array in it which is empty yet. We will keep our fetched value here soon.

** example simple reducer taking the initial state and actions: create this `src/reducers/index.js`
 
```
const initialState = {
  items: []
};
const rootReducer = (state = initialState, action) => state;
export default rootReducer;
```

What this passing? nothing just empty array.

Only way to change the state is by sending a signal to the store.This signal is an action. “Dispatching an action” is the process of sending out a signal.

**Step 04: The Actions (buy/take/read the book)**

Now, how do you change an immutable state? You won’t. The resulting state is a copy of the current state plus the new data. Redux Action will do this for us.
**_Redux actions are nothing more than Javascript objects_**

Now create actions as: `src/actions/postActions.js` // this post action will have all actions creator function or JavaScript function as action to do some cool stuffs for reducer.

Initially our postAction is like below:

```
export const fetchPosts = posts => ({ 
       type: "FETCH_POSTS", // action type which must be unique name and capital letter to avoid duplication
       payload: posts // payload is something where we will keep data or info, you could give any name like data/myValue
});
```

Here, **type **is just a String with capital letter. The reducer will use that string to determine how to calculate the next state. For String typos and duplicates problem, it’s better to have action types declared as **constants**.

**Step 05: Actions Types**

create a file `src/actions/types.js` // i create a separate file for actions type for simplicity 

```
export const FETCH_POSTS = 'FETCH_POSTS';
```
Ok, now I can import this types.js into my postAction as:

```
import { FETCH_POSTS } from '../actions/types';
export const fetchPosts = posts => ({ 
       type: "FETCH_POSTS", // action type which must be unique name and capital letter to avoid duplication
       payload: posts // payload is something where we will keep data or info, you could give any name like data/myValue
});
```

> _change the state in Redux we need to dispatch an action_

**Step 06: React-redux and connect**

**Connect from react-redux:**

* the mapStateToProps function: connects a part of the Redux state to the props of a React component
* the mapDispatchToProps function: connects Redux actions to React props. This way a connected React component will be able to dispatch actions

**Step 07: Provider (librarian or postman or Wrapper)**
To start off connecting Redux with React using Provider. Provider wraps up your React application and makes it aware of the entire Redux’s store. Redux the store manages everything. React must talk to the store for accessing the state and dispatching actions.

Do like this: src/App.js

```
import React, { Component } from 'react';
import { Provider } from 'react-redux';
import Posts from './components/Posts';
import PostForm from './components/Postform';
import store from './store';

class App extends Component {
  render() {
    return (
      <Provider store={store}>
        <div className="App">
          <header className="App-header">
            <h1 className="App-title">Redux-React Test Example by Ariful</h1>
          </header>
          <PostForm />
          <hr />
          <Posts />
        </div>
      </Provider>
    );
  }
}

export default App;

```

**src/store.js**

```
import { createStore, applyMiddleware, compose } from 'redux';
import thunk from 'redux-thunk';
import rootReducer from './reducers';

const initialState = {};

const middleware = [thunk];

const store = createStore(
  rootReducer,
  initialState,
  compose(
    applyMiddleware(...middleware),
    window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
  )
);

export default store;

```

**src/components/Posts.js**

```
import React, { Component } from 'react';
import PropTypes from 'prop-types';
import { connect } from 'react-redux';
import { fetchPosts } from '../actions/postActions';

class Posts extends Component {
  componentWillMount() {
    this.props.fetchPosts();
  }

  componentWillReceiveProps(nextProps) {
    if (nextProps.newPost) {
      this.props.posts.unshift(nextProps.newPost);
    }
  }

  render() {
    const postItems = this.props.posts.map(post => (
      <div key={post.id}>
        <h3>{post.title}</h3>
        <p>{post.body}</p>
      </div>
    ));
    return (
      <div>
        <h1>Posts</h1>
        {postItems}
      </div>
    );
  }
}

Posts.propTypes = {
  fetchPosts: PropTypes.func.isRequired,
  posts: PropTypes.array.isRequired,
  newPost: PropTypes.object
};

const mapStateToProps = state => ({
  posts: state.posts.items,
  newPost: state.posts.item
});

export default connect(mapStateToProps, { fetchPosts })(Posts);

```

**src/components/PostForm.js**

```
import React, { Component } from 'react';
import PropTypes from 'prop-types';
import { connect } from 'react-redux';
import { createPost } from '../actions/postActions';

class PostForm extends Component {
  constructor(props) {
    super(props);
    this.state = {
      title: '',
      body: ''
    };

    this.onChange = this.onChange.bind(this);
    this.onSubmit = this.onSubmit.bind(this);
  }

  onChange(e) {
    this.setState({ [e.target.name]: e.target.value });
  }

  onSubmit(e) {
    e.preventDefault();

    const post = {
      title: this.state.title,
      body: this.state.body
    };

    this.props.createPost(post);
  }

  render() {
    return (
      <div>
        <h1>Add Post</h1>
        <form onSubmit={this.onSubmit}>
          <div>
            <label>Title: </label>
            <br />
            <input
              type="text"
              name="title"
              onChange={this.onChange}
              value={this.state.title}
            />
          </div>
          <br />
          <div>
            <label>Body: </label>
            <br />
            <textarea
              name="body"
              onChange={this.onChange}
              value={this.state.body}
            />
          </div>
          <br />
          <button type="submit">Submit</button>
        </form>
      </div>
    );
  }
}

PostForm.propTypes = {
  createPost: PropTypes.func.isRequired
};

export default connect(null, { createPost })(PostForm);
```

**src/actions/types.js**

```
export const FETCH_POSTS = 'FETCH_POSTS';
export const NEW_POST = 'NEW_POST';
```

**src/actions/postActions.js**

```
import { FETCH_POSTS, NEW_POST } from './types';

export const fetchPosts = () => dispatch => {
  fetch('https://jsonplaceholder.typicode.com/posts')
    .then(res => res.json())
    .then(posts =>
      dispatch({
        type: FETCH_POSTS,
        payload: posts
      })
    );
};

export const createPost = postData => dispatch => {
  fetch('https://jsonplaceholder.typicode.com/posts', {
    method: 'POST',
    headers: {
      'content-type': 'application/json'
    },
    body: JSON.stringify(postData)
  })
    .then(res => res.json())
    .then(post =>
      dispatch({
        type: NEW_POST,
        payload: post
      })
    );
};

```

**src/reducers/index.js**

```
import { combineReducers } from 'redux';
import postReducer from './postReducer';

export default combineReducers({
  posts: postReducer
});
```

**src/reducers/postReducer.js**

```
import { FETCH_POSTS, NEW_POST } from '../actions/types';

const initialState = {
  items: [],
  item: {}
};

export default function(state = initialState, action) {
  switch (action.type) {
    case FETCH_POSTS:
      return {
        ...state,
        items: action.payload
      };
    case NEW_POST:
      return {
        ...state,
        item: action.payload
      };
    default:
      return state;
  }
}
```

So now we will do some design stuffs for cool look ;)

`npm i --save reactstrap `

`npm i --save bootstrap`

`import 'bootstrap/dist/css/bootstrap.min.css';`

**Files you can check: **
> https://reactstrap.github.io/
> https://jsonplaceholder.typicode.com/

Thanks all.






























