
<!doctype html>

<html>  
<head>  
  <title>FLOWissen</title>  
</head>  
<body>  
<style>  
  body {  
    background-image: url('https://i.postimg.cc/Lsd31TH0/Screenshot-20250529-204645-2.png');  
    background-size: cover;  
    background-repeat: no-repeat;  
    background-attachment: fixed;  
  }  
</style>  <div id="seite1">  
  <h1><marquee>Willkommen</marquee></h1>  
  <p>Ich zeige dir heute die 5 besten Android-Webseiten:</p>  
  <ul>  
    <li><strong>1.</strong> <a href="https://chatgpt.com">ChatGPT</a></li>  
    <li><strong>2.</strong> <a href="https://www.opera.com">Opera</a></li>  
    <li><strong>3.</strong> <a href="https://www.tiktok.com">TikTok</a></li>  
    <li><strong>4.</strong> <a href="https://www.youtube.com">YouTube</a></li>  
    <li><strong>5.</strong> <a href="https://open.spotify.com">Spotify</a></li>  
  </ul>  
  <br><br>  
  <button onclick="zeigeSeite2(); spielSound()">Über den Entwickler</button>  
  <button onclick="zeigeSeite3(); spielSound()">5 Beste Playstation spiele</button>  
  <button onclick="zeigeSeite4(); spielSound()">ist PC besser als Console?</button>  
</div>  <div id="seite2" style="display: none;">  
  <h1>Über der Entwickler:</h1>  
  <button onclick="a.innerText='Florian Buda Alex'">Name</button>  
  <p id="a"></p>  
  <button onclick="b.innerText='14'">Alter</button>  
  <p id="b"></p>  
  <button onclick="c.innerText='3.September.2010'">Geburts datum</button>  
  <p id="c"></p>    <h3>Der Entwickler:</h3>  
  <img src="https://i.postimg.cc/DzH7DMxv/file-000000000c5862439251e13730a01d7b.png" alt="Galeriebild" width="300">  <button onclick="zeigeSeite1(); spielSound()">Zurück</button>

</div>  <audio id="klickSound" src="https://www.soundjay.com/buttons/button-3.mp3"></audio>

<div id="seite3" style="display: none;">  
  <h1>Beste Playstation Spiele:</h1>  
  <p>Ich zeige dir heute der 5 beste Playstation spiele:</p>  
  <li>Fortnite</li>  
  <li>Grand Theft Auto V (GTA 5)</li>  
  <li>Minecraft</li>  
  <li>Roblox</li>  
  <li>Call of Duty</li>  
  <h3></h3>  <button onclick="zeigeSeite1(); spielSound()">Zurück</button>

</div>  <div id="seite4" style="display: none;">  
  <details>  
     <summary>Ist PC besser als console?</summary>  
     <p> Ja, ich erkläre es dir:Ein PC bietet viele Vorteile gegenüber Konsolen, vor allem in den Bereichen Leistung, Flexibilität und Vielseitigkeit. Ein PC hat in der Regel eine deutlich bessere Grafik- und Rechenleistung. Mit leistungsstarken Grafikkarten können Spiele in höheren Auflösungen, mit mehr Details und deutlich höheren Bildraten als auf Konsolen gespielt werden. Features wie Raytracing, 4K-Auflösung oder sogar Ultrawide-Monitore werden auf dem PC unterstützt und bieten ein intensiveres Spielerlebnis. Ein weiterer Vorteil ist die Aufrüstbarkeit: Ein PC lässt sich modular erweitern – zum Beispiel mit mehr RAM, einer besseren Grafikkarte oder zusätzlichem Speicher. Statt alle paar Jahre eine neue Konsole kaufen zu müssen, kann man gezielt einzelne Komponenten austauschen und den PC aktuell halten. Zudem ist der PC ein vielseitiges Gerät. Er dient nicht nur zum Spielen, sondern auch zum Arbeiten, Lernen, Programmieren, Videoschnitt oder Streaming. Die Auswahl an Spielen ist ebenfalls größer: Plattformen wie Steam, Epic Games, GOG oder Battle.net bieten eine riesige Auswahl an Titeln, oft günstiger als auf Konsolen – und mit regelmäßigen Rabattaktionen oder kostenlosen Spielen. Auch Mods, also benutzererstellte Erweiterungen, sind fast ausschließlich auf dem PC möglich. Die Steuerung per Maus und Tastatur erlaubt präzisere Eingaben, insbesondere bei Shootern und Strategiespielen. Wer lieber mit Controller spielt, kann diesen aber problemlos am PC anschließen. Zusätzlich lässt sich das gesamte System stark personalisieren – von der Hardware bis zur Software und den Spieleinstellungen. Natürlich gibt es auch Nachteile: Ein Gaming-PC ist in der Anschaffung oft teurer als eine Konsole. Außerdem ist etwas technisches Verständnis notwendig, sowohl beim Aufbau als auch bei der Wartung. Auch manche Exklusivtitel erscheinen (zumindest zeitweise) nur auf bestimmten Konsolen. Fazit: Ein PC ist leistungsstärker, flexibler und auf lange Sicht oft günstiger pro Spiel. Wer maximale Kontrolle, bessere Grafik und vielseitige Nutzungsmöglichkeiten möchte, ist mit einem PC besser bedient. Wer jedoch einfach nur unkompliziert spielen will, greift eher zur Konsole.</p>  
  </details>  
  <h3></h3>  <button onclick="zeigeSeite2(); spielSound()">Zurück</button>

</div>  <script>  
  function spielSound() {  
    document.getElementById("klickSound").play();  
  }  
  
  function zeigeSeite1() {  
    document.getElementById("seite1").style.display = "block";  
    document.getElementById("seite2").style.display = "none";  
    document.getElementById("seite3").style.display = "none";  
    document.getElementById("seite4").style.display = "none";  
  }  
  
  function zeigeSeite2() {  
    document.getElementById("seite1").style.display = "none";  
    document.getElementById("seite2").style.display = "block";  
    document.getElementById("seite3").style.display = "none";  
    document.getElementById("seite4").style.display = "none";  
  }  
    
  function zeigeSeite3() {  
    document.getElementById("seite1").style.display = "none";  
    document.getElementById("seite2").style.display = "none";  
    document.getElementById("seite3").style.display = "block";  
    document.getElementById("seite4").style.display = "none";  
  }  
    
  function zeigeSeite4() {  
    document.getElementById("seite1").style.display = "none";  
    document.getElementById("seite2").style.display = "none";  
    document.getElementById("seite3").style.display = "none";  
    document.getElementById("seite4").style.display = "block";  
  }  
</script>  </body>  
</html>