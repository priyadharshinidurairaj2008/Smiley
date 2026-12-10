## Ex07 Smiley Drawing using HTML5 Canvas
## Date:09/12/2026
## Reg.no:26018361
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
~~~

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>JavaScript Drawing Application - Ex 07</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, sans-serif;
        }
        body {
            background: linear-gradient(135deg, #0f172a, #1e293b);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: #f8fafc;
            padding: 15px;
        }
        h2 {
            color: #38bdf8;
            margin-bottom: 14px;
            letter-spacing: 1px;
        }
        .toolbar {
            background-color: #1e293b;
            border: 1px solid #334155;
            padding: 12px 18px;
            border-radius: 12px;
            display: flex;
            flex-wrap: wrap;
            gap: 14px;
            align-items: center;
            justify-content: center;
            margin-bottom: 15px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);
        }
        .tool-group {
            display: flex;
            align-items: center;
            gap: 6px;
        }
        label {
            font-size: 14px;
            font-weight: bold;
            color: #cbd5e1;
        }
        button {
            padding: 8px 14px;
            border: none;
            border-radius: 6px;
            background-color: #334155;
            color: #fff;
            font-weight: bold;
            cursor: pointer;
            font-size: 14px;
            transition: background 0.2s;
        }
        button:hover {
            background-color: #475569;
        }
        button.active {
            background-color: #0284c7;
            box-shadow: 0 0 8px rgba(56, 189, 248, 0.6);
        }
        .btn-erase.active {
            background-color: #d97706;
        }
        .btn-clear {
            background-color: #dc2626;
        }
        .btn-clear:hover {
            background-color: #b91c1c;
        }
        input[type="color"] {
            width: 38px;
            height: 34px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            background: none;
        }
        input[type="range"] {
            cursor: pointer;
        }
        canvas {
            background-color: #ffffff;
            border: 4px solid #38bdf8;
            border-radius: 12px;
            cursor: crosshair;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }
        footer {
            margin-top: 15px;
            font-size: 14px;
            color: #94a3b8;
        }
    </style>
</head>
<body>

    <h2>JAVASCRIPT DRAWING APPLICATION</h2>

    <div class="toolbar">
        <div class="tool-group">
            <label>Shape:</label>
            <button class="shape-btn active" onclick="setTool('brush', this)">Brush</button>
            <button class="shape-btn" onclick="setTool('line', this)">Line</button>
            <button class="shape-btn" onclick="setTool('rect', this)">Rectangle</button>
            <button class="shape-btn" onclick="setTool('circle', this)">Circle</button>
        </div>

        <div class="tool-group">
            <label>Color:</label>
            <input type="color" id="colorPicker" value="#0284c7">
        </div>

        <div class="tool-group">
            <label>Width:</label>
            <input type="range" id="lineWidth" min="1" max="30" value="4">
            <span id="widthVal">4px</span>
        </div>

        <div class="tool-group">
            <button class="shape-btn btn-erase" onclick="setTool('erase', this)">Erase</button>
            <button class="btn-clear" onclick="clearCanvas()">Clear Canvas</button>
        </div>
    </div>

    <canvas id="drawingCanvas" width="800" height="450"></canvas>

    <footer>
        Designed & Developed by <b>PRIYADHARSHINI D</b>
    </footer>

    <script>
        const canvas = document.getElementById('drawingCanvas');
        const ctx = canvas.getContext('2d');
        const colorPicker = document.getElementById('colorPicker');
        const lineWidth = document.getElementById('lineWidth');
        const widthVal = document.getElementById('widthVal');

        let isDrawing = false;
        let currentTool = 'brush';
        let startX = 0, startY = 0;
        let snapshot;

        // Fill initial white background
        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        lineWidth.addEventListener('input', () => {
            widthVal.textContent = lineWidth.value + 'px';
        });

        function setTool(tool, btn) {
            currentTool = tool;
            document.querySelectorAll('.shape-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
        }

        function clearCanvas() {
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
        }

        canvas.addEventListener('mousedown', (e) => {
            isDrawing = true;
            startX = e.offsetX;
            startY = e.offsetY;
            ctx.beginPath();
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';
            ctx.lineWidth = lineWidth.value;
            ctx.strokeStyle = currentTool === 'erase' ? '#ffffff' : colorPicker.value;
            snapshot = ctx.getImageData(0, 0, canvas.width, canvas.height);
        });

        canvas.addEventListener('mousemove', (e) => {
            if (!isDrawing) return;

            if (currentTool === 'brush' || currentTool === 'erase') {
                ctx.lineTo(e.offsetX, e.offsetY);
                ctx.stroke();
            } else {
                ctx.putImageData(snapshot, 0, 0);
                ctx.beginPath();
                if (currentTool === 'line') {
                    ctx.moveTo(startX, startY);
                    ctx.lineTo(e.offsetX, e.offsetY);
                } else if (currentTool === 'rect') {
                    ctx.rect(startX, startY, e.offsetX - startX, e.offsetY - startY);
                } else if (currentTool === 'circle') {
                    let radius = Math.sqrt(Math.pow(e.offsetX - startX, 2) + Math.pow(e.offsetY - startY, 2));
                    ctx.arc(startX, startY, radius, 0, 2 * Math.PI);
                }
                ctx.stroke();
            }
        });

        canvas.addEventListener('mouseup', () => {
            isDrawing = false;
        });

        canvas.addEventListener('mouseleave', () => {
            isDrawing = false;
        });
    </script>

</body>
</html>

~~~

## OUTPUT
<img width="1121" height="309" alt="Screenshot 2026-12-09 144054" src="https://github.com/user-attachments/assets/4e44235d-2c82-4ffe-a057-c99ae9620acf" />
<img width="1893" height="904" alt="{52A30B64-E86F-4EB7-8A1D-2FBDAC1766D5}" src="https://github.com/user-attachments/assets/78a02b92-ca29-4ada-bcf8-063b515ac950" />


<img width="1920" height="939" alt="Screenshot 2026-12-09 140622" src="https://github.com/user-attachments/assets/06b5eeb2-d16a-4010-a128-53c5fe1fca2b" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
