# <!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Zombie Survivor Mobile</title>
    <style>
        body { margin: 0; background: #111; overflow: hidden; font-family: sans-serif; touch-action: none; }
        canvas { display: block; background: #222; }
        #ui { position: absolute; top: 10px; left: 10px; color: white; pointer-events: none; }
        #upgrade-btn { 
            position: absolute; bottom: 20px; right: 20px; 
            width: 120px; height: 60px; background: #f1c40f; 
            border-radius: 10px; text-align: center; line-height: 60px;
            font-weight: bold; color: #000; cursor: pointer;
        }
    </style>
</head>
<body>
    <div id="ui">
        Money: $<span id="money">0</span><br>
        Gun Level: <span id="level">1</span>
    </div>
    <div id="upgrade-btn" onclick="upgradeGun()">UPGRADE ($<span id="cost">50</span>)</div>
    <canvas id="gameCanvas"></canvas>

    <script>
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;

        let player = { x: canvas.width/2, y: canvas.height/2, hp: 100 };
        let joystick = { active: false, x: 100, y: canvas.height - 100, curX: 100, curY: canvas.height - 100 };
        let zombies = [], bullets = [], money = 0, gunLevel = 1, upgradeCost = 50, lastShot = 0;

        // ระบบสัมผัส
        window.addEventListener("touchstart", (e) => {
            let t = e.touches[0];
            if (Math.hypot(t.clientX - joystick.x, t.clientY - joystick.y) < 60) {
                joystick.active = true;
            }
        });
        window.addEventListener("touchmove", (e) => {
            if (joystick.active) {
                let t = e.touches[0];
                joystick.curX = t.clientX;
                joystick.curY = t.clientY;
            }
        });
        window.addEventListener("touchend", () => {
            joystick.active = false;
            joystick.curX = joystick.x; joystick.curY = joystick.y;
        });

        function upgradeGun() {
            if (money >= upgradeCost) {
                money -= upgradeCost;
                gunLevel++;
                upgradeCost = Math.floor(upgradeCost * 1.5);
                updateUI();
            }
        }

        function updateUI() {
            document.getElementById("money").innerText = money;
            document.getElementById("level").innerText = gunLevel;
            document.getElementById("cost").innerText = upgradeCost;
        }

        function gameLoop() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // 1. เคลื่อนที่ตัวละคร
            if (joystick.active) {
                let dx = joystick.curX - joystick.x;
                let dy = joystick.curY - joystick.y;
                let angle = Math.atan2(dy, dx);
                player.x += Math.cos(angle) * 4;
                player.y += Math.sin(angle) * 4;
            }

            // 2. ยิงอัตโนมัติ
            if (zombies.length > 0 && Date.now() - lastShot > (600 / gunLevel)) {
                let target = zombies[0];
                let angle = Math.atan2(target.y - player.y, target.x - player.x);
                bullets.push({ x: player.x, y: player.y, vx: Math.cos(angle) * 7, vy: Math.sin(angle) * 7 });
                lastShot = Date.now();
            }

            // 3. วาดผู้เล่น
            ctx.fillStyle = "#3498db";
            ctx.beginPath(); ctx.arc(player.x, player.y, 20, 0, Math.PI*2); ctx.fill();

            // 4. จัดการซอมบี้
            if (Math.random() < 0.02) {
                zombies.push({ x: Math.random() * canvas.width, y: -20, hp: 2 });
            }
            zombies.forEach((z, i) => {
                let angle = Math.atan2(player.y - z.y, player.x - z.x);
                z.x += Math.cos(angle) * 1.5;
                z.y += Math.sin(angle) * 1.5;
                ctx.fillStyle = "red";
                ctx.fillRect(z.x-15, z.y-15, 30, 30);
                
                // ชนผู้เล่น
                if (Math.hypot(player.x - z.x, player.y - z.y) < 30) player.hp -= 0.1;
            });

            // 5. จัดการกระสุน
            bullets.forEach((b, bi) => {
                b.x += b.vx; b.y += b.vy;
                ctx.fillStyle = "yellow";
                ctx.beginPath(); ctx.arc(b.x, b.y, 5, 0, Math.PI*2); ctx.fill();
                
                zombies.forEach((z, zi) => {
                    if (Math.hypot(b.x - z.x, b.y - z.y) < 20) {
                        z.hp -= 1;
                        bullets.splice(bi, 1);
                        if (z.hp <= 0) { zombies.splice(zi, 1); money += 10; updateUI(); }
                    }
                });
            });

            // วาด Joystick
            ctx.strokeStyle = "white";
            ctx.beginPath(); ctx.arc(joystick.x, joystick.y, 50, 0, Math.PI*2); ctx.stroke();
            ctx.fillStyle = "rgba(255,255,255,0.5)";
            ctx.beginPath(); ctx.arc(joystick.curX, joystick.curY, 25, 0, Math.PI*2); ctx.fill();

            requestAnimationFrame(gameLoop);
        }
        gameLoop();
    </script>
</body>
</html>
# -
