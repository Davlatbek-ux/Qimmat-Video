<!DOCTYPE html>
<html lang="uz">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>QIMMAT VIDEO</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{

background:#090d15;
color:#fff;
overflow-x:hidden;

background:
radial-gradient(circle at top left,#275dff33,transparent 35%),
radial-gradient(circle at bottom right,#00d0ff22,transparent 40%);

}

/* Scroll */

::-webkit-scrollbar{

width:10px;

}

::-webkit-scrollbar-thumb{

background:#3b82f6;
border-radius:20px;

}

/* HEADER */

header{

position:fixed;

top:0;
left:0;

width:100%;
height:80px;

display:flex;

justify-content:center;

align-items:center;

background:rgba(10,15,25,.85);

backdrop-filter:blur(15px);

border-bottom:1px solid #273244;

z-index:999999;

}

/* LOGO */

.logo{

font-size:48px;

font-weight:900;

letter-spacing:5px;

color:#FFD700;

text-shadow:

0 0 8px #FFD700,

0 0 20px #ffb700,

0 0 40px #ff9900;

animation:glitch .5s infinite;

}

@keyframes glitch{

0%,100%{

transform:translate(0);

}

20%{

transform:translate(-2px,1px);

}

40%{

transform:translate(2px,-1px);

}

60%{

transform:translate(-2px);

}

80%{

transform:translate(2px);

}

}

/* MUROJAAT UCHUN */

.contact{

position:fixed;

top:18px;

left:20px;

display:flex;

align-items:center;

gap:10px;

z-index:999999;

}

.contact-title{

background:#161b22;

padding:8px 14px;

border-radius:10px;

font-size:14px;

font-weight:700;

border:1px solid #2f3b50;

}

.phone{

background:#161b22;

padding:8px 14px;

border-radius:10px;

cursor:pointer;

font-size:14px;

font-weight:600;

color:#58a6ff;

border:1px solid #2f3b50;

transition:.3s;

}

.phone:hover{

background:#2563eb;

color:white;

transform:translateY(-3px);

}

/* AUTHOR */

.author{

position:fixed;

top:18px;

right:20px;

padding:10px 18px;

background:#161b22;

border:1px solid #2f3b50;

border-radius:10px;

font-weight:700;

color:#58a6ff;

z-index:999999;

}

/* CONTAINER */

.container{

width:95%;

max-width:1500px;

margin:120px auto 40px;

display:grid;

grid-template-columns:repeat(auto-fit,minmax(420px,1fr));

gap:30px;

}

/* CARD */

.card{

background:#161b22;

padding:30px;

border-radius:20px;

border:1px solid #30363d;

transition:.35s;

}

.card:hover{

transform:translateY(-10px);

box-shadow:0 20px 40px rgba(0,0,0,.45);

border-color:#3b82f6;

}

.card h2{

color:#58a6ff;

margin-bottom:20px;

}

.section{

margin-bottom:20px;

}

.section h3{

color:#00d084;

margin-bottom:10px;

}

.section li{

margin:8px 0;

line-height:1.8;

}

/* Telefon */

@media(max-width:900px){

.contact{

position:relative;

left:0;

top:0;

justify-content:center;

margin:15px;

flex-wrap:wrap;

}

.author{

display:none;

}

.logo{

font-size:30px;

}

.container{

grid-template-columns:1fr;

margin-top:140px;

}

}

</style>

</head>

<body>

<header>

<div class="contact">

<div class="contact-title">
📞 Murojaat uchun
</div>

<div class="phone" onclick="copyPhone('+998991412277')">
+998 99 141 22 77
</div>

<div class="phone" onclick="copyPhone('+998973910841')">
+998 97 391 08 41
</div>

</div>

<div class="logo">
QIMMAT VIDEO
</div>

<div class="author">
👤 Bahodir Berdiyorov
</div>

</header>

<div class="container">
    <!-- ================= REKLAMA ================= -->

<div class="card">

<h2>📢 Reklama Video</h2>

<div class="section">
<h3>🎯 Maqsad</h3>
<p>
Mahsulot yoki xizmatni mijozlarga professional ko'rinishda taqdim etish,
e'tiborni jalb qilish va sotuvni oshirish.
</p>
</div>

<div class="section">
<h3>🎥 Video ketma-ketligi</h3>

<ul>
<li>0–3 soniya — Hook (Diqqatni tortish)</li>
<li>Muammoni ko'rsatish</li>
<li>Mahsulotni tanishtirish</li>
<li>Afzalliklarini ko'rsatish</li>
<li>Natijani ko'rsatish</li>
<li>Call To Action</li>
</ul>

</div>

<div class="section">

<h3>📸 Kerakli Kadrlar</h3>

<ul>
<li>Wide Shot</li>
<li>Close Up</li>
<li>Top View</li>
<li>Slow Motion</li>
<li>Mahsulot detallari</li>
<li>Logo</li>
</ul>

</div>

<div class="section">

<h3>🎬 Montaj</h3>

<ul>
<li>Speed Ramp</li>
<li>Smooth Transition</li>
<li>Motion Blur</li>
<li>Color Correction</li>
<li>Color Grading</li>
<li>Subtitle</li>
<li>Sound Design</li>
</ul>

</div>

</div>

<!-- ================= TO'Y ================= -->

<div class="card">

<h2>💍 To'y Ssenariysi</h2>

<div class="section">
<h3>🎯 Maqsad</h3>

<p>

To'yning eng muhim lahzalarini sifatli suratga olib,
umrbod esdalik bo'ladigan film yaratish.

</p>

</div>

<div class="section">

<h3>🎥 Video ketma-ketligi</h3>

<ul>

<li>Kelin tayyorlanishi</li>

<li>Kuyov tayyorlanishi</li>

<li>First Look</li>

<li>Fotosessiya</li>

<li>ZAKS</li>

<li>Restoran</li>

<li>Birinchi raqs</li>

<li>Tort kesish</li>

<li>Yakuniy dron kadri</li>

</ul>

</div>

<div class="section">

<h3>📸 Kerakli Kadrlar</h3>

<ul>

<li>Libos</li>

<li>Uzuk</li>

<li>Atir</li>

<li>Guldasta</li>

<li>Tabassum</li>

<li>Drone</li>

<li>Oilaviy kadrlar</li>

<li>Mehmonlar</li>

<li>Dekor</li>

</ul>

</div>

<div class="section">

<h3>🎬 Montaj</h3>

<ul>

<li>Cinematic Intro</li>

<li>Color Grading</li>

<li>Slow Motion</li>

<li>Romantik musiqa</li>

<li>Subtitle</li>

<li>Sound Effect</li>

<li>Smooth Transition</li>

</ul>

</div>

</div>

<!-- ================= ZAKS ================= -->

<div class="card">

<h2>💒 ZAKS</h2>

<div class="section">

<h3>🎯 Maqsad</h3>

<p>

Nikoh marosimining barcha hissiyotli va rasmiy
lahzalarini professional tarzda suratga olish.

</p>

</div>

<div class="section">

<h3>🎥 Kerakli Kadrlar</h3>

<ul>

<li>ZAKS binosi</li>

<li>Kirish eshigi</li>

<li>Mehmonlar</li>

<li>Kelin va kuyov</li>

<li>Imzo qo'yish</li>

<li>Uzuk taqish</li>

<li>Qarsaklar</li>

<li>Oilaviy surat</li>

<li>Tashqariga chiqish</li>

</ul>

</div>

<div class="section">

<h3>🎬 Montaj</h3>

<ul>

<li>Warm Color</li>

<li>Slow Motion</li>

<li>Romantik musiqa</li>

<li>Subtitle</li>

<li>Natural Audio</li>

<li>Fade Transition</li>

</ul>

</div>

</div>
<!-- ================= VECHER ================= -->

<div class="card">

<h2>🌙 Vecher</h2>

<div class="section">
<h3>🎯 Maqsad</h3>
<p>Kechki tantananing quvnoq va hissiyotli lahzalarini professional tarzda tasvirga olish.</p>
</div>

<div class="section">
<h3>🎥 Video ketma-ketligi</h3>

<ul>
<li>Restoran tashqi ko'rinishi</li>
<li>Mehmonlarning kelishi</li>
<li>Kelin va kuyov kirishi</li>
<li>Birinchi raqs</li>
<li>Tabriklar</li>
<li>Raqslar</li>
<li>Tort olib kirish</li>
<li>Tort kesish</li>
<li>Yakun</li>
</ul>

</div>

<div class="section">

<h3>🎬 Montaj</h3>

<ul>

<li>Cinematic Intro</li>
<li>Flash Transition</li>
<li>Beat Sync</li>
<li>Slow Motion</li>
<li>Warm Color</li>
<li>Subtitle</li>

</ul>

</div>

</div>

<!-- ================= KELIN ================= -->

<div class="card">

<h2>👰 Kelin tayyorlanishi</h2>

<div class="section">

<h3>Kerakli Kadrlar</h3>

<ul>

<li>Libos</li>
<li>Makiyaj</li>
<li>Soch turmagi</li>
<li>Atir</li>
<li>Sirg'a</li>
<li>Guldasta</li>
<li>Oyna oldidagi kadrlar</li>

</ul>

</div>

<div class="section">

<h3>Montaj</h3>

<ul>

<li>Soft Music</li>
<li>Slow Motion</li>
<li>Close Up</li>
<li>Warm Tone</li>

</ul>

</div>

</div>

<!-- ================= KUYOV ================= -->

<div class="card">

<h2>🤵 Kuyov tayyorlanishi</h2>

<div class="section">

<h3>Kerakli Kadrlar</h3>

<ul>

<li>Kostyum</li>
<li>Soat</li>
<li>Atir</li>
<li>Tufli</li>
<li>Galstuk</li>
<li>Mashina</li>

</ul>

</div>

<div class="section">

<h3>Montaj</h3>

<ul>

<li>Speed Ramp</li>
<li>Color Grading</li>
<li>Beat Sync</li>

</ul>

</div>

</div>

<!-- ================= FOTOSSESIYA ================= -->

<div class="card">

<h2>📸 Fotosessiya</h2>

<div class="section">

<h3>Kerakli Kadrlar</h3>

<ul>

<li>Drone</li>
<li>Wide Shot</li>
<li>Close Up</li>
<li>Tabassum</li>
<li>Qo'l ushlash</li>
<li>Yurish</li>
<li>360° aylanish</li>

</ul>

</div>

<div class="section">

<h3>Montaj</h3>

<ul>

<li>Natural Color</li>
<li>Lens Blur</li>
<li>Slow Motion</li>

</ul>

</div>

</div>

<!-- ================= FIRST DANCE ================= -->

<div class="card">

<h2>💃 Birinchi Raqs</h2>

<div class="section">

<h3>Kerakli Kadrlar</h3>

<ul>

<li>Wide Shot</li>
<li>Close Up</li>
<li>360° Gimbal</li>
<li>Drone</li>

</ul>

</div>

</div>

<!-- ================= TORT ================= -->

<div class="card">

<h2>🎂 Tort Kesish</h2>

<div class="section">

<ul>

<li>Tortni olib kirish</li>
<li>Shamlar</li>
<li>Tortni kesish</li>
<li>Tabassum</li>
<li>Mehmonlar</li>

</ul>

</div>

</div>

<!-- ================= YAKUN ================= -->

<div class="card">

<h2>🎇 Yakun</h2>

<div class="section">

<ul>

<li>Drone bilan umumiy kadr</li>
<li>Sunset Shot</li>
<li>Quchoqlashish</li>
<li>Logo Animation</li>
<li>End Screen</li>

</ul>

</div>

</div>

</div>

<script>

function copyPhone(number){

navigator.clipboard.writeText(number);

alert("✅ Nusxalandi:\n"+number);

}

</script>

</body>

</html>
