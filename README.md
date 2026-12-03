# Ex.05 Complex Problem: Restaurant Website
## Date:03-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```

<!DOCTYPE html>
<html>
<head>
    <title>Foodie's Restaurant</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #fffaf2;
            color: #333;
        }

        header {
            background-color: #29140f;
            color: white;
            padding: 20px;
            text-align: center;
        }

        header h1 {
            font-size: 35px;
            color: #ffbd59;
        }

        nav {
            background-color: #51251b;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
            font-weight: bold;
        }

        .hero {
            background: linear-gradient(
                rgba(0,0,0,0.5),
                rgba(0,0,0,0.5)
            ), url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4");
            background-size: cover;
            background-position: center;
            height: 350px;
            color: white;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .hero h2 {
            font-size: 45px;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 20px;
        }

        .menu {
            padding: 40px 20px;
            text-align: center;
        }

        .menu h2, .services h2 {
            font-size: 30px;
            color: #8b351e;
            margin-bottom: 25px;
        }

        .food-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
        }

        .food {
            background: white;
            width: 250px;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 3px 12px #ccc;
        }

        .food img {
            width: 100%;
            height: 170px;
            object-fit: cover;
        }

        .food h3 {
            padding: 12px;
            color: #8b351e;
        }

        .food p {
            padding: 0 12px 15px;
        }

        .price {
            color: #d35400;
            font-weight: bold;
        }

        .services {
            background-color: #f5e6d3;
            padding: 40px;
            text-align: center;
        }

        .service-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 30px;
        }

        .service {
            background: white;
            padding: 25px;
            width: 220px;
            border-radius: 10px;
        }

        .contact {
            padding: 35px;
            text-align: center;
        }

        .contact h2 {
            color: #8b351e;
            margin-bottom: 15px;
        }

        footer {
            background-color: #29140f;
            color: white;
            text-align: center;
            padding: 18px;
        }
    </style>
</head>

<body>

<header>
    <h1>FOODIE'S RESTAURANT</h1>
    <p>Delicious Food, Wonderful Moments</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<section class="hero" id="home">
    <h2>Welcome to Foodie's</h2>
    <p>Enjoy Fresh, Tasty and Delicious Food</p>
</section>

<section class="menu" id="menu">
    <h2>Our Special Menu</h2>

    <div class="food-container">

        <div class="food">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38">
            <h3>Italian Pizza</h3>
            <p>Fresh and cheesy pizza.</p>
            <p class="price">₹249</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd">
            <h3>Classic Burger</h3>
            <p>Delicious vegetable burger.</p>
            <p class="price">₹149</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1555126634-323283e090fa">
            <h3>Noodles</h3>
            <p>Hot and spicy noodles.</p>
            <p class="price">₹179</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd">
            <h3>Fresh Salad</h3>
            <p>Healthy and fresh salad.</p>
            <p class="price">₹129</p>
        </div>

    </div>
</section>

<section class="services" id="services">
    <h2>Our Services</h2>

    <div class="service-container">
        <div class="service">
            <h3>🍽 Dine In</h3>
            <p>Enjoy food in a comfortable environment.</p>
        </div>

        <div class="service">
            <h3>🛵 Home Delivery</h3>
            <p>Get delicious food delivered to your home.</p>
        </div>

        <div class="service">
            <h3>🎉 Party Orders</h3>
            <p>Special food arrangements for celebrations.</p>
        </div>
    </div>
</section>

<section class="contact" id="contact">
    <h2>Contact Us</h2>
    <p>Address: Karaikudi, Tamil Nadu</p>
    <p>Phone: +91 98765 43210</p>
    <p>Email: foodies@example.com</p>
</section>

<footer>
    <p>© 2026 Foodie's Restaurant. All Rights Reserved.</p>
</footer>

</body>
</html>

```

## OUTPUT:
<img width="1901" height="1022" alt="image" src="https://github.com/user-attachments/assets/3735dff5-0b5e-493d-a1f3-78b4a0c9d83d" />
<img width="1897" height="917" alt="image" src="https://github.com/user-attachments/assets/4cd9ea3f-fbd6-4c09-aeb5-4cd63234ddaa" />

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
