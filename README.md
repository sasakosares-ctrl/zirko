<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZirkoRaiders</title>
<style>
body {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;
    background: #000;
    color: #fff;
}
header {
    position: fixed;
    width: 100%;
    background: rgba(0,0,0,0.8);
    backdrop-filter: blur(10px);
    padding: 15px;
    text-align: center;
    z-index: 1000;
}
header h2 {letter-spacing:2px;}
section {
    padding: 120px 20px;
    text-align: center;
}
.hero {
    height: 100vh;
    background: url('https://images.unsplash.com/photo-1558981403-c5f9899a28bc') center/cover no-repeat;
    display: flex;
    flex-direction: column;
    justify-content: center;
}
h1 {
    font-size: 60px;
    margin-bottom: 10px;
}
p {
    max-width: 900px;
    margin: auto;
    font-size: 18px;
    line-height: 1.7;
}
.img-block {
    margin: 50px 0;
}
.img-block img {
    width: 85%;
    border-radius: 20px;
    box-shadow: 0 20px 50px rgba(0,0,0,0.6);
}
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 40px;
}
.card {
    background: #111;
    padding: 20px;
    border-radius: 20px;
}
footer {
    padding: 40px;
    text-align: center;
    background: #111;
}
</style>
</head>
<body>

<header>
    <h2>ZirkoRaiders</h2>
</header>

<section class="hero">
    <h1>Світ мотоциклів</h1>
    <p>Швидкість. Свобода. Адреналін. Це більше ніж транспорт — це стиль життя.</p>
</section>

<section>
    <h1>Історія мотоциклів</h1>
    <p>
    Перші мотоцикли з’явилися ще в XIX столітті. Вони були простими механізмами,
    схожими на велосипеди з двигуном. З того часу технології розвивалися неймовірно швидко.
    Сьогодні мотоцикли оснащені електронікою, системами безпеки та потужними двигунами.
    
    Мотоцикли стали символом свободи. Вони дозволяють відчути дорогу по-іншому —
    без бар’єрів, без обмежень, лише ти і швидкість.
    </p>

    <div class="img-block">
        <img src="https://images.unsplash.com/photo-1511994298241-608e28f14fde">
    </div>
</section>

<section>
    <h1>Типи мотоциклів</h1>
    <div class="grid">
        <div class="card">
            <h3>Спортбайки</h3>
            <p>Створені для швидкості та треку. Аеродинаміка і потужність — їх головна сила.</p>
        </div>
        <div class="card">
            <h3>Чоппери</h3>
            <p>Класичний стиль і комфорт. Ідеальні для довгих подорожей.</p>
        </div>
        <div class="card">
            <h3>Ендуро</h3>
            <p>Для бездоріжжя та пригод. Витривалі та універсальні.</p>
        </div>
        <div class="card">
            <h3>Нейкеди</h3>
            <p>Мінімалізм і універсальність для міста та траси.</p>
        </div>
    </div>

    <div class="img-block">
        <img src="https://images.unsplash.com/photo-1502877338535-766e1452684a">
    </div>
</section>

<section>
    <h1>Цікаві факти</h1>
    <p>
    • Найшвидші мотоцикли можуть перевищувати 400 км/год.
    • У багатьох країнах мотоцикли — основний транспорт.
    • Існують електричні байки, які не поступаються бензиновим.
    • Деякі моделі коштують як люксові автомобілі.
    
    Мотоцикли використовуються не тільки для розваг — вони важливі для поліції,
    медицини та навіть військових.
    </p>

    <div class="img-block">
        <img src="https://images.unsplash.com/photo-1493238792000-8113da705763">
    </div>
</section>

<section>
    <h1>Чому люди обирають мотоцикли</h1>
    <p>
    Це відчуття свободи, яке неможливо передати словами. Вітер, дорога і повний контроль.
    Мотоцикл дає емоції, які складно отримати деінде.

    Для багатьох це не просто хобі — це спосіб життя, спільнота та стиль.
    </p>

    <div class="img-block">
        <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39">
    </div>
</section>

<footer>
    <p>© 2026 ZirkoRaiders</p>
</footer>

</body>
</html>
