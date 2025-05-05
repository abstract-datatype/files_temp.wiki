# What is React ? 

- React is an open-source JavaScript library developed by Facebook (now Meta)
- Used for building fast, complex and interactive user interfaces (UI).
- Component based rendering making the UI development more modular


we can build simple UI using html, css and js but when it comes to complex sites where a lot of things are happening then react is a far better choice.

## Why to use React over Vanilla JS ?

- Virtual DOM --> react uses a concept called Virtual DOM which make only the necessary changes in the DOM Tree instead of chainging the entire DOM as is the case in JS.
- Reusability --> using component based rendering avoids repetitive code thus improving performance and speed
- Developer Experience --> using JSX + Devtools it is easier to write code and debug


# 01 BasicSetup 

- NodeJS --> we need Nodejs to support npm packages can be downlaoded from the given link
- VSCode or any IDE of your choice (I am using VSCode for this presentation)
  
- To setup a React Project earlier create-react-app (CRA) tool was used but now this is deprecated due to maintainability and scalability issues we can use alternative tools like  vite, parcel etc 

I am using vite for this presentation as it is the most commonly used and recommendned tool 

here are the setup steps to build a simple project using vite

![alt text](image.png)

Project name should not contain any special character or whitespaces but can contain undersocre(_) and hyphen(-)

cd into the given folder

npm i to install dependencies

# Folder Structure

- **node_modules** --> contains all the external dependencies / npm packages that our project needs. This is managed automatically by npm install. Do not edit anything inside this folder.
- **public folder** -->  contains all public static assets like images, icons etc. 
- **package.json** --> it contains metadata about our project like:  dependencies , dev dependencies and scripts   (can install other dependencies by using npm install commmand)
- **package-lock.json** --> it locks a stable versions of every dependency to ensure consistent installs across all systems
- **Readme.md** --> it conatins basic info about project
- **gitignore** --> it contains all the files that git should ignore (ensure node modules is there as it can be downloaded simply by running npm i)
- **index.html** --> it is the main HTML of our project. Vite injects the final React app into the this file this is the reason why react projects are called SPA (Single Page App).

- **src folder** --> it is the folder that we will mostly use.
Inside that
- **asset** → all the component related assets are stored here and is exported from here only

- **main.jsx** --> entry point of our project
Inside this
- **StrictMode** --> it is nothing but a wrapper that enforce stricter checks , like it gives warning if unsafe methods are used 
- all of this code what it doe is it finds an HTML Element with id root and create a React root element from it then ties this entire react app with this root element and renders the main.jsx and other component apps into DOM. so basically it injects the react app into the html element having id root

- **app.jsx** --> it is root component that defines the UI. We often divide it into smaller child components.
*this is the default snippent provided by vite remove everything and render a simple h1 element*

This is how the react folder structure looks like


# Components

what is component?

it is a section of code that acts as the building block of react project.
Component name should always start with uppercase letter as lower case names are rendered as HTML tags

Now in react we use function based components but earlier components were based on classes 
but class based comp was difficult to read and maintain, they also didn't support modern concepts like hooks as well

All of the component name ends with jsx which stands for Javascript XML. this allows to write html inside js.

can JS inside and outside but inside it should be wrapped inside curly braces
Jsx allows only one component to be returned if more that one returned then gives error to avoid this we can use JSX fragments (<></>)

# Adding CSS into react files
Three ways
- External
- Module
- Inline

here we are applying the same style using three diff ways 

1. External Style Sheet
- External stylesheet is mostly used to set global style.
- normal css file hence no camelcase convention req.
- But it is not efficient in large web apps as naming conflicts might occur. naming conflict in the sense if there is a global style page and there is a very large code base then we cant find unique classname or id name for each html element 

so to avoid this naming conflict we use module based styling

2. Module based styling
- in this we create a dedicated CSS stylesheet specific to a component.
- while creating module based stylesheet .module.css is added to the file name
- normal css styling
- (to be shown in browser) names generated via hash hence no naming conflict

3. Inline styling
- we create a style object and inject it into the component. css writen in camelcase as it is simple js object
- good for small element and minimum styling but it is not mantainable for complex styling or for large applications

other than that we can use SASS as well for styling

# Props
- these are read-only properties that are shared between components. 
- A parent component can send data to a child component using props 
-  we can access it using props.prop_name or destructure it and use it as variables

explain codes

component reusability

# Hooks
- Hooks allow function components to have access to state and other React features
- it was introduced when react shifted from class based to function based components

## Some common Hooks:
# useState Hook:
- useState Hook allows us to track state in a function component
- Using useState, we can make variables that, when updated, will update the virtual DOM too.

**(consolecounter --> counter --> updatecounter --> updatearay)**

**counter** example:
- imported useState hook
- count is the current state value.
- setCount is a function to update that state.

- now if we increment or decrement the state values then the change value is reflected in UI as well 

in **updateCounter**

when we click increment by 3 we except count to be increased by +3 but we see it only increase by +1 why?

To improve performance, react batches updates together — meaning it tries to group multiple updates in one go.
so the count value is not updated with the latest value everytime

to avoid this we use updater function which is same as previous function but here we update the count value by incrementing the previous value of count. 

so if we start with 0 which is the value of past count now after 1st inc it will become 1 then this will now become previous count then count value inc to 2 in next round and so on

so always use updater function

another example of using updater function is to add a new element to an array

in **updateArray** example 

if we simple print arr then it will print all the value of arr in a single line

so if we want to make a list out of this array then we can use the map method which is similar to map in python and return a list item constaining elements of the array

now if we want to add a new element in the array lets say if we want to add Kiwi in the fruits array for this i have created a function addKiwi but if we click this button then in sets the array value with a single element i.e. kiwi but if we use updater function and then click addKiwi button it will add kiwi to the array by concatinating the kiwi valuw to the existing array we can use destructuring method as well it works in the same way

we can use array destructuring method as well which essentially does the same thing

this concept is used in the making of to do app as well , for removing an element we can use filter method which i am not demonstrating right now

next i can explain what if we want to call **onClick event some default param** for this i can write the code jsut right now 
we can see we have not  clicked the button still the event is triggered therefore when params are involved we call event handlers like this now when when we click the button then only event will get triggered


# useEffect Hook
The useEffect Hook allows us to perform side effects / side actions in your components.
useEffect runs some code when the component re-renders, when state value changes, etc.

*Uses:*
- DOM Manipulation
- Event listener
- Fetching data from API
- Cleanup on unmounting the component.

Mounting - Adding a component to the DOM. Unmounting - Removing a component to the DOM.

syntax looks like this
useEffect(callback_function, [dependecies])

Three main categores:
1. useEfect without dependency array

This Runs after every render: runs in first render i.e. mounting and then in every re-render.

(demo give) we can see when the simple component mounted then it first rendered and whenever there is any modifications in the page then this is rerendered, in the case we see whenever we increase the count it rerenders.

Used rarely, because it can run too often and can cause performance issues.

2. useEffect with empty dependency array

this Runs only once, only during the mounting phase.

Good for initial API calls and Will not run again on state or prop changes.

3. useEffect with dependency array

this Runs after first render i.e mounting , and whenever the dependency changes .

Used for responding to specific changes like prop/state updates.

useEffect is used for API calls as API calls are side effects (they fetch data outside the component).We don’t want them to run on every render.
this concludes the useEffect Hook

# useComponent Hook
useComponent hook is  used together with the useState Hook to share state between deeply nested components as it is very difficult doing this with useState alone.

basically it invloves sending props from parent to child components.

here we have four componennts namely comp A to comp D , such that comp a conatins comp b, comp b contains comp c and comp c congtains com d, 

now if we have a varibale/ state that is present in comp a here we have a var named user whose value is alice, we want to access it in comp d then how do we do it?  

we have to pass that variable as prop in comp b then from comp b to comp c then finally from comp c to comp d then only we can acess that var.

this method is called prop drilling. this is not efficiednt and gets messy if our app is very large. (show demo)

to avoid this we use use context hook
1. creating usercontext

here we are creating a context named userContext from createcontext (can be any name since var name is user hence named usercontext) and exporting this conext

2. open componenta1

now we are imporing usercontext, then whatever we want to share between components should be wrapped around a provider component and value should contain the variable we want to share, now can use this shared data anywhhere.

we want to use this variable in comp d then we just import userconext and usecontext and use this syntax to access the variable . so no need to pass it through comp b and c so avoiding prop drilling

# useRef Hook
It is used to create a reference to a DOM element (i.e. it is used to grab an HTML element)
It is also used to persist values between re-renders

demo1:
all commented part uncomment and uncommented part comment
we see re-render happening everytime the state changes (explined why is useEffect hook)

useRef is an object that comntains only one value i.e. current, here in this case default value of current is set to 0 which we increment whenver we press the button click but we can see that no re-render happens

demo2:
here i am shoeing how to access or grab an html element

useref -->used to get direct reference to a DOM element.

inputref--> created to refernce the input element

and we have created a button upon clicking that we focus the input element whose refernce is passed using the inputref and change the backgroud color of this input element to yellow.

so this another use case of useref

this concludes all the most used and imp hooks

now the last topic is routes

# Routers
in react we need a way to handle navigation between different "pages" or views for this react routers are used

first install react router dom

go to main.jsx

wherever we want to implement routes functionality wrap it around BrowserRouter here we are wrapping it around app.jsx 

go to app.jsx 

here we are defining routes i.e which component to render based on user prefernece
define all the routes

go to navbar:
this contains all the navigation links 

lets see if this wroks or not (give demo)

we can see there are two things one is {link to} inside navbar and other is {routes path} inside app.jsx this might be confusing so lets clear that also
Link to : “When clicked, change the URL to /about” link i.e base url + /about . Think of it as the "destination mapping".
Route path : “When the URL is base url + /about, then only render the <About /> component.” Think of it as the "navigation trigger".

That's preety much it in the react basics section 
there are other advanced topics as well like context api, react-redux and other things that i have not covered today.

These are the references i have used