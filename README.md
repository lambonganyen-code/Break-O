<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1.0" />
  <title>Breakout — Simple Game Web App</title>
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --accent:#22c1c3; --muted:#9aa7b2;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;color:#e6eef3}
    body{display:flex;align-items:center;justify-content:center;background:linear-gradient(180deg,var(--bg),#07101a);padding:20px}
    .wrapper{width:100%;max-width:900px;background:linear-gradient(180deg,var(--card),#071426);border-radius:12px;padding:20px;box-shadow:0 8px 30px rgba(2,6,23,0.6)}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px}
    h1{font-size:20px;margin:0}
    .controls{display:flex;gap:8px;align-items:center}
    button{background:var(--accent);color:#032025;border:none;padding:8px 12px;border-radius:8px;font-weight:600;cursor:pointer}
    button.secondary{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}
    .status{display:flex;gap:14px;align-items:center;color:var(--muted);font-size:14px}
    canvas{display:block;width:100%;height:auto;background:linear-gradient(180deg,#021522, #012b30);border-radius:8px}
    footer{margin-top:12px;color:var(--muted);font-size:13px}
    @media (max-width:600px){h1{font-size:16px}button{padding:7px 10px}}
  </style>
</head>
<body>
  <div class="wrapper">
    <header>
      <h1>Breakout — Simple Game Web App</h1>
      <div class="controls">
        <div class="status">
          <div>Score: <span id="score">0</span></div>
          <div>Lives: <span id="lives">3</span></div>
        </div>
        <button id="startBtn">Start</button>
        <button id="pauseBtn" class="secondary">Pause</button>
        <button id="restartBtn" class="secondary">Restart</button>
      </div>
    </header>

    <canvas id="gameCanvas" width="800" height="500" aria-label="Breakout game canvas"></canvas>

    <footer>
      Controls: Move paddle with mouse, touch, or arrow keys. Break all bricks to win. Refresh to reset completely.
    </footer>
  </div>

  <script>
    // Breakout game — single-file, vanilla JS
    (function(){
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');
      const scoreEl = document.getElementById('score');
      const livesEl = document.getElementById('lives');
      const startBtn = document.getElementById('startBtn');
      const pauseBtn = document.getElementById('pauseBtn');
      const restartBtn = document.getElementById('restartBtn');

      // Hi-DPI scaling
      function resizeCanvas(){
        const ratio = window.devicePixelRatio || 1;
        const w = canvas.clientWidth;
        const h = Math.round(w * 0.625); // keep 16:10-ish ratio
        canvas.width = Math.floor(w * ratio);
        canvas.height = Math.floor(h * ratio);
        canvas.style.height = h + 'px';
        ctx.setTransform(ratio,0,0,ratio,0,0);
      }
      window.addEventListener('resize', resizeCanvas);
      resizeCanvas();

      // Game state
      let animationId = null;
      let running = false;
      let paused = false;

      const state = {
        score: 0,
        lives: 3,
      };

      // Paddle
      const paddle = {
        width: 100,
        height: 14,
        x: 400,
        y: 0, // computed
        speed: 0,
      };

      // Ball
      const ball = {
        x: 400,
        y: 400,
        r: 8,
        vx: 3.5,
        vy: -3.5,
      };

      // Bricks
      const bricks = {
        rows: 5,
        cols: 9,
        width: 64,
        height: 18,
        padding: 8,
        offsetTop: 50,
        offsetLeft: 35,
        grid: []
      };

      function initBricks(){
        bricks.grid = [];
        for(let r=0;r<bricks.rows;r++){
          const row = [];
          for(let c=0;c<bricks.cols;c++){
            row.push({alive:true});
          }
          bricks.grid.push(row);
        }
      }

      function resetGame(){
        state.score = 0;
        state.lives = 3;
        scoreEl.textContent = state.score;
        livesEl.textContent = state.lives;
        initBricks();
        // paddle center
        paddle.x = canvas.width / 2 / (window.devicePixelRatio||1);
        paddle.y = (canvas.height / (window.devicePixelRatio||1)) - 40;
        paddle.width = Math.min(140, Math.max(60, canvas.width/6/(window.devicePixelRatio||1)));
        // ball
        ball.x = canvas.width / 2 / (window.devicePixelRatio||1);
        ball.y = paddle.y - 20;
        ball.vx = 3.5 * (Math.random() > 0.5 ? 1 : -1);
        ball.vy = -3.5;
      }

      resetGame();

      // Draw helpers
      function drawRoundedRect(x,y,w,h,radius){
        ctx.beginPath();
        ctx.moveTo(x+radius,y);
        ctx.arcTo(x+w,y, x+w,y+h, radius);
        ctx.arcTo(x,y+h, x,y, radius);
        ctx.arcTo(x,y, x+w,y, radius);
        ctx.closePath();
        ctx.fill();
      }

      function draw(){
        // clear
        ctx.clearRect(0,0,canvas.width,canvas.height);

        // background gradient
        const g = ctx.createLinearGradient(0,0,0,canvas.height/(window.devicePixelRatio||1));
        g.addColorStop(0,'#012b30');
        g.addColorStop(1,'#001217');
        ctx.fillStyle = g;
        ctx.fillRect(0,0,canvas.width/(window.devicePixelRatio||1),canvas.height/(window.devicePixelRatio||1));

        // bricks
        const cw = canvas.width/(window.devicePixelRatio||1);
        for(let r=0;r<bricks.rows;r++){
          for(let c=0;c<bricks.cols;c++){
            const b = bricks.grid[r][c];
            if(!b.alive) continue;
            const bx = bricks.offsetLeft + c * (bricks.width + bricks.padding);
            const by = bricks.offsetTop + r * (bricks.height + bricks.padding);
            const hue = 200 - r*18;
            ctx.fillStyle = `hsl(${hue} 70% 55%)`;
            drawRoundedRect(bx, by, bricks.width, bricks.height, 6);
            // brick border
            ctx.strokeStyle = 'rgba(0,0,0,0.15)';
            ctx.lineWidth = 1;
            ctx.stroke();
          }
        }

        // paddle
        ctx.fillStyle = '#22c1c3';
        drawRoundedRect(paddle.x - paddle.width/2, paddle.y, paddle.width, paddle.height, 8);

        // ball
        ctx.beginPath();
        ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI*2);
        ctx.fillStyle = '#f3f9fa';
        ctx.fill();
        ctx.closePath();

        // HUD small
        ctx.fillStyle = 'rgba(255,255,255,0.04)';
        ctx.fillRect(8,8,120,34);
      }

      function update(){
        if(paused) return;

        // move ball
        ball.x += ball.vx;
        ball.y += ball.vy;

        const cw = canvas.width/(window.devicePixelRatio||1);
        const ch = canvas.height/(window.devicePixelRatio||1);

        // wall collisions
        if(ball.x - ball.r < 0){ ball.x = ball.r; ball.vx *= -1; playBeep(400,0.03); }
        if(ball.x + ball.r > cw){ ball.x = cw - ball.r; ball.vx *= -1; playBeep(400,0.03); }
        if(ball.y - ball.r < 0){ ball.y = ball.r; ball.vy *= -1; playBeep(600,0.03); }

        // paddle collision
        if(ball.y + ball.r > paddle.y && ball.y + ball.r < paddle.y + paddle.height + 8
           && ball.x > paddle.x - paddle.width/2 && ball.x < paddle.x + paddle.width/2){
          // reflect with angle based on hit position
          const relative = (ball.x - paddle.x) / (paddle.width/2); // -1 .. 1
          const maxBounce = 6;
          ball.vx = relative * maxBounce;
          ball.vy = -Math.abs(ball.vy) * 0.98; // keep upward
          ball.y = paddle.y - ball.r - 1;
          playBeep(800,0.04);
        }

        // bottom (missed)
        if(ball.y - ball.r > ch){
          state.lives -= 1;
          livesEl.textContent = state.lives;
          playBeep(150,0.2);
          if(state.lives <= 0){
            running = false;
            cancelAnimationFrame(animationId);
            alert('Game Over — Score: ' + state.score);
            paused = true;
          } else {
            // reset ball above paddle
            ball.x = paddle.x;
            ball.y = paddle.y - 20;
            ball.vx = 3.5 * (Math.random() > 0.5 ? 1 : -1);
            ball.vy = -3.5;
          }
        }

        // bricks collision
        for(let r=0;r<bricks.rows;r++){
          for(let c=0;c<bricks.cols;c++){
            const b = bricks.grid[r][c];
            if(!b.alive) continue;
            const bx = bricks.offsetLeft + c * (bricks.width + bricks.padding);
            const by = bricks.offsetTop + r * (bricks.height + bricks.padding);
            if(ball.x + ball.r > bx && ball.x - ball.r < bx + bricks.width &&
               ball.y + ball.r > by && ball.y - ball.r < by + bricks.height){
              // simple collision response: invert y velocity
              b.alive = false;
              state.score += 10;
              scoreEl.textContent = state.score;
              ball.vy *= -1;
              playBeep(1200 - r*60, 0.03);
            }
          }
        }

        // check win
        let remaining = 0;
        for(let r=0;r<bricks.rows;r++) for(let c=0;c<bricks.cols;c++) if(bricks.grid[r][c].alive) remaining++;
        if(remaining === 0){
          running = false;
          cancelAnimationFrame(animationId);
          alert('You Win! Score: ' + state.score);
          paused = true;
        }
      }

      function loop(){
        update();
        draw();
        if(running) animationId = requestAnimationFrame(loop);
      }

      // Controls
      canvas.addEventListener('mousemove', (e)=>{
        const rect = canvas.getBoundingClientRect();
        const x = e.clientX - rect.left;
        paddle.x = x;
      });

      // touch support
      let ongoingTouch = null;
      canvas.addEventListener('touchstart',(e)=>{
        e.preventDefault();
        const t = e.touches[0];
        ongoingTouch = t.identifier;
        const rect = canvas.getBoundingClientRect();
        paddle.x = t.clientX - rect.left;
      }, {passive:false});
      canvas.addEventListener('touchmove',(e)=>{
        e.preventDefault();
        for(const t of e.touches){
          if(t.identifier === ongoingTouch){
            const rect = canvas.getBoundingClientRect();
            paddle.x = t.clientX - rect.left;
            break;
          }
        }
      }, {passive:false});
      canvas.addEventListener('touchend',()=>{ ongoingTouch = null; }, {passive:true});

      // keyboard
      let leftDown=false,rightDown=false;
      window.addEventListener('keydown',(e)=>{
        if(e.key === 'ArrowLeft') leftDown=true;
        if(e.key === 'ArrowRight') rightDown=true;
        if(e.key === ' '){ paused = !paused; if(!paused && running) loop(); }
      });
      window.addEventListener('keyup',(e)=>{
        if(e.key === 'ArrowLeft') leftDown=false;
        if(e.key === 'ArrowRight') rightDown=false;
      });

      // update paddle by keys
      setInterval(()=>{
        if(leftDown) paddle.x -= 8;
        if(rightDown) paddle.x += 8;
        // clamp
        const cw = canvas.width/(window.devicePixelRatio||1);
        paddle.x = Math.max(paddle.width/2, Math.min(cw - paddle.width/2, paddle.x));
      },16);

      // simple beep with WebAudio
      const audioCtx = new (window.AudioContext||window.webkitAudioContext)();
      function playBeep(freq, duration){
        try{
          const o = audioCtx.createOscillator();
          const g = audioCtx.createGain();
          o.type = 'sine';
          o.frequency.value = freq;
          g.gain.value = 0.02;
          o.connect(g); g.connect(audioCtx.destination);
          o.start();
          setTimeout(()=>{ o.stop(); }, Math.max(20, duration*1000));
        }catch(e){/* audio may be blocked by browser autoplay policies */}
      }

      // Buttons
      startBtn.addEventListener('click', ()=>{
        if(!running){
          running = true;
          paused = false;
          // ensure audio context is resumed on user gesture
          if(audioCtx.state === 'suspended') audioCtx.resume();
          loop();
        }
      });

      pauseBtn.addEventListener('click', ()=>{
        paused = !paused;
        if(paused){ pauseBtn.textContent = 'Resume'; }
        else { pauseBtn.textContent = 'Pause'; if(running) loop(); }
      });

      restartBtn.addEventListener('click', ()=>{
        resetGame();
        scoreEl.textContent = state.score;
        livesEl.textContent = state.lives;
        paused = true;
        running = false;
        cancelAnimationFrame(animationId);
        draw();
      });

      // initial draw
      draw();

    })();
  </script>
</body>
</html>
