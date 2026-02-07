# Valentine-Case-File
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Patient Case File: Abhishek Kaushal</title>
    <style>
        :root {
            --folder-color: #f3d2c1;
            --paper-color: #fefefe;
            --accent-red: #d90429;
            --text-color: #2b2d42;
        }

        body {
            background-color: #ffe5e5;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }

        /* The Case File Container */
        .case-file {
            background-color: var(--folder-color);
            width: 350px;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            position: relative;
            cursor: pointer;
            transition: transform 0.3s ease;
            text-align: center;
            border: 2px solid #e0b090;
        }

        .case-file:hover {
            transform: translateY(-5px);
        }

        /* The "Confidential" Stamp */
        .stamp {
            border: 3px solid var(--accent-red);
            color: var(--accent-red);
            font-size: 1.5rem;
            font-weight: bold;
            display: inline-block;
            padding: 5px 15px;
            transform: rotate(-10deg);
            margin-bottom: 20px;
            opacity: 0.8;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        /* Text Styling */
        h1 {
            font-size: 1.2rem;
            margin-bottom: 30px;
            text-decoration: underline;
        }

        .info-group {
            text-align: left;
            margin: 15px 0;
            padding: 10px;
            background: rgba(255,255,255,0.4);
            border-radius: 5px;
        }

        .label {
            font-weight: bold;
            font-size: 0.8rem;
            color: #666;
            display: block;
            margin-bottom: 5px;
        }

        .value {
            font-size: 1.1rem;
            font-weight: bold;
            color: var(--text-color);
        }

        .btn-open {
            background-color: var(--text-color);
            color: white;
            border: none;
            padding: 10px 20px;
            margin-top: 20px;
            font-family: inherit;
            cursor: pointer;
            border-radius: 5px;
            font-size: 1rem;
        }

        /* Hidden Proposal Section */
        #proposal-content {
            display: none;
            background: var(--paper-color);
            padding: 20px;
            border-radius: 5px;
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            box-sizing: border-box;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 10;
        }

        .diagnosis {
            font-size: 1.5rem;
            color: var(--accent-red);
            margin-bottom: 20px;
        }

        .buttons {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }

        .btn-yes {
            background-color: #2ecc71;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            font-family: inherit;
            cursor: pointer;
            font-size: 1.1rem;
        }

        .btn-no {
            background-color: var(--accent-red);
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            font-family: inherit;
            cursor: pointer;
            font-size: 1.1rem;
            position: relative; 
        }
        
        /* Final Success Message */
        #success-message {
            display: none;
            text-align: center;
        }

        img {
            max-width: 100px;
            margin-bottom: 10px;
        }

    </style>
</head>
<body>

    <div class="case-file" id="caseFile">
        <div class="stamp">TOP SECRET</div>
        
        <h1>MEDICAL CASE FILE</h1>

        <div class="info-group">
            <span class="label">PATIENT NAME:</span>
            <span class="value">Abhishek Kaushal</span>
        </div>

        <div class="info-group">
            <span class="label">ATTENDING PHYSICIAN:</span>
            <span class="value">Dr. Jahanvi Kaushal 🩺</span>
        </div>

        <button class="btn-open" onclick="openCase()">OPEN CASE FILE</button>

        <div id="proposal-content">
            <div id="question-view">
                <div class="stamp" style="border-color: #2b2d42; color: #2b2d42; transform: none; font-size: 1rem;">DIAGNOSIS REPORT</div>
                <p><strong>Symptoms:</strong> Rapid heartbeat, butterflies in stomach, constant smiling.</p>
                <p><strong>Diagnosis:</strong> Severely in love.</p>
                <h2 class="diagnosis">Will you be my Valentine?</h2>
                
                <div class="buttons">
                    <button class="btn-yes" onclick="acceptProposal()">YES! (Prescribe Love)</button>
                    <button class="btn-no" id="noBtn" onmouseover="moveButton()">NO</button>
                </div>
            </div>

            <div id="success-message">
                <h1>💖 TREATMENT SUCCESSFUL! 💖</h1>
                <p>The doctor is in!</p>
                <p>See you on Feb 14th, Abhishek.</p>
            </div>
        </div>
    </div>

    <script>
        function openCase() {
            document.getElementById('proposal-content').style.display = 'flex';
        }

        function moveButton() {
            var x = Math.random() * (window.innerWidth - 100);
            var y = Math.random() * (window.innerHeight - 50);
            var btn = document.getElementById('noBtn');
            btn.style.position = 'fixed';
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
        }

        function acceptProposal() {
            document.getElementById('question-view').style.display = 'none';
            document.getElementById('success-message').style.display = 'block';
            
            // Add some confetti effect (simple emoji rain)
            setInterval(createHeart, 300);
        }

        function createHeart() {
            const heart = document.createElement('div');
            heart.innerHTML = '❤️';
            heart.style.position = 'fixed';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.top = '-50px';
            heart.style.fontSize = '24px';
            heart.style.animation = 'fall 3s linear';
            document.body.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 3000);
        }

        // Add CSS animation for hearts
        const style = document.createElement('style');
        style.innerHTML = `
            @keyframes fall {
                to { transform: translateY(100vh); }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
index.html
