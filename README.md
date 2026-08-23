# 📝 Todo App — React

> A clean and interactive Todo application built with **React.js and Vite**, designed to practice component-based architecture, state management, event handling, and dynamic UI rendering.

[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge\&logo=vite\&logoColor=white)](https://vite.dev/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge\&logo=bootstrap\&logoColor=white)](https://getbootstrap.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge\&logo=vercel)](https://vercel.com/)

---

## 🚀 Live Demo

### 👉 [Open Todo App](https://todo-app-rupesh.vercel.app/)

**🌐 Live Website:**
https://todo-app-rupesh.vercel.app/

Try the application directly in your browser and create your own tasks.

---

## 📌 About The Project

This project is a **React-based Todo application** built to understand the core concepts behind interactive React applications.

Instead of keeping the entire application inside one component, the project uses a **component-based structure** to separate different responsibilities.

The application allows users to:

* ➕ Add new tasks
* 📅 Assign dates to tasks
* 📋 Display tasks dynamically
* 🗑️ Delete tasks
* 🔄 Update the interface automatically when state changes
* ⚠️ Handle empty or incomplete task input

The project focuses on understanding how **React state, props, components, event handlers, and conditional rendering** work together to create an interactive application.

---

# ✨ Features

## ➕ Add New Tasks

Users can enter:

* Task name
* Task date

and add the task to the Todo list.

The application validates the input before adding a new task.

---

## 📋 Dynamic Todo List

Every newly added task is immediately displayed in the application.

The list is generated dynamically from React state rather than being hardcoded into the HTML.

---

## 📅 Task Dates

Each Todo item can have an associated date, allowing users to keep track of when a task is planned.

Example:

```text
Complete DSA Practice        23/08/2026
Build React Project          24/08/2026
Revise JavaScript            25/08/2026
```

---

## 🗑️ Delete Tasks

Individual Todo items can be removed from the list.

When a task is deleted, React updates the state and automatically re-renders the list.

---

## ⚠️ Input Validation

The application prevents incomplete Todo items from being added.

A task requires both:

```text
Task Name
    +
Task Date
```

before it can be added successfully.

---

## 📱 Component-Based UI

The application is divided into reusable React components instead of putting all logic into a single file.

This makes the project easier to understand, maintain, and extend.

---

# 🧠 React Concepts Used

This project focuses heavily on the fundamentals of React.

### ⚛️ Components

The application is divided into multiple components, including:

* `Appname`
* `AddToDo`
* `ToDoItems`
* `ToDoItem`
* `ErrorMessage`

This follows the core React principle of breaking a user interface into smaller, reusable pieces.

---

### 🔄 State Management

The application uses React's `useState` hook to maintain the Todo list and form values.

Conceptually:

```text
User Input
    ↓
React State
    ↓
State Update
    ↓
Component Re-render
    ↓
Updated UI
```

For example, the Todo list is maintained as React state:

```javascript
const [todoItems, setTodoItems] = useState([]);
```

When a new Todo is added, the state is updated and React automatically reflects the change in the interface.

---

### 📤 Props

Data and event handlers are passed from the parent `App` component to child components.

For example:

```text
App
 │
 ├── Appname
 │
 ├── AddToDo
 │
 ├── ErrorMessage
 │
 └── ToDoItems
       │
       └── ToDoItem
```

This helps individual components focus on their own responsibilities.

---

### 🖱️ Event Handling

The application responds to user actions such as:

* Typing a task
* Selecting a date
* Clicking the Add button
* Clicking the Delete button

React event handlers are used to connect these actions to state updates.

---

### 🔀 Conditional Rendering

The application conditionally displays messages depending on the current Todo state.

For example, when there are no Todo items, the application can display an appropriate empty-state message rather than rendering an empty list.

---

# 🏗️ Application Architecture

The project follows a simple React component hierarchy:

```text
                    App
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
    Appname       AddToDo    ErrorMessage
                     │
                     ▼
                ToDoItems
                     │
                     ▼
                 ToDoItem
```

### Data Flow

```text
User enters task
       ↓
AddToDo Component
       ↓
Event Handler
       ↓
App State
       ↓
setState()
       ↓
React Re-render
       ↓
ToDoItems
       ↓
ToDoItem
       ↓
Updated UI
```

This demonstrates one of the most important React concepts:

> **UI is a function of state.**

When the state changes, React updates the interface accordingly.

---

# 🛠️ Technologies Used

| Technology  | Purpose                           |
| ----------- | --------------------------------- |
| React.js    | Building the interactive UI       |
| Vite        | Development server and build tool |
| JavaScript  | Application logic                 |
| Bootstrap   | UI styling and layout             |
| React Icons | Interface icons                   |
| CSS Modules | Component-specific styling        |
| Vercel      | Deployment                        |

---

# 📂 Project Structure

```text
TODO-APP/
│
├── public/
│
├── src/
│   │
│   ├── Components/
│   │   ├── AddToDo.jsx
│   │   ├── AddToDO.module.css
│   │   ├── Appname.jsx
│   │   ├── Appname.module.css
│   │   ├── ErrorMessage.jsx
│   │   ├── ErrorMessage.module.css
│   │   ├── ToDoItem.jsx
│   │   ├── ToDoItems.jsx
│   │   └── ToDoItems.module.css
│   │
│   ├── assets/
│   │
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

The repository uses dedicated components and CSS modules for different parts of the application.

---

# 🔍 Component Responsibilities

## `App.jsx`

Acts as the main application component.

It manages:

* Todo state
* Task input state
* Date input state
* Adding Todo items
* Deleting Todo items
* Passing data to child components

The current implementation uses React's `useState` to manage these values.

---

## `Appname.jsx`

Responsible for displaying the application heading/title.

---

## `AddToDo.jsx`

Responsible for collecting user input:

```text
Task Name
    +
Task Date
    ↓
Add Todo
```

It communicates the entered values back to the parent component through event handlers.

---

## `ToDoItems.jsx`

Responsible for rendering the collection of Todo items.

It receives the Todo data from the parent and maps the data into individual Todo components.

---

## `ToDoItem.jsx`

Represents an individual Todo item.

It displays the task information and provides the delete interaction.

---

## `ErrorMessage.jsx`

Handles the empty-state / validation messaging when appropriate.

---

# 🔄 How Adding A Todo Works

The Todo creation flow works like this:

```text
1. User enters task name
          ↓
2. User selects a date
          ↓
3. User clicks Add
          ↓
4. Input is validated
          ↓
5. New Todo object is created
          ↓
6. React state is updated
          ↓
7. Component re-renders
          ↓
8. New Todo appears on screen
```

A Todo is represented using an object containing the task name and date.

Conceptually:

```javascript
{
    todoname: "Complete DSA",
    tododata: "23/08/2026"
}
```

---

# 🗑️ How Deleting A Todo Works

When the user clicks the delete button:

```text
Delete Button
      ↓
Delete Handler
      ↓
Identify Selected Todo
      ↓
Filter It From The Array
      ↓
Update React State
      ↓
React Re-renders
      ↓
Todo Removed From UI
```

This demonstrates how immutable-style array operations can be used to update React state.

---

# 🎓 What I Learned

This project helped me move from basic JavaScript DOM manipulation toward **component-based frontend development with React**.

### React Fundamentals

I practiced:

* Components
* JSX
* Props
* `useState`
* Event handling
* Conditional rendering
* Component composition

### State Management

One of the most important lessons was understanding that the UI should be driven by application state.

Instead of manually changing the webpage whenever something happens:

```text
Old Approach
User Action → Manually Modify DOM
```

React encourages:

```text
User Action
    ↓
Update State
    ↓
React Re-renders UI
```

This is a fundamental shift in the way modern frontend applications are built.

---

# 💡 Key Learning

The biggest takeaway from this project was understanding the relationship between:

> **Components + State + Props + Events = Interactive React Application**

A Todo application may look simple from the outside, but building it with React provides a practical way to understand the fundamentals that are used in much larger applications.

---

# 📈 Future Improvements

The current application focuses on React fundamentals. Possible future improvements include:

* [ ] Persist Todo items using Local Storage
* [ ] Add task completion status
* [ ] Add edit Todo functionality
* [ ] Add priority levels
* [ ] Add categories
* [ ] Add search functionality
* [ ] Add filtering by completed/pending tasks
* [ ] Add sorting by date
* [ ] Add dark mode
* [ ] Add task notifications
* [ ] Add backend persistence using Node.js and MongoDB
* [ ] Add user authentication
* [ ] Convert it into a full-stack Todo management application

---

# 🚀 Deployment

The application is deployed using **Vercel**.

### Production Application

🌐 **https://todo-app-rupesh.vercel.app/**

### Deployment Flow

```text
React + Vite Project
        ↓
      GitHub
        ↓
      Vercel
        ↓
Production Website
```

The deployed application can be accessed directly from the link below:

### 👉 [Open Todo App](https://todo-app-rupesh.vercel.app/)

---

# 💻 Run Locally

## 1. Clone the repository

```bash
git clone https://github.com/rupesh568/TODO-APP.git
```

## 2. Navigate into the project

```bash
cd TODO-APP
```

## 3. Install dependencies

```bash
npm install
```

## 4. Start the development server

```bash
npm run dev
```

Vite will start the development server and provide a local URL in the terminal.

---

# 📦 Available Scripts

```bash
npm run dev
```

Starts the development server.

```bash
npm run build
```

Creates the production build.

```bash
npm run preview
```

Previews the production build locally.

```bash
npm run lint
```

Runs ESLint to check the project code.

---

# 🌐 Project Links

### 🚀 Live Application

**[Open Todo App](https://todo-app-rupesh.vercel.app/)**

### 💻 GitHub Repository

**[View Source Code](https://github.com/rupesh568/TODO-APP)**

---

# 👨‍💻 About Me

## Rupesh Kumar Chaudhary

**Computer Science & Engineering Student | Full-Stack Developer | AI/ML Learner | DSA in C++**

I am continuously building projects while strengthening my foundations across:

* 💻 Full-Stack Development — MERN
* ⚛️ React.js
* 🤖 Artificial Intelligence & Machine Learning
* 🧠 Data Structures & Algorithms — C++
* 🐍 Python
* 🌐 Web Development

I believe in **learning by building, solving problems, and turning concepts into working applications.**

---

# ⭐ Support

If you found this project useful or interesting, feel free to explore the source code and give the repository a ⭐.

---

## 📄 License

This project was created for **learning and educational purposes**.
