
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="SmartHelp Web Solutions - Website development, domain and hosting guidance for businesses.">
<title>SmartHelp Web Solutions | Build Your Online Presence</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
 font-family:Arial,sans-serif;
 background:#f6f8fc;color:#17243b;
 line-height:1.6
}
header{
 background:#102c52;color:white;
 padding:18px 6%;
 display:flex;justify-content:space-between;
 align-items:center;flex-wrap:wrap;gap:12px
}
.logo{font-size:21px;font-weight:bold}
nav{display:flex;gap:17px;flex-wrap:wrap}
nav a{color:white;text-decoration:none;font-size:14px}
.hero{
 background:linear-gradient(130deg,#102c52,#1767a9);
 color:white;text-align:center;
 padding:85px 18px
}
.hero h1{font-size:clamp(32px,6vw,52px);line-height:1.2}
.hero p{max-width:650px;margin:20px auto;color:#e1edff}
.btn{
 display:inline-block;background:#f5b942;
 color:#142b48;text-decoration:none;
 padding:13px 23px;border-radius:7px;
 font-weight:bold;margin-top:14px
}
section{padding:65px 7%}
.heading{text-align:center;margin-bottom:32px}
.heading h2{font-size:30px;color:#12345d}
.heading p{color:#66758b;margin-top:8px}
.grid{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:20px
}
.card{
 background:white;padding:25px;border-radius:13px;
 border:1px solid #e5eaf1;
 box-shadow:0 5px 20px #142b4810
}
.card .emoji{font-size:32px}
.card h3{margin:12px 0;color:#153d6d}
.card p{color:#65738a;font-size:14px}
.light{background:#eaf1f9}
.about{
 max-width:780px;margin:auto;text-align:center
}
.steps{
 max-width:800px;margin:auto;
 display:grid;gap:15px
}
.step{
 background:white;padding:18px;border-radius:10px;
 border-left:4px solid #2677c7
}
.contact{
 background:#102c52;color:white;text-align:center
}
.contact p{color:#d5e3f4;margin:10px}
.contact .btn{margin-top:20px}
footer{
 background:#091d36;color:#d2deec;
 text-align:center;padding:22px;font-size:13px
}
footer a{color:white}
</style>
</head>

<body>

<header>
 <div class="logo">SmartHelp Web Solutions</div>
 <nav>
  <a href="#home">Home</a>
  <a href="#services">Services</a>
  <a href="#work">Our Work</a>
  <a href="#about">About</a>
  <a href="#contact">Contact</a>
 </nav>
</header>

<div class="hero" id="home">
 <h1>Build Your Business Online</h1>
 <p>
  We are developing affordable digital solutions
  to help small businesses create their online presence.
 </p>
 <a class="btn" href="#services">Explore Services</a>
</div>

<section id="services">
 <div class="heading">
  <h2>Our Services</h2>
  <p>Digital services we aim to provide.</p>
 </div>

 <div class="grid">
  <div class="card">
   <div class="emoji">🌐</div>
   <h3>Website Development</h3>
   <p>Mobile-friendly websites for shops,
   schools, restaurants and businesses.</p>
  </div>

  <div class="card">
   <div class="emoji">🔗</div>
   <h3>Domain Assistance</h3>
   <p>Guidance on choosing and registering
   domain names such as .com.</p>
  </div>

  <div class="card">
   <div class="emoji">☁️</div>
   <h3>Web Hosting</h3>
   <p>Help understanding hosting and
   publishing websites online.</p>
  </div>

  <div class="card">
   <div class="emoji">🛠️</div>
   <h3>Website Maintenance</h3>
   <p>Website updates, improvements
   and technical support.</p>
  </div>

  <div class="card">
   <div class="emoji">🛒</div>
   <h3>Online Stores</h3>
   <p>Sample online store designs
   for businesses.</p>
  </div>

  <div class="card">
   <div class="emoji">📱</div>
   <h3>Mobile-Friendly Design</h3>
   <p>Websites designed to work
   on phones, tablets and computers.</p>
  </div>
 </div>
</section>

<section class="light" id="work">
 <div class="heading">
  <h2>Our Sample Projects</h2>
  <p>Example projects to demonstrate our design skills.</p>
 </div>

 <div class="grid">
  <div class="card">
   <h3>Restaurant Website</h3>
   <p>A sample menu and restaurant homepage.</p>
  </div>
  <div class="card">
   <h3>Education Website</h3>
   <p>A sample learning and study resources website.</p>
  </div>
  <div class="card">
   <h3>Business Website</h3>
   <p>A sample website for a local business.</p>
  </div>
 </div>
</section>

<section id="about">
 <div class="about">
  <div class="heading">
   <h2>About Our Company</h2>
  </div>
  <p>
   SmartHelp Web Solutions is a developing
   web services project focused on learning
   and creating useful digital experiences.
   Our goal is to make website technology
   easier to understand and access.
  </p>
 </div>
</section>

<section class="light">
 <div class="heading">
  <h2>How Our Process Works</h2>
  <p>A simple approach to website projects.</p>
 </div>

 <div class="steps">
  <div class="step">
   <b>01 — Understand</b>
   <p>Understand the customer's website requirements.</p>
  </div>
  <div class="step">
   <b>02 — Design</b>
   <p>Prepare a website design and sample.</p>
  </div>
  <div class="step">
   <b>03 — Develop</b>
   <p>Build and test the website.</p>
  </div>
  <div class="step">
   <b>04 — Publish</b>
   <p>Help publish the finished website online.</p>
  </div>
 </div>
</section>

<section class="contact" id="contact">
 <h2>Let's Build Something Useful</h2>
 <p>Interested in a website project?</p>
 <p>Contact: YOUR_EMAIL@example.com</p>
 <a class="btn"
 href="mailto:YOUR_EMAIL@example.com?subject=Website%20Enquiry">
 Send an Email
 </a>
</section>

<footer>
 <p>© 2026 SmartHelp Web Solutions</p>
 <p>Learn. Build. Improve.</p>
 <p>Sample portfolio website. Services subject to availability.</p>
</footer>

</body>
</html>

