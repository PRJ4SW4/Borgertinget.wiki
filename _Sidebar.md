<!DOCTYPE html>
<html>
<head>
    <title>Custom Sidebar</title>
    <style>
        body {
            font-family: sans-serif;
            margin: 0;
            display: flex;
        }

        .sidebar {
            width: 250px;
            background-color: #f0f0f0;
            padding: 20px;
            box-sizing: border-box;
            height: 100vh;
        }

        .sidebar h2 {
            margin-top: 0;
            margin-bottom: 20px;
        }

        .sidebar ul {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .sidebar li {
            margin-bottom: 10px;
        }

        .sidebar a {
            text-decoration: none;
            color: #333;
            display: block;
            padding: 8px 12px;
            border-radius: 4px;
        }

        .sidebar a:hover {
            background-color: #ddd;
        }

        .content {
            flex-grow: 1;
            padding: 20px;
        }
    </style>
</head>
<body>

    <div class="sidebar">
        <h2>Navigation</h2>
        <ul>
            <li><a href="Home.md">Home</a></li>
            <li><a href="CICD%20Dummy%20Test%20Setup.md">CICD Setup</a></li>
        </ul>
    </div>

    <div class="content">
        <h1>Main Content Area</h1>
        <p>This is where your main wiki content will be displayed.</p>
    </div>

</body>
</html>