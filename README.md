# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 29/11/2026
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


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>JSdrawing</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <main>
        <h1>JSdrawing</h1>

        <p>Pick a shape, then press, drag and release on the canvas.</p>

        <div class="bar">

            <label for="shape">Shape
                <select id="shape">
                    <option value="line">Line</option>
                    <option value="rectangle">Rectangle</option>
                    <option value="circle">Circle</option>
                </select>
            </label>

            <label for="color">
                Color
                <input type="color" id="color" value="#1f6feb">
            </label>

            <button id="undo" type="button">Undo</button>
            <button id="clear" type="button">Clear canvas</button>

        </div>

        <div class="canvaswrap">
            <canvas
                id="canvas"
                width="800"
                height="500"
                tabindex="0"
                aria-label="Drawing area">
            </canvas>
        </div>

        <div id="status">Ready. Nothing drawn yet.</div>

    </main>

    <script src="script.js"></script>
</body>
</html>



## OUTPUT

<img width="1100" height="850" alt="image" src="https://github.com/user-attachments/assets/3570fc6c-d1ec-48ee-8a4a-b22c06a21088" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
