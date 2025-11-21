<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Guessing Game Website</title>
    <!-- Link to our CSS file -->
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Welcome to My Game Site!</h1>
        <p>A simple place for simple fun.</p>
    </header>

    <main>
        <section class="game-container">
            <h2>Guess the Number Game</h2>
            <p>Guess a number between 1 and 100.</p>
            
            <div class="game-area">
                <input type="number" id="guessInput" min="1" max="100" placeholder="Enter your guess">
                <button id="submitGuess">Submit Guess</button>
            </div>

            <div class="result-area">
                <p id="message">Enter your first guess!</p>
                <p>Guesses remaining: <span id="guessesLeft">10</span></p>
                <button id="resetGame" style="display: none;">Play Again</button>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 My Game Site. All rights reserved.</p>
    </footer>

    <!-- Link to our JavaScript file -->
    <script src="script.js"></script>
</body>
</html>
