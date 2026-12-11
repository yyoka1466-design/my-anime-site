<!DOCTYPE html>
<html lang="ka">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ANSUB.GE</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}

body{
background:#080b12;
color:white;
font-family:Arial,sans-serif;
}
.description.collapsed {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
#pageLoader {
  position: fixed;
  inset: 0;
  background: #080b12;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 14px;
  z-index: 9999;
  transition: opacity 0.3s ease, visibility 0.3s ease;
}

#pageLoader.hide {
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
}

.loader-spinner {
  width: 44px;
  height: 44px;
  border: 4px solid rgba(255, 255, 255, 0.14);
  border-top-color: #e50914;
  border-radius: 50%;
  animation: spinLoader 0.8s linear infinite;
}

.loader-text {
  font-size: 13px;
  letter-spacing: 1px;
  color: #cbd5e1;
  font-weight: bold;
}

@keyframes spinLoader {
  to {
    transform: rotate(360deg);
  }
}

header{
background:#0c111b;
border-bottom:1px solid #263044;
}

.top{
padding:18px;
display:flex;
justify-content:space-between;
align-items:center;
}

.logo{
font-size:27px;
font-weight:900;
color:white;
text-decoration:none;
}

.logo span{color:#e32636}

nav{display:flex;gap:20px}
nav a{color:white;text-decoration:none}

.hero{
padding:25px 18px;
}

.hero-box{
padding:30px;
background:linear-gradient(110deg,#10213b,#0b101a);
border-left:4px solid #e32636;
border-radius:10px;
}

.hero h1{font-size:28px;margin-bottom:8px}
.hero p{color:#9aa6b8}

main{
padding:20px 18px 70px;
}

.section-title{
font-size:21px;
border-left:4px solid #e32636;
padding-left:12px;
margin-bottom:22px;
}

.search{
width:100%;
padding:13px;
background:#101827;
border:1px solid #29384d;
border-radius:8px;
color:white;
margin-bottom:22px;
font-size:15px;
}

.grid{
display:grid;
grid-template-columns:repeat(2,minmax(0,1fr));
gap:15px;
}

.card{
position:relative;
border-radius:10px;
overflow:hidden;
cursor:pointer;
border:1px solid #26364d;
transition:border-color 1s ease, transform 0.9s ease;
}

.card:hover{
transform:translateY(-3px);
border-color:#e32636;
}

.card:active{
border:3px solid #e32636;
box-shadow:0 0 15px #e32636;
}

.card.pressed{
border:3px solid #e32636;
box-shadow:0 0 15px #e32636;
}

.card:active .poster img,
.card.pressed .poster img{
transform:scale(1.10);
}

.poster img{
transition:transform 0.3s ease;
}

.poster{
width:100%;
height:250px;
position:relative;
}

.poster img{
width:100%;
height:100%;
object-fit:cover;
display:block;
}

.episode-badge{
position:absolute;
top:9px;
right:9px;
background:#ff1a2b;

color:white;
padding:7px 10px;
border-radius:5px;
font-size:12px;
box-shadow:0 2px 12px rgba(255,26,43,0.65);
font-weight:bold;
}

.watch-page{
display:none;
padding:25px 18px 60px;
}

.back{
background:#e32636;
border:0;
padding:11px 17px;
color:white;
border-radius:6px;
margin-bottom:22px;
}

.watch-title{
font-size:21px;
margin-bottom:15px;
}

.description{
color:#aab6c8;
line-height:1.7;
font-size:14px;
}

.redline{
height:2px;
background:#e32636;
margin:20px 0;
}

.details{
display:inline-block;
border:1px solid #31527b;
padding:10px;
border-radius:6px;
font-size:13px;
margin-bottom:20px;
}

.episodes{
display:flex;
flex-wrap:wrap;
gap:10px;
margin:15px 0 20px;
}

.ep{
background:#17263a;
border:1px solid #31527b;
color:white;
padding:11px 16px;
border-radius:6px;
}

.ep.active{
background:#e32636;
}

.player{
width:100%;
aspect-ratio:16/9;
background:black;
}

.player iframe{
width:100%;
height:100%;
border:0;
}

footer{
text-align:center;
padding:25px;
color:#778397;
border-top:1px solid #263044;
}

@media(max-width:600px){
.poster{height:230px}
}
@keyframes redGlow {
    0%, 100% {
        color: #e32636;
        text-shadow:
            0 0 2px #e32636,
            0 0 5px #e32636,
            0 0 10px #ff001e,
            0 0 20px #ff001e,
            0 0 35px #ff001e;
    }

    50% {
        color: #ff001e;
        text-shadow: none;
    }
}
@keyframes videoGlow {
    0%, 100% {
        border-color: #ff001e;
        box-shadow:
            0 0 5px #ff001e,
            0 0 12px #ff001e,
            0 0 25px #ff001e,
            0 0 40px rgba(255, 0, 30, 0.8);
    }

    50% {
        border-color: #63202a;
        box-shadow: none;
    }
}

.player {
    border: 3px solid #ff001e;
    border-radius: 8px;
    animation: videoGlow 2.5s ease-in-out infinite;
    box-sizing: border-box;
}
.logo span {
    animation: redGlow 2.5s ease-in-out infinite;
    will-change: text-shadow;
}#pageLoader {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  background: #080b12;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 99999;
  transition: opacity 0.35s ease;
}

#pageLoader.hide {
  display: none !important;
}

.ring-loader {
  position: relative;
  width: 132px;
  height: 132px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.06);
  box-shadow: 0 0 25px rgba(255, 26, 43, 0.25);
}

.ring-fill {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: conic-gradient(#ff1a2b var(--deg, 0deg), transparent 0deg);
  -webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 6px), #000 calc(100% - 5px));
  mask: radial-gradient(farthest-side, transparent calc(100% - 6px), #000 calc(100% - 5px));
}

.ring-center {
  position: relative;
  z-index: 2;
  font-size: 16px;
  font-weight: 800;
  letter-spacing: 0.8px;
  color: #ffffff;
  text-align: center;
}

.ring-center span {
  color: #ff1a2b;
}
/* საახალწლო თოვლი */
#snow-container {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  pointer-events: none;
  z-index: 9998;
  overflow: hidden;
}

.snowflake {
  position: absolute;
  top: -20px;
  color: #ffffff;
  user-select: none;
  text-shadow: 0 0 6px rgba(255, 255, 255, 0.8);
  animation: snowFall linear forwards;
}

@keyframes snowFall {
  0% {
    transform: translateY(0) translateX(0) rotate(0deg);
  }
  50% {
    transform: translateY(50vh) translateX(18px) rotate(180deg);
  }
  100% {
    transform: translateY(105vh) translateX(-12px) rotate(360deg);
  }
}
/* სანტას ქუდი E ასოზე */
.logo .santa-e {
  position: relative;
  display: inline-block;
}

.logo .santa-e::before {
  content: "";
  position: absolute;
  top: -11px;
  right: -5px;
  width: 18px;
  height: 15px;
  transform: rotate(18deg);
  pointer-events: none;
  background-repeat: no-repeat;
  background-size: contain;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 40 32'%3E%3Cpath d='M6 22 Q16 3 32 10 Q24 15 28 22 Z' fill='%23ff1a2b'/%3E%3Crect x='4' y='21' width='26' height='5' rx='2.5' fill='%23ffffff'/%3E%3Ccircle cx='33' cy='11' r='4' fill='%23ffffff'/%3E%3C/svg%3E");
}
.logo .santa-e {
  position: relative;
  display: inline-block;
}

.logo .santa-e::before {
  content: "";
  position: absolute;
  top: -5px;
  right: -7px;
  width: 24px;
  height: 20px;
  transform: rotate(16deg);
  pointer-events: none;
  background-repeat: no-repeat;
  background-size: contain;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 44 36'%3E%3Cpath d='M5 24 Q17 2 35 10 Q26 16 31 24 Z' fill='%23ff1a2b'/%3E%3Crect x='3' y='22' width='30' height='6' rx='3' fill='%23ffffff'/%3E%3Ccircle cx='36' cy='11' r='4.5' fill='%23ffffff'/%3E%3C/svg%3E");
}
/* წითელი გლოვ-პლეი ანიმაცია პირდაპირ პოსტერზე */
.card-red-play {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
  z-index: 15;
  background: radial-gradient(circle, rgba(255, 26, 43, 0.24) 0%, rgba(255, 26, 43, 0) 72%);
  animation: posterRedPlayAnim 1.30s cubic-bezier(0.45, 1, 0.36, 1) forwards;
}

.card-red-play::before {
  content: "";
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: rgba(255, 26, 43, 0.28);
  border: 2px solid #ff1a2b;
  box-shadow:
    0 0 14px #ff1a2b,
    0 0 32px rgba(255, 26, 43, 0.85);
}

.card-red-play::after {
  content: "";
  position: absolute;
  margin-left: 4px;
  width: 0;
  height: 0;
  border-style: solid;
  border-width: 9px 0 9px 16px;
  border-color: transparent transparent transparent #ffffff;
  filter: drop-shadow(0 0 8px #ff1a2b);
}

@keyframes posterRedPlayAnim {
  0% {
    opacity: 0;
    transform: scale(0.55);
  }
  45% {
    opacity: 1;
    transform: scale(1.05);
  }
  100% {
    opacity: 0;
    transform: scale(1.32);
  }
}

.comments-box {
  max-width: 900px;
  margin: 28px auto 24px;
  padding: 18px;
  background: rgba(13, 19, 34, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 14px;
}

.comments-title {
  font-size: 18px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 14px;
}

.comment-input,
.comment-textarea {
  width: 100%;
  box-sizing: border-box;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 10px;
  padding: 11px 13px;
  color: #fff;
  font-size: 14px;
  margin-bottom: 10px;
  outline: none;
}

.comment-input:focus,
.comment-textarea:focus {
  border-color: #ff1a2b;
}

.comment-textarea {
  min-height: 85px;
  resize: vertical;
}
.comments-pagination {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 16px;
  align-items: center;
}

.page-btn {
  background: rgba(255, 255, 255, 0.06);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 8px;
  padding: 6px 12px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}

.page-btn:active {
  transform: scale(0.96);
}

.page-btn.active {
  background: #ff1a2b;
  border-color: #ff1a2b;
  color: #fff;
}

.comment-btn {
  background: #ff1a2b;
  color: #fff;
  border: none;
  border-radius: 10px;
  padding: 10px 18px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

.comment-btn:active {
  transform: scale(0.97);
}

.comments-list {
  margin-top: 18px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.comment-item {
  background: rgba(255, 255, 255, 0.04);
  border-left: 3px solid #ff1a2b;
  border-radius: 10px;
  padding: 11px 13px;
}

.comment-author {
  font-size: 13px;
  font-weight: 700;
  color: #ff4d5a;
  margin-bottom: 4px;
}

.comment-text {
  font-size: 14px;
  color: #f1f5f9;
  line-height: 1.45;
  word-break: break-word;
}
.comments-pagination {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 16px;
  align-items: center;
}

.page-btn {
  background: rgba(255, 255, 255, 0.06);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 8px;
  padding: 6px 12px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}

.page-btn:active {
  transform: scale(0.96);
}

.page-btn.active {
  background: #ff1a2b;
  border-color: #ff1a2b;
  color: #fff;
}
.reaction-box {
  max-width: 900px;
  margin: 22px auto 18px;
  padding: 16px;
  background: rgba(13, 19, 34, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 14px;
  display: flex;
  align-items: center;
  gap: 16px;
}

.reaction-poster {
  width: 84px;
  height: 118px;
  object-fit: cover;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.16);
  flex-shrink: 0;
}

.reaction-controls {
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex: 1;
}

.reaction-label {
  font-size: 14px;
  font-weight: 700;
  color: #fff;
}

.reaction-buttons {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.react-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: rgba(255, 255, 255, 0.06);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 10px;
  padding: 9px 14px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

.react-btn.active-like {
  background: rgba(34, 197, 94, 0.22);
  border-color: #22c55e;
  color: #86efac;
}

.react-btn.active-dislike {
  background: rgba(255, 26, 43, 0.24);
  border-color: #ff1a2b;
  color: #ff8a93;
}

.react-btn:active {
  transform: scale(0.96);
}

</style>
</head>
<script>
(function () {
  document.addEventListener("click", function (e) {
    var card = e.target.closest ? e.target.closest(".card, .anime-card, [onclick*='pressAnime'], [onclick*='openAnime']") : null;
    if (!card) return;

    var posterBox = card.querySelector(".poster, .thumb, .cover, .img-wrap") || card;
    if (window.getComputedStyle(posterBox).position === "static") {
      posterBox.style.position = "relative";
    }

    var oldAnim = posterBox.querySelector(".card-red-play");
    if (oldAnim) oldAnim.remove();

    var badge = document.createElement("div");
    badge.className = "card-red-play";
    posterBox.appendChild(badge);

    setTimeout(function () {
      badge.remove();
    }, 1330);
  }, true);
})();
</script>

<body>
<div id="pageLoader">
  <div class="ring-loader">
    <div class="ring-fill"></div>
    <div class="ring-center">AN<span>SUB</span>.GE</div>
  </div>
</div>


<header>
<div class="top">
<a href="#" class="logo" onclick="showHome()">AN<span>SUB</span>.G<span class="santa-e">E</span></a>

<nav>
<a href="#schedule" onclick="goSchedule(event)">მთავარი</a>

<a href="#anime">ანიმეები</a>
</nav>
</div>
</header>

<section class="hero" id="hero">
<div class="hero-box">
<h1>ANSUB.GE</h1>
<p>უყურე საყვარელ ანიმეებს ერთ სივრცეში.</p>
</div>
</section>

<main id="home">

<h2 class="section-title">ანიმეების კატალოგი</h2>

<input class="search" id="search" placeholder="მოძებნე ანიმე...">

<div class="grid" id="animeGrid">

<div class="card" data-title="Hell Mode" onclick="pressAnime(this)">

<div class="poster">

<img src="https://m.media-amazon.com/images/M/MV5BMDY2NDRiZWQtM2ZmZS00NjJlLWFlMDQtYjA5ODIzNDUwNzMzXkEyXkFqcGc@._V1_FMjpg_UX1000_.jpgMV5BMDY2NDRiZWQtM2ZmZS00NjJlLWFlMDQtYjA5ODIzNDUwNzMzXkEyXkFqcGc@._V1_FMjpg_UX1000_.jpg 1,000×1,415 pixels" alt="">

<div class="episode-badge">4 / 12</div>

</div>

</div>

</div>


</main>

<section class="watch-page" id="watchPage">



<h2 class="watch-title">
ჯოჯოხეთის რეჟიმი: დაუნდობელი მოთამაშე სხვა სამყაროში უსამართლო წესების მიუხედავად ბატონობს
</h2>
<div class="redline"></div>

<p class="description collapsed">

მოთამაშე, რომელსაც განსაკუთრებული სირთულის თამაშები იტაცებს, იდუმალ თამაშში „ჯოჯოხეთის რეჟიმს“ ირჩევს და ხელახლა იბადება ყმა გლეხის, ალენის სახით. ახალ, სასტიკ სამყაროში მან საკუთარი ძალებით, ყოველგვარი დამხმარე სახელმძღვანელოს გარეშე, უნდა დაეუფლოს გამომძახებლის კლასს.
</p>
<button id="toggleDescBtn" onclick="toggleDesc()" style="background:none;border:none;color:#e50914;cursor:pointer;padding:0;margin-top:6px;font-weight:bold;">ჩამოშლა</button>

<div class="redline"></div>

<div class="details">
ჟანრი: მოქმედება, სათავგადასავლო, რეინკარნაცია | წელი: 2026
</div>

<h3>ეპიზოდები</h3>

<div class="episodes">

<button class="ep active" onclick="playEpisode(this,'https://rumble.com/embed/v7ham2w/?pub=4r5mps')">
ეპიზოდი 1
<button class="ep" onclick="playEpisode(this,'https://rumble.com/embed/v7haohy/?pub=4r5mps')">
ეპიზოდი 2
</button>
<button class="ep" onclick="playEpisode(this, 'https://rumble.com/embed/v7hj63w/?pub=4r6g3w')">
ეპიზოდი 3
</button>
<button class="ep" onclick="playEpisode(this,'https://rumble.com/embed/v7hkj1c/?pub=4r5mps')">
ეპიზოდი 4
</button>

</div>

<div class="player">
<iframe id="videoFrame" src="https://rumble.com/embed/v7ham2w/?pub=4r5mps" allowfullscreen="true" frameborder="0"></iframe>
</div>
<section id="commentsSection" class="comments-box" data-episode-id="main">


  

  <textarea
    id="commentText"
    class="comment-textarea"
    placeholder="დაწერე კომენტარი..."
    maxlength="600"
  ></textarea>

 <button type="button" class="comment-btn" id="firebaseCommentBtn">

    კომენტარის დამატება
  </button>

  <div id="commentsList" class="comments-list"></div>
</section>

</section>

<footer>
© 2026 ANSUB.GE
</footer>

<script>

function openAnime(){
document.getElementById("home").style.display="none";
document.getElementById("hero").style.display="none";
document.getElementById("watchPage").style.display="block";
window.scrollTo(0,0);
}
function pressAnime(card){
card.classList.add("pressed");

setTimeout(function(){
openAnime();
},500);
}
function showHome(){
  runCircleLoader(1800);


document.getElementById("home").style.display="block";
document.getElementById("hero").style.display="block";
document.getElementById("watchPage").style.display="none";

document.querySelectorAll(".card").forEach(card=>{
card.classList.remove("pressed");
});

window.scrollTo(0,0);
setTimeout(function () {
  if (loader) {
    loader.style.display = "none";
  }
}, 2000);
}

function playEpisode(button,url){
document.querySelectorAll(".ep").forEach(e=>e.classList.remove("active"));
button.classList.add("active");
document.getElementById("videoFrame").src=url;
}

document.getElementById("search").addEventListener("input",function(){

let value=this.value.toLowerCase();

document.querySelectorAll(".card").forEach(card=>{
card.style.display=card.dataset.title.toLowerCase().includes(value)?"":"none";
});

});

</script>
<script>
function runCircleLoader(duration = 2400) {
  const loader = document.getElementById("pageLoader");
  const fill = loader ? loader.querySelector(".ring-fill") : null;
  if (!loader || !fill) return;

  loader.style.display = "flex";
  loader.classList.remove("hide");
  fill.style.setProperty("--deg", "0deg");

  const start = performance.now();

  function frame(now) {
    const elapsed = now - start;
    const progress = Math.min(elapsed / duration, 1);
    const deg = (progress * 360).toFixed(1) + "deg";
    fill.style.setProperty("--deg", deg);

    if (progress < 1) {
      requestAnimationFrame(frame);
    } else {
      setTimeout(function () {
        loader.style.display = "none";
      }, 150);
    }
  }

  requestAnimationFrame(frame);
}

document.addEventListener("DOMContentLoaded", function () {
  runCircleLoader(2400);
});
</script>

<div id="snow-container"></div>

<script>
(function () {
  const container = document.getElementById("snow-container");
  if (!container) return;

  const symbols = ["❄", "❅", "❆", "•"];

  function createSnowflake() {
    const flake = document.createElement("div");
    flake.className = "snowflake";
    flake.textContent = symbols[Math.floor(Math.random() * symbols.length)];

    const size = Math.random() * 12 + 8;
    const left = Math.random() * 100;
    const duration = Math.random() * 5 + 5;
    const opacity = Math.random() * 0.6 + 0.35;

    flake.style.left = left + "vw";
    flake.style.fontSize = size + "px";
    flake.style.opacity = opacity;
    flake.style.animationDuration = duration + "s";

    container.appendChild(flake);

    setTimeout(() => {
      flake.remove();
    }, duration * 1000);
  }

  setInterval(createSnowflake, 220);
})();
</script>
<script>
document.addEventListener("click", function (e) {
  const btn = e.target.closest("button, a, span, div");
  if (!btn) return;

  const txt = btn.textContent.trim();
  if (txt !== "ჩამოშლა" && txt !== "აკეცვა") return;

  e.preventDefault();

  let desc =
    btn.previousElementSibling ||
    btn.parentElement.querySelector(".description, .desc, p");

  if (!desc && btn.parentElement && btn.parentElement.previousElementSibling) {
    desc = btn.parentElement.previousElementSibling;
  }

  if (!desc) return;

  const isCollapsed = desc.classList.toggle("collapsed");
  if (isCollapsed) {
    desc.style.maxHeight = "";
    desc.style.webkitLineClamp = "3";
    btn.textContent = "ჩამოშლა";
  } else {
    desc.style.maxHeight = "none";
    desc.style.webkitLineClamp = "unset";
    btn.textContent = "აკეცვა";
  }
});
</script>
<div id="animeTransitionOverlay" aria-hidden="true">
  <div class="red-play-burst"></div>
</div>

<script>
(function () {
  document.addEventListener("click", function (e) {
    const card = e.target.closest(".card, .anime-card, [onclick*='pressAnime'], [onclick*='openAnime']");
    if (!card) return;

    const posterBox = card.querySelector(".poster, .thumb, .cover, .img-wrap") || card;
    const computedPos = window.getComputedStyle(posterBox).position;
    if (computedPos === "static") {
      posterBox.style.position = "relative";
    }

    const oldAnim = posterBox.querySelector(".card-red-play");
    if (oldAnim) oldAnim.remove();

    const badge = document.createElement("div");
    badge.className = "card-red-play";
    posterBox.appendChild(badge);

    setTimeout(() => {
      badge.remove();
    }, 480);
  }, true);
})();
<script>
(function () {
  function runFilter() {
    var input = document.getElementById("search");
    var grid = document.getElementById("animeGrid");
    if (!input || !grid) return;

    var q = input.value.toLowerCase().trim();
    var words = q ? q.split(/\s+/) : [];
    var cards = grid.querySelectorAll(".card");

    for (var i = 0; i < cards.length; i++) {
      var card = cards[i];
      var dataTitle = (card.getAttribute("data-title") || "").toLowerCase();
      var text = (card.textContent || "").toLowerCase();
      var hay = (dataTitle + " " + text).replace(/\s+/g, " ");

      var ok = true;
      for (var j = 0; j < words.length; j++) {
        if (hay.indexOf(words[j]) === -1) {
          ok = false;
          break;
        }
      }
      card.style.display = ok ? "" : "none";
    }
  }

  document.addEventListener("input", function (e) {
    if (e.target && e.target.id === "search") {
      runFilter();
    }
  });

  document.addEventListener("keyup", function (e) {
    if (e.target && e.target.id === "search") {
      runFilter();
    }
  });

  document.addEventListener("click", function (e) {
    var card = e.target.closest ? e.target.closest("#animeGrid .card") : null;
    if (!card) return;
    if (typeof window.pressAnime === "function") {
      window.pressAnime(card);
    }
  });
})();
</script>

<script>

function openFromSchedule(title, el) {
  if (el) {
    el.style.transition = "background-color 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease";
    el.style.setProperty("background-color", "rgba(255, 26, 43, 0.65)", "important");
    el.style.setProperty("border", "2px solid #ff1a2b", "important");
    el.style.setProperty("box-shadow", "0 0 28px rgba(255, 26, 43, 1)", "important");
    el.style.transform = "scale(0.96)";
  }

  setTimeout(function () {
    var grid = document.getElementById("animeGrid");
    var target = null;

    if (grid) {
      target =
        grid.querySelector('[data-title="' + title + '"]') ||
        grid.querySelector('img[alt*="' + title + '"]') ||
        grid.querySelector('.card, .anime-card, [onclick], a');
    }

    if (target) {
      var clickable = target.closest('[onclick], a, button, .card, .anime-card') || target;
      clickable.click();
      return;
    }

    if (typeof window.openWatch === "function") {
      window.openWatch(title);
      return;
    }

    if (typeof window.pressAnime === "function") {
      window.pressAnime(title);
    }
  }, 450);
}


(function () {
  var STORAGE_KEY = "ansub_permanent_comments_v2";
  var NAME_PREFIX = "ANSUB_COMMENTS_V2:";
  var PER_PAGE = 6;
  var currentPage = 1;

  function readStore() {
    try {
      var rawLocal = localStorage.getItem(STORAGE_KEY);
      if (rawLocal) {
        var parsedLocal = JSON.parse(rawLocal);
        if (Array.isArray(parsedLocal)) return parsedLocal;
      }
    } catch (e) {}

    try {
      if (typeof window.name === "string" && window.name.indexOf(NAME_PREFIX) === 0) {
        var rawWin = window.name.slice(NAME_PREFIX.length);
        var parsedWin = JSON.parse(rawWin);
        if (Array.isArray(parsedWin)) return parsedWin;
      }
    } catch (e) {}

    return [];
  }

  function writeStore(list) {
    var jsonStr = JSON.stringify(list);
    try {
      localStorage.setItem(STORAGE_KEY, jsonStr);
    } catch (e) {}

    try {
      window.name = NAME_PREFIX + jsonStr;
    } catch (e) {}
  }

  function escapeText(str) {
    return String(str || "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }

  function ensurePaginationEl() {
    var pagEl = document.getElementById("commentsPagination");
    if (pagEl) {
      pagEl.style.display = "flex";
      return pagEl;
    }
    var listEl = document.getElementById("commentsList");
    if (!listEl || !listEl.parentNode) return null;

    pagEl = document.createElement("div");
    pagEl.id = "commentsPagination";
    pagEl.className = "comments-pagination";
    pagEl.style.display = "flex";
    listEl.parentNode.insertBefore(pagEl, listEl.nextSibling);
    return pagEl;
  }

  window.goCommentPage = function (page) {
    currentPage = page;
    window.renderComments();
    var box = document.getElementById("commentsSection");
    if (box) {
      box.scrollIntoView({ behavior: "smooth", block: "start" });
    }
  };

  window.deleteCommentByIndex = function (idx) {
    var list = readStore();
    if (idx < 0 || idx >= list.length) return;
    list.splice(idx, 1);
    writeStore(list);
    window.renderComments();
  };

  function renderPagination(totalItems) {
    var pagEl = ensurePaginationEl();
    if (!pagEl) return;

    var totalPages = Math.ceil(totalItems / PER_PAGE);
    if (totalPages <= 1) {
      currentPage = 1;
      pagEl.innerHTML = "";
      return;
    }

    if (currentPage > totalPages) currentPage = totalPages;
    if (currentPage < 1) currentPage = 1;

    var btns = "";
    if (currentPage > 1) {
      btns +=
        '<button type="button" class="page-btn" onclick="goCommentPage(' +
        (currentPage - 1) +
        ')">← წინა</button>';
    }

    for (var p = 1; p <= totalPages; p++) {
      btns +=
        '<button type="button" class="page-btn ' +
        (p === currentPage ? "active" : "") +
        '" onclick="goCommentPage(' +
        p +
        ')">' +
        p +
        "</button>";
    }

    if (currentPage < totalPages) {
      btns +=
        '<button type="button" class="page-btn" onclick="goCommentPage(' +
        (currentPage + 1) +
        ')">შემდეგი →</button>';
    }

    pagEl.innerHTML = btns;
  }

  window.renderComments = function () {
    var container = document.getElementById("commentsList");
    if (!container) return;

    var list = readStore();
    if (!list.length) {
      currentPage = 1;
      container.innerHTML =
        '<div style="color:#9aa4bf;font-size:13px;">ჯერ კომენტარები არ არის. დაწერე პირველი!</div>';
      renderPagination(0);
      return;
    }

    var totalPages = Math.ceil(list.length / PER_PAGE);
    if (currentPage > totalPages) currentPage = totalPages;

    var startIdx = (currentPage - 1) * PER_PAGE;
    var endIdx = Math.min(startIdx + PER_PAGE, list.length);

    var html = "";
    for (var i = startIdx; i < endIdx; i++) {
      var item = list[i];
      html +=
        '<div class="comment-item" style="position:relative;">' +
        '<div style="display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:4px;">' +
        '<div class="comment-author" style="margin-bottom:0;">' +
        escapeText(item.nickname) +
        (String(item.nickname || "").trim().toLowerCase() === "raizeni" ? '<style>@keyframes ansubAdminPulse{0%,100%{box-shadow:0 0 12px rgba(255,30,56,0.95),0 0 22px rgba(255,30,56,0.65);opacity:1;}50%{box-shadow:0 0 4px rgba(255,30,56,0.35),0 0 7px rgba(255,30,56,0.2);opacity:0.78;}}</style><span style="margin-left:6px;padding:2px 7px;border-radius:999px;background:#ff1e38;color:#fff;font-size:10px;font-weight:700;vertical-align:middle;display:inline-block;animation:ansubAdminPulse 2.4s ease-in-out infinite;">ადმინისტრატორი</span>' : '') +
"</div>" +

        '<button type="button" onclick="deleteCommentByIndex(' +
        i +
        ')" style="background:rgba(255,26,43,0.16);color:#ff6b76;border:1px solid rgba(255,26,43,0.4);border-radius:6px;padding:2px 8px;font-size:11px;cursor:pointer;">წაშლა</button>' +
        "</div>" +
        '<div class="comment-text">' +
        escapeText(item.comment) +
        "</div>" +
        "</div>";
    }

    container.innerHTML = html;
    renderPagination(list.length);
  };

  window.addComment = function () {
    var authUser = window.ANSUB_CURRENT_USER || null;
var nickname = authUser
  ? (authUser.nickname || authUser.displayName || authUser.email || "").trim()
  : "";
if (!nickname) nickname = "სტუმარი";

var textEl = document.getElementById("commentText");
var comment = textEl && textEl.value ? textEl.value.trim() : "";


    if (!comment) {
      if (textEl) textEl.focus();
      return;
    }

    var list = readStore();
    list.unshift({
      nickname: nickname,
      comment: comment,
      time: Date.now()
    });

    writeStore(list);
    currentPage = 1;

    if (textEl) textEl.value = "";
    window.renderComments();
  };

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", window.renderComments);
  } else {
    window.renderComments();
  }
})();

(function () {
  var FIREBASE_CONFIG = {
    apiKey: "ჩასვი_აქ_apiKey",
    authDomain: "ansub-ge.firebaseapp.com",
    projectId: "ansub-ge",
    storageBucket: "ansub-ge.firebasestorage.app",
    messagingSenderId: "1086634080437",
    appId: "ჩასვი_აქ_appId"
  };

  var POSTER_URL = "https://m.media-amazon.com/images/M/MV5BMDY2NDRiZWQtM2ZmZS00NjJlLWFlMDQtYjA5ODIzNDUwNzMzXkEyXkFqcGc@._V1_FMjpg_UX1000_.jpg";
  var LOCAL_VOTE_KEY = "ansub_my_votes_v1";
  var db = null;
  var currentDocId = null;

  function loadScript(src, cb) {
    var s = document.createElement("script");
    s.src = src;
    s.onload = cb;
    document.head.appendChild(s);
  }

  function initFirebaseAndListen() {
    if (!window.firebase || !FIREBASE_CONFIG.projectId || !FIREBASE_CONFIG.apiKey || FIREBASE_CONFIG.apiKey.indexOf("ჩასვი_აქ") === 0) {
      renderUI({ likes: 0, dislikes: 0 });
      return;
    }
    if (!firebase.apps.length) {
      firebase.initializeApp(FIREBASE_CONFIG);
    }
    db = firebase.firestore();
    subscribeAnimeDoc();
  }

  function getAnimeDocId() {
    var titleEl =
      document.getElementById("watchTitle") ||
      document.querySelector("#watchPage h1, #watchPage h2");
    var raw = titleEl && titleEl.textContent ? titleEl.textContent.trim() : "default_anime";
    var safe = encodeURIComponent(raw || "default_anime").replace(/[.#$/[\]]/g, "_");
    return safe.slice(0, 120) || "default_anime";
  }

  function getMyVotes() {
    try {
      return JSON.parse(localStorage.getItem(LOCAL_VOTE_KEY) || "{}");
    } catch (e) {
      return {};
    }
  }

  function setMyVote(docId, voteType) {
    try {
      var votes = getMyVotes();
      if (voteType) {
        votes[docId] = voteType;
      } else {
        delete votes[docId];
      }
      localStorage.setItem(LOCAL_VOTE_KEY, JSON.stringify(votes));
    } catch (e) {}
  }

  function ensureReactionBox() {
    if (document.getElementById("reactionSection")) return;

    var anchor =
      document.getElementById("commentsSection") ||
      document.querySelector(".comments-box") ||
      document.querySelector("footer");
    if (!anchor || !anchor.parentNode) return;

    var box = document.createElement("div");
    box.id = "reactionSection";
    box.className = "reaction-box";

    var img = document.createElement("img");
    img.id = "reactionPosterImg";
    img.className = "reaction-poster";
    img.alt = "ანიმეს პოსტერი";
    img.src = POSTER_URL;
    img.onerror = function () {
      this.style.display = "none";
    };

    var controls = document.createElement("div");
    controls.className = "reaction-controls";
    controls.innerHTML =
      '<div class="reaction-label">შეაფასე ანიმე</div>' +
      '<div class="reaction-buttons">' +
      '<button type="button" id="likeBtn" class="react-btn" onclick="toggleReaction(\'like\')"><span>👍</span><span id="likeCount">0</span></button>' +
      '<button type="button" id="dislikeBtn" class="react-btn" onclick="toggleReaction(\'dislike\')"><span>👎</span><span id="dislikeCount">0</span></button>' +
      "</div>";

    box.appendChild(img);
    box.appendChild(controls);
    anchor.parentNode.insertBefore(box, anchor);
  }

  function renderUI(data) {
    ensureReactionBox();
    var docId = getAnimeDocId();
    var myVote = getMyVotes()[docId] || null;
    var likes = Math.max(0, Number(data && data.likes) || 0);
    var dislikes = Math.max(0, Number(data && data.dislikes) || 0);

    var likeCountEl = document.getElementById("likeCount");
    var dislikeCountEl = document.getElementById("dislikeCount");
    var likeBtn = document.getElementById("likeBtn");
    var dislikeBtn = document.getElementById("dislikeBtn");

    if (likeCountEl) likeCountEl.textContent = likes;
    if (dislikeCountEl) dislikeCountEl.textContent = dislikes;

    if (likeBtn) {
      likeBtn.className = "react-btn" + (myVote === "like" ? " active-like" : "");
    }
    if (dislikeBtn) {
      dislikeBtn.className = "react-btn" + (myVote === "dislike" ? " active-dislike" : "");
    }
  }

  var unsubscribeDoc = null;

  function subscribeAnimeDoc() {
    if (!db) return;
    var docId = getAnimeDocId();
    if (currentDocId === docId && unsubscribeDoc) return;
    currentDocId = docId;

    if (unsubscribeDoc) {
      unsubscribeDoc();
      unsubscribeDoc = null;
    }

    var ref = db.collection("anime_reactions").doc(docId);
    unsubscribeDoc = ref.onSnapshot(
      function (snap) {
        if (snap.exists) {
          renderUI(snap.data());
        } else {
          renderUI({ likes: 0, dislikes: 0 });
        }
      },
      function () {
        renderUI({ likes: 0, dislikes: 0 });
      }
    );
  }

  window.toggleReaction = function (type) {
    var docId = getAnimeDocId();
    var myVote = getMyVotes()[docId] || null;

    var likeDelta = 0;
    var dislikeDelta = 0;
    var nextVote = null;

    if (myVote === type) {
      if (type === "like") likeDelta = -1;
      if (type === "dislike") dislikeDelta = -1;
      nextVote = null;
    } else {
      if (myVote === "like") likeDelta = -1;
      if (myVote === "dislike") dislikeDelta = -1;

      if (type === "like") likeDelta += 1;
      if (type === "dislike") dislikeDelta += 1;
      nextVote = type;
    }

    setMyVote(docId, nextVote);

    if (!db) {
      renderUI({ likes: Math.max(0, likeDelta), dislikes: Math.max(0, dislikeDelta) });
      return;
    }

    var ref = db.collection("anime_reactions").doc(docId);
    db.runTransaction(function (tx) {
      return tx.get(ref).then(function (doc) {
        var curLikes = doc.exists ? Number(doc.data().likes) || 0 : 0;
        var curDislikes = doc.exists ? Number(doc.data().dislikes) || 0 : 0;
        tx.set(
          ref,
          {
            likes: Math.max(0, curLikes + likeDelta),
            dislikes: Math.max(0, curDislikes + dislikeDelta)
          },
          { merge: true }
        );
      });
    });
  };

  window.renderReactions = function () {
    ensureReactionBox();
    subscribeAnimeDoc();
  };

  function start() {
    ensureReactionBox();
    loadScript("https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js", function () {
      loadScript("https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore-compat.js", initFirebaseAndListen);
    });
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", start);
  } else {
    start();
  }
})();



</script>
<style>
  #ansubAuthBar {
    position: fixed;
    top: 12px;
    right: 12px;
    z-index: 9999;
    display: flex;
    align-items: center;
    gap: 8px;
    background: rgba(18, 18, 22, 0.92);
    border: 1px solid rgba(255, 255, 255, 0.14);
    color: #fff;
    padding: 8px 12px;
    border-radius: 10px;
    font-family: inherit;
    font-size: 13px;
  }
  .ansub-auth-btn {
    background: #e11d48;
    color: #fff;
    border: none;
    border-radius: 7px;
    padding: 6px 10px;
    cursor: pointer;
    font-size: 12px;
    font-weight: 600;
  }
  .ansub-auth-btn.secondary {
    background: #27272a;
    border: 1px solid #3f3f46;
  }
  .ansub-role-badge {
    background: #27272a;
    color: #f87171;
    border: 1px solid rgba(225, 29, 72, 0.4);
    padding: 2px 7px;
    border-radius: 999px;
    font-size: 11px;
    text-transform: uppercase;
  }
  #ansubAuthModal {
    display: none;
    position: fixed;
    inset: 0;
    z-index: 10000;
    background: rgba(0, 0, 0, 0.75);
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  #ansubAuthModal.open {
    display: flex;
  }
  .ansub-auth-card {
    width: 100%;
    max-width: 360px;
    background: #141418;
    border: 1px solid #27272a;
    border-radius: 14px;
    padding: 20px;
    color: #fff;
  }
  .ansub-auth-card h3 {
    margin: 0 0 12px;
    font-size: 18px;
  }
  .ansub-auth-card input {
    width: 100%;
    box-sizing: border-box;
    margin-bottom: 10px;
    padding: 9px 11px;
    border-radius: 8px;
    border: 1px solid #3f3f46;
    background: #09090b;
    color: #fff;
    font-size: 14px;
  }
  .ansub-auth-msg {
    min-height: 18px;
    font-size: 12px;
    color: #f87171;
    margin-bottom: 8px;
  }
</style>

<div id="ansubAuthBar">
  <span id="ansubUserInfo">სტუმარი</span>
  <span id="ansubUserRole" class="ansub-role-badge" style="display:none;">user</span>
  <button type="button" id="ansubOpenLoginBtn" class="ansub-auth-btn secondary">შესვლა</button>
  <button type="button" id="ansubOpenRegBtn" class="ansub-auth-btn">რეგისტრაცია</button>
  <button type="button" id="ansubLogoutBtn" class="ansub-auth-btn secondary" style="display:none;">გასვლა</button>
</div>

<div id="ansubAuthModal">
  <div class="ansub-auth-card">
    <h3 id="ansubModalTitle">რეგისტრაცია</h3>
    <input type="text" id="ansubNickInput" placeholder="ნიქნეიმი (მაგ. Raizeni)" />
    <input type="email" id="ansubEmailInput" placeholder="Gmail / ელ-ფოსტა" />
    <input type="password" id="ansubPassInput" placeholder="პაროლი (მინ. 6 სიმბოლო)" />
    <div id="ansubAuthMsg" class="ansub-auth-msg"></div>
    <div style="display:flex; gap:8px; justify-content:flex-end;">
      <button type="button" id="ansubCloseModalBtn" class="ansub-auth-btn secondary">დახურვა</button>
      <button type="button" id="ansubSubmitAuthBtn" class="ansub-auth-btn">დადასტურება</button>
    </div>
  </div>
</div>

<script>
(function () {
    var AUTH_CONFIG = {
    apiKey: "AIzaSyCw-P4svIa-E084mrbFWAsPJtGABoBxtRY",
    authDomain: "ansub-ge.firebaseapp.com",
    projectId: "ansub-ge",
    storageBucket: "ansub-ge.firebasestorage.app",
    messagingSenderId: "1086634080437",
    appId: "1:1086634080437:web:d928554b9e8e8e3a8366fc"
  };


  var mode = "register";
  var authInstance = null;
  var dbInstance = null;

  window.ANSUB_CURRENT_USER = null;
  window.ANSUB_CURRENT_ROLE = "guest";

  function loadFirebaseCompat(cb) {
    if (window.firebase && window.firebase.auth && window.firebase.firestore) {
      return cb();
    }
    function addScript(src, next) {
      var s = document.createElement("script");
      s.src = src;
      s.onload = next;
      document.head.appendChild(s);
    }
    addScript("https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js", function () {
      addScript("https://www.gstatic.com/firebasejs/10.14.1/firebase-auth-compat.js", function () {
        addScript("https://www.gstatic.com/firebasejs/10.14.1/firebase-firestore-compat.js", cb);
      });
    });
  }

  function setMsg(text) {
    var el = document.getElementById("ansubAuthMsg");
    if (el) el.textContent = text || "";
  }

  function openModal(nextMode) {
    mode = nextMode;
    setMsg("");
    var title = document.getElementById("ansubModalTitle");
    var nick = document.getElementById("ansubNickInput");
    var submit = document.getElementById("ansubSubmitAuthBtn");
    if (mode === "register") {
      title.textContent = "აქაუნთის შექმნა";
      nick.style.display = "block";
      submit.textContent = "რეგისტრაცია";
    } else {
      title.textContent = "აქაუნთში შესვლა";
      nick.style.display = "none";
      submit.textContent = "შესვლა";
    }
    document.getElementById("ansubAuthModal").classList.add("open");
  }

  function closeModal() {
    document.getElementById("ansubAuthModal").classList.remove("open");
  }

  function renderAuthState(user, profile) {
    var infoEl = document.getElementById("ansubUserInfo");
    var roleEl = document.getElementById("ansubUserRole");
    var loginBtn = document.getElementById("ansubOpenLoginBtn");
    var regBtn = document.getElementById("ansubOpenRegBtn");
    var logoutBtn = document.getElementById("ansubLogoutBtn");

    if (user) {
      var nick = (profile && profile.nickname) || user.displayName || user.email.split("@")[0];
      var role = (profile && profile.role) || "ადმინისტრატორი";
      window.ANSUB_CURRENT_USER = {
        uid: user.uid,
        email: user.email,
        nickname: nick,
        role: role
      };
      window.ANSUB_CURRENT_ROLE = role;
if (roleEl) {
  roleEl.textContent = "ადმინისტრატორი";
  roleEl.style.cursor = "pointer";
  roleEl.onclick = function (e) {
    e.stopPropagation();
    var box = document.getElementById("ansubProfileDropdown");
    if (!box) {
      box = document.createElement("div");
      box.id = "ansubProfileDropdown";
      box.style.cssText = "position:fixed;top:56px;right:16px;width:250px;background:#141824;border:1px solid rgba(255,255,255,0.2);border-radius:12px;padding:12px 14px;color:#fff;z-index:9999;box-shadow:0 10px 30px rgba(0,0,0,0.45);font-size:13px;";
      document.body.appendChild(box);
    }
    if (box.style.display === "block") {
      box.style.display = "none";
      return;
    }
    var count = document.querySelectorAll("#commentsList > div, #commentsList .comment-item").length;
    var joined = (user && user.metadata && user.metadata.creationTime)
      ? new Date(user.metadata.creationTime).toLocaleDateString("ka-GE")
      : "უცნობია";
    box.innerHTML =
      '<div style="font-weight:700;font-size:15px;margin-bottom:6px;">' + (nick || "Raizeni") + '</div>' +
      '<div style="margin-bottom:4px;">როლი: <strong>ადმინისტრატორი</strong></div>' +
      '<div style="margin-bottom:4px;">კომენტარები: <strong>' + count + '</strong></div>' +
      '<div>შემოუერთდა: <strong>' + joined + '</strong></div>';
    box.style.display = "block";
  };
}

      infoEl.textContent = nick;
      roleEl.textContent = role;
      roleEl.style.display = "inline-block";
      loginBtn.style.display = "none";
      regBtn.style.display = "none";
      logoutBtn.style.display = "inline-block";
    } else {
      window.ANSUB_CURRENT_USER = null;
      window.ANSUB_CURRENT_ROLE = "guest";

      infoEl.textContent = "სტუმარი";
      roleEl.style.display = "none";
      loginBtn.style.display = "inline-block";
      regBtn.style.display = "inline-block";
      logoutBtn.style.display = "none";
    }
  }

  function handleSubmit() {
    if (!authInstance || !dbInstance) {
      setMsg("Firebase კონფიგურაცია შეავსე.");
      return;
    }
    var nick = document.getElementById("ansubNickInput").value.trim();
    var email = document.getElementById("ansubEmailInput").value.trim();
    var pass = document.getElementById("ansubPassInput").value;

    if (!email || !pass) {
      setMsg("შეავსე Gmail და პაროლი.");
      return;
    }
    if (mode === "register" && !nick) {
      setMsg("ჩაწერე ნიქნეიმი.");
      return;
    }

    setMsg("მიმდინარეობს...");

    if (mode === "register") {
      authInstance.createUserWithEmailAndPassword(email, pass)
        .then(function (cred) {
          return cred.user.updateProfile({ displayName: nick }).then(function () {
            return dbInstance.collection("users").doc(cred.user.uid).set({
              nickname: nick,
              email: email,
              role: "user",
              createdAt: firebase.firestore.FieldValue.serverTimestamp()
            });
          });
        })
        .then(function () {
          closeModal();
        })
        .catch(function (err) {
          setMsg(err.message || "რეგისტრაციის შეცდომა");
        });
    } else {
      authInstance.signInWithEmailAndPassword(email, pass)
        .then(function () {
          closeModal();
        })
        .catch(function (err) {
          setMsg(err.message || "შესვლის შეცდომა");
        });
    }
  }

  function init() {
    document.getElementById("ansubOpenLoginBtn").onclick = function () { openModal("login"); };
    document.getElementById("ansubOpenRegBtn").onclick = function () { openModal("register"); };
    document.getElementById("ansubCloseModalBtn").onclick = closeModal;
    document.getElementById("ansubSubmitAuthBtn").onclick = handleSubmit;
    document.getElementById("ansubLogoutBtn").onclick = function () {
      if (authInstance) authInstance.signOut();
    };

    if (!AUTH_CONFIG.apiKey || AUTH_CONFIG.apiKey.indexOf("ჩასვი_აქ") === 0) {
      renderAuthState(null, null);
      return;
    }

    loadFirebaseCompat(function () {
      if (!firebase.apps.length) {
        firebase.initializeApp(AUTH_CONFIG);
      }
      authInstance = firebase.auth();
      dbInstance = firebase.firestore();

      authInstance.onAuthStateChanged(function (user) {
        if (!user) {
          renderAuthState(null, null);
          return;
        }
        dbInstance.collection("users").doc(user.uid).onSnapshot(function (doc) {
          renderAuthState(user, doc.exists ? doc.data() : null);
        }, function () {
          renderAuthState(user, null);
        });
      });
    });
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", init);
  } else {
    init();
  }
})();
</script>
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
  import { getDatabase, ref, push, onValue } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

  const firebaseConfig = {
    apiKey: "AIzaSyDBVXPkJHRIQ6SmTROSjB23Vif3T1uYyro",
    authDomain: "comment-12671.firebaseapp.com",
    databaseURL: "https://comment-12671-default-rtdb.firebaseio.com",
    projectId: "comment-12671",
    storageBucket: "comment-12671.firebasestorage.app",
    messagingSenderId: "834718123015",
    appId: "1:834718123015:web:912150666bf8aefe1d96a2",
    measurementId: "G-RY4F4JMDM3"
  };

  const app = initializeApp(firebaseConfig);
  const db = getDatabase(app);

  const box = document.getElementById("commentsSection");
  const textInput = document.getElementById("commentText");
  const submitBtn = document.getElementById("firebaseCommentBtn") || (box ? box.querySelector(".comment-btn") : null);
  const listEl = document.getElementById("commentsList");

  if (box && textInput && submitBtn && listEl) {
    const episodeId = box.dataset.episodeId || "main";
    const commentsRef = ref(db, `comments/${episodeId}`);

    onValue(commentsRef, (snapshot) => {
      listEl.innerHTML = "";
      const val = snapshot.val();
      if (!val) return;

      Object.values(val).reverse().forEach((item) => {
        const div = document.createElement("div");
        div.className = "comment-item";

        const author = document.createElement("div");
        author.className = "comment-author";
        author.textContent = item.name || "Raizeni";

        const body = document.createElement("div");
        body.className = "comment-body";
        body.textContent = item.text;

        div.appendChild(author);
        div.appendChild(body);
        listEl.appendChild(div);
      });
    });

    submitBtn.addEventListener("click", (e) => {
      e.preventDefault();
      const text = textInput.value.trim().slice(0, 600);
      if (!text) return;

      push(commentsRef, {
        name: "Raizeni",
        text,
        createdAt: Date.now()
      });

      textInput.value = "";
    });
  }
</script>



</body>
</html>