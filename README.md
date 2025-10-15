# React Quiz App

A simple **Quiz Application** built with React that allows users to answer multiple-choice questions, track their score, and see how long the quiz took.

This project demonstrates the use of **React hooks** like `useReducer`, `useRef`, `useMemo`, and `useCallback` to manage state, timers, and performance optimizations.

---

## Features

- Multiple-choice questions
- Tracks user score
- Timer counts total time taken
- Reset quiz functionality
- Highlights correct and incorrect answers
- Optimized with React hooks:
  - **useReducer** → Manage quiz state (current question, score, selected answer, quiz over)
  - **useRef** → Handle timer interval without unnecessary re-renders
  - **useMemo** → Calculate final score only when quiz is over
  - **useCallback** → Memoize functions like `handleAnswerSelect` and `handleResetQuiz`

---

## Installation

1. **Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/modern-web-app-.git
```
## Navigate to the project folder
```
cd modern-web-app-

```
## Install dependencies
```
npm install

```
## Start the development server
```
npm start

```

## Folder Structure

```
modern-web-app-/
├─ node_modules/        # Dependencies
├─ public/              # Static files
├─ src/                 # React components and main code
│   ├─ App.js
│   ├─ index.js
├─ package.json         # Project configuration
├─ README.md            # Project documentation

```

## Tech Stack

React (Functional Components)

JavaScript (ES6+)

HTML / CSS

Git & GitHub

## License

This project is open-source and available under the MIT License

## Author

Yaseen F

GitHub: https://github.com/YASEEN23014215

