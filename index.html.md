<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
    <title>Tasker</title>
</head>
<body>
    <div class="container">
        <h1>Tasker</h1>
        <form action="https://formspree.io/f/mnnqqnob" method="POST">
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" required>

            <label for="task">Task:</label>
            <input type="text" id="task" name="task" required>

            <label for="due-date">Due date:</label>
            <input type="date" id="due-date" name="due-date" required>

            <label for="email">Contact (Email):</label>
            <input type="email" id="email" name="email" required>

            <button type="submit">Submit</button>
        </form>
    </div>
</body>
</html>
