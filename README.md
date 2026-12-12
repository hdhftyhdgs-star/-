# -
موقع لعرض نتائج مباريات كرة القدم
<title>صافرة</title>
<meta name="claude:search" content="موقع كورة عربي بصفحة واحدة: نتائج المباريات المباشرة والمنتهية والقادمة، جدول الترتيب، الهدافين وأخبار الكرة لأربع بطولات. يمكن التنقل بين البطولات وتصفية المباريات والبحث باسم الفريق. بيانات تجريبية للعرض. يشبه مواقع يلا كورة وكورة لايف وسوفا سكور.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&family=Tajawal:wght@400;500;700&display=swap">
<style>
/* Layout: RTL sports hub. Slim masthead, league tabs, match centre (right) beside table + scorers (left); stacks on phones. */
:root{
  --bg:#eef2ef;
  --surface:#ffffff;
  --surface2:#e5ebe7;
  --ink:#0f1f17;
  --muted:#5a6d62;
  --line:#d3ddd7;
  --accent:#0a6b3b;
  --accent-ink:#ffffff;
  --live:#d6322b;
  --gold:#b7791f;
  --font-display:'Cairo',system-ui,sans-serif;
  --font-body:'Tajawal','Cairo',system-ui,sans-serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0c1511;--surface:#13201a;--surface2:#1a2b23;--ink:#e8f1ec;--muted:#8fa699;--line:#24382e;
    --accent:#3fcf85;--accent-ink:#06190f;--live:#ff6a5f;--gold:#e0b04a;color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0c1511;--surface:#13201a;--surface2:#1a2b23;--ink:#e8f1ec;--muted:#8fa699;--line:#24382e;
  --accent:#3fcf85;--accent-ink:#06190f;--live:#ff6a5f;--gold:#e0b04a;color-scheme:dark;
}
*{box-sizing:border-box}
body{
  background:var(--bg);color:var(--ink);font-family:var(--font-body);font-size:15px;line-height:1.6;
  padding-block:0 40px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));
}
.wrap{max-width:1180px;margin:0 auto}
h1,h2,h3{font-family:var(--font-display);margin:0;text-wrap:balance;line-height:1.3}
button{font:inherit;color:inherit;cursor:pointer}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.num{font-variant-numeric:tabular-nums}

/* masthead */
.top{display:flex;align-items:center;gap:16px;padding-block:18px;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:10px;font-family:var(--font-display);font-weight:900;font-size:26px;letter-spacing:0}
.brand svg{width:34px;height:34px;flex:none}
.search{flex:1;min-width:200px;max-width:380px;margin-inline-start:auto}
.search input{
  width:100%;padding:10px 14px;border:1px solid var(--line);border-radius:8px;background:var(--surface);color:var(--ink);font:inherit;
}
.search input::placeholder{color:var(--muted)}
.theme{border:1px solid var(--line);background:var(--surface);border-radius:8px;padding:9px 12px;font-size:13px}

/* league tabs */
.tabs{display:flex;gap:6px;overflow-x:auto;padding-bottom:2px;border-bottom:1px solid var(--line)}
.tab{
  flex:none;border:0;background:none;padding:11px 16px;font-family:var(--font-display);font-weight:700;font-size:15px;color:var(--muted);
  border-bottom:3px solid transparent;margin-bottom:-1px;
}
.tab[aria-selected="true"]{color:var(--ink);border-bottom-color:var(--accent)}

/* featured match */
.feature{
  margin-top:20px;background:var(--accent);color:var(--accent-ink);border-radius:14px;padding:20px 22px;
  display:grid;grid-template-columns:1fr auto 1fr;align-items:center;gap:12px;
}
.feature .tm{display:flex;align-items:center;gap:12px;font-family:var(--font-display);font-weight:900;font-size:clamp(16px,3vw,24px)}
.feature .tm.away{justify-content:flex-start;flex-direction:row-reverse}
.feature .mid{text-align:center}
.feature .score{font-family:var(--font-display);font-weight:900;font-size:clamp(30px,6vw,52px);line-height:1;direction:ltr}
.feature .meta{font-size:13px;opacity:.9;margin-top:6px}
.badge{display:inline-flex;align-items:center;gap:6px;font-size:12px;font-weight:700;padding:2px 10px;border-radius:99px;background:var(--surface2);color:var(--ink)}
.badge.live{background:var(--live);color:#fff}
.dot{width:7px;height:7px;border-radius:50%;background:currentColor;animation:pulse 1.4s ease-in-out infinite}
@keyframes pulse{50%{opacity:.25}}
@media (prefers-reduced-motion:reduce){.dot{animation:none}}
.crest{width:38px;height:38px;border-radius:50%;display:grid;place-items:center;color:#fff;font-family:var(--font-display);font-weight:900;font-size:16px;flex:none;border:2px solid rgba(255,255,255,.55)}
.crest.sm{width:28px;height:28px;font-size:13px;border:0}

/* grid */
.grid{display:grid;grid-template-columns:minmax(0,1.25fr) minmax(0,1fr);gap:24px;margin-top:24px}
@media (max-width:900px){.grid{grid-template-columns:minmax(0,1fr)}.feature{grid-template-columns:1fr;text-align:center}.feature .tm,.feature .tm.away{justify-content:center;flex-direction:row}}
.panel{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:16px 18px;min-width:0}
.panel + .panel{margin-top:24px}
.ph{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:12px;flex-wrap:wrap}
.ph h2{font-size:18px}
.chips{display:flex;gap:6px;flex-wrap:wrap}
.chip{border:1px solid var(--line);background:var(--surface);border-radius:99px;padding:3px 12px;font-size:13px}
.chip[aria-pressed="true"]{background:var(--ink);color:var(--bg);border-color:var(--ink)}

/* matches */
.day{font-size:12px;font-weight:700;color:var(--muted);margin:14px 0 4px}
.m{display:grid;grid-template-columns:1fr 92px 1fr;align-items:center;gap:8px;padding:10px 0;border-top:1px solid var(--line)}
.m .t{display:flex;align-items:center;gap:10px;font-weight:700;min-width:0}
.m .t span:last-child{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.m .t.a{justify-content:flex-start;flex-direction:row-reverse}
.m .c{text-align:center;line-height:1.3}
.m .sc{font-family:var(--font-display);font-weight:900;font-size:19px;direction:ltr}
.m .st{font-size:12px;color:var(--muted)}
.m .st.live{color:var(--live);font-weight:700}
.empty{color:var(--muted);padding:18px 0;text-align:center}

/* table */
.tw{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:14px;min-width:440px}
th{font-size:12px;color:var(--muted);font-weight:700;text-align:center;padding:6px 4px;border-bottom:1px solid var(--line)}
td{padding:8px 4px;text-align:center;border-bottom:1px solid var(--line)}
th:nth-child(2),td:nth-child(2){text-align:right}
td.team{display:flex;align-items:center;gap:8px;font-weight:700;white-space:nowrap}
td.pts{font-weight:900;font-family:var(--font-display)}
td.pos{width:34px;box-shadow:inset -3px 0 0 var(--z,transparent);font-weight:700}
.legend{display:flex;gap:16px;flex-wrap:wrap;font-size:12px;color:var(--muted);margin-top:10px}
.legend i{display:inline-block;width:10px;height:10px;border-radius:2px;margin-inline-end:6px;vertical-align:-1px}
.form{display:inline-flex;gap:3px;direction:ltr}
.form b{width:15px;height:15px;border-radius:3px;font-size:10px;display:grid;place-items:center;color:#fff;font-weight:700}
.form .W{background:var(--accent);color:var(--accent-ink)}.form .D{background:var(--muted)}.form .L{background:var(--live)}

/* scorers */
.sc-row{display:grid;grid-template-columns:24px 1fr auto;gap:10px;align-items:center;padding:8px 0;border-top:1px solid var(--line)}
.sc-row:first-of-type{border-top:0}
.sc-name{font-weight:700}.sc-team{font-size:12px;color:var(--muted)}
.bar{height:5px;background:var(--surface2);border-radius:3px;margin-top:5px;overflow:hidden}
.bar i{display:block;height:100%;background:var(--accent);border-radius:3px}
.goals{font-family:var(--font-display);font-weight:900;font-size:20px}

/* news */
.news{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:14px}
.n{border:1px solid var(--line);border-radius:10px;padding:14px;background:var(--surface);display:flex;flex-direction:column;gap:8px;min-width:0}
.n .tag{font-size:11px;font-weight:700;color:var(--accent);text-transform:none}
.n h3{font-size:16px}
.n p{margin:0;color:var(--muted);font-size:14px}
.n time{font-size:12px;color:var(--muted);margin-top:auto}
.sec-title{font-size:20px;margin:32px 0 14px}
.note{margin-top:28px;font-size:12px;color:var(--muted);text-align:center}
</style>

<div class="wrap">
  <header class="top">
    <div class="brand">
      <svg viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="20" r="18" fill="none" stroke="var(--accent)" stroke-width="3"/><path d="M20 2v36M2 20h36" stroke="var(--accent)" stroke-width="3" opacity=".35"/><circle cx="20" cy="20" r="6" fill="var(--accent)"/></svg>
      صافرة
    </div>
    <div class="search"><input id="q" type="search" placeholder="ابحث عن فريق أو خبر…" aria-label="بحث"></div>
    <button class="theme" id="theme" type="button">الوضع الليلي</button>
  </header>

  <nav class="tabs" id="tabs" role="tablist" aria-label="البطولات"></nav>

  <section id="feature" class="feature" aria-live="polite"></section>

  <main class="grid">
    <div>
      <section class="panel">
        <div class="ph">
          <h2>مركز المباريات</h2>
          <div class="chips" id="chips">
            <button class="chip" data-f="all" aria-pressed="true">الكل</button>
            <button class="chip" data-f="live" aria-pressed="false">مباشر</button>
            <button class="chip" data-f="ft" aria-pressed="false">انتهت</button>
            <button class="chip" data-f="ns" aria-pressed="false">لم تبدأ</button>
          </div>
        </div>
        <div id="matches"></div>
      </section>
    </div>
    <div>
      <section class="panel">
        <div class="ph"><h2 id="tt">جدول الترتيب</h2></div>
        <div class="tw"><table id="table"></table></div>
        <div class="legend">
          <span><i style="background:var(--accent)"></i>التأهل للبطولات القارية</span>
          <span><i style="background:var(--live)"></i>مناطق الهبوط</span>
        </div>
      </section>
      <section class="panel">
        <div class="ph"><h2>الهدافون</h2></div>
        <div id="scorers"></div>
      </section>
    </div>
  </main>

  <h2 class="sec-title">آخر الأخبار</h2>
  <section class="news" id="news"></section>

  <p class="note">النتائج والأسماء والأخبار في هذه الصفحة بيانات تجريبية للعرض، ويمكن ربطها بأي واجهة بيانات رياضية.</p>
</div>

<script>
/* ---------- بيانات تجريبية ---------- */
const COL={ahly:'#c8102e',zam:'#f5f5f5',pyr:'#1b6fb5',cer:'#7a2d8c',mas:'#0a8f4f',ism:'#e0a100',tal:'#3c3c3c',bnk:'#00a3a1',
 mci:'#6cabdd',liv:'#c8102e',ars:'#ef0107',che:'#034694',tot:'#132257',mun:'#da291c',new:'#2b2b2b',avl:'#7b003c',
 rma:'#6b5fb5',bar:'#a50044',atm:'#cb3524',sev:'#d4141c',vil:'#f1c40f',rso:'#0067b1',
 bay:'#dc052d',psg:'#004170',int:'#0068a8',dor:'#fde100'};
// [id, الاسم, فاز, تعادل, خسر, له, عليه, آخر5]
const L={
 eg:{name:'الدوري المصري',teams:[
  ['ahly','الأهلي',12,3,1,34,11,'WWDWW'],['pyr','بيراميدز',11,3,2,29,12,'WWWLW'],['zam','الزمالك',10,4,2,27,13,'DWWWD'],
  ['cer','سيراميكا',8,5,3,22,15,'WDWDL'],['mas','المصري',7,5,4,19,15,'LWDWD'],['bnk','بنك الأهلي',6,5,5,17,16,'DDWLW'],
  ['ism','الإسماعيلي',4,5,7,14,21,'LLDWL'],['tal','طلائع الجيش',3,6,7,12,20,'DLLDL'],['hel','حرس الحدود',2,5,9,10,24,'LLLDL']],
  matches:[
   {h:'ahly',a:'zam',hs:2,as:1,st:'live',min:"74'",day:'اليوم'},
   {h:'pyr',a:'mas',hs:1,as:1,st:'live',min:"58'",day:'اليوم'},
   {h:'cer',a:'bnk',hs:2,as:0,st:'ft',day:'اليوم'},
   {h:'ism',a:'tal',hs:0,as:0,st:'ft',day:'أمس'},
   {h:'hel',a:'ahly',st:'ns',time:'21:00',day:'غداً'},
   {h:'zam',a:'pyr',st:'ns',time:'19:30',day:'غداً'}],
  scorers:[['مروان عطية','الأهلي',13],['إبراهيم عادل','بيراميدز',11],['ناصر منسي','الزمالك',9],['محمد شريف','الأهلي',8],['فيستون ماييلي','بيراميدز',7]]},
 pl:{name:'الدوري الإنجليزي',teams:[
  ['liv','ليفربول',11,3,1,33,13,'WWWDW'],['ars','أرسنال',11,2,2,29,11,'WWLWW'],['mci','مان سيتي',10,3,2,31,14,'WDWWW'],
  ['che','تشلسي',8,4,3,26,18,'DWLWW'],['new','نيوكاسل',7,4,4,22,17,'WLDWD'],['avl','أستون فيلا',7,3,5,21,19,'LWWDL'],
  ['tot','توتنهام',6,3,6,24,24,'LLWDW'],['mun','مان يونايتد',5,4,6,18,22,'DLLWD']],
  matches:[
   {h:'mci',a:'liv',hs:1,as:1,st:'live',min:"66'",day:'اليوم'},
   {h:'ars',a:'che',hs:3,as:1,st:'ft',day:'اليوم'},
   {h:'new',a:'tot',hs:0,as:2,st:'ft',day:'أمس'},
   {h:'mun',a:'avl',st:'ns',time:'17:30',day:'غداً'}],
  scorers:[['محمد صلاح','ليفربول',14],['إيرلينغ هالاند','مان سيتي',13],['بوكايو ساكا','أرسنال',9],['كول بالمر','تشلسي',9],['سون هيونغ مين','توتنهام',7]]},
 la:{name:'الدوري الإسباني',teams:[
  ['rma','ريال مدريد',12,2,1,35,12,'WWWWD'],['bar','برشلونة',12,1,2,38,15,'WWLWW'],['atm','أتلتيكو',9,4,2,24,11,'WDWWD'],
  ['vil','فياريال',7,4,4,25,20,'LWDWW'],['sev','إشبيلية',6,4,5,19,19,'DLWLD'],['rso','ريال سوسيداد',5,5,5,17,17,'DDLWL']],
  matches:[
   {h:'bar',a:'atm',hs:2,as:0,st:'ft',day:'اليوم'},
   {h:'rma',a:'sev',hs:1,as:0,st:'live',min:"81'",day:'اليوم'},
   {h:'vil',a:'rso',st:'ns',time:'22:00',day:'غداً'}],
  scorers:[['روبرت ليفاندوفسكي','برشلونة',15],['كيليان مبابي','ريال مدريد',14],['لامين يامال','برشلونة',9],['فينيسيوس جونيور','ريال مدريد',8]]},
 cl:{name:'دوري أبطال أوروبا',teams:[
  ['bay','بايرن ميونخ',4,0,0,13,3,'WWWW'],['psg','باريس سان جيرمان',3,1,0,10,4,'WWDW'],['int','إنتر ميلان',3,0,1,8,3,'WLWW'],
  ['dor','دورتموند',2,1,1,7,6,'DWLW'],['mci','مان سيتي',2,1,1,7,5,'WDLW'],['rma','ريال مدريد',2,0,2,6,6,'LWWL']],
  matches:[
   {h:'bay',a:'psg',hs:2,as:2,st:'ft',day:'أمس'},
   {h:'int',a:'dor',hs:1,as:0,st:'ft',day:'أمس'},
   {h:'mci',a:'rma',st:'ns',time:'22:00',day:'غداً'}],
  scorers:[['هاري كين','بايرن ميونخ',7],['عثمان ديمبيلي','باريس سان جيرمان',5],['لاوتارو مارتينيز','إنتر ميلان',4]]}
};
L.eg.teams.find(t=>t[0]==='hel')[0]='hel';COL.hel='#2e7d32';
const NEWS=[
 ['الدوري المصري','قمة الأهلي والزمالك تحسم صدارة الترتيب في ليلة مثيرة','المباراة الأقوى في الجولة تُلعب بحضور جماهيري كامل وسط ترقب كبير على صدارة المسابقة.','منذ ساعة'],
 ['الدوري الإنجليزي','مان سيتي وليفربول يتعادلان في موقعة الصدارة','الشوط الثاني شهد فرصاً بالجملة وبقي الصراع على اللقب مفتوحاً حتى النهاية.','منذ ساعتين'],
 ['دوري الأبطال','بايرن وباريس يقدمان مباراة من ثمانية أهداف في ربع الثانية','أداء هجومي مفتوح من الفريقين أنهى المواجهة بتعادل مثير في ليلة أوروبية.','أمس'],
 ['الدوري الإسباني','برشلونة يواصل الضغط ويتغلب على أتلتيكو بثنائية','الفريق الكتالوني يحافظ على فارق نقطة واحدة خلف المتصدر قبل الجولة المقبلة.','أمس'],
 ['الميركاتو','أندية كبرى تراقب نجوم الدوري المصري قبل فتح الانتقالات الشتوية','تقارير تشير إلى اهتمام أوروبي بعدد من اللاعبين الشباب هذا الموسم.','منذ يومين'],
 ['المنتخبات','قائمة المنتخب تضم ثلاثة وجوه جديدة قبل التجمع المقبل','الجهاز الفني يعتمد على مزيج من الخبرة والشباب في المعسكر القادم.','منذ يومين']
];

/* ---------- حالة وأدوات ---------- */
let cur='eg', filter='all', term='';
const $=s=>document.querySelector(s);
const tn=(lg,id)=>{const t=L[lg].teams.find(x=>x[0]===id);return t?t[1]:id};
const crest=(id,sm)=>`<span class="crest${sm?' sm':''}" style="background:${COL[id]||'#555'};${id==='zam'?'color:#222;border:1px solid #ccc':''}">${(tn(cur,id)||'?').trim()[0]}</span>`;
const stats=t=>{const p=t[2]+t[3]+t[4];return{p,pts:t[2]*3+t[3],gd:t[5]-t[6]}};

function renderTabs(){
  $('#tabs').innerHTML=Object.keys(L).map(k=>`<button class="tab" role="tab" data-k="${k}" aria-selected="${k===cur}">${L[k].name}</button>`).join('');
}
function renderFeature(){
  const live=L[cur].matches.find(m=>m.st==='live')||L[cur].matches[0];
  const m=live; const status=m.st==='live'?`<span class="badge live"><span class="dot"></span>مباشر ${m.min}</span>`:m.st==='ft'?'<span class="badge">انتهت</span>':`<span class="badge">${m.time}</span>`;
  $('#feature').innerHTML=`
    <div class="tm">${crest(m.h)}<span>${tn(cur,m.h)}</span></div>
    <div class="mid">${status}<div class="score num" style="margin-top:8px">${m.st==='ns'?'VS':m.as+' - '+m.hs}</div><div class="meta">${L[cur].name}</div></div>
    <div class="tm away">${crest(m.a)}<span>${tn(cur,m.a)}</span></div>`;
}
function renderMatches(){
  const q=term.trim();
  const list=L[cur].matches.filter(m=>(filter==='all'||m.st===filter)&&(!q||tn(cur,m.h).includes(q)||tn(cur,m.a).includes(q)));
  if(!list.length){$('#matches').innerHTML='<p class="empty">لا توجد مباريات مطابقة.</p>';return}
  let out='',last='';
  for(const m of list){
    if(m.day!==last){out+=`<div class="day">${m.day}</div>`;last=m.day}
    const mid=m.st==='ns'?`<div class="sc num">${m.time}</div><div class="st">لم تبدأ</div>`
      :`<div class="sc num">${m.as} - ${m.hs}</div><div class="st ${m.st==='live'?'live':''}">${m.st==='live'?'مباشر '+m.min:'انتهت'}</div>`;
    out+=`<div class="m"><div class="t">${crest(m.h,1)}<span>${tn(cur,m.h)}</span></div><div class="c">${mid}</div><div class="t a">${crest(m.a,1)}<span>${tn(cur,m.a)}</span></div></div>`;
  }
  $('#matches').innerHTML=out;
}
function renderTable(){
  const rows=L[cur].teams.map(t=>({t,...stats(t)})).sort((a,b)=>b.pts-a.pts||b.gd-a.gd||b.t[5]-a.t[5]);
  const n=rows.length, q=term.trim();
  $('#tt').textContent='جدول الترتيب · '+L[cur].name;
  $('#table').innerHTML=`<thead><tr><th>#</th><th>الفريق</th><th>لعب</th><th>ف</th><th>ت</th><th>خ</th><th>له</th><th>عليه</th><th>فارق</th><th>نقاط</th><th>آخر 5</th></tr></thead><tbody>`+
   rows.map((r,i)=>{
     const z=i<Math.min(4,Math.ceil(n/3))?'var(--accent)':(i>=n-2&&n>5)?'var(--live)':'transparent';
     const hi=q&&r.t[1].includes(q)?'background:var(--surface2)':'';
     return `<tr style="${hi}"><td class="pos num" style="--z:${z}">${i+1}</td><td class="team">${crest(r.t[0],1)}${r.t[1]}</td><td class="num">${r.p}</td><td class="num">${r.t[2]}</td><td class="num">${r.t[3]}</td><td class="num">${r.t[4]}</td><td class="num">${r.t[5]}</td><td class="num">${r.t[6]}</td><td class="num">${r.gd>0?'+':''}${r.gd}</td><td class="pts num">${r.pts}</td><td><span class="form">${r.t[7].split('').map(c=>`<b class="${c}">${c==='W'?'ف':c==='D'?'ت':'خ'}</b>`).join('')}</span></td></tr>`;
   }).join('')+'</tbody>';
}
function renderScorers(){
  const s=L[cur].scorers, max=s[0][2];
  $('#scorers').innerHTML=s.map((x,i)=>`<div class="sc-row"><span class="num" style="color:var(--muted);font-weight:700">${i+1}</span><div><div class="sc-name">${x[0]}</div><div class="sc-team">${x[1]}</div><div class="bar"><i style="width:${x[2]/max*100}%"></i></div></div><span class="goals num">${x[2]}</span></div>`).join('');
}
function renderNews(){
  const q=term.trim();
  const items=NEWS.filter(n=>!q||n[1].includes(q)||n[2].includes(q));
  $('#news').innerHTML=items.length?items.map(n=>`<article class="n"><span class="tag">${n[0]}</span><h3>${n[1]}</h3><p>${n[2]}</p><time>${n[3]}</time></article>`).join(''):'<p class="empty">لا توجد أخبار مطابقة.</p>';
}
function renderAll(){renderTabs();renderFeature();renderMatches();renderTable();renderScorers();renderNews()}

/* ---------- أحداث ---------- */
$('#tabs').addEventListener('click',e=>{const b=e.target.closest('.tab');if(!b)return;cur=b.dataset.k;try{history.replaceState(null,'','#'+cur)}catch(_){}renderAll()});
$('#chips').addEventListener('click',e=>{const b=e.target.closest('.chip');if(!b)return;filter=b.dataset.f;document.querySelectorAll('.chip').forEach(c=>c.setAttribute('aria-pressed',c===b));renderMatches()});
$('#q').addEventListener('input',e=>{term=e.target.value;renderMatches();renderTable();renderNews()});
function setTheme(t){document.documentElement.setAttribute('data-theme',t);$('#theme').textContent=t==='dark'?'الوضع النهاري':'الوضع الليلي'}
$('#theme').addEventListener('click',()=>{
  const d=document.documentElement.getAttribute('data-theme')||(matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light');
  setTheme(d==='dark'?'light':'dark');
});
if(matchMedia('(prefers-color-scheme: dark)').matches)$('#theme').textContent='الوضع النهاري';
window.addEventListener('hashchange',()=>{const k=location.hash.slice(1);if(L[k]){cur=k;renderAll()}});
{const k=location.hash.slice(1);if(L[k])cur=k}
renderAll();
</script>
