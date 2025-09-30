# Quiz Bingo Companion 🎯

An interactive web-based companion app for Quiz Bingo - a fun quiz game where players mark answers on a bingo grid.

## Live Demo
🎮 **[Play Quiz Bingo Companion](https://quiz-bingo-app-morphvm-13p0y4ff.http.cloud.morph.so/quiz-bingo.html)**

## Features

### Core Functionality
- **6x6 Interactive Grid**: 36 squares for placing quiz answers
- **Two-Zone System**: 
  - Blue zone (left side) for questions 1-20
  - Red zone (right side) for questions 21-40
- **Free Answer Editing**: Players can freely edit and rearrange answers during the question phase
- **BINGO Phase**: Mark answers as correct (green) or incorrect (red) during the bingo round
- **Score Tracking**: Automatic calculation of points for:
  - Individual correct answers
  - Completed rows and columns
  - Both diagonals (main and anti-diagonal)
  - Four corners bonus
- **Local Storage**: Game state persists across browser sessions

### Visual Features
- Beautiful gradient backgrounds and animations
- Color-coded zones for easy number placement
- Visual feedback for marked cells and completed patterns
- Responsive design works on all devices
- Smooth animations and hover effects

## How to Play

### Question Phase
1. Enter your team/player name
2. Fill in your answers in the answer panel as the quiz progresses
3. Click on grid squares to place answer numbers:
   - Blue squares (left): Numbers 1-20
   - Red squares (right): Numbers 21-40
4. You can freely move numbers around until the BINGO phase starts

### BINGO Phase
1. Click "Start Bingo!" when the quiz host begins calling answers
2. Click on numbers in your grid to mark them:
   - First click: Mark as correct (green) ✅
   - Second click: Mark as incorrect (red) ❌
   - Third click: Unmark
3. Watch your score update automatically as you mark answers

### Scoring System
- **1 point** per correct answer
- **1 point** per completed row
- **1 point** per completed column
- **1 point** for completing the main diagonal (top-left to bottom-right)
- **1 point** for completing the anti-diagonal (bottom-left to top-right)
- **1 point** for marking all four corners

## Game Rules

### Setup Phase
- Players receive a blank 6x6 grid
- Questions are divided into two rounds:
  - Round 1: Questions 1-20 (place in blue/left squares)
  - Round 2: Questions 21-40 (place in red/right squares)
- Not all 40 answers will fit (only 36 squares available)

### Strategy Tips
- Choose answers you're confident about
- Consider pattern bonuses when placing numbers
- Balance between sure answers and pattern completion
- Remember: diagonal and corner bonuses can boost your score!

## Technical Details

- **Pure HTML/CSS/JavaScript**: No backend required
- **Local Storage**: Saves game state automatically
- **Responsive Design**: Works on desktop, tablet, and mobile
- **No Installation**: Just open in any modern web browser

## Running Locally

1. Clone this repository:
```bash
git clone https://github.com/oscar-fern-labs/quiz-bingo-companion.git
```

2. Open `index.html` in your web browser

That's it! No build process or dependencies required.

## Browser Compatibility

Works with all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## License

MIT License - See [LICENSE](LICENSE) file for details

## Contributing

Feel free to open issues or submit pull requests if you have ideas for improvements!

## Credits

Created with ❤️ for Quiz Bingo enthusiasts everywhere.

---

**Enjoy playing Quiz Bingo Companion!** 🎉
