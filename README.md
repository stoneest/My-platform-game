<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Platformer</title>
    <style>
        body {
            background-color: #222;
            color: white;
            font-family: sans-serif;
            text-align: center;
        }
        /* The game window screen */
        #gameWorld {
            width: 800px;
            height: 400px;
            background-color: #5c94fc; /* Sky blue */
            position: relative;
            margin: 20px auto;
            border: 4px solid white;
            overflow: hidden;
        }
        /* Your character box */
        #player {
            width: 30px;
            height: 40px;
            background-color: #ff4757; /* Red */
            position: absolute;
        }
        /* Visual styling for all platforms */
        .platform {
            background-color: #2ed573; /* Green grass */
            border-top: 5px solid #1e90ff; /* Blue dirt line */
            position: absolute;
        }
        /* The winning flag object */
        #goal {
            width: 40px;
            height: 40px;
            background-color: #ffa502; /* Gold color */
            position: absolute;
            border-radius: 50%;
        }
    </style>
</head>
<body>

    <h1>Super Web Platformer</h1>
    <p>Use <b>Arrow Keys</b> or <b>A / D</b> to move. Press <b>Spacebar</b> or <b>W</b> to Jump!</p>

    <!-- The actual game map objects -->
    <div id="gameWorld">
        <div id="player"></div>
        <div id="goal" style="left: 720px; top: 110px;"></div>
        
        <!-- Platforms: specified by left, top, width, and height positions -->
        <div class="platform" style="left: 0px; top: 360px; width: 250px; height: 40px;"></div>
        <div class="platform" style="left: 300px; top: 280px; width: 150px; height: 40px;"></div>
        <div class="platform" style="left: 520px; top: 200px; width: 120px; height: 40px;"></div>
        <div class="platform" style="left: 680px; top: 150px; width: 120px; height: 40px;"></div>
    </div>

    <script>
        // Game setup variables
        const player = document.getElementById("player");
        const platforms = document.querySelectorAll(".platform");
        const goal = document.getElementById("goal");

        // Player physics variables
        let pX = 50, pY = 200;      // Start positions
        let pWidth = 30, pHeight = 40;
        let velX = 0, velY = 0;     // Current speeds
        let isGrounded = false;

        // Physics constants
        const gravity = 0.5;
        const speed = 4;
        const jumpForce = -10;

        // Track keys being held down
        let keys = {};
        window.addEventListener("keydown", (e) => keys[e.key.toLowerCase()] = true);
        window.addEventListener("keyup", (e) => keys[e.key.toLowerCase()] = false);

        // Box collision mathematical formula
        function checkCollision(rect1, rect2) {
            return rect1.x < rect2.x + rect2.w &&
                   rect1.x + rect1.w > rect2.x &&
                   rect1.y < rect2.y + rect2.h &&
                   rect1.y + rect1.h > rect2.y;
        }

        // The continuous Game Loop running 60 times a second
        function update() {
            // 1. Horizontal movement handling
            if (keys["arrowright"] || keys["d"]) velX = speed;
            else if (keys["arrowleft"] || keys["a"]) velX = -speed;
            else velX = 0;

            // 2. Vertical jump handling
            if ((keys[" "] || keys["arrowup"] || keys["w"]) && isGrounded) {
                velY = jumpForce;
                isGrounded = false;
            }

            // Apply gravity forces
            velY += gravity;

            // Move X and handle boundary blocks
            pX += velX;
            if (pX < 0) pX = 0;
            if (pX > 770) pX = 770;

            // Move Y position
            pY += velY;
            isGrounded = false;

            // Create object bounds for player
            let pBounds = { x: pX, y: pY, w: pWidth, h: pHeight };

            // 3. Platform Collision handling loop
            platforms.forEach(plat => {
                let platBounds = {
                    x: parseInt(plat.style.left),
                    y: parseInt(plat.style.top),
                    w: parseInt(plat.style.width),
                    h: parseInt(plat.style.height)
                };

                if (checkCollision(pBounds, platBounds)) {
                    // If falling downward onto a platform surface
                    if (velY > 0 && (pY + pHeight - velY) <= platBounds.y) {
                        pY = platBounds.y - pHeight;
                        velY = 0;
                        isGrounded = true;
                    }
                }
            });

            // Fall into pit check (Reset player)
            if (pY > 400) {
                pX = 50;
                pY = 200;
                velY = 0;
            }

            // 4. Goal winning condition check
            let goalBounds = {
                x: parseInt(goal.style.left),
                y: parseInt(goal.style.top),
                w: 40, h: 40
            };
            if (checkCollision({ x: pX, y: pY, w: pWidth, h: pHeight }, goalBounds)) {
                alert("🎉 You Win! Great job!");
                pX = 50; // Reset
                pY = 200;
            }

            // Update physical layout elements on your screen
            player.style.left = pX + "px";
            player.style.top = pY + "px";

            requestAnimationFrame(update);
        }

        // Start the game loop engine
        update();
    </script>
</body>
</html>
