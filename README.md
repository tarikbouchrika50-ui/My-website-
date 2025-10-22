# My-website-
Wibe site
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>قناة نوطة - التاريخ الإسلامي والعربي</title>
    <style>
        /* أنماط أساسية */
        body {
            font-family: 'Amiri', serif;
            margin: 0;
            padding: 0;
            transition: background-color 0.5s, color 0.5s;
            background-color: #f4f4f4;
            color: #333;
        }
        .dark-theme {
            background-color: #222;
            color: #f4f4f4;
        }
        header {
            background: linear-gradient(45deg, #2e8b57, #daa520);
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav {
            display: flex;
            justify-content: center;
            gap: 20px;
            padding: 10px;
            background: #333;
        }
        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }
        .wall {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            padding: 20px;
        }
        .post {
            background: white;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            overflow: hidden;
            transition: transform 0.3s;
        }
        .post:hover {
            transform: scale(1.05);
        }
        .post img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        .post-content {
            padding: 15px;
        }
        .post h3 {
            margin: 0 0 10px 0;
        }
        .post p {
            margin: 0 0 10px 0;
        }
        .read-more {
            color: #2e8b57;
            text-decoration: none;
            font-weight: bold;
        }
        .theme-buttons {
            position: fixed;
            top: 20px;
            right: 20px;
            display: flex;
            gap: 10px;
        }
        .theme-btn {
            padding: 10px;
            border: none;
            border-radius: 50%;
            cursor: pointer;
            font-size: 18px;
        }
        .light-btn { background: #f4f4f4; color: #333; }
        .dark-btn { background: #222; color: #f4f4f4; }
        footer {
            text-align: center;
            padding: 20px;
            background: #333;
            color: white;
        }
        .social-icons {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 10px;
        }
        .social-icons a {
            color: white;
            font-size: 24px;
            text-decoration: none;
        }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Amiri&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <!-- أزرار تغيير الثيم -->
    <div class="theme-buttons">
        <button class="theme-btn light-btn" onclick="setTheme('light')">☀️</button>
        <button class="theme-btn dark-btn" onclick="setTheme('dark')">🌙</button>
    </div>

    <!-- الهيدر -->
    <header>
        <h1>قناة نوطة</h1>
        <p>استكشف التاريخ الإسلامي، الدين، والتاريخ العربي معنا</p>
        <a href="https://youtube.com/@no9ta-t?si=X0jmomdTcykV0TIs" target="_blank" style="color: white; text-decoration: underline;">اشترك في قناتنا على يوتيوب</a>
    </header>

    <!-- التنقل -->
    <nav>
        <a href="#home">الرئيسية</a>
        <a href="#articles">المقالات</a>
        <a href="#videos">الفيديوهات</a>
        <a href="#contact">اتصل بنا</a>
    </nav>

    <!-- الجدار (Wall) -->
    <section id="home" class="wall">
        <div class="post">
            <img src="https://via.placeholder.com/300x200?text=الخلفاء+الراشدون" alt="الخلفاء الراشدون">
            <div class="post-content">
                <h3>الخلفاء الراشدون: أساس الخلافة الإسلامية</h3>
                <p>تعرف على دور الخلفاء الراشدين في بناء الدولة الإسلامية الأولى، من أبي بكر إلى علي بن أبي طالب.</p>
                <a href="#" class="read-more">اقرأ المزيد</a>
            </div>
        </div>
        <div class="post">
            <img src="https://via.placeholder.com/300x200?text=الفتوحات+الإسلامية" alt="الفتوحات الإسلامية">
            <div class="post-content">
                <h3>الفتوحات الإسلامية: انتشار الإسلام في العالم</h3>
                <p>رحلة الفتوحات من الجزيرة العربية إلى أوروبا وآسيا، وتأثيرها على التاريخ العالمي.</p>
                <a href="#" class="read-more">اقرأ المزيد</a>
            </div>
        </div>
        <div class="post">
            <img src="https://via.placeholder.com/300x200?text=الأندلس+العربية" alt="الأندلس العربية">
            <div class="post-content">
                <h3>الأندلس العربية: عصر الازدهار في أوروبا</h3>
                <p>كيف أصبحت الأندلس مركزًا للعلم والثقافة تحت الحكم الإسلامي.</p>
                <a href="#" class="read-more">اقرأ المزيد</a>
            </div>
        </div>
        <div class="post">
            <img src="https://via.placeholder.com/300x200?text=القرآن+والسنة" alt="القرآن والسنة">
            <div class="post-content">
                <h3>القرآن والسنة: مصادر الدين الإسلامي</h3>
                <p>فهم أهمية القرآن الكريم والسنة النبوية في حياة المسلمين.</p>
                <a href="#" class="read-more">اقرأ المزيد</a>
            </div>
        </div>
    </section>

    <!-- الفوتر -->
    <footer>
        <p>&copy; 2023 قناة نوطة. جميع الحقوق محفوظة.</p>
        <div class="social-icons">
            <a href="https://youtube.com/@no9ta-t" target="_blank"><i class="fab fa-youtube"></i></a>
            <a href="#" target="_blank"><i class="fab fa-facebook"></i></a>
            <a href="#" target="_blank"><i class="fab fa-twitter"></i></a>
        </div>
    </footer>

    <script>
        // وظيفة تغيير الثيم
        function setTheme(theme) {
            if (theme === 'dark') {
                document.body.classList.add('dark-theme');
            } else {
                document.body.classList.remove('dark-theme');
            }
        }
    </script>
</body>
</html>
