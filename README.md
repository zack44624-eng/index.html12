# index.html12
小恐龍遊戲
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>Dino Evolution Pro - Integrated Edition</title>
    <style>
        body { margin: 0; background: #1a1a1a; display: flex; justify-content: center; align-items: center; height: 100vh; overflow: hidden; color: white; font-family: 'Segoe UI', sans-serif; }
        #game-container { position: relative; box-shadow: 0 20px 50px rgba(0,0,0,0.5); background: #87CEEB; border: 4px solid #333; }
        canvas { display: block; image-rendering: pixelated; } /* 讓像素圖保持清晰 */
        .hud { position: absolute; top: 15px; left: 20px; pointer-events: none; }
        .score { font-size: 32px; font-family: 'Courier New', monospace; font-weight: bold; color: #535353; text-shadow: 1px 1px 0px white; }
        .loading { position: absolute; width: 100%; height: 100%; background: #1a1a1a; display: flex; justify-content: center; align-items: center; z-index: 10; }
    </style>
</head>
<body>

<div id="game-container">
    <div id="loading" class="loading">資源整合中... (請確保已填寫 Base64 字串)</div>
    <div class="hud">
        <div id="score" class="score">00000</div>
        <div id="status" style="color: #444; font-size: 14px; font-weight: bold;">STATUS: INITIAL</div>
    </div>
    <canvas id="gameCanvas"></canvas>
</div>

<script>
/**
 * 1. 圖片資料庫 (請在此貼上轉碼後的字串)
 */
const Base64_Library = {
    dino: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAKCAYAAACNMs+9AAAAGklEQVR42mP8z8BQz0AEYBxVMBRjYGCgvwAAM0gBCfByZscAAAAASUVORK5CYII=...",
    cactus: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAKCAYAAACNMs+9AAAAGUlEQVR42mNkAIP/DAz1DEQBxlEFozEGAAr9AAn76999AAAAAElFTkSuQmCC...",
    bird: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAKCAYAAACNMs+9AAAAGklEQVR42mP8z8BQz0AEYBxVMBRjYGCgvwAAM0gBCfByZscAAAAASUVORK5CYII=...",
    ground: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAABAAAAAABCAYAAABvO39XAAAALElEQVR42u3BAQ0AAADCoPdPbQ43oAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAvgBy8pAAH75X7XAAAAAElFTkSuQmCC", // 預設黑線
    cloud: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAABAAAAAABCAYAAABvO39XAAAALElEQVR42u3BAQ0AAADCoPdPbQ43oAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAvgBy8pAAH75X7XAAAAAElFTkSuQmCC..."
};

/**
 * 2. 資源載入器
 */
const Assets = {
    images: {},
    async load() {
        const loads = Object.entries(Base64_Library).map(([key, src]) => {
            return new Promise(resolve => {
                if (src.length < 100) { resolve(false); return; } // 沒貼字串就跳過
                const img = new Image();
                img.src = src;
                img.onload = () => { this.images[key] = img; resolve(true); };
                img.onerror = () => resolve(false);
            });
        });
        return Promise.all(loads);
    }
};

/**
 * 3. 恐龍物件 (優化碰撞與進化邏輯)
 */
class Dino {
    constructor() {
        this.x = 50;
        this.w = 50; this.h = 50;
        this.baseY = 200 - this.h;
        this.y = this.baseY;
        this.dy = 0;
        this.gravity = 2200;
        this.jumpForce = -750;
        this.isGrounded = true;
        this.state = 'NORMAL';
    }

    jump() {
        if (this.isGrounded) {
            this.dy = this.jumpForce;
            this.isGrounded = false;
        }
    }

    update(dt, score) {
        this.dy += this.gravity * dt;
        this.y += this.dy * dt;
        if (this.y > this.baseY) {
            this.y = this.baseY;
            this.dy = 0;
            this.isGrounded = true;
        }

        // 分數進化邏輯
        if (score >= 1000) {
            this.state = 'FIRE_DINO';
            this.w = 65; this.h = 65; // 火焰恐龍變大
            this.baseY = 200 - this.h;
        } else if (score >= 500) {
            this.state = 'GOLD_DINO';
            this.w = 55;
        }
    }

    draw(ctx) {
        const img = Assets.images.dino;
        if (img) {
            // 繪製圖片 (如果你的圖片是 Sprite Sheet，需在此調整切割 sx, sy)
            ctx.drawImage(img, this.x, this.y, this.w, this.h);
        } else {
            ctx.fillStyle = this.state === 'NORMAL' ? '#535353' : '#FFD700';
            ctx.fillRect(this.x, this.y, this.w, this.h);
        }
    }
}

/**
 * 4. 遊戲主引擎
 */
class Engine {
    constructor() {
        this.canvas = document.getElementById('gameCanvas');
        this.ctx = this.canvas.getContext('2d');
        this.canvas.width = 800; this.canvas.height = 250;
        
        this.score = 0;
        this.gameSpeed = 400;
        this.isGameOver = false;
        this.lastTime = performance.now();
        
        this.dino = new Dino();
        this.obstacles = [];
        this.spawnTimer = 0;

        this.initInput();
        requestAnimationFrame(t => this.loop(t));
    }

    initInput() {
        const action = () => { if(this.isGameOver) location.reload(); else this.dino.jump(); };
        window.addEventListener('keydown', e => { if(e.code === 'Space' || e.code === 'ArrowUp') action(); });
        this.canvas.addEventListener('touchstart', (e) => { e.preventDefault(); action(); });
    }

    update(dt) {
        this.score += dt * 10;
        this.gameSpeed = 400 + Math.pow(this.score, 0.6) * 6; // 隨分數增快

        this.dino.update(dt, this.score);

        // 障礙物生成 (包含金色仙人掌與彩虹飛鳥)
        this.spawnTimer += dt;
        if (this.spawnTimer > 1.8 * (400 / this.gameSpeed)) {
            const type = Math.random() > 0.7 ? 'BIRD' : 'CACTUS';
            this.obstacles.push({
                x: 800,
                y: type === 'BIRD' ? 100 : 160,
                w: type === 'BIRD' ? 50 : 30,
                h: 40,
                type: type
            });
            this.spawnTimer = 0;
        }

        this.obstacles.forEach((obs, i) => {
            obs.x -= this.gameSpeed * dt;
            // 碰撞偵測
            if (this.checkCollision(this.dino, obs)) this.isGameOver = true;
            if (obs.x < -100) this.obstacles.splice(i, 1);
        });

        document.getElementById('score').innerText = Math.floor(this.score).toString().padStart(5, '0');
        document.getElementById('status').innerText = `EVO: ${this.dino.state} | SPEED: ${Math.floor(this.gameSpeed)}`;
    }

    checkCollision(d, o) {
        return d.x + 10 < o.x + o.w && d.x + d.w - 10 > o.x && d.y + 10 < o.y + o.h && d.y + d.h - 10 > o.y;
    }

    draw() {
        this.ctx.clearRect(0, 0, 800, 250);
        
        // 畫地面
        this.ctx.strokeStyle = '#535353';
        this.ctx.beginPath(); this.ctx.moveTo(0, 200); this.ctx.lineTo(800, 200); this.ctx.stroke();

        this.dino.draw(this.ctx);

        this.obstacles.forEach(o => {
            const img = o.type === 'BIRD' ? Assets.images.bird : Assets.images.cactus;
            if (img) {
                this.ctx.drawImage(img, o.x, o.y, o.w, o.h);
            } else {
                this.ctx.fillStyle = o.type === 'BIRD' ? '#ff00ff' : '#228B22';
                this.ctx.fillRect(o.x, o.y, o.w, o.h);
            }
        });

        if (this.isGameOver) {
            this.ctx.fillStyle = 'rgba(0,0,0,0.7)';
            this.ctx.fillRect(0,0,800,250);
            this.ctx.fillStyle = 'white';
            this.ctx.textAlign = 'center';
            this.ctx.font = '30px Courier New';
            this.ctx.fillText("EVOLUTION FAILED", 400, 110);
            this.ctx.font = '16px Courier New';
            this.ctx.fillText("PRESS SPACE TO RESPAWN", 400, 150);
        }
    }

    loop(t) {
        const dt = (t - this.lastTime) / 1000;
        this.lastTime = t;
        if (!this.isGameOver) this.update(dt);
        this.draw();
        requestAnimationFrame(t => this.loop(t));
    }
}

// 資源載入後啟動遊戲
Assets.load().then(() => {
    document.getElementById('loading').style.display = 'none';
    new Engine();
});
</script>
</body>
</html>
