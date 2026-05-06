# Template
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>YOUR GAME NAME HERE</title>
    
    <!-- Rose Favicon (always the same) -->
    <link rel="icon" href="https://em-content.zobj.net/source/twitter/376/rose_1f339.png" type="image/png">
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');
        body { margin:0; background:#000011; display:flex; justify-content:center; align-items:center; min-height:100vh; font-family: 'Press Start 2P', cursive; color:white; }
        canvas { border: 4px solid #00aaff; box-shadow: 0 0 40px #00aaff; }
    </style>
</head>
<body>
    <div style="position:relative;">
        <canvas id="game" width="800" height="600"></canvas>
        
        <!-- Your game content goes here -->
        
        <!-- L.E.O GAMES Footer (always the same) -->
        <div style="position:absolute; bottom:15px; width:100%; text-align:center; font-size:11px; color:#666666;">
            © L.E.O GAMES 2026
        </div>
    </div>

    <script>
        // Your game JavaScript goes here
        console.log("L.E.O GAMES template loaded!");
    </script>
</body>
</html>
