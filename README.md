Live demo: https://manishrajkarn1.github.io/CodeAlpha_FlashcardQuizApp/
A clean flashcard study app with Show Answer, Next/Previous navigation, and add/edit/delete cards. Saves data in the browser. Built with HTML, CSS and JavaScript. CodeAlpha App Development Internship, Task 1.


<h2><b>Topics: flashcards javascript html css localstorage web-app codealpha internship</b></h2>
# CodeAlpha_FlashcardQuizApp

A simple, clean flashcard app for studying. Built for the **CodeAlpha App Development Internship (Task 1)**.

## Features

- Each flashcard has a question on the front and an answer on the back, revealed with a **Show Answer** button
- **Next** and **Previous** buttons to move between cards
- **Add, edit and delete** your own flashcards (deleting asks for confirmation)
- Cards are saved in the browser with `localStorage`, so they are still there next time you open the app
- Responsive layout with automatic light and dark mode
- Comes with four starter cards on AI/ML and Python

## Tech Stack

- HTML5
- CSS3 (CSS variables, flexbox, `prefers-color-scheme`)
- Vanilla JavaScript (no frameworks or dependencies)

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/CodeAlpha_FlashcardQuizApp.git
   ```
2. Open `index.html` in any modern browser. No build step or server is needed.

## How It Works

- The cards live in an array of `{ id, q, a }` objects.
- Every change (add, edit, delete) is written to `localStorage` under the key `flashcards:v1`.
- The study view and the card list are re-rendered from that array after each change.
- User text is escaped before it is shown, so card content cannot inject HTML.

## Project Structure

```
CodeAlpha_FlashcardQuizApp/
├── index.html    # markup, styles and script in one file
└── README.md
```

## Possible Improvements

- Shuffle mode and a "got it / review again" quiz mode
- Multiple decks and categories
- Import and export cards as JSON or CSV
- Sync across devices with Firebase

## Author

**Manish**, B.Tech Artificial Intelligence student
LinkedIn: <https://www.linkedin.com/in/manishraj-karn-6b7904361/>

## Acknowledgements

Created as part of the CodeAlpha internship program. @CodeAlpha

