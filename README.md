Ex.05 Complex Problem: Restaurant Website

AIM:

To develop a static Restaurant website to display the food items and services provided by them.

DESIGN STEPS:

Step 1:
Requirement collection.

Step 2:
Creating the layout using HTML and CSS.

Step 3:
Updating the sample content.

Step 4:
Choose the appropriate style and color scheme.

Step 5:
Validate the layout in various browsers.

Step 6:
Validate the HTML code.

Step 7:
Publish the website in Localhost.

PROGRAM:

Index.html
```
{% extends 'restaurent/base.html' %}
{% load static %}
{% block bodyclass %}home{% endblock %}
{% block content %}
<section class="hero">
  <div class="blur" style="background-image:url('{% static 'restaurent/images/hero.jpg' %}');"></div>
  <div class="shot" style="background-image:url('{% static 'restaurent/images/hero.jpg' %}');"></div>
  <div class="hero-text">
    <h2>A Fine Dining<span>Experience</span>Like Never Before</h2>
    <p>Delicious food, cozy ambience and<br>unforgettable moments.</p>
    <a class="btn gold" href="{% url 'menu' %}">Explore Menu &rarr;</a>
  </div>
  <div class="dots"><b class="on"></b><b></b><b></b></div>
</section>

<section class="cards">
  <article class="card">
    <h3>
      <svg viewBox="0 0 40 40"><g fill="#14291c"><rect x="8" y="5" width="2" height="11"/><rect x="12" y="5" width="2" height="11"/><rect x="16" y="5" width="2" height="11"/><path d="M8 15h10v3c0 3-2.5 4-5 4s-5-1-5-4z"/><rect x="12" y="21" width="2" height="14"/><ellipse cx="28" cy="13" rx="4.5" ry="7"/><rect x="27" y="19" width="2" height="16"/></g></svg>
      <span>Our Menu</span>
    </h3>
    <img class="photo" src="{% static 'restaurent/images/menu.jpg' %}" alt="Indian dishes">
    <p>From traditional favourites to modern delights, our menu has something for everyone.</p>
    <a class="btn dark" href="{% url 'menu' %}">View Menu &rarr;</a>
  </article>

  <article class="card">
    <h3>
      <svg viewBox="0 0 40 40"><rect x="6" y="9" width="28" height="26" rx="3" fill="none" stroke="#14291c" stroke-width="2.4"/><rect x="6" y="9" width="28" height="7" fill="#14291c"/><rect x="12" y="5" width="3" height="8" rx="1.5" fill="#14291c"/><rect x="25" y="5" width="3" height="8" rx="1.5" fill="#14291c"/><g fill="#14291c"><rect x="11" y="21" width="4" height="3"/><rect x="18" y="21" width="4" height="3"/><rect x="25" y="21" width="4" height="3"/><rect x="11" y="27" width="4" height="3"/><rect x="18" y="27" width="4" height="3"/><rect x="25" y="27" width="4" height="3"/></g></svg>
      <span>Book a Table</span>
    </h3>
    <img class="photo" src="{% static 'restaurent/images/table.jpg' %}" alt="Table setting">
    <p>Reserve your table for a memorable dining experience with family &amp; friends.</p>
    <a class="btn dark" href="{% url 'contact' %}">Reserve Now &rarr;</a>
  </article>

  <article class="card">
    <h3>
      <svg viewBox="0 0 40 40"><circle cx="20" cy="20" r="15" fill="none" stroke="#14291c" stroke-width="2.4"/><path d="M20 10v10l7 4" fill="none" stroke="#14291c" stroke-width="2.4" stroke-linecap="round"/></svg>
      <span>Opening Hours</span>
    </h3>
    <img class="photo" src="{% static 'restaurent/images/open.jpg' %}" alt="Open sign">
    <p>Mon &ndash; Sun : 11:00 AM &ndash; 11:00 PM<br>Dine In &nbsp;|&nbsp; Takeaway &nbsp;|&nbsp; Delivery</p>
    <a class="btn dark" href="{% url 'contact' %}">Contact Us &rarr;</a>
  </article>
</section>
{% endblock %}
```
Administration.html
```
{% extends 'restaurent/base.html' %}
{% block title %}Administration · Olive &amp; Ember{% endblock %}
{% block content %}
<section class="page">
  <h2>Our Team</h2>
  <div class="cards">
    {% for p in people %}
    <article class="card">
      <div class="emoji">👤</div>
      <h3>{{ p.0 }}</h3>
      <p>{{ p.1 }}</p>
      {% if p.2 %}<p>{{ p.2 }}</p>{% endif %}
    </article>
    {% endfor %}
  </div>
</section>
{% endblock %}
```
Base.html
```
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{% block title %}The Grand Spoon{% endblock %}</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,700;1,500&family=Playfair+Display:wght@500;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="{% static 'restaurent/style.css' %}">
</head>
<body class="{% block bodyclass %}{% endblock %}">

<header class="brand">
  <div class="brand-main">
    <img class="logo" src="{% static 'restaurent/images/logo.png' %}" alt="">
    <div>
      <h1>The Grand Spoon</h1>
      <div class="sub"><i></i><span>R E S T A U R A N T</span><i></i></div>
    </div>
  </div>
  <p class="tag">Good Food &nbsp;&bull;&nbsp; Great Mood</p>
</header>

<nav class="nav">
  <a href="{% url 'index' %}" class="active">Home</a>
  <a href="{% url 'menu' %}">Menu</a>
  <a href="{% url 'contact' %}">Reservations</a>
  <a href="{% url 'administration' %}">About Us</a>
  <a href="{% url 'contact' %}">Contact Us</a>
</nav>

<main class="wrap">
  {% block content %}{% endblock %}
</main>

<footer class="foot">
  <div class="foot-row">
    <div class="foot-brand">
      <img class="logo-sm" src="{% static 'restaurent/images/logo-white.png' %}" alt="">
      <div><strong>The Grand Spoon</strong><small>R E S T A U R A N T</small></div>
    </div>
    <div class="social">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="11" fill="none" stroke="#fff" stroke-width="1.4"/><rect x="7" y="7" width="10" height="10" rx="3" fill="none" stroke="#fff" stroke-width="1.4"/><circle cx="12" cy="12" r="2.4" fill="none" stroke="#fff" stroke-width="1.4"/></svg>
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="11" fill="none" stroke="#fff" stroke-width="1.4"/><path d="M13 19v-6h2l.4-2.4H13V9.3c0-.7.3-1.2 1.3-1.2h1.2V6c-.3 0-1-.1-1.8-.1-1.8 0-3 1.1-3 3v1.7H8.6V13h2.1v6z" fill="#fff"/></svg>
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="11" fill="none" stroke="#fff" stroke-width="1.4"/><rect x="6.5" y="8.5" width="11" height="7" rx="2" fill="#fff"/><path d="M11 10.3v3.4l3-1.7z" fill="#14291c"/></svg>
    </div>
    <nav class="legal"><a href="#">Privacy Policy</a><a href="#">Terms &amp; Conditions</a><a href="#">Contact</a></nav>
  </div>
  <p class="copy">&copy; 2026 The Grand Spoon. All rights reserved.</p>
</footer>
</body>
</html>
```
Contact.html
```
{% extends 'restaurent/base.html' %}
{% block title %}Contact · Olive &amp; Ember{% endblock %}
{% block content %}
<section class="page">
  <h2>Contact Us</h2>
  <form class="form">
    <input type="text" placeholder="Your name" required>
    <input type="email" placeholder="Email" required>
    <input type="date" required>
    <textarea rows="4" placeholder="Message"></textarea>
    <button type="submit">Reserve</button>
  </form>
</section>
{% endblock %}
```
Menu.html
```
{% extends 'restaurent/base.html' %}
{% block title %}Menu · Olive &amp; Ember{% endblock %}
{% block content %}
<section class="page">
  <h2>Our Menu</h2>
  <div class="cards">
    <article class="card"><div class="emoji">🍝</div><h3>Smoked Paprika Rigatoni</h3><p>Fire-roasted pepper cream, parmesan, basil oil.</p><p class="price">$14</p></article>
    <article class="card"><div class="emoji">🍢</div><h3>Charred Halloumi Skewers</h3><p>Zucchini, cherry tomato, mint yogurt.</p><p class="price">$12</p></article>
    <article class="card"><div class="emoji">🥣</div><h3>Harissa Chickpea Bowl</h3><p>Crispy chickpeas, saffron rice, pickled onion.</p><p class="price">$11</p></article>
    <article class="card"><div class="emoji">🥧</div><h3>Pistachio Honey Tart</h3><p>Flaky pastry, whipped ricotta, warm honey.</p><p class="price">$8</p></article>
  </div>
</section>
{% endblock %}
```

OUTPUT:

<img width="651" height="907" alt="Screenshot 2026-12-10 105851" src="https://github.com/user-attachments/assets/fef86fa1-5f7a-4513-ad88-aee399cde932" />

RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
