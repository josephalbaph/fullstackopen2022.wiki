# Introduction to React

## Docker node

```sh
mkdir react/fullstackopen
cd react/fullstackopn

docker run -dit -p"3000:3000" -p"3001:3001" -v"$(pwd)/work:/work" -w /work --name fullstackopen node:16 /bin/
docker exec -it fullstackopen bash
```

## Part1

* Create an application called part1 and navigate to its directory.

```
npx create-react-app part1
cd part1
```

* The application is run as follows

```
npm start
```

localhost port 3000 with the address http://localhost:3000

![1e](https://user-images.githubusercontent.com/65155038/157430324-3c525eac-d3b8-46ac-9391-51c2cb6857c2.png)

* Edit src/index.js 

```
import ReactDOM from 'react-dom'
import App from './App'

ReactDOM.render(
  <App />,
  document.getElementById('root')
)
```

* Edit src/App.js
```
const App = () => (
  <div>
    <p>Hello world</p>
  </div>
)

export default App
```

* Delete  App.css, App.test.js, index.css, logo.svg, setupTests.js and reportWebVitals.js 

## Component

App.js defines React component named App. 

index.js renders App component into div-element 'root' defined in the file public/index.html

```
ReactDOM.render(<App />, document.getElementById('root'))
```

App.js

```
const App = () => (
  <div>
    <p>Hello world</p>
  </div>
)
```

The component is defined as a JavaScript function. 

```
() => (
  <div>
    <p>Hello world</p>
  </div>
)
```

assigned to a constant variable App:

```
const App = ...
```

ECMAScript 6, also called ES6.

```
const App = () => {
  return (
    <div>
      <p>Hello world</p>
    </div>
  )
}
```

Modify App.js

```
const App = () => {
  const now = new Date()
  const a = 10
  const b = 20

  console.log('Hello from component')

  return (
    <div>
      <p>Hello world, it is {now.toString()}</p>
      <p>
        {a} plus {b} is {a + b}
      </p>
    </div>
  )
}
```

Any JavaScript code within the curly braces is evaluated and the result of this evaluation is embedded into the defined place in the HTML produced by the component.

## JSX

The layout of React components is mostly written using JSX. 
Under the hood, JSX returned by React components is compiled into JavaScript.

After compiling, our application looks like this:
```
const App = () => {
  const now = new Date()
  const a = 10
  const b = 20
  return React.createElement(
    'div',
    null,
    React.createElement(
      'p', null, 'Hello world, it is ', now.toString()
    ),
    React.createElement(
      'p', null, a, ' plus ', b, ' is ', a + b
    )
  )
}
```

The compiling is handled by Babel. 

Projects created with create-react-app are configured to compile automatically. 

JSX requires every tag needs to be closed. 

For example, newline in HTML can be
```
<be>
```

In JSX, the tag needs to be closed:
```
<br />
```

## Multiple components

Modify the file App.js

```
const Hello = () => {
  return (
    <div>
      <p>Hello world</p>
    </div>
  )
}

const App = () => {
  return (
    <div>
      <h1>Greetings</h1>
      <Hello />
    </div>
  )
}
```

A component can be used multiple times:

```
const App = () => {
  return (
    <div>
      <h1>Greetings</h1>
      <Hello />
      <Hello />
      <Hello />
    </div>
  )
}
```

## props: passing data to components

data is passed to components using props.

Modify Hello as follows

```
const Hello = (props) => {
  return (
    <div>
      <p>Hello {props.name}</p>
    </div>
  )
}
```

The props are defined as follows:

```
const App = () => {
  return (
    <div>
      <h1>Greetings</h1>
      <Hello name="George" />
      <Hello name="Daisy" />
    </div>
  )
}
```

There can be an arbitrary number of props and their values can be "hard coded" strings or results of JavaScript expressions. 

If the value of the prop is achieved using JavaScript it must be wrapped with curly braces.

Modify component Hello to use two props:

```
const Hello = (props) => {
  return (
    <div>
      <p>
        Hello {props.name}, you are {props.age} years old
      </p>
    </div>
  )
}

const App = () => {
  const name = 'Peter'
  const age = 10

  return (
    <div>
      <h1>Greetings</h1>
      <Hello name="Maya" age={26 + 10} />
      <Hello name={name} age={age} />
    </div>
  )
}
```

The props sent by the component App are the values of the variables, the result of the evaluation of the sum expression and a regular string.

## Some notes

The console should always be open. If the browser reports errors, you should instead try to understand the cause of the error and, for example, go back to the previous working state:

![2a](https://user-images.githubusercontent.com/65155038/157438292-b5e44dfa-5f7b-4f53-98da-94af232c17f6.png)

In React it is possible and worthwhile to write console.log() commands (which print to the console) within your code.

React component names must be capitalized. If you try defining a component as follows

```
const footer = () => {
  return (
    <div>
      greeting app created by <a href="https://github.com/mluukkai">mluukkai</a>
    </div>
  )
}
```
and use it like this
```
const App = () => {
  return (
    <div>
      <h1>Greetings</h1>
      <Hello name="Maya" age={26 + 10} />
      <footer />
    </div>
  )
}
```
the page is not going to display the content defined within the Footer component, and instead React only creates an empty footer element, i.e. the built-in HTML element instead of the custom React element of the same name. 

If you change the first letter of the component name to a capital letter, then React creates a div-element defined in the Footer component, which is rendered on the page.

Note that the content of a React component (usually) needs to contain one root element. If we, for example, try to define the component App without the outermost div-element:

```
const App = () => {
  return (
    <h1>Greetings</h1>
    <Hello name="Maya" age={26 + 10} />
    <Footer />
  )
}
```

the result is an error message.

![3c](https://user-images.githubusercontent.com/65155038/157438542-03298e55-b819-4b73-a74d-cda912380731.png)

Using a root element is not the only working option. An array of components is also a valid solution:

```
const App = () => {
  return [
    <h1>Greetings</h1>,
    <Hello name="Maya" age={26 + 10} />,
    <Footer />
  ]
}
```

However, when defining the root component of the application this is not a particularly wise thing to do, and it makes the code look a bit ugly.

Because the root element is stipulated, we have "extra" div-elements in the DOM-tree. This can be avoided by using fragments, i.e. by wrapping the elements to be returned by the component with an empty element:

```
const App = () => {
  const name = 'Peter'
  const age = 10

  return (
    <>
      <h1>Greetings</h1>
      <Hello name="Maya" age={26 + 10} />
      <Hello name={name} age={age} />
      <Footer />
    </>
  )
}
```

# Exercises 1.1.-1.2.

Exercises are submitted through GitHub and by marking completed exercises in the submission application.

One very functional file structure for the submission repository is as follows:
```
part0
part1
  courseinfo
  unicafe
  anecdotes
part2
  phonebook
  countries
```

### Docker workspace

```
mkdir ~/react/fullstackopen_exercises
cd ~/react/fullstackopen_exercises

docker run -dit -v ${PWD}/work:/work -w /work -p 4002:3000 -p 4003:3001 --name exercises node:16 /bin/sh

docker exec -it exercises bash
```

### setup directories
```
mkdir part1
mkdir part2
cd part1
```

## 1.1: course information, step1

Use create-react-app to initialize a new application. 

```
npx create-react-app courseinfo
cd courseinfo
```

Modify index.js to match the following

```
import ReactDOM from 'react-dom'
import App from './App'

ReactDOM.render(
  <App />, 
  document.getElementById('root')
)
```

App.js 
```
const App = () => {
  const course = 'Half Stack application development'
  const part1 = 'Fundamentals of React'
  const exercises1 = 10
  const part2 = 'Using props to pass data'
  const exercises2 = 7
  const part3 = 'State of a component'
  const exercises3 = 14

  return (
    <div>
      <h1>{course}</h1>
      <p>
        {part1} {exercises1}
      </p>
      <p>
        {part2} {exercises2}
      </p>
      <p>
        {part3} {exercises3}
      </p>
      <p>Number of exercises {exercises1 + exercises2 + exercises3}</p>
    </div>
  )
}

export default App
```

Delete App.css, App.test.js, index.css, logo.svg, setupTests.js, reportWebVitals.js.

```
cd src
rm App.css App.test.js index.css logo.svg setupTests.js reportWebVitals.js
```

Refactor the code so that it consists of three new components: Header, Content, and Total. 

```
// Refactor the code so that it consists of three new components: Header, Content, and Total. 


const Header = (props) => (
    <h1>{props.course}</h1>
)

const Content = (props) => (
  <div>
      <p>
        {props.part1} {props.exercises1}
      </p>
      <p>
        {props.part2} {props.exercises2}
      </p>
      <p>
        {props.part3} {props.exercises3}
      </p>
  </div>
)

const Total = (props) => (
    <p>
      Number of exercises{' '}
      {props.exercises1 + props.exercises2 + props.exercises3}
    </p>
)

const App = () => {
  const course = 'Half Stack application development'
  const part1 = 'Fundamentals of React'
  const exercises1 = 10
  const part2 = 'Using props to pass data'
  const exercises2 = 7
  const part3 = 'State of a component'
  const exercises3 = 14

  return (
    <div>
      <Header course={course} />
      <Content 
        part1={part1} exercises1={exercises1}
        part2={part2} exercises2={exercises2}
        part3={part3} exercises3={exercises3}
      />
      <Total
        exercises1={exercises1} exercise21= {exercises2} exercises3={exercises3}
      />
    </div>
  )
}

export default App
```

run the command in the root of the project.
```
rm -rf .git 
```

1.2: course information, step2
Refactor the Content component so that it does not render any names of parts or their number of exercises by itself. Instead it only renders three Part components of which each renders the name and number of exercises of one part.

const Content = ... {
  return (
    <div>
      <Part .../>
      <Part .../>
      <Part .../>
    </div>
  )
}
Our application passes on information in quite a primitive way at the moment, since it is based on individual variables. This situation will improve soon.