<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Admin Panel</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body{font-family:Arial,sans-serif;background:#121212;color:white;text-align:center;margin:0;padding:0;}
header{padding:30px;background:linear-gradient(135deg,#1f4037,#99f2c8);}
h1{margin:0;}
.container{max-width:700px;margin:30px auto;}
.basvuru{background:rgba(0,0,0,0.5);padding:15px;margin:10px 0;border-radius:10px;text-align:left;}
button{margin:5px;padding:8px 15px;border:none;border-radius:5px;cursor:pointer;}
.kabul{background:#00ff88;color:black;}
.red{background:#ff5555;color:white;}
</style>
</head>
<body>

<header>
<h1>🔐 Admin Panel</h1>
<p>Başvuruları kabul veya reddet</p>
</header>

<div class="container" id="panel"></div>

<script>
const sifre = prompt("Admin şifresini gir:");
if(sifre !== "1234"){
  alert("Hatalı şifre!");
  document.body.innerHTML="<h2>Erişim Reddedildi</h2>";
  throw "Şifre hatalı";
}

let basvurular = JSON.parse(localStorage.getItem("basvurular") || "[]");

function goster(){
  const panel = document.getElementById("panel");
  panel.innerHTML="";
  if(basvurular.length===0){
    panel.innerHTML="<p>Başvuru yok</p>";
    return;
  }
  basvurular.forEach((b,i)=>{
    const div = document.createElement("div");
    div.className="basvuru";
    div.innerHTML=`<b>Nick:</b> ${b.nick}<br>
                   <b>Discord / Açıklama:</b> ${b.discord}<br>
                   <b>Neden:</b> ${b.neden}<br>
                   <b>Tarih:</b> ${b.tarih}<br>
                   <button class="kabul" onclick="kabul(${i})">Kabul</button>
                   <button class="red" onclick="reddet(${i})">Red</button>`;
    panel.appendChild(div);
  });
}

function kabul(i){
  const komut = `/lp user ${basvurular[i].nick} parent set whitelist`;
  alert("Başvuru kabul edildi!\nMinecraft komutu:\n" + komut);
  basvurular.splice(i,1);
  localStorage.setItem("basvurular",JSON.stringify(basvurular));
  goster();
}

function reddet(i){
  basvurular.splice(i,1);
  localStorage.setItem("basvurular",JSON.stringify(basvurular));
  goster();
}

goster();
</script>

</body>
</html>
