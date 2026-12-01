<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>IAM Access Lab</title>
<style>
:root{
  --bg:#ffffff; --side:#f2faf6; --card:#ffffff; --line:#d3e8dc;
  --text:#14332a; --muted:#5d7a6e;
  /* درجات الأخضر من هوية الشعار */
  --blue:#2a7a68; --dark:#2a7a68; --light:#5bbf8a;
  --red:#14513f; --yellow:#3aa57a; --green:#2f9e6b; --soft:#a8dfc3;
}
*{box-sizing:border-box;margin:0;padding:0}
body{background:var(--bg);color:var(--text);font-family:"Segoe UI",Tahoma,"Noto Sans Arabic",Arial,sans-serif;line-height:1.6}
.layout{display:flex;min-height:100vh}
aside{width:230px;background:var(--side);border-left:1px solid var(--line);padding:20px 14px;position:sticky;top:0;height:100vh;display:flex;flex-direction:column;gap:6px}
.brand{display:flex;flex-direction:column;align-items:center;gap:8px;padding-bottom:16px;margin-bottom:8px;border-bottom:1px solid var(--line);text-align:center}
.brand img{max-width:180px;height:auto;display:block}
.brand .fallback{display:none;font-weight:700;font-size:15px}
.brand .app{font-family:monospace;color:var(--dark);font-size:13px;letter-spacing:.5px;font-weight:700}
aside a{display:block;padding:10px 12px;border-radius:8px;color:var(--muted);text-decoration:none;font-size:14px;cursor:pointer}
aside a:hover,aside a.active{background:#dff3e8;color:var(--dark);font-weight:600;box-shadow:inset -3px 0 0 var(--light)}
.env{margin-top:auto;font-size:12px;color:var(--muted);border-top:1px solid var(--line);padding-top:12px}
.env b{color:var(--blue);font-family:monospace}
main{flex:1;padding:24px;max-width:1100px}
h1{font-size:22px;margin-bottom:4px}
.sub{color:var(--muted);font-size:13px;margin-bottom:20px}
section{display:none}
section.show{display:block}
.grid4{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:16px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:16px}
.stat small{color:var(--muted);font-size:12px}
.stat .n{font-size:30px;font-weight:700;margin-top:4px}
.stat .d{font-size:12px;color:var(--muted)}
.red{color:var(--red)}.yellow{color:var(--yellow)}.green{color:var(--green)}.blue{color:var(--blue)}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:16px}
h2{font-size:16px;margin-bottom:12px}
.donut-wrap{display:flex;align-items:center;gap:20px}
.donut{width:130px;height:130px;border-radius:50%;background:conic-gradient(var(--red) 0 28%,var(--yellow) 28% 55%,var(--soft) 55% 100%);display:grid;place-items:center}
.donut div{width:84px;height:84px;border-radius:50%;background:var(--card);display:grid;place-items:center;font-size:24px;font-weight:700;color:var(--blue)}
.legend p{font-size:13px;margin:4px 0}
.dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin-left:8px}
table{width:100%;border-collapse:collapse;font-size:14px}
th{color:var(--muted);font-weight:500;text-align:right;padding:8px;border-bottom:1px solid var(--line);font-size:12px}
td{padding:10px 8px;border-bottom:1px solid var(--line)}
.tag{display:inline-block;padding:2px 10px;border-radius:6px;font-size:12px;font-weight:700}
.t-admin{background:#14513f;color:#fff}
.t-editor{background:var(--light);color:#0b3a2c}
.t-viewer{background:#d8f2e5;color:#14513f}
select,button{font:inherit;color:var(--text);background:#fff;border:1px solid var(--line);border-radius:8px;padding:8px 12px}
button{background:var(--dark);border-color:var(--dark);color:#fff;cursor:pointer;font-weight:700}
button.ghost{color:var(--text)}
button.ghost{background:transparent;border-color:var(--line)}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:14px}
label{font-size:13px;color:var(--muted)}
.result{margin-top:14px;padding:16px;border-radius:10px;font-weight:600;display:none}
.result.ok{display:block;background:#e3f6ec;border:1px solid var(--light);color:#1f7a52}
.result.no{display:block;background:#e8eeeb;border:1px solid #14513f;color:#14513f}
.finding{padding:12px;border:1px solid var(--line);border-radius:10px;margin-bottom:10px;background:var(--side)}
.finding b{display:block;margin-bottom:2px}
.finding span{color:var(--muted);font-size:13px}
.note{color:var(--muted);font-size:12px;margin-top:20px}
@media(max-width:800px){
  .layout{flex-direction:column}
  aside{width:100%;height:auto;position:static;flex-direction:row;flex-wrap:wrap;align-items:center;border-left:0;border-bottom:1px solid var(--line)}
  .brand{width:100%;border-bottom:0;margin:0;padding:0 0 8px}
  .env{display:none}
  .grid4{grid-template-columns:1fr 1fr}
  .grid2{grid-template-columns:1fr}
  main{padding:16px}
}
</style>
</head>
<body>
<div class="layout">
  <aside>
    <div class="brand">
      <!-- الشعار مدمج داخل الملف -->
      <img src="data:image/png;base64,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" alt="المجتمع السعودي للمطورين"
           onerror="this.style.display='none';this.nextElementSibling.style.display='block'">
      <div class="fallback">المجتمع السعودي للمطورين</div>
      <div class="app">IAM Access Lab</div>
    </div>
    <a class="active" data-t="dash">لوحة المعلومات</a>
    <a data-t="users">إدارة المستخدمين</a>
    <a data-t="sim">محاكي الصلاحيات</a>
    <a data-t="audit">الفحص الأمني</a>
    <div class="env">البيئة: <b>AWS · us-east-1</b></div>
  </aside>

  <main>
    <!-- Dashboard -->
    <section id="dash" class="show">
      <h1>لوحة المعلومات</h1>
      <p class="sub">نظرة سريعة على حالة الصلاحيات (بيانات تجريبية)</p>
      <div class="grid4">
        <div class="card stat"><small>عدد المستخدمين</small><div class="n blue" id="sUsers">0</div></div>
        <div class="card stat"><small>الحسابات الإدارية</small><div class="n red" id="sAdmins">0</div></div>
        <div class="card stat"><small>الصلاحيات الممنوحة</small><div class="n yellow" id="sGranted">0</div></div>
        <div class="card stat"><small>تنبيهات الصلاحيات الزائدة</small><div class="n red" id="sAlerts">0</div></div>
      </div>
      <div class="grid2">
        <div class="card">
          <h2>توزيع المخاطر</h2>
          <div class="donut-wrap">
            <div class="donut"><div id="score">68</div></div>
            <div class="legend">
              <p><span class="dot" style="background:var(--red)"></span>حرج (28%)</p>
              <p><span class="dot" style="background:var(--yellow)"></span>مخاطر عالية (27%)</p>
              <p><span class="dot" style="background:var(--soft)"></span>متوافق (45%)</p>
            </div>
          </div>
        </div>
        <div class="card">
          <h2>أحدث التنبيهات</h2>
          <div id="dashAlerts"></div>
        </div>
      </div>
    </section>

    <!-- Users -->
    <section id="users">
      <h1>إدارة المستخدمين</h1>
      <p class="sub">اختيار مستخدم وتغيير دوره</p>
      <div class="card">
        <table>
          <thead><tr><th>المستخدم</th><th>الدور</th><th>تغيير الدور</th></tr></thead>
          <tbody id="usersBody"></tbody>
        </table>
      </div>
    </section>

    <!-- Simulator -->
    <section id="sim">
      <h1>محاكي الصلاحيات</h1>
      <p class="sub">اختبار قدرة المستخدم على تنفيذ العملية</p>
      <div class="card">
        <div class="row">
          <label>المستخدم</label><select id="simUser"></select>
          <label>العملية</label>
          <select id="simAction">
            <option value="read">قراءة ملف</option>
            <option value="write">تعديل ملف</option>
            <option value="delete">حذف ملف</option>
          </select>
          <button id="simBtn">اختبار</button>
        </div>
        <div id="simResult" class="result"></div>
        <p class="note">هذه محاكاة تعليمية وليست نظام IAM حقيقياً.</p>
      </div>
    </section>

    <!-- Audit -->
    <section id="audit">
      <h1>الفحص الأمني</h1>
      <p class="sub">المستخدمون الذين لديهم صلاحيات أكثر من حاجتهم</p>
      <div class="card">
        <div id="auditList"></div>
        <button class="ghost" id="auditBtn">إعادة الفحص</button>
      </div>
    </section>
  </main>
</div>

<script>
const PERMS = { Viewer:["read"], Editor:["read","write"], Admin:["read","write","delete"] };
const LABEL = { read:"القراءة", write:"التعديل", delete:"الحذف" };
const TAG = { Viewer:"t-viewer", Editor:"t-editor", Admin:"t-admin" };

// used = الصلاحيات التي استخدمها المستخدم فعلياً خلال آخر 90 يوم
const users = [
  { name:"سارة",   role:"Admin",  used:["read"] },
  { name:"فهد",    role:"Admin",  used:["read","write","delete"] },
  { name:"نورة",   role:"Editor", used:["read"] },
  { name:"خالد",   role:"Editor", used:["read","write"] },
  { name:"ريم",    role:"Viewer", used:["read"] },
  { name:"عبدالله",role:"Viewer", used:["read"] }
];

const $ = id => document.getElementById(id);
const unused = u => PERMS[u.role].filter(p => !u.used.includes(p));

function renderStats(){
  $("sUsers").textContent = users.length;
  $("sAdmins").textContent = users.filter(u=>u.role==="Admin").length;
  $("sGranted").textContent = users.reduce((s,u)=>s+PERMS[u.role].length,0);
  const alerts = users.filter(u=>unused(u).length);
  $("sAlerts").textContent = alerts.length;
  $("dashAlerts").innerHTML = alerts.length
    ? alerts.slice(0,3).map(u=>`<div class="finding"><b>${u.name} (${u.role})</b><span>صلاحيات غير مستخدمة: ${unused(u).map(p=>LABEL[p]).join("، ")}</span></div>`).join("")
    : '<span class="green">لا توجد تنبيهات</span>';
}

function renderUsers(){
  $("usersBody").innerHTML = users.map((u,i)=>`
    <tr>
      <td>${u.name}</td>
      <td><span class="tag ${TAG[u.role]}">${u.role}</span></td>
      <td><select data-i="${i}">
        ${Object.keys(PERMS).map(r=>`<option ${r===u.role?"selected":""}>${r}</option>`).join("")}
      </select></td>
    </tr>`).join("");
  document.querySelectorAll("#usersBody select").forEach(s=>{
    s.onchange = e => { users[e.target.dataset.i].role = e.target.value; refresh(); };
  });
  $("simUser").innerHTML = users.map((u,i)=>`<option value="${i}">${u.name} — ${u.role}</option>`).join("");
}

function renderAudit(){
  const list = users.filter(u=>unused(u).length);
  $("auditList").innerHTML = list.length
    ? list.map(u=>`<div class="finding">
        <b>${u.name} <span class="tag ${TAG[u.role]}">${u.role}</span></span></b>
        <span>لم يستخدم: ${unused(u).map(p=>LABEL[p]).join("، ")}.
        الاقتراح (Least Privilege): خفض الدور إلى
        <b style="display:inline;color:var(--green)">${suggest(u)}</b></span>
      </div>`).join("")
    : '<div class="finding"><b class="green">كل المستخدمين ملتزمون بأقل الصلاحيات</b></div>';
}
function suggest(u){
  if(u.used.includes("delete")) return "Admin";
  if(u.used.includes("write")) return "Editor";
  return "Viewer";
}

$("simBtn").onclick = () => {
  const u = users[$("simUser").value], a = $("simAction").value;
  const ok = PERMS[u.role].includes(a);
  const r = $("simResult");
  r.className = "result " + (ok ? "ok" : "no");
  r.textContent = ok
    ? `✔ تم السماح — ${u.name} يمتلك صلاحية ${LABEL[a]}.`
    : `✖ تم الرفض — دور ${u.role} لا يمتلك صلاحية ${LABEL[a]}.`;
};
$("auditBtn").onclick = renderAudit;

function refresh(){ renderStats(); renderUsers(); renderAudit(); }

document.querySelectorAll("aside a").forEach(a=>{
  a.onclick = () => {
    document.querySelectorAll("aside a").forEach(x=>x.classList.remove("active"));
    document.querySelectorAll("section").forEach(x=>x.classList.remove("show"));
    a.classList.add("active");
    $(a.dataset.t).classList.add("show");
  };
});
refresh();
</script>
</body>
</html>
