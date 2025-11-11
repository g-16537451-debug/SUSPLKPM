<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Papan Pemuka Data SPLKPM (Mudah Alih)</title>

<!-- Link ke Manifest -->
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#ff0000">

<style>
/* ——— (Semua gaya sama seperti versi mudah alih sebelumnya) ——— */
body {
    font-family: 'Poppins', sans-serif;
    margin: 0;
    padding: 0;
    background: radial-gradient(circle at top, #1a1a2e, #000);
    color: white;
    overflow-x: hidden;
}
.container {max-width: 1200px; margin: 0 auto; padding: 20px; text-align: center;}
h1 {font-size: 34px; color: #ff3333; text-shadow: 0 0 20px red, 0 0 40px #ff0000; animation: pulseTitle 2s infinite alternate;}
@keyframes pulseTitle {from{text-shadow:0 0 20px red;} to{text-shadow:0 0 40px #ff4444;}}
.card {background: rgba(255,255,255,0.1); border-radius: 16px; padding: 20px; margin: 12px auto; max-width: 90%; box-shadow: 0 0 15px rgba(255,255,255,0.3); position: relative; overflow: hidden;}
.card::before {content:""; position:absolute; top:0; left:-150px; width:50px; height:100%; background:linear-gradient(120deg,transparent,rgba(255,255,255,0.4),transparent); animation: shimmer 3s infinite;}
@keyframes shimmer {0%{left:-150px;}100%{left:100%;}}
.time {font-size: 64px; color:#ff6666; text-shadow:0 0 25px red; animation:pulseNumber 1.5s infinite alternate; font-weight:bold;}
@keyframes pulseNumber {from{text-shadow:0 0 20px red;} to{text-shadow:0 0 50px #ff0000;}}
.label {font-size:18px; margin-top:8px; color:#ddd;}
.banner {background:red; color:white; padding:15px; font-size:20px; border-radius:12px; font-weight:bold; display:flex; flex-direction:column; align-items:center; justify-content:center; gap:8px; margin-top:30px; animation:urgentBlink 1s infinite alternate;}
@keyframes urgentBlink {0%{box-shadow:0 0 20px red; transform:scale(1);}100%{box-shadow:0 0 50px #ff0000; transform:scale(1.05);}}
.bell {font-size:32px; animation:shake 1.5s infinite;}
@keyframes shake {0%{transform:rotate(0deg);}25%{transform:rotate(10deg);}50%{transform:rotate(0deg);}75%{transform:rotate(-10deg);}100%{transform:rotate(0deg);}}
.footer {text-align:center; margin-top:30px; font-size:16px; color:#ccc; letter-spacing:1px; animation:glowText 2s infinite alternate;}
@keyframes glowText {0%{text-shadow:0 0 5px #ff3333;}100%{text-shadow:0 0 15px #ff6666;}}
@media (max-width:480px){h1{font-size:28px;}.time{font-size:56px;}.label{font-size:16px;}.banner{font-size:18px;}}
</style>
</head>

<body>
<div class="container">
    <h1>DATA SPLKPM 42 MATA KREDIT DAN 5 HARI LDP</h1>

    <div class="card">
        <div class="clock">⏰</div>
        <div id="dateNow" class="label"></div>
        <div id="timeNow" class="label"></div>
    </div>

    <div class="card">
        <div id="daysLeft" class="time">--</div>
        <div class="label">Hari Lagi Sehingga 15 November 2025</div>
    </div>

    <div class="card">
        <div id="hoursLeft" class="time">--</div>
        <div class="label">Jam Lagi Sehingga 15 November 2025, 12:00 Tengah Malam</div>
    </div>

    <div class="banner">
        <span class="bell">🔔</span>
        <span>PERINGATAN: ISI DATA SPLKPM SEGERA!</span>
    </div>

    <div class="footer">-SU SPLKPM SEMESTA-</div>
</div>

<script>
function updateCountdown() {
    const now = new Date();
    const deadline = new Date("November 15, 2025 23:59:59");
    const diff = deadline - now;
    const days = Math.max(0, Math.floor(diff / (1000 * 60 * 60 * 24)));
    const hours = Math.max(0, Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)));
    document.getElementById("dateNow").innerText = "Tarikh Sekarang: " + now.toLocaleDateString('ms-MY');
    document.getElementById("timeNow").innerText = "Waktu Sekarang: " + now.toLocaleTimeString('ms-MY');
    document.getElementById("daysLeft").innerText = days;
    document.getElementById("hoursLeft").innerText = hours;
}
setInterval(updateCountdown, 1000);
updateCountdown();

// Daftarkan service worker (untuk fungsi offline)
if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('service-worker.js')
    .then(() => console.log('Service Worker didaftarkan!'))
    .catch(err => console.log('Gagal daftar SW:', err));
}
</script>
</body>
</html>
