<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>

<style>

/* General Styling */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    text-align: center;
    font-size: 10px;
}

/* Header */
header {
    background-color: #201939;
    color: white;
    padding: 12px;
}

header h1 {
    font-size: 20px;
    margin-bottom: 10px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 8px;
    font-size: 10px;
}

/* Home */
.hero {
    background-color: #4b0870;
    padding: 15px;
}

.hero img {
    width: 50px;
    height: 15px;
}

.hero h2 {
    color: #2477d4;
    margin: 8px;
    font-size: 15px;
}

.hero p {
    color: black;
}

/* About */
.about {
    background-color: #f6eaf7;
    padding: 20px 10px;
}

h2 {
    margin-bottom: 12px;
    font-size: 15px;
}

/* Skills */
.skills {
    background-color: #ffe000;
    padding: 20px;
}

.skill-list {
    display: flex;
    justify-content: center;
    gap: 15px;
    flex-wrap: wrap;
}

.skill-list span {
    background-color: #f5e9f5;
    padding: 10px 22px;
    min-width: 65px;
}

/* Education */
.education {
    background-color: #f6eaf7;
    padding: 20px 10px;
}

.edu-box {
    background-color: #796b7e;
    color: white;
    padding: 20px;
    margin: 8px 0;
}

.edu-box h3 {
    margin-bottom: 10px;
    font-size: 12px;
}

/* Projects */
.projects {
    background-color: #32cd00;
    padding: 22px 10px;
}

.project-list {
    display: flex;
    justify-content: space-around;
    gap: 15px;
}

.project-list div {
    flex: 1;
    padding: 8px;
}

.project-list h3 {
    margin-bottom: 12px;
    font-size: 12px;
}

/* Contact */
.contact {
    background-color: #e8b5df;
    padding: 20px;
}

.contact p {
    margin: 10px;
}

/* Footer */
footer {
    background-color: #38205f;
    color: white;
    padding: 18px;
}

/* Mobile Responsive */
@media (max-width: 600px) {
    .project-list {
        flex-direction: column;
    }

    .skill-list {
        flex-direction: column;
        align-items: center;
    }

    .skill-list span {
        width: 80%;
    }

    nav a {
        display: inline-block;
        margin: 5px;
    }
}

/* Fix colours when saving as PDF */
* {
    -webkit-print-color-adjust: exact !important;
    print-color-adjust: exact !important;
}

@media print {
    body {
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
    }

    header, .hero, .about, .skills,
    .education, .edu-box, .projects,
    .contact, footer {
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
    }
}


</style>
</head>

<body>

<!-- Header -->
<header>
    <h1>My Portfolio</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#skills">Skills</a>
        <a href="#education">Education</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<!-- Home -->
<section id="home" class="hero">
    <img src="profile.jpg" alt="Student Photo">
    <h2>Vishnupriya</h2>
    <p>B.Tech CSE 1st Year Student</p>
</section>

<!-- About -->
<section class="about">
    <h2>About Me</h2>
    <p>
        I am a first-year B.Tech Computer Science student interested in
        web development and programming. I am eager to learn new
        technologies and improve my skills.
    </p>
</section>

<!-- Skills -->
<section id="skills" class="skills">
    <h2>Skills</h2>

    <div class="skill-list">
        <span>HTML</span>
        <span>CSS</span>
        <span>Python</span>
        <span>Problem solving</span>
        <span>Communication</span>
    </div>
</section>

<!-- Education -->
<section id="education" class="education">
    <h2>Education</h2>

    <div class="edu-box">
        <h3>B.Tech Computer Science Engineering</h3>
        <p>1st Year - 2026 to Present</p>
    </div>

    <div class="edu-box">
        <h3>Intermediate</h3>
        <p>Completed in 2026</p>
    </div>

    <div class="edu-box">
        <h3>Secondary School</h3>
        <p>Completed in 2024</p>
    </div>
</section>

<!-- Projects -->
<section id="projects" class="projects">
    <h2>Projects</h2>

    <div class="project-list">
        <div>
            <h3>Health Care Portal</h3>
            <p>A simple webpage built using HTML and CSS to display health information and services.</p>
        </div>

        <div>
            <h3>Health Project 2</h3>
            <p>A basic multi-section business webpage styled using containers and styles.</p>
        </div>

        <div>
            <h3>Project 3</h3>
            <p>A startup landing page with modern design and responsive layout.</p>
        </div>
    </div>
</section>

<!-- Contact -->
<section id="contact" class="contact">
    <h2>Contact Me</h2>
    <p>Email: yourmail@gmail.com</p>
    <p>Phone: Your Phone Number</p>
    <p>Location: Vijayawada, Andhra Pradesh, India</p>
</section>

<!-- Footer -->
<footer>
    <p>© 2026 Your Name. All rights reserved.</p>
</footer>

</body>
</html>
