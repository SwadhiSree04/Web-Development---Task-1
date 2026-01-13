<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Webpage-Internship Task 1</title>

    <!-- CSS Styling -->
    <style>
        body {
            font-family: "Comic Sans MS", cursive;
            color: white;
            background-image: url("Webpage-1.jpeg");
            background-size: cover;
            background-repeat: no-repeat;
            background-position: center;
            text-align: center;
            padding: 24px;
        }

        h1 {
            color: black;
        }

        p {
            color: #2E7D32;
            font-size: 18px;
        }

        img {
            width: 200px;
            margin: 20px 0;
        }

        a {
            display: block;
            margin: 10px;
            color: black;
            text-decoration: none;
        }

        button {
            padding: 10px 20px;
            background-color: white;
            color: black;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: green;
        }
    </style>

    <!-- JavaScript -->
    <script>
        function showMessage() {
            alert("Hello! This is my first webpage.");
        }
    </script>
</head>
<body>

    <h1>Welcome to My Webpage</h1>

    <p>
        This webpage is created as part of my internship to learn the basics of
        HTML, CSS, and JavaScript.
    </p>

    <img src="Rabbit.jpg" alt="My Image">

    <a href="https://www.google.com" target="_blank">
        Visit Google
    </a>

    <button onclick="showMessage()">
        Click Me
    </button>

</body>
</html>
