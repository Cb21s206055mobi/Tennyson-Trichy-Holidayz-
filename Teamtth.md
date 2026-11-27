<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tennyson Trichy Holidayz | Your Travel Partner</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, sans-serif;
        }

        body {
            line-height: 1.6;
            color: #333;
        }

        /* Navbar */
        nav {
            background: #1a5276;
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }

        .logo {
            color: #fff;
            font-size: 1.5rem;
            font-weight: bold;
        }

        .logo span {
            color: #f39c12;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 25px;
        }

        nav ul li a {
            color: #fff;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: #f39c12;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
                        url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1600') center/cover;
            height: 90vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: #fff;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px 5px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 30px;
        }

        .btn {
            background: #f39c12;
            color: #fff;
            padding: 14px 35px;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            cursor: pointer;
            text-decoration: none;
            transition: background 0.3s, transform 0.2s;
            display: inline-block;
        }

        .btn:hover {
            background: #e67e22;
            transform: translateY(-3px);
        }

        /* Section Common */
        section {
            padding: 70px 5%;
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            margin-bottom: 40px;
            color: #1a5276;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: #f39c12;
            margin: 10px auto 0;
            border-radius: 2px;
        }

        /* About */
        .about {
            background: #f8f9fa;
            text-align: center;
        }

        .about p {
            max-width: 800px;
            margin: 0 auto;
            font-size: 1.1rem;
            color: #555;
        }

        /* Services */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: #fff;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: transform 0.3s;
            border-top: 4px solid #f39c12;
        }

        .service-card:hover {
            transform: translateY(-10px);
        }

        .service-card .icon {
            font-size: 3rem;
            margin-bottom: 15px;
        }

        .service-card h3 {
            color: #1a5276;
            margin-bottom: 10px;
        }

        /* Packages */
        .packages {
            background: #f8f9fa;
        }

        .package-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .package-card {
            background: #fff;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .package-card:hover {
            transform: translateY(-8px);
        }

        .package-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .package-info {
            padding: 20px;
        }

        .package-info h3 {
            color: #1a5276;
            margin-bottom: 10px;
        }

        .package-info .price {
            color: #f39c12;
            font-size: 1.3rem;
            font-weight: bold;
            margin: 10px 0;
        }

        /* Contact */
        .contact {
            text-align: center;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            max-width: 900px;
            margin: 0 auto;
        }

        .contact-item {
            padding: 25px;
            background: #fff;
            border-radius: 12px;
            box-shadow: 0 3px 15px rgba(0,0,0,0.08);
        }

        .contact-item .icon {
            font-size: 2rem;
            margin-bottom: 10px;
        }

        .contact-item h4 {
            color: #1a5276;
            margin-bottom: 8px;
        }

        /* Footer */
        footer {
            background: #1a5276;
            color: #fff;
            text-align: center;
            padding: 25px;
        }

        footer .socials {
            margin-bottom: 10px;
        }

        footer .socials a {
            color: #fff;
            font-size: 1.5rem;
            margin: 0 10px;
            text-decoration: none;
            transition: color 0.3s;
        }

        footer .socials a:hover {
            color: #f39c12;
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav ul {
                display: none;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .hero p {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav>
        <div class="logo">Tennyson <span>Trichy Holidayz</span></div>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#packages">Packages</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero -->
    <section class="hero" id="home">
        <h1>Explore the World with Tennyson Trichy Holidayz</h1>
        <p>Your Dream Vacation Starts Here ✈️</p>
        <a href="#packages" class="btn">View Packages</a>
    </section>

    <!-- About -->
    <section class="about" id="about">
        <h2 class="section-title">About Us</h2>
        <p>
            Tennyson Trichy Holidayz is your trusted travel partner based in Trichy, Tamil Nadu.
            We specialize in crafting unforgettable holiday experiences — from domestic tours
            across India to international getaways. With years of experience, our team ensures
            your journey is smooth, affordable, and memorable.
        </p>
    </section>

    <!-- Services -->
    <section id="services">
        <h2 class="section-title">Our Services</h2>
        <div class="services-grid">
            <div class="service-card">
                <div class="icon">🏖️</div>
                <h3>Domestic Tours</h3>
                <p>Explore beautiful destinations across India with our curated packages.</p>
            </div>
            <div class="service-card">
                <div class="icon">✈️</div>
                <h3>International Tours</h3>
                <p>Visit exotic locations worldwide with complete visa & travel assistance.</p>
            </div>
            <div class="service-card">
                <div class="icon">🏨</div>
                <h3>Hotel Booking</h3>
                <p>Comfortable stays at the best prices, handpicked for you.</p>
            </div>
            <div class="service-card">
                <div class="icon">🚌</div>
                <h3>Transportation</h3>
                <p>Reliable cab, bus & flight bookings for a hassle-free trip.</p>
            </div>
        </div>
    </section>

    <!-- Packages -->
    <section class="packages" id="packages">
        <h2 class="section-title">Popular Packages</h2>
        <div class="package-grid">
            <div class="package-card">
                <img src="https://images.unsplash.com/photo-1602216056096-3b40cc0c9944?w=600" alt="Kerala">
                <div class="package-info">
                    <h3>Kerala Backwaters</h3>
                    <p>3 Nights / 4 Days - Munnar, Alleppey, Kochi</p>
                    <div class="price">₹12,999 / person</div>
                    <a href="#contact" class="btn">Book Now</a>
                </div>
            </div>
            <div class="package-card">
                <img src="https://images.unsplash.com/photo-1593693397690-362cb9666fc2?w=600" alt="Ooty">
                <div class="package-info">
                    <h3>Ooty & Kodaikanal</h3>
                    <p>4 Nights / 5 Days - Hill Station Delight</p>
                    <div class="price">₹9,999 / person</div>
                    <a href="#contact" class="btn">Book Now</a>
                </div>
            </div>
            <div class="package-card">
                <img src="https://images.unsplash.com/photo-1524492412937-b28074a5d7da?w=600" alt="Goa">
                <div class="package-info">
                    <h3>Goa Beach Escape</h3>
                    <p>3 Nights / 4 Days - Sun, Sand & Fun</p>
                    <div class="price">₹14,999 / person</div>
                    <a href="#contact" class="btn">Book Now</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section class="contact" id="contact">
        <h2 class="section-title">Contact Us</h2>
        <div class="contact-grid">
            <div class="contact-item">
                <div class="icon">📍</div>
                <h4>Address</h4>
                <p>Trichy, Tamil Nadu, India</p>
            </div>
            <div class="contact-item">
                <div class="icon">📞</div>
                <h4>Phone</h4>
                <p>+91 XXXXX XXXXX</p>
            </div>
            <div class="contact-item">
                <div class="icon">✉️</div>
                <h4>Email</h4>
                <p>info@tennysontrichyholidayz.com</p>
            </div>
            <div class="contact-item">
                <div class="icon">💬</div>
                <h4>WhatsApp</h4>
                <p>+91 XXXXX XXXXX</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="socials">
            <a href="#">📘</a>
            <a href="#">📸</a>
            <a href="#">🐦</a>
            <a href="#">▶️</a>
        </div>
        <p>&copy; 2025 Tennyson Trichy Holidayz. All Rights Reserved.</p>
    </footer>

</body>
</html>
