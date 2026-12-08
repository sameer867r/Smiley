# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Drawing Application</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #eef2f7;
            min-height: 100vh;
            padding: 30px;
        }

        h1 {
            text-align: center;
            color: #263b60;
            margin-bottom: 25px;
        }

        .container {
            max-width: 1000px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 5px 20px #0002;
        }

        .toolbar {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: center;
            margin-bottom: 20px;
        }

        button {
            padding: 10px 16px;
            border: none;
            border-radius: 7px;
            background: #e5eaf2;
            cursor: pointer;
            font-size: 14px;
        }

        button:hover {
            background: #cbd8ed;
        }

        button.active {
            background: #315fbd;
            color: white;
        }

        .controls {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        input[type="color"] {
            width: 40px;
            height: 35px;
            cursor: pointer;
            border: none;
        }

        input[type="range"] {
            width: 100px;
            cursor: pointer;
        }

        .clear {
            background: #e74c3c;
            color: white;
        }

        .clear:hover {
            background: #c0392b;
        }

        .canvas-container {
            width: 100%;
            border: 2px solid #ccd5e2;
            border-radius: 10px;
            overflow: hidden;
        }

        canvas {
            display: block;
            width: 100%;
            height: 450px;
            background: white;
            cursor: crosshair;
            touch-action: none;
        }

        .info {
            text-align: center;
            margin-top: 15px;
            color: #777;
            font-size: 14px;
        }
    </style>
</head>

<body>

    <h1>Drawing Application</h1>

    <div class="container">

        <div class="toolbar">

            <button class="active" onclick="setTool('line', this)">
                Line
            </button>

            <button onclick="setTool('rectangle', this)">
                Rectangle
            </button>

            <button onclick="setTool('circle', this)">
                Circle
            </button>

            <button onclick="setTool('erase', this)">
                Eraser
            </button>

            <div class="controls">
                <label>Color:</label>
                <input type="color" id="color" value="#000000">
            </div>

            <div class="controls">
                <label>Width:</label>
                <input type="range" id="width"
                       min="1" max="30" value="3">
                <span id="widthValue">3</span>
            </div>

            <button class="clear" onclick="clearCanvas()">
                Clear Canvas
            </button>

        </div>

        <div class="canvas-container">
            <canvas id="canvas"></canvas>
        </div>

        <p class="info">
            Select a shape and draw using your mouse or touch screen.
        </p>

    </div>

    <script>

        const canvas = document.getElementById("canvas");
        const ctx = canvas.getContext("2d");

        let tool = "line";
        let drawing = false;

        let startX, startY;
        let savedImage;

        const color = document.getElementById("color");
        const width = document.getElementById("width");
        const widthValue = document.getElementById("widthValue");

        // Set canvas dimensions
        function resizeCanvas() {
            const image = ctx.getImageData(
                0, 0, canvas.width, canvas.height
            );

            const oldWidth = canvas.width;
            const oldHeight = canvas.height;

            canvas.width = canvas.clientWidth;
            canvas.height = canvas.clientHeight;

            if (oldWidth > 0 && oldHeight > 0) {
                ctx.putImageData(image, 0, 0);
            }

            ctx.lineCap = "round";
            ctx.lineJoin = "round";
        }

        resizeCanvas();

        // Select drawing tool
        function setTool(selectedTool, button) {
            tool = selectedTool;

            document.querySelectorAll(".toolbar button")
                .forEach(btn => btn.classList.remove("active"));

            button.classList.add("active");
        }

        // Change line width
        width.addEventListener("input", function() {
            widthValue.textContent = width.value;
        });

        // Get mouse position
        function getPosition(e) {
            const rect = canvas.getBoundingClientRect();

            return {
                x: (e.clientX - rect.left) *
                    canvas.width / rect.width,
                y: (e.clientY - rect.top) *
                    canvas.height / rect.height
            };
        }

        // Start drawing
        canvas.addEventListener("pointerdown", function(e) {
            drawing = true;

            const pos = getPosition(e);

            startX = pos.x;
            startY = pos.y;

            canvas.setPointerCapture(e.pointerId);

            savedImage = ctx.getImageData(
                0, 0, canvas.width, canvas.height
            );

            ctx.beginPath();
            ctx.moveTo(startX, startY);
        });

        // Draw shapes
        canvas.addEventListener("pointermove", function(e) {
            if (!drawing) return;

            const pos = getPosition(e);

            ctx.putImageData(savedImage, 0, 0);

            ctx.beginPath();

            ctx.strokeStyle =
                tool === "erase" ? "white" : color.value;

            ctx.lineWidth =
                tool === "erase" ? 20 : width.value;

            if (tool === "line") {
                ctx.moveTo(startX, startY);
                ctx.lineTo(pos.x, pos.y);
                ctx.stroke();
            }

            else if (tool === "rectangle") {
                ctx.strokeRect(
                    startX,
                    startY,
                    pos.x - startX,
                    pos.y - startY
                );
            }

            else if (tool === "circle") {
                const radius = Math.sqrt(
                    Math.pow(pos.x - startX, 2) +
                    Math.pow(pos.y - startY, 2)
                );

                ctx.arc(
                    startX,
                    startY,
                    radius,
                    0,
                    2 * Math.PI
                );

                ctx.stroke();
            }

            else if (tool === "erase") {
                ctx.beginPath();
                ctx.moveTo(startX, startY);
                ctx.lineTo(pos.x, pos.y);
                ctx.stroke();
            }
        });

        // Stop drawing
        function stopDrawing() {
            drawing = false;
        }

        canvas.addEventListener("pointerup", stopDrawing);
        canvas.addEventListener("pointercancel", stopDrawing);
        canvas.addEventListener("pointerleave", function(e) {
            if (drawing && !canvas.hasPointerCapture(e.pointerId)) {
                stopDrawing();
            }
        });

        // Clear canvas
        function clearCanvas() {
            ctx.clearRect(
                0, 0, canvas.width, canvas.height
            );
        }

    </script>

</body>
</html>
```

## OUTPUT
![alt text](screenshot.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
