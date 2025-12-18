# 🧠 React Quiz App

A clean, interactive Quiz Application built using **React** and **CSS**. This project tests users on Computer Science concepts with immediate feedback, score tracking, and a result summary screen.

![Quiz App Screenshot](./screenshots/quiz-preview.png)

## ✨ Features

* **Interactive Interface:** Clean card-based layout with hover effects.
* **Immediate Feedback:** Visual cues (Green/Red) indicate correct or incorrect answers immediately after clicking.
* **Answer Locking:** Once an option is selected, the question is "locked" to prevent changing answers.
* **Score Tracking:** Keeps track of the user's score throughout the session.
* **Result Screen:** Displays the final score with a "Game Over" style summary.
* **Reset Functionality:** Allows users to restart the quiz without refreshing the page.
* **Responsive Design:** Styled with modern CSS to look good on different screen sizes.

## 🛠️ Tech Stack

* **Frontend Library:** React (Hooks: `useState`, `useRef`)
* **Styling:** Custom CSS (Flexbox, Gradients, Transitions)
* **Build Tool:** Vite


## 📂 Project Structure

* `src/App.jsx`: Main component rendering the Quiz.
* `src/Components/Quiz/Quiz.jsx`: The core logic (State management, checking answers, navigation).
* `src/Components/Quiz/Quiz.css`: All custom styling for the card, buttons, and animations.
* `src/assets/data.js`: Contains the array of questions, options, and answers.

## 📝 Customization

You can easily add your own questions!

1.  Go to `src/assets/data.js`.
2.  Add a new object to the array in this format:

```javascript
{
    question: "Your Question Here?",
    option1: "Option A",
    option2: "Option B",
    option3: "Option C",
    option4: "Option D",
    ans: 2, // The number of the correct option (1-4)
}