# Mine-craft
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wanderly | Discover the World</title>
    <link rel="stylesheet"
href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">

    <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #F8F7F3;
            color: #222222;
            font-family: 'DM Sans', sans-serif;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 25px 8%;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 28px;
            font-weight: 700;
        }

        nav a {
            text-decoration: none;
            color: #333;
            margin-left: 28px;
            font-size: 13px;
        }

        .hero {
            min-height: 570px;
            margin: 15px 4%;
            border-radius: 12px;
            background:
                linear-gradient(
                    rgba(0,0,0,0.25),
                    rgba(0,0,0,0.35)
                ),
                url('https://images.unsplash.com/photo-1519681393784-d120267933ba?w=1800')
                center/cover;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
            padding: 30px;
        }

        .hero p {
            letter-spacing: 4px;
            font-size: 12px;
            margin-bottom: 25px;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: clamp(42px, 7vw, 76px);
            font-weight: 500;
            margin-bottom: 20px;
        }

        .hero .description {
            letter-spacing: 0;
            font-size: 15px;
            line-height: 1.8;
        }

        .hero button {
            margin-top: 25px;
            padding: 15px 32px;
            border: none;
            background: #F8F7F3;
            color: #222;
            cursor: pointer;
            font-size: 13px;
        }

        section {
            padding: 85px 8%;
        }

        .section-heading {
            display: flex;
            justify-content: space-between;
            align-items: end;
            margin-bottom: 35px;
        }

        .section-heading h2 {
            font-family: 'Playfair Display', serif;
            font-size: 38px;
            font-weight: 500;
        }

        .section-heading p {
            color: #777;
            font-size: 13px;
        }

        .destinations {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 24px;
        }

        .destination img {
            width: 100%;
            height: 320px;
            object-fit: cover;
            border-radius: 8px;
        }

        .destination h3 {
            font-family: 'Playfair Display', serif;
            font-size: 23px;
            font-weight: 500;
            margin-top: 15px;
        }

        .destination p {
            color: #888;
            font-size: 13px;
            margin-top: 6px;
        }

        .about {
            background: #EEECE5;
            text-align: center;
        }

        .about h2 {
            font-family: 'Playfair Display', serif;
            font-size: 42px;
            font-weight: 500;
            margin-bottom: 20px;
        }

        .about p {
            max-width: 600px;
            margin: auto;
            color: #666;
            line-height: 1.9;
            font-size: 14px;
        }

        footer {
            padding: 35px 8%;
            display: flex;
            justify-content: space-between;
            font-size: 12px;
            color: #777;
        }

        @media (max-width: 700px) {
            nav {
                padding: 20px 5%;
            }

            nav a {
                margin-left: 10px;
                font-size: 11px;
            }

            .hero {
                min-height: 480px;
            }

            .destinations {
                grid-template-columns: 1fr;
            }

            .section-heading {
                display: block;
            }

            .section-heading p {
                margin-top: 10px;
            }

            section {
                padding: 55px 6%;
            }

            footer {
                flex-direction: column;
                gap: 12px;
            }
        }
    </style>
</head>

<body>

    <nav>
        <div class="logo">Wanderly.</div>

        <div>
            <a href="#destinations">Explore</a>
            <a href="#about">About</a>
        </div>
    </nav>

    <header class="hero">
        <p>EXPLORE THE WORLD</p>

        <h1>Discover Your<br>Next Adventure.</h1>

        <p class="description">
            Find inspiration, explore destinations,<br>
            and create unforgettable journeys.
        </p>

        <button onclick="document.getElementById('destinations').scrollIntoView({behavior:'smooth'})">
            Explore Destinations
        </button>
    </header>

    <section id="destinations">

        <div class="section-heading">
            <h2>Explore the World</h2>
            <p>Places worth discovering.</p>
        </div>

        <div class="destinations">

            <div class="destination">
                <img src="https://images.unsplash.com/photo-1516483638261-f4dbaf036963?w=900"
                     alt="Italian coastal village">
                <h3>Italy</h3>
                <p>Europe · Culture & Coastlines</p>
            </div>

            <div class="destination">
                <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=900"
                     alt="Mountain landscape">
                <h3>Switzerland</h3>
                <p>Europe · Mountains & Nature</p>
            </div>

            <div class="destination">
                <img src="https://images.unsplash.com/photo-1530789253388-582c481c54b0?w=900"
                     alt="Beautiful tropical destination">
                <h3>Bali</h3>
                <p>Asia · Island & Adventure</p>
            </div>

        </div>
    </section>

    <section class="about" id="about">
        <h2>Travel Beyond Ordinary.</h2>

        <p>
            Wanderly is your space to discover the world.
            From hidden destinations to unforgettable experiences,
            we believe every journey begins with curiosity.
        </p>
    </section>

    <footer>
        <div>© 2026 Wanderly. All rights reserved.</div>
        <div>Made for curious travellers.</div>
    </footer>

</body>
</html>
