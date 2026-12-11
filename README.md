# exam-review
<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>段考解題思路練習</title>
<style>
:root{--bg:#f5f3ed;--paper:#fffefa;--ink:#27352f;--muted:#68766e;--green:#276b55;--mint:#e1f1e8;--line:#dce3dc;--red:#a1433c;--soft:#f0f4ef;--softbad:#fff0ed;--onp:#fff;--field:#fff;--dashed:#aab9ae;--barbg:#e8ece7;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121815;--paper:#1b2420;--ink:#e6ede8;--muted:#9aaaa0;--green:#5fbf9c;--mint:#1f3a2f;--line:#33403a;--red:#e8908a;--soft:#232d28;--softbad:#3a2321;--onp:#10201a;--field:#222c27;--dashed:#4a5a51;--barbg:#2b3630;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Noto Sans TC",sans-serif}
.app{max-width:820px;margin:auto;padding:22px 15px 36px}
.hero{padding:4px 2px 16px}
.eyebrow{font-size:13px;font-weight:750;letter-spacing:.08em;color:var(--green)}
h1{font-size:clamp(25px,7vw,34px);line-height:1.25;margin:7px 0}
.hero p{color:var(--muted);line-height:1.65;margin:8px 0 0}
.panel{background:var(--paper);border:1px solid var(--line);border-radius:18px;padding:18px;box-shadow:0 8px 22px #2233280a}
.stack{display:grid;gap:17px}
.label{font-size:14px;font-weight:750;margin-bottom:8px}
.field{width:100%;min-height:46px;padding:10px 12px;border:1px solid var(--line);border-radius:11px;background:var(--field);color:var(--ink);font:inherit}
.textarea{min-height:92px;resize:vertical}
.row{display:grid;gap:13px}
.row2{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.btn,.primary,.danger{min-height:46px;padding:11px 14px;border:1px solid var(--line);border-radius:12px;background:var(--field);color:var(--ink);font:inherit;font-weight:700;cursor:pointer}
.btn.sel{background:var(--mint);border-color:var(--green);color:var(--green);box-shadow:inset 0 0 0 1px var(--green)}
.primary{border:0;background:var(--green);color:var(--onp)}
.danger{border-color:var(--red);color:var(--red);background:var(--softbad)}
.primary:disabled{opacity:.45;cursor:not-allowed}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:3px solid #c68a32;outline-offset:2px}
.divider{height:1px;background:var(--line)}
.title{font-size:16px;margin:0}
.hint{font-size:13px;line-height:1.6;color:var(--muted);margin:6px 0 0}
.status{padding:12px;border-radius:11px;background:var(--soft);color:var(--muted);font-size:14px;line-height:1.6}
.status.error{background:var(--softbad);color:var(--red)}
.filebox{border:1px dashed var(--dashed);border-radius:12px;padding:13px;background:var(--soft)}
.filebox input{width:100%;font:inherit;color:var(--muted)}
.chips{display:flex;flex-wrap:wrap;gap:7px;margin-top:8px}
.chip{font-size:12px;color:var(--green);background:var(--mint);border-radius:99px;padding:5px 9px;font-weight:700}
.unitrow{display:grid;grid-template-columns:1fr auto;gap:8px}
.qrow{display:grid;gap:10px;border:1px solid var(--line);border-radius:13px;padding:13px;background:var(--field)}
.qhead{display:flex;justify-content:space-between;gap:8px;align-items:flex-start}
.qtext{font-weight:700;line-height:1.5;white-space:pre-wrap}
.qmeta{font-size:12px;color:var(--muted);margin-top:5px}
.qactions{display:flex;gap:7px;flex:none}
.qactions button{min-height:37px;padding:7px 10px}
.opts-edit{display:grid;gap:8px}
.opt-edit{display:grid;grid-template-columns:34px 1fr 38px;gap:7px;align-items:center}
.opt-edit input[type=radio]{width:18px;height:18px;accent-color:var(--green)}
.opt-edit button{min-height:40px;padding:6px}
.section{display:grid;gap:11px}
.tiny{font-size:12px;color:var(--muted)}
.hidden{display:none!important}
.modal{position:fixed;inset:0;background:#000a;display:flex;align-items:center;justify-content:center;padding:20px;z-index:50}
.modal .box{background:var(--paper);border:1px solid var(--line);border-radius:16px;padding:20px;max-width:420px;width:100%}
.modal p{line-height:1.6;margin:0 0 16px;white-space:pre-wrap}
.quiztop{display:flex;justify-content:space-between;gap:10px;color:var(--muted);font-size:14px}
.bar{height:7px;background:var(--barbg);border-radius:9px;overflow:hidden;margin:12px 0 18px}
.bar span{display:block;height:100%;background:var(--green)}
.question{font-size:20px;line-height:1.65;margin:14px 0;font-weight:750}
.opts{display:grid;gap:9px}
.opt{width:100%;text-align:left;display:flex;gap:11px;align-items:flex-start;background:var(--field);border:1px solid var(--line);border-radius:12px;padding:13px;color:var(--ink);font:inherit;line-height:1.55;cursor:pointer}
.opt .letter{color:var(--green);font-weight:800;flex:none}
.opt.correct{background:var(--mint);border-color:var(--green)}
.opt.incorrect{background:var(--softbad);border-color:var(--red)}
.opt:disabled{cursor:default}
.feedback{margin-top:13px;padding:13px;border-radius:11px;background:var(--soft);line-height:1.65}
.feedback.bad{background:var(--softbad)}
.feedback strong{display:block;margin-bottom:4px}
.nextrow{display:flex;justify-content:flex-end;margin-top:14px}
.next{width:auto;padding-inline:22px}
.score{text-align:center;font-size:48px;font-weight:850;color:var(--green);margin:10px}
.end{text-align:center}
.small{font-size:12px;color:var(--muted);text-align:center;margin-top:14px}
@media(min-width:640px){.app{padding-top:30px}.panel{padding:22px}.row{grid-template-columns:1fr 1fr}.full{grid-column:1/-1}.question{font-size:22px}}
</style>
</head>
<body>
<main class="app">
<header class="hero">
  <div class="eyebrow">段考數學・解題思路練習</div>
  <h1>段考題庫管理</h1>
  <p>每次段考可自訂名稱與單元，匯入題庫，或直接新增、編輯和刪除題目。</p>
</header>

<section id="manage" class="panel stack">
  <div class="row">
    <div>
      <div class="label">段考名稱</div>
      <input id="examName" class="field" placeholder="例如：高一上第二次段考">
    </div>
  </div>

  <div id="status" class="status">尚無題庫。輸入段考名稱後，可以新增單元與題目，或匯入 JSON。</div>
  <button id="openIo" class="btn">匯入／備份題庫</button>

  <div>
    <div class="label">單元管理</div>
    <div class="unitrow">
      <input id="newUnit" class="field" placeholder="輸入單元名稱">
      <button id="addUnit" class="btn">新增單元</button>
    </div>
    <div id="unitChips" class="chips"></div>
  </div>

  <div class="divider"></div>

  <div class="row">
    <div>
      <div class="label">題目所屬單元</div>
      <select id="editUnit" class="field"></select>
    </div>
    <div>
      <div class="label">難度</div>
      <select id="editLevel" class="field">
        <option value="basic">初級</option>
        <option value="advanced">進階</option>
      </select>
    </div>
  </div>

  <div>
    <div class="label">題目</div>
    <textarea id="editQuestion" class="field textarea" placeholder="輸入題目內容"></textarea>
  </div>

  <div>
    <div class="label">選項（選取正確答案）</div>
    <div id="optionFields" class="opts-edit"></div>
    <button id="addOption" class="btn" style="margin-top:9px">＋ 增加選項</button>
  </div>

  <div>
    <div class="label">解題思路／詳解</div>
    <textarea id="editExplanation" class="field textarea" placeholder="說明應採用的概念或解題第一步"></textarea>
  </div>

  <div class="row2">
    <button id="saveQuestion" class="primary">新增題目</button>
    <button id="cancelEdit" class="btn hidden">取消編輯</button>
  </div>

  <div class="divider"></div>
  <div>
    <h2 class="title">目前題庫</h2>
    <p id="bankSummary" class="hint">0 題</p>
  </div>
  <div id="questionList" class="section"></div>

  <div class="divider"></div>
  <div>
    <h2 class="title">錯題本</h2>
    <p id="wrongSummary" class="hint"></p>
    <p class="hint">練習時答錯的題目會自動加入；同一題連續答對 2 次就算訂正完成，自動移出。</p>
  </div>
  <div class="row2">
    <button id="startWrong" class="primary" disabled>練習錯題</button>
    <button id="clearWrong" class="btn" disabled>清空錯題本</button>
  </div>
  <div id="wrongList" class="section"></div>

  <div class="divider"></div>
  <div>
    <h2 class="title">開始練習</h2>
    <p class="hint">只會從符合所選單元與難度的題目中抽題。</p>
  </div>
  <div class="row">
    <div>
      <div class="label">練習單元</div>
      <select id="practiceUnit" class="field"></select>
    </div>
    <div>
      <div class="label">難度</div>
      <div class="row2" id="practiceLevels">
        <button class="btn sel" data-level="basic">初級</button>
        <button class="btn" data-level="advanced">進階</button>
      </div>
    </div>
    <div>
      <div class="label">題數</div>
      <div class="row2" id="counts">
        <button class="btn sel" data-count="8">8 題</button>
        <button class="btn" data-count="12">12 題</button>
      </div>
    </div>
    <div class="full"><button id="start" class="primary" disabled>開始練習</button></div>
  </div>
</section>

<section id="io" class="panel stack hidden">
  <div><button id="closeIo" class="btn">← 回主畫面</button></div>
  <div>
    <h2 class="title">匯入題庫</h2>
    <p class="hint">選擇題庫 JSON 檔。匯入會取代目前題庫，取代前會先詢問。</p>
  </div>
  <div class="filebox"><input id="file" type="file" accept=".json,application/json"></div>
  <div id="ioStatus" class="status">尚未選擇檔案。</div>
  <div class="divider"></div>
  <div>
    <h2 class="title">備份與共用</h2>
    <p class="hint">匯出的 JSON 可用上方的「匯入題庫」還原，也能傳給同學，讓他們匯入同一份題庫。</p>
  </div>
  <div class="row2">
    <button id="exportBtn" class="btn">匯出備份</button>
  </div>

</section>

<section id="quiz" class="panel hidden" aria-live="polite">
  <div class="quiztop"><span id="progress"></span><span id="scoreline"></span></div>
  <div class="bar"><span id="fill"></span></div>
  <div class="chips">
    <span class="chip" id="qexam"></span>
    <span class="chip" id="qunit"></span>
    <span class="chip" id="qlevel"></span>
  </div>
  <h2 id="question" class="question"></h2>
  <div id="options" class="opts"></div>
  <div id="feedback" class="feedback hidden"></div>
  <div class="nextrow"><button id="next" class="primary next hidden">下一題</button></div>
</section>

<section id="result" class="panel hidden"></section>
<div id="modal" class="modal hidden" role="dialog" aria-modal="true"><div class="box"><p id="modalMsg"></p><div class="row2"><button id="modalNo" class="btn">取消</button><button id="modalYes" class="primary">確定</button></div></div></div>
<div class="small">題庫只保存在目前瀏覽器；請定期按「匯出備份」另外保存。</div>
</main>

<script>
const KEY='exam-math-bank-manager-v2';
let data={examName:'',units:[],questions:[]},editId=null,practiceLevel='basic',practiceCount=8,deck=[],at=0,score=0,locked=false;
const $=id=>document.getElementById(id);
const WKEY='exam-math-wrong-v1';
let wrong={},roundWrong=[];
try{wrong=JSON.parse(localStorage.getItem(WKEY)||'{}')||{}}catch(e){wrong={}}
function wk(q){return q.unit+'||'+q.question}
function wrongQs(){return data.questions.filter(q=>wrong[wk(q)])}
function saveWrong(){try{localStorage.setItem(WKEY,JSON.stringify(wrong))}catch(e){}renderWrong()}
function renderWrong(){
  const qs=wrongQs();
  $('wrongSummary').textContent=qs.length?`${qs.length} 題待訂正`:'目前沒有錯題。';
  $('startWrong').disabled=!qs.length;$('clearWrong').disabled=!qs.length;
  const box=$('wrongList');box.innerHTML='';
  qs.forEach(q=>{
    const w=wrong[wk(q)],d=document.createElement('details');d.className='qrow';
    const last=w.last!=null&&q.options[w.last]!=null?`你上次選：${esc(q.options[w.last])}<br>`:'';
    d.innerHTML=`<summary class="qtext">${esc(q.question)}</summary><div class="qmeta">${esc(q.unit)}・錯 ${w.miss} 次・連續答對 ${w.streak}/2</div><div class="hint" style="margin-top:8px">${last}正確答案：${String.fromCharCode(65+q.answer)}. ${esc(q.options[q.answer])}<br>${q.explanation?esc(q.explanation):'本題尚未填寫詳解。'}</div><div class="qactions" style="margin-top:8px"><button class="btn">已經會了，移出</button></div>`;
    d.querySelector('button').onclick=()=>{delete wrong[wk(q)];saveWrong()};
    box.appendChild(d);
  });
}
function ask(msg){return new Promise(res=>{$('modalMsg').textContent=msg;$('modal').classList.remove('hidden');const done=v=>{$('modal').classList.add('hidden');res(v)};$('modalYes').onclick=()=>done(true);$('modalNo').onclick=()=>done(false);$('modalYes').focus()})}

function esc(s){
  return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function setStatus(t,err=false){
  $('status').textContent=t;
  $('status').classList.toggle('error',err);
  $('ioStatus').textContent=t;$('ioStatus').classList.toggle('error',err);
}
function persist(){
  data.examName=$('examName').value.trim();
  try{localStorage.setItem(KEY,JSON.stringify(data))}
  catch(e){setStatus('題庫已更新，但瀏覽器儲存空間不足，請匯出 JSON 備份。',true)}
  renderAll();
}
function validate(raw){
  if(!raw||typeof raw!=='object')throw Error('JSON 根資料必須是物件。');
  const name=String(raw.examName||raw.exam||raw.title||'').trim();
  const qs=Array.isArray(raw.questions)?raw.questions:[];
  if(!name)throw Error('JSON 缺少 examName（段考名稱）。');
  const units=Array.isArray(raw.units)
    ?raw.units.map(u=>typeof u==='string'?u:(u&&u.name)||'').map(x=>String(x).trim()).filter(Boolean)
    :[];
  const out=qs.map((q,i)=>{
    let unit=String(q.unit||q.topic||'').trim();
    let question=String(q.question||q.prompt||'').trim();
    let options=q.options;
    if(!unit||!question||!Array.isArray(options)||options.length<2)
      throw Error(`第 ${i+1} 題需包含 unit、question 與至少兩個 options。`);
    let answer=q.answer;
    if(typeof answer==='string'){
      const a=answer.trim().toUpperCase();
      answer=/^[A-Z]$/.test(a)?a.charCodeAt(0)-65:options.findIndex(o=>String(o)===answer);
    }
    if(!Number.isInteger(answer)||answer<0||answer>=options.length)
      throw Error(`第 ${i+1} 題 answer 請用從 0 起算的數字索引，或 A/B/C/D。`);
    let lv=String(q.level||'basic').toLowerCase();
    if(['進階','advanced'].includes(lv))lv='advanced';else lv='basic';
    return{
      id:'q-'+Date.now()+'-'+i+'-'+Math.random().toString(36).slice(2),
      unit,level:lv,question,options:options.map(String),answer,
      explanation:String(q.explanation||q.reasoning||'')
    };
  });
  return{examName:name,units:[...new Set([...units,...out.map(q=>q.unit)])],questions:out};
}
function renderAll(){
  renderWrong();
  if(data.examName)$('examName').value=data.examName;
  const names=[...new Set([...data.units,...data.questions.map(q=>q.unit)])];
  data.units=names;
  $('unitChips').innerHTML=names.map(n=>`<span class="chip">${esc(n)}</span>`).join('')||'<span class="tiny">尚未新增單元</span>';
  for(const id of ['editUnit','practiceUnit']){
    let s=$(id),old=s.value;
    s.innerHTML='';
    if(id==='practiceUnit'){
      let all=document.createElement('option');
      all.value='*';all.textContent='全部單元';s.appendChild(all);
    }
    names.forEach(n=>{
      let o=document.createElement('option');o.value=n;o.textContent=n;s.appendChild(o);
    });
    if([...s.options].some(o=>o.value===old))s.value=old;
    else if(names.length)s.value=names[0];
  }
  $('saveQuestion').disabled=!names.length;
  $('start').disabled=!data.questions.length;
  $('bankSummary').textContent=`${data.questions.length} 題・${names.length} 個單元`;
  const list=$('questionList');list.innerHTML='';
  if(!data.questions.length){
    list.innerHTML='<div class="status">目前沒有題目。選擇單元並填寫表單即可新增。</div>';
    return;
  }
  data.questions.forEach((q,i)=>{
    let card=document.createElement('article');card.className='qrow';
    card.innerHTML=`<div class="qhead"><div><div class="qtext">${i+1}. ${esc(q.question)}</div><div class="qmeta">${esc(q.unit)}・${q.level==='basic'?'初級':'進階'}・${q.options.length} 個選項</div></div><div class="qactions"><button class="btn" data-action="edit">編輯</button><button class="danger" data-action="delete">刪除</button></div></div>`;
    card.querySelector('[data-action="edit"]').onclick=()=>editQuestion(q.id);
    card.querySelector('[data-action="delete"]').onclick=()=>deleteQuestion(q.id);
    list.appendChild(card);
  });
}
function renderOptions(values=['','','',''],answer=0){
  const box=$('optionFields');box.innerHTML='';
  values.forEach((v,i)=>{
    let row=document.createElement('div');row.className='opt-edit';
    row.innerHTML=`<input type="radio" name="correct" aria-label="設為正確答案" ${i===answer?'checked':''}><input class="field" aria-label="選項 ${i+1}" placeholder="選項 ${String.fromCharCode(65+i)}" value=""><button class="btn" type="button" aria-label="刪除此選項">×</button>`;
    row.children[1].value=v;
    row.children[2].onclick=()=>{
      if(box.children.length<=2){setStatus('每題至少保留兩個選項。',true);return}
      let was=row.children[0].checked;row.remove();
      if(was)box.firstElementChild.querySelector('input[type=radio]').checked=true;
      [...box.children].forEach((r,j)=>r.children[1].placeholder='選項 '+String.fromCharCode(65+j));
    };
    box.appendChild(row);
  });
}
function resetForm(){
  editId=null;$('editQuestion').value='';$('editExplanation').value='';
  $('editLevel').value='basic';renderOptions();
  $('saveQuestion').textContent='新增題目';$('cancelEdit').classList.add('hidden');
}
$('addUnit').onclick=()=>{
  let n=$('newUnit').value.trim();
  if(!n){setStatus('請先輸入單元名稱。',true);return}
  if(data.units.includes(n)){setStatus('這個單元已存在。',true);return}
  data.units.push(n);$('newUnit').value='';persist();setStatus(`已新增單元「${n}」。`);
};
$('newUnit').addEventListener('keydown',e=>{if(e.key==='Enter')$('addUnit').click()});
$('addOption').onclick=()=>{
  if($('optionFields').children.length>=8){setStatus('單題最多設定 8 個選項。',true);return}
  let values=[...$('optionFields').children].map(r=>r.children[1].value);
  let ans=[...$('optionFields').children].findIndex(r=>r.children[0].checked);
  values.push('');renderOptions(values,ans<0?0:ans);
};
$('saveQuestion').onclick=()=>{
  let unit=$('editUnit').value,question=$('editQuestion').value.trim();
  let rows=[...$('optionFields').children],options=rows.map(r=>r.children[1].value.trim());
  let answer=rows.findIndex(r=>r.children[0].checked),level=$('editLevel').value;
  let explanation=$('editExplanation').value.trim();
  if(!unit){setStatus('請先新增單元。',true);return}
  if(!question){setStatus('請輸入題目。',true);return}
  if(options.length<2||options.some(x=>!x)){setStatus('請填妥至少兩個選項。',true);return}
  if(answer<0){setStatus('請選取正確答案。',true);return}
  let q={id:editId||('q-'+Date.now()+'-'+Math.random().toString(36).slice(2)),unit,level,question,options,answer,explanation};
  if(editId){let i=data.questions.findIndex(x=>x.id===editId);if(i>=0)data.questions[i]=q}
  else data.questions.push(q);
  let wasEdit=!!editId;persist();resetForm();
  setStatus(wasEdit?'題目已更新。':'題目已新增。');
};
$('cancelEdit').onclick=resetForm;
function editQuestion(id){
  let q=data.questions.find(x=>x.id===id);if(!q)return;
  editId=id;$('editUnit').value=q.unit;$('editLevel').value=q.level;
  $('editQuestion').value=q.question;$('editExplanation').value=q.explanation;
  renderOptions(q.options,q.answer);$('saveQuestion').textContent='儲存修改';
  $('cancelEdit').classList.remove('hidden');window.scrollTo({top:0,behavior:'smooth'});
}
async function deleteQuestion(id){
  let q=data.questions.find(x=>x.id===id);
  if(!q||!(await ask(`確定刪除題目「${q.question.slice(0,45)}${q.question.length>45?'…':''}」？`)))return;
  data.questions=data.questions.filter(x=>x.id!==id);persist();setStatus('題目已刪除。');
}
$('file').onchange=async e=>{
  let f=e.target.files?.[0];if(!f)return;
  try{
    let imported=validate(JSON.parse(await f.text()));
    if(data.questions.length&&!(await ask(`匯入「${imported.examName}」將取代目前題庫「${data.examName||'未命名'}」，共 ${data.questions.length} 題。確定繼續？`))){
      e.target.value='';return;
    }
    data=imported;$('examName').value=data.examName;persist();resetForm();
    setStatus(`成功匯入「${data.examName}」：${data.questions.length} 題。`);closeIo();
  }catch(err){setStatus(err.message||'JSON 匯入失敗。',true)}
  e.target.value='';
};
function openIo(){$('manage').classList.add('hidden');$('io').classList.remove('hidden');window.scrollTo({top:0})}
function closeIo(){$('io').classList.add('hidden');$('manage').classList.remove('hidden');window.scrollTo({top:0})}
$('openIo').onclick=openIo;$('closeIo').onclick=closeIo;
$('examName').onchange=()=>{data.examName=$('examName').value.trim();persist();setStatus('段考名稱已儲存。')};
try{
  let saved=localStorage.getItem(KEY);
  if(saved){
    let d=JSON.parse(saved);
    data={examName:String(d.examName||''),units:Array.isArray(d.units)?d.units:[],questions:Array.isArray(d.questions)?d.questions:[]};
    renderAll();if(data.examName)setStatus(`已載入「${data.examName}」題庫，共 ${data.questions.length} 題。`);
  }
}catch(e){localStorage.removeItem(KEY)}
renderOptions();renderAll();

document.querySelectorAll('#practiceLevels .btn').forEach(b=>b.onclick=()=>{
  document.querySelectorAll('#practiceLevels .btn').forEach(x=>x.classList.remove('sel'));
  b.classList.add('sel');practiceLevel=b.dataset.level;
});
document.querySelectorAll('#counts .btn').forEach(b=>b.onclick=()=>{
  document.querySelectorAll('#counts .btn').forEach(x=>x.classList.remove('sel'));
  b.classList.add('sel');practiceCount=+b.dataset.count;
});
function shuffle(a){
  for(let i=a.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}
  return a;
}
$('start').onclick=()=>{
  let u=$('practiceUnit').value;
  let pool=data.questions.filter(q=>(u==='*'||q.unit===u)&&q.level===practiceLevel);
  if(!pool.length){setStatus('所選單元與難度目前沒有題目，請調整選項或新增題目。',true);return}
  deck=shuffle(pool.slice()).slice(0,Math.min(practiceCount,pool.length));
  begin();
};
function begin(){
  at=0;score=0;roundWrong=[];$('manage').classList.add('hidden');$('result').classList.add('hidden');
  $('quiz').classList.remove('hidden');showQuestion();
}
$('startWrong').onclick=()=>{
  const pool=wrongQs();if(!pool.length)return;
  deck=shuffle(pool.slice()).slice(0,12);begin();
};
$('clearWrong').onclick=async()=>{
  if(!(await ask('確定清空整個錯題本嗎？'))) return;
  wrong={};saveWrong();setStatus('錯題本已清空。');
};
function showQuestion(){
  locked=false;let q=deck[at];
  $('progress').textContent=`第 ${at+1} 題／${deck.length} 題`;
  $('scoreline').textContent=`答對 ${score} 題`;
  $('fill').style.width=`${at/deck.length*100}%`;
  $('qexam').textContent=data.examName;$('qunit').textContent=q.unit;
  $('qlevel').textContent=q.level==='basic'?'初級':'進階';
  $('question').textContent=q.question;$('feedback').className='feedback hidden';
  $('next').classList.add('hidden');$('next').textContent=at===deck.length-1?'看結果':'下一題';
  $('options').innerHTML='';
  q.options.forEach((v,i)=>{
    let b=document.createElement('button');b.className='opt';
    let l=document.createElement('span');l.className='letter';l.textContent=String.fromCharCode(65+i)+'.';
    let t=document.createElement('span');t.textContent=v;b.append(l,t);
    b.onclick=()=>answer(i);$('options').appendChild(b);
  });
}
function answer(n){
  if(locked)return;locked=true;let q=deck[at],ok=n===q.answer,note='',k=wk(q);if(ok)score++;
  [...$('options').children].forEach((b,i)=>{
    b.disabled=true;if(i===q.answer)b.classList.add('correct');else if(i===n)b.classList.add('incorrect');
  });
  if(!ok){
    const w=wrong[k]||{miss:0,streak:0};w.miss++;w.streak=0;w.last=n;wrong[k]=w;roundWrong.push(q);
    note='<br><small>已加入錯題本。</small>';saveWrong();
  }else if(wrong[k]){
    wrong[k].streak++;
    if(wrong[k].streak>=2){delete wrong[k];note='<br><small>訂正完成，已移出錯題本。</small>'}
    else note=`<br><small>訂正中：連續答對 ${wrong[k].streak}/2。</small>`;
    saveWrong();
  }
  let f=$('feedback');f.className='feedback'+(ok?'':' bad');
  f.innerHTML=`<strong>${ok?'答對了！':'看看解題思路'}</strong>${q.explanation?esc(q.explanation):'本題尚未填寫詳解。'}${note}`;
  $('scoreline').textContent=`答對 ${score} 題`;$('next').classList.remove('hidden');
}
$('next').onclick=()=>{at++;if(at<deck.length)showQuestion();else finish()};
function finish(){
  $('quiz').classList.add('hidden');let pct=Math.round(score/deck.length*100);
  const again=roundWrong.slice();
  const review=again.length?`<div style="text-align:left;margin:14px 0"><h3>本輪錯題訂正</h3>${again.map(q=>`<div class="qrow" style="margin-top:8px"><div class="qtext">${esc(q.question)}</div><div class="hint">正確答案：${String.fromCharCode(65+q.answer)}. ${esc(q.options[q.answer])}<br>${q.explanation?esc(q.explanation):'本題尚未填寫詳解。'}</div></div>`).join('')}</div>`:'';
  const retry=again.length?'<button id="retry" class="btn" style="margin-bottom:10px">重做本輪錯題</button>':'';
  $('result').classList.remove('hidden');
  $('result').innerHTML=`<div class="end"><div class="eyebrow">${esc(data.examName)}・練習完成</div><h2>本輪成績</h2><div class="score">${score} / ${deck.length}</div><p>正確率 ${pct}%</p>${review}${retry}<button id="return" class="primary">回到題庫管理</button></div>`;
  if($('retry'))$('retry').onclick=()=>{deck=shuffle(again.slice());begin()};
  $('return').onclick=()=>{$('result').classList.add('hidden');$('manage').classList.remove('hidden')};
}

function bankPayload(){
  data.examName=$('examName').value.trim();
  return{examName:data.examName,units:data.units,questions:data.questions.map(q=>({unit:q.unit,level:q.level,question:q.question,options:q.options,answer:q.answer,explanation:q.explanation}))};
}
$('exportBtn').onclick=()=>{
  if(!data.questions.length){setStatus('目前沒有題目可以匯出。',true);return}
  const name=(data.examName||$('examName').value.trim()||'題庫').replace(/[\\/:*?"<>|]/g,'_');
  try{
    const blob=new Blob([JSON.stringify(bankPayload(),null,2)],{type:'application/json'});
    const url=URL.createObjectURL(blob),a=document.createElement('a');
    a.href=url;a.download=name+'.json';document.body.appendChild(a);a.click();a.remove();
    setTimeout(()=>URL.revokeObjectURL(url),2000);
    setStatus('已匯出備份檔。');
  }catch(e){setStatus('匯出失敗，請再試一次。',true)}
};
</script>
</body>
</html>
