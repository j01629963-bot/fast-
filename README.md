<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FAST WIN Premium</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }
        body {
            background-color: #f5f5f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        .app-container {
            width: 100%;
            max-width: 420px;
            background-color: #f7f9fe;
            min-height: 100vh;
            box-shadow: 0 0 15px rgba(0,0,0,0.1);
            display: flex;
            flex-direction: column;
            padding-bottom: 30px;
        }
        /* Top Navigation Header */
        .header {
            background: linear-gradient(135deg, #1e3a8a, #3b82f6);
            color: white;
            padding: 15px;
            text-align: center;
            font-size: 24px;
            font-weight: bold;
            letter-spacing: 1px;
        }
        /* Wallet Card */
        .wallet-card {
            background: white;
            margin: 12px;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.04);
            text-align: center;
        }
        .wallet-title { color: #666; font-size: 14px; }
        .wallet-balance {
            font-size: 32px;
            font-weight: bold;
            color: #1e3a8a;
            margin: 8px 0 15px 0;
        }
        .wallet-actions { display: flex; justify-content: space-around; gap: 10px; }
        .w-btn {
            flex: 1;
            padding: 12px;
            border-radius: 25px;
            border: none;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            color: white;
        }
        .w-btn.withdraw { background-color: #ff5252; }
        .w-btn.deposit { background-color: #22c55e; }

        /* Deposit Modal Box */
        .deposit-box {
            display: none;
            background-color: #fffbeb;
            border: 2px dashed #f59e0b;
            margin: 0 12px 12px 12px;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
        }
        .qr-placeholder {
            width: 160px;
            height: 160px;
            margin: 10px auto;
            background-color: white;
            border: 1px solid #ddd;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 5px;
        }
        .qr-placeholder img { width: 100%; height: 100%; }
        .upi-id {
            background-color: #fef3c7;
            padding: 6px 12px;
            font-family: monospace;
            font-weight: bold;
            color: #b45309;
            display: inline-block;
            margin: 5px 0;
            border-radius: 6px;
        }
        .input-field {
            width: 85%;
            padding: 10px;
            margin: 8px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 14px;
            text-align: center;
        }

        /* Withdrawal Modal Box */
        .withdraw-box {
            display: none;
            background-color: #f0fdf4;
            border: 2px dashed #22c55e;
            margin: 0 12px 12px 12px;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
        }
        .select-field {
            width: 85%;
            padding: 10px;
            margin: 5px 0;
            border-radius: 5px;
            border: 1px solid #ccc;
        }

        /* Time Section */
        .time-box {
            background: linear-gradient(135deg, #3b82f6, #60a5fa);
            margin: 0 12px;
            padding: 12px;
            border-radius: 10px;
            color: white;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .time-left {
            font-size: 20px;
            font-weight: bold;
            background: white;
            color: #1e3a8a;
            padding: 4px 10px;
            border-radius: 5px;
        }

        /* Main Game Panels */
        .game-panel {
            background: white;
            margin: 12px;
            padding: 15px;
            border-radius: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.04);
        }
        .color-row { display: flex; justify-content: space-between; gap: 8px; margin-bottom: 15px; }
        .c-btn {
            flex: 1; padding: 12px 0; border: none; border-radius: 8px;
            color: white; font-size: 16px; font-weight: bold; cursor: pointer;
        }
        .bg-green { background-color: #22c55e; }
        .bg-violet { background-color: #b86ff8; }
        .bg-red { background-color: #ef4444; }

        .numbers-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 10px; margin-bottom: 15px; }
        .num-btn {
            aspect-ratio: 1; border-radius: 50%; border: 2px solid #e5e7eb;
            background: #f9fafb; font-size: 18px; font-weight: bold; color: #374151;
            cursor: pointer; display: flex; justify-content: center; align-items: center;
        }
        .num-btn.g { border-color: #22c55e; color: #22c55e; }
        .num-btn.r { border-color: #ef4444; color: #ef4444; }
        .num-btn.v { border-color: #b86ff8; color: #b86ff8; }

        /* Big / Small Animation Changes (बार-बार रंग बदलने के लिए) */
        .big-small-row { display: flex; gap: 10px; }
        .bs-btn { 
            flex: 1; 
            padding: 12px 0; 
            border: none; 
            border-radius: 25px; 
            font-size: 16px; 
            font-weight: bold; 
            color: white; 
            cursor: pointer; 
            transition: all 0.3s ease;
        }
        
        /* Big Button Animation */
        .btn-big { 
            animation: changeColorBig 2s infinite alternate; 
        }
        @keyframes changeColorBig {
            0% { background-color: #ffa114; transform: scale(1); }
            50% { background-color: #e67e22; }
            100% { background-color: #d35400; transform: scale(1.02); }
        }

        /* Small Button Animation */
        .btn-small { 
            animation: changeColorSmall 2s infinite alternate; 
        }
        @keyframes changeColorSmall {
            0% { background-color: #4cc3ff; transform: scale(1); }
            50% { background-color: #2980b9; }
            100% { background-color: #1f3a60; transform: scale(1.02); }
        }

        /* Game History Table Section */
        .history-section {
            background: white; margin: 12px; border-radius: 15px; overflow: hidden; box-shadow: 0 4px 10px rgba(0,0,0,0.04);
        }
        .history-title { background-color: #1e3a8a; color: white; padding: 12px; font-weight: bold; font-size: 15px; }
        .history-table { width: 100%; border-collapse: collapse; text-align: center; font-size: 14px; }
        .history-table th { background-color: #f9fafb; padding: 10px; color: #6b7280; }
        .history-table td { padding: 12px 10px; border-bottom: 1px solid #f3f4f6; }
        .dot { height: 12px; width: 12px; border-radius: 50%; display: inline-block; }
        
        .alert-box {
            position: fixed; top: 20px; left: 50%; transform: translateX(-50%);
            background: rgba(0,0,0,0.9); color: white; padding: 12px 24px;
            border-radius: 20px; font-size: 14px; display: none; z-index: 1000; text-align: center;
        }
    </style>
</head>
<body>

    <div id="toast" class="alert-box"></div>

    <div class="app-container">
        <!-- Header -->
        <div class="header">FAST WIN</div>

        <!-- Wallet Card -->
        <div class="wallet-card">
            <div class="wallet-title">Fast Win Balance</div>
            <div class="wallet-balance">₹ <span id="balance">10.00</span></div>
            <div class="wallet-actions">
                <button class="w-btn withdraw" onclick="toggleWithdraw()">Withdraw</button>
                <button class="w-btn deposit" onclick="toggleDeposit()">Deposit</button>
            </div>
        </div>

        <!-- Deposit Box -->
        <div id="depositSection" class="deposit-box">
            <b style="color: #333;">स्कैनर से पे करें (10% बोनस लागू):</b><br>
            <div class="qr-placeholder">
                <img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=upi://pay?pa=0sangam@fam" alt="Scan to Pay">
            </div>
            <div class="upi-id">0sangam@fam</div><br>
            
            <input type="number" id="depositAmount" class="input-field" placeholder="डिपॉजिट राशि दर्ज करें (Min ₹20)"><br>
            <input type="text" id="utrNumber" class="input-field" placeholder="12 अंकों का UTR / Transaction No डालें"><br>
            <button class="w-btn deposit" style="padding: 8px 20px; font-size:14px; margin-top:5px;" onclick="processDeposit()">Submit Payment</button>
        </div>

        <!-- Withdrawal Box (5 Methods) -->
        <div id="withdrawSection" class="withdraw-box">
            <b style="color: #333;">विथड्रॉल (पैसे निकालें)</b><br>
            <select id="withdrawMethod" class="select-field">
                <option value="Paytm">Paytm Wallet</option>
                <option value="PhonePe">PhonePe</option>
                <option value="GooglePay">Google Pay</option>
                <option value="UPI">UPI ID</option>
                <option value="Bank">Bank Transfer</option>
            </select><br>
            <input type="number" id="withdrawAmount" class="input-field" placeholder="राशि दर्ज करें (Min ₹110)"><br>
            <input type="text" id="withdrawDetails" class="input-field" placeholder="नंबर या डिटेल्स डालें"><br>
            <button class="w-btn withdraw" style="padding: 8px 20px; font-size:14px; margin-top:5px;" onclick="processWithdraw()">Withdraw Submit</button>
        </div>

        <!-- Timer Card -->
        <div class="time-box">
            <div>
                <span style="font-size: 14px; opacity: 0.9;">WinGo 30sec</span><br>
                <small style="font-size: 11px; opacity: 0.7;">Period: 2026062410052</small>
            </div>
            <div>
                <span style="font-size: 12px; opacity: 0.8;">Time remaining</span>
                <div class="time-left" id="timer">00:22</div>
            </div>
        </div>

        <!-- Game Betting Panel -->
        <div class="game-panel">
            <div class="color-row">
                <button class="c-btn bg-green" onclick="bet('Green')">Green</button>
                <button class="c-btn bg-violet" onclick="bet('Violet')">Violet</button>
                <button class="c-btn bg-red" onclick="bet('Red')">Red</button>
            </div>

            <div class="numbers-grid">
                <button class="num-btn v" onclick="bet('0')">0</button>
                <button class="num-btn g" onclick="bet('1')">1</button>
                <button class="num-btn r" onclick="bet('2')">2</button>
                <button class="num-btn g" onclick="bet('3')">3</button>
                <button class="num-btn r" onclick="bet('4')">4</button>
                <button class="num-btn g" onclick="bet('5')">5</button>
                <button class="num-btn r" onclick="bet('6')">6</button>
                <button class="num-btn g" onclick="bet('7')">7</button>
                <button class="num-btn r" onclick="bet('8')">8</button>
                <button class="num-btn g" onclick="bet('9')">9</button>
            </div>

            <!-- Big and Small with Color Changing Effect -->
            <div class="big-small-row">
                <button class="bs-btn btn-big" onclick="bet('Big')">Big</button>
                <button class="bs-btn btn-small" onclick="bet('Small')">Small</button>
            </div>
        </div>

        <!-- History Section -->
        <div class="history-section">
            <div class="history-title">Game history</div>
            <table class="history-table">
                <thead>
                    <tr><th>Period</th><th>Number</th><th>Big Small</th><th>Color</th></tr>
                </thead>
                <tbody>
                    <tr><td>...2040</td><td style="color:#ef4444; font-weight:bold;">4</td><td>Small</td><td><span class="dot bg-red"></span></td></tr>
                    <tr><td>...2039</td><td style="color:#ef4444; font-weight:bold;">4</td><td>Small</td><td><span class="dot bg-red"></span></td></tr>
                    <tr><td>...2038</td><td style="color:#ef4444; font-weight:bold;">2</td><td>Small</td><td><span class="dot bg-red"></span></td></tr>
                </tbody>
            </table>
        </div>
    </div>

    <script>
        let balanceHasBeenDeposited = false;

        function toggleDeposit() {
            document.getElementById('withdrawSection').style.display = "none";
            const ds = document.getElementById('depositSection');
            ds.style.display = (ds.style.display === "block") ? "none" : "block";
        }

        function toggleWithdraw() {
            document.getElementById('depositSection').style.display = "none";
            const ws = document.getElementById('withdrawSection');
            ws.style.display = (ws.style.display === "block") ? "none" : "block";
        }

        function processDeposit() {
            let amt = parseFloat(document.getElementById('depositAmount').value);
            let utr = document.getElementById('utrNumber').value.trim();
            let bal = parseFloat(document.getElementById('balance').innerText);

            if (!amt || !utr) {
                showToast("कृपया राशि और UTR नंबर दोनों भरें!");
                return;
            }
            if (amt < 20) {
                showToast("न्यूनतम डिपॉजिट ₹20 होना चाहिए!");
                return;
            }
            if (utr.length < 12) {
                showToast("कृपया सही 12 अंकों का UTR नंबर डालें!");
                return;
            }

            let bonus = amt * 0.10;
            let totalAdded = amt + bonus;
            bal += totalAdded;

            document.getElementById('balance').innerText = bal.toFixed(2);
            balanceHasBeenDeposited = true;

            document.getElementById('depositAmount').value = "";
            document.getElementById('utrNumber').value = "";
            document.getElementById('depositSection').style.display = "none";

            showToast("🎉 डिपॉजिट सफल!\n10% बोनस के साथ ₹" + totalAdded.toFixed(2) + " आपके वॉलेट में जोड़ दिए गए हैं।");
        }

        function processWithdraw() {
            let amt = parseFloat(document.getElementById('withdrawAmount').value);
            let details = document.getElementById('withdrawDetails').value;
            let method = document.getElementById('withdrawMethod').value;
            let bal = parseFloat(document.getElementById('balance').innerText);

            if (!amt || !details) {
                showToast("कृपया सभी डिटेल्स भरें!");
                return;
            }
            if (amt < 110) {
                showToast("न्यूनतम विथड्रॉल ₹110 है!");
                return;
            }
            if (amt > bal) {
                showToast("अपर्याप्त बैलेंस!");
                return;
            }

            bal -= amt;
            document.getElementById('balance').innerText = bal.toFixed(2);
            document.getElementById('withdrawSection').style.display = "none";

            showToast("🎉 " + method + " विथड्रॉल सफल!\nआपका पैसा 24 घंटे में क्रेडिट कर दिया जाएगा।");
        }

        function showToast(msg) {
            const t = document.getElementById('toast');
            t.innerText = msg;
            t.style.display = "block";
            setTimeout(() => { t.style.display = "none"; }, 3500);
        }

        function bet(choice) {
            if (!balanceHasBeenDeposited) {
                showToast("⚠️ Recharge Needed to Play!\nगेम खेलने के लिए पहले कम से कम ₹20 का डिपॉजिट करें।");
                return;
            }

            let bal = parseFloat(document.getElementById('balance').innerText);
            if (bal < 10) {
                showToast("कम से कम ₹10 का बैलेंस होना चाहिए!");
                return;
            }

            bal -= 10;
            
            const winChance = 0.30;
            if (Math.random() < winChance) {
                bal += 20;
                document.getElementById('balance').innerText = bal.toFixed(2);
                showToast("🎉 आप जीत गए! चॉइस: " + choice);
            } else {
                document.getElementById('balance').innerText = bal.toFixed(2);
                showToast("❌ आप हार गए! अगली बार प्रयास करें।");
            }
        }

        let count = 22;
        setInterval(() => {
            count--;
            if (count < 0) count = 30;
            document.getElementById('timer').innerText = "00:" + (count < 10 ? "0" + count : count);
        }, 1000);
    </script>
</body>
</html>
