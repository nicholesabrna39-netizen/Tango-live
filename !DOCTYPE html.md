<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>Tango Live Mod</title>  
  <script src="https://telegram.org/js/telegram-web-app.js"></script>  
  <style>  
    :root {  
      --primary: #00c853;  
      --bg: #0a0a0a;  
      --card: #1f1f1f;  
    }  
    * { margin: 0; padding: 0; box-sizing: border-box; }  
    body {  
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;  
      background: var(--bg);  
      color: #fff;  
      min-height: 100vh;  
      padding: 20px 15px;  
      line-height: 1.5;  
    }  
    .container {  
      max-width: 420px;  
      margin: 0 auto;  
      background: var(--card);  
      border-radius: 16px;  
      overflow: hidden;  
      box-shadow: 0 10px 30px rgba(0,0,0,0.5);  
    }  
    header {  
      background: linear-gradient(135deg, #00c853, #64dd17);  
      padding: 20px;  
      text-align: center;  
      color: #000;  
    }  
    h1 { font-size: 28px; margin-bottom: 4px; }  
    .version { font-size: 14px; opacity: 0.9; }  
    .live-stats {  
      display: flex;  
      justify-content: center;  
      gap: 20px;  
      margin: 15px 0;  
      font-weight: bold;  
    }  
    .step { padding: 25px 20px; display: none; }  
    .step.active { display: block; }  
    input, button {  
      width: 100%;  
      padding: 16px;  
      margin: 12px 0;  
      border-radius: 12px;  
      font-size: 16px;  
    }  
    input {  
      background: #333;  
      border: none;  
      color: #fff;  
    }  
    button {  
      background: var(--primary);  
      color: #000;  
      font-weight: bold;  
      border: none;  
      cursor: pointer;  
    }  
    button:hover { opacity: 0.9; }  
    .success { color: #00c853; font-size: 60px; text-align: center; margin: 20px 0; }  
    .platform-btn {  
      display: inline-block;  
      width: 48%;  
      text-align: center;  
      padding: 20px;  
      background: #333;  
      border-radius: 12px;  
      margin: 8px 1%;  
      font-weight: bold;  
    }  
    .platform-btn.active { background: var(--primary); color: #000; }  
    .recent {  
      background: #111;  
      padding: 15px;  
      margin-top: 20px;  
      border-radius: 12px;  
      font-size: 13px;  
    }  
    .feed-item {  
      display: flex;  
      justify-content: space-between;  
      padding: 8px 0;  
      border-bottom: 1px solid #333;  
    }  
    .feed-item:last-child { border: none; }  
    .checkmark { color: #00c853; font-size: 18px; }  
    .loading { text-align: center; padding: 30px; }  
  </style>  
</head>  
<body>  
  <div class="container">  
    <!-- Step 1: Hero + Username -->  
    <div id="step1" class="step active">  
      <header>  
        <h1>Tango Live Mod</h1>  
        <p class="version">iOS & Android • v9.3</p>  
        <div class="live-stats">  
          <span id="online">283 Online</span>  
          <span id="slots">26 Slots Left</span>  
        </div>  
      </header>  
      <div style="padding: 25px 20px;">  
        <h2 style="text-align:center; margin-bottom:15px;">Enter your Username</h2>  
        <p style="text-align:center; color:#aaa; margin-bottom:20px;">Enter your Tango username to continue</p>  
        <input type="text" id="username" placeholder="Username" autocomplete="off">  
        <button onclick="nextStep(2)">Continue</button>  
      </div>  
    </div>  
  
    <!-- Step 2: Platform Selection -->  
    <div id="step2" class="step">  
      <div style="padding: 25px 20px;">  
        <h2 style="text-align:center; margin-bottom:20px;">Select Your Platform</h2>  
        <p style="text-align:center; color:#aaa; margin-bottom:25px;">Choose your device platform</p>  
        <div style="text-align:center;">  
          <div class="platform-btn" id="iosBtn" onclick="selectPlatform('iOS')">iOS</div>  
          <div class="platform-btn" id="androidBtn" onclick="selectPlatform('Android')">Android</div>  
        </div>  
        <button onclick="nextStep(3)" id="platformContinue" style="display:none; margin-top:30px;">Continue</button>  
      </div>  
    </div>  
  
    <!-- Step 3: Verifying -->  
    <div id="step3" class="step">  
      <div class="loading">  
        <h2>Verifying Account</h2>  
        <p id="verifyingText" style="margin:20px 0;">Please wait...</p>  
        <div style="font-size:40px;">⏳</div>  
      </div>  
    </div>  
  
    <!-- Step 4: Generating Resources -->  
    <div id="step4" class="step">  
      <div style="padding: 25px 20px; text-align:center;">  
        <h2>Generating resources for</h2>  
        <h3 id="genUsername" style="color:var(--primary); margin:15px 0;"></h3>  
        <p>Platform: <span id="genPlatform"></span></p>  
        <div style="margin:30px 0; font-size:22px;">Coins: <strong>5,000</strong></div>  
        <button onclick="generateResources()">Generate Resources</button>  
      </div>  
    </div>  
  
    <!-- Step 5: Success / Connected -->  
    <div id="step5" class="step">  
      <div style="padding: 40px 20px; text-align:center;">  
        <div class="success">✓</div>  
        <h2>Account Connected</h2>  
        <p style="margin:20px 0; color:#aaa;">Your account has been successfully connected</p>  
        <button onclick="nextStep(6)">Continue</button>  
      </div>  
    </div>  
  
    <!-- Step 6: Final Verification -->  
    <div id="step6" class="step">  
      <div style="padding: 25px 20px;">  
        <h2 style="text-align:center; margin-bottom:15px;">Final Step Verification</h2>  
        <p style="color:#ccc; margin-bottom:25px;">  
          You need to complete a short verification process.<br>  
          Click the "Verify Now" button, and install two free Apps on your Mobile device.<br>  
          After everything is done, you will get your Tango Coins! 🔥  
        </p>  
        <button onclick="verifyNow()" style="background:#ff1744;">Verify Now</button>  
      </div>  
    </div>  
  
    <!-- Recent Activity (visible on most steps) -->  
    <div class="recent" id="recentFeed">  
      <h3 style="margin-bottom:12px; text-align:center;">Recent Activity</h3>  
      <!-- Populated by JS -->  
    </div>  
  </div>  
  
  <script>  
    // Telegram WebApp integration  
    if (window.Telegram && Telegram.WebApp) {  
      Telegram.WebApp.ready();  
      Telegram.WebApp.expand();  
    }  
  
    let currentStep = 1;  
    let selectedPlatform = '';  
    let userName = '';  
  
    const steps = document.querySelectorAll('.step');  
  
    function showStep(n) {  
      steps.forEach(s => s.classList.remove('active'));  
      document.getElementById('step' + n).classList.add('active');  
      currentStep = n;  
    }  
  
    function nextStep(n) {  
      if (n === 2) {  
        userName = document.getElementById('username').value.trim();  
        if (!userName) {  
          alert("Please enter your Tango username");  
          return;  
        }  
      }  
      showStep(n);  
      if (n === 3) {  
        setTimeout(() => {  
          showStep(4);  
          document.getElementById('genUsername').textContent = userName || 'YourUsername';  
          document.getElementById('genPlatform').textContent = selectedPlatform || 'iOS';  
        }, 1800);  
      }  
    }  
  
    function selectPlatform(platform) {  
      selectedPlatform = platform;  
      document.querySelectorAll('.platform-btn').forEach(btn => btn.classList.remove('active'));  
      if (platform === 'iOS') document.getElementById('iosBtn').classList.add('active');  
      else document.getElementById('androidBtn').classList.add('active');  
      document.getElementById('platformContinue').style.display = 'block';  
    }  
  
    function generateResources() {  
      const btn = event.target;  
      btn.textContent = 'Generating...';  
      btn.disabled = true;  
      setTimeout(() => {  
        showStep(5);  
      }, 2200);  
    }  
  
    function verifyNow() {  
      alert("Verification started!\n\n(In a real ethical version, this would clearly state it's a simulation only.)");  
      // In a real app, you could redirect or show a final success message here  
    }  
  
    // Fake live counters  
    function updateCounters() {  
      let online = 283;  
      let slots = 26;  
      setInterval(() => {  
        online = Math.max(270, online + Math.floor(Math.random() * 7) - 3);  
        slots = Math.max(15, slots + Math.floor(Math.random() * 5) - 2);  
        document.getElementById('online').textContent = online + " Online";  
        document.getElementById('slots').textContent = slots + " Slots Left";  
      }, 4500);  
    }  
  
    // Fake recent activity  
    const activities = [  
      "CA QueenTiger4779 Canada • 10 minutes ago +55,363 Coins <span class='checkmark'>✓ Success</span>",  
      "IN SuperLion1355 India • 10 minutes ago +25,428 Coins <span class='checkmark'>✓ Success</span>",  
      "DK UltraWarrior3356 Denmark • 2 minutes ago +46,016 Coins <span class='checkmark'>✓ Success</span>",  
      "PH EpicGamer4372 Philippines • 2 minutes ago +80,344 Coins <span class='checkmark'>✓ Success</span>",  
      "GB EpicPhoenix4069 United Kingdom • 15 minutes ago +82,477 Coins <span class='checkmark'>✓ Success</span>"  
    ];  
  
    function populateFeed() {  
      const feed = document.getElementById('recentFeed');  
      let html = `<h3 style="margin-bottom:12px; text-align:center;">Recent Activity</h3>`;  
      activities.forEach(item => {  
        html += `<div class="feed-item">${item}</div>`;  
      });  
      feed.innerHTML = html;  
    }  
  
    // Initialize  
    window.onload = () => {  
      showStep(1);  
      updateCounters();  
      populateFeed();  
    };  
  </script>  
</body>  
</html>  
