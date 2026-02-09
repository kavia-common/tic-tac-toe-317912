# Tic-Tac-Toe Game

Welcome to the Tic-Tac-Toe game! This is a simple two-player game where you can enter your names and take turns to play Tic-Tac-Toe. The game will display the winner when someone wins.

## Features

- Two-player game: Enjoy a classic game of Tic-Tac-Toe with a friend. Compete to see who can outmaneuver the other and claim victory.
- Customizable player names: Make the game your own by entering custom names for Player X and Player O. Add a personal touch to your matches.
- Interactive Gameplay: The game offers an interactive and user-friendly interface. Simply click on the cells to make your moves. The grid highlights the current player's turn, ensuring a seamless gaming experience.
- Winning Announcements: When a player wins the game, our Tic-Tac-Toe application will proudly display the victorious player's name and a celebratory message. It's not just about winning; it's about enjoying the thrill of victory!
- Responsive Design: Whether you're playing on a desktop computer, tablet, or mobile device, our game's responsive design ensures that you can enjoy Tic-Tac-Toe anywhere, anytime.
- Easy Reset: Want to start a new game? No problem! A convenient reset button allows you to quickly clear the board and begin a fresh match.

## Technologies Used

- HTML
- CSS
- JavaScript (Factory Functions and Module Pattern)

## Theme (Light/Dark) Support

This project includes a token-based theming system with:

- **Theme tokens (CSS variables)** for:
  - background (`--color-bg`)
  - surface (`--color-surface`, `--color-surface-2`)
  - text (`--color-text`)
  - primary (`--color-primary`)
  - accent (`--color-accent`)
  - border (`--color-border`)
  - muted (`--color-muted`)
- **System preference by default** (`prefers-color-scheme`)
- **Manual toggle** in the header
- **Persistence** via `localStorage` (key: `ttt.theme`)
- **Accessible focus states** via `:focus-visible` and a high-contrast focus ring token (`--focus-ring`)
- **Sample themed components** (header toggle, button variants, card) to demonstrate consistent styling across themes

### How it works

- If there is **no saved preference**, the UI follows the OS/browser theme:
  - `prefers-color-scheme: dark` → dark
  - otherwise → light
- If you click the **Theme** toggle, the chosen theme is stored in `localStorage` and applied by setting:
  - `document.documentElement.dataset.theme = "dark"` or `"light"`
- (Optional) **Alt/Option + click** the theme toggle clears the saved preference and returns to system theme behavior.

### Extending the design tokens

All tokens live in `style.css` under `:root` and `:root[data-theme="dark"]`.

To add a new token:

1. Add a variable in `:root` (light)
2. Add its dark equivalent in `:root[data-theme="dark"]`
3. Use it in component styles via `var(--your-token)`

Example:
```css
:root { --color-warning: #b45309; }
:root[data-theme="dark"] { --color-warning: #fbbf24; }

.alert { color: var(--color-warning); }
```

## Demo

You can check out a live demo of this Tic-Tac-Toe game [here](https://marcft.github.io/tic-tac-toe/).
