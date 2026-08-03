<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wondu Bekele Certified Audit Firm</title>
    <!-- Google Fonts for Professional Typography -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-navy: #0B192C;
            --secondary-blue: #1E3E62;
            --accent-gold: #D4AF37;
            --light-bg: #F8FAFC;
            --text-dark: #334155;
            --white: #FFFFFF;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }

        body {
            background-color: var(--light-bg);
            color: var(--text-dark);
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background-color: var(--primary-navy);
            color: var(--white);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        .logo-container {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .logo-container img {
            width: 45px;
            height: 45px;
            object-fit: contain;
            border-radius: 4px;
            background: var(--white);
            padding: 3px;
        }

        .logo-text h1 {
            font-size: 1.1rem;
            font-weight: 700;
            letter-spacing: 0.5px;
            color: var(--white);
        }

        .logo-text span {
            font-size: 0.75rem;
            color: var(--accent-gold);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav ul li a {
            color: var(--white);
            text-decoration: none;
            font-size: 0.95rem;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: var(--accent-gold);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(11, 25, 44, 0.85), rgba(30, 62, 98, 0.85)), url('https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
            color: var(--white);
            text-align: center;
            padding: 7rem 2rem;
        }

        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            font-weight: 700;
        }

        .hero p {
            font-size: 1.1rem;
            max-width: 700px;
            margin: 0 auto 2rem;
            color: #E2E8F0;
        }

        .btn {
            background-color: var(--accent-gold);
            color: var(--primary-navy);
            padding: 0.75rem 2rem;
            font-size: 1rem;
            font-weight: 600;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            transition: transform 0.2s, background-color 0.3s;
            text-decoration: none;
            display: inline-block;
        }

        .btn:hover {
            background-color: #C5A028;
            transform: translateY(-2px);
        }

        /* Main Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 5rem 2rem;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-title h2 {
            font-size: 2rem;
            color: var(--primary-navy);
            margin-bottom: 0.5rem;
        }

        .section-title p {
            color: #64748B;
            font-size: 1rem;
        }

        /* Services Grid */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .service-card {
            background: var(--white);
            padding: 2.5rem 2rem;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border-top: 4px solid var(--accent-gold);
            transition: transform 0.3s;
        }

        .service-card:hover {
            transform: translateY(-5px);
        }

        .service-card h3 {
            color: var(--primary-navy);
            margin-bottom: 1rem;
            font-size: 1.25rem;
        }

        .service-card p {
            color: #64748B;
            font-size: 0.95rem;
        }

        /* Team & Photos Section */
        .team-section {
            background-color: #EDF2F7;
            padding: 5rem 2rem;
        }

        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .team-card {
            background: var(--white);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            text-align: center;
        }

        .team-card img {
            width: 100%;
            height: 280px;
            object-fit: cover;
        }

        .team-info {
            padding: 1.5rem;
        }

        .team-info h4 {
            color: var(--primary-navy);
            font-size: 1.1rem;
            margin-bottom: 0.25rem;
        }

        .team-info p {
            color: var(--accent-gold);
            font-weight: 600;
            font-size: 0.85rem;
            text-transform: uppercase;
        }

        /* Clients Section */
        .clients-section {
            padding: 4rem 2rem;
            text-align: center;
        }

        .clients-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 3rem;
            margin-top: 2rem;
            opacity: 0.8;
        }

        .client-logo {
            background: var(--white);
            padding: 1rem 2rem;
            border-radius: 6px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            font-weight: 700;
            color: var(--secondary-blue);
            letter-spacing: 1px;
            border: 1px solid #E2E8F0;
        }

        /* Footer */
        footer {
            background-color: var(--primary-navy);
            color: var(--white);
            text-align: center;
            padding: 2.5rem 1rem;
            font-size: 0.9rem;
            border-top: 3px solid var(--accent-gold);
        }

        footer p {
            color: #94A3B8;
        }
    </style>
</head>
<body>

    <!-- Header / Navbar -->
    <header>
        <div class="logo-container">
            <!-- Replace 'logo.png' with the actual logo file path -->
            <img src="https://via.placeholder.com/150/0B192C/D4AF37?text=WB" alt="Wondu Bekele Logo">
            <div class="logo-text">
                <h1>Wondu Bekele</h1>
                <span>Certified Audit Firm</span>
            </div>
        </div>
        <nav>
            <ul>
                <li><a href="#services">Services</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#team">Our Team</a></li>
                <li><a href="#clients">Clients</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h2>Independent Audit & Financial Assurance</h2>
        <p>Providing rigorous audit, tax compliance, and advisory services built on integrity, professional standards, and financial accuracy.</p>
        <a href="#clients" class="btn">Explore Our Portfolio</a>
    </section>

    <!-- Services Section -->
    <div class="container" id="services">
        <div class="section-title">
            <h2>Core Professional Services</h2>
            <p>Comprehensive solutions tailored to regulatory and business standards</p>
        </div>
        <div class="services-grid">
            <div class="service-card">
                <h3>Financial Statement Audit</h3>
                <p>Independent examinations providing reliable opinions on financial statements in compliance with IFRS and local regulatory frameworks.</p>
            </div>
            <div class="service-card">
                <h3>Tax Advisory & Compliance</h3>
                <p>Expert guidance on corporate income tax, VAT reconciliations, withholding structures, and strategic tax planning.</p>
            </div>
            <div class="service-card">
                <h3>Management & Systems Review</h3>
                <p>Evaluating internal controls, Peachtree/ERP workflows, fixed asset systems, and operational risk management.</p>
            </div>
        </div>
    </div>

    <!-- Team & Photos Section -->
    <section class="team-section" id="team">
        <div class="section-title">
            <h2>Leadership & Audit Team</h2>
            <p>Experienced professionals dedicated to accuracy and accountability</p>
        </div>
        <div class="team-grid">
            <!-- Team Member 1 -->
            <div class="team-card">
                <!-- Replace with actual photo path -->
                <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=500&q=80" alt="Wondu Bekele">
                <div class="team-info">
                    <h4>Wondu Bekele</h4>
                    <p>Managing Auditor / Founder</p>
                </div>
            </div>
            <!-- Team Member 2 -->
            <div class="team-card">
                <!-- Replace with actual photo path -->
                <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=500&q=80" alt="Audit Senior">
                <div class="team-info">
                    <h4>Senior Consultant</h4>
                    <p>Tax & Compliance Lead</p>
                </div>
            </div>
            <!-- Team Member 3 -->
            <div class="team-card">
                <!-- Replace with actual photo path -->
                <img src="https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?auto=format&fit=crop&w=500&q=80" alt="Audit Associate">
                <div class="team-info">
                    <h4>Audit Associate</h4>
                    <p>Financial Systems Analyst</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Clients Portfolio Section -->
    <section class="clients-section container" id="clients">
        <div class="section-title">
            <h2>Trusted By Our Clients</h2>
            <p>Proudly serving organizations across various sectors</p>
        </div>
        <div class="clients-grid">
            <!-- Client Logo Placeholders (Can be swapped with real client image tags <img>) -->
            <div class="client-logo">CLIENT CORP A</div>
            <div class="client-logo">BRAND & MARKETING PLC</div>
            <div class="client-logo">INVESTMENT GROUP</div>
            <div class="client-logo">TRADING ENTERPRISE</div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Wondu Bekele Certified Audit Firm. All Rights Reserved.</p>
    </footer>

</body>
</html>
