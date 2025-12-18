<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GOODVY Cyber Hub</title>
<style>
  body {
    margin: 0;
    font-family: 'Courier New', monospace;
    background-color: #0a0a0a;
    color: #00ffcc;
    overflow-x: hidden;
  }

  /* ساعت زنده بالای سمت چپ */
  .clock {
    position: fixed;
    top: 15px;
    left: 15px;
    background: rgba(0,0,0,0.7);
    padding: 8px 14px;
    border: 2px solid #00ffcc;
    border-radius: 6px;
    text-align: center;
    font-size: 12px;
    box-shadow: 0 0 8px #00ffcc;
  }

  h1 {
    text-align: center;
    margin-top: 120px;
    font-size: 3em;
    text-shadow: 0 0 10px #00ffcc;
  }

  p {
    text-align: center;
    font-size: 1.2em;
    margin-top: 20px;
    color: #66ffcc;
  }

  .post {
    max-width: 800px;
    margin: 50px auto;
    padding: 25px;
    background: rgba(0,0,0,0.7);
    border-left: 4px solid #00ffcc;
  }
  .post h2 {
    color: #00ffcc;
  }
  .post p {
    line-height: 1.8;
  }

</style>
</head>
<body>

<!-- ساعت زنده -->
<div class="clock" id="iranClock">
  ساعت رسمی جمهوری اسلامی ایران GMT+3:30<br>
  <span id="time">00:00:00</span>
</div>

<h1>WELCOME TO GOODVY CYBER HUB</h1>
<p>Digital Frontier. Hack the Future.</p>

<!-- نمونه مقاله -->
<article class="post">
  <h2>Cyber Space</h2>
  <p>
    Cyberspace is the digital realm where data, networks,
    and human interaction merge into one invisible world.
  </p>
  <p>
    Security, privacy, and control define power in this space.
  </p>
</article>

<script>
// تابع نمایش ساعت ایران
function updateIranTime() {
  const now = new Date();
  const iranOffset = 3.5 * 60; // دقیقه
  const iranTime = new Date(now.getTime() + iranOffset*60*1000 + now.getTimezoneOffset()*60000);

  const h = String(iranTime.getHours()).padStart(2,'0');
  const m = String(iranTime.getMinutes()).padStart(2,'0');
  const s = String(iranTime.getSeconds()).padStart(2,'0');

  document.getElementById('time').textContent = `${h}:${m}:${s}`;
}

// بروزرسانی هر ثانیه
setInterval(updateIranTime, 1000);
updateIranTime();
</script>

</body>
</html>
