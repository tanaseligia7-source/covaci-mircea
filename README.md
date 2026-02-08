<!DOCTYPE html>
<html lang="ro">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Mircea Frizeru | Barber Shop Premium</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Montserrat:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #D4AF37;
            --gold-light: #F4E8C1;
            --gold-dark: #B8941F;
            --black: #0A0A0A;
            --black-light: #1A1A1A;
            --white: #FFFFFF;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--black);
            color: var(--white);
            overflow-x: hidden;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: var(--black);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--gold);
            border-radius: 5px;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 20px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(212, 175, 55, 0.3);
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            font-weight: 900;
            color: var(--gold);
            text-transform: uppercase;
            letter-spacing: 3px;
        }

        .nav-links {
            display: flex;
            gap: 40px;
            list-style: none;
        }

        .nav-links a {
            color: var(--white);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            position: relative;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gold);
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: var(--gold);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            background: linear-gradient(135deg, rgba(10,10,10,0.9) 0%, rgba(26,26,26,0.8) 100%), 
                        url('https://images.unsplash.com/photo-1585747860715-2ba37e788b70?w=1920') center/cover;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at center, transparent 0%, var(--black) 100%);
        }

        .hero-content {
            text-align: center;
            z-index: 2;
            animation: fadeInUp 1s ease;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 5rem;
            font-weight: 900;
            color: var(--gold);
            text-transform: uppercase;
            letter-spacing: 10px;
            margin-bottom: 20px;
            text-shadow: 0 0 40px rgba(212, 175, 55, 0.5);
        }

        .hero h2 {
            font-size: 1.5rem;
            font-weight: 300;
            letter-spacing: 8px;
            text-transform: uppercase;
            margin-bottom: 40px;
            color: var(--gold-light);
        }

        .scissors-icon {
            width: 80px;
            height: 80px;
            margin: 30px auto;
            position: relative;
        }

        .scissors-icon::before,
        .scissors-icon::after {
            content: '✂';
            position: absolute;
            font-size: 60px;
            color: var(--gold);
            top: 0;
        }

        .scissors-icon::before {
            left: 10px;
            transform: rotate(-45deg);
        }

        .scissors-icon::after {
            right: 10px;
            transform: rotate(45deg) scaleX(-1);
        }

        .cta-button {
            display: inline-block;
            padding: 18px 50px;
            background: transparent;
            border: 2px solid var(--gold);
            color: var(--gold);
            text-decoration: none;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 3px;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
            margin-top: 30px;
        }

        .cta-button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: var(--gold);
            transition: left 0.3s;
            z-index: -1;
        }

        .cta-button:hover::before {
            left: 0;
        }

        .cta-button:hover {
            color: var(--black);
            box-shadow: 0 0 30px rgba(212, 175, 55, 0.5);
        }

        /* Section Styles */
        section {
            padding: 100px 50px;
            position: relative;
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            color: var(--gold);
            text-align: center;
            margin-bottom: 60px;
            position: relative;
            display: inline-block;
            left: 50%;
            transform: translateX(-50%);
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 3px;
            background: var(--gold);
        }

        /* About Section */
        .about {
            background: var(--black-light);
            display: flex;
            align-items: center;
            gap: 60px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .about-image {
            flex: 1;
            height: 500px;
            background: url('https://img.freepik.com/premium-photo/barber-shop-design-interior-golden-black_616652-5183.jpg') center/cover;
            border: 3px solid var(--gold);
            box-shadow: 0 0 40px rgba(212, 175, 55, 0.3);
            position: relative;
        }

        .about-image::after {
            content: '';
            position: absolute;
            top: 20px;
            left: 20px;
            right: -20px;
            bottom: -20px;
            border: 2px solid var(--gold);
            z-index: -1;
        }

        .about-content {
            flex: 1;
        }

        .about-content h3 {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            color: var(--gold);
            margin-bottom: 20px;
        }

        .about-content p {
            font-size: 1.1rem;
            line-height: 1.8;
            color: #ccc;
            margin-bottom: 20px;
        }

        .ceo-name {
            font-size: 1.5rem;
            color: var(--gold);
            font-weight: 700;
            margin-top: 30px;
            padding: 20px;
            border-left: 4px solid var(--gold);
            background: rgba(212, 175, 55, 0.1);
        }

        /* Prices Section */
        .prices {
            background: var(--black);
        }

        .prices-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .price-card {
            background: var(--black-light);
            border: 1px solid rgba(212, 175, 55, 0.3);
            padding: 40px;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }

        .price-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(90deg, transparent, var(--gold), transparent);
            transform: translateX(-100%);
            transition: transform 0.5s;
        }

        .price-card:hover::before {
            transform: translateX(100%);
        }

        .price-card:hover {
            border-color: var(--gold);
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(212, 175, 55, 0.2);
        }

        .service-name {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .dots {
            flex: 1;
            border-bottom: 2px dotted rgba(212, 175, 55, 0.3);
            margin: 0 15px;
            position: relative;
            top: -5px;
        }

        .price {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            color: var(--gold);
            font-weight: 700;
        }

        .popular {
            position: absolute;
            top: 15px;
            right: -35px;
            background: var(--gold);
            color: var(--black);
            padding: 5px 40px;
            font-size: 0.8rem;
            font-weight: 700;
            text-transform: uppercase;
            transform: rotate(45deg);
        }

        /* Program Section */
        .program {
            background: linear-gradient(135deg, var(--black-light) 0%, var(--black) 100%);
            text-align: center;
        }

        .program-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            max-width: 1000px;
            margin: 0 auto;
        }

        .program-card {
            background: rgba(212, 175, 55, 0.05);
            border: 1px solid rgba(212, 175, 55, 0.2);
            padding: 40px 30px;
            transition: all 0.3s;
        }

        .program-card:hover {
            background: rgba(212, 175, 55, 0.1);
            border-color: var(--gold);
            transform: scale(1.05);
        }

        .program-card h4 {
            font-family: 'Playfair Display', serif;
            font-size: 1.3rem;
            color: var(--gold);
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .program-card .time {
            font-size: 1.5rem;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .program-card.closed {
            opacity: 0.5;
            border-color: #444;
        }

        .program-card.closed h4 {
            color: #666;
        }

        .status {
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 700;
            text-transform: uppercase;
            margin-top: 10px;
        }

        .status.open {
            background: rgba(212, 175, 55, 0.2);
            color: var(--gold);
            border: 1px solid var(--gold);
        }

        .status.closed {
            background: rgba(255, 0, 0, 0.1);
            color: #ff4444;
            border: 1px solid #ff4444;
        }

        /* Gallery Section */
        .gallery {
            background: var(--black);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .gallery-item {
            height: 400px;
            overflow: hidden;
            position: relative;
            border: 2px solid transparent;
            transition: all 0.3s;
        }

        .gallery-item:hover {
            border-color: var(--gold);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(10,10,10,0.9), transparent);
            padding: 30px;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        /* Contact Section */
        .contact {
            background: var(--black-light);
            text-align: center;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 60px;
            flex-wrap: wrap;
            margin-bottom: 50px;
        }

        .contact-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 15px;
        }

        .contact-icon {
            width: 80px;
            height: 80px;
            border: 2px solid var(--gold);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            color: var(--gold);
            transition: all 0.3s;
        }

        .contact-item:hover .contact-icon {
            background: var(--gold);
            color: var(--black);
            transform: rotate(360deg);
        }

        .contact-item h4 {
            font-size: 1.2rem;
            color: var(--gold);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .contact-item p {
            font-size: 1.1rem;
            color: #ccc;
        }

        .phone-big {
            font-family: 'Playfair Display', serif;
            font-size: 3rem;
            color: var(--gold);
            margin-top: 30px;
            display: inline-block;
            padding: 20px 40px;
            border: 3px solid var(--gold);
            transition: all 0.3s;
        }

        .phone-big:hover {
            background: var(--gold);
            color: var(--black);
            box-shadow: 0 0 40px rgba(212, 175, 55, 0.5);
        }

        /* Footer */
        footer {
            background: var(--black);
            padding: 40px;
            text-align: center;
            border-top: 1px solid rgba(212, 175, 55, 0.3);
        }

        footer p {
            color: #666;
            font-size: 0.9rem;
        }

        footer .logo {
            margin-bottom: 20px;
            display: inline-block;
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive */
        @media (max-width: 768px) {
            nav {
                padding: 15px 20px;
            }
            
            .nav-links {
                display: none;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            section {
                padding: 60px 20px;
            }
            
            .about {
                flex-direction: column;
            }
            
            .about-image {
                width: 100%;
                height: 300px;
            }
            
            .phone-big {
                font-size: 1.8rem;
            }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="logo">La Mircea Frizeru</div>
        <ul class="nav-links">
            <li><a href="#acasa">Acasă</a></li>
            <li><a href="#despre">Despre</a></li>
            <li><a href="#preturi">Prețuri</a></li>
            <li><a href="#program">Program</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="acasa">
        <div class="hero-content">
            <div class="scissors-icon"></div>
            <h1>La Mircea Frizeru</h1>
            <h2>Barber Shop Premium</h2>
            <p style="font-size: 1.2rem; color: #ccc; margin-bottom: 30px;">Tradiție și stil autentic în fiecare tuns</p>
            <a href="tel:07593195552" class="cta-button">Programează-te Acum</a>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="despre">
        <div class="about-image"></div>
        <div class="about-content fade-in">
            <h3>Despre Noi</h3>
            <p>La Mircea Frizeru, combinăm tradiția frizeriei clasice cu tehnicile moderne de styling. Fiecare client primește atenția și îngrijirea pe care o merită, într-un ambient premium și relaxant.</p>
            <p>Suntem dedicați artei tunsului și bărbieritului, folosind doar produse de cea mai înaltă calitate pentru a obține rezultate impecabile.</p>
            <div class="ceo-name">
                <strong>CEO:</strong> Covaci Mircea<br>
                <small style="font-weight: 400; font-size: 1rem;">Master Barber & Founder</small>
            </div>
        </div>
    </section>

    <!-- Prices Section -->
    <section class="prices" id="preturi">
        <h2 class="section-title">Lista de Prețuri</h2>
        <div class="prices-grid">
            <div class="price-card fade-in">
                <div class="service-name">
                    Tuns Classic/Simplu
                    <span class="dots"></span>
                    <span class="price">40 Lei</span>
                </div>
            </div>
            
            <div class="price-card fade-in">
                <div class="service-name">
                    Tuns Fade
                    <span class="dots"></span>
                    <span class="price">40 Lei</span>
                </div>
            </div>
            
            <div class="price-card fade-in" style="border-color: var(--gold); transform: scale(1.02);">
                <div class="popular">Popular</div>
                <div class="service-name">
                    Tuns Fade + Barbă + Contur
                    <span class="dots"></span>
                    <span class="price">60 Lei</span>
                </div>
            </div>
            
            <div class="price-card fade-in">
                <div class="service-name">
                    Tuns Barbă + Contur
                    <span class="dots"></span>
                    <span class="price">20 Lei</span>
                </div>
            </div>
            
            <div class="price-card fade-in">
                <div class="service-name">
                    Tuns Copii
                    <span class="dots"></span>
                    <span class="price">40 Lei</span>
                </div>
            </div>
            
            <div class="price-card fade-in">
                <div class="service-name">
                    Pensat cu Ață + Ceară
                    <span class="dots"></span>
                    <span class="price">20 Lei</span>
                </div>
            </div>
            
            <div class="price-card fade-in">
                <div class="service-name">
                    Linie (Model)
                    <span class="dots"></span>
                    <span class="price">5 Lei</span>
                </div>
            </div>
            
            <div class="price-card fade-in">
                <div class="service-name">
                    Spălat
                    <span class="dots"></span>
                    <span class="price">10 Lei</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Program Section -->
    <section class="program" id="program">
        <h2 class="section-title">Program de Lucru</h2>
        <div class="program-grid">
            <div class="program-card fade-in">
                <h4>Marți - Vineri</h4>
                <div class="time">10:00 - 18:00</div>
                <span class="status open">Deschis</span>
            </div>
            
            <div class="program-card fade-in">
                <h4>Sâmbătă</h4>
                <div class="time">10:00 - 15:00</div>
                <span class="status open">Deschis</span>
            </div>
            
            <div class="program-card fade-in closed">
                <h4>Luni</h4>
                <div class="time">Închis</div>
                <span class="status closed">Zi Liberă</span>
            </div>
            
            <div class="program-card fade-in closed">
                <h4>Duminică</h4>
                <div class="time">Închis</div>
                <span class="status closed">Zi Liberă</span>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="gallery">
        <h2 class="section-title">Galerie</h2>
        <div class="gallery-grid">
            <div class="gallery-item fade-in">
                <img src="https://img.freepik.com/premium-photo/modern-hair-beauty-salon-with-dark-design-luxury-barbershop-interior_788189-10037.jpg" alt="Interior 1">
                <div class="gallery-overlay">
                    <h4>Ambient Premium</h4>
                </div>
            </div>
            <div class="gallery-item fade-in">
                <img src="https://i.pinimg.com/736x/f0/c7/6a/f0c76a2a6b75cfad6ad820e9cdd70676.jpg" alt="Scaun Barber">
                <div class="gallery-overlay">
                    <h4>Scaun Gold Edition</h4>
                </div>
            </div>
            <div class="gallery-item fade-in">
                <img src="https://img.freepik.com/premium-photo/barber-shop-design-interior-golden-black_616652-5183.jpg" alt="Interior 2">
                <div class="gallery-overlay">
                    <h4>Design Modern</h4>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <h2 class="section-title">Contact & Programări</h2>
        <div class="contact-info">
            <div class="contact-item fade-in">
                <div class="contact-icon">📍</div>
                <h4>Adresă</h4>
                <p>Magnoliei Nr. 61<br>Sat. Chinez</p>
            </div>
            
            <div class="contact-item fade-in">
                <div class="contact-icon">📞</div>
                <h4>Telefon</h4>
                <p>Progrămări și informații</p>
            </div>
            
            <div class="contact-item fade-in">
                <div class="contact-icon">✂️</div>
                <h4>Servicii</h4>
                <p>Tuns, Barbă, Styling</p>
            </div>
        </div>
        
        <a href="tel:07593195552" class="phone-big">0759 319 552</a>
        
        <p style="margin-top: 40px; color: #666; font-size: 0.9rem;">Sună acum pentru programare sau întrebări!</p>
    </section>

    <!-- Footer -->
    <footer>
        <div class="logo">La Mircea Frizeru</div>
        <p>&copy; 2024 La Mircea Frizeru. Toate drepturile rezervate.</p>
        <p style="margin-top: 10px; color: var(--gold);">CEO: Covaci Mircea</p>
    </footer>

    <script>
        // Fade in animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: "0px 0px -50px 0px"
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

        // Smooth scroll for navigation
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Dynamic status based on current time
        function updateStatus() {
            const now = new Date();
            const day = now.getDay(); // 0 = Sunday, 1 = Monday, etc.
            const hour = now.getHours();
            
            let isOpen = false;
            
            if (day >= 2 && day <= 5) { // Tuesday to Friday
                isOpen = hour >= 10 && hour < 18;
            } else if (day === 6) { // Saturday
                isOpen = hour >= 10 && hour < 15;
            }
            
            // Could add visual indicator in future
        }
        
        updateStatus();
        setInterval(updateStatus, 60000); // Check every minute
    </script>

</body>
</html>
