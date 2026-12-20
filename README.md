# Ex.05 Complex Problem: Restaurant Website
## Date: 19.12.2026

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
    <title>OVERTIME</title>
</head>
<style>
body
{
   background-color: aliceblue;
}
.navbar
{
    background-color: palevioletred;
    text-align: center;
    padding: 15px;
}
.navbar a
{
    color: gainsboro;
    margin: 15px;
}
.heading
{
    background-color: pink;
    text-align: center;
    padding: 20px;
}
h1
{
    color: beige;
    font-size: 40px;
}
h2
{
    color: bisque;
}
p
{
    color: black;
}
.gallery
{
    text-align: center;
}
.food
{
    background-color: white;
    width: 300px;
    padding: 10px;
    margin: 15px;
    display: inline-block;
}
.food img
{
    width: 280px;
    height: 200px;
}
.footer
{
    background-color: beige;
    color: white;
    text-align: center;
    padding: 10px;
}
</style>
<body>
<div class="navbar">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="Admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
</div>
<div class="heading">
    <h1>OVERTIME</h1>
    <h2> An escape to the exaggerating world </h2>
    <p>cherishing taste | charming life </p>
</div>
<div class="gallery">
    <div class="food">
        <img src="images/restaurant1.jpg" alt="Food Image">
    </div>

    <div class="food">
        <img src="images/res2.jpg" alt="Food Image">    
    </div>
</div>
<div class="footer">
    <p>© Kanithra (26008403)</p>
</div>
</body>
</html>
Admin.html
<html>
<head>
    <title>OVERTIME Admin</title>
</head>
<style>
body
{
    background-color: aliceblue;
}
.navbar
{
    background-color: brown;
    text-align: center;
    padding: 15px;
}
.navbar a
{
    color: gainsboro;
    margin: 15px;
}
.heading
{
    background-color: bisque;
    text-align: center;
    padding: 10px;
}
h1
{
    color: brown;
    text-align: center;
}
.team
{
    text-align: center;
}
.person
{
    background-color: pink;
    width: 200px;
    padding: 10px;
    margin: 10px;
    display: inline-block;
}
.person img
{
    width: 150px;
    height: 150px;
}
h2
{
    color: palevioletred;
}
p
{
    color: black;
}
.footer
{
    background-color: plum;
    text-align: center;
    padding: 10px;
}
.footer p
{
    color: black;
}
</style>
<body>
<div class="navbar">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
</div>
<div class="heading">
    <h1>OUR TEAM</h1>
</div>
<div class="team">
    <div class="person">
        <img src="images/kani.jpeg">
        <h2>KANITHRA</h2>
        <p>CEO</p>
    </div>
    <div class="person">
        <img src="images/SangYan.jpg">
        <h2>Sang Yan </h2>
        <p>Marketing Manager</p>
    </div>
    <div class="person">
        <img src="images/Yifan.jpg">
        <h2>Wen Yifan </h2>
        <p>Manager</p>
    </div>
    <div class="person">
        <img src="images/jimin.jpg">
        <h2>Park Jimin</h2>
        <p>HR Manager</p>
    </div>
    <div class="person">
        <img src="images/daniel.jpg">
        <h2>Daniel </h2>
        <p>Executive Chef</p>
    </div>
</div>
<div class="footer">
    <p>© Kanithra (26008403)</p>
</div>
</body>
</html>
menu.html
<html>
<head>
    <title>OVERTIME Menu</title>
</head>
<style>
body
{
    background-color: aliceblue;
}
h1
{
    color: maroon;
    text-align: center;
}
.navbar
{
    background-color: pink;
    padding: 15px;
    text-align: center;
}
.navbar a
{
    color: lightcyan;
    margin: 15px;
}
.card
{
    background-color: lightcyan;
    width: 200px;
    margin: 15px;
    padding: 10px;
    text-align: center;
    display: inline-block;
}
.card img
{
    width: 180px;
    height: 150px;
}
h2
{
    color: maroon;
}
p
{
    color: black;
}
.footer
{
    background-color: brown;
    color: beige;
    text-align: center;
    padding: 10px;
}
</style>
<body>
<div class="navbar">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
</div>
<h1>OVERTIME FOOD MENU</h1>
<center>
<div class="card">
    <img src="images/pasta.jpg">
    <h2>Pasta</h2>
    <p>Rs. 200</p>
</div>
<div class="card">
    <img src="images/fries.jpg">
    <h2>Fries</h2>
    <p>Rs. 180</p>
</div>
<div class="card">
    <img src="images/mojito.jpg">
    <h2>Mojito</h2>
    <p>Rs. 280</p>
</div>
<div class="card">
    <img src="images/ramen.jpg">
    <h2>Ramen</h2>
    <p>Rs. 440</p>
</div>
<div class="card">
    <img src="images/brownie.jpg">
    <h2>Icecream</h2>
    <p>Rs. 110</p>
</div>
</center>
<div class="footer">
    <p>© Kanithra (26008403)</p>
</div>
</body>
</html>
contact.html
<html>
<head>
    <title>OVERTIME- Contact</title>
</head>
<style>
body
{
    background-color: aliceblue;
    font-family: Georgia;
}
h1
{
    color: maroon;
    text-align: center;
}
.navbar
{
    background-color:maroon;
    padding: 15px;
    text-align: center;
}
.navbar a
{
    color: beige;
    margin: 15px;
}
.contact
{
   text-align: center;
}
h2
{
    color: maroon;
}
p
{
    color: black;
}
.footer
{
    background-color: maroon;
    color: white;
    text-align: center;
    padding: 10px;
}
</style>
<body>
<div class="navbar">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
</div>
<h1>CONTACT US</h1>
<div class="contact">
    <h2>Visit us at:</h2>
    <p>
        OVERTIME Restaurant<br>
        shuangjiang road,<br>
        Tamil Nadu, India
    </p>
    <h2>Phone:</h2>
    <p>+916374554522</p>

    <h2>EMAIL ID:</h2>
    <p>overtime@gmail.com</p>
</div>
<div class="footer">
    <p>© Kanithra</p>
</div>
</body>
</html>
```
## OUTPUT:
Home 
![alt text](image.png)
Menu
![alt text](image-1.png)
Admin 
![alt text](image-2.png)
Contact
![alt text](image-3.png)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
