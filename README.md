<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>I Love You Machli ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    overflow:hidden;
    height:100vh;
    background:linear-gradient(
        to bottom,
        #001f3f 0%,
        #003f6b 35%,
        #0077b6 100%
    );
    font-family:'Arial',sans-serif;
    position:relative;
}

/* Water Glow */
body::before{
    content:"";
    position:absolute;
    inset:0;
    background:
    radial-gradient(circle at 20% 30%,rgba(255,255,255,.15),transparent 30%),
    radial-gradient(circle at 80% 20%,rgba(255,255,255,.1),transparent 30%);
    animation:waterMove 8s infinite alternate ease-in-out;
}

@keyframes waterMove{
    from{transform:translateY(-10px);}
    to{transform:translateY(10px);}
}

/* Main Text */
.message{
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    text-align:center;
    z-index:100;
}

.message h1{
    color:white;
    font-size:5rem;
    text-shadow:
    0 0 10px #fff,
    0 0 20px #ff7eb3,
    0 0 40px #ff4d6d;
    animation:pulse 2s infinite alternate;
}

.message p{
    color:#fff;
    margin-top:10px;
    font-size:1.5rem;
    letter-spacing:3px;
}

@keyframes pulse{
    from{transform:scale(1);}
    to{transform:scale(1.08);}
}

/* Fish */
.fish{
    position:absolute;
    font-size:60px;
    animation:swim linear infinite;
}

@keyframes swim{
    from{
        transform:translateX(-150px);
    }
    to{
        transform:translateX(calc(100vw + 150px));
    }
}

/* Bubbles */
.bubble{
    position:absolute;
    bottom:-50px;
    color:rgba(255,255,255,.7);
    font-size:25px;
    animation:rise linear infinite;
}

@keyframes rise{
    from{
        transform:translateY(0);
        opacity:1;
    }
    to{
        transform:translateY(-110vh);
        opacity:0;
    }
}

/* Hearts */
.heart{
    position:absolute;
    font-size:25px;
    pointer-events:none;
    animation:heartFly 2s ease-out forwards;
}

@keyframes heartFly{
    0%{
        opacity:1;
        transform:translate(0,0) scale(1);
    }
    100%{
        opacity:0;
        transform:
        translate(
            calc(var(--x)*1px),
            calc(var(--y)*1px)
        )
        scale(2);
    }
}

/* Sparkles */
.sparkle{
    position:absolute;
    color:white;
    font-size:12px;
    animation:twinkle 2s infinite;
}

@keyframes twinkle{
    50%{
        opacity:.2;
        transform:scale(.5);
    }
}

@media(max-width:768px){
    .message h1{
        font-size:3rem;
    }
}
</style>
</head>

<body>

<div class="message">
    <h1>I Love You Machli ❤️</h1>
    <p>Forever & Always 🐠💖</p>
</div>

<script>

/* Swimming Fishes */
const fishes=["🐠","🐟","🐡","🐠","🐟","🐠"];

for(let i=0;i<12;i++){

    let fish=document.createElement("div");
    fish.className="fish";
    fish.innerHTML=fishes[Math.floor(Math.random()*fishes.length)];

    fish.style.top=Math.random()*90+"vh";
    fish.style.animationDuration=(10+Math.random()*15)+"s";
    fish.style.animationDelay=(-Math.random()*20)+"s";

    document.body.appendChild(fish);
}

/* Bubbles */
for(let i=0;i<60;i++){

    let bubble=document.createElement("div");
    bubble.className="bubble";
    bubble.innerHTML="🫧";

    bubble.style.left=Math.random()*100+"vw";
    bubble.style.animationDuration=(6+Math.random()*10)+"s";
    bubble.style.animationDelay=(-Math.random()*15)+"s";

    document.body.appendChild(bubble);
}

/* Sparkles */
for(let i=0;i<40;i++){

    let s=document.createElement("div");
    s.className="sparkle";
    s.innerHTML="✨";

    s.style.left=Math.random()*100+"vw";
    s.style.top=Math.random()*100+"vh";

    document.body.appendChild(s);
}

/* Heart Explosion On Click */
document.addEventListener("click",(e)=>{

    for(let i=0;i<20;i++){

        let heart=document.createElement("div");
        heart.className="heart";
        heart.innerHTML="❤️";

        heart.style.left=e.clientX+"px";
        heart.style.top=e.clientY+"px";

        heart.style.setProperty(
            "--x",
            (Math.random()*400)-200
        );

        heart.style.setProperty(
            "--y",
            (Math.random()*400)-200
        );

        document.body.appendChild(heart);

        setTimeout(()=>{
            heart.remove();
        },2000);
    }
});

</script>

</body>
</html>
