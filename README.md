<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kyle Jasper Edjec | Portfolio</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }
        header {
            background: #2c3e50;
            color: white;
            text-align: center;
            padding: 60px 20px;
        }
        h1 { margin: 0; font-size: 2.5em; }
        h2 { color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 10px; }
        
        .container {
            max-width: 1000px;
            margin: 20px auto;
            padding: 20px;
            background: white;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        section { margin: 40px 0; }
        
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }
        .project-card {
            border: 1px solid #ddd;
            padding: 15px;
            border-radius: 8px;
            background: #fff;
        }
        footer {
            text-align: center;
            padding: 20px;
            background: #2c3e50;
            color: white;
        }
    </style>
</head>
<body>

    <header>
        <h1>Kyle Jasper Edjec</h1>
        <p>Computer Science Student | Aspiring Software Developer | Davao, Philippines</p>
    </header>

    <div class="container">

        <section>
            <h2>About Me</h2>
            <p>Hi! I'm a passionate Computer Science student from Davao. I enjoy building web applications, solving problems, and learning new technologies. Currently looking for opportunities to grow as a developer.</p>
        </section>

        <section>
            <h2>Education</h2>
            <p><strong>Bachelor of Science in Computer Science</strong><br>
            [Your University Name], Davao<br>
            Expected Graduation: [Year]</p>
        </section>

        <section>
            <h2>Skills</h2>
            <p><strong>Programming:</strong> Java, Python, HTML, CSS, JavaScript, PHP<br>
            <strong>Tools & Frameworks:</strong> Git, GitHub, MySQL, Bootstrap, React (learning)<br>
            <strong>Soft Skills:</strong> Problem Solving, Teamwork, Communication</p>
        </section>

        <section>
            <h2>Projects</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <h3>Project Title 1</h3>
                    <p>Short description of what you built and what technologies you used.</p>
                    <p><strong>Tech:</strong> HTML, CSS, JavaScript</p>
                    <a href="#">View Project →</a>
                </div>

                <div class="project-card">
                    <h3>Project Title 2</h3>
                    <p>Short description...</p>
                    <p><strong>Tech:</strong> Python, Django / Flask</p>
                    <a href="#">View Project →</a>
                </div>

                <!-- Add more projects here -->
            </div>
        </section>

    </div>

    <footer>
        <p>Connect with me: <a href="https://github.com/EdjecKyle" style="color:white;">GitHub</a> | Email: your.email@example.com</p>
    </footer>

</body>
</html>
