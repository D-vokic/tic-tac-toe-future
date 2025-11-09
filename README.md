# Tic-Tac-Toe Future React App

This project is a modern, responsive ##Tic-Tac-Toe game##, featuring:

- **Dynamic player name editing** with real-time updates
- **Active player highlighting** with glowing neon effects
- **Game-over modal** showing winner or draw state
- **Reset and clear name functions** for replayability
- **Turn-based logic** implemented with React state management
- **Custom winning combinations** validation logic
- **Futuristic neon UI styled** entirely with CSS
- **Fully responsive layout** for desktop, tablet, and mobile screens

![Tic-Tac-Toe Future React App](screenshot.png)

---

## Demo

Ready to test-drive the project? The demo is just [one click](https://tic-tac-toe-future.netlify.app/) away!

---

## Navigation

- [Description](#-description)
- [Demo](#-demo)
- [Navigation](#-navigation)
- [Technologies Used](#-technologies-used)
- [Features](#-features)
- [Project Structure](#-project-structure)
- [How to Play](#-how-to-play)
- [Game Logic Overview](#-game-logic-overview)
- [Installation and Setup](#-installation-and-setup)
- [UI and Design](#-ui-and-design)
- [Key Learnings](#-key-learnings)
- [Future Improvements](#-future-improvements)
- [Screenshots](#-screenshots)
- [Built With](#-built-with)
- [Contrinution / Support](#-contribution-support)
- [License](#-license)
- [Author](#-author)
- [Acknowledgments](#-acknowledgments)
- [Changelog](#-changelog)
- [Links](#-links)
- [Project Status](#-project-status)
- [End of Document](#-end-of-document)

---

## Technologies Used

- ##React.js## – component-based UI architecture
- ##JavaScript (ES6+)## – core game logic and interactivity
- ##HTML5## – semantic structure of the application
- ##CSS3## – futuristic neon styling and responsive design
- ##Vite## – fast development server and build tool
- ##Node.js & npm## – package management and local development

---

## Features

- ##Real-time gameplay## between two players
- ##Editable player names## with instant feedback
- ##Highlight animation## for the active player
- ##Automatic winner detection## using custom logic
- ##Game-over screen## with restart option
- ##Draw state recognition## after full board
- ##Reset player names## to default values
- ##Responsive grid layout## for all devices
- ##Neon glow visual effects## for a futuristic look

---

## Project Structure

```
Tic-Tac-Toe-Future/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── GameBoard/
│   │   │   ├── GameBoard.jsx
│   │   │   └── GameBoard.css
│   │   ├── GameOver/
│   │   │   ├── GameOver.jsx
│   │   │   └── GameOver.css
│   │   ├── Log/
│   │   │   ├── Log.jsx
│   │   │   └── Log.css
│   │   └── Player/
│   │       ├── Player.jsx
│   │       └── Player.css
│   ├── App.jsx
│   ├── main.jsx
│   └── winning-combinations.js
├── package.json
├── vite.config.js
└── README.md

```

---

### How to Play

1. Enter player names or keep the default ones.
2. The highlighted player starts the game.
3. Click on any empty square to place your symbol (X or O).
4. Players alternate turns automatically.
5. The game detects when a player wins or if the match ends in a draw.
6. Click “Rematch!” to play again or “Clear Names” to reset player names.

---

### Game Logic Overview

- The game board is a 3×3 matrix stored in state.
- Each move updates the matrix with the current player’s symbol (X or O).
- The WINNING_COMBINATIONS array defines all possible victory lines.
- After every move, the game checks for three matching symbols in a row, column, or diagonal.
- If a winning pattern is found, the corresponding player is declared the winner.
- If all nine squares are filled without a winner, the game ends in a draw.
- React’s state updates trigger automatic re-rendering of components for a seamless experience.

---

### Installation and Setup

1. Clone the repository.

```Bash
git clone https://github.com/D-vokic/tic-tac-toe-future.git
```

2. Navigate to the project folder:

```Bash
cd tic-tac-toe-future
```

3. Install dependencies:

```Bash
npm install
```

4. Start the development server:

```Bash
npm run dev
```

5. Open your browser and go to:

```Bash
http://localhost:5173
```

---

## UI and Design

- The interface features a futuristic neon aesthetic with glowing blue tones.
- All elements use CSS3 transitions and shadows to enhance interactivity.
- The active player is highlighted with a pulsating glow effect.
- Buttons include hover animations and smooth scaling transitions.
- The layout is fully responsive, adapting to desktop, tablet, and mobile screens.
- A dark background emphasizes the neon elements for a cyber-themed atmosphere.

---

## Key Learnings

- Strengthened understanding of React state management and component communication.
- Learned to implement derived state logic for dynamic game updates.
- Improved skills in responsive web design and adaptive grid layouts.
- Practiced CSS animations and glowing effects for modern UI design.
- Gained experience structuring a React project with modular components.
- Enhanced debugging and refactoring abilities for clean, maintainable code.

---

## Future Improvements

- Add score tracking across multiple rounds.
- Implement AI opponent for single-player mode.
- Introduce sound effects for moves and win events.
- Add theme switcher (light/dark or different neon colors).
- Include player avatars or custom icons.
- Create a multiplayer online mode using WebSockets.
- Add animations for winning lines and transitions.

---

## Screenshots

| Normal View                  | Responsive View                      | Game Over Screen              |
| ---------------------------- | ------------------------------------ | ----------------------------- |
| ![Normal](./normal-view.png) | ![Responsive](./responsive-view.png) | ![Game Over](./game-over.png) |

---

## Built With

- [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) - The markup language used
- [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) - The style sheet language used
- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) - The programming language used
- [React](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Frameworks_libraries/React_getting_started) - The JS library used
- [Vite](https://vite.dev/guide/) - The deploying tool for app used

---

## Contributing / Support

For questions, feedback, or suggestions, feel free to open an **issue** on the repository  
or contact the author via **GitHub**: [D-vokic](https://github.com/D-vokic)

---

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details — you are free to use, modify, and distribute it with proper attribution.

---

## Author

**Author:** Duško Vokić  
**Role:** Front-End Developer & System Administrator

This project is maintained by me. You can reach out to me on [GitHub](https://github.com/D-vokic?tab=repositories) or [LinkedIn](https://www.linkedin.com/in/duskovokic/) for any queries or suggestions.

---

## Acknowledgments

Special thanks to the **React** and **Vite** communities for their excellent tools and documentation,  
and to all developers who inspire clean code and creative UI design.

--

## Changelog

### v1.0.0

- Initial project release
- Implemented core Tic-Tac-Toe logic
- Added responsive neon UI
- Introduced player name editing and highlight effects
- Included game-over modal with restart and clear options

---

## Links

- **Live Demo:** [Tic-Tac-Toe Future](https://tic-tac-toe-future.netlify.app/)
- **Repository:** [GitHub Repo](https://github.com/D-vokic/tic-tac-toe-future)

---

## Project Status

**Current Version:** 1.0.0  
**Status:** Completed and fully functional  
**Last Update:** November 2025

---

## End of Document

Thank you for exploring **Tic-Tac-Toe Future**!  
Enjoy the game and keep building amazing projects. 🚀

---
