# -taro-site.
    index.html.
🔮 Таро Да / Нет

Введите вопрос:

[________________]

[Вытянуть карту]

🃏 Карта дня 
╔════════════╗
║    🌙      ║
║   ЗВЕЗДА   ║
║            ║
╚════════════╝

Ответ: ДА

Карта говорит о надежде,
удаче и благоприятном исходе. 
┌─────────────┐
│ ✦ ✦ ✦ ✦ ✦ │
│     ☾      │
│  ✧ 🔮 ✧    │
│     ☼      │
│ ✦ ✦ ✦ ✦ ✦ │
└─────────────┘ 
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Таро Да Нет</title>

<style>

body{
background:#0d1028;
color:white;
font-family:Arial;
text-align:center;
padding:30px;
}

h1{
color:gold;
}

input{
width:300px;
padding:10px;
border-radius:10px;
border:none;
}

button{
padding:12px 20px;
margin-top:10px;
border:none;
border-radius:10px;
background:gold;
cursor:pointer;
font-weight:bold;
}

.card{
margin:30px auto;
width:220px;
height:340px;
background:#1b1f4d;
border:3px solid gold;
border-radius:15px;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
font-size:22px;
}

.answer{
font-size:30px;
font-weight:bold;
margin-top:20px;
}

</style>
</head>
<body>

<h1>🔮 Таро Да / Нет</h1>

<input id="question"
placeholder="Введите вопрос">

<br>

<button onclick="drawCard()">
Вытянуть карту
</button>

<div id="result"></div>

<script>

const cards = [

{
name:"Солнце",
answer:"ДА",
text:"Успех и благоприятный исход."
},

{
name:"Звезда",
answer:"ДА",
text:"Надежда и исполнение желания."
},

{
name:"Колесо Фортуны",
answer:"ДА",
text:"Удача на вашей стороне."
},

{
name:"Луна",
answer:"НЕТ",
text:"Много неизвестного."
},

{
name:"Башня",
answer:"НЕТ",
text:"Сейчас неподходящее время."
},

{
name:"Повешенный",
answer:"ПОЗЖЕ",
text:"Нужно подождать."
}

];

function drawCard(){

const card =
cards[Math.floor(Math.random()*cards.length)];

document.getElementById("result").innerHTML=`

<div class="card">

<div>✨</div>

<h2>${card.name}</h2>

</div>

<div class="answer">

${card.answer}

</div>

<p>${card.text}</p>

`;

}

</script>

</body>
</html>