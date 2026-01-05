# py
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>點擊PY</title>
    <style>
        body { margin: 0; overflow: hidden; background-color: #222; font-family: 'Arial', sans-serif; user-select: none; }
        canvas { display: block; }
        #ui { position: absolute; top: 20px; left: 20px; color: white; pointer-events: none; }
        h1 { margin: 0; font-size: 24px; }
        p { margin: 5px 0; color: #aaa; }
    </style>
</head>
<body>

    <div id="ui">
        <h1 id="st">分數: 0</h1>
        <p id="mt">請點擊紅色圓圈，別讓它縮小消失！</p>
    </div>

    <canvas id="gc"></canvas>

    <script>

        (function() {
        
            const c = document.getElementById('gc');
            const cx = c.getContext('2d');
            const se = document.getElementById('st');
            const me = document.getElementById('mt');

            function rc() {
                c.width = window.innerWidth;
                c.height = window.innerHeight;
            }
            window.addEventListener('resize', rc);
            rc();

            let s = 0;
            let ig = false;

            let t = {
                x: 0,
                y: 0,
                r: 50,       
                mr: 50,      
                ss: 0.5     
            };

         
            c.addEventListener('pointerdown', h);

            function h(e) {
                e.preventDefault();

                if (ig) {
                    r();
                    return;
                }

               
                const mx = e.clientX;
                const my = e.clientY;

               
                const dx = mx - t.x;
                const dy = my - t.y;
                const dist = Math.sqrt(dx * dx + dy * dy);

                if (dist < t.r) {
                    s++;
                    se.innerText = "分數: " + s;
                    sp();
                }
            }

            function sp() {
                const p = 60;
                t.x = p + Math.random() * (c.width - p * 2);
                t.y = p + Math.random() * (c.height - p * 2);
                
                if (s < 10) {
                   
                    t.mr = 60; 
                    
                    t.ss = 0.3 + (s * 0.01); 
                } else {
                  
                    t.mr = Math.max(20, 60 - (s - 10) * 0.5); 
                    
                    
                    t.ss = 0.4 + ((s - 10) * 0.025); 
                }
                
                t.r = t.mr;
            }

            function u() {
                if (ig) return;

                t.r -= t.ss;

                if (t.r <= 0) {
                    t.r = 0;
                    g();
                }
            }

            function g() { // gameOver
                ig = true;
                me.innerText = "遊戲結束！點擊畫面重新開始";
                me.style.color = "#ff5555";
            }

            function r() { // resetGame
                s = 0;
                ig = false;
                se.innerText = "分數: 0";
                me.innerText = "請點擊紅色圓圈，別讓它縮小消失！";
                me.style.color = "#aaa";
                sp();
            }

            function d() { // draw
                cx.clearRect(0, 0, c.width, c.height);

                u();

                if (!ig) {
                    cx.beginPath();
                    cx.arc(t.x, t.y, t.r, 0, Math.PI * 2);
                    
                    cx.fillStyle = '#ff3333';
                    cx.fill();
                    
                    cx.lineWidth = 3;
                    cx.strokeStyle = 'white';
                    cx.stroke();
                }

                requestAnimationFrame(d);
            }

            // 啟動
            sp();
            d();
        })();
    </script>
</body>
</html>
