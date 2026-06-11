# Peace
Portfolio for past works
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Peace Web Design</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #0f0f0f;
      color: #ffffff;
      line-height: 1.6;
    }

    header {
      padding: 20px 10%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #121212;
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    header h1 {
      font-size: 20px;
      color: #00ffd5;
    }

    nav a {
      color: white;
      margin-left: 20px;
      text-decoration: none;
      font-size: 14px;
    }

    nav a:hover {
      color: #00ffd5;
    }

    .hero {
      padding: 100px 10%;
      text-align: center;
    }

    .hero h2 {
      font-size: 40px;
      color: #00ffd5;
    }

    .hero p {
      margin-top: 15px;
      color: #ccc;
      max-width: 700px;
      margin-left: auto;
      margin-right: auto;
    }

    .btn {
      margin-top: 25px;
      padding: 12px 25px;
      background: #00ffd5;
      color: black;
      border: none;
      cursor: pointer;
      font-weight: bold;
      border-radius: 5px;
    }

    section {
      padding: 80px 10%;
    }

    h3 {
      margin-bottom: 20px;
      color: #00ffd5;
      font-size: 24px;
    }

    .services, .portfolio {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .card {
      background: #1a1a1a;
      padding: 20px;
      border-radius: 10px;
    }

    .card:hover {
      transform: translateY(-5px);
      transition: 0.3s;
    }

    .about p {
      color: #ccc;
      max-width: 800px;
    }

    .testimonial {
      background: #1a1a1a;
      padding: 20px;
      border-radius: 10px;
      text-align: center;
      color: #aaa;
    }

    .contact a {
      color: #00ffd5;
      text-decoration: none;
    }

    footer {
      text-align: center;
      padding: 30px;
      background: #121212;
      color: #777;
    }

    .badge {
      display: inline-block;
      margin-top: 10px;
      padding: 5px 10px;
      background: #00ffd5;
      color: black;
      font-size: 12px;
      border-radius: 5px;
    }

    img.profile {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      margin-top: 20px;
      object-fit: cover;
      border: 2px solid #00ffd5;
    }
  </style>
</head>

<body>

<header>
  <h1>Peace Web Design</h1>
  <nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#portfolio">Portfolio</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero">
  <h2>Freelance Web Designer & Digital Marketer</h2>
  <p>
    I am a freelance web designer helping brands and businesses create modern websites that attract customers, build trust online and help keep customers coming back.
  </p>
  <button class="btn" onclick="window.location.href='#contact'">Hire Me</button>
  <div class="badge">Available for Work</div>
</section>

<section id="about" class="about">
  <h3>About Me</h3>
  <p>
    I specialize in building modern, responsive and high-converting websites for businesses. My focus is on helping brands grow their online presence through clean design, strong branding and user-friendly experiences.
  </p>
  <img src="your-image.jpg" alt="Profile Picture" class="profile"/>
</section>

<section id="services">
  <h3>Services</h3>
  <div class="services">
    <div class="card">Website Design</div>
    <div class="card">Landing Pages</div>
    <div class="card">Website Redesign</div>
    <div class="card">SEO Setup</div>
    <div class="card">E-commerce Websites</div>
  </div>
</section>

<section id="portfolio">
  <h3>Portfolio</h3>
  <div class="portfolio">
    <div class="card">Fashion Store Website</div>
    <div class="card">Gym & Fitness Website</div>
    <div class="card">Gaming Store Website</div>
    <div class="card">Pet Store Website</div>
    <div class="card">Kids Store Website</div>
  </div>
</section>

<section>
  <h3>Testimonials</h3>
  <div class="testimonial">
    Testimonials coming soon...
  </div>
</section>

<section id="contact" class="contact">
  <h3>Contact</h3>
  <p>Email: <a href="mailto:peacesimiloluwa1@gmail.com">peacesimiloluwa1@gmail.com</a></p>
</section>

<footer>
  © 2026 Peace Web Design. All rights reserved.
</footer>

</body>
</html>
