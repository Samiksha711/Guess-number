# 🎯 Guess My Number Game

A simple and interactive number guessing game built using **HTML**, **CSS**, and **JavaScript**.

The game randomly generates a secret number between **1 and 20**, and the player has to guess it. The score decreases with each incorrect guess, and the highest score achieved is stored during the session.

---

## 📸 Preview

> Add your project screenshots here.

Example:

```
Guess-My-Number/
│
├── screenshots/
│   ├── home.png
│   ├── win.png
│   └── lose.png
```

Then display them like this:

```markdown
## Home Screen
![Home](screenshots/home.png)

## Winning Screen
![Winning](screenshots/win.png)

## Losing Screen
![Losing](screenshots/lose.png)
```

---

## 🚀 Features

- 🎲 Random number generated between **1–20**
- 🎯 Interactive guessing gameplay
- 📈 Displays whether the guess is **Too High** or **Too Low**
- 🏆 High Score tracking
- 💯 Score starts at **20**
- 🔄 "Again!" button to restart the game
- 🎨 Background changes when the correct number is guessed
- 📱 Clean and responsive interface

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)

---

## 🎨 Code Formatting

This project uses **Prettier** to maintain consistent code formatting and improve readability across HTML, CSS, and JavaScript files.

**Configuration File Used:**

```
.prettierrc
```

### Benefits of Using Prettier

- Consistent code style
- Better readability
- Cleaner project structure
- Easier collaboration
- Automatic formatting with VS Code

To format the project manually:

```bash
npx prettier --write .
```

---

## 📂 Project Structure

```
Guess-My-Number/
│
├── screenshots/
│   ├── home.png
│   ├── win.png
│   └── lose.png
│
├── index.html
├── style.css
├── script.js
├── .prettierrc
└── README.md
```

---

## 🎮 How to Play

1. Open the game in your browser.
2. Enter a number between **1 and 20**.
3. Click **Check!**
4. If your guess is:
   - 📈 Too High → Try a smaller number.
   - 📉 Too Low → Try a larger number.
   - 🎉 Correct → You win!
5. Your score decreases after every wrong guess.
6. Click **Again!** to start a new game.

---

## 💡 Game Rules

- The secret number is randomly generated between **1 and 20**.
- The initial score is **20**.
- Each incorrect guess reduces the score by **1**.
- If the score reaches **0**, the game is over.
- The highest score is stored during the current browser session.

---

## 🧠 JavaScript Concepts Used

- DOM Manipulation
- Event Listeners
- Functions
- Conditional Statements
- Variables (`let` and `const`)
- `Math.random()`
- `Math.trunc()`
- Dynamic CSS Styling
- Code Reusability using Helper Functions

---

## 📷 Screenshots

### Home Page

![Home](home.png)

### Correct Guess

![Win](win.png)

### Wrong Guess

![Lose](lose.png)

---

## ▶️ How to Run

### Clone the Repository

```bash
git clone https://github.com/Samiksha711/Guess-number.git
```

### Navigate to the Project Folder

```bash
cd Guess-number
```

### Run the Project

Open **index.html** directly in your browser

**OR**

Open the project in **Visual Studio Code** and launch it using the **Live Server** extension.

---

## 📈 Future Improvements

- Difficulty Levels (Easy, Medium, Hard)
- Timer Mode
- Sound Effects
- Dark/Light Theme
- Save High Score using Local Storage
- Mobile Responsive Layout
- Keyboard Controls
- Smooth Animations

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 👩‍💻 Author

**Samiksha Jain**

**B.Tech CSE Student | Aspiring Data Scientist**

---

---

## 📄 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute this project for learning and educational purposes.