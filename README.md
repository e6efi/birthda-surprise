<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>إلى حبيبتي نوني ✨ 2027</title>
    
    <!-- استدعاء Tailwind CSS للتنسيق المتجاوب -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- استدعاء خطوط عربية فاخرة من Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Aref+Ruqaa:wght@400;700&family=Cairo:wght@500;600;700&display=swap" rel="stylesheet">

    <style>
        /* إعدادات الخطوط والمتغيرات اللونية الفاخرة */
        :root {
            --bg-dark: #090205;
            --bg-burgundy: #1f050d;
            --champagne-gold: #f3d299;
            --rose-gold: #e5a9a9;
            --rose-blush: #ffc2cf;
            --gold-primary: #d9a75c;
            --love-crimson: #6b0f1a;
            --love-ruby: #9e192d;
            --card-espresso: #16070c;
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            margin: 0;
            padding: 0;
            background: radial-gradient(ellipse at center, var(--bg-burgundy) 0%, var(--bg-dark) 100%);
            color: #ffffff;
            font-family: 'Cairo', 'Amiri', sans-serif;
            overflow: hidden;
            height: 100dvh;
            width: 100vw;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            user-select: none;
        }

        /* خلفية متدرجة ناعمة مع توهج سدمي بلون الذهب الوردي والعنابي */
        .ambient-glow {
            position: fixed;
            inset: 0;
            background: 
                radial-gradient(circle at 50% 45%, rgba(158, 25, 45, 0.24) 0%, transparent 58%),
                radial-gradient(circle at 18% 82%, rgba(243, 210, 153, 0.09) 0%, transparent 48%),
                radial-gradient(circle at 82% 18%, rgba(255, 182, 193, 0.08) 0%, transparent 48%);
            pointer-events: none;
            z-index: 1;
        }

        /* لوحة الجزيئات والألعاب النارية الخلفية */
        #particleCanvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 2;
        }

        /* حاوية المشهد ثلاثي الأبعاد */
        .scene-container {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            perspective: 1400px;
            padding: 1rem;
        }

        /* غلاف الظرف المتحرك (طفو هادئ قبل الفتح) */
        .envelope-wrapper {
            position: relative;
            z-index: 50;
            pointer-events: auto;
            width: min(88vw, 370px);
            height: min(58vw, 240px);
            transition: transform 1.2s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.8s ease;
            cursor: pointer;
            animation: floatEnvelope 4s ease-in-out infinite;
        }

        .envelope-wrapper.opened {
            animation: none;
            cursor: default;
            transform: translateY(130px) scale(0.92);
        }

        @keyframes floatEnvelope {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        /* طبقة نقر مسطحة عالية الأولوية تضمن استجابة اللمس 100% على iOS و Android */
        .envelope-click-shield {
            position: absolute;
            inset: -12px;
            z-index: 9999;
            background: transparent;
            border: none;
            cursor: pointer;
            display: block;
            width: calc(100% + 24px);
            height: calc(100% + 24px);
            padding: 0;
            margin: 0;
            -webkit-appearance: none;
            appearance: none;
        }

        .envelope-wrapper.opened .envelope-click-shield {
            display: none;
            pointer-events: none;
        }
        /* رسالة التوجيه وزر الفتح الفاخر أسفل الظرف */
        .open-action-container {
            position: relative;
            z-index: 9999;
            pointer-events: auto;
            margin-top: 2.2rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.75rem;
            transition: opacity 0.4s ease, transform 0.4s ease;
        }

        .open-action-container.hidden-prompt {
            opacity: 0;
            transform: translateY(12px);
            pointer-events: none;
        }

        .open-cta-btn {
            background: linear-gradient(135deg, #9e192d 0%, #6b0f1a 50%, #470711 100%);
            border: 1.5px solid var(--champagne-gold);
            color: var(--champagne-gold);
            font-family: 'Aref Ruqaa', serif;
            font-size: 1.35rem;
            padding: 0.65rem 2.1rem;
            border-radius: 9999px;
            cursor: pointer;
            box-shadow: 
                0 10px 25px rgba(0, 0, 0, 0.8),
                0 0 22px rgba(243, 210, 153, 0.35),
                inset 0 1px 4px rgba(255, 225, 230, 0.35);
            animation: pulseGlow 2.4s ease-in-out infinite;
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }

        .open-cta-btn:hover, .open-cta-btn:active {
            transform: scale(1.05);
            box-shadow: 
                0 12px 30px rgba(0, 0, 0, 0.9),
                0 0 32px rgba(243, 210, 153, 0.65);
        }

        @keyframes pulseGlow {
            0%, 100% { transform: scale(0.98); box-shadow: 0 8px 20px rgba(0,0,0,0.8), 0 0 16px rgba(243, 210, 153, 0.3); }
            50% { transform: scale(1.03); box-shadow: 0 12px 28px rgba(0,0,0,0.85), 0 0 28px rgba(243, 210, 153, 0.55); }
        }

        /* طيات الظرف الأمامية (يمين، يسار، أسفل) */
        .envelope-front {
            position: absolute;
            inset: 0;
            z-index: 4;
            pointer-events: none;
            border-radius: 16px;
            overflow: hidden;
        }

        /* الطية اليسرى واليمنى */
        .envelope-front::before {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(135deg, #7d1120 0%, #470711 100%);
            clip-path: polygon(0 0, 52% 52%, 0 100%);
            border-left: 1px solid rgba(243, 210, 153, 0.4);
        }

        .envelope-front::after {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(225deg, #7d1120 0%, #470711 100%);
            clip-path: polygon(100% 0, 48% 52%, 100% 100%);
            border-right: 1px solid rgba(243, 210, 153, 0.4);
        }

        /* الطية السفلية للظرف */
        .envelope-bottom-flap {
            position: absolute;
            inset: 0;
            z-index: 5;
            background: linear-gradient(0deg, #4a0610 0%, #8c1426 100%);
            clip-path: polygon(0 100%, 50% 44%, 100% 100%);
            border-radius: 0 0 16px 16px;
            pointer-events: none;
            box-shadow: inset 0 2px 15px rgba(243, 210, 153, 0.25);
        }

        /* خط ذهبي دقيق على حافة الطية السفلية */
        .envelope-bottom-trim {
            position: absolute;
            inset: 0;
            z-index: 5;
            background: linear-gradient(90deg, transparent, rgba(243, 210, 153, 0.8), transparent);
            clip-path: polygon(0 100%, 50% 44%, 100% 100%, 98.5% 100%, 50% 46%, 1.5% 100%);
            pointer-events: none;
        }

        /* الغطاء العلوي القابل للفتح ثلاثي الأبعاد */
        .envelope-top-flap {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 62%;
            background: linear-gradient(180deg, #9e192d 0%, #590814 100%);
            clip-path: polygon(0 0, 100% 0, 50% 100%);
            transform-origin: top center;
            transition: transform 0.95s cubic-bezier(0.4, 0, 0.2, 1), z-index 0.3s step-end;
            z-index: 6;
            border-top-left-radius: 16px;
            border-top-right-radius: 16px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.7);
        }

        .envelope-wrapper.opened .envelope-top-flap {
            transform: rotateX(180deg);
            z-index: 1;
        }

        /* الختم الشمعي الفاخر بلون الحب والذهب الوردي */
        .wax-seal {
            position: absolute;
            top: 54%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 72px;
            height: 72px;
            border-radius: 50%;
            background: radial-gradient(circle at 32% 30%, #e03c56 0%, #961428 55%, #4a0510 100%);
            box-shadow: 
                0 8px 22px rgba(0, 0, 0, 0.8),
                0 0 28px rgba(243, 210, 153, 0.55),
                inset 0 2px 6px rgba(255, 215, 225, 0.55),
                inset 0 -4px 8px rgba(35, 2, 7, 0.9);
            z-index: 7;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            transition: all 0.55s cubic-bezier(0.34, 1.56, 0.64, 1);
            border: 2px solid var(--champagne-gold);
        }

        .wax-seal::before {
            content: '';
            position: absolute;
            inset: 5px;
            border-radius: 50%;
            border: 1px dashed rgba(243, 210, 153, 0.7);
        }

        .wax-seal-crown {
            font-size: 0.75rem;
            color: var(--champagne-gold);
            line-height: 1;
            margin-bottom: 1px;
            filter: drop-shadow(0 1px 2px rgba(0,0,0,0.8));
        }

        .wax-seal-text {
            font-family: 'Aref Ruqaa', serif;
            font-size: 1.45rem;
            font-weight: 700;
            color: var(--champagne-gold);
            text-shadow: 0 2px 5px rgba(45, 3, 10, 0.95);
            line-height: 1.1;
        }

        .envelope-wrapper:hover .wax-seal {
            transform: translate(-50%, -50%) scale(1.09);
            box-shadow: 0 10px 32px rgba(243, 210, 153, 0.75);
        }

        .envelope-wrapper.opened .wax-seal {
            opacity: 0;
            transform: translate(-50%, -50%) scale(1.65);
            pointer-events: none;
        }

        /* رسالة التوجيه أسفل الظرف */
        .tap-prompt {
            position: relative;
            z-index: 50;
            pointer-events: auto;
            cursor: pointer;
            margin-top: 2.3rem;
            font-family: 'Scheherazade New', serif;
            font-size: 1.35rem;
            color: var(--champagne-gold);
            letter-spacing: 0.4px;
            opacity: 0.95;
            animation: pulseGlow 2.4s ease-in-out infinite;
            transition: opacity 0.4s ease, transform 0.4s ease;
            text-shadow: 0 0 15px rgba(243, 210, 153, 0.45);
        }

        .tap-prompt.hidden-prompt {
            opacity: 0;
            transform: translateY(10px);
            pointer-events: none;
        }

        @keyframes pulseGlow {
            0%, 100% { opacity: 0.6; transform: scale(0.98); }
            50% { opacity: 1; transform: scale(1.03); }
        }

        /* بطاقة الرسالة الفاخرة المنبثقة */
        .letter-card-overlay {
            position: fixed;
            inset: 0;
            z-index: 20;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: max(1rem, env(safe-area-inset-top)) 1rem max(1rem, env(safe-area-inset-bottom));
            pointer-events: none;
            opacity: 0;
            transition: opacity 0.65s ease;
        }

        .letter-card-overlay.visible {
            pointer-events: auto;
            opacity: 1;
        }

        .letter-card {
            position: relative;
            width: 100%;
            max-width: 520px;
            max-height: 78dvh;
            overflow-y: auto;
            overflow-x: hidden;
            background:
                radial-gradient(circle at top center, rgba(158, 25, 45, 0.24) 0%, transparent 65%),
                linear-gradient(165deg, rgba(30, 10, 17, 0.98) 0%, rgba(15, 4, 8, 0.99) 100%);
            border: 1.5px solid rgba(243, 210, 153, 0.55);
            border-radius: 26px;
            padding: 2.35rem 1.65rem 2rem;
            box-shadow:
                0 35px 80px rgba(0, 0, 0, 0.96),
                0 0 50px rgba(158, 25, 45, 0.28),
                inset 0 0 35px rgba(243, 210, 153, 0.06);
            transform: translateY(48px) scale(0.95);
            opacity: 0;
            transition: transform 0.9s cubic-bezier(0.16, 1, 0.3, 1), opacity 0.8s ease;
            backdrop-filter: blur(16px);
            text-align: center;
            direction: rtl;
        }

        /* بريق ناعم بدون تمدد خارج البطاقة */
        .letter-card::before {
            content: '';
            position: absolute;
            inset: 0;
            border-radius: inherit;
            background: radial-gradient(circle at 50% 0%, rgba(243, 210, 153, 0.1), transparent 65%);
            pointer-events: none;
        }

        .letter-card-overlay.visible .letter-card {
            transform: translateY(0) scale(1);
            opacity: 1;
        }

        /* إطار زخرفي داخلي متطابق تماماً مع زوايا البطاقة */
        .letter-inner-border {
            position: absolute;
            inset: 10px;
            border: 1px solid rgba(243, 210, 153, 0.28);
            border-radius: 18px;
            pointer-events: none;
        }

        /* زوايا ذهبية زخرفية محاذية بدقة */
        .corner-ornament {
            position: absolute;
            width: 22px;
            height: 22px;
            border-color: var(--champagne-gold);
            opacity: 0.85;
            pointer-events: none;
        }
        .corner-tl { top: 16px; left: 16px; border-top: 2px solid; border-left: 2px solid; border-top-left-radius: 7px; }
        .corner-tr { top: 16px; right: 16px; border-top: 2px solid; border-right: 2px solid; border-top-right-radius: 7px; }
        .corner-bl { bottom: 16px; left: 16px; border-bottom: 2px solid; border-left: 2px solid; border-bottom-left-radius: 7px; }
        .corner-br { bottom: 16px; right: 16px; border-bottom: 2px solid; border-right: 2px solid; border-bottom-right-radius: 7px; }

        /* تنسيق النصوص داخل الرسالة بخطوط فنية ملكية */
        .calligraphy-title {
            font-family: 'Aref Ruqaa', 'Amiri', serif;
            font-size: clamp(2.1rem, 7.2vw, 2.95rem);
            font-weight: 700;
            background: linear-gradient(135deg, #fff6e5 0%, var(--champagne-gold) 45%, var(--rose-blush) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 3px 12px rgba(243, 210, 153, 0.35));
            margin: 0 auto 0.65rem;
            line-height: 1.45;
            max-width: 100%;
            overflow-wrap: break-word;
        }

        .divider-gold {
            height: 1px;
            width: min(76%, 300px);
            margin: 0.7rem auto 1.35rem;
            background: linear-gradient(90deg, transparent, rgba(243, 210, 153, 0.85), transparent);
            position: relative;
        }

        .divider-gold::after {
            content: '❦';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: #17070c;
            padding: 0 10px;
            color: var(--rose-blush);
            font-size: 1.05rem;
            line-height: 1;
        }

        .message-body {
            font-family: 'Amiri', 'Cairo', serif;
            font-size: clamp(1.22rem, 4.4vw, 1.56rem);
            line-height: 1.9;
            color: #f8e3be;
            font-weight: 400;
            text-shadow: 0 2px 8px rgba(0, 0, 0, 0.85);
            padding: 0 0.25rem;
            max-width: 100%;
            overflow-wrap: break-word;
            word-break: normal;
        }

        .message-line {
            opacity: 0;
            transform: translateY(12px);
            transition: opacity 0.85s ease, transform 0.85s cubic-bezier(0.22, 1, 0.36, 1);
            display: block;
            margin-bottom: 0.55rem;
            max-width: 100%;
        }

        .message-line.highlight-rose {
            color: var(--rose-blush);
            text-shadow: 0 0 14px rgba(255, 194, 207, 0.25);
        }

        .message-line.reveal {
            opacity: 1;
            transform: translateY(0);
        }

        .new-year-badge {
            margin-top: 1.45rem;
            padding-top: 1rem;
            border-top: 1px solid rgba(243, 210, 153, 0.25);
            font-family: 'Aref Ruqaa', 'Cairo', serif;
            font-size: clamp(1.25rem, 4.5vw, 1.55rem);
            letter-spacing: 0.8px;
            background: linear-gradient(90deg, var(--rose-blush), var(--champagne-gold), var(--rose-blush));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            opacity: 0;
            transform: scale(0.95);
            transition: all 0.9s ease;
            filter: drop-shadow(0 0 12px rgba(243, 210, 153, 0.35));
        }

        .new-year-badge.reveal {
            opacity: 1;
            transform: scale(1);
        }

        /* أزرار التحكم السفلية الأنيقة */
        .controls-bar {
            margin-top: 1.15rem;
            display: flex;
            flex-wrap: wrap;
            gap: 0.75rem;
            justify-content: center;
            width: 100%;
            max-width: 520px;
            opacity: 0;
            transform: translateY(14px);
            transition: all 0.8s ease;
        }

        .controls-bar.reveal {
            opacity: 1;
            transform: translateY(0);
        }

        .btn-gold-glass {
            background: rgba(158, 25, 45, 0.32);
            border: 1px solid rgba(243, 210, 153, 0.5);
            color: var(--champagne-gold);
            padding: 0.6rem 1.25rem;
            border-radius: 9999px;
            font-size: 0.92rem;
            font-family: 'Cairo', sans-serif;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.25s ease;
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            backdrop-filter: blur(8px);
        }

        .btn-gold-glass:hover, .btn-gold-glass:active {
            background: rgba(158, 25, 45, 0.5);
            border-color: var(--champagne-gold);
            transform: translateY(-2px);
            box-shadow: 0 5px 18px rgba(243, 210, 153, 0.28);
        }

        /* إخفاء شريط التمرير مع السماح بالتمرير عند الحاجة */
        .letter-card::-webkit-scrollbar {
            width: 4px;
        }
        .letter-card::-webkit-scrollbar-thumb {
            background: rgba(243, 210, 153, 0.35);
            border-radius: 4px;
        }
    </style>
</head>
<body>

    <!-- توهج خلفي خافت -->
    <div class="ambient-glow"></div>

    <!-- لوحة النجوم والألعاب النارية والجزيئات الذهبية -->
    <canvas id="particleCanvas"></canvas>

    <!-- المشهد الرئيسي للظرف -->
    <main class="scene-container" id="mainScene">
        <div class="envelope-wrapper" id="envelope" onclick="openEnvelope()">
            <div class="envelope-back"></div>
            <div class="envelope-lining"></div>
            <div class="envelope-front"></div>
            <div class="envelope-bottom-flap"></div>
            <div class="envelope-bottom-trim"></div>
            <div class="envelope-top-flap"></div>
            
            <!-- الختم الشمعي الفاخر -->
            <div class="wax-seal" id="waxSeal">
                <span class="wax-seal-crown">♛</span>
                <span class="wax-seal-text">نوني</span>
            </div>

            <!-- زر شفاف مسطح يغطي كامل الظرف لضمان استجابة اللمس والنقر فوراً -->
            <button type="button" class="envelope-click-shield" id="envelopeShield" onclick="openEnvelope()" aria-label="افتحي رسالة رأس السنة"></button>
        </div>

        <div class="open-action-container" id="tapPrompt">
            <button type="button" class="open-cta-btn" onclick="openEnvelope()">
                افتحي الرسالة ✨
            </button>
        </div>
    </main>

    <!-- بطاقة الرسالة السينمائية -->
    <section class="letter-card-overlay" id="letterOverlay" aria-hidden="true">
        <div class="letter-card" id="letterCard">
            <div class="letter-inner-border"></div>
            <div class="corner-ornament corner-tl"></div>
            <div class="corner-ornament corner-tr"></div>
            <div class="corner-ornament corner-bl"></div>
            <div class="corner-ornament corner-br"></div>

            <!-- عنوان الرسالة -->
            <h1 class="calligraphy-title message-line" data-delay="200">حبيبتي نوني ♥</h1>
            
            <div class="divider-gold"></div>

            <!-- نص التهنئة مقسم لأسطر متتابعة بتأثير سينمائي -->
            <div class="message-body">
                <span class="message-line" data-delay="550">كل عام وانتي بألف ألف خير</span>
                <span class="message-line highlight-rose" data-delay="950">حياتي ذي السنة الثانية واحنا مع بعض وان شاء الله ندوم</span>
                <span class="message-line" data-delay="1450">وأعايدك في كل سنوات حياتي معك</span>
                <span class="message-line highlight-rose" data-delay="1900">إن شاء الله النجاح وتحقيق الأمنيات ياربي</span>
            </div>

            <!-- تذييل السنة الجديدة -->
            <div class="new-year-badge" id="yearBadge" data-delay="2450">
                Happy New Year ✦ 2027
            </div>
        </div>

        <!-- أزرار تفاعلية إضافية -->
        <div class="controls-bar" id="controlsBar">
            <button type="button" class="btn-gold-glass" id="sparkleBtn" onclick="triggerFireworks(event)">
                <span>🎆</span>
                <span>إطلاق ألعاب نارية</span>
            </button>
            <button type="button" class="btn-gold-glass" id="replayBtn" onclick="resetEnvelope(event)">
                <span>✉️</span>
                <span>إعادة إغلاق الظرف</span>
            </button>
        </div>
    </section>

    <script>
        /**
         * نظام الرسوميات والجزيئات الذهبية والألعاب النارية
         * يعمل بسلاسة على جميع الشاشات
         */
        const canvas = document.getElementById('particleCanvas');
        const ctx = canvas.getContext('2d');

        let width, height;
        let stardust = [];
        let petals = [];
        let bursts = [];
        let isOpened = false;
        let timeouts = [];

        // ضبط أبعاد الكانفاس لتناسب الشاشة بدقة عالية
        function resizeCanvas() {
            width = canvas.width = window.innerWidth;
            height = canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resizeCanvas);
        resizeCanvas();

        // فئة غبار النجوم الذهبي المتطاير في الخلفية
        class StardustParticle {
            constructor() {
                this.reset(true);
            }

            reset(initial = false) {
                this.x = Math.random() * width;
                this.y = initial ? Math.random() * height : height + 10;
                this.size = Math.random() * 2.2 + 0.5;
                this.speedY = -(Math.random() * 0.45 + 0.15);
                this.speedX = (Math.random() - 0.5) * 0.3;
                this.alpha = Math.random() * 0.7 + 0.2;
                this.twinkleSpeed = Math.random() * 0.03 + 0.01;
                this.twinklePhase = Math.random() * Math.PI * 2;
                this.color = Math.random() > 0.35 ? '243, 210, 153' : '255, 182, 193';
            }

            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                this.twinklePhase += this.twinkleSpeed;

                if (this.y < -10 || this.x < -10 || this.x > width + 10) {
                    this.reset();
                }
            }

            draw() {
                const currentAlpha = this.alpha * (0.6 + 0.4 * Math.sin(this.twinklePhase));
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fillStyle = `rgba(${this.color}, ${currentAlpha})`;
                ctx.shadowBlur = 8;
                ctx.shadowColor = `rgba(${this.color}, 0.8)`;
                ctx.fill();
                ctx.shadowBlur = 0;
            }
        }

        // فئة بتلات الورد المخملية المتساقطة برقة
        class RosePetal {
            constructor() {
                this.reset(true);
            }

            reset(initial = false) {
                this.x = Math.random() * width;
                this.y = initial ? Math.random() * height : -20;
                this.size = Math.random() * 6 + 4;
                this.speedY = Math.random() * 0.75 + 0.35;
                this.speedX = (Math.random() - 0.5) * 0.6;
                this.angle = Math.random() * Math.PI * 2;
                this.spin = (Math.random() - 0.5) * 0.025;
                this.swayPhase = Math.random() * Math.PI * 2;
                this.alpha = Math.random() * 0.45 + 0.2;
                this.color = Math.random() > 0.5 ? '190, 35, 65' : '240, 145, 165';
            }

            update() {
                this.swayPhase += 0.02;
                this.x += this.speedX + Math.sin(this.swayPhase) * 0.4;
                this.y += this.speedY;
                this.angle += this.spin;

                if (this.y > height + 20) {
                    this.reset();
                }
            }

            draw() {
                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.rotate(this.angle);
                ctx.beginPath();
                ctx.moveTo(0, -this.size);
                ctx.bezierCurveTo(this.size, -this.size, this.size, this.size, 0, this.size);
                ctx.bezierCurveTo(-this.size, this.size, -this.size, -this.size, 0, -this.size);
                ctx.fillStyle = `rgba(${this.color}, ${this.alpha})`;
                ctx.fill();
                ctx.restore();
            }
        }

        // فئة شرارات الألعاب النارية والانفجار الذهبي عند فتح الظرف
        class SparkBurst {
            constructor(x, y, count = 45, spread = 5.5) {
                this.particles = [];
                const palette = [
                    '243, 210, 153',
                    '255, 182, 193',
                    '255, 232, 185',
                    '255, 255, 255',
                    '225, 130, 150'
                ];

                for (let i = 0; i < count; i++) {
                    const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.3;
                    const velocity = Math.random() * spread + 1.2;
                    this.particles.push({
                        x: x,
                        y: y,
                        vx: Math.cos(angle) * velocity,
                        vy: Math.sin(angle) * velocity,
                        size: Math.random() * 2.6 + 1,
                        alpha: 1,
                        decay: Math.random() * 0.016 + 0.012,
                        gravity: 0.045,
                        color: palette[Math.floor(Math.random() * palette.length)]
                    });
                }
            }

            update() {
                this.particles.forEach(p => {
                    p.vx *= 0.96;
                    p.vy *= 0.96;
                    p.vy += p.gravity;
                    p.x += p.vx;
                    p.y += p.vy;
                    p.alpha -= p.decay;
                });
                this.particles = this.particles.filter(p => p.alpha > 0);
            }

            draw() {
                this.particles.forEach(p => {
                    ctx.beginPath();
                    ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(${p.color}, ${p.alpha})`;
                    ctx.shadowBlur = 10;
                    ctx.shadowColor = `rgba(${p.color}, 0.9)`;
                    ctx.fill();
                    ctx.shadowBlur = 0;
                });
            }
        }

        // تهيئة النجوم الخلفية وبتلات الورد
        const particleCount = Math.min(75, Math.floor((width * height) / 11000));
        for (let i = 0; i < particleCount; i++) {
            stardust.push(new StardustParticle());
        }
        for (let i = 0; i < 18; i++) {
            petals.push(new RosePetal());
        }

        // حلقة التحريك المستمرة
        function animate() {
            ctx.clearRect(0, 0, width, height);

            petals.forEach(petal => {
                petal.update();
                petal.draw();
            });

            stardust.forEach(p => {
                p.update();
                p.draw();
            });

            bursts.forEach(b => {
                b.update();
                b.draw();
            });
            bursts = bursts.filter(b => b.particles.length > 0);

            // إطلاق ألعاب نارية خفيفة عشوائية بعد فتح الرسالة
            if (isOpened && Math.random() < 0.018) {
                const rx = width * (0.15 + Math.random() * 0.7);
                const ry = height * (0.12 + Math.random() * 0.45);
                bursts.push(new SparkBurst(rx, ry, 32, 4.2));
            }

            requestAnimationFrame(animate);
        }
        animate();

        /**
         * التحكم في حركة فتح الظرف وإظهار الرسالة بتسلسل سينمائي
         */
        const envelope = document.getElementById('envelope');
        const tapPrompt = document.getElementById('tapPrompt');
        const letterOverlay = document.getElementById('letterOverlay');
        const messageLines = document.querySelectorAll('.message-line');
        const yearBadge = document.getElementById('yearBadge');
        const controlsBar = document.getElementById('controlsBar');
        const sparkleBtn = document.getElementById('sparkleBtn');
        const replayBtn = document.getElementById('replayBtn');

        function clearAllTimeouts() {
            timeouts.forEach(id => clearTimeout(id));
            timeouts = [];
        }

        window.openEnvelope = function() {
            if (isOpened) return;
            isOpened = true;
            clearAllTimeouts();

            // 1. فتح الغطاء وكسر الختم الشمعي
            envelope.classList.add('opened');
            tapPrompt.classList.add('hidden-prompt');

            // 2. انفجار شرارات ذهبية من موقع الختم
            const rect = envelope.getBoundingClientRect();
            const centerX = rect.left + rect.width / 2;
            const centerY = rect.top + rect.height / 2;
            bursts.push(new SparkBurst(centerX, centerY, 70, 7.5));

            // 3. ظهور بطاقة الرسالة بعد ارتفاع غطاء الظرف
            const t1 = setTimeout(() => {
                letterOverlay.classList.add('visible');
                letterOverlay.setAttribute('aria-hidden', 'false');
                
                // شرارات احتفالية إضافية حول البطاقة
                bursts.push(new SparkBurst(width * 0.25, height * 0.25, 35, 4.5));
                bursts.push(new SparkBurst(width * 0.75, height * 0.25, 35, 4.5));
            }, 600);
            timeouts.push(t1);

            // 4. إظهار سطور الرسالة واحداً تلو الآخر بنعومة
            messageLines.forEach(line => {
                const delay = parseInt(line.getAttribute('data-delay') || '0', 10) + 600;
                const tid = setTimeout(() => {
                    line.classList.add('reveal');
                }, delay);
                timeouts.push(tid);
            });

            // 5. إظهار تهنئة السنة الجديدة وأزرار التحكم
            const badgeDelay = parseInt(yearBadge.getAttribute('data-delay') || '2600', 10) + 600;
            const tBadge = setTimeout(() => {
                yearBadge.classList.add('reveal');
                bursts.push(new SparkBurst(width * 0.5, height * 0.2, 50, 5.5));
            }, badgeDelay);
            timeouts.push(tBadge);

            const tControls = setTimeout(() => {
                controlsBar.classList.add('reveal');
            }, badgeDelay + 500);
            timeouts.push(tControls);
        };

        window.resetEnvelope = function(e) {
            if (e) e.stopPropagation();
            clearAllTimeouts();
            isOpened = false;

            // إخفاء البطاقة والأسطر
            letterOverlay.classList.remove('visible');
            letterOverlay.setAttribute('aria-hidden', 'true');
            controlsBar.classList.remove('reveal');
            yearBadge.classList.remove('reveal');
            messageLines.forEach(line => line.classList.remove('reveal'));

            // إعادة إغلاق الظرف وإظهار زر الفتح
            const tReset = setTimeout(() => {
                envelope.classList.remove('opened');
                tapPrompt.classList.remove('hidden-prompt');
            }, 350);
            timeouts.push(tReset);
        };

        window.triggerFireworks = function(e) {
            if (e) e.stopPropagation();
            for (let i = 0; i < 3; i++) {
                setTimeout(() => {
                    const rx = width * (0.2 + Math.random() * 0.6);
                    const ry = height * (0.15 + Math.random() * 0.4);
                    bursts.push(new SparkBurst(rx, ry, 45, 5.8));
                }, i * 220);
            }
        };

        // إطلاق شرارات لطيفة عند لمس أي مكان في الشاشة بعد فتح الرسالة
        document.addEventListener('click', (e) => {
            if (isOpened && !e.target.closest('button')) {
                bursts.push(new SparkBurst(e.clientX, e.clientY, 25, 3.8));
            }
        });
    </script>
</body>
</html>
