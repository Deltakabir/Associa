# AssociationDelta
سایت رسمی دلتا
<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#090b10">
<meta name="description" content="DELTA ASSOCIATION؛ مرکز خدمات و تبلیغات گیم متنی">
<title>DELTA ASSOCIATION | مجموعه دلتا</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#090b10;--surface:#11151d;--surface2:#171d27;--gold:#d8b15c;--gold2:#f3d993;--white:#f7f5ef;--muted:#a6adba;--line:rgba(216,177,92,.2);--shadow:0 24px 70px #0008}
*{box-sizing:border-box}html{scroll-behavior:smooth;scroll-padding-top:90px}
body{margin:0;background:var(--bg);color:var(--white);font-family:"Vazirmatn",Tahoma,sans-serif;line-height:1.9}
a{color:inherit;text-decoration:none}button{font:inherit}
.container{width:min(1160px,calc(100% - 40px));margin:auto}
header{position:sticky;top:0;z-index:20;background:#090b10df;backdrop-filter:blur(18px);border-bottom:1px solid var(--line)}
.nav{height:78px;display:flex;align-items:center;justify-content:space-between;gap:25px}
.logo{display:flex;align-items:center;gap:12px;font-weight:900;letter-spacing:1.4px}
.logo-mark{width:45px;height:45px;display:grid;place-items:center;border:1px solid var(--gold);border-radius:14px;color:var(--gold2);font-size:27px;background:linear-gradient(145deg,#d8b15c20,#fff0);box-shadow:0 0 30px #d8b15c18}
.logo small{display:block;color:var(--muted);font-size:9px;letter-spacing:2.5px;line-height:1.4}
nav{display:flex;align-items:center;gap:25px;font-size:13px;color:#d9dce2}
nav a:hover{color:var(--gold2)}
.nav-cta,.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:10px 18px;border-radius:12px;font-weight:700;font-size:13px;transition:.2s}
.nav-cta,.btn.gold{background:linear-gradient(135deg,var(--gold2),var(--gold));color:#17130a}
.btn.outline{border:1px solid var(--line);color:var(--gold2);background:#d8b15c0b}
.btn:hover,.nav-cta:hover{transform:translateY(-3px);box-shadow:0 12px 30px #d8b15c20}
.menu{display:none;background:transparent;border:1px solid var(--line);color:var(--gold2);border-radius:10px;padding:7px 12px;font-size:20px}
.hero{position:relative;overflow:hidden;padding:105px 0 90px;background:radial-gradient(ellipse at 50% 0%,#b58a3424,transparent 55%),linear-gradient(180deg,#0d1119,#090b10)}
.hero:before{content:"Δ";position:absolute;left:-35px;top:-110px;font-size:440px;line-height:1;color:#d8b15c08;font-weight:900;pointer-events:none}
.hero-inner{position:relative;text-align:center;max-width:850px;margin:auto}
.pill{display:inline-flex;gap:9px;align-items:center;padding:6px 15px;border:1px solid var(--line);border-radius:99px;color:var(--gold2);background:#d8b15c0c;font-size:12px}
.hero h1{font-size:clamp(38px,7vw,76px);line-height:1.25;margin:24px 0 15px;font-weight:900;letter-spacing:-1.5px}
.hero h1 em{font-style:normal;color:var(--gold2);text-shadow:0 5px 35px #d8b15c35}
.hero p{max-width:660px;margin:0 auto;color:var(--muted);font-size:15px}
.actions{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;margin-top:30px}
.hero-note{margin-top:50px;display:flex;justify-content:center;gap:35px;flex-wrap:wrap;color:#c5c8ce;font-size:12px}
.hero-note span:before{content:"✦";color:var(--gold);margin-left:8px}
section{padding:78px 0}
.section-head{text-align:center;margin:0 auto 35px;max-width:650px}
.overline{color:var(--gold);font-size:11px;font-weight:800;letter-spacing:3px}
.section-head h2{font-size:clamp(27px,4vw,39px);margin:7px 0 4px;line-height:1.4}
.section-head p{margin:0;color:var(--muted);font-size:13px}
.cards{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:17px}
.card{position:relative;overflow:hidden;background:linear-gradient(145deg,#171d27,#10141b);border:1px solid var(--line);border-radius:20px;padding:24px;box-shadow:var(--shadow);transition:.25s}
.card:hover{transform:translateY(-5px);border-color:#d8b15c70}
.card:after{content:"";position:absolute;width:130px;height:130px;left:-70px;bottom:-80px;border-radius:50%;background:#d8b15c0b}
.card-top{display:flex;align-items:center;justify-content:space-between;gap:10px}
.iconbox{width:42px;height:42px;display:grid;place-items:center;border-radius:13px;background:#d8b15c13;color:var(--gold2);font-size:19px;border:1px solid var(--line)}
.tag{font-size:10px;color:var(--gold2);background:#d8b15c12;border:1px solid var(--line);padding:4px 10px;border-radius:30px}
.card h3{font-size:17px;margin:17px 0 6px}
.card p{font-size:12px;color:var(--muted);margin:0}
.price{font-size:25px;font-weight:900;color:var(--gold2);margin:13px 0 5px}
.price small{font-size:11px;color:var(--muted);font-weight:400}
.card ul{padding-right:18px;margin:12px 0 0;color:#d5d8de;font-size:12px}
.card li{padding:3px 0}
.card li::marker{color:var(--gold)}
.card .fine{font-size:10px;color:#858d9a;margin-top:10px}
.band{background:linear-gradient(120deg,#17140e,#11151d 55%,#11151d);border-block:1px solid var(--line)}
.split{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.panel{background:var(--surface);border:1px solid var(--line);border-radius:20px;padding:27px}
.panel h3{margin:0 0 15px;color:var(--gold2);font-size:18px}
.steps{display:grid;gap:12px}
.step{display:flex;align-items:flex-start;gap:12px;color:#d7dbe2;font-size:12px}
.num{flex:0 0 27px;height:27px;border-radius:9px;background:#d8b15c18;color:var(--gold2);display:grid;place-items:center;font-weight:800}
.bio{margin-top:17px;padding:14px;border:1px dashed #d8b15c75;border-radius:12px;color:var(--gold2);font-size:12px;text-align:center;overflow-wrap:anywhere}
.benefits{padding:0;list-style:none;margin:0;display:grid;gap:13px}
.benefits li{display:flex;gap:10px;font-size:13px;color:#d7dbe2}
.benefits li:before{content:"✓";color:var(--gold2);font-weight:900}
.callout{margin-top:20px;padding:14px 17px;border-right:3px solid var(--gold);background:#d8b15c0d;color:#c9cdd4;border-radius:10px;font-size:12px}
.contact-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.contact{padding:20px;background:var(--surface);border:1px solid var(--line);border-radius:16px}
.contact b{display:block;color:var(--gold2);font-size:13px;margin-bottom:4px}
.contact span,.contact a{font-size:12px;color:var(--muted);direction:ltr;display:block;overflow-wrap:anywhere}
.contact a:hover{color:var(--gold2)}
footer{border-top:1px solid var(--line);padding:28px 0;text-align:center;color:#818995;font-size:11px}
footer strong{color:var(--gold2);letter-spacing:2px}
@media(max-width:850px){nav{gap:13px}.nav-cta{display:none}.cards{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:620px){
 .container{width:min(100% - 28px,500px)}.nav{height:68px}.menu{display:block}
 nav{display:none;position:absolute;top:68px;right:0;left:0;padding:18px 22px;background:#0d1119;border-bottom:1px solid var(--line);flex-direction:column;align-items:stretch}
 nav.open{display:flex}nav a{padding:5px 0}
 .hero{padding:75px 0 60px}.hero p{font-size:13px}.hero-note{gap:12px;flex-direction:column;align-items:center;margin-top:35px}
 section{padding:58px 0}.cards,.split,.contact-grid{grid-template-columns:1fr}.card{padding:21px}.section-head{margin-bottom:25px}
 .hero:before{font-size:300px;top:-55px;left:-45px}
}
</style>
</head>
<body>
<header>
 <div class="container nav">
  <a class="logo" href="#home"><span class="logo-mark">Δ</span><span>DELTA ASSOCIATION<small>TEXT GAME COMMUNITY</small></span></a>
  <button class="menu" aria-label="باز کردن منو" onclick="document.querySelector('nav').classList.toggle('open')">☰</button>
  <nav>
   <a href="#services">خدمات</a><a href="#membership">عضویت</a><a href="#contact">ارتباط با ما</a>
  </nav>
  <a class="nav-cta" href="#contact">ثبت سفارش ↗</a>
 </div>
</header>
<main id="home">
 <div class="hero"><div class="container hero-inner">
  <span class="pill">♛ مجموعه بزرگ دلتا ♛</span>
  <h1>فراتر از یک بازی؛<br><em>قدرتِ ساختن</em></h1>
  <p>مرکز خدمات و تبلیغات گیم متنی؛ از طراحی و تجهیزات تا معرفی کانال و توسعه انجمن. با دلتا، ایده‌ات را جدی‌تر بساز.</p>
  <div class="actions"><a class="btn gold" href="#services">مشاهده خدمات</a><a class="btn outline" href="#membership">شرایط عضویت</a></div>
  <div class="hero-note"><span>طراحی و گرافیک</span><span>تبلیغات و معرفی</span><span>خدمات اختصاصی گیم متنی</span></div>
 </div></div>

 <section id="services"><div class="container">
  <div class="section-head"><div class="overline">DELTA MARKET</div><h2>خدمات و فروشگاه</h2><p>قیمت‌ها به تومان هستند؛ هر T برابر با هزار تومان است.</p></div>
  <div class="cards">
   <article class="card"><div class="card-top"><span class="iconbox">✦</span><span class="tag">تبلیغات</span></div><h3>پکیج تبلیغاتی اول</h3><div class="price">۵۰ هزار <small>تومان</small></div><ul><li>۹۰۰ سکه</li><li>فوروارد در ۴۰ کانال و گروه</li><li>حداقل جذب ۸ پلیر طبق پکیج</li></ul></article>
   <article class="card"><div class="card-top"><span class="iconbox">✦</span><span class="tag">تبلیغات</span></div><h3>پکیج تبلیغاتی دوم</h3><div class="price">۸۵ هزار <small>تومان</small></div><ul><li>۱۶۰۰ سکه</li><li>فوروارد در ۶۵ کانال و گروه</li><li>حداقل جذب ۱۵ پلیر طبق پکیج</li></ul></article>
   <article class="card"><div class="card-top"><span class="iconbox">♛</span><span class="tag">ویژه</span></div><h3>سوپر فوروارد</h3><div class="price">۲۰۰ هزار <small>تومان</small></div><ul><li>۲۰۰۰ سکه</li><li>فوروارد در تمام کانال‌ها، گروه‌ها و پیام‌های خصوصی مجموعه</li><li>حداقل جذب ۴۵ پلیر طبق پکیج</li></ul></article>
   <article class="card"><div class="card-top"><span class="iconbox">▤</span><span class="tag">تجهیزات کشورها</span></div><h3>پکیج لیست اول</h3><div class="price">۵ هزار <small>تومان / هر لیست</small></div><p>تجهیزات در قالب فهرست دو‌بخشی.</p><ul><li>تمام دارایی‌ها (بیش از ۴۰ مورد) در یک کانال: ۱۵۰ هزار تومان</li></ul></article>
   <article class="card"><div class="card-top"><span class="iconbox">▤</span><span class="tag">تجهیزات کشورها</span></div><h3>پکیج لیست دوم</h3><div class="price">۷ هزار <small>تومان / هر لیست</small></div><p>دو بخش تجهیزات، یک بخش اطلاعات و یک بخش جنگ؛ نسخه به‌روز.</p><ul><li>تمام دارایی‌های موجود (بیش از ۳۵ مورد): ۱۶۰ هزار تومان</li></ul></article>
   <article class="card"><div class="card-top"><span class="iconbox">✧</span><span class="tag">سفارشی</span></div><h3>پکیج لیست سوم</h3><div class="price">۱۰ هزار <small>تومان / هر بخش</small></div><p>فهرست چندبخشی تجهیزات مطابق سلیقه شما.</p><ul><li>با خرید بیش از ۱۰ بخش، ۵ بخش هدیه بگیرید.</li></ul></article>
   <article class="card"><div class="card-top"><span class="iconbox">▧</span><span class="tag">طراحی</span></div><h3>طراحی بنر</h3><div class="price">۲۰ / ۴۵ هزار <small>تومان</small></div><p>معمولی: ۲۰ هزار تومان<br>آتشی: ۴۵ هزار تومان</p></article>
   <article class="card"><div class="card-top"><span class="iconbox">▣</span><span class="tag">طراحی</span></div><h3>طراحی پروفایل</h3><div class="price">۱۰ / ۳۵ هزار <small>تومان</small></div><p>معمولی: ۱۰ هزار تومان<br>آتشی: ۳۵ هزار تومان</p></article>
   <article class="card"><div class="card-top"><span class="iconbox">⌖</span><span class="tag">طراحی</span></div><h3>طراحی نقشه</h3><div class="price">۲۰ تا ۶۰ هزار <small>تومان</small></div><p>کوچک: ۲۰ هزار<br>متوسط: ۴۰ هزار<br>بزرگ: ۶۰ هزار تومان</p></article>
   <article class="card"><div class="card-top"><span class="iconbox">⚑</span><span class="tag">فهرست و سناریو</span></div><h3>فتح کشور، جنگ‌ها و سلسله‌ها</h3><div class="price">۲۰ / ۴۵ هزار <small>تومان</small></div><p>معمولی: ۲۰ هزار تومان<br>آتشی: ۴۵ هزار تومان</p></article>
   <article class="card"><div class="card-top"><span class="iconbox">♜</span><span class="tag">نقش‌آفرینی</span></div><h3>نقش و جنگ‌های جهانی</h3><div class="price">۱۰ هزار <small>تومان / هر بخش</small></div><p>نقش، جنگ جهانی اول، دوم، سوم یا سلسله؛ قیمت هر بخش.</p></article>
   <article class="card"><div class="card-top"><span class="iconbox">✹</span><span class="tag">پکیج اختصاصی</span></div><h3>پکیج آتشی</h3><div class="price">طبق بودجه شما</div><p>ساخت کانال مدرن گیم متنی متناسب با بودجه، همراه کانال اطلاعات و اجزای موردنیاز. داشتن کانال از قبل مزیت است.</p></article>
   <article class="card"><div class="card-top"><span class="iconbox">＋</span><span class="tag">سفارش ویژه</span></div><h3>خدمات خارج از فهرست</h3><p>درخواست‌هایی مثل پنل ممبرگیری، خرید بازدید و خدمات دیگر را برای بررسی امکان انجام و هزینه ارسال کنید.</p></article>
  </div>
  <div class="callout">پیش از پرداخت، جزئیات زمان اجرا و شرایط سفارش را از پشتیبانی بپرسید. اعداد جذب پلیر، طبق مشخصات پکیج‌های اعلام‌شده مجموعه هستند.</div>
 </div></section>

 <section class="band" id="membership"><div class="container">
  <div class="section-head"><div class="overline">JOIN THE COMMUNITY</div><h2>عضویت در مجموعه دلتا</h2><p>با رعایت شرایط زیر، کانال شما برای عضویت بررسی و ثبت می‌شود.</p></div>
  <div class="split">
   <div class="panel"><h3>شرایط عضویت</h3><div class="steps">
    <div class="step"><span class="num">۱</span><span>ادمین فوروارد را با آیدی <bdi dir="ltr">@TheDanilo</bdi> به کانال خود اضافه کنید.</span></div>
    <div class="step"><span class="num">۲</span><span>متن عضویت زیر را در بیوی کانال قرار دهید.</span></div>
    <div class="step"><span class="num">۳</span><span>هر فوروارد ارسالی را حداقل ۳۰ دقیقه نگه دارید.</span></div>
    <div class="step"><span class="num">۴</span><span>کانال‌های زیر ۵۰ عضو ثبت نمی‌شوند.</span></div>
   </div><div class="bio">♛عضو مجموعه بزرگ دلـتـــا♛ [ @Association_Delta ]</div></div>
   <div class="panel"><h3>مزایای عضویت</h3><ul class="benefits">
    <li>دسترسی رایگان به برخی آیتم‌های فروشگاه طبق شرایط مجموعه.</li>
    <li>بررسی کانال‌ها توسط تیم دلتا برای کمک به افزایش امنیت.</li>
    <li>معرفی کانال‌های دارای بیشترین عضو در ابتدای هر هفته.</li>
    <li>امکان دریافت خرید رایگان از فروشگاه برای سه کانال برتر هر هفته.</li>
   </ul><div class="callout">هدف دلتا، رشد کانال‌ها و تقویت همکاری میان انجمن‌های گیم متنی است.</div></div>
  </div>
 </div></section>

 <section id="contact"><div class="container">
  <div class="section-head"><div class="overline">GET IN TOUCH</div><h2>ارتباط با دلتا</h2><p>برای ثبت سفارش، پرسش یا پیگیری از راه‌های زیر اقدام کنید.</p></div>
  <div class="contact-grid">
   <div class="contact"><b>سفارش در روبیکا</b><span>@theDanilo</span></div>
   <div class="contact"><b>سفارش در سروش</b><span>@emir_JR</span></div>
   <div class="contact"><b>سفارش در تلگرام</b><a href="https://t.me/emir_Jr" target="_blank" rel="noopener">@emir_Jr ↗</a></div>
   <div class="contact"><b>مدیریت اصلی / گزارش خطا</b><a href="https://t.me/Admin_Delta" target="_blank" rel="noopener">@Admin_Delta ↗</a></div>
   <div class="contact"><b>کانال رسمی روبیکا</b><span>@Association_Delta</span></div>
   <div class="contact"><b>کانال رسمی سروش</b><span>@Anjooman_Delta</span></div>
   <div class="contact"><b>کانال رسمی تلگرام</b><a href="https://t.me/Association_Delta" target="_blank" rel="noopener">@Association_Delta ↗</a></div>
  </div>
 </div></section>
</main>
<footer><div class="container"><strong>Δ DELTA ASSOCIATION</strong><br>قدرت، نظم و همکاری در دنیای گیم متنی<br>© تمامی حقوق محفوظ است.</div></footer>
<script>document.querySelectorAll('nav a').forEach(a=>a.addEventListener('click',()=>document.querySelector('nav').classList.remove('open')))</script>
</body></html>
