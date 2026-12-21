<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f4f6ff;
            color: #222;
        }

        header {
            background: #171c35;
            color: white;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h2 {
            color: #6c8cff;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
        }

        .hero {
            text-align: center;
            padding: 120px 20px;
        }

        .hero h1 {
            font-size: 45px;
            margin-bottom: 20px;
        }

        .hero span {
            color: #536dfe;
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 30px;
        }

        button {
            background: #536dfe;
            color: white;
            padding: 14px 30px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background: #354bd1;
        }

        .about {
            background: white;
            padding: 60px 20px;
            text-align: center;
        }

        footer {
            background: #171c35;
            color: white;
            text-align: center;
            padding: 20px;
        }
    </style>
</head>

<body>

    <header>
        <h2>MyWebsite</h2>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <h1>Welcome to <span>My Website</span></h1>

        <p>Explore my first website created using HTML, CSS and JavaScript.</p>

        <button onclick="showMessage()">Get Started</button>
    </section>

    <section class="about" id="about">
        <h2>About Us</h2>
        <p>This is my first website project. More features coming soon!</p>
    </section>

    <footer>
        <p>© 2026 MyWebsite. All Rights Reserved.</p>
    </footer>

    <script>
        function showMessage() {
            alert("Welcome! Thanks for visiting my website.");
        }
    </script>

</body>
</html>
