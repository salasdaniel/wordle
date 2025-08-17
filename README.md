# Wordle

A simple web-based implementation of the popular Wordle game. Guess the hidden word in six tries! This project is built using vanilla JavaScript, HTML, and CSS.

## Features
- Interactive Wordle gameplay in your browser
- Responsive design for desktop and mobile
- Visual feedback for correct, misplaced, and incorrect letters
- Word list management

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, etc.)
- No installation required

### Running Locally
1. Clone this repository:
	```sh
	git clone https://github.com/salasdaniel/wordle.git
	```
2. Open the `index.html` file in your browser.

### Folder Structure
```
wordle/
├── app.js        # Main game logic
├── data.js       # Word list and data
├── index.html    # Main HTML file
├── style.css     # Stylesheet
└── README.md     # Project documentation
```

## How to Play
1. Enter a five-letter word guess.
2. After each guess, the color of the tiles will change to show how close your guess was to the word.
	- Green: Correct letter in the correct position
	- Yellow: Correct letter in the wrong position
	- Gray: Letter not in the word
3. You have six attempts to guess the word.

## Customization
- You can modify the word list in `data.js` to add or remove words.
- Feel free to adjust styles in `style.css` to personalize the look.

## Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.


## Author
- Daniel Salas ([salasdaniel](https://github.com/salasdaniel))
