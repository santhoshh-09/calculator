# Ex.No:06 JavaScript Calculator
## Date:08.12.26
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
~~~
cal.html

<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Calculator</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f1ea;
            text-align: center;
        }

        h2 {
            color: #1b2a41;
            margin-top: 50px;
        }

        .calculator {
            width: 260px;
            margin: 30px auto;
            padding: 20px;
            background-color: #1b2a41;
            border-radius: 12px;
        }

        input {
            width: 95%;
            height: 45px;
            margin-bottom: 15px;
            font-size: 22px;
            text-align: right;
            border: none;
            border-radius: 6px;
            background-color: white;
            color: #1b2a41;
        }

        button {
            width: 52px;
            height: 45px;
            margin: 3px;
            font-size: 17px;
            font-weight: bold;
            border: none;
            border-radius: 6px;
            background-color: #e8e5df;
            color: #1b2a41;
            cursor: pointer;
        }

        button:hover {
            background-color: #d4c7a1;
        }

        .operator {
            background-color: #d4af66;
            color: white;
        }

        .clear {
            width: 115px;
            background-color: #b88746;
            color: white;
        }

        .equal {
            background-color: #d4af66;
            color: white;
        }
    </style>
</head>

<body>

    <h2>Simple Calculator</h2>

    <div class="calculator">

        <input type="text" id="display" readonly>

        <br>

        <button onclick="add('7')">7</button>
        <button onclick="add('8')">8</button>
        <button onclick="add('9')">9</button>
        <button class="operator" onclick="add('/')">/</button>

        <br>

        <button onclick="add('4')">4</button>
        <button onclick="add('5')">5</button>
        <button onclick="add('6')">6</button>
        <button class="operator" onclick="add('*')">*</button>

        <br>

        <button onclick="add('1')">1</button>
        <button onclick="add('2')">2</button>
        <button onclick="add('3')">3</button>
        <button class="operator" onclick="add('-')">-</button>

        <br>

        <button onclick="add('0')">0</button>
        <button onclick="add('.')">.</button>
        <button class="equal" onclick="calculate()">=</button>
        <button class="operator" onclick="add('+')">+</button>

        <br>

        <button class="clear" onclick="clearDisplay()">CLEAR</button>

    </div>

    <script>
        function add(value) {
            document.getElementById("display").value += value;
        }

        function calculate() {
            try {
                let result = eval(document.getElementById("display").value);
                document.getElementById("display").value = result;
            }
            catch {
                document.getElementById("display").value = "Error";
            }
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }
    </script>

</body>
</html>
~~~


## OUTPUT
![alt text](<Screenshot 2026-12-09 130712.png>)
![alt text](<Screenshot 2026-12-09 130727.png>)
## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
