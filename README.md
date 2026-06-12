# vida-minha1
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vida Minha ❤️</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#000;
color:#fff;
text-align:center;
padding:20px;
overflow-x:hidden;
}

.container{
max-width:900px;
margin:auto;
}

h1{
font-size:3rem;
color:#ff2d55;
text-shadow:0 0 20px red;
}

h2{
margin-top:10px;
color:white;
}

.dia{
margin:20px auto;
padding:15px;
border:2px solid #ff2d55;
border-radius:15px;
display:inline-block;
color:white;
font-size:1.4rem;
box-shadow:0 0 20px red;
}

.galeria{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
margin-top:30px;
}

.galeria img{
width:100%;
border-radius:20px;
border:3px solid white;
box-shadow:0 0 20px rgba(255,0,0,.8);
}

.texto{
margin-top:30px;
font-size:1.2rem;
line-height:1.8;
}

.texto span{
color:#ff2d55;
font-weight:bold;
}

.contador{
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:15px;
margin-top:30px;
}

.box{
background:#111;
padding:15px;
border-radius:15px;
border:1px solid red;
min-width:90px;
box-shadow:0 0 15px red;
}

.numero{
font-size:2rem;
font-weight:bold;
}

.frases{
display:flex;
flex-wrap:wrap;
justify-content:center;
gap:20px;
margin-top:30px;
}

.card{
width:280px;
padding:20px;
border:1px solid red;
border-radius:15px;
background:#111;
}

.final{
margin-top:40px;
font-size:2rem;
color:white;
}

.coracao{
font-size:60px;
color:red;
animation:pulse 1.5s infinite;
}

@keyframes pulse{
0%{transform:scale(1);}
50%{transform:scale(1.2);}
100%{transform:scale(1);}
}
</style>
</head>

<body>

<div class="container">

<h2>Para você,</h2>
<h1>VIDA MINHA ❤️</h1>

<div class="dia">
❤️ FELIZ DIA DOS NAMORADOS ❤️
</div>

<div class="galeria">
<img src="FOTO1_URL">
<img src="FOTO2_URL">
<img src="FOTO3_URL">
</div>

<div class="texto">
No dia <span>11/06/2022</span>, Deus uniu nossos caminhos e desde então
nossa história se tornou o meu maior presente.

Obrigado, <span>VIDA MINHA</span>, por cada sorriso, cada abraço,
cada momento e por fazer meus dias mais felizes.

Que Deus continue guiando nossos passos,
pois tenho certeza que Ele tem um propósito lindo para nós dois. ❤️
</div>

<h2 style="margin-top:30px;">
Juntos desde 11/06/2022
</h2>

<div class="contador">

<div class="box">
<div id="anos" class="numero">0</div>
ANOS
</div>

<div class="box">
<div id="dias" class="numero">0</div>
DIAS
</div>

<div class="box">
<div id="horas" class="numero">0</div>
HORAS
</div>

<div class="box">
<div id="minutos" class="numero">0</div>
MINUTOS
</div>

<div class="box">
<div id="segundos" class="numero">0</div>
SEGUNDOS
</div>

</div>

<div class="frases">

<div class="card">
❤️ Você é meu lar, meu abrigo e meu lugar favorito.
</div>

<div class="card">
❤️ Você transforma os dias comuns em momentos inesquecíveis.
</div>

</div>

<div class="final">
EU TE AMO VIDA MINHA ❤️
</div>

<div class="coracao">
❤️
</div>

</div>

<script>

const inicio = new Date("2022-06-11T00:00:00");

function atualizar(){

const agora = new Date();

let diff = agora - inicio;

let segundos = Math.floor(diff/1000);
let minutos = Math.floor(segundos/60);
let horas = Math.floor(minutos/60);
let dias = Math.floor(horas/24);

let anos = Math.floor(dias/365);

dias = dias % 365;
horas = horas % 24;
minutos = minutos % 60;
segundos = segundos % 60;

document.getElementById("anos").innerText=anos;
document.getElementById("dias").innerText=dias;
document.getElementById("horas").innerText=horas;
document.getElementById("minutos").innerText=minutos;
document.getElementById("segundos").innerText=segundos;

}

setInterval(atualizar,1000);
atualizar();

</script>

</body>
</html>
