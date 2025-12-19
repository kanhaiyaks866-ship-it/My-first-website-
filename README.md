# My-first-website-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Website</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- CSS -->
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
        }

        header {
            background: #333;
            color: white;
            padding: 15px;
            text-align: center;
        }

        nav {
            background: #555;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 10px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: yellow;
        }

        section {
            padding: 20px;
            background: white;
            margin: 10px;
            border-radius: 5px;
        }

        .services div {
            background: #eaeaea;
            padding: 15px;
            margin: 10px 0;
            border-radius: 5px;
        }

        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 10px;
        }

        button {
            padding: 10px 20px;
            background: green;
            color: white;
            border: none;
            cursor: pointer;
        }

        button:hover {
            background: darkgreen;
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <h1>Welcome to My Website</h1>
        <p>HTML Complete Website Example</p>
    </header>

    <!-- Navigation -->
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>

    <!-- Home -->
    <section id="home">
        <h2>Home</h2>
        <p>This is my first complete website made using HTML, CSS and JavaScript.</p>
        <button onclick="showMessage()">Click Me</button>
    </section>

    <!-- About -->
    <section id="about">
        <h2>About Us</h2>
        <p>
            We are learning web development.  
            HTML is used for structure, CSS for design, and JavaScript for logic.
        </p>
    </section>

    <!-- Services -->
    <section id="services" class="services">
        <h2>Our Services</h2>
        <div>Website Design</div>
        <div>Web Development</div>
        <div>Python & Programming</div>
    </section>

    <!-- Contact -->
    <section id="contact">
        <h2>Contact Us</h2>
        <form>
            Name:<br>
            <input type="text" required><br><br>
            Email:<br>
            <input type="email" required><br><br>
            Message:<br>
            <textarea rows="4"></textarea><br><br>
            <button type="submit">Send</button>
        </form>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2025 My Website | All Rights Reserved</p>
    </footer>

    <!-- JavaScript -->
    <script>
        function showMessage() {
            alert("Welcome! You clicked the button 🎉");
        }
    </script>

</body>
</html>
