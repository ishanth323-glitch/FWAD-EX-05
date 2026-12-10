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

OUTPUT:

<img width="651" height="907" alt="Screenshot 2026-12-10 105851" src="https://github.com/user-attachments/assets/fef86fa1-5f7a-4513-ad88-aee399cde932" />

RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
