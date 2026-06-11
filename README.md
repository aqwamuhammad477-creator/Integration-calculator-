<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Integration Calculator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f4f4f4;
            color: #333;
        }
        .container {
            background-color: #fff;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            max-width: 500px;
            margin: 30px auto;
        }
        h1 {
            color: #0056b3;
            text-align: center;
            margin-bottom: 25px;
        }
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
        }
        input[type="text"],
        input[type="number"] {
            width: calc(100% - 22px);
            padding: 10px;
            margin-bottom: 15px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 16px;
        }
        button {
            background-color: #007bff;
            color: white;
            padding: 12px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
            width: 100%;
            transition: background-color 0.3s ease;
        }
        button:hover {
            background-color: #0056b3;
        }
        .result {
            margin-top: 25px;
            padding: 15px;
            background-color: #e9ecef;
            border-radius: 4px;
            border: 1px solid #ced4da;
            text-align: center;
        }
        .result p {
            margin: 0;
            font-size: 1.1em;
            font-weight: bold;
        }
        .error {
            color: red;
            margin-bottom: 10px;
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Simple Integration Calculator</h1>
        <div class="error" id="error-message"></div>
        <label for="functionInput">Enter Function (e.g., x*x, sin(x), 1/x):</label>
        <input type="text" id="functionInput" value="x*x">

        <label for="lowerLimit">Lower Limit (a):</label>
        <input type="number" id="lowerLimit" value="0">

        <label for="upperLimit">Upper Limit (b):</label>
        <input type="number" id="upperLimit" value="1">

        <label for="numIntervals">Number of Intervals (n):</label>
        <input type="number" id="numIntervals" value="1000" min="10">

        <button onclick="calculateIntegral()">Calculate Integral</button>

        <div class="result" id="result">
            <p>Result: <span id="integral-value"></span></p>
        </div>
    </div>

    <script>
        function calculateIntegral() {
            const functionInput = document.getElementById('functionInput').value;
            const lowerLimit = parseFloat(document.getElementById('lowerLimit').value);
            const upperLimit = parseFloat(document.getElementById('upperLimit').value);
            const numIntervals = parseInt(document.getElementById('numIntervals').value);
            const errorMessage = document.getElementById('error-message');
            const integralValueSpan = document.getElementById('integral-value');

            errorMessage.textContent = ''; // Clear previous errors
            integralValueSpan.textContent = ''; // Clear previous results

            if (isNaN(lowerLimit) || isNaN(upperLimit) || isNaN(numIntervals) || numIntervals < 10) {
                errorMessage.textContent = 'Please enter valid numbers for all fields. Number of intervals must be at least 10.';
                return;
            }
            if (lowerLimit >= upperLimit) {
                errorMessage.textContent = 'Upper limit must be greater than the lower limit.';
                return;
            }

            let func;
            try {
                // Basic parsing for common math functions and operators
                // NOTE: This is a very simplified and NOT robust expression parser.
                // For a real calculator, you'd use a dedicated math expression library.
                func = new Function('x', 'return ' + functionInput
                    .replace(/sin\(/g, 'Math.sin(')
                    .replace(/cos\(/g, 'Math.cos(')
                    .replace(/tan\(/g, 'Math.tan(')
                    .replace(/log\(/g, 'Math.log(') // Natural log
                    .replace(/exp\(/g, 'Math.exp(') // e^x
                    .replace(/\^/g, '**') // Power operator
                );
                // Test the function to catch syntax errors early
                func(0);
            } catch (e) {
                errorMessage.textContent = 'Invalid function entered. Please use valid JavaScript math syntax (e.g., x*x, Math.sin(x)). Error: ' + e.message;
                return;
            }

            const h = (upperLimit - lowerLimit) / numIntervals;
            let integral = 0;

            try {
                // Trapezoidal Rule
                integral += func(lowerLimit);
                integral += func(upperLimit);

                for (let i = 1; i < numIntervals; i++) {
                    const x = lowerLimit + i * h;
                    integral += 2 * func(x);
                }
                integral *= (h / 2);

                integralValueSpan.textContent = integral.toFixed(8); // Display with 8 decimal places
            } catch (e) {
                errorMessage.textContent = 'Error during calculation. Check function and limits. Error: ' + e.message;
            }
        }

        // Initialize with a calculation on page load
        document.addEventListener('DOMContentLoaded', calculateIntegral);
    </script>
</body>
</html>
