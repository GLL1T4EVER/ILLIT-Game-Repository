<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ILLIT: Ultimate Fan Universe</title>
    <style>
        body {
            margin: 0; padding: 0;
            background: #111; color: #fff;
            font-family: 'Segoe UI', Arial, sans-serif;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            min-height: 100vh; overflow: hidden; user-select: none;
        }
        /* Core UI Container Panels */
        .game-window {
            display: none; flex-direction: column; align-items: center; justify-content: center;
            width: 700px; height: 500px; background: rgba(20, 20, 20, 0.95);
            border-radius: 16px; border: 4px solid #ff69b4; position: relative; overflow: hidden;
            box-shadow: 0 0 30px rgba(255, 105, 180, 0.3);
        }
        .active { display: flex; }
        
        /* Audio Simulation Floating Status Bar */
        .audio-status {
            position: absolute; top: 10px; right: 15px; font-size: 12px;
            background: rgba(255,105,180,0.2); padding: 4px 10px; border-radius: 10px;
            border: 1px solid #ff69b4; color: #ffb6c1; font-weight: bold; z-index: 100;
        }

        /* Buttons & Utility Navigation Items */
        button {
            background: linear-gradient(45deg, #ff69b4, #ffb6c1); color: #fff;
            border: none; padding: 10px 24px; font-weight: bold; border-radius: 20px;
            cursor: pointer; margin: 8px; transition: 0.2s; text-shadow: 1px 1px 2px #000;
        }
        button:hover { transform: scale(1.05); background: linear-gradient(45deg, #ff1493, #ff69b4); }

        /* Level Specific Stylings */
        #game-canvas { position: relative; width: 100%; height: 100%; display: none; }
        .player-token {
            position: absolute; width: 40px; height: 40px; background: #ff1493;
            border-radius: 50%; display: flex; align-items: center; justify-content: center;
            font-weight: bold; font-size: 11px; border: 2px solid #fff; z-index: 50;
            transform: translate(-50%, -50%); pointer-events: none;
        }
        .game-item { position: absolute; transform: translate(-50%, -50%); z-index: 10; font-size: 24px; }
        
        /* Character Selection Setup Grid */
        .grid-3x2 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; margin-top: 20px; }
        .card { background: #222; border: 2px solid #ff69b4; padding: 15px; border-radius: 10px; cursor: pointer; text-align: center; }
        .card:hover { background: #ff69b4; color: #000; font-weight: bold; }

        /* Level 2 Doppelganger Dance State indicator light overlay */
        #dance-light {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none; z-index: 2; transition: 0.3s;
        }
        .safe { background: rgba(0, 255, 0, 0.05); }
        .danger { background: rgba(255, 0, 0, 0.25); border: 4px dashed red; }
    </style>
</head>
<body>

    <!-- SCREEN 0: INITIAL CHOOSING SCREEN (BOOT UP) -->
    <div id="screen-choose" class="game-window active">
        <div class="audio-status">🔊 Track: Almond Chocolate</div>
        <h2>✨ SYSTEM INITIALIZATION ✨</h2>
        <p>Welcome, GLOW! Enter the ILLIT Simulation Hub.</p>
        <button onclick="transitionToLoading()">BOOT GAME ENGINE</button>
    </div>

    <!-- SCREEN 1: LOADING SCREEN & BACKGROUND VIDEO CONTEXT -->
    <div id="screen-loading" class="game-window">
        <div class="audio-status">🔊 Track: Cherish (My Love) / I'll Like You</div>
        <h2>LOADING ASSETS...</h2>
        <div style="width: 70%; background: #333; height: 10px; border-radius: 5px; overflow: hidden;">
            <div id="progress-bar" style="width: 0%; height: 100%; background: #ff69b4; transition: 0.1s;"></div>
        </div>
        <p style="font-size: 12px; color: #aaa; margin-top: 15px;">Caching music videos and generating echo arrays...</p>
    </div>

    <!-- SCREEN 2: MAIN MENU SELECTION CONSOLE -->
    <div id="screen-menu" class="game-window">
        <div class="audio-status">🔊 Playlist: Oops / Midnight Fiction / Not Me</div>
        <h1>ILLIT PARALLEL UNIVERSE</h1>
        <p>Select your gameplay routing environment:</p>
        <button onclick="openCharacterSelect('survival')">🕹️ STORY SURVIVAL MODE</button>
        <button onclick="switchScreen('screen-hangout')">🌐 GLOBAL HANGOUT SERVER</button>
        <button onclick="switchScreen('screen-multiplayer')">📶 LAN MULTIPLAYER ENVIRONMENT</button>
    </div>

    <!-- SCREEN 3: CHARACTER SELECT ENGINE -->
    <div id="screen-char-select" class="game-window">
        <div class="audio-status">🔊 Playlist: Menu Track Selection Active</div>
        <h2>CHOOSE YOUR BIAS LAYER</h2>
        <div class="grid-3x2">
            <div class="card" onclick="launchSurvival('Wonhee')">🎀 Wonhee</div>
            <div class="card" onclick="launchSurvival('Minju')">🐰 Minju</div>
            <div class="card" onclick="launchSurvival('Moka')">🐱 Moka</div>
            <div class="card" onclick="launchSurvival('Yunah')">🦊 Yunah</div>
            <div class="card" onclick="launchSurvival('Iroha')">🦝 Iroha</div>
        </div>
        <button onclick="switchScreen('screen-menu')" style="margin-top: 20px;">⬅️ BACK</button>
    </div>

    <!-- SCREEN 4: ACTIVE SURVIVAL ENGINE -->
    <div id="screen-survival" class="game-window" style="padding: 0;">
        <div class="audio-status">🔊 Track Echo Mode: ALL SONGS MATRIX ACTIVE</div>
        
        <!-- Live HUD Status elements -->
        <div style="position: absolute; top: 10px; left: 15px; display: flex; gap: 10px; z-index: 100; font-size: 12px; font-weight: bold;">
            <div id="hud-level-title" style="background: rgba(0,0,0,0.7); padding: 4px 10px; border-radius: 5px; border: 1px solid #ff69b4;">LVL</div>
            <div id="hud-timer" style="background: rgba(0,0,0,0.7); padding: 4px 10px; border-radius: 5px; border: 1px solid #ff69b4;">Goal Tracker</div>
        </div>

        <div id="dance-light" class="safe"></div>
        <div id="game-canvas">
            <div id="player-node" class="player-token"></div>
        </div>
    </div>

    <!-- SCREEN 5: DEATH SCREEN POPUP (TROLL ENGINE) -->
    <div id="screen-death" class="game-window">
        <div class="audio-status" style="background: red; border-color: darkred;">🔊 Playing: Baby It's Both (Tick-Tack Eng Ver.) 💀</div>
        <h1 style="color: #ff3333; font-size: 40px; margin: 0;">YOU DIED! 💥</h1>
        <p style="font-size: 18px; color: #ffb6c1; margin: 15px 0;">"I think you should focus a bit more..."</p>
        <button onclick="switchScreen('screen-char-select')" style="background: #ff3333;">RETRY SIMULATION</button>
    </div>

    <!-- SCREEN 6: VICTORY POPUP SCREEN -->
    <div id="screen-victory" class="game-window">
        <div class="audio-status" style="background: green; border-color: darkgreen;">🔊 Playing: Lucky Girl Syndrome ⭐</div>
        <h1 style="color: #4eff4e;">YOU SURVIVED! 🎉</h1>
        <p>Perfect resonance! The target tracking algorithms have been fully resolved.</p>
        <button onclick="switchScreen('screen-menu')">RETURN TO MAIN MATRIX</button>
    </div>

    <!-- SCREEN 7: GLOBAL HANGOUT ROOM -->
    <div id="screen-hangout" class="game-window">
        <div class="audio-status">🔊 Streaming Jukebox: ALL RELEASES CHRONOLOGICAL</div>
        <h2>🌐 GLOBAL HANGOUT ROOM</h2>
        <p>Simulated Chat Lobby Connection Feed (Worldwide Node Array)</p>
        <div id="chat-box" style="width: 80%; height: 180px; background: #222; border: 1px solid #ff69b4; border-radius: 8px; overflow-y: scroll; padding: 10px; text-align: left; font-family: monospace; font-size: 12px; color: #ffb6c1;">
            [SYSTEM] Connected to server cluster...<br>
        </div>
        <button onclick="switchScreen('screen-menu')" style="margin-top: 15px;">LEAVE SERVER</button>
    </div>

    <!-- SCREEN 8: LAN MULTIPLAYER INTERFACE -->
    <div id="screen-multiplayer" class="game-window">
        <h2>📶 LAN LOCAL HOST ENGINE</h2>
        <p style="font-size: 14px; width: 80%; text-align: center; color: #aaa;">
            <strong>Host Instructions:</strong> Other players must connect to your direct local physical Wi-Fi connection network architecture layer to bridge packets.
        </p>
        <div style="background: #222; padding: 20px; border-radius: 10px; border: 1px dashed #ff69b4; text-align: center; margin: 15px 0; width: 70%;">
            <span style="color: #ff69b4; font-weight: bold;">HOST BROADCAST IP:</span> 192.168.1.45:8080<br>
            <span style="font-size: 11px; color: #777;">Listening on Subnet Protocol Interface Token...</span>
        </div>
        <div style="display: flex;">
            <button onclick="alert('Broadcasting local area network beacons...')">CREATE HOST PORT</button>
            <button onclick="alert('Scanning network adapters for local hosts...')">JOIN WITH LOCAL IP</button>
        </div>
        <button onclick="switchScreen('screen-menu')" style="background: #444;">RETURN</button>
    </div>

    <script>
        // System State Registries
        let currentScreen = 'screen-choose';
        let activeMember = '';
        let activeLevel = 1;
        let gameTicker = null;
        let isLoopRunning = false;
        
        // Coordinates Tracking Matrix
        let mouseX = 350, mouseY = 250;
        let targetX = 0, targetY = 0;
        let levelTimerCount = 0;
        let levelMetaState = 0; // State flag variant variables tracker 

        function switchScreen(screenId) {
            document.querySelectorAll('.game-window').forEach(s => s.classList.remove('active'));
            document.getElementById(screenId).classList.add('active');
            currentScreen = screenId;

            
