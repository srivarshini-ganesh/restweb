# Ex.05 Complex Problem: Restaurant Website
## Date:02-12-2026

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
home.html

<html>
    <head>
        <title>The Food Canvas</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div class="header">
            <div class="child1">
                <a href="home.html">Home</a>
            </div>
            <div class="child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="child4">
                <a href="contact.html">Contact Us</a>
            </div>
        </div>

        <div class="welcome">
            <h1>THE FOOD CANVAS</h1>
            <h3>Every Bite Tells a Story.</h3>
            <p>Welcome to The Food Canvas!</p>
            <p>Where delicious food meets happiness.</p>
            
        </div>

        <div class="footer">
             &copy; Srivarshini Ganesh (26011601)
        </div>
    </body>
</html>

menu.html

<html>
    <head>
        <title>Our Menu</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div class="header">
            <div class="child1">
                <a href="home.html">Home</a>
            </div>
            <div class="child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="child4">
                <a href="contact.html">Contact Us</a>
            </div>
        </div>

        <h1 class="heading">OUR MENU</h1>

        <div class="parent-card">
            <div class="card">
                <img src="burger.jpg" height="150" width="150" alt="">
                <h3>Burgers</h3>
                <div class="child31">Classic Veg Burger - Rs.120</div>
                <div class="child31">Cheese Burger - Rs.150</div>
            </div>

            <div class="card">
                <img src="pizza.jpg" height="150" width="150" alt="">
                <h3>Pizza</h3>
                <div class="child31">Margherita - Rs.180</div>
                <div class="child31">Farmhouse - Rs.230</div>
            </div>

            <div class="card">
                <img src="pasta.jpg" height="150" width="150" alt="">
                <h3>Pasta</h3>
                <div class="child31">White Sauce Pasta - Rs.160</div>
                <div class="child31">Red Sauce Pasta - Rs.150</div>
            </div>

            <div class="card">
                <img src="sandwich.jpg" height="150" width="150" alt="">
                <h3>Sandwiches</h3>
                <div class="child31">Grilled Cheese - Rs.100</div>
                <div class="child31">Club Sandwich - Rs.140</div>
            </div>

            <div class="card">
                <img src="dessert.jpg" height="150" width="150" alt="">
                <h3>Desserts</h3>
                <div class="child31">Chocolate Brownie - Rs.90</div>
                <div class="child31">Chocolate Waffles - Rs.130</div>
            </div>

            <div class="card">
                <img src="beverage.jpg" height="150" width="150" alt="">
                <h3>Beverages</h3>
                <div class="child31">Cold Coffee - Rs.100</div>
                <div class="child31">Chocolate Milkshake - Rs.120</div>
            </div>
        </div>

        <div class="footer">
            &copy; Srivarshini Ganesh (26011601)
        </div>
    </body>
</html>

admin.html

<html>
    <head>
        <title>Administration</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div class="header">
            <div class="child1">
                <a href="home.html">Home</a>
            </div>
            <div class="child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="child4">
                <a href="contact.html">Contact Us</a>
            </div>
        </div>

        <h1 class="heading">OUR ADMINISTRATION TEAM</h1>

        <div class="parent-card">
            <div class="admin-card">
                <img src="Ceo.jpeg" height="120" width="120" alt="">
                <h3>Srivarshini Ganesh</h3>
                <p>CEO</p>
            </div>

            <div class="admin-card">
                <img src="dhoni.jpg" height="120" width="120" alt="">
                <h3>Dhoni</h3>
                <p>Marketing Manager</p>
            </div>

            <div class="admin-card">
                <img src="vijay.jpg" height="120" width="120" alt="">
                <h3>Vijay</h3>
                <p>Operations Manager</p>
            </div>

            <div class="admin-card">
                <img src="surya.jpg" height="120" width="120" alt="">
                <h3>Surya</h3>
                <p>HR Manager</p>
            </div>

            <div class="admin-card">
                <img src="venkatesh.jpeg" height="120" width="120" alt="">
                <h3>Venkatesh Bhat</h3>
                <p>Head Chef</p>
            </div>

            <div class="admin-card">
                <img src="samantha.jpeg" height="120" width="120" alt="">
                <h3>Samantha</h3>
                <p>Customer Relations Manager</p>
            </div>
        </div>

        <div class="footer">
            &copy; Srivarshini Ganesh (26011601)
        </div>
    </body>
</html>

contact.html

<html>
    <head>
        <title>Contact Us</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div class="header">
            <div class="child1">
                <a href="home.html">Home</a>
            </div>
            <div class="child2">
                <a href="menu.html">Menu</a>
            </div>
            <div class="child3">
                <a href="admin.html">Administration</a>
            </div>
            <div class="child4">
                <a href="contact.html">Contact Us</a>
            </div>
        </div>

        <h1 class="heading">CONTACT US</h1>

        <div class="contact">
            <h2>THE FOOD CANVAS</h2>
            <h3>Every Bite Tells a Story.</h3>

            <p>Address: 24, Lavender Street, Anna Nagar, Chennai, Tamil Nadu - 600040</p>

            <p>Phone: +91 98765 43210</p>

            <p>Email: thefoodcanvas@gmail.com</p>

            <p>Opening Hours: 10:00 AM - 10:00 PM</p>
        </div>

        <div class="footer">
            &copy; Srivarshini Ganesh (26011601)
        </div>
    </body>
</html>

```


## OUTPUT:
![alt text](<Screenshot 2026-12-02 122436.png>)
![alt text](<Screenshot 2026-12-02 122451.png>)
![alt text](<Screenshot 2026-12-02 122502.png>)
![alt text](<Screenshot 2026-12-02 122515.png>)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
