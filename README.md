<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>كل عام وانتي بخير نوني ❤️</title>
    <!-- استيراد خطوط عربية جميلة -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;800&family=Marhey:wght@600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #050508;
            color: #fff;
            font-family: 'Cairo', sans-serif;
            height: 100vh;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        /* كانفاس الألعاب النارية */
        #fireworks {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
            pointer-events: none;
        }

        /* حاوية الظرف القلب */
        .heart-wrapper {
            position: relative;
            z-index: 10;
            display: flex;
            flex-direction: column;
            align-items: center;
            cursor: pointer;
            transition: transform 0.5s ease, opacity 0.5s ease;
        }

        .heart-wrapper.hidden {
            opacity: 0;
            transform: scale(0.2);
            pointer-events: none;
        }

        /* رسم القلب */
        .heart {
            position: relative;
            width: 140px;
            height: 125px;
            animation: heartbeat 1.3s infinite;
            filter: drop-shadow(0 0 25px rgba(255, 20, 80, 0.8));
        }

        .heart::before,
        .heart::after {
            content: "";
            position: absolute;
            top: 0;
            width: 72px;
            height: 115px;
            border-radius: 50px 50px 0 0;
            background: linear-gradient(135deg, #ff2a6d, #d90429);
        }

        .heart::before {
            left: 70px;
            transform: rotate(-45deg);
            transform-origin: 0 100%;
        }

        .heart::after {
            left: 0;
            transform: rotate(45deg);
            transform-origin: 100% 100%;
        }

        /* خط الظرف داخل القلب */
        .envelope-flap {
            position: absolute;
            top: 25px;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 0;
            border-left: 45px solid transparent;
            border-right: 45px solid transparent;
            border-top: 35px solid rgba(255, 255, 255, 0.35);
            z-index: 5;
        }

        .tap-text {
            margin-top: 30px;
            font-family: 'Marhey', cursive;
            font-size: 1.3rem;
            color: #ff85a1;
            text-shadow: 0 0 10px rgba(255, 133, 161, 0.6);
            animation: fadeText 1.5s infinite alternate;
        }

        @keyframes heartbeat {
            0% { transform: scale(1); }
            15% { transform: scale(1.15); }
            30% { transform: scale(1); }
            45% { transform: scale(1.15); }
            70% { transform: scale(1); }
        }

        @keyframes fadeText {
            from { opacity: 0.5; transform: translateY(0); }
            to { opacity: 1; transform: translateY(-5px); }
        }

        /* بطاقة الرسالة بأسلوب هيلو كيتي */
        .kitty-card {
            position: fixed;
            z-index: 20;
            width: 90%;
            max-width: 480px;
            background: #ffffff;
            border: 6px solid #ff69b4;
            border-radius: 35px;
            padding: 55px 25px 35px;
            text-align: center;
            box-shadow: 0 0 40px rgba(255, 105, 180, 0.8), inset 0 0 20px #ffe6f2;
            transform: scale(0) translateY(50px);
            opacity: 0;
            transition: all 0.8s cubic-bezier(0.34, 1.56, 0.64, 1);
            pointer-events: none;
        }

        .kitty-card.show {
            transform: scale(1) translateY(0);
            opacity: 1;
            pointer-events: auto;
        }

        /* فيونكة هيلو كيتي أعلى البطاقة */
        .kitty-bow {
            position: absolute;
            top: -32px;
            left: 50%;
            transform: translateX(-50%);
            width: 110px;
            height: 60px;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .bow-left, .bow-right {
            width: 45px;
            height: 45px;
            background: #ff1493;
            border: 4px solid #222;
            border-radius: 50% 40% 40% 50%;
        }

        .bow-right {
            border-radius: 40% 50% 50% 40%;
        }

        .bow-center {
            position: absolute;
            width: 26px;
            height: 26px;
            background: #ff1493;
            border: 4px solid #222;
            border-radius: 50%;
            z-index: 2;
        }

        /* آذان القطة */
        .kitty-ear-left, .kitty-ear-right {
            position: absolute;
            top: -22px;
            width: 40px;
            height: 40px;
            background: #fff;
            border-top: 6px solid #ff69b4;
            border-left: 6px solid #ff69b4;
            z-index: -1;
        }

        .kitty-ear-left {
            left: 35px;
            transform: rotate(25deg);
            border-radius: 10px 0 0 0;
        }

        .kitty-ear-right {
            right: 35px;
            transform: rotate(65deg);
            border-radius: 10px 0 0 0;
        }

        .card-header {
            font-family: 'Marhey', cursive;
            color: #ff1493;
            font-size: 1.5rem;
            margin-bottom: 15px;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 8px;
        }

        .message-text {
            font-family: 'Marhey', cursive;
            font-size: 1.25rem;
            line-height: 1.9;
            color: #d61c6c;
            background: #fff0f6;
            padding: 20px;
            border-radius: 20px;
            border: 2px dashed #ff85c0;
            box-shadow: 0 4px 15px rgba(255, 105, 180, 0.15);
        }

        .whiskers {
            margin-top: 18px;
            font-size: 1.4rem;
            color: #ff69b4;
            letter-spacing: 5
