<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Business Margin Calculator</title>
    <style>
        /* CSS Variables make it easy to change the theme in one place */
        :root {
            --primary-blue: #2563eb;
            --success-green: #16a34a;
            --bg-dark: #0f172a;
            --card-bg: #1e293b;
            --text-light: #f8fafc;
            --border: #334155;
        }

        body {
            font-family: 'Segoe UI', sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-light);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .calculator-card {
            background-color: var(--card-bg);
            padding: 2rem;
            border-radius: 12px;
            width: 90%;
            max-width: 400px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
        }

        h2 { text-align: center; color: var(--primary-blue); }

        .input-group { margin-bottom: 1.2rem; }

        label { display: block; margin-bottom: 0.5rem; color: #94a3b8; font-size: 0.9rem; }

        input {
            width: 100%;
            padding: 12px;
            border-radius: 6px;
            border: 1px solid var(--border);
            background-color: #0f172a;
            color: white;
            font-size: 1rem;
            /* Important for layout: ensures padding doesn't break width */
            box-sizing: border-box; 
        }

        button {
            width: 100%;
            padding: 14px;
            background-color: var(--primary-blue);
            color: white;
            border: none;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            font-size: 1rem;
        }

        button:hover { opacity: 0.9; }

        .results {
            margin-top: 1.5rem;
            padding-top: 1rem;
            border-top: 1px solid var(--border);
            display: none; /* Hidden until calculation is done */
        }

        .result-item {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.8rem;
        }

        .highlight { color: var(--success-green); font-weight: bold; }
    </style>
</head>
<body>

<div class="calculator-card">
    <h2>Margin Calculator (ZAR)</h2>
    
    <div class="input-group">
        <label for="costInput">Cost Price (R)</label>
        <input type="number" id="costInput" step="0.01" placeholder="0.00">
    </div>

    <div class="input-group">
        <label for="sellingInput">Selling Price (R)</label>
        <input type="number" id="sellingInput" step="0.01" placeholder="0.00">
    </div>

    <button id="calcBtn">Calculate Profit</button>

    <div class="results" id="resultsArea">
        <div class="result-item">
            <span>Gross Profit:</span>
            <span id="displayProfit" class="highlight">R0.00</span>
        </div>
        <div class="result-item">
            <span>Margin Percentage:</span>
            <span id="displayMargin" class="highlight">0%</span>
        </div>
    </div>
</div>

<script>
    // 1. Select elements and store them in variables
    const costField = document.getElementById('costInput');
    const sellingField = document.getElementById('sellingInput');
    const calcBtn = document.getElementById('calcBtn');
    
    const resultsArea = document.getElementById('resultsArea');
    const displayProfit = document.getElementById('displayProfit');
    const displayMargin = document.getElementById('displayMargin');

    // 2. Add an Event Listener (better practice than 'onclick' in HTML)
    calcBtn.addEventListener('click', () => {
        // Convert string inputs to floating point numbers
        const costValue = parseFloat(costField.value);
        const sellingValue = parseFloat(sellingField.value);

        // 3. Validation: Check if the numbers are valid and selling is not zero
        if (isNaN(costValue) || isNaN(sellingValue) || sellingValue <= 0) {
            alert("Please enter valid prices. Selling price must be greater than 0.");
            return;
        }

        // 4. The Math
        const profit = sellingValue - costValue;
        
        /* Margin Formula: (Profit / Selling Price) * 100
           This tells you what % of the selling price is actual profit.
        */
        const marginPercentage = (profit / sellingValue) * 100;

        // 5. Update the UI
        // .toFixed(2) ensures we only show 2 decimal places (cents)
        displayProfit.innerText = `R${profit.toFixed(2)}`;
        displayMargin.innerText = `${marginPercentage.toFixed(2)}%`;

        // Make the hidden results section visible
        resultsArea.style.display = 'block';
    });
</script>

</body>
</html>
