# cute-wallpapers
A colorful and fun mini webpage showcasing cute wallpapers,This project is perfect for beginners learning HTML and CSS. It features adorable images of kittens and bears with captions, with HTML + CSS ,This project is designed to help beginners learn how to create and style a simple webpage, 

<!DOCTYPE html>
<html>
<head>
    <title>Cute Wallpapers</title>
    <style>
        body {
            background: linear-gradient(to right, #ffcccc, #ffe6ff);
            font-family: Arial, sans-serif;
            text-align: center;
            padding: 20px;
        }
        h1 {
            color: #ff3399;
            text-shadow: 2px 2px #ffeeee;
        }
        p {
            color: #333333;
        }
        .wallpaper {
            display: inline-block;
            margin: 15px;
            border: 5px solid #ffccff;
            border-radius: 10px;
            overflow: hidden;
        }
        .wallpaper img {
            width: 200px;
            height: 200px;
            display: block;
        }
        .caption {
            background-color: #ffeeff;
            color: #ff3399;
            padding: 5px;
        }
    </style>
</head>
<body>

    <h1>Cute Wallpapers</h1>
    <p>Here are some cute wallpapers to brighten your day!</p>

    <div class="wallpaper">
        <img src="https://placekitten.com/200/200" alt="Cute Kitten">
        <div class="caption">Adorable Kitten</div>
    </div>

    <div class="wallpaper">
        <img src="https://placebear.com/200/200" alt="Cute Bear">
        <div class="caption">Sweet Bear</div>
    </div>

    <div class="wallpaper">
        <img src="https://placekitten.com/201/200" alt="Kitten 2">
        <div class="caption">Playful Kitten</div>
    </div>

    <div class="wallpaper">
        <img src="https://placebear.com/201/200" alt="Bear 2">
        <div class="caption">Happy Bear</div>
    </div>

</body>
</html>
