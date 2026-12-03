# Hangman-Game

Hangman is a word-guessing game I first wrote in Python, then rebuilt as a website anyone can play in the browser.

You start with 10 guesses and try to uncover a hidden word one letter at a time. A wrong consonant costs 1 guess and a wrong vowel costs 2. If you get stuck, the "!" help reveals a hidden letter for 3 guesses. When you win, your score is the guesses you have left + 4 × the word's unique letters + 3 × the word's length.

Features

A gallows drawing that builds with each lost guess
Optional help hint
Keyboard and touch support
Best score saved for each difficulty
Dark mode and a mobile-friendly layout

What I learned: structuring a program as small helper functions, debugging with unit tests, and turning working Python logic into a web version.

Built with: Python (original version), HTML, CSS and JavaScript (web version).
