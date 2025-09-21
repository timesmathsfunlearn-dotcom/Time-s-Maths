!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Time's Math's Academy</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
* { box-sizing: border-box; margin:0; padding:0; font-family:'Roboto', sans-serif;}
body { background: #f0f4f8; color: #333;}
header { background: linear-gradient(90deg, #4facfe, #00f2fe); color:white; padding:20px 0; text-align:center;}
header h1 { font-size:2.5rem;}
header p { font-size:1.2rem; margin-top:5px;}
nav { display:flex; justify-content:center; gap:20px; background:#fff; padding:15px 0; box-shadow:0 2px 5px rgba(0,0,0,0.1);}
nav a { text-decoration:none; color:#4facfe; font-weight:500; transition:0.3s;}
nav a:hover { color:#00f2fe;}
section { padding:60px 20px; max-width:1200px; margin:auto;}
.about, .courses, .testimonials, .contact, .resources, .fees, .location, .newsletter, .blog { background:#fff; margin-bottom:30px; border-radius:15px; padding:40px 30px; box-shadow:0 4px 10px rgba(0,0,0,0.05);}
h2 { text-align:center; margin-bottom:30px; color:#4facfe;}
.courses .course-list, .testimonials .testimonial-list, .resources .resource-list, .fees .course-list { display:flex; flex-wrap:wrap; gap:20px; justify-content:center;}
.course-item, .testimonial, .resource-item, .fee-item { background:#e6f0ff; padding:20px; border-radius:10px; width:250px; text-align:center; transition:0.3s;}
.course-item:hover, .resource-item:hover { transform: translateY(-5px); box-shadow:0 5px 15px rgba(0,0,0,0.1);}
.testimonial { background:#fdf0ff; font-style:italic; width:300px;}
.contact form, .newsletter form { display:flex; flex-direction:column; gap:15px;}
.contact input, .contact textarea, .newsletter input { padding:10px; border-radius:8px; border:1px solid #ccc; width:100%;}
.contact button, .newsletter button { background:#4facfe; color:white; padding:12px; border:none; border-radius:8px; cursor:pointer; font-size:1rem; transition:0.3s;}
.contact button:hover, .newsletter button:hover { background:#00f2fe;}
.resources a { display:block; margin-top:10px; color:#00f2fe; text-decoration:none; font-weight:500;}
.resources a:hover { text-decoration:underline;}
.map-container { text-align:center; margin-top:20px;}
footer { text-align:center; padding:20px; background:#333; color:white;}
.whatsapp-button { position:fixed; bottom:20px; right:20px; background:#25D366; color:white; padding:15px 20px; border-radius:50px; text-decoration:none; font-weight:bold; box-shadow:0 4px 10px rgba(0,0,0,0.2);}
@media(max-width:768px){ .courses .course-list, .testimonials .testimonial-list, .resources .resource-list, .fees .course-list { flex-direction:column; align-items:center; } }
</style>
</head>
<body>

<header>
<h1>Time's Math's Academy</h1>
<p>Jaha ho har sawal ka hal, waha ho Time's Math's Academy ka pal</p>
</header>

<nav>
<a href="#about">About</a>
<a href="#courses">Courses</a>
<a href="#resources">Resources</a>
<a href="#fees">Fees</a>
<a href="#testimonials">Testimonials</a>
<a href="#location">Location</a>
<a href="#newsletter">Newsletter</a>
<a href="#contact">Contact</a>
<a href="#blog">Blog</a>
</nav>

<section id="about" class="about">
<h2>About Us</h2>
<p style="text-align:center; font-size:1.1rem;">
Time's Math's Academy helps students of Class 6 to 12 excel in Maths and Physics with modern teaching methods. We offer online classes, notes, PDFs, demo videos, and more for effective learning. <br><br>
Location: Besides of Jeet Computer Shop No.2, Padainiya, Sidhi (M.P.)
</p>
</section>

<section id="courses" class="courses">
<h2>Our Courses</h2>
<div class="course-list">
<div class="course-item"><h3>Class 6 Maths</h3><p>Basics to Advanced Concepts</p></div>
<div class="course-item"><h3>Class 7 Maths</h3><p>Concepts with Tricks & Practice</p></div>
<div class="course-item"><h3>Class 8 Maths</h3><p>Problem Solving Techniques</p></div>
<div class="course-item"><h3>Class 9 Maths & Physics</h3><p>Detailed Syllabus & Notes</p></div>
<div class="course-item"><h3>Class 10 Maths & Physics</h3><p>Exam Oriented Preparation</p></div>
<div class="course-item"><h3>Class 11-12 Maths & Physics</h3><p>Advanced & Competitive Exams</p></div>
</div>
</section>

<section id="resources" class="resources">
<h2>Resources & Demo Videos</h2>
<div class="resource-list">
<div class="resource-item">
<h3>PDF Notes</h3>
<a href="pdfs/sample-maths-notes.pdf" download>Download Maths Notes PDF</a>
</div>
<div class="resource-item">
<h3>Demo Video - Class 6 Maths</h3>
<video width="100%" controls>
<source src="videos/demo-class6-maths.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>
</div>
<div class="resource-item">
<h3>Demo Video - Class 9 Physics</h3>
<video width="100%" controls>
<source src="videos/demo-class9-physics.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>
</div>
<div class="resource-item">
<h3>Practice Sheets</h3>
<a href="pdfs/practice-sheets.pdf" download>Download Practice Sheets PDF</a>
</div>
</div>
</section>

<section id="fees" class="fees">
<h2>Fee Structure</h2>
<div class="course-list">
<div class="fee-item"><h3>Class 6-8</h3><p>₹1500 / month</p></div>
<div class="fee-item"><h3>Class 9-10</h3><p>₹2000 / month</p></div>
<div class="fee-item"><h3>Class 11-12</h3><p>₹2500 / month</p></div>
<div class="fee-item"><h3>Online Classes</h3><p>₹1200 / month</p></div>
</div>
</section>

<section id="testimonials" class="testimonials">
<h2>Testimonials</h2>
<div class="testimonial-list">
<div class="testimonial">
"Time's Math's Academy ne meri Maths ki understanding ko next level tak le gaya!" - Rohan, Class 10
</div>
<div class="testimonial">
"Physics aur Maths dono me confidence aaya aur exams me marks bhi improve hue." - Priya, Class 12
</div>
</div>
</section>

<section id="location" class="location">
<h2>Our Location</h2>
<div class="map-container">
<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3652.0000000000005!2d82.89000000000001!3d24.600000000000005!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3981d1234567890%3A0x1234567890abcdef!2sPadainiya%2C%20Sidhi%2C%20Madhya%20Pradesh!5e0!3m2!1sen!2sin!4v1695290000000!5m2!1sen!2sin" width="100%" height="400" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
</div>
</section>

<section id="newsletter" class="newsletter">
<h2>Subscribe to Our Newsletter</h2>
<form>
<input type="email" placeholder="Your Email" required>
<button type="submit">Subscribe</button>
</form>
</section>

<section id="contact" class="contact">
<h2>Contact Us</h2>
<form>
<input type="text" placeholder="Your Name" required>
<input type="email" placeholder="Your Email" required>
<input type="text" placeholder="Subject" required>
<textarea rows="5" placeholder="Your Message" required></textarea>
<button type="submit">Send Message</button>
</form>
</section>

<section id="blog" class="blog">
<h2>Blog</h2>
<p style="text-align:center;">Latest tips, tricks, and study materials will be available here soon!</p>
</section>

<a href="https://wa.me/919876543210" class="whatsapp-button" target="_blank">Chat on WhatsApp</a>

<footer>
&copy; 2025 Time's Math's Academy | All Rights Reserved
</footer>

</body>
</html>

