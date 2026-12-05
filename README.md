# Hover Word Search Game

A browser-based Word Search Puzzle Generator built using **HTML, CSS, and JavaScript**. The application allows users to generate word search puzzles from custom text, interactively find hidden words, and open a printable PDF version of the puzzle.

## Features

- **Custom Word Input:** Paste text to generate a puzzle using words extracted from the text.
- **Adjustable Grid Size:** Choose a grid size between 8×8 and 25×25.
- **Automatic Puzzle Generation:** Randomly places words horizontally, vertically, and diagonally, including backwards.
- **Interactive Word Selection:** Click and drag across letters to find hidden words.
- **Colour-Coded Word Detection:** Each word is assigned a colour when found.
- **Numbered Word List:** Displays words in an organised, numbered list.
- **Automatic Word Tracking:** Found words are crossed out using their assigned colours.
- **PDF Generation:** Generates a neatly structured PDF containing the puzzle grid and numbered word list.
- **Browser PDF Viewer:** Opens the generated PDF in a new browser tab, allowing users to view, print, zoom, or download it.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layout |
| JavaScript | Puzzle generation and game functionality |
| jsPDF | PDF document generation |

## Getting Started

### Requirements
- A modern web browser.
- Internet connection to load the external Google Fonts and jsPDF library.

### Installation

1. Download or clone the project.
2. Open the project folder.
3. Locate `index.html`.
4. Open `index.html` in your web browser.

No server or database is required.

## How to Use

1. Paste text into the input area.
2. Select your preferred grid size.
3. Click **Generate** to create the puzzle.
4. Find words by clicking and dragging across the letters.
5. Successfully identified words are highlighted in different colours.
6. The corresponding words in the word list are crossed out.
7. Click **Open PDF** to generate and view the printable puzzle.
8. Use the browser's PDF controls to print or download the document.

## Project Structure

```text
Hover-Word-Search/
│
└── index.html
```

The application is contained in a single HTML file, including its CSS styling and JavaScript functionality.

## PDF Output

The generated PDF includes:
- A centred puzzle title.
- A neatly arranged letter grid.
- A numbered word list.
- Structured spacing and page layout.
- Additional pages when the word list requires them.

The PDF opens directly in the browser rather than automatically downloading.

## Limitations

- Words must contain at least four letters.
- Words longer than the selected grid size are excluded.
- Some words may fail to fit if the grid is too crowded.
- The colour palette contains ten colours that repeat when more than ten words are used.
- Internet access is required to load the external jsPDF library.

## Future Improvements

- Add difficulty levels.
- Add a timer and scoring system.
- Include a solution or answer-key PDF.
- Allow users to customise puzzle colours.
- Add automatic puzzle validation.
- Support saving and loading generated puzzles.

## Author

Developed as a beginner-friendly web development project demonstrating HTML, CSS, JavaScript, interactive DOM manipulation, randomised puzzle generation, and PDF creation.
