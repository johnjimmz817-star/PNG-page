<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PNG Page | Papua New Guinea Marketplace</title>
    <style>
        /* Modern Base Styles */
        :root {
            --primary: #D32F2F; /* Warm Red */
            --secondary: #FFB300; /* Gold */
            --dark: #1A1A1A;
            --light: #F8F9FA;
            --gray: #666666;
            --border: #E0E0E0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--light);
            color: var(--dark);
            line-height: 1.6;
        }

        /* Top Header & Navigation */
        header {
            background-color: #ffffff;
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .top-bar {
            background-color: var(--dark);
            color: #ffffff;
            padding: 6px 5%;
            font-size: 0.85rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .currency-selector select {
            background: transparent;
            color: white;
            border: 1px solid #444;
            padding: 2px 5px;
            border-radius: 4px;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 5%;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--primary);
            text-decoration: none;
        }

        .logo span {
            color: var(--dark);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 20px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 600;
            transition: color 0.2s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .cta-btn {
            background-color: var(--primary);
            color: white;
            padding: 10px 20px;
            border-radius: 6px;
            text-decoration: none;
            font-weight: 600;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1544644181-1484b3fdfc62?auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 100px 20px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 600px;
            margin: 0 auto 25px auto;
        }

        .search-box {
            display: flex;
            justify-content: center;
            max-width: 550px;
            margin: 0 auto;
        }

        .search-box input {
            width: 70%;
            padding: 12px 15px;
            border: none;
            border-radius: 6px 0 0 6px;
            font-size: 1rem;
        }

        .search-box button {
            width: 30%;
            background-color: var(--secondary);
            color: var(--dark);
            border: none;
            border-radius: 0 6px 6px 0;
            font-weight: 700;
            cursor: pointer;
        }

        /* Category Grid */
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 50px auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 30px;
        }

        .section-title h2 {
            font-size: 2rem;
            color: var(--dark);
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .card {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            border: 1px solid var(--border);
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            transition: transform 0.2s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card-img {
            height: 180px;
            background-color: #ddd;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--gray);
            font-weight: bold;
        }

        .card-body {
            padding: 15px;
        }

        .card-tag {
            font-size: 0.75rem;
            color: var(--primary);
            text-transform: uppercase;
            font-weight: bold;
        }

        .card-title {
            font-size: 1.1rem;
            margin: 5px 0;
        }

        .card-price {
            font-weight: bold;
            color: var(--dark);
            margin-top: 10px;
        }

        /* Vendor Banner */
        .vendor-banner {
            background-color: var(--dark);
            color: white;
            padding: 40px;
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 50px;
        }

        /* Footer */
        footer {
            background-color: #111;
            color: #aaa;
            padding: 40px 5% 20px 5%;
            margin-top: 60px;
            font-size: 0.9rem;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            margin-bottom: 30px;
        }

        .footer-grid h4 {
            color: white;
            margin-bottom: 15px;
        }

        .footer-grid ul {
            list-style: none;
        }

        .footer-grid ul li {
            margin-bottom: 8px;
        }

        .footer-grid ul li a {
            color: #aaa;
            text-decoration: none;
        }

        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid #222;
        }
    </style>
</head>
<body>

    <!-- Top Bar -->
    <div class="top-bar">
        <div>Worldwide Express Shipping Available ✈️</div>
        <div class="currency-selector">
            <label for="currency">Currency: </label>
            <select id="currency">
                <option value="PGK">PGK (Kina)</option>
                <option value="USD">USD ($)</option>
                <option value="AUD">AUD ($)</option>
            </select>
        </div>
    </div>

    <!-- Header Navigation -->
    <header>
        <nav class="navbar">
            <a href="#" class="logo">PNG <span>Page</span></a>
            <ul class="nav-links">
                <li><a href="#goods">Physical Goods</a></li>
                <li><a href="#services">Local Services</a></li>
                <li><a href="#about">About PNG Page</a></li>
            </ul>
            <a href="#sell" class="cta-btn">Become a Seller</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Connect PNG to the Global Market</h1>
        <p>Buy authentic Papua New Guinean products and book local services directly from verified vendors nationwide.</p>
        <div class="search-box">
            <input type="text" placeholder="Search for bilums, PNG coffee, tours, freelance services...">
            <button>Search</button>
        </div>
    </section>

    <!-- Main Marketplace Content -->
    <main class="container">
        
        <!-- Physical Goods Section -->
        <section id="goods">
            <div class="section-title">
                <h2>Featured PNG Goods</h2>
                <p>Authentic handcrafts, organic produce, and local fashion shipped worldwide.</p>
            </div>
            <div class="grid">
                
                <div class="card">
                    <div class="card-img" style="background: #e2d1c3;">Handwoven Bilum</div>
                    <div class="card-body">
                        <span class="card-tag">Handcraft</span>
                        <h3 class="card-title">Authentic Goroka Fiber Bilum</h3>
                        <p class="card-price">PGK 180.00 / ~$50 USD</p>
                    </div>
                </div>

                <div class="card">
                    <div class="card-img" style="background: #c3d2e2;">Organic Coffee</div>
                    <div class="card-body">
                        <span class="card-tag">Produce / Agriculture</span>
                        <h3 class="card-title">100% Arabica PNG Coffee (1kg)</h3>
                        <p class="card-price">PGK 65.00 / ~$18 USD</p>
                    </div>
                </div>

                <div class="card">
                    <div class="card-img" style="background: #d1e2c3;">Vanilla Beans</div>
                    <div class="card-body">
                        <span class="card-tag">Agriculture</span>
                        <h3 class="card-title">Grade-A PNG Bourbon Vanilla Beans</h3>
                        <p class="card-price">PGK 120.00 / ~$33 USD</p>
                    </div>
                </div>

                <div class="card">
                    <div class="card-img" style="background: #e2c3d1;">Wood Carvings</div>
                    <div class="card-body">
                        <span class="card-tag">Art & Artifacts</span>
                        <h3 class="card-title">Sepik Hand-Carved Wooden Mask</h3>
                        <p class="card-price">PGK 350.00 / ~$95 USD</p>
                    </div>
                </div>

            </div>
        </section>

        <!-- Services Section -->
        <section id="services" style="margin-top: 60px;">
            <div class="section-title">
                <h2>Local PNG Services & Tourism</h2>
                <p>Book local guides, custom orders, design, and professional services.</p>
            </div>
            <div class="grid">
                
                <div class="card">
                    <div class="card-img" style="background: #d2c3e2;">Tours & Travel</div>
                    <div class="card-body">
                        <span class="card-tag">Tourism</span>
                        <h3 class="card-title">Guided Highland Cultural Tour (3 Days)</h3>
                        <p class="card-price">PGK 1,200.00 / Person</p>
                    </div>
                </div>

                <div class="card">
                    <div class="card-img" style="background: #e2e1c3;">Creative & Tech</div>
                    <div class="card-body">
                        <span class="card-tag">Freelance Service</span>
                        <h3 class="card-title">Custom Logo & Graphic Design</h3>
                        <p class="card-price">PGK 250.00 / Project</p>
                    </div>
                </div>

                <div class="card">
                    <div class="card-img" style="background: #c3e2dc;">Custom Orders</div>
                    <div class="card-body">
                        <span class="card-tag">Custom Craft</span>
                        <h3 class="card-title">Custom Tailored Meri Blouse Order</h3>
                        <p class="card-price">PGK 90.00 / Piece</p>
                    </div>
                </div>

            </div>
        </section>

        <!-- Vendor Onboarding Banner -->
        <section id="sell" class="vendor-banner">
            <div>
                <h2>Are you a PNG Producer, Artisan, or Service Provider?</h2>
                <p>Sell your goods and services to local and international buyers on PNG Page.</p>
            </div>
            <a href="#" class="cta-btn" style="background-color: var(--secondary); color: var(--dark);">Start Selling Today</a>
        </section>

    </main>

    <!-- Footer -->
    <footer>
        <div class="footer-grid">
            <div>
                <h4>PNG Page</h4>
                <p>Connecting Papua New Guinea's vibrant markets with customers around the globe.</p>
            </div>
            <div>
                <h4>Explore</h4>
                <ul>
                    <li><a href="#goods">Local Products</a></li>
                    <li><a href="#services">Services & Tours</a></li>
                    <li><a href="#">Featured Vendors</a></li>
                </ul>
            </div>
            <div>
                <h4>Vendors</h4>
                <ul>
                    <li><a href="#">Apply for Merchant Account</a></li>
                    <li><a href="#">Vendor Terms & Conditions</a></li>
                    <li><a href="#">Shipping Guidelines</a></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2026 PNG Page. All rights reserved.</p>
        </div>
    </footer>

</body>
</html>
