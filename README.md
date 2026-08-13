# 2048 Game

A browser-based implementation of the classic 2048 puzzle game, built with JavaScript, SCSS, and HTML.

## Project Description

The 2048 Game is an interactive puzzle game where players combine numbered tiles by moving them across a 4×4 board. Tiles with the same value merge into a new tile with double the value, increasing the player's score.

The goal of the game is to reach the **2048 tile** while keeping available moves on the board. The game tracks the current score, automatically generates new tiles after successful moves, detects win and lose states, and allows the player to restart at any time.

## Technical Requirements

To run this project, you will need:

* **Node.js** (version 14.x or newer): A JavaScript runtime used for running the development environment and project scripts.
* **NPM** (version 6.x or newer): The Node.js package manager used for installing and managing project dependencies.

## Installation and Setup

To install the project and run it locally, follow these steps:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/AntonyShaga/2048-game.git
   ```

2. **Navigate to the project directory:**

   ```bash
   cd 2048-game
   ```

3. **Install dependencies:**

   ```bash
   npm install
   ```

4. **Start the local development server:**

   ```bash
   npm start
   ```

## Usage

After starting the project, it will be available at `http://localhost:8080`.

Click the **Start** button to begin the game.

Use the keyboard arrow keys to move the tiles:

* **Arrow Left** — move tiles left
* **Arrow Right** — move tiles right
* **Arrow Up** — move tiles up
* **Arrow Down** — move tiles down

When two tiles with the same value collide, they merge into one tile and the score increases by the value of the newly created tile.

The game displays a winning message when a **2048** tile is created and a losing message when no valid moves remain.

## Features

* **Classic 2048 Gameplay:** Implements the standard tile movement and merging mechanics of the 2048 puzzle game.
* **Dynamic 4×4 Game Board:** The game state is rendered dynamically based on the current board values.
* **Keyboard Controls:** Supports movement using the four keyboard arrow keys.
* **Score Tracking:** Automatically calculates and displays the player's current score.
* **Random Tile Generation:** Adds a new `2` or `4` tile after every successful move.
* **Win Detection:** Detects when the player creates a `2048` tile.
* **Lose Detection:** Detects when the board has no empty cells and no possible merges.
* **Restart Functionality:** Allows the player to restart the game and reset the score.
* **Game State Management:** Game logic is separated into a dedicated `Game` class.
* **Automated Tests:** Includes tests for the core game logic and `Game` class behavior.
* **Responsive Interface:** The game interface is styled with SCSS for a clean browser-based experience.

## Example

You can play the deployed version of the game here:

[DEMO LINK](https://antonyshaga.github.io/2048-game/)

## Technologies Used

This project was built using the following technologies:

* **HTML5:** For structuring the game interface and 4×4 playing field.
* **CSS3:** For styling the game board, tiles, controls, and interface states.
* **Sass (SCSS):** For organizing and maintaining the project's styles.
* **JavaScript (ES6):** For implementing game logic, tile movement, merging, score calculation, keyboard controls, and rendering.
* **Object-Oriented Programming:** The core game state and behavior are encapsulated in the `Game` class.
* **Node.js:** For running the development environment and project tooling.
* **NPM:** For managing project dependencies and scripts.
* **Parcel:** For bundling and running the project during development and deployment.
* **ESLint:** For checking JavaScript code quality and consistency.
* **Stylelint:** For validating SCSS styles.
* **Git:** For version control and tracking changes to the codebase.
* **GitHub:** For hosting the repository and deployed game.

## Contribution Guidelines

If you wish to contribute to this project, please follow these guidelines:

1. **Fork the repository:** Create your own copy of the project on GitHub.
2. **Clone your fork:** Download your copy to your local machine.
3. **Create a branch:** Develop your feature or fix on a separate branch.
4. **Submit a pull request:** Propose your changes to be merged into the main project.

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](https://github.com/AntonyShaga/2048-game/blob/master/LICENSE) file for details.
