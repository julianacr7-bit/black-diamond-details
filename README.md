<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Black Diamond Details | Ogden, Utah</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #050505;
    color: white;
    font-family: Arial, Helvetica, sans-serif;
}

nav {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(5,5,5,0.95);
    border-bottom: 1px solid #292929;
    padding: 15px 7%;
}

.navbar {
    max-width: 1200px;
    margin: auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo-mark {
    width: 45px;
    height: 45px;
    border: 1px solid #aaa;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: Georgia, serif;
    font-size: 20px;
}

.logo-text {
    font-family: Georgia, serif;
    letter-spacing: 3px;
    font-size: 15px;
}

.logo-text small {
    display: block;
    text-align: center;
    font-size: 9px;
    letter-spacing: 5px;
    color: #aaa;
}

.nav-links {
    display: flex;
    gap: 25px;
}

.nav-links a {
    color: #bbb;
    text-decoration: none;
    font-size: 13px;
}

.nav-links a:hover {
    color: white;
}

.hero {
    min-height: 85vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 100px 20px;
    background:
        radial-gradient(circle at center, #202020 0%, #080808 45%, #020202 100%);
}

.hero-content {
    max-width: 850px;
}

.hero-logo {
    width: 130px;
    height: 130px;
    border: 1px solid #aaa;
    border-radius: 50%;
    margin: 0 auto 30px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: Georgia, serif;
    font-size: 55px;
}

.hero h1 {
    font-family: Georgia, serif;
    font-size: clamp(45px, 8vw, 85px);
    letter-spacing: 5px;
    line-height: 1;
    margin-bottom: 20px;
}

.hero h1 span {
    color: #aaa;
}

.hero p {
    color: #aaa;
    max-width: 650px;
    margin: auto;
    line-height: 1.7;
    font-size: 16px;
}

.buttons {
    margin-top: 30px;
}

.btn {
    display: inline-block;
    padding: 15px 28px;
    margin: 5px;
    text-decoration: none;
    font-weight: bold;
    border: 1px solid white;
    color: black;
    background: white;
}

.btn.secondary {
    color: white;
    background: transparent;
    border-color: #555;
}

section {
    max-width: 1150px;
    margin: auto;
    padding: 90px 25px;
}

.section-label {
    color: #999;
    letter-spacing: 5px;
    font-size: 11px;
    text-align: center;
    margin-bottom: 12px;
}

.section-title {
    text-align: center;
    font-family: Georgia, serif;
    font-size: 38px;
    margin-bottom: 45px;
}

.services {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.card {
    background: linear-gradient(145deg, #151515, #080808);
    border: 1px solid #292929;
    border-radius: 10px;
    padding: 30px;
    min-height: 350px;
}

.card.featured {
    border-color: #777;
    box-shadow: 0 0 35px rgba(255,255,255,0.05);
}

.card h3 {
    font-family: Georgia, serif;
    font-size: 24px;
    margin-bottom: 10px;
}

.price {
    font-size: 42px;
    font-weight: bold;
    margin: 15px 0 25px;
}

.card ul {
    list-style: none;
    color: #aaa;
    line-height: 2;
}

.card li::before {
    content: "✓ ";
    color: white;
}

.note {
    color: #777;
    font-size: 11px;
    margin-top: 20px;
    font-style: italic;
}

.about {
    text-align: center;
    max-width: 750px;
    margin: auto;
}

.about p {
    color: #aaa;
    line-height: 1.9;
}

.contact-box {
    text-align: center;
    background: #0d0d0d;
    border: 1px solid #292929;
    padding: 45px 20px;
    border-radius: 10px;
}

.contact-box h3 {
    font-family: Georgia, serif;
    font-size: 30px;
    margin-bottom: 15px;
}

.contact-box p {
    color: #aaa;
    margin-bottom: 25px;
}

footer {
    border-top: 1px solid #222;
    text-align: center;
    padding: 35px;
    color: #666;
    font-size: 12px;
}

@media(max-width: 750px) {

    .nav-links {
        display: none;
    }

    .services {
        grid-template-columns: 1fr;
    }

    .hero h1 {
        font-size: 48px;
    }

    section {
        padding: 65px 18px;
    }
}
</style>
</head>

<body>

<!-- NAVIGATION -->
<nav>
    <div class="navbar">

        <div class="logo">

            <!-- PUT YOUR LOGO IMAGE HERE -->
            <div class="logo-mark">BD</div>

            <div class="logo-text">
                BLACK DIAMOND
                <small>DETAILS</small>
            </div>

        </div>

        <div class="nav-links">
            <a href="#services">Services</a>
            <a href="#about">About</a>
            <a href="#contact">Book</a>
        </div>

    </div>
</nav>


<!-- HERO -->
<header class="hero">

    <div class="hero-content">

        <div class="hero-logo">
            BD
        </div>

        <div class="section-label">
            OGDEN, UTAH • PREMIUM DETAILING
        </div>

        <h1>
            BLACK<br>
            <span>DIAMOND</span>
        </h1>

        <p>
            Professional car detailing in Ogden, Utah.
            Clean, sharp and detailed down to the smallest areas.
        </p>

        <div class="buttons">
            <a class="btn" href="sms:+14356679824">
                TEXT TO BOOK
            </a>

            <a class="btn secondary" href="#services">
                VIEW SERVICES
            </a>
        </div>

    </div>

</header>


<!-- SERVICES -->
<section id="services">

    <div class="section-label">
        OUR SERVICES
    </div>

    <h2 class="section-title">
        Choose Your Detail
    </h2>

    <div class="services">

        <!-- EXTERIOR -->
        <div class="card">

            <h3>Exterior Detail</h3>

            <div class="price">
                $20
            </div>

            <ul>
                <li>Pre-rinse</li>
                <li>Contact wash</li>
                <li>Tires cleaned</li>
                <li>Water spot removal (if needed)</li>
            </ul>

        </div>


        <!-- INTERIOR -->
        <div class="card">

            <h3>Interior Detail</h3>

            <div class="price">
                $25
            </div>

            <ul>
                <li>Vacuum</li>
                <li>Cup holders</li>
                <li>Doors & door cup holders</li>
                <li>Steering wheel</li>
                <li>Mirrors</li>
                <li>Trunk</li>
                <li>Seats</li>
            </ul>

            <div class="note">
                *Only leather seats can be fully cleaned.
            </div>

        </div>


        <!-- FULL DETAIL -->
        <div class="card featured">

            <h3>Full Detail</h3>

            <div class="price">
                $45
            </div>

            <ul>
                <li>Everything from Exterior Detail</li>
                <li>Everything from Interior Detail</li>
                <li>Complete inside & outside service</li>
            </ul>

        </div>

    </div>

</section>


<!-- ABOUT -->
<section id="about">

    <div class="section-label">
        BLACK DIAMOND DETAILS
    </div>

    <h2 class="section-title">
        Small Details. Big Difference.
    </h2>

    <div class="about">

        <p>
            Black Diamond Details provides affordable,
            professional-looking car detailing in Ogden, Utah.
            Our goal is simple: give your vehicle the clean,
            fresh appearance it deserves while paying attention
            to the little details.
        </p>

    </div>

</section>


<!-- CONTACT -->
<section id="contact">

    <div class="section-label">
        READY TO BOOK?
    </div>

    <h2 class="section-title">
        Get Your Car Looking Fresh.
    </h2>

    <div class="contact-box">

        <h3>
            Black Diamond Details
        </h3>

        <p>
            Serving Ogden, Utah
        </p>

        <p>
            <strong>(435) 667-9824</strong>
        </p>

        <a class="btn" href="sms:+14356679824">
            TEXT TO BOOK
        </a>

        <a class="btn secondary" href="tel:+14356679824">
            CALL NOW
        </a>

    </div>

</section>


<!-- FOOTER -->
<footer>

    © 2026 Black Diamond Details • Ogden, Utah

</footer>

</body>
</html>