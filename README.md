# Birthday-wishes-
Many many happy returns of the day 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday Dikshya 🎂</title>
<style>
body{
  margin:0;
  height:100vh;
  background:radial-gradient(circle,#ffb6c1,#ff69b4);
  display:flex;
  align-items:center;
  justify-content:center;
  font-family: 'Comic Sans MS', cursive;
  text-align:center;
}
.cake{
  background:#fff;
  padding:30px;
  border-radius:20px;
  box-shadow:0 0 30px rgba(0,0,0,0.3);
}
.candle{
  font-size:60px;
  animation:flicker 0.3s infinite;
}
@keyframes flicker{
  0%{opacity:1}
  50%{opacity:0.6}
  100%{opacity:1}
}
.off{
  display:none;
}
</style>
</head>
<body>

<div class="cake">
  <h2>🎉 Happy 21st Birthday 🎉</h2>
  <h1>Dikshya (bandariya) 🐒</h1>
  <div id="candle" class="candle">🕯️</div>
  <p>🎤 Candle bujhane ke liye fuu maro 😄</p>
  <p id="wish" style="display:none">
    😂 Happy Birthday bandariya!<br>
    Cake pe fuu maar, diet kal se 🤣<br>
    Meri pyaari behen ❤️
  </p>
</div>

<audio id="song" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"></audio>

<script>
navigator.mediaDevices.getUserMedia({ audio: true }).then(stream=>{
  const audioContext=new AudioContext();
  const mic=audioContext.createMediaStreamSource(stream);
  const analyser=audioContext.createAnalyser();
  mic.connect(analyser);
  analyser.fftSize=256;
  const data=new Uint8Array(analyser.frequencyBinCount);

  function detect(){
    analyser.getByteFrequencyData(data);
    let volume=data.reduce((a,b)=>a+b)/data.length;
    if(volume>40){
      document.getElementById("candle").classList.add("off");
      document.getElementById("wish").style.display="block";
      document.getElementById("song").play();
    }
    requestAnimationFrame(detect);
  }
  detect();
});
</script>

</body>
</html>
