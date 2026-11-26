<!DOCTYPE html>
<html>
<head>
    <title>Sudoku Game</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f0f4f8;
            text-align: center;
            margin: 0;
            padding: 20px;
        }

        h1 {
            color: #2c3e50;
        }

        .game {
            background: white;
            padding: 20px;
            max-width: 420px;
            margin: auto;
            border-radius: 12px;
            box-shadow: 0 4px 10px #ccc;
        }

        #board {
            display: grid;
            grid-template-columns: repeat(9, 1fr);
            margin: 20px auto;
            border: 3px solid #333;
        }

        .cell {
            width: 100%;
            aspect-ratio: 1;
            box-sizing: border-box;
            border: 1px solid #aaa;
            font-size: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
        }

        /* Thick borders for 3x3 boxes */
        .cell:nth-child(3n) {
            border-right: 2px solid #333;
        }

        .cell:nth-child(9n) {
            border-right: none;
        }

        .cell:nth-child(n+19):nth-child(-n+27),
        .cell:nth-child(n+46):nth-child(-n+54) {
            border-bottom: 2px solid #333;
        }

        .fixed {
            background: #e2e8f0;
            font-weight: bold;
            color: #333;
        }

        .selected {
            background: #bde0fe !important;
        }

        .highlight {
            background: #eef6ff;
        }

        .wrong {
            color: red;
        }

        .numbers button, .controls button {
            padding: 10px;
            margin: 4px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 15px;
        }

        .numbers button {
            background: #dbeafe;
        }

        .controls button {
            background: #2563eb;
            color: white;
        }

        button:hover {
            opacity: 0.8;
        }

        #message {
            font-weight: bold;
            margin: 12px;
            color: green;
        }

        footer {
            margin-top: 20px;
            color: #555;
            font-size: 14px;
        }
    </style>
</head>

<body>

    <h1>Sudoku Game</h1>

    <div class="game">
        <p>
            Time: <span id="timer">00:00</span> |
            Mistakes: <span id="mistakes">0</span>
        </p>

        <div id="board"></div>

        <div class="numbers">
            <button onclick="enterNumber(1)">1</button>
            <button onclick="enterNumber(2)">2</button>
            <button onclick="enterNumber(3)">3</button>
            <button onclick="enterNumber(4)">4</button>
            <button onclick="enterNumber(5)">5</button>
            <button onclick="enterNumber(6)">6</button>
            <button onclick="enterNumber(7)">7</button>
            <button onclick="enterNumber(8)">8</button>
            <button onclick="enterNumber(9)">9</button>
        </div>

        <div class="controls">
            <button onclick="eraseCell()">Erase</button>
            <button onclick="giveHint()">Hint</button>
            <button onclick="checkGame()">Check</button>
            <button onclick="resetGame()">Reset</button>
            <button onclick="newGame()">New Game</button>
        </div>

        <p id="message"></p>
    </div>

    <footer>
        Made by Mayank Jaiswal
    </footer>

    <script>
        // Sudoku puzzle
        const puzzle = [
            [5,3,0,0,7,0,0,0,0],
            [6,0,0,1,9,5,0,0,0],
            [0,9,8,0,0,0,0,6,0],
            [8,0,0,0,6,0,0,0,3],
            [4,0,0,8,0,3,0,0,1],
            [7,0,0,0,2,0,0,0,6],
            [0,6,0,0,0,0,2,8,0],
            [0,0,0,4,1,9,0,0,5],
            [0,0,0,0,8,0,0,7,9]
        ];

        // Correct solution
        const solution = [
            [5,3,4,6,7,8,9,1,2],
            [6,7,2,1,9,5,3,4,8],
            [1,9,8,3,4,2,5,6,7],
            [8,5,9,7,6,1,4,2,3],
            [4,2,6,8,5,3,7,9,1],
            [7,1,3,9,2,4,8,5,6],
            [9,6,1,5,3,7,2,8,4],
            [2,8,7,4,1,9,6,3,5],
            [3,4,5,2,8,6,1,7,9]
        ];

        let board = [];
        let selectedCell = null;
        let mistakes = 0;
        let seconds = 0;
        let timerInterval;

        // Start the game
        function startGame() {
            board = puzzle.map(row => [...row]);
            mistakes = 0;
            seconds = 0;

            document.getElementById("mistakes").innerText = mistakes;
            document.getElementById("message").innerText = "";

            clearInterval(timerInterval);
            startTimer();
            createBoard();
        }

        // Create Sudoku board
        function createBoard() {
            const boardElement = document.getElementById("board");
            boardElement.innerHTML = "";

            for (let row = 0; row < 9; row++) {
                for (let col = 0; col < 9; col++) {

                    const cell = document.createElement("div");
                    cell.classList.add("cell");

                    if (puzzle[row][col] !== 0) {
                        cell.innerText = puzzle[row][col];
                        cell.classList.add("fixed");
                    } else if (board[row][col] !== 0) {
                        cell.innerText = board[row][col];
                    }

                    cell.onclick = function() {
                        selectCell(row, col);
                    };

                    boardElement.appendChild(cell);
                }
            }
        }

        // Select a cell
        function selectCell(row, col) {
            selectedCell = [row, col];

            const cells = document.querySelectorAll(".cell");
            cells.forEach(cell => {
                cell.classList.remove("selected", "highlight");
            });

            cells.forEach((cell, index) => {
                const r = Math.floor(index / 9);
                const c = index % 9;

                if (r === row || c === col) {
                    cell.classList.add("highlight");
                }
            });

            cells[row * 9 + col].classList.add("selected");
        }

        // Enter number
        function enterNumber(number) {
            if (selectedCell === null) {
                alert("Please select a cell first!");
                return;
            }

            const row = selectedCell[0];
            const col = selectedCell[1];

            if (puzzle[row][col] !== 0) {
                alert("This cell cannot be changed!");
                return;
            }

            board[row][col] = number;
            createBoard();
            selectCell(row, col);
        }

        // Erase selected cell
        function eraseCell() {
            if (selectedCell === null) return;

            const row = selectedCell[0];
            const col = selectedCell[1];

            if (puzzle[row][col] === 0) {
                board[row][col] = 0;
                createBoard();
                selectCell(row, col);
            }
        }

        // Give a hint
        function giveHint() {
            if (selectedCell === null) {
                alert("Select a cell first!");
                return;
            }

            const row = selectedCell[0];
            const col = selectedCell[1];

            if (puzzle[row][col] !== 0) {
                alert("Select an empty cell!");
                return;
            }

            board[row][col] = solution[row][col];
            createBoard();
            selectCell(row, col);
        }

        // Check solution
        function checkGame() {
            let correct = true;

            for (let row = 0; row < 9; row++) {
                for (let col = 0; col < 9; col++) {
                    if (board[row][col] !== solution[row][col]) {
                        correct = false;
                    }
                }
            }

            if (correct) {
                document.getElementById("message").innerText =
                    "Congratulations! Sudoku Completed!";
                clearInterval(timerInterval);
            } else {
                document.getElementById("message").innerText =
                    "Some numbers are incorrect or missing!";
                mistakes++;
                document.getElementById("mistakes").innerText = mistakes;
            }
        }

        // Reset game
        function resetGame() {
            startGame();
        }

        // New game
        function newGame() {
            startGame();
        }

        // Timer
        function startTimer() {
            timerInterval = setInterval(function() {
                seconds++;

                let min = Math.floor(seconds / 60);
                let sec = seconds % 60;

                document.getElementById("timer").innerText =
                    String(min).padStart(2, "0") + ":" +
                    String(sec).padStart(2, "0");
            }, 1000);
        }

        // Start when page loads
        startGame();
    </script>

</body>
</html>
