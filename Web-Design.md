<details>
<summary>CSS</summary>

## Web Design Basics
![css-box-model](https://cl.ly/ab1572/Image%202019-03-30%20at%207.05.17%20PM.png)
![typography](https://cl.ly/91875b/Image%202019-03-30%20at%207.18.15%20PM.png)
![colors](https://cl.ly/bba95b/Image%202019-03-30%20at%207.18.50%20PM.png)
![images](https://cl.ly/13a29f/Image%202019-03-30%20at%207.18.59%20PM.png)
![icons](https://cl.ly/a2455c/Image%202019-03-30%20at%207.19.08%20PM.png)
![spacing-layout](https://cl.ly/334d47/Image%202019-03-30%20at%207.19.17%20PM.png)

## Creating your Project
![define](https://cl.ly/220937/Image%202019-03-30%20at%207.22.34%20PM.png)
![plan](https://cl.ly/78731c/Image%202019-03-30%20at%207.22.54%20PM.png)
![default-style](https://cl.ly/8d921b/Image%202019-03-30%20at%207.26.21%20PM.png)

## Breakpoints
![breakpoints](https://cl.ly/d322a6/Image%202019-03-30%20at%208.13.59%20PM.png)
![breakpoint-css](https://cl.ly/50b3aa/Image%202019-03-30%20at%208.14.30%20PM.png)

</details>

<details>
<summary>React</summary>

## Overview
![components](https://cl.ly/f6b899/Image%202019-03-30%20at%2011.29.32%20PM.png)
![inheritance](https://cl.ly/0a29d2/Image%202019-03-30%20at%2011.29.56%20PM.png)
![state](https://cl.ly/54bfb3/Image%202019-03-30%20at%2011.30.23%20PM.png)
![this-set-state](https://cl.ly/dd643d/Image%202019-03-30%20at%2011.30.38%20PM.png)
![this-set-state-2](https://cl.ly/997306/Image%202019-03-30%20at%2011.30.58%20PM.png)
![props](https://cl.ly/c08bf6/Image%202019-03-30%20at%2011.31.25%20PM.png)
![lifecycle-methods](https://cl.ly/a8f88f/Image%202019-03-30%20at%2011.31.46%20PM.png)


## Theory
![classes](https://cl.ly/778b49/Image%202019-03-17%20at%2010.10.51%20PM.png)
![animal-class](https://cl.ly/2bd793/Image%202019-03-17%20at%2010.12.17%20PM.png)
![lion-extend-animal](https://cl.ly/72234e/Image%202019-03-17%20at%2010.12.55%20PM.png)
![bear-extend-animal](https://cl.ly/7f4aa2/Image%202019-03-17%20at%2010.13.22%20PM.png)
![instances](https://cl.ly/5367e3/Image%202019-03-17%20at%2010.14.00%20PM.png)
![DOM](https://cl.ly/a7b942/Image%202019-03-18%20at%2010.44.51%20PM.png)

## Lifecycle Methods
![component-did-mount](https://cl.ly/7398fb/Image%202019-03-22%20at%2010.01.59%20PM.png)
![component-will-unmount](https://cl.ly/62a7e0/Image%202019-03-22%20at%2010.02.35%20PM.png)


## Promises
![resolve](https://cl.ly/ef50ea/Image%202019-03-30%20at%2011.23.00%20PM.png)
![reject](https://cl.ly/ca8d76/Image%202019-03-30%20at%2011.23.11%20PM.png)

## React Router
![code](https://cl.ly/eb3104/Image%202019-03-30%20at%2011.18.22%20PM.png)
![npm-install](https://cl.ly/1f99f5/Image%202019-03-30%20at%2011.18.46%20PM.png)
![link](https://cl.ly/1c466d/Image%202019-03-30%20at%2011.20.52%20PM.png)
![props-children](https://cl.ly/232f12/Image%202019-03-30%20at%2011.28.04%20PM.png)
![header-file](https://cl.ly/fce509/Image%202019-03-30%20at%2011.28.29%20PM.png)
![summary](https://cl.ly/1ba4d0/Image%202019-03-30%20at%2011.28.55%20PM.png)

## Getting Started
![package-json](https://cl.ly/9ed0c5/Image%202019-03-31%20at%2010.51.23%20AM.png)


## Looping through data

```js
import React, { Component } from 'react';
import PROJECTS from './data/projects';

class Project extends Component {
  render() {
    const { title, image, description, link } = this.props.project;
    return (
      <div style={{display: 'inline-block', width: 300, margin: 10}}>
        <h3>{title}</h3>
        <img src={image} alt='profile' style={{ width: 200, height: 120}}/>
        <p>{description}</p>
        <a href={link}>{link}</a>
      </div>
    )
  }
}

class Projects extends Component {
  render() {
    return (
      <div>
        <h2>Highlighted Projects</h2>
        <div>
          {
            PROJECTS.map(project => {
              return (
                <Project key={project.id} project={project}/>
              );
            })
          }
        </div>
      </div>
    )
  }
}

export default Projects;
```


## Class

``` js
class Animal {
  constructor(name, age) {
    this.name = name;
    this.age  = age;
  }

  speak() {
    console.log('I am', this.name, 'and I am', this.age, 'years old');
  }
}

const animal1 = new Animal('Simba', 3);
animal1.speak();
console.log(animal1);
```

## Class Extends 
```js
class Lion extends Animal {
  constructor(name, age, furColor, speed) {
    // Inherit name, age proprties from Animal Class
    super(name, age);

    this.furColor = furColor;
    this.speed    = speed;
  }

  roar() {
    console.log('Roooaar!', this.furColor, 'fur, and I can run', this.speed, 'miles an hour');
  }
}

const lion1 = new Lion('Mufasa', 20, 'golden', 25);
lion1.speak();
lion1.roar();
console.log(lion1);
```

## State
![state](https://cl.ly/74ca3f/Image%202019-03-17%20at%2010.28.04%20PM.png)
![setState-toggle](https://cl.ly/72c0c1/Image%202019-03-17%20at%2010.36.09%20PM.png)
![cleaner-way](https://cl.ly/a67c3d/Image%202019-03-17%20at%2010.45.17%20PM.png)
![wrong-way](https://cl.ly/1d6ca6/Image%202019-03-17%20at%2010.38.35%20PM.png)
![wrong-way-2](https://cl.ly/cf568a/Image%202019-03-17%20at%2010.39.24%20PM.png)
![right-way](https://cl.ly/10c466/Image%202019-03-17%20at%2010.38.45%20PM.png)
![right-way-2](https://cl.ly/d68d5b/Image%202019-03-17%20at%2010.39.03%20PM.png)
![recalls-render](https://cl.ly/c315c6/Image%202019-03-17%20at%2010.39.49%20PM.png)

## React Directory Structure
![react](https://cl.ly/b1d84e/Image%202019-03-17%20at%2010.06.40%20PM.png)

## src/index.js
```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';

ReactDOM.render(<App/>, document.getElementById('root'));
```

## src/App.js
```js
import React, { Component } from 'react';

class App extends Component {
    render() {
        return (
            <div>
                <h1>Hello!</h1>
                <p>My name is Ben. I'm a software engineer.</p>
                <p>I'm always looking forward to working on meaningful projects.</p>
            </div>
        )
    }
}

export default App;
```

</details>