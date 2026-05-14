# quiz-cli

## Project Overview

`quiz-cli` is an interactive command-line quiz game for learning JavaScript.  
It loads quiz questions from a JSON file, lets the user choose a category and question count, then runs an interactive quiz session in the terminal with colored output, scoring, and answer review.

## Features

- Interactive terminal-based quiz gameplay
- Category selection
- Question count selection
- Randomized question order
- Score tracking
- Progress display
- Colored terminal output using ANSI escape codes
- Explanations shown after questions
- Review of incorrect answers at the end
- Repeat-play flow after completing a quiz

## Tech Stack

- **Language:** JavaScript
- **Runtime:** Node.js
- **Module system:** ES Modules
- **Node APIs used:**
  - `node:fs/promises`
  - `node:url`
  - `node:path`
  - `node:readline`

## Project Structure

```text
test-app/
├── .DS_Store
├── data/
│   └── questions.json
├── index.js
├── package.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

### File Notes

- **`index.js`**: Main entry point for the CLI app.
- **`src/colors.js`**: Terminal color utilities.
- **`src/input.js`**: Readline-based input helpers.
- **`src/quiz.js`**: Quiz logic, scoring, progress, and results display.
- **`data/questions.json`**: Question bank grouped by category.
- **`package.json`**: Project metadata and scripts.

## Prerequisites

- **Node.js:** `>=18.0.0`

## Installation

Not found in repository.

The repository does not include dependency installation instructions or a lockfile.  
The available project metadata is defined in `package.json`.

## Usage

The application is started through the `start` script:

```bash
npm start
```

This runs:

```bash
node index.js
```

### What the app does when run

- Loads quiz questions from `data/questions.json`
- Displays a welcome banner
- Prompts the user to choose a category
- Prompts the user to choose how many questions to answer
- Runs the quiz question-by-question
- Displays results and incorrect-answer review
- Asks whether to play again

## Scripts

Defined in `package.json`:

```json
{
  "start": "node index.js",
  "test": "node --test"
}
```

- **`npm start`**: Starts the quiz application.
- **`npm test`**: Runs Node.js tests using `node --test`.

## Quiz Categories and Question Bank

The question bank is stored in `data/questions.json` and is structured under `categories`.

Supported categories found in the repository:

- **JavaScript Basics**
- **Node.js Fundamentals**
- **General Programming**

Each question includes:

- `question`
- `options`
- `answer`
- `explanation`

### Example category structure

```json
{
  "categories": {
    "javascript": {
      "name": "JavaScript Basics",
      "questions": []
    }
  }
}
```

### Question behavior

- Questions are shuffled before each quiz session.
- The user answers by selecting from numbered options.
- Correct answers increase the score.
- Incorrect answers show the correct option and explanation.
- Final results include a score summary and review of missed questions.

## Modules

### `src/colors.js`

Provides ANSI color helpers for terminal output.

Exports include:

- `colorize`
- `red`
- `green`
- `yellow`
- `blue`
- `cyan`
- `magenta`
- `bold`
- `dim`
- `success`
- `error`
- `warning`
- `info`
- `highlight`

### `src/input.js`

Provides readline-based helpers for user interaction.

Exports include:

- `createInterface`
- `prompt`
- `select`
- `confirm`
- `pressEnter`

### `src/quiz.js`

Contains the `Quiz` class and quiz-flow logic.

Key responsibilities:

- Shuffle questions
- Track progress
- Prompt for answers
- Track score and user responses
- Display final results

## Configuration

Not found in repository.

No environment variables or external configuration files were present in the provided repository contents.

## Testing

The repository defines a test script:

```bash
npm test
```

This runs:

```bash
node --test
```

Test files are not found in the provided repository contents.

## Contribution Guidelines

Not found in repository.

No contribution guide, issue template, or pull request instructions were present in the provided repository contents.