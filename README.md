<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>حبيبتي نوني ✨ Happy New Year 2027</title>

    <!-- خطوط عربية فاخرة -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Aref+Ruqaa:wght@400;700&family=Cairo:wght@500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --night-black: #070204;
            --velvet-dark: #1d050c;
            --love-crimson: #7a1122;
            --love-ruby: #a81c33;
            --champagne-gold: #f5d69c;
            --gold-border: rgba(245, 214, 156, 0.55);
            --rose-blush: #ffc4d1;
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100dvh;
            overflow: hidden;
            background: radial-gradient(circle at 50% 35%, var(--velvet-dark) 0%, var(--night-black) 78%);
            color: #fff5e6;
            font-family: 'Cairo', 'Amiri', sans-serif;
            user-select: none;
        }

        /* توهج خلفي ناعم */
        .ambient-layer {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 1;
            background:
                radial-gradient(circle at 50% 45%, rgba(168, 28, 51, 0.22) 0%, transparent 60%),
                radial-gradient(circle at 18% 85%, rgba(245, 214, 156, 0.08) 0%, transparent 45%),
                radial-gradient(circle at 82% 15%, rgba(255, 196, 209, 0.08) 0%, transparent 45%);
        }

        /* لوحة النجوم والبتلات والألعاب النارية */
        #fxCanvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 2;
        }

        /* مشهد الظرف */
        .envelope-stage {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
            perspective: 1400px;
            transition: opacity 0.6s ease, transform 0.7s ease;
        }

        .envelope-stage.hidden-stage {
            opacity: 0;
            transform: scale(0.92) translateY(35px);
            pointer-events: none;
        }

        .envelope-box {
            position: relative;
            width: min(88vw, 370px);
            height: min(58vw, 240px);
            border-radius: 18px;
            background: linear-gradient(160deg, #5e0b18 0%, #2d040b 100%);
            border: 1.5px solid var(--gold-border);
            box-shadow:
                0 25px 60px rgba(0, 0, 0, 0.85),
                0 0 36px rgba(168, 28, 51, 0.35);
            animation: floatEnvelope 3.8s ease-in-out infinite;
            cursor: pointer;
        }

        @keyframes floatEnvelope {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-9px); }
        }

        /* الطيات الأمامية للظرف */
        .flap-left, .flap-right, .flap-bottom {
            position: absolute;
            inset: 0;
            pointer-events: none;
            border-radius: 18px;
        }

        .flap-left {
            background: linear-gradient(135deg, #8b1428 0%, #4d0712 100%);
            clip-path: polygon(0 0, 52% 52%, 0 100%);
            z-index: 3;
        }

        .flap-right {
            background: linear-gradient(225deg, #8b1428 0%, #4d0712 100%);
            clip-path: polygon(100% 0, 48% 52%, 100% 100%);
            z-index: 3;
        }

        .flap-bottom {
            background: linear-gradient(0deg, #43050f 0%, #99172d 100%);
            clip-path: polygon(0 100%, 50% 44%, 100% 100%);
            z-index: 4;
            box-shadow: inset 0 2px 12px rgba(245, 214, 156, 0.25);
        }

        /* الغطاء العلوي ثلاثي الأبعاد */
        .flap-top {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 62%;
            background: linear-gradient(180deg, #b51f38 0%, #5c0916 100%);
            clip-path: polygon(0 0, 100% 0, 50% 100%);
            transform-origin: top center;
            transition: transform 0.85s cubic-bezier(0.22, 1, 0.36, 1);
            z-index: 5;
            border-top-left-radius: 18px;
            border-top-right-radius: 18px;
        }

        .envelope-box.opening .flap-top {
            transform: rotateX(175deg);
        }

        /* الختم الشمعي */
        .wax-seal {
            position: absolute;
            top: 54%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 74px;
            height: 74px;
            border-radius: 50%;
            z-index: 6;
            background: radial-gradient(circle at 30% 30%, #e5435f 0%, #961429 60%, #490510 100%);
            border: 2px solid var(--champagne-gold);
            box-shadow:
                0 8px 22px rgba(0, 0, 0, 0.75),
                0 0 26px rgba(245, 214, 156, 0.45);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            transition: transform 0.45s ease, opacity 0.45s ease;
        }

        .envelope-box.opening .wax-seal {
            opacity: 0;
            transform: translate(-50%, -50%) scale(1.5);
        }

        .wax-crown {
            font-size: 0.75rem;
            color: var(--champagne-gold);
            line-height: 1;
        }

        .wax-name {
            font-family: 'Aref Ruqaa', serif;
            font-size: 1.45rem;
            font-weight: 700;
            color: var(--champagne-gold);
            line-height: 1.1;
        }

        /* زر فتح الرسالة */
        .open-btn {
            margin-top: 2rem;
            padding: 0.75rem 2.2rem;
            border-radius: 999px;
            border: 1.5px solid var(--champagne-gold);
            background: linear-gradient(135deg, var(--love-ruby) 0%, #4e0712 100%);
            color: var(--champagne-gold);
            font-family: 'Aref Ruqaa', serif;
            font-size: 1.35rem;
            cursor: pointer;
            box-shadow: 0 10px 28px rgba(0, 0, 0, 0.75), 0 0 22px rgba(245, 214, 156, 0.35);
            transition: transform 0.25s ease, box-shadow 0.25s ease;
        }

        .open-btn:hover, .open-btn:active {
            transform: scale(1.05);
            box-shadow: 0 12px 32px rgba(0, 0, 0, 0.85), 0 0 32px rgba(245, 214, 156, 0.6);
        }

        /* طبقة بطاقة الرسالة */
        .card-layer {
            position: fixed;
            inset: 0;
            z-index: 20;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: max(1rem, env(safe-area-inset-top)) 1rem max(1rem, env(safe-area-inset-bottom));
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.65s ease;
        }

        .card-layer.active {
            opacity: 1;
            pointer-events: auto;
        }

        .letter-card {
            position: relative;
            width: 100%;
            max-width: 540px;
            max-height: 78dvh;
            overflow-y: auto;
            overflow-x: hidden;
            border-radius: 26px;
            padding: 2.2rem 1.5rem 1.9rem;
            text-align: center;
            background:
                radial-gradient(circle at top center, rgba(168, 28, 51, 0.25) 0%, transparent 65%),
                linear-gradient(165deg, rgba(31, 9, 17, 0.98) 0%, rgba(14, 4, 8, 0.99) 100%);
            border: 1.5px solid var(--gold-border);
            box-shadow:
                0 30px 75px rgba(0, 0, 0, 0.95),
                0 0 45px rgba(168, 28, 51, 0.25),
                inset 0 0 30px rgba(245, 214, 156, 0.06);
            transform: translateY(36px) scale(0.96);
            transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .card-layer.active .letter-card {
            transform: translateY(0) scale(1);
        }

        .card-frame {
            position: absolute;
            inset: 10px;
            border: 1px solid rgba(245, 214, 156, 0.26);
            border-radius: 18px;
            pointer-events: none;
        }

        .card-title {
            font-family: 'Aref Ruqaa', serif;
            font-size: clamp(2.1rem, 7vw, 2.9rem);
            font-weight: 700;
            margin: 0 0 0.6rem;
            background: linear-gradient(135deg, #fff8eb 0%, var(--champagne-gold) 50%, var(--rose-blush) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            overflow-wrap: break-word;
        }

        .gold-divider {
            width: min(74%, 280px);
            height: 1px;
            margin: 0.7rem auto 1.35rem;
            background: linear-gradient(90deg, transparent, rgba(245, 214, 156, 0.85), transparent);
            position: relative;
        }

        .gold-divider::after {
            content: '❦';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: #17060b;
            padding: 0 10px;
            color: var(--rose-blush);
            font-size: 1rem;
        }

        .card-message {
            font-family: 'Amiri', serif;
            font-size: clamp(1.25rem, 4.4vw, 1.58rem);
            line-height: 1.95;
            color: #fae6c3;
            overflow-wrap: break-word;
            word-break: normal;
        }

        .line-item {
            display: block;
            opacity: 0;
            transform: translateY(10px);
            margin-bottom: 0.5rem;
            transition: opacity 0.75s ease, transform 0.75s ease;
        }

        .line-item.rose {
            color: var(--rose-blush);
        }

        .line-item.show {
            opacity: 1;
            transform: translateY(0);
        }

        .year-footer {
            margin-top: 1.35rem;
            padding-top: 0.95rem;
            border-top: 1px solid rgba(245, 214, 156, 0.25);
            font-family: 'Aref Ruqaa', serif;
            font-size: clamp(1.25rem, 4.5vw, 1.55rem);
            color: var(--champagne-gold);
            opacity: 0;
            transition: opacity 0.8s ease;
        }

        .year-footer.show {
            opacity: 1;
        }

        /* أزرار التحكم */
        .actions-row {
            margin-top: 1rem;
            width: 100%;
            max-width: 540px;
            display: flex;
            flex-wrap: wrap;
            gap: 0.65rem;
            justify-content: center;
            opacity: 0;
            transform: translateY(12px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }

        .actions-row.show {
            opacity: 1;
            transform: translateY(0);
        }

        .action-btn {
            background: rgba(122, 17, 34, 0.36);
            border: 1px solid rgba(245, 214, 156, 0.55);
            color: var(--champagne-gold);
            padding: 0.58rem 1.15rem;
            border-radius: 999px;
            font-family: 'Cairo', sans-serif;
            font-size: 0.9rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.25s ease;
        }

        .action-btn:hover, .action-btn:active {
            background: rgba(168, 28, 51, 0.55);
            transform: translateY(-2px);
        }

        /* رسالة تأكيد النسخ وملاحظة المشاركة */
        .toast-box {
            position: fixed;
            bottom: 1.2rem;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            z-index: 60;
            background: rgba(25, 7, 13, 0.95);
            border: 1px solid var(--champagne-gold);
            color: var(--champagne-gold);
            padding: 0.6rem 1.3rem;
            border-radius: 999px;
            font-size: 0.9rem;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.35s ease, transform 0.35s ease;
            max-width: 92vw;
            text-align: center;
        }

        .toast-box.visible {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        .share-note {
            margin-top: 0.75rem;
            font-size: 0.82rem;
            color: rgba(250, 230, 195, 0.78);
            max-width: 520px;
            text-align: center;
            line-height: 1.6;
        }
    </style>
</head>
<body>
    <div class="ambient-layer"></div>
    <canvas id="fxCanvas"></canvas>

    <!-- مشهد الظرف -->
    <main class="envelope-stage" id="envelopeStage">
        <div class="envelope-box" id="envelopeBox" role="button" tabindex="0" aria-label="افتحي ظرف التهنئة">
            <div class="flap-left"></div>
            <div class="flap-right"></div>
            <div class="flap-bottom"></div>
            <div class="flap-top"></div>
            <div class="wax-seal">
                <span class="wax-crown">♛</span>
                <span class="wax-name">نوني</span>
            </div>
        </div>
        <button type="button" class="open-btn" id="openBtn">افتحي الرسالة ✨</button>
    </main>

    <!-- بطاقة الرسالة -->
    <section class="card-layer" id="cardLayer" aria-hidden="true">
        <article class="letter-card">
            <div class="card-frame"></div>
            <h1 class="card-title line-item" data-delay="150">حبيبتي نوني ♥</h1>
            <div class="gold-divider"></div>
            <div class="card-message">
                <span class="line-item" data-delay="500">كل عام وانتي بألف ألف خير</span>
                <span class="line-item rose" data-delay="950">حياتي ذي السنة الثانية واحنا مع بعض وان شاءالله ندوم</span>
                <span class="line-item" data-delay="1450">وأعايدك في كل سنوات حياتي معك</span>
                <span class="line-item rose" data-delay="1900">ان شاءالله النجاح وتحقيق الامنيات ياربي</span>
            </div>
            <div class="year-footer" id="yearFooter" data-delay="2400">Happy New Year 2027</div>
        </article>

        <div class="actions-row" id="actionsRow">
            <button type="button" class="action-btn" id="fireworksBtn">🎆 إطلاق ألعاب نارية</button>
            <button type="button" class="action-btn" id="copyBtn">📋 نسخ التهنئة</button>
            <button type="button" class="action-btn" id="closeBtn">✉️ إعادة إغلاق الظرف</button>
        </div>

        <p class="share-note">
            لمشاركة الهدية كرابط يفتح عند نوني: ارفع هذا الملف (<code>index.html</code>) على Netlify Drop أو GitHub Pages وأرسل لها الرابط.
        </p>
    </section>

    <div class="toast-box" id="toastBox"></div>

    <script>
        (function () {
            const canvas = document.getElementById('fxCanvas');
            const ctx = canvas.getContext('2d');
            let width = window.innerWidth;
            let height = window.innerHeight;

            function resize() {
                width = canvas.width = window.innerWidth;
                height = canvas.height = window.innerHeight;
            }
            window.addEventListener('resize', resize);
            resize();

            const stars = Array.from({ length: 65 }, () => ({
                x: Math.random() * width,
                y: Math.random() * height,
                r: Math.random() * 1.9 + 0.5,
                phase: Math.random() * Math.PI * 2,
                speedY: -(Math.random() * 0.35 + 0.12),
                color: Math.random() > 0.35 ? '245, 214, 156' : '255, 196, 209'
            }));

            const petals = Array.from({ length: 16 }, () => ({
                x: Math.random() * width,
                y: Math.random() * height,
                size: Math.random() * 5 + 3.5,
                speedY: Math.random() * 0.7 + 0.3,
                angle: Math.random() * Math.PI * 2,
                spin: (Math.random() - 0.5) * 0.025,
                color: Math.random() > 0.5 ? '185, 32, 62' : '240, 145, 165'
            }));

            let bursts = [];
            let isOpened = false;
            let timers = [];

            function spawnBurst(x, y, count = 48, power = 5.5) {
                const palette = ['245, 214, 156', '255, 196, 209', '255, 240, 200', '255, 255, 255'];
                const particles = [];
                for (let i = 0; i < count; i++) {
                    const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.25;
                    const speed = Math.random() * power + 1.2;
                    particles.push({
                        x, y,
                        vx: Math.cos(angle) * speed,
                        vy: Math.sin(angle) * speed,
                        r: Math.random() * 2.4 + 0.9,
                        alpha: 1,
                        decay: Math.random() * 0.016 + 0.012,
                        color: palette[Math.floor(Math.random() * palette.length)]
                    });
                }
                bursts.push(particles);
            }

            function renderFx() {
                ctx.clearRect(0, 0, width, height);

                for (const p of petals) {
                    p.y += p.speedY;
                    p.x += Math.sin(p.angle) * 0.35;
                    p.angle += p.spin;
                    if (p.y > height + 20) {
                        p.y = -20;
                        p.x = Math.random() * width;
                    }
                    ctx.save();
                    ctx.translate(p.x, p.y);
                    ctx.rotate(p.angle);
                    ctx.beginPath();
                    ctx.ellipse(0, 0, p.size * 0.65, p.size, 0, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(${p.color}, 0.35)`;
                    ctx.fill();
                    ctx.restore();
                }

                for (const s of stars) {
                    s.y += s.speedY;
                    s.phase += 0.03;
                    if (s.y < -10) {
                        s.y = height + 10;
                        s.x = Math.random() * width;
                    }
                    const alpha = 0.25 + 0.6 * (0.5 + 0.5 * Math.sin(s.phase));
                    ctx.beginPath();
                    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(${s.color}, ${alpha})`;
                    ctx.fill();
                }

                const nextBursts = [];
                for (const group of bursts) {
                    const alive = [];
                    for (const pt of group) {
                        pt.vx *= 0.96;
                        pt.vy = pt.vy * 0.96 + 0.045;
                        pt.x += pt.vx;
                        pt.y += pt.vy;
                        pt.alpha -= pt.decay;
                        if (pt.alpha > 0) {
                            ctx.beginPath();
                            ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2);
                            ctx.fillStyle = `rgba(${pt.color}, ${pt.alpha})`;
                            ctx.fill();
                            alive.push(pt);
                        }
                    }
                    if (alive.length) nextBursts.push(alive);
                }
                bursts = nextBursts;

                if (isOpened && Math.random() < 0.018) {
                    spawnBurst(width * (0.2 + Math.random() * 0.6), height * (0.15 + Math.random() * 0.38), 32, 4.2);
                }

                requestAnimationFrame(renderFx);
            }
            renderFx();

            const envelopeStage = document.getElementById('envelopeStage');
            const envelopeBox = document.getElementById('envelopeBox');
            const openBtn = document.getElementById('openBtn');
            const cardLayer = document.getElementById('cardLayer');
            const lineItems = Array.from(document.querySelectorAll('.line-item'));
            const yearFooter = document.getElementById('yearFooter');
            const actionsRow = document.getElementById('actionsRow');
            const fireworksBtn = document.getElementById('fireworksBtn');
            const copyBtn = document.getElementById('copyBtn');
            const closeBtn = document.getElementById('closeBtn');
            const toastBox = document.getElementById('toastBox');

            function showToast(msg) {
                toastBox.textContent = msg;
                toastBox.classList.add('visible');
                clearTimeout(showToast._t);
                showToast._t = setTimeout(() => toastBox.classList.remove('visible'), 2600);
            }

            function clearTimers() {
                timers.forEach((id) => clearTimeout(id));
                timers = [];
            }

            function openCard() {
                if (isOpened) return;
                isOpened = true;
                clearTimers();

                envelopeBox.classList.add('opening');
                const rect = envelopeBox.getBoundingClientRect();
                spawnBurst(rect.left + rect.width / 2, rect.top + rect.height / 2, 68, 7.2);

                timers.push(setTimeout(() => {
                    envelopeStage.classList.add('hidden-stage');
                    cardLayer.classList.add('active');
                    cardLayer.setAttribute('aria-hidden', 'false');
                    spawnBurst(width * 0.25, height * 0.25, 36, 4.6);
                    spawnBurst(width * 0.75, height * 0.25, 36, 4.6);
                }, 550));

                lineItems.forEach((el) => {
                    const delay = parseInt(el.dataset.delay || '0', 10) + 550;
                    timers.push(setTimeout(() => el.classList.add('show'), delay));
                });

                const footerDelay = parseInt(yearFooter.dataset.delay || '2400', 10) + 550;
                timers.push(setTimeout(() => {
                    yearFooter.classList.add('show');
                    spawnBurst(width * 0.5, height * 0.2, 52, 5.5);
                }, footerDelay));

                timers.push(setTimeout(() => actionsRow.classList.add('show'), footerDelay + 450));
            }

            function closeCard() {
                isOpened = false;
                clearTimers();

                cardLayer.classList.remove('active');
                cardLayer.setAttribute('aria-hidden', 'true');
                actionsRow.classList.remove('show');
                yearFooter.classList.remove('show');
                lineItems.forEach((el) => el.classList.remove('show'));

                timers.push(setTimeout(() => {
                    envelopeStage.classList.remove('hidden-stage');
                    envelopeBox.classList.remove('opening');
                }, 320));
            }

            envelopeBox.addEventListener('click', openCard);
            envelopeBox.addEventListener('keydown', (e) => {
                if (e.key === 'Enter' || e.key === ' ') {
                    e.preventDefault();
                    openCard();
                }
            });
            openBtn.addEventListener('click', openCard);
            closeBtn.addEventListener('click', closeCard);

            fireworksBtn.addEventListener('click', () => {
                for (let i = 0; i < 3; i++) {
                    setTimeout(() => {
                        spawnBurst(width * (0.2 + Math.random() * 0.6), height * (0.15 + Math.random() * 0.35), 46, 5.8);
                    }, i * 220);
                }
            });

            copyBtn.addEventListener('click', () => {
                const text =
                    'حبيبتي نوني ♥\n' +
                    'كل عام وانتي بألف ألف خير حياتي ذي السنة الثانية واحنا مع بعض وان شاءالله ندوم وأعايدك في كل سنوات حياتي معك ان شاءالله النجاح وتحقيق الامنيات ياربي\n' +
                    'Happy New Year 2027';

                const temp = document.createElement('textarea');
                temp.value = text;
                temp.setAttribute('readonly', '');
                temp.style.position = 'fixed';
                temp.style.opacity = '0';
                document.body.appendChild(temp);
                temp.select();
                try {
                    document.execCommand('copy');
                    showToast('تم نسخ التهنئة بنجاح ✨');
                } catch (_) {
                    showToast('تعذر النسخ تلقائياً، يمكنك تحديد النص يدوياً');
                }
                document.body.removeChild(temp);
            });

            document.addEventListener('click', (e) => {
                if (isOpened && !e.target.closest('button')) {
                    spawnBurst(e.clientX, e.clientY, 24, 3.6);
                }
            });
        })();
    </script>
</body>
</html>
