# Ex.05 Complex Problem: Restaurant Website
## Date:30/11/2026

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
res.html-menu
<html>
    <head>
        <title> RESTARUNT:MENU </title>
        <h1>MENU</h1>
        <link rel="stylesheet" href="design.css">
    </head>
    <body>
        <nav class="nav" >
            <a href="res.html" >MENU</a>
            <a href="res1.html" >HOME</a>
            <a href="res2.html" >ABOUT US</a>
            <a href="res3.html" >CONTACT US</a>
        </nav>
        <div class="food">
            <div class="item1">
                <a href="https://www.zomato.com/" id="img" target="_blank"><img src="image/biriyani.jpg" alt="food" width="100%" height="100%"></a>
                ITEM: Chicken biriyani
                PRICE:150
            </div>
            <div class="item1">
                <a href="https://www.zomato.com/" id="img" target="_blank"><img src="image/chicken.jpg"  alt="food" width="100%" height="100%"></a>
                CHICKEN PEPPER CURRY
                PRICE:210
            </div>
            <div class="item1">
                <a href="https://www.zomato.com/" id="img" target="_blank"><img src="image/fry.jpg" alt="food" width="100%" height="100%"></a>
                CHICKEN FRY
                PRICE:170
            </div>
            <div class="item1">
                <a href="https://www.zomato.com/" id="img" target="_blank"><img src="image/rice.jpg" alt="food" width="100%" height="100%"></a>
                CHICKEN FRIED RICE
                PRICE:150
            </div>
            <div class="item1">
                <a href="https://www.zomato.com/" id="img" target="_blank"><img src="image/biriyani.jpg" alt="food" width="100%" height="100%"></a>
                Chicken biriyani
                PRICE:150
            </div>
            <div class="item1">
                <a href="https://www.zomato.com/" id="img" target="_blank"><img src="image/fry.jpg" alt="food" width="100%" height="100%"></a>
                CHICKEN FRY
                PRICE:170
            </div>
            <div class="item1">
                <a href="https://www.zomato.com/" id="img" target="_blank"><img src="image/chicken.jpg"  alt="food" width="100%" height="100%"></a>
                CHICKEN PEPPER CURRY
                PRICE:210
            </div>
            <div class="item1">
                <a href="https://www.zomato.com/" id="img" target="_blank"><img src="image/fry.jpg" alt="food" width="100%" height="100%"></a>
                CHICKEN FRY
                PRICE:170
            </div>
        </div>
        <footer><p>&copy;JEEVITH(26018300)@MANCHESTER UNITED LIMITED</p></footer>
    </body>
</html>
design.css-menu
body{
    background-image: url('image/home.jpg');
    background-size:cover; 
    background-position:center;
}
.nav{
    display: flex;
    position:fixed;
    gap: 50px;
    top:0% ;
    background-color: red;
    width: 100%;
    left: 0%;
    justify-content: space-around;
}
.nav a{
    text-decoration: none;
    color:yellow
}
.nav a:hover{
    cursor:default;
    color: whitesmoke;
}
.food{
    display: flex;
    flex-direction:row;
    gap:10px;
    justify-content: space-around;
    
}
.item1{
    display: flex;
    border: 1px solid red ;
    box-shadow:tomato;
    background-color: rgba(197, 194, 194, 0.748);
    width:100px;
    flex-direction: column;
}
.item1:hover{
    transform: scaleX(1.4);
}
footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: fit-content;
    background-color: red;
    color: yellow;
    text-align: center;
}
#img{
    display: flex;
    width: 100%;
    height: 100%;
}
h1{
    display: flex;
    margin: 6%;
    color: yellow;
    text-align: center;
    justify-content: center;
    top: 10%;
}
res1.html-home
<html>
    <head>
        <title>RESTARUNT:HOME</title>
        <h1>HOME</h1>
        <link rel="stylesheet" href="design1.css">
    </head>
    <body>
        <nav class="top">
            <a href="res.html" >MENU</a>
            <a href="res1.html">HOME</a>
            <a href="res2.html">ABOUT US</a>
            <a href="res3.html">CONTACT US</a>
        </nav>
        <nav>
            <h1>LONDON IS RED</h1>
        </nav>
        <div class="box1">
            <div class="box2">
            <p>
                Founded in 1878, Manchester United Football Club stands as an enduring symbol of sporting excellence, resilience, and pride. With a benchmark-setting 68 major honours—including a record-tying 20 English league titles, 13 FA Cups, three European Cups, and England's first-ever Continental Treble in 1999—the club has defined eras of global football from its historic home at Old Trafford.
Built on the courage to rise from the 1958 Munich Air Disaster and a nearly 90-year unbroken tradition of featuring homegrown academy talent in every matchday squad, the pride of Manchester United lives in its unmatched heritage, Relentless pursuit of silverware, and commitment to honouring the badge
            </p>
        </div>
        <div class="box2">
            <p>
                The Theatre of Flavors ⚽🍔<br>
Welcome to the ultimate dining pitch for Red Devils fans! From legendary matchday feasts and "Fergie Time" happy hours to big-screen screenings of every Premier League and European clash, we serve up winning flavors with a side of Old Trafford glory. Pull up a seat, grab a pint, and cheer on United with fellow supporters. Glory, Glory, Man United! 🔴⚪⚫
            </p>
        </div>
        </div>
        <footer><p>&copy;JEEVITH(26018300)@MANCHESTER UNITED LIMITED</p></footer>
    </body>
</html>
design1.css-home
body{
    background-image: url(image/home.jpg);
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}
nav{
    display: flex;
    justify-content: center;
    color: yellow;
}
.box1 {
    display: flex;
    flex-direction: row;
    margin: 8%;
    gap: 500px ;

}
.box2:hover{
    transform:scaley(2);
    cursor:context-menu;
}
.box2{
    display: flex;
    width: 500px;
    color: yellow;
}
.top{
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    position: fixed;
    width: 100%;
    background-color: red;
    top:0%;
    left: 0%;
}
.top a{
    text-decoration: none;
     color: yellow;
}
.top a:hover{
    cursor:default;
    color: whitesmoke;
}
footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: red;
    color: yellow;
    text-align: center;
}
h1{
    display: flex;
    margin: 2%;
    color: yellow;
    text-align: center;
    justify-content: center;
    top: 10%;
}
res2.html-about us
<html>
    <head>
        <title>RESTARUNT:ABOUT US</title>
        <h1>ABOUT US</h1>
        <link rel="stylesheet" href="design2.css">

    </head>
    <body>
        <nav class="a">
            <a href="res.html" >MENU</a>
            <a href="res1.html" >HOME</a>
            <a href="res2.html" >ABOUT US</a>
            <a href="res3.html" >CONTACT US</a>
        </nav>
        <div class="about">
            <div class="b">
                
                <div id="b"><img src="image/about1.jpg" title="Sir Alex Ferguson (born December 31, 1941) is a legendary Scottish football manager and former player, widely regarded as the greatest manager in the history of the sport. After a successful playing career in Scotland and a trophy-laden managerial spell at Aberdeen—where he famously broke the Old Firm dominance and won the 1983 European Cup Winners' Cup—he took charge of Manchester United in 1986. During his historic 26-year tenure at Old Trafford, Ferguson transformed the club into a global powerhouse, winning an unprecedented 38 trophies, including 13 Premier League titles, five FA Cups, and two UEFA Champions League crowns, highlighted by the historic 1999 Treble. Knighted in 1999 for his services to the game, he retired in 2013 as the most decorated manager in football history.">
                    SIR ALEX FURGUSON<br>MANAGER
                </div> 
                <div id="b"> 
                    <img src="image/about2.jpg"  title="Cristiano Ronaldo (born February 5, 1985) is a Portuguese professional footballer widely considered one of the greatest players of all time. Rising to global stardom at Manchester United under Sir Alex Ferguson, he won his first Ballon d'Or and UEFA Champions League title in 2008 before making a then-world-record move to Real Madrid. Over his illustrious career—spanning clubs like Juventus, Al-Nassr, and the Portuguese national team—Ronaldo has shattered countless records, amassing five Ballon d'Or awards, five Champions League titles, and over 900 official career goals, making him the all-time leading scorer in men's international football and UEFA Champions League history.">
                    CRISTIANO RONALDO<br>COOK
                </div>
            </div>
            <div class="b">
                
                <div id="b"><img src="image/about3.jpg" title="David Beckham (born May 2, 1975) is an iconic English former footballer renowned for his elite passing, crossing ability, and bending free-kicks. A graduate of Manchester United's famed "Class of '92," he played a pivotal role in the club's dominance during the 1990s and early 2000s, winning six Premier League titles and the historic 1999 Treble. He went on to achieve domestic success with global giants Real Madrid, LA Galaxy, AC Milan, and Paris Saint-Germain, while also earning 115 caps for England, including six years as national captain. Beyond the pitch, Beckham transcended the sport as a global cultural icon and currently serves as the co-owner of Inter Miami CF." >
                    DAVID BECKKAM<br>SERVER
                </div> 
                <div id="b">
                <img src="image/about4.png" id="b" title="JEEVITH is a  Manchester United legend whose extraordinary 2008 campaign cemented his place among football's immortals. Operating at the peak of his powers at Old Trafford, he achieved the unthinkable by matching the staggering goal-scoring and playmaking statistics of both Lionel Messi and Cristiano Ronaldo. His unmatched brilliance on the pitch propelled him to the sport's highest individual and international honors, famously capturing both the prestigious Ballon d'Or and the FIFA World Cup. Revered by fans worldwide, JEEVITH remains an iconic symbol of footballing perfection and championship glory.">
                JEEVITH <br>CEO
            </div>
            <footer><p>&copy;JEEVITH(26018300)@MANCHESTER UNITED LIMITED</p></footer> 
    </body>
</html>
design2.css-about us
body{
    background-image: url(image/home.jpg);
    background-size: cover;
    background-position: center;
}
.i{
    display: flex;
    justify-content: center;
    height: fit-content;
}
.a{
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    position: fixed;
    width: 100%;
    background-color: red;
    top:0%;
    left: 0%;
}
.a a{
    text-decoration: none;
    color: yellow
}
.a a:hover{
    cursor:default;
    color: whitesmoke;
}
.about{
    display: flex;
    flex-direction: row;
    gap:73.8%;
}
.about div{
    display: flex;
    flex-direction: column;
    color: yellow;
    height: fit-content;
}
#a:hover{
    color: black;
}

#b:hover{
    color: black;
}
footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color: red;
    color: yellow;
    text-align: center;
    height: fit-content;
}
.b{
    display:flex;
    flex-direction: row ;
    width: 200px;
    height: 100px;
    gap: 20px;
}
#b{
    border: 1px solid black;
}
h1{
    display: flex;
    margin: 1%;
    color: yellow;
    text-align: center;
    justify-content: center;
    top: 10%;
}
res3.html-contact us
<html>
    <head>
        <title>RESTARUNT:CONTACT US</title>
        <h1>FOR CONTACT</h1>
        <link rel="stylesheet" href="design3.css">
    </head>
    <body>
        <nav class="a">
            <a href="res.html" >MENU</a>
            <a href="res1.html">HOME</a>
            <a href="res2.html">ABOUT US</a>
            <a href="res3.html">CONTACT US</a>
        </nav>
        <div class="t"><h1>ADDRESS:</h1><br>
            <div id="t">
                OLD TRAFFORD<br>
                MANCHESTER<br>
                LONDON<br>
                ENGLAND
            </div>
                <h1>EMAIL:</h1>
                <div id="t">
                    MANUNITED@CHAMPIONS.COM
                    123456789
                </div>
        </div>
    <footer><p>&copy;JEEVITH(26018300)@MANCHESTER UNITED LIMITED</p></footer>
    </body>
</html>
design3.css-about us
body{
    background-image: url(image/home.jpg);
    background-size: cover;
}
.a{
    display: flex;
    flex-direction: row;
    justify-content: space-around;
    position: fixed;
    width: 100%;
    background-color: red;
    top:0%;
    left: 0%;
}
.a a{
    text-decoration: none;
    color:yellow ;
}
.a a:hover{
    cursor: default;
    color: whitesmoke;
}
.t{
    display: flex;
    flex-direction: row;
    width:fit-content;
    color: yellow;
    gap: 2px ;
    margin-left: 25%;
}
footer {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    height: fit-content;
    background-color: red;
    color: yellow;
    text-align: center;
}
h1{
    display: flex;
    margin: 1%;
    color: yellow;
    text-align: center;
    justify-content: center;
    top: 10%;
}
#t{
    padding-left: 10px;
    padding-top: 40px;
}
``` 


## OUTPUT:
menu:
![alt text](<Screenshot (167).png>)
home:
![alt text](<Screenshot (168).png>)
about us:
!![alt text](<Screenshot (169).png>)
contact us:
![alt text](<Screenshot (173).png>)
web server:
![alt text](<Screenshot (171).png>)
## RESULT:
The program for designing restarunt website using HTML and CSS is completed successfully.
