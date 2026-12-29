[index.html](https://github.com/user-attachments/files/36976397/index.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>غياب الأمازيغية</title>
<style>
:root{--blue:#0a84c6;--green:#1fa35c;--yellow:#f5b700;--red:#e0393e;--purple:#7b55d3;--bg:#f3f7fb;--card:#fff;--ink:#1d2b3a;--soft:#6b7a8c}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{font-family:system-ui,"Noto Sans Arabic","Noto Sans Tifinagh",sans-serif;background:var(--bg);color:var(--ink);padding-bottom:90px}
header{background:linear-gradient(120deg,var(--blue),var(--green) 60%,var(--yellow));color:#fff;padding:18px 16px 22px;border-radius:0 0 26px 26px}
header h1{font-size:21px}header p{font-size:14px;opacity:.95;margin-top:4px}
header .z{float:left;font-size:40px;color:var(--red);background:#fff;width:54px;height:54px;border-radius:50%;text-align:center;line-height:54px}
main{padding:14px;max-width:640px;margin:auto}
.card{background:var(--card);border-radius:18px;padding:14px;margin-bottom:12px;box-shadow:0 3px 12px #0a54861a}
h2{font-size:17px;margin:4px 0 10px}
input,select,textarea{width:100%;padding:12px;border:2px solid #dbe5ef;border-radius:12px;font:inherit;background:#fff;color:var(--ink);margin-bottom:8px}
textarea{min-height:120px}
button{font:inherit;font-weight:700;border:0;border-radius:12px;padding:11px 14px;background:var(--blue);color:#fff;cursor:pointer}
button.g{background:var(--green)}button.r{background:var(--red)}button.y{background:var(--yellow);color:#3a2d00}button.p{background:var(--purple)}button.o{background:#e8eef5;color:var(--ink)}
.row{display:flex;gap:8px;align-items:center}.row>*{flex:1}.row>.fit{flex:0 0 auto}
.stu{border-right:6px solid var(--blue)}
.name{font-weight:700;margin-bottom:8px}
.st{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}
.st button{background:#eef2f7;color:var(--soft);font-size:13px;padding:10px 2px}
.st .on.P{background:var(--green);color:#fff}.st .on.A{background:var(--red);color:#fff}.st .on.L{background:var(--yellow);color:#3a2d00}.st .on.E{background:var(--purple);color:#fff}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:12px}
.stat{border-radius:14px;color:#fff;text-align:center;padding:10px 2px;font-size:12px}.stat b{display:block;font-size:22px}
.bar{height:9px;background:#eef2f7;border-radius:9px;overflow:hidden;margin:6px 0}.bar i{display:block;height:100%}
small{color:var(--soft)}
nav{position:fixed;bottom:0;left:0;right:0;background:#fff;display:flex;box-shadow:0 -3px 14px #0002;padding-bottom:env(safe-area-inset-bottom)}
nav button{flex:1;background:none;color:var(--soft);border-radius:0;font-size:12px;padding:9px 0}
nav button span{display:block;font-size:22px}
nav button.on{color:var(--blue);border-top:4px solid var(--blue)}
.ov{position:fixed;inset:0;background:#0b1a2ecc;display:flex;align-items:center;justify-content:center;padding:18px;z-index:5}
.ov .card{width:100%;max-width:420px;max-height:90vh;overflow:auto;margin:0}
#toast{position:fixed;bottom:100px;left:50%;transform:translateX(-50%);background:var(--ink);color:#fff;padding:10px 18px;border-radius:30px;display:none;z-index:9;white-space:nowrap}
.empty{text-align:center;color:var(--soft);padding:30px 10px}
</style>
</head>
<body>
<header><div class="z">ⵣ</div><h1>غياب الأمازيغية</h1><p>ⵜⴰⵎⴰⵣⵉⵖⵜ • تتبع حضور التلاميذ</p></header>
<main id="main"></main>
<nav id="nav"></nav>
<div id="modal"></div>
<div id="toast"></div>
<script>
const KEY='ghiyab_v1';
const ST={P:'حاضر',A:'غائب',L:'متأخر',E:'مبرر'};
const COL={P:'var(--green)',A:'var(--red)',L:'var(--yellow)',E:'var(--purple)'};
let db={classes:[],students:[],records:{},pin:''};
try{const s=localStorage.getItem(KEY);if(s)db=JSON.parse(s)}catch(e){}
let tab='att',cls='',date=today(),query='';

const $=s=>document.querySelector(s);
function today(){const d=new Date();return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')}
function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2,7)}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function save(){try{localStorage.setItem(KEY,JSON.stringify(db))}catch(e){toast('تعذر الحفظ!')}}
function toast(m){const t=$('#toast');t.textContent=m;t.style.display='block';clearTimeout(t.h);t.h=setTimeout(()=>t.style.display='none',2200)}
function hash(s){let h=5381;for(const c of 'ⵣ'+s)h=(h*33^c.charCodeAt(0))>>>0;return String(h)}
function studs(){return db.students.filter(s=>s.c===cls).sort((a,b)=>a.n.localeCompare(b.n,'ar'))}
const rk=()=>date+'|'+cls;

/* نوافذ (confirm/prompt العاديين ما كيخدموش مزيان ف WebView) */
function modal(html){$('#modal').innerHTML='<div class="ov"><div class="card">'+html+'</div></div>'}
function closeModal(){$('#modal').innerHTML=''}
function ask(msg,yes){modal('<h2>'+esc(msg)+'</h2><div class="row"><button class="r" id="y">نعم</button><button class="o" onclick="closeModal()">لا</button></div>');$('#y').onclick=()=>{closeModal();yes()}}
function form(title,val,ok,multi){modal('<h2>'+esc(title)+'</h2>'+(multi?'<textarea id="f"></textarea>':'<input id="f">')+'<div class="row"><button class="g" id="y">حفظ</button><button class="o" onclick="closeModal()">إلغاء</button></div>');$('#f').value=val;$('#y').onclick=()=>{const v=$('#f').value.trim();if(!v)return;closeModal();ok(v)}}

function render(){
 if(!db.classes.some(c=>c.id===cls))cls=db.classes[0]?.id||'';
 const tabs=[['att','✅','المناداة'],['stu','👥','التلاميذ'],['rep','📊','الإحصائيات'],['set','⚙️','الإعدادات']];
 $('#nav').innerHTML=tabs.map(t=>`<button class="${tab===t[0]?'on':''}" onclick="go('${t[0]}')"><span>${t[1]}</span>${t[2]}</button>`).join('');
 let h='';
 if(tab!=='set'){
  if(!db.classes.length){$('#main').innerHTML='<div class="card empty">مرحبا! ابدأ بإضافة أول قسم 🎒<br><br><button class="g" onclick="addClass()">➕ إضافة قسم</button></div>';return}
  h+=`<div class="card row"><select onchange="cls=this.value;render()" style="margin:0">${db.classes.map(c=>`<option value="${c.id}" ${c.id===cls?'selected':''}>${esc(c.n)}</option>`).join('')}</select><button class="fit g" onclick="addClass()">➕ قسم</button></div>`;
 }
 h+={att:vAtt,stu:vStu,rep:vRep,set:vSet}[tab]();
 $('#main').innerHTML=h;
 if(tab==='stu')filter();
}
function go(t){tab=t;query='';render();scrollTo(0,0)}

function vAtt(){
 const list=studs(),r=db.records[rk()]||{};
 let h=`<div class="card"><small>تاريخ الحصة</small><input type="date" value="${date}" onchange="date=this.value||today();render()" style="margin:0"></div>`;
 if(!list.length)return h+'<div class="card empty">ما كاين حتى تلميذ. زيدهم من صفحة "التلاميذ" 👥</div>';
 h+='<div class="stats">'+Object.keys(ST).map(k=>`<div class="stat" style="background:${COL[k]}"><b>${list.filter(s=>r[s.id]===k).length}</b>${ST[k]}</div>`).join('')+'</div>';
 h+='<div class="row" style="margin-bottom:12px"><button class="g" onclick="allPresent()">✔ الباقي حاضر</button><button class="o fit" onclick="clearDay()">مسح الحصة</button></div>';
 return h+list.map((s,i)=>`<div class="card stu" style="border-color:${COL[r[s.id]]||'#cfd9e4'}"><div class="name">${i+1}. ${esc(s.n)}</div><div class="st">${Object.keys(ST).map(k=>`<button class="${k} ${r[s.id]===k?'on':''}" onclick="mark('${s.id}','${k}')">${ST[k]}</button>`).join('')}</div></div>`).join('')+'<small>💾 الحفظ تلقائي</small>';
}
function mark(id,k){const r=db.records[rk()]||(db.records[rk()]={});if(r[id]===k)delete r[id];else r[id]=k;if(!Object.keys(r).length)delete db.records[rk()];save();render()}
function allPresent(){const r=db.records[rk()]||(db.records[rk()]={});studs().forEach(s=>{if(!r[s.id])r[s.id]='P'});save();render()}
function clearDay(){ask('واش تمسح المناداة ديال هاد النهار؟',()=>{delete db.records[rk()];save();render()})}

function addClass(){form('اسم القسم','',v=>{const c={id:uid(),n:v};db.classes.push(c);cls=c.id;save();render()})}
function vStu(){
 return `<div class="row" style="margin-bottom:12px"><button class="g" onclick="addStu()">➕ تلميذ</button><button class="p" onclick="bulk()">📋 لائحة كاملة</button></div>
 <input placeholder="🔍 بحث..." value="${esc(query)}" oninput="query=this.value;filter()">
 ${studs().map(s=>`<div class="card row item" data-n="${esc(s.n.toLowerCase())}"><div class="name" style="margin:0">${esc(s.n)}</div><button class="fit y" onclick="editStu('${s.id}')">✏️</button><button class="fit r" onclick="delStu('${s.id}')">🗑</button></div>`).join('')||'<div class="card empty">اللائحة خاوية</div>'}`;
}
function filter(){document.querySelectorAll('.item').forEach(e=>e.style.display=e.dataset.n.includes(query.trim().toLowerCase())?'':'none')}
function addStu(){form('الاسم الكامل للتلميذ','',v=>{db.students.push({id:uid(),c:cls,n:v});save();render()})}
function bulk(){form('لصق اللائحة: اسم ف كل سطر','',v=>{const n=v.split('\n').map(x=>x.trim()).filter(Boolean);n.forEach(x=>db.students.push({id:uid(),c:cls,n:x}));save();render();toast('تزادو '+n.length)},true)}
function editStu(id){const s=db.students.find(x=>x.id===id);form('تعديل الاسم',s.n,v=>{s.n=v;save();render()})}
function dropIds(ids){db.students=db.students.filter(s=>!ids.includes(s.id));for(const k in db.records){ids.forEach(i=>delete db.records[k][i]);if(!Object.keys(db.records[k]).length)delete db.records[k]}}
function delStu(id){ask('واش تمسح هاد التلميذ والسجل ديالو؟',()=>{dropIds([id]);save();render()})}

function sessions(){return Object.keys(db.records).filter(k=>k.split('|')[1]===cls).sort()}
function count(id){const c={P:0,A:0,L:0,E:0};sessions().forEach(k=>{const v=db.records[k][id];if(v)c[v]++});return c}
function vRep(){
 const ses=sessions();
 let h=`<div class="card"><h2>📅 عدد الحصص: ${ses.length}</h2>${ses.slice().reverse().map(k=>`<button class="o" style="margin:3px" onclick="date='${k.split('|')[0]}';go('att')">${k.split('|')[0]}</button>`).join('')}</div>`;
 h+='<button class="p" style="width:100%;margin-bottom:12px" onclick="exportCSV()">⬇️ تصدير التقرير (Excel)</button>';
 return h+studs().map(s=>({s,c:count(s.id)})).sort((a,b)=>b.c.A-a.c.A).map(({s,c})=>{
  const t=c.P+c.A+c.L+c.E,p=t?Math.round((c.P+c.L)*100/t):null,col=p===null?'#ccc':p>=80?COL.P:p>=60?COL.L:COL.A;
  return `<div class="card" onclick="detail('${s.id}')"><div class="row"><div class="name" style="margin:0">${esc(s.n)} ${c.A>=3?'⚠️':''}</div><b class="fit" style="color:${col}">${p===null?'—':p+'%'}</b></div><div class="bar"><i style="width:${p||0}%;background:${col}"></i></div><small>غياب: ${c.A} • تأخر: ${c.L} • مبرر: ${c.E} • حضور: ${c.P}</small></div>`}).join('');
}
function detail(id){const s=db.students.find(x=>x.id===id);const l=sessions().filter(k=>db.records[k][id]&&db.records[k][id]!=='P').reverse();
 modal(`<h2>${esc(s.n)}</h2>${l.map(k=>`<p style="margin:8px 0">${k.split('|')[0]} — <b style="color:${COL[db.records[k][id]]}">${ST[db.records[k][id]]}</b></p>`).join('')||'<p>ما عندو حتى غياب 🎉</p>'}<br><button class="o" onclick="closeModal()">إغلاق</button>`)}

function vSet(){
 return `<div class="card"><h2>🎒 الأقسام</h2>${db.classes.map(c=>`<div class="row" style="margin-bottom:8px"><b>${esc(c.n)}</b><button class="fit y" onclick="editClass('${c.id}')">✏️</button><button class="fit r" onclick="delClass('${c.id}')">🗑</button></div>`).join('')}<button class="g" onclick="addClass()">➕ إضافة قسم</button></div>
 <div class="card"><h2>💾 النسخ الاحتياطي</h2><p><small>دير نسخة كل أسبوع: إلا تمسح التطبيق كيمشيو المعطيات.</small></p><br><div class="row"><button onclick="backup()">حفظ نسخة</button><button class="p" onclick="$('#file').click()">استرجاع</button></div><input type="file" id="file" hidden onchange="restore(this)"></div>
 <div class="card"><h2>🔒 رمز الأدمين</h2><button class="y" onclick="setPin()">تغيير الرمز</button> <button class="o" onclick="lock()">قفل التطبيق</button></div>`;
}
function editClass(id){const c=db.classes.find(x=>x.id===id);form('اسم القسم',c.n,v=>{c.n=v;save();render()})}
function delClass(id){ask('واش تمسح القسم بالتلاميذ والغياب ديالو؟',()=>{dropIds(db.students.filter(s=>s.c===id).map(s=>s.id));db.classes=db.classes.filter(c=>c.id!==id);save();render()})}

function download(name,text,mime){
 if(window.Android){Android.saveFile(name,text,mime);return}
 const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([text],{type:mime}));a.download=name;document.body.appendChild(a);a.click();a.remove();
}
function cell(v){v=String(v);if(/^[=+\-@]/.test(v))v="'"+v;return '"'+v.replace(/"/g,'""')+'"'}
function exportCSV(){
 const ses=sessions(),name=db.classes.find(c=>c.id===cls).n;
 const rows=[['الاسم',...ses.map(k=>k.split('|')[0]),'غياب','تأخر','مبرر','حضور']];
 studs().forEach(s=>{const c=count(s.id);rows.push([s.n,...ses.map(k=>ST[db.records[k][s.id]]||''),c.A,c.L,c.E,c.P])});
 download('ghiyab-'+name.replace(/[\\/:*?"<>|]/g,'-')+'.csv','\ufeff'+rows.map(r=>r.map(cell).join(',')).join('\r\n'),'text/csv');
}
function backup(){download('ghiyab-backup-'+today()+'.json',JSON.stringify(db),'application/json')}
function restore(inp){const f=inp.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{try{
  const d=JSON.parse(r.result);const ok=x=>/^[a-z0-9]+$/.test(x);
  if(!Array.isArray(d.classes)||!Array.isArray(d.students)||typeof d.records!=='object'||![...d.classes,...d.students].every(x=>ok(x.id)&&typeof x.n==='string')||!Object.keys(d.records).every(k=>/^\d{4}-\d\d-\d\d\|[a-z0-9]+$/.test(k)))throw 0;
  ask('الاسترجاع غادي يعوض المعطيات الحالية. نكملو؟',()=>{d.pin=db.pin;db=d;save();render();toast('تم الاسترجاع ✔')});
 }catch(e){toast('الملف ماشي صحيح')}inp.value=''};r.readAsText(f)}

function pinBox(title,cb,cancel){modal(`<h2 style="text-align:center">ⵣ<br>${title}</h2><input id="pin" type="password" inputmode="numeric" maxlength="8" style="text-align:center;font-size:24px"><div class="row"><button class="g" id="ok">دخول</button>${cancel?'<button class="o" onclick="closeModal()">إلغاء</button>':''}</div>`);$('#ok').onclick=()=>cb($('#pin').value);$('#pin').onkeydown=e=>{if(e.key==='Enter')cb($('#pin').value)}}
function setPin(first){pinBox(first?'مرحبا أستاذ! اختار رمز الأدمين (4 أرقام على الأقل)':'الرمز الجديد',v=>{if(!/^\d{4,8}$/.test(v))return toast('من 4 حتى 8 أرقام');db.pin=hash(v);save();closeModal();toast('تحفظ الرمز ✔')},!first)}
let locked=false;
function lock(){locked=true;$('#main').style.visibility='hidden';pinBox('دخل رمز الأدمين',v=>{if(hash(v)!==db.pin)return toast('الرمز غالط');locked=false;$('#main').style.visibility='';closeModal()})}
/* زر الرجوع ف Android */
function appBack(){if(locked||!db.pin)return false;if($('#modal').innerHTML){closeModal();return true}if(tab!=='att'){go('att');return true}return false}

render();
db.pin?lock():setPin(true);
</script>
</body>
</html>
