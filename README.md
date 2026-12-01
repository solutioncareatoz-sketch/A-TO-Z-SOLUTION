<!DOCTYPE html>
<html lang="hi"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Daily Update Tool</title>
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#efeae2;--card:#fff;--tx:#111b21;--mu:#667781;--bd:#e9edef;--g:#00a884;--hd:#008069;color-scheme:light}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0b141a;--card:#202c33;--tx:#e9edef;--mu:#8696a0;--bd:#2a3942;--g:#00a884;--hd:#202c33;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.4 system-ui,-apple-system,"Segoe UI",sans-serif}
main{max-width:1100px;margin:0 auto;padding:14px}@media (min-width:800px){.grid{grid-template-columns:repeat(4,1fr)}.tile{padding:34px 10px}}
h1{background:var(--hd);color:#fff;font-size:19px;margin:4px 0 12px;padding:14px;border-radius:12px}h2{font-size:17px;margin:16px 0 8px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.tile{border:0;border-radius:14px;padding:22px 10px;color:#fff;font-size:16px;font-weight:600;cursor:pointer}
.c1{background:#d6453d}.c2{background:#2e9e5b}.c3{background:#e08a1e}.c4{background:#3a6fd8}.c5{background:#8a4fc7}.c6{background:#4b5563}.c7{background:#c2307a}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:12px;margin-bottom:10px}
label{display:block;font-size:13px;color:var(--mu);margin:8px 0 3px}
input,select,textarea{width:100%;padding:10px;border:1px solid var(--bd);border-radius:8px;background:var(--bg);color:var(--tx);font:inherit}
textarea{min-height:120px;font-family:ui-monospace,monospace;font-size:12px}
button.b{padding:10px 14px;border:0;border-radius:8px;background:var(--g);color:#fff;font:inherit;font-weight:600;cursor:pointer;margin:8px 6px 0 0}
button.s{background:transparent;color:var(--g);border:1px solid var(--g)}
.top{display:flex;align-items:center;gap:10px;margin-bottom:6px}
.back{border:1px solid var(--bd);background:var(--card);color:var(--tx);border-radius:8px;padding:8px 12px;cursor:pointer;font:inherit}
.row{display:flex;justify-content:space-between;gap:8px;padding:11px 12px;border-bottom:1px solid var(--bd);cursor:pointer}
.row:last-child{border:0}.mu{color:var(--mu);font-size:13px}
.pill{display:inline-block;padding:2px 8px;border-radius:99px;font-size:12px;color:#fff}
.o{background:#d6453d}.i{background:#2e9e5b}.u{background:#e08a1e}
.opts{display:flex;gap:6px;flex-wrap:wrap;margin:8px 0}
.opts button{flex:1;min-width:90px;padding:9px;border-radius:8px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font:inherit;cursor:pointer}
.opts button.on{background:var(--g);color:#fff;border-color:var(--g)}
.tw{overflow-x:auto}table{width:100%;border-collapse:collapse;font-size:14px}th,td{text-align:left;padding:7px 6px;border-bottom:1px solid var(--bd);white-space:nowrap}
.empty{color:var(--mu);padding:14px;text-align:center}
</style></head><body><main id="app"></main>
<script>
var NAMES={out:"Shop Out",in:"Shop In",use:"Use Material Site"},CLS={out:"o",in:"i",use:"u"};
var db={entries:[],parties:[],paid:{}};
try{var s=localStorage.getItem("dut");if(s)db=JSON.parse(s)}catch(e){}
function save(){try{localStorage.setItem("dut",JSON.stringify(db))}catch(e){}}
function $(id){return document.getElementById(id)}
function esc(t){return String(t==null?"":t).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function today(){var d=new Date();return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0")}
function pill(t){return '<span class="pill '+CLS[t]+'">'+NAMES[t]+'</span>'}
var app=$("app");
function top(title,back){return '<div class="top"><button class="back" onclick="home()">← Home</button></div><h1>'+title+'</h1>'}
function home(){
  var t=[["out","Shop Out","c1"],["in","Shop In","c2"],["use","Use Material Site","c3"],["ledger","Ledger","c4"],["day","Day Book","c5"],["io","Import / Export","c6"],["pay","Payment Reminder","c7"]];
  app.innerHTML='<h1>Daily Update</h1><div class="grid">'+t.map(function(x){return '<button class="tile '+x[2]+'" onclick="go(\''+x[0]+'\')">'+x[1]+'</button>'}).join("")+'</div>';
}
function go(v){({out:entryView,in:entryView,use:entryView,ledger:ledger,day:day,io:io,pay:pay})[v](v)}
var draft={};
function entryView(t){
  var d=draft[t]||{},h=top(NAMES[t]);
  h+='<div class="card"><label>Party name</label><input id="p" list="pl" value="'+esc(d.party)+'"><datalist id="pl">'+db.parties.map(function(p){return '<option value="'+esc(p)+'">'}).join("")+'</datalist>'
  +'<label>Staff name</label><input id="s" value="'+esc(d.staff)+'"><label>Date</label><input id="d" type="date" value="'+(d.date||today())+'">'
  +'<label>Product name</label><input id="n" value="'+esc(d.product)+'"><label>Qty</label><input id="q" type="number" step="any" value="'+esc(d.qty)+'">'
  +'<button class="b" onclick="addEntry(\''+t+'\')">Save</button><button class="b s" onclick="draft[\''+t+'\']=null;entryView(\''+t+'\')">Clear</button></div>';
  if(t!="out"){
    var o=db.entries.filter(function(e){return e.tab=="out"}).slice().reverse();
    h+='<h2>Shop Out ka data (Edit dabao, badlo, Save karo)</h2><div class="card">'+(o.length?o.map(function(e){return '<div class="row" onclick="copyFrom(\''+t+'\','+e.id+')"><span>'+esc(e.party)+' · '+esc(e.product)+' × '+esc(e.qty)+'<br><span class="mu">'+e.date+' · '+esc(e.staff)+'</span></span><b>Edit</b></div>'}).join(""):'<div class="empty">Shop Out mein abhi entry nahi</div>')+'</div>';
  }
  var m=db.entries.filter(function(e){return e.tab==t}).slice().reverse();
  h+='<h2>'+NAMES[t]+' ki entries</h2><div class="card tw">'+(m.length?'<table><tr><th>Date</th><th>Party</th><th>Staff</th><th>Product</th><th>Qty</th><th></th></tr>'+m.map(function(e){return '<tr><td>'+e.date+'</td><td>'+esc(e.party)+'</td><td>'+esc(e.staff)+'</td><td>'+esc(e.product)+'</td><td>'+esc(e.qty)+'</td><td><a href="#" onclick="delE('+e.id+',\''+t+'\');return false">hatao</a></td></tr>'}).join("")+'</table>':'<div class="empty">Abhi koi entry nahi</div>')+'</div>';
  app.innerHTML=h;window.scrollTo(0,0);
}
function copyFrom(t,id){var e=db.entries.filter(function(x){return x.id==id})[0];draft[t]={party:e.party,staff:e.staff,date:e.date,product:e.product,qty:e.qty};entryView(t)}
function addEntry(t){
  var e={id:Date.now()+Math.floor(Math.random()*1000),tab:t,party:$("p").value.trim(),staff:$("s").value.trim(),date:$("d").value,product:$("n").value.trim(),qty:$("q").value};
  if(!e.party||!e.date||!e.product){alert("Party, date aur product zaroori hain");return}
  db.entries.push(e);if(db.parties.indexOf(e.party)<0)db.parties.push(e.party);
  draft[t]=null;save();entryView(t);
}
function delE(id,t){if(!confirm("Ye entry hata dein?"))return;db.entries=db.entries.filter(function(e){return e.id!=id});save();entryView(t)}
function table(list){return '<div class="tw"><table><tr><th>Date</th><th>Tab</th><th>Staff</th><th>Product</th><th>Qty</th></tr>'+list.map(function(e){return '<tr><td>'+e.date+'</td><td>'+pill(e.tab)+'</td><td>'+esc(e.staff)+'</td><td>'+esc(e.product)+'</td><td>'+esc(e.qty)+'</td></tr>'}).join("")+'</table></div>'}
function ledger(){
  var h=top("Ledger")+'<div class="card">'+(db.parties.length?db.parties.slice().sort().map(function(p,i){return '<div class="row" onclick="ledParty('+i+')"><span>'+esc(p)+'</span><span class="mu">'+db.entries.filter(function(e){return e.party==p}).length+' entries</span></div>'}).join(""):'<div class="empty">Abhi koi party nahi</div>')+'</div>';
  app.innerHTML=h;
}
function ledParty(i,f){
  var p=db.parties.slice().sort()[i];f=f||"all";
  var l=db.entries.filter(function(e){return e.party==p&&(f=="all"||e.tab==f)}).sort(function(a,b){return a.date<b.date?-1:1});
  var h='<div class="top"><button class="back" onclick="ledger()">← Ledger</button></div><h1>'+esc(p)+'</h1><div class="opts">'+["all","out","in","use"].map(function(k){return '<button class="'+(k==f?"on":"")+'" onclick="ledParty('+i+',\''+k+'\')">'+(k=="all"?"All":NAMES[k])+'</button>'}).join("")+'</div><div class="card">'+(l.length?table(l):'<div class="empty">Is tab mein entry nahi</div>')+'</div>';
  app.innerHTML=h;
}
var dr={};
function day(){
  var h=top("Day Book")+'<div class="card"><label>From date</label><input id="f" type="date" value="'+(dr.f||today())+'"><label>To date</label><input id="t" type="date" value="'+(dr.t||today())+'"><button class="b" onclick="dayShow()">Dikhao</button></div><div id="dl"></div>';
  app.innerHTML=h;if(dr.f)dayShow();
}
function dayShow(){
  dr={f:$("f").value,t:$("t").value};
  var seen={},l=[];db.entries.filter(function(e){return e.date>=dr.f&&e.date<=dr.t}).sort(function(a,b){return a.date<b.date?-1:1}).forEach(function(e){var k=e.date+"|"+e.party;if(!seen[k]){seen[k]=1;l.push({date:e.date,party:e.party})}});
  window.dayL=l;
  $("dl").innerHTML='<div class="card">'+(l.length?l.map(function(x,i){return '<div class="row" onclick="dayOpen('+i+')"><span><b>'+x.date+'</b> · '+esc(x.party)+'</span><span class="mu">›</span></div><div id="dd'+i+'"></div>'}).join(""):'<div class="empty">Is date range mein entry nahi</div>')+'</div>';
}
function dayOpen(i,t){
  var x=window.dayL[i],box=$("dd"+i);
  if(!t&&box.innerHTML){box.innerHTML="";return}
  var h='<div class="opts">'+["out","in","use"].map(function(k){return '<button class="'+(k==t?"on":"")+'" onclick="dayOpen('+i+',\''+k+'\')">'+NAMES[k]+'</button>'}).join("")+'</div>';
  if(t){var l=db.entries.filter(function(e){return e.date==x.date&&e.party==x.party&&e.tab==t});h+=l.length?table(l):'<div class="empty">Is tab mein entry nahi</div>'}
  box.innerHTML=h;
}
function io(){
  app.innerHTML=top("Import / Export")+'<div class="card"><b>Export</b><p class="mu">Saara data JSON mein. Download na ho to Copy karke save kar lo.</p><button class="b" onclick="exp()">Export</button><button class="b s" onclick="cp()">Copy</button><textarea id="ex" readonly placeholder="Export dabao"></textarea></div>'
  +'<div class="card"><b>Import</b><label>JSON file chuno</label><input type="file" id="fi" accept=".json,application/json"
