# Sanju_portfolio
<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>I AM SANJU | Hacker Portfolio</title>
  <style>
    *{margin:0;padding:0;box-sizing:border-box;font-family:Consolas, monospace}
    body{background:#050505;color:#00ff99;overflow-x:hidden}/* Loader */
#loader{
  position:fixed;top:0;left:0;width:100%;height:100%;
  background:black;display:flex;align-items:center;justify-content:center;
  z-index:9999
}
#loader h1{font-size:2.5rem;animation:blink 1.2s infinite}
@keyframes blink{50%{opacity:0}}

header{padding:40px;text-align:center}
header h1{font-size:3rem;letter-spacing:3px}
header p{color:#aaa;margin-top:10px}

section{padding:60px 10%}
h2{font-size:2rem;margin-bottom:20px;border-left:4px solid #00ff99;padding-left:10px}

.skills span{
  display:inline-block;margin:8px;padding:8px 15px;
  border:1px solid #00ff99;border-radius:20px
}

.contact a{
  display:inline-block;margin-right:15px;color:#00ff99;text-decoration:none
}

footer{text-align:center;padding:20px;color:#555}

/* Matrix effect */
canvas{position:fixed;top:0;left:0;z-index:-1}

  </style>
</head>
<body><div id="loader"><h1>INITIALIZING SYSTEM...</h1></div>
<canvas id="matrix"></canvas><header>
  <h1>I AM SANJU</h1>
  <p>Cyber Security Enthusiast | Linux | Programmer</p>
</header><section>
  <h2>About Me</h2>
  <p>
    Hello, I'm Sanju. I am passionate about cyber security, ethical hacking,
    Linux systems and programming. I love learning how systems work and how
    to secure them from attacks.
  </p>
</section><section>
  <h2>Skills</h2>
  <div class="skills">
    <span>Kali Linux</span>
    <span>Ethical Hacking</span>
    <span>Cyber Security</span>
    <span>HTML</span>
    <span>CSS</span>
    <span>JavaScript</span>
    <span>Networking</span>
  </div>
</section><section>
  <h2>Contact</h2>
  <div class="contact">
    <a href="#">Instagram</a>
    <a href="#">Telegram</a>
    <a href="mailto:yourmail@gmail.com">Email</a>
  </div>
</section><footer>
  © 2026 Sanju | All Rights Reserved
</footer><script>
  // Loader
  setTimeout(()=>{
    document.getElementById('loader').style.display='none'
  },2500)

  // Matrix Effect
  const canvas=document.getElementById('matrix');
  const ctx=canvas.getContext('2d');
  canvas.width=window.innerWidth;
  canvas.height=window.innerHeight;
  const letters='01';
  const fontSize=14;
  const columns=canvas.width/fontSize;
  const drops=Array(Math.floor(columns)).fill(1);

  function draw(){
    ctx.fillStyle='rgba(0,0,0,0.05)';
    ctx.fillRect(0,0,canvas.width,canvas.height);
    ctx.fillStyle='#00ff99';
    ctx.font=fontSize+'px monospace';
    drops.forEach((y,i)=>{
      const text=letters[Math.floor(Math.random()*letters.length)];
      ctx.fillText(text,i*fontSize,y*fontSize);
      if(y*fontSize>canvas.height && Math.random()>0.975) drops[i]=0;
      drops[i]++;
    })
  }
  setInterval(draw,33);
</script></body>
</html>
