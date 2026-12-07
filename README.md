# paul08151214.github.io
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Hip-Hop Quiz</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;padding:25px;
 font-family:Arial,sans-serif;
 color:white;
 background:linear-gradient(135deg,#111,#292044,#111);
}
.container{max-width:850px;margin:auto}
header{text-align:center;padding:30px 10px}
h1{font-size:clamp(32px,7vw,55px);margin:10px}
header p{color:#ccc}
.question{
 background:#211d30;
 border:1px solid #49405f;
 border-radius:15px;
 padding:20px;margin:18px 0;
}
.question h3{margin-top:0}
label{
 display:block;background:#302a43;
 padding:13px;margin:9px 0;
 border-radius:9px;cursor:pointer;
 border:2px solid transparent;
}
label:hover{border-color:#a78bfa}
input{margin-right:9px}
.correct{background:#14532d!important;border-color:#22c55e!important}
.wrong{background:#7f1d1d!important;border-color:#ef4444!important}
button{
 background:#a78bfa;color:#171123;
 border:0;padding:15px 28px;
 font-size:17px;font-weight:bold;
 border-radius:10px;cursor:pointer;
}
button:hover{background:#c4b5fd}
#result{
 display:none;background:#211d30;
 padding:25px;border-radius:15px;
 margin-top:25px;text-align:center;
}
.small{color:#bbb;font-size:14px}
</style>
</head>
<body>
<div class="container">
<header>
 <div style="font-size:48px">🎤 🎧 🎵</div>
 <h1>HIP-HOP QUIZ</h1>
 <p>Von der Straßenparty zum weltweiten Sprachrohr</p>
 <p>Teste dein Wissen mit 15 Fragen!</p>
</header>

<form id="quiz"></form>
<div style="text-align:center;margin:25px">
 <button type="button" onclick="finishQuiz()">FERTIG – AUSWERTEN</button>
</div>
<div id="result"></div>
</div>

<script>
const questions = [
["Wo entstand Hip-Hop?",["South Bronx in New York","Los Angeles","London","Berlin"],0],
["Wann entstand Hip-Hop ungefähr?",["In den 1950ern","Anfang der 1970er","In den 1990ern","Im Jahr 2000"],1],
["In welchem Land entstand Hip-Hop?",["Deutschland","Frankreich","USA","Jamaika"],2],
["Welcher DJ ist für eine bekannte Party 1973 berühmt?",["DJ Snake","DJ Kool Herc","David Guetta","Dr. Dre"],1],
["Welche Probleme gab es in der South Bronx in den 1970ern?",["Armut und Arbeitslosigkeit","Zu viele Arbeitsplätze","Zu viele Schulen","Keine Musik"],0],
["Warum veranstalteten Jugendliche Blockpartys?",["Um Geld zu verdienen","Um gemeinsam Musik zu hören und zu tanzen","Um Sportwettkämpfe zu machen","Um Filme zu drehen"],1],
["Was machten DJs bei den frühen Hip-Hop-Partys?",["Sie spielten und mischten Musik","Sie malten Häuser","Sie drehten Filme","Sie bauten Autos"],0],
["Was bedeutet MCing im Hip-Hop?",["Musik reparieren","Rhythmisch sprechen und rappen","Tanzen lernen","Bilder malen"],1],
["Welche vier Elemente gehören klassisch zur Hip-Hop-Kultur?",["Rap, DJing, Breakdance, Graffiti","Rock, Pop, Jazz, Klassik","Fußball, Tanz, Film, Theater","Gesang, Oper, Ballett, Malerei"],0],
["In welchem Jahrzehnt wurde Hip-Hop in Deutschland besonders bekannt?",["1960er","1970er","1980er","2000er"],2],
["Was half dabei, Hip-Hop nach Deutschland zu bringen?",["Filme wie Beat Street","Weltraumreisen","Computerspiele allein","Olympische Spiele"],0],
["Welche Themen sprechen politisch engagierte Rapper häufig an?",["Rassismus und Ungerechtigkeit","Nur das Wetter","Nur Computerspiele","Nur Urlaubsreisen"],0],
["Was bedeutet Diskriminierung?",["Jemanden unfair benachteiligen","Jemandem helfen","Gemeinsam feiern","Musik aufnehmen"],0],
["Wie kann Rap gesellschaftliche Probleme sichtbar machen?",["Durch Geschichten und kritische Texte","Durch Kochrezepte","Durch Sportregeln","Durch Wetterberichte"],0],
["Warum ist Hip-Hop bis heute wichtig?",["Er verbindet Kultur, Gemeinschaft und Botschaften","Er ist nur eine Tanzart","Er findet nur in New York statt","Er hat keinen Einfluss auf Menschen"],0]
];

const form = document.getElementById("quiz");

questions.forEach((q,i)=>{
 const section=document.createElement("section");
 section.className="question";
 section.innerHTML=`<h3>Frage ${i+1} von 15</h3><p>${q[0]}</p>`;
 q[1].forEach((answer,j)=>{
  section.innerHTML+=`
   <label id="q${i}a${j}">
    <input type="radio" name="q${i}" value="${j}">
    ${String.fromCharCode(65+j)}: ${answer}
   </label>`;
 });
 form.appendChild(section);
});

function finishQuiz(){
 let score=0, unanswered=0;
 questions.forEach((q,i)=>{
  const selected=document.querySelector(`input[name="q${i}"]:checked`);
  if(!selected) unanswered++;
  q[1].forEach((answer,j)=>{
   const label=document.getElementById(`q${i}a${j}`);
   label.classList.remove("correct","wrong");
   if(j===q[2]) label.classList.add("correct");
   if(selected && Number(selected.value)===j && j!==q[2])
    label.classList.add("wrong");
  });
  if(selected && Number(selected.value)===q[2]) score++;
 });
 const result=document.getElementById("result");
 result.style.display="block";
 result.innerHTML=`
  <h2>Dein Ergebnis 🎉</h2>
  <h1>${score} / 15 Punkte</h1>
  <p>${Math.round(score/15*100)} Prozent richtig</p>
  <p>${unanswered} Fragen nicht beantwortet</p>
  <p>${score>=13?"Hervorragend! Du kennst dich super mit Hip-Hop aus!":
  score>=10?"Sehr gut! Du weißt schon eine Menge!":
  score>=7?"Gut gemacht! Einiges hast du schon gelernt.":
  "Schau dir die Präsentation noch einmal an und versuche es erneut!"}</p>
  <button onclick="location.reload()">QUIZ NEU STARTEN</button>`;
 result.scrollIntoView({behavior:"smooth"});
}
</script>
</body>
</html>
