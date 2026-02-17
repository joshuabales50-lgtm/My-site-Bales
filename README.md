# My-site-Bales
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Car World</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #111;
            color: white;
        }

        header {
            background: linear-gradient(to right, #000000, #1c1c1c);
            padding: 20px;
            text-align: center;
        }

        header h1 {
            font-size: 2.5em;
            color: #ff3c00;
        }

        nav {
            display: flex;
            justify-content: center;
            background-color: #222;
            padding: 10px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
            transition: 0.3s;
        }

        nav a:hover {
            color: #ff3c00;
        }

        .hero {
            height: 80vh;
            background: url('https://images.unsplash.com/photo-1493238792000-8113da705763') no-repeat center center/cover;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .hero h2 {
            font-size: 3em;
            background: rgba(0,0,0,0.6);
            padding: 20px;
            border-radius: 10px;
        }

        .cars {
            padding: 50px 20px;
            text-align: center;
        }

        .car-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .car-card {
            background-color: #1c1c1c;
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.3s;
        }

        .car-card:hover {
            transform: scale(1.05);
        }

        .car-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .car-card h3 {
            padding: 15px;
            color: #ff3c00;
        }

        footer {
            background-color: #000;
            text-align: center;
            padding: 20px;
            
