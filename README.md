<h1 id="react">React :atom_symbol:</h1>

At the start of this course, we have already written a few client-side applications using pure HTML, CSS and JavaScript. However, as the applications get bigger and more complex, it becomes harder to maintain, the code grows in size, becomes less readable and harder to debug. This is where React comes in.

<img src="assets/react.png" align="left" alt="alt" height="45"/>

React is a JavaScript library for building user interfaces. It is maintained by Facebook and a community of individual developers and companies. React can be used as a base in the development of single-page or mobile applications.


<h2 id="table-of-contents">:scroll: Table of Contents</h2>

- [React :atom_symbol:](#react)
  - [:scroll: Table of Contents](#table-of-contents)
  - [:art: UI Frameworks](#ui-frameworks)
  - [:books: Resources](#resources)
    - [:atom_symbol: Basic React](#resources-basic-react)
    - [:link: React Router](#resources-react-router)
    - [:art: Material UI](#resources-material-ui)
    - [:arrows_counterclockwise: React Query](#resources-react-query)
    - [:package: Redux](#resources-redux)
    - [:zap: Vite](#resources-vite)
  - [:clipboard: Topics](#topics)
  - [:dart: Assignments](#assignments)
    - [:dart: Assignment 1 - Simple React](#assignment-1)
    - [:dart: Assignment 2 - React Router and Material UI](#assignment-2)
    - [:dart: Assignment 3 - React Query](#assignment-3)
    - [:dart: Assignment 4 - Redux](#assignment-4)

<h2 id="ui-frameworks">:art: UI Frameworks</h2>

React is one of the many UI frameworks available for JavaScript. Other popular frameworks include [Angular](https://angular.io/) and [Vue](https://vuejs.org/).

UI frameworks are like handy toolkits :toolbox: that help us build user interfaces. The main purpose of these frameworks is to make the process of developing user interfaces easier and faster. They do this by providing us with a set of tools that we can use to build our applications. These tools include reusable components, routing, state management, etc.

<h2 id="resources">:books: Resources</h2>

<h3 id="resources-basic-react">:atom_symbol: Basic React</h3>

- [React Documentation](https://reactjs.org/docs/getting-started.html) - Official React documentation.
- [Interactive React Tutorial](https://react.dev/learn/tutorial-tic-tac-toe) - A great interactive tutorial that teaches you the basics of React.
- [Video Tutorial](https://www.youtube.com/watch?v=SqcY0GlETPk) - A great video tutorial that teaches you the basics of React.
- [More Comprehensive Video Tutorial](https://www.youtube.com/watch?v=Dorf8i6lCuk) - A more in depth video tutorial that teaches you React.
- [React Cheatsheet](https://devhints.io/react) - A cheatsheet for React.

<h3 id="resources-react-router">:link: React Router</h3>

- [React Router Documentation](https://reactrouter.com/en/main) - Official React Router documentation.
- [Video Tutorial](https://www.youtube.com/watch?v=Ul3y1LXxzdU) - A great video tutorial for React Router.

<h3 id="resources-material-ui">:art: Material UI</h3>

Material UI is a UI design framework for React. Its purpose is to lessen the burden of writing CSS and styling our applications. It provides us with a set of pre-built, designed components that we can use in our applications. It is based on Google's Material Design.

- [Material UI Documentation](https://material-ui.com/) - Official Material UI documentation.

<h3 id="resources-react-query">:arrows_counterclockwise: React Query</h3>

React Query is a library for managing, caching, synchronizing and updating server state in React applications. It is best at handling asynchronous data fetching and caching (e.g. fetching data from an API). It provides us with a set of hooks that we can use to fetch data from an API and manage the state of that data.

- [React Query Documentation](https://react-query.tanstack.com/) - Official React Query documentation.

<h3 id="resources-redux">:package: Redux</h3>

Redux is a state management library for JavaScript applications. It is much better for managing global state in our applications than the native React solutions. It provides us with a global store that we can use to store the state of our application, as well as a set of tools that we can use to update that state.

- [Redux Documentation](https://redux.js.org/) - Official Redux documentation.
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/) - Official Redux Toolkit documentation.
- [Video Tutorial](https://www.youtube.com/watch?v=iBUJVy8phqw) - A great video tutorial for Redux.

<h3 id="resources-vite">:zap: Vite</h3>

Vite is the tool that we will be using to build our React applications. It is a build tool that is much faster than the native React build tools. It is also much easier to configure and use.

- [Vite Documentation](https://vitejs.dev/) - Official Vite documentation.

<h2 id="topics">:clipboard: Topics</h2>

- Basic react
  - JSX
  - TSX
  - Vite
  - `ReactDOM.render`
  - Virtual DOM

- Components
  - Functional components
  - Class components
  - Props
  - State
  - Context

- Hooks
  - `useState`
  - `useEffect`
  - `useRef`
  - `useMemo`
  - custom hooks

- React Router
  - `BrowserRouter`
  - `Route`
  - `Link`
  - `useParams`
  - `useNavigate`
  - `useLocation`
  - `useNavigate`

- Material UI

- useQuery
  - `useQuery`
  - `useQueryClient`
  - `useMutation`
  
- Redux
  - redux toolkit
  - reducers
  - actions
  - selectors
  - store

<h2 id="assignments">:dart: Assignments</h2>

<h3 id="assignment-1">:dart: Assignment 1 - Simple React</h3>

Let's start practicing what we've learned!

We will be building a simple React application that displays a list of tasks. The application will have the following features:

- Display a list of tasks
- Add a new task
- Delete a task
- Mark a task as completed
- Filter tasks by status

To begin, use the following command:

```npm create vite react-assignment-1 --template react-ts```

Select `react` and `typescript` when prompted.

Instructions:

- You must use functional components
- Use basic React, no need to use React Router, Material UI, etc.
- Make sure to break your application into components
- A component should only be responsible for one thing
- If you component's TSX code is larger than your screen, it is probably doing too much, break it into smaller components
- Use React hooks to manage state
- Since we don't have a backend, store the tasks in the browser's local storage

<h3 id="assignment-2">:dart: Assignment 2 - React Router and Material UI</h3>

Let's continue to some more advanced React!

We will be building a simple React application that shows images of animals. The application will have the following features:

- Main page displays a list of animals
- Clicking on an animal will take you to a page that displays a list of images of that animal
- Clicking on an image will take you to a page that displays the image in full size
- Navigation bar at the top of the page including a home button and back button

Instructions:

- Initialize your project just like in assignment 1
- Install React Router and Material UI
- Use React Router to create the routes
- Use Material UI to style your application
- Since we don't have a backend, put the images in the `public` folder

<h3 id="assignment-3">:dart: Assignment 3 - React Query </h3>

In this assignment, we will be using React Query to fetch data from an API.

Create a simple app that fetches data from the [Rick and Morty API](https://rickandmortyapi.com/). The application will have the following features:

- Display a list of characters and their details.
- Implement loading and error screens to handle API requests.
- Implement pagination to display additional characters ([Infinite-queries](https://tanstack.com/query/v4/docs/react/guides/infinite-queries)).
- Add a search bar to filter characters by name.
- Add Favorites functionality to mark characters as favorites, and display them in a separate list.

Instructions:

- Initialize your project just like in the previous assignments.
- Install React Query.
- You can use the following API endpoints:
  - [Characters](https://rickandmortyapi.com/documentation/#get-all-characters)
  - [Character](https://rickandmortyapi.com/documentation/#get-a-single-character)
- You can use Material UI to style your application.

Bonuses:

- Add a filter to display characters by status (alive, dead, unknown).
- Add a feature to create a new character. Store the character in a local state and display it in the list of characters.
- Add a feature to edit a character's details. Store the changes in a local state and display them in the list of characters.
- Store your characters (Favorites, Created, and Edited) in local storage, so they persist even after the page reloads.

<h3 id="assignment-4">:dart: Assignment 4 - Redux</h3>

In this assignment, we will be using Redux to manage the state of our application.

Create a simple app for managing a shopping cart. The application will have the following features:

- :package: Products screen: Display a list of products. Each product should have a name, price, image, and description. Add a button to add products to the cart.

- :shopping_cart: Cart screen: Display a list of products added to the cart. Add buttons to remove products from the cart and clear the cart. Add :heavy_plus_sign: and :heavy_minus_sign: buttons to increase and decrease the number of instances of a product in the cart. Display the total price of all products in the cart.

- :credit_card: Checkout screen: Display a form to enter user details. Add a button to submit the form. On submitting the form, display a :white_check_mark: success message, clear the cart, and redirect to the products screen.

Limitations:

- The user has 1000$ in his wallet. He shouldn't be able to add products to the cart if the total price of the products in the cart exceeds 1000$.
- The user can't add more than 5 instances of the same product to the cart.
- The user can't add more than 50 products to the cart.

Instructions:

- Initialize your project.
- Install Redux and Redux Toolkit. Use Redux Toolkit to create your store.
- Manage the state of your application using Redux.
- You can use Material UI to style your application.
- Use React Router to create the routes.

Bonuses:

- Add filters to the products screen to filter products by price and name.
- Add sorting to the products screen to sort products by price and name.
- Categorize products, and add recommendations to the cart screen. For example, if the user adds a phone to the cart, recommend a phone case.
