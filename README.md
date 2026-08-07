<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Русская община города Чайковский</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        /* ----- БАЗОВЫЕ СТИЛИ ----- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            color: #1a1a1a;
            line-height: 1.6;
            min-height: 100vh;
            /* ФОНОВОЕ ИЗОБРАЖЕНИЕ ДЛЯ ВСЕЙ СТРАНИЦЫ */
            background-image: url('https://i.pinimg.com/originals/9d/e5/14/9de51463d9797d2e196d1bcc3f3693da.jpg');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            position: relative;
        }

        /* ГРАДИЕНТ: низ тёмный, справа ярче */
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(
                to bottom,
                rgba(255, 255, 255, 0.7) 0%,
                rgba(255, 255, 255, 0.5) 40%,
                rgba(0, 0, 0, 0.3) 70%,
                rgba(0, 0, 0, 0.85) 100%
            );
            z-index: 0;
            pointer-events: none;
        }

        /* Дополнительный градиент для правой стороны (ярче) */
        body::after {
            content: '';
            position: fixed;
            top: 0;
            right: 0;
            width: 50%;
            height: 100%;
            background: linear-gradient(
                to left,
                rgba(255, 255, 255, 0.15) 0%,
                rgba(255, 255, 255, 0) 100%
            );
            z-index: 0;
            pointer-events: none;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            position: relative;
            z-index: 1;
        }

        /* ----- ШАПКА (чёрный фон с алым акцентом) ----- */
        header {
            background: #1a1a1a;
            color: #ffffff;
            padding: 18px 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
            border-bottom: 4px solid #c93c20;
        }

        .header-flex {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 16px;
            font-size: 24px;
            font-weight: 700;
            letter-spacing: 1px;
        }

        /* ----- ЭМБЛЕМА (ваша картинка в шапке) ----- */
        .emblem {
            width: 60px;
            height: 60px;
            flex-shrink: 0;
            border-radius: 50%;
            border: 2px solid #c93c20;
            box-shadow: 0 0 20px rgba(201, 60, 32, 0.3);
            overflow: hidden;
            background: #1a1a1a;
        }
        .emblem img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .logo-text {
            display: flex;
            flex-direction: column;
        }
        .logo-text small {
            font-size: 13px;
            font-weight: 300;
            opacity: 0.8;
            letter-spacing: 2px;
            color: #c93c20;
        }

        .nav-links {
            display: flex;
            gap: 30px;
            list-style: none;
            flex-wrap: wrap;
        }
        .nav-links a {
            color: #f0ece6;
            text-decoration: none;
            font-weight: 500;
            transition: 0.3s;
            border-bottom: 2px solid transparent;
            padding-bottom: 5px;
        }
        .nav-links a:hover {
            color: #c93c20;
            border-bottom-color: #c93c20;
        }

        /* ----- ГЕРОЙ (чёрно-алый градиент) ----- */
        .hero {
            background: linear-gradient(145deg, #0d0d0d 0%, #1a1a1a 50%, #2a2a2a 100%);
            color: #ffffff;
            padding: 80px 0;
            text-align: center;
            border-bottom: 6px solid #c93c20;
            position: relative;
            overflow: hidden;
        }
        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle at 30% 40%, rgba(201, 60, 32, 0.08) 0%, transparent 60%);
            pointer-events: none;
        }
        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
            font-weight: 300;
            letter-spacing: 3px;
        }
        .hero h1 span {
            font-weight: 700;
            color: #c93c20;
        }
        .hero p {
            font-size: 20px;
            max-width: 700px;
            margin: 0 auto 30px;
            opacity: 0.9;
        }
        .btn {
            display: inline-block;
            background: linear-gradient(145deg, #c93c20, #a8321a);
            color: #ffffff;
            padding: 14px 44px;
            border-radius: 40px;
            font-weight: 700;
            text-decoration: none;
            transition: 0.3s;
            box-shadow: 0 4px 20px rgba(201, 60, 32, 0.4);
            border: none;
            cursor: pointer;
            font-size: 16px;
        }
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 32px rgba(201, 60, 32, 0.6);
            background: linear-gradient(145deg, #d94a2a, #c93c20);
        }

        /* ----- СЕКЦИИ ----- */
        section {
            padding: 70px 0;
        }

        .section-title {
            text-align: center;
            font-size: 36px;
            margin-bottom: 20px;
            font-weight: 300;
            color: #1a1a1a;
        }
        .section-title span {
            font-weight: 700;
            color: #c93c20;
        }
        .section-subtitle {
            text-align: center;
            max-width: 650px;
            margin: 0 auto 50px;
            color: #4a4a4a;
            font-size: 18px;
        }

        /* ----- О НАС ----- */
        #about {
            background: transparent;
        }
        .about-grid {
            display: flex;
            gap: 40px;
            align-items: center;
            flex-wrap: wrap;
        }
        .about-text {
            flex: 1;
            min-width: 280px;
        }
        .about-text h3 {
            font-size: 28px;
            margin-bottom: 15px;
            color: #1a1a1a;
        }
        .about-text h3 i {
            color: #c93c20;
        }
        .about-text p {
            margin-bottom: 16px;
            font-size: 17px;
            color: #2a2a2a;
        }
        .about-text p i {
            color: #c93c20;
            margin-right: 10px;
            width: 24px;
        }
        .join-info {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(4px);
            padding: 20px 24px;
            border-radius: 16px;
            border-left: 6px solid #c93c20;
            margin-top: 20px;
        }
        .join-info p {
            margin-bottom: 0;
            font-size: 17px;
        }
        .join-info i {
            color: #c93c20;
            margin-right: 10px;
        }
        .vk-link {
            color: #c93c20;
            font-weight: 600;
            text-decoration: none;
            border-bottom: 2px solid #c93c20;
            transition: 0.3s;
        }
        .vk-link:hover {
            color: #a8321a;
            border-bottom-color: #a8321a;
        }
        .about-image {
            flex: 1;
            min-width: 280px;
            background: linear-gradient(145deg, #1a1a1a, #0d0d0d);
            height: 300px;
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.15);
            border: 3px solid #c93c20;
            position: relative;
            overflow: hidden;
        }
        .about-image .big-emblem {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            border: 4px solid #c93c20;
            box-shadow: 0 0 40px rgba(201, 60, 32, 0.25);
            overflow: hidden;
            background: #1a1a1a;
        }
        .about-image .big-emblem img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        /* ----- ГАЛЕРЕЯ ----- */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }
        .gallery-item {
            border-radius: 14px;
            height: 180px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 18px;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08);
            transition: 0.3s;
            background-size: cover;
            background-position: center;
            color: #ffffff;
            text-shadow: 0 2px 12px rgba(0, 0, 0, 0.6);
            border: 2px solid rgba(255, 255, 255, 0.2);
        }
        .gallery-item:hover {
            transform: scale(1.04);
            border-color: #c93c20;
        }

        /* ----- ФУТЕР (чёрный) ----- */
        footer {
            background: #0d0d0d;
            color: #aaaaaa;
            padding: 30px 0;
            text-align: center;
            border-top: 4px solid #c93c20;
        }
        footer .socials a {
            color: #aaaaaa;
            font-size: 26px;
            margin: 0 14px;
            transition: 0.3s;
            text-decoration: none;
        }
        footer .socials a:hover {
            color: #c93c20;
        }
        footer p {
            opacity: 0.7;
            font-size: 14px;
            margin-top: 12px;
        }

        /* ----- АДАПТИВНОСТЬ ----- */
        @media (max-width: 768px) {
            .header-flex {
                flex-direction: column;
                gap: 12px;
            }
            .hero h1 {
                font-size: 32px;
            }
            .hero p {
                font-size: 17px;
            }
            .section-title {
                font-size: 28px;
            }
            .about-grid {
                flex-direction: column;
            }
            .emblem {
                width: 50px;
                height: 50px;
            }
            .about-image .big-emblem {
                width: 140px;
                height: 140px;
            }
            .logo {
                font-size: 20px;
            }
            .nav-links {
                justify-content: center;
                gap: 20px;
            }
            body::after {
                width: 100%;
                height: 30%;
                background: linear-gradient(
                    to bottom,
                    rgba(255, 255, 255, 0.1) 0%,
                    rgba(255, 255, 255, 0) 100%
                );
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 26px;
            }
            .hero p {
                font-size: 15px;
            }
            .section-title {
                font-size: 24px;
            }
            .container {
                padding: 0 15px;
            }
            .gallery-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            body::after {
                display: none;
            }
        }
    </style>
</head>
<body>

    <!-- ШАПКА -->
    <header>
        <div class="container header-flex">
            <div class="logo">
                <div class="emblem">
                    <img src="https://sun9-17.vkuserphoto.ru/s/v1/ig2/Y5jIhCB23r-FBFDwFtXWaKDCoQqp6zg7bhSKR2jKjHq1H5kUa3B5TwLJFByTl614706ZJsSRwyQ5Kimu9h0w1yop.jpg?quality=95&as=32x32,48x48,72x72,108x108,160x160,240x240,360x360,480x480,540x540,640x640,720x720,1080x1080&from=bu&u=QNH9Jd3IxzwS2RqdrYcZDPUbcfRA2gVkQJjukn9Yuxw&cs=1080x0" alt="Эмблема Русской общины г. Чайковский">
                </div>
                <div class="logo-text">
                    Русская община
                    <small>г. Чайковский</small>
                </div>
            </div>
            <ul class="nav-links">
                <li><a href="#about">О нас</a></li>
                <li><a href="#gallery">Галерея</a></li>
            </ul>
        </div>
    </header>

    <!-- ГЕРОЙ -->
    <section class="hero">
        <div class="container">
            <h1>Русская община <span>Чайковский</span></h1>
            <p>Объединяем традиции, культуру и людей. Добро пожаловать в нашу дружную семью!</p>
            <a href="https://vk.ru/rusobsh59" target="_blank" class="btn"><i class="fas fa-handshake"></i> Присоединиться</a>
        </div>
    </section>

    <!-- О НАС -->
    <section id="about">
        <div class="container">
            <h2 class="section-title">О <span>нас</span></h2>
            <div class="about-grid">
                <div class="about-text">
                    <h3><i class="fas fa-heart"></i> "Русская Община"</h3>
                    <p>место встречи для тех, кто гордится своей культурой и стремится к единству!</p>
                    <p>Мы — сообщество, объединяющее людей русской культуры, языка и традиций, где бы они ни находились.</p>
                    <p>Наша цель — сохранение и развитие русского самосознания, поддержка соотечественников и укрепление связей между ними.</p>
                    
                    <div class="join-info">
                        <p><i class="fas fa-info-circle"></i> <strong>Для вступления в общину</strong> — напишите в наше сообщество <a href="https://vk.ru/rusobsh59" target="_blank" class="vk-link">ВКонтакте</a>. Мы ответим на все ваши вопросы!</p>
                    </div>

                    <p style="margin-top:20px;">
                        <i class="fab fa-vk"></i> <strong>Наш паблик:</strong> 
                        <a href="https://vk.ru/rusobsh59" target="_blank" class="vk-link">vk.ru/rusobsh59</a>
                    </p>
                </div>
                <div class="about-image">
                    <div class="big-emblem">
                        <img src="https://sun9-17.vkuserphoto.ru/s/v1/ig2/Y5jIhCB23r-FBFDwFtXWaKDCoQqp6zg7bhSKR2jKjHq1H5kUa3B5TwLJFByTl614706ZJsSRwyQ5Kimu9h0w1yop.jpg?quality=95&as=32x32,48x48,72x72,108x108,160x160,240x240,360x360,480x480,540x540,640x640,720x720,1080x1080&from=bu&u=QNH9Jd3IxzwS2RqdrYcZDPUbcfRA2gVkQJjukn9Yuxw&cs=1080x0" alt="Эмблема Русской общины г. Чайковский">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ГАЛЕРЕЯ -->
    <section id="gallery">
        <div class="container">
            <h2 class="section-title">Фото <span>галерея</span></h2>
            <p class="section-subtitle">Мгновения нашей жизни — от праздников до повседневных встреч.</p>
            <div class="gallery-grid">
                <div class="gallery-item" style="background-image: url('https://sun9-31.vkuserphoto.ru/s/v1/ig2/tiUAYk9I7CzI8A9QGyE7d9EBG9H6G_ceHT4xpcLZfaiBsvZUcUYAcEWdJKFAJT3VS22gQWfx_ccdxQRcyj0pG4xE.jpg?quality=95&crop=122,5,637,359&as=32x18,48x27,72x41,108x61,160x90,240x135,360x203,480x271,540x304,637x359&from=bu&u=Hm1ZKpJ4cdHlCb2LX8AJmiIVGeFmNyX2YLrtW9zsnTE&cs=637x0'); background-size: cover; background-position: center;">
                    Встреча
                </div>
                <div class="gallery-item" style="background-image: url('https://sun9-3.vkuserphoto.ru/s/v1/ig2/zJdC_1jLt90aBuTWjmTARAGk6otQy4v2x2A-aymlu2l-VqvBnNqPTsD6tpbSkS7jJhw6sS2hTduyw9PToqGvQddA.jpg?quality=95&as=32x24,48x36,72x54,108x81,160x120,240x180,360x270,480x360,540x405,640x480,720x540,1080x810,1280x960,1440x1080,2560x1920&from=bu&u=yLHT17nt2dqS3b0BcPhjer6aww9VUWWg-zdyGC8YyQA&cs=2560x0'); background-size: cover; background-position: center;">
                    Друзья
                </div>
                <div class="gallery-item" style="background: linear-gradient(145deg, #1a1a1a, #0d0d0d);">Праздник</div>
                <div class="gallery-item" style="background: linear-gradient(145deg, #c93c20, #a8321a);">Хоровод</div>
                <div class="gallery-item" style="background: linear-gradient(145deg, #333333, #1a1a1a);">Ремёсла</div>
                <div class="gallery-item" style="background: linear-gradient(145deg, #a8321a, #1a1a1a);">Чаепитие</div>
            </div>
        </div>
    </section>

    <!-- ФУТЕР -->
    <footer>
        <div class="container">
            <div class="socials">
                <a href="https://vk.ru/rusobsh59" target="_blank" aria-label="ВКонтакте"><i class="fab fa-vk"></i></a>
            </div>
            <p>© 2026 Русская община г. Чайковский | Сделано с ❤️ и уважением к традициям</p>
        </div>
    </footer>

</body>
</html>
