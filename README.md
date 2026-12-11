# Ex07 Smiley Drawing using HTML5 Canvas
## Date:09-12-2026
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
<html>
    <head>
        <title>SMILEYIMAGE</title>
        <style>
            canvas
            {
                border: 12px red solid;
                background-color: white;
            }
        </style>
    </head>
    <body>
        <canvas id="graph" height="550" width="850"></canvas>
        <script>
            var c = document.getElementById('graph');
            var ctx = c.getContext('2d');
            
            ctx.font = '40px Arial';
            ctx.fillStyle='black';
            ctx.fillText('VIKNESH A[26011070]', 180, 510);


            ctx.beginPath();
            ctx.arc(400,260,180,0,2*Math.PI);
            ctx.fillStyle='yellow';
            ctx.strokeStyle='beige';
            ctx.lineWidth=6;
            ctx.stroke();
            ctx.fill();
            
            

           

            ctx.beginPath();
            ctx.arc(480,210,15,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.strokeStyle='black';
            ctx.lineWidth=3;
            ctx.stroke();
            ctx.fill();
            
            
            ctx.beginPath();
            ctx.arc(320,210,15,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.strokeStyle='black';
            ctx.lineWidth=3;
            ctx.stroke();
            ctx.fill();

            

            ctx.beginPath();
            ctx.arc(400,330,45,0,Math.PI);
            ctx.fillStyle='red';
            ctx.strokeStyle='black';
            ctx.lineWidth=6;
            ctx.fill();
            ctx.stroke();

            
           
          
           
        </script>
    </body>
</html>
```


## OUTPUT

![alt text](<Screenshot 2026-12-11 085348.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
