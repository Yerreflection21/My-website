# My-website
<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Business</title>
  <style>
    body { margin: 0; font-family: Arial, sans-serif; }
    header { background: #0d6efd; color: white; padding: 1rem; display: flex; justify-content: space-between; align-items: center; }
    header h1 { margin: 0; font-size: 1.5rem; }
    nav a { color: white; margin-left: 1rem; text-decoration: none; }
    .hero { text-align: center; padding: 4rem 1rem; background: #f8f9fa; }
    .hero h2 { font-size: 2rem; margin-bottom: 1rem; }
    .hero button { padding: 0.75rem 1.5rem; background: #0d6efd; color: white; border: none; border-radius: 5px; cursor: pointer; }
    .section { padding: 3rem 1rem; max-width: 900px; margin: auto; }
    .services { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1rem; }
    .card { border: 1px solid #ddd; padding: 1.5rem; border-radius: 8px; background: white; }
    form { display: grid; gap: 1rem; max-width: 500px; margin: auto; }
    input, textarea { padding: 0.75rem; border: 1px solid #ccc; border-radius: 5px; width: 100%; }
    button[type="submit"] { background: #0d6efd; color: white; border: none; padding: 0.75rem; border-radius: 5px; cursor: pointer; }
    footer { background: #0d6efd; color: white; text-align: center; padding: 1rem; margin-top: 2rem; }
  </style>
</head>
<body>
  <header>
    <h1>My Business</h1>
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>  <section class="hero">
    <h2>Welcome to My Business</h2>
    <p>We help you achieve success online.</p>
    <button>Get Started</button>
  </section>  <section id="about" class="section">
    <h2>About Us</h2>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Proin non arcu vitae massa suscipit posuere.</p>
  </section>  <section id="services" class="section">
    <h2>Our Services</h2>
    <div class="services">
      <div class="card">
        <h3>Service 1</h3>
        <p>Short description of your service.</p>
      </div>
      <div class="card">
        <h3>Service 2</h3>
        <p>Short description of your service.</p>
      </div>
      <div class="card">
        <h3>Service 3</h3>
        <p>Short description of your service.</p>
      </div>
    </div>
  </section>  <section id="contact" class="section">
    <h2>Contact Us</h2>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea rows="5" placeholder="Your Message" required></textarea>
      <button type="submit">Send Message</button>
    </form>
  </section>  <footer>
    <p>&copy; 2025 My Business. All rights reserved.</p>
  </footer>
</body>
</html>
