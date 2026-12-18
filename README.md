<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<title>كورة تايم</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
:root{--bg:#0e121b;--card:#161c2a;--c2:#1b2233;--txt:#e8ecf4;--mut:#8a93a6;--acc:#19e3b1;--red:#ff4d5e}
*{box-sizing:border-box;margin:0;padding:0;font-family:system-ui,Tahoma,sans-serif}
html,body{height:100%;background:var(--bg);color:var(--txt)}
body{display:flex;flex-direction:column;max-width:520px;margin:auto}
.top{display:flex;align-items:center;justify-content:space-between;padding:14px 16px}
.logo{font-weight:800;font-size:20px;color:var(--acc)}
.dn{display:flex;align-items:center;gap:14px;padding:4px 16px 10px;font-size:17px;font-weight:700;color:var(--mut)}
.dn button{background:var(--c2);border:0;color:var(--txt);width:36px;height:36px;border-radius:10px;font-size:20px}
main{flex:1;overflow-y:auto;padding:0 12px 12px}
.lg{display:flex;align-items:center;gap:10px;background:var(--c2);border-radius:14px;padding:12px 14px;margin:14px 0 8px;font-weight:700}
.lg img{width:24px;height:24px;object-fit:contain}
.m{display:flex;align-items:center;background:var(--card);border:1px solid #232b3d;border-radius:16px;padding:14px 10px;margin-bottom:8px;cursor:pointer}
.t{display:flex;align-items:center;gap:8px;flex:1;font-weight:600;font-size:15px;min-width:0}
.t.b{justify-content:flex-end}
.t img{width:44px;height:44px;object-fit:contain;flex:none}
.t span{overflow:hidden;text-overflow:ellipsis}
.tm{background:var(--c2);border-radius:14px;padding:9px 12px;font-weight:700;font-size:16px;margin:0 6px;white-space:nowrap;text-align:center;min-width:84px}
.tm small{display:block;color:var(--red);font-size:11px}
.ad{display:block;margin:6px 12px;border:1px dashed #2c3550;border-radius:10px;padding:8px;text-align:center;font-size:12px;color:var(--mut);text-decoration:none}
.by{text-align:center;color:var(--mut);font-size:12px;padding:4px}
nav{display:flex;background:#121826;border-top:1px solid #232b3d;padding:8px 4px}
nav button{flex:1;background:none;border:0;color:var(--mut);font-size:12px;display:flex;flex-direction:column;align-items:center;gap:4px}
nav button i{font-style:normal;font-size:24px}
nav button.on{color:var(--acc)}
.msg{text-align:center;color:var(--mut);padding:30px 10px;line-height:1.8}
.card{background:var(--card);border-radius:14px;padding:14px;margin:10px 0;line-height:1.8}
.card h4{margin-bottom:4px}
input,textarea,select{width:100%;background:var(--c2);border:1px solid #2c3550;color:var(--txt);border-radius:10px;padding:11px;margin:5px 0;font-size:15px}
.btn{background:var(--acc);color:#04251d;border:0;border-radius:10px;padding:11px 16px;font-weight:800;font-size:15px;margin:5px 0}
.btn.x{background:var(--red);color:#fff;padding:6px 10px;font-size:12px}
table{width:100%;border-collapse:collapse;font-size:13px}
td,th{padding:8px 4px;text-align:center;border-bottom:1px solid #232b3d}
td.n{text-align:right}
#md{position:fixed;inset:0;background:var(--bg);overflow-y:auto;padding:14px;display:none;max-width:520px;margin:auto}
</style>
</head>
<body>
<div class="top"><div class="logo">كورة تايم</div><div style="color:var(--mut)" id="live"></div></div>
<div class="dn" id="dn"><button id="pv">›</button><span id="dl"></span><button id="nx">‹</button></div>
<main id="main"></main>
<a class="ad" id="ad" style="display:none"></a>
<div class="by">علاء</div>
<nav id="nav">
<button data-t="m" class="on"><i>⚽</i>المباريات</button>
<button data-t="n"><i>📰</i>الأخبار</button>
<button data-t="c"><i>🎁</i>المسابقة</button>
<button data-t="s"><i>📊</i>الترتيب</button>
<button data-t="x"><i>⋯</i>المزيد</button>
</nav>
<div id="md"></div>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script>
/* ===== 1) حط مفتاح API-Football هنا ===== */
var API_KEY="ضع_مفتاح_API_هنا";

/* ===== 2) حط إعدادات Firebase بتاعتك هنا (اللي بعتها قبل كده) ===== */
var FB={
  apiKey:"ضع_apiKey_هنا",
  authDomain:"kora-time-4fc39.firebaseapp.com",
  projectId:"kora-time-4fc39",
  appId:"ضع_appId_هنا"
};

var fdb=null,auth=null;
try{firebase.initializeApp(FB);fdb=firebase.firestore();auth=firebase.auth();}catch(e){}

/* الدوريات المشهورة بالترتيب (الكبيرة الأول) */
var LG=[2,3,848,39,140,135,78,61,307,12,20,233,45,1,4,6,9];
var LGN={2:"دوري أبطال أوروبا",3:"الدوري الأوروبي",848:"دوري المؤتمر",39:"الدوري الإنجليزي",140:"الدوري الإسباني",135:"الدوري الإيطالي",78:"الدوري الألماني",61:"الدوري الفرنسي",307:"دوري روشن السعودي",12:"دوري أبطال أفريقيا",20:"الكونفدرالية الأفريقية",233:"الدوري المصري",45:"كأس الاتحاد الإنجليزي",1:"كأس العالم",4:"يورو",6:"كأس أمم أفريقيا",9:"كوبا أمريكا"};
var TN={"Bayern Munich":"بايرن ميونخ","Real Madrid":"ريال مدريد","Barcelona":"برشلونة","Atletico Madrid":"أتلتيكو مدريد","Manchester City":"مانشستر سيتي","Manchester United":"مانشستر يونايتد","Liverpool":"ليفربول","Arsenal":"أرسنال","Chelsea":"تشيلسي","Tottenham":"توتنهام","Newcastle":"نيوكاسل","Aston Villa":"أستون فيلا","Inter":"إنتر ميلان","AC Milan":"ميلان","Juventus":"يوفنتوس","Napoli":"نابولي","Roma":"روما","Lazio":"لاتسيو","Lecce":"ليتشي","Frosinone":"فروزينوني","Borussia Dortmund":"دورتموند","Bayer Leverkusen":"ليفركوزن","Werder Bremen":"فيردر بريمن","Paris Saint Germain":"باريس سان جيرمان","Marseille":"مارسيليا","Al-Hilal":"الهلال","Al Hilal":"الهلال","Al-Nassr":"النصر","Al Nassr":"النصر","Al-Ittihad":"الاتحاد","Al Ittihad":"الاتحاد","Al-Ahli":"الأهلي","Al Ahli Jeddah":"الأهلي","Al-Khaleej":"الخليج","Al-Taawoun":"التعاون","Al-Fayha":"الفيحاء","Al-Ettifaq":"الاتفاق","Al-Shabab":"الشباب","Al-Ahly":"الأهلي المصري","Al Ahly":"الأهلي المصري","Zamalek":"الزمالك","Pyramids FC":"بيراميدز","Pyramids":"بيراميدز","Al Ittihad Alexandria":"الاتحاد السكندري","Al Masry":"المصري","Ismaily":"الإسماعيلي","Wydad Casablanca":"الوداد","Raja Casablanca":"الرجاء","Esperance Sportive De Tunis":"الترجي","Mamelodi Sundowns":"صن داونز"};
function tn(n){return TN[n]||n}
function esc(s){return String(s==null?"":s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}

var $=function(i){return document.getElementById(i)};
var tab="m",off=0;
var DAYS=["الأحد","الإثنين","الثلاثاء","الأربعاء","الخميس","الجمعة","السبت"];

/* ===== API مع حفظ مؤقت 10 دقايق عشان نوفر الطلبات ===== */
function api(path){
  var k="kt_"+path,now=Date.now();
  try{var c=JSON.parse(localStorage.getItem(k));if(c&&now-c.t<600000)return Promise.resolve(c.d);}catch(e){}
  if(API_KEY.indexOf("ضع_")==0)return Promise.reject(new Error("لسه ما حطيتش مفتاح API في أول الكود."));
  return fetch("https://v3.football.api-sports.io/"+path,{headers:{"x-apisports-key":API_KEY}})
  .then(function(r){return r.json()}).then(function(j){
    var er=j.errors;if(er&&(Array.isArray(er)?er.length:Object.keys(er).length)){throw new Error(JSON.stringify(er))}
    try{localStorage.setItem(k,JSON.stringify({t:now,d:j.response}))}catch(e){}
    return j.response;
  });
}
function ymd(d){return d.getFullYear()+"-"+("0"+(d.getMonth()+1)).slice(-2)+"-"+("0"+d.getDate()).slice(-2)}
function dayObj(){var d=new Date();d.setDate(d.getDate()+off);return d}
function hm(iso){var d=new Date(iso),h=d.getHours(),m=("0"+d.getMinutes()).slice(-2),p=h>=12?"م":"ص";h=h%12||12;return ("0"+h).slice(-2)+":"+m+" "+p}

/* ===== المباريات ===== */
function showDate(){
  var d=dayObj();
  $("dl").textContent=DAYS[d.getDay()]+"، "+("0"+d.getDate()).slice(-2)+"/"+("0"+(d.getMonth()+1)).slice(-2)+"/"+d.getFullYear();
  $("pv").style.visibility=off<=-1?"hidden":"visible";
  $("nx").style.visibility=off>=1?"hidden":"visible";
}
function loadMatches(){
  $("main").innerHTML='<div class="msg">جاري التحميل...</div>';
  api("fixtures?date="+ymd(dayObj())+"&timezone="+encodeURIComponent(Intl.DateTimeFormat().resolvedOptions().timeZone||"Africa/Cairo"))
  .then(function(r){
    var g={};
    r.forEach(function(f){var id=f.league.id;if(LG.indexOf(id)<0)return;(g[id]=g[id]||[]).push(f)});
    var h="";
    LG.forEach(function(id){
      if(!g[id])return;
      g[id].sort(function(a,b){return a.fixture.timestamp-b.fixture.timestamp});
      h+='<div class="lg"><img src="'+esc(g[id][0].league.logo)+'" alt=""><span>'+esc(LGN[id]||g[id][0].league.name)+'</span></div>';
      g[id].forEach(function(f){
        var s=f.fixture.status.short,live=["1H","2H","HT","ET","P","BT","LIVE"].indexOf(s)>=0;
        var mid;
        if(live)mid=f.goals.home+" - "+f.goals.away+"<small>"+(s=="HT"?"استراحة":f.fixture.status.elapsed+"'")+"</small>";
        else if(["FT","AET","PEN"].indexOf(s)>=0)mid=f.goals.home+" - "+f.goals.away+"<small style='color:var(--mut)'>انتهت</small>";
        else if(s=="NS"||s=="TBD")mid=hm(f.fixture.date);
        else mid=esc(s);
        h+='<div class="m" data-id="'+f.fixture.id+'"><div class="t"><img src="'+esc(f.teams.home.logo)+'" alt=""><span>'+esc(tn(f.teams.home.name))+'</span></div><div class="tm">'+mid+'</div><div class="t b"><span>'+esc(tn(f.teams.away.name))+'</span><img src="'+esc(f.teams.away.logo)+'" alt=""></div></div>';
      });
    });
    $("main").innerHTML=h||'<div class="msg">مفيش مباريات مشهورة في اليوم ده.</div>';
  }).catch(function(e){$("main").innerHTML='<div class="msg">حصلت مشكلة:<br>'+esc(e.message)+'</div>'});
}

/* ===== تفاصيل المباراة والتشكيلة ===== */
function openMatch(id){
  var md=$("md");md.style.display="block";md.innerHTML='<button class="btn" onclick="closeMd()">رجوع ›</button><div class="msg">جاري التحميل...</div>';
  Promise.all([api("fixtures?id="+id),api("fixtures/lineups?fixture="+id),api("fixtures/events?fixture="+id)]).then(function(a){
    var f=a[0][0],L=a[1],E=a[2];
    var h='<button class="btn" onclick="closeMd()">رجوع ›</button>';
    h+='<div class="card" style="text-align:center"><h4>'+esc(tn(f.teams.home.name))+' '+(f.goals.home==null?"":f.goals.home)+' - '+(f.goals.away==null?"":f.goals.away)+' '+esc(tn(f.teams.away.name))+'</h4>'+esc(LGN[f.league.id]||f.league.name)+'<br>'+hm(f.fixture.date)+'</div>';
    if(E.length){h+='<div class="card"><h4>أحداث المباراة</h4>';E.forEach(function(e){var ic=e.type=="Goal"?"⚽":e.type=="Card"?(e.detail.indexOf("Red")>=0?"🟥":"🟨"):"🔁";h+=e.time.elapsed+"' "+ic+" "+esc(e.player.name||"")+" ("+esc(tn(e.team.name))+")<br>"});h+='</div>'}
    if(L.length){L.forEach(function(t){h+='<div class="card"><h4>تشكيلة '+esc(tn(t.team.name))+(t.formation?" ("+esc(t.formation)+")":"")+'</h4>';t.startXI.forEach(function(p){h+=esc(p.player.number)+" - "+esc(p.player.name)+"<br>"});h+='<h4 style="margin-top:8px">الاحتياطي</h4>';t.substitutes.forEach(function(p){h+=esc(p.player.number)+" - "+esc(p.player.name)+"<br>"});h+='</div>'})}
    else h+='<div class="msg">التشكيلة بتظهر قبل المباراة بحوالي ساعة.</div>';
    md.innerHTML=h;
  }).catch(function(e){md.innerHTML='<button class="btn" onclick="closeMd()">رجوع ›</button><div class="msg">'+esc(e.message)+'</div>'});
}
function closeMd(){$("md").style.display="none"}

/* ===== الأخبار ===== */
function loadNews(){
  if(!fdb){$("main").innerHTML='<div class="msg">Firebase مش متظبط.</div>';return}
  $("main").innerHTML='<div class="msg">جاري التحميل...</div>';
  fdb.collection("news").orderBy("ts","desc").limit(30).get().then(function(q){
    var h="";q.forEach(function(d){var n=d.data();h+='<div class="card"><h4>'+esc(n.title)+'</h4>'+esc(n.body)+(n.ts?'<div style="color:var(--mut);font-size:12px">'+new Date(n.ts).toLocaleDateString("ar-EG")+'</div>':"")+'</div>'});
    $("main").innerHTML=h||'<div class="msg">مفيش أخبار لسه.</div>';
  }).catch(function(e){$("main").innerHTML='<div class="msg">'+esc(e.message)+'</div>'});
}

/* ===== الترتيب ===== */
function loadTable(id){
  id=id||39;
  var sel='<select id="ls">'+[39,140,135,78,61,307,233,2,12].map(function(i){return '<option value="'+i+'"'+(i==id?" selected":"")+'>'+LGN[i]+'</option>'}).join("")+'</select>';
  $("main").innerHTML=sel+'<div class="msg">جاري التحميل...</div>';
  $("ls").onchange=function(){loadTable(+this.value)};
  var d=new Date(),season=d.getMonth()>=6?d.getFullYear():d.getFullYear()-1;
  api("standings?league="+id+"&season="+season).then(function(r){
    var rows=(r[0]&&r[0].league.standings[0])||[];
    var h=sel+'<div class="card"><table><tr><th>#</th><th class="n">الفريق</th><th>لعب</th><th>+/-</th><th>نقاط</th></tr>';
    rows.forEach(function(t){h+='<tr><td>'+t.rank+'</td><td class="n">'+esc(tn(t.team.name))+'</td><td>'+t.all.played+'</td><td>'+t.goalsDiff+'</td><td><b>'+t.points+'</b></td></tr>'});
    $("main").innerHTML=h+'</table></div>';
    $("ls").onchange=function(){loadTable(+this.value)};
  }).catch(function(e){$("main").innerHTML=sel+'<div class="msg">الترتيب مش متاح دلوقتي في الباقة المجانية.<br>'+esc(e.message)+'</div>';$("ls").onchange=function(){loadTable(+this.value)}});
}

/* ===== المزيد + لوحة التحكم ===== */
function loadMore(){
  var u=auth&&auth.currentUser;
  if(!u){
    $("main").innerHTML='<div class="card"><h4>دخول المدير</h4><input id="em" type="email" placeholder="الإيميل"><input id="pw" type="password" placeholder="الباسورد"><button class="btn" id="lg">دخول</button><div id="er" style="color:var(--red)"></div></div>';
    $("lg").onclick=function(){auth.signInWithEmailAndPassword($("em").value,$("pw").value).then(loadMore).catch(function(e){$("er").textContent=e.message})};
    return;
  }
  $("main").innerHTML='<div class="card"><h4>إضافة خبر</h4><input id="nt" placeholder="العنوان"><textarea id="nb" rows="4" placeholder="الخبر"></textarea><button class="btn" id="an">نشر</button></div>'+
  '<div class="card"><h4>الإعلان الصغير</h4><input id="at" placeholder="نص الإعلان"><input id="al" placeholder="رابط الإعلان (اختياري)"><button class="btn" id="sa">حفظ الإعلان</button><button class="btn x" id="da">مسح الإعلان</button></div>'+
  '<div class="card"><h4>حذف أخبار</h4><div id="dl2"></div></div><button class="btn x" id="lo">خروج</button>';
  $("an").onclick=function(){if(!$("nt").value)return;fdb.collection("news").add({title:$("nt").value,body:$("nb").value,ts:Date.now()}).then(function(){alert("تم النشر");loadMore()}).catch(function(e){alert(e.message)})};
  $("sa").onclick=function(){fdb.doc("settings/ad").set({text:$("at").value,link:$("al").value}).then(function(){alert("تم");loadAd()}).catch(function(e){alert(e.message)})};
  $("da").onclick=function(){fdb.doc("settings/ad").set({text:"",link:""}).then(loadAd)};
  $("lo").onclick=function(){auth.signOut().then(loadMore)};
  fdb.collection("news").orderBy("ts","desc").limit(20).get().then(function(q){
    var h="";q.forEach(function(d){h+=esc(d.data().title)+' <button class="btn x" data-d="'+d.id+'">حذف</button><br>'});
    $("dl2").innerHTML=h||"مفيش أخبار";
    $("dl2").onclick=function(e){var i=e.target.getAttribute("data-d");if(i)fdb.collection("news").doc(i).delete().then(loadMore)};
  });
}

/* ===== الإعلان ===== */
function loadAd(){
  if(!fdb)return;
  fdb.doc("settings/ad").get().then(function(d){
    var a=d.exists?d.data():{},el=$("ad");
    if(a.text){el.textContent=a.text;el.style.display="block";if(a.link)el.href=a.link;else el.removeAttribute("href")}
    else el.style.display="none";
  }).catch(function(){});
}

/* ===== التنقل ===== */
function go(t){
  tab=t;
  document.querySelectorAll("nav button").forEach(function(b){b.className=b.getAttribute("data-t")==t?"on":""});
  $("dn").style.display=t=="m"?"flex":"none";
  if(t=="m"){showDate();loadMatches()}
  else if(t=="n")loadNews();
  else if(t=="s")loadTable();
  else if(t=="x")loadMore();
  else $("main").innerHTML='<div class="msg">المسابقة قريبًا 🎁</div>';
}
$("nav").onclick=function(e){var b=e.target.closest("button");if(b)go(b.getAttribute("data-t"))};
$("pv").onclick=function(){if(off>-1){off--;showDate();loadMatches()}};
$("nx").onclick=function(){if(off<1){off++;showDate();loadMatches()}};
$("main").onclick=function(e){var m=e.target.closest(".m");if(m)openMatch(m.getAttribute("data-id"))};
if(auth)auth.onAuthStateChanged(function(){if(tab=="x")loadMore()});
loadAd();go("m");
</script>
</body>
</html>
