# growtechac
Website for GrowTech AC with HTML and CSS.
index.html
style.css
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GrowTech AC - Cooling & Maintenance Experts</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>GrowTech AC</h1>
    <p>Air Conditioning • Maintenance • Installation</p>
  </header>

  <section id="about">
    <h2>About Us</h2>
    <p>GrowTech AC provides expert cooling and air conditioning services with a focus on efficiency and reliability.</p>
  </section>

  <section id="services">
    <h2>Our Services</h2>
    <ul>
      <li>AC Installation & Repair</li>
      <li>Annual Maintenance Contracts</li>
      <li>Energy Efficiency Upgrades</li>
    </ul>
  </section>

  <footer>
    <p>Contact us at: <a href="mailto:info@growtechac.com">info@growtechac.com</a></p>
    <p>&copy; 2025 GrowTech AC. All rights reserved.</p>
  </footer>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  margin: 0;
  color: #333;
  text-align: center;
}

header {
  background-color: #0078d4;
  color: white;
  padding: 30px 10px;
}

section {
  padding: 40px 20px;
  background: white;
  margin: 20px auto;
  max-width: 800px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

footer {
  background: #0078d4;
  color: white;
  padding: 10px;
  font-size: 14px;
}
