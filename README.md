# Interactive Exam — Law on Tourism & Hospitality

This is a single-page interactive exam (HTML + JS). Users type answers and get instant feedback.

## Files
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>Interactive Exam — Law on Tourism & Hospitality</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    :root{
      --bg:#f6f8fa; --card:#fff; --accent:#1557a1; --ok:#1b8a3e; --bad:#c23b3b;
      --muted:#6b7280; font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    body{background:linear-gradient(180deg,#eef6ff 0%,var(--bg) 70%); margin:0; padding:24px; color:#0b1220;}
    .container{max-width:900px; margin:0 auto;}
    header{display:flex; align-items:center; justify-content:space-between; gap:12px; margin-bottom:18px;}
    h1{font-size:20px; margin:0;}
    .controls{display:flex; gap:8px; align-items:center;}
    .card{background:var(--card); padding:18px; border-radius:10px; box-shadow:0 6px 18px rgba(12,30,59,0.06); margin-bottom:14px;}
    .q{margin-bottom:12px; display:grid; grid-template-columns: 1fr auto; gap:8px; align-items:center;}
    label{font-weight:600; color:#092241;}
    small{display:block;color:var(--muted); margin-top:6px; font-weight:500;}
    input[type="text"]{padding:10px 12px; border-radius:8px; border:1px solid #d6dbe6; width:100%;}
    button{background:var(--accent); color:#fff; border:0; padding:8px 12px; border-radius:8px; cursor:pointer;}
    button.ghost{background:#fff; border:1px solid #d6dbe6; color:#111;}
    .feedback{font-weight:700; margin-left:12px;}
    .ok{color:var(--ok);} .bad{color:var(--bad);} .muted{color:var(--muted);}
    .score{font-size:14px; color:#0b1220;}
    .section-title{font-weight:800; margin-top:6px; margin-bottom:8px; font-size:16px;}
    .actions{display:flex; gap:8px; margin-top:10px;}
    .show-answer{background:linear-gradient(90deg,#fef3c7,#fee2b3); color:#6b3b00;}
    footer{margin-top:22px; color:var(--muted); font-size:13px;}
    @media (max-width:640px){ .q{grid-template-columns: 1fr;} .feedback{margin-left:0; margin-top:8px;} }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>Interactive Exam — Law on Tourism & Hospitality</h1>
        <div class="score">Score: <span id="score">0</span> / <span id="total">70</span></div>
        <small>Type your answer then press <strong>Enter</strong> or click <strong>Check</strong>.</small>
      </div>
      <div class="controls">
        <button id="checkAll">Check All</button>
        <button id="resetAll" class="ghost">Reset</button>
        <button id="showAnswers" class="show-answer">Show Answers</button>
      </div>
    </header>

    <!-- MCQs (20) -->
    <div class="card" id="mcqCard">
      <div class="section-title">I. Multiple Choice (20 pts) — type the letter (a/b/c/d)</div>
      <div id="mcqList"></div>
    </div>

    <!-- True/False (15) -->
    <div class="card">
      <div class="section-title">II. True or False (15 pts) — type T or F</div>
      <div id="tfList"></div>
    </div>

    <!-- Identification (30) -->
    <div class="card">
      <div class="section-title">III. Identification (30 pts) — type the correct term/phrase</div>
      <div id="idList"></div>
    </div>

    <!-- Short Answer / Essay (20) - not auto-graded -->
    <div class="card">
      <div class="section-title">IV. Short Answer / Essay (5 items × 4 pts = 20 pts)</div>
      <p class="muted">These essay answers are shown for input but are <strong>not auto-graded</strong>. They are included so you can record responses.</p>
      <div id="essayList"></div>
    </div>

    <footer>
      Built from uploaded exam content.
    </footer>
  </div>

  <script>
  /* ==== Data & Key ==== */
  const mcqs = [
    {q:"1. Law is a system of rules developed by society or government to deal with ________.", opts:{a:"travel, tourism, hospitality", b:"crime, business agreements, and social relationships", c:"economics and agriculture", d:"recreation"}, key:["b","crime business agreements and social relationships","crime, business agreements, and social relationships"]},
    {q:"2. Which branch of government interprets the law?", opts:{a:"Legislative", b:"Executive", c:"Judicial", d:"Administrative"}, key:["c","judicial"]},
    {q:"3. Which is NOT a characteristic of law?", opts:{a:"Rule of human conduct", b:"Just and obligatory", c:"Optional for foreigners", d:"Promulgated by competent authority"}, key:["c","optional for foreigners"]},
    {q:"4. The Senate and Congress compose the ________.", opts:{a:"Judiciary", b:"Executive", c:"Legislative", d:"Cabinet"}, key:["c","legislative"]},
    {q:"5. Substantive law refers to laws that ________.", opts:{a:"provide procedures for enforcing rights", b:"create, define, and regulate rights and duties", c:"are related only to private matters", d:"apply only to government employees"}, key:["b","create define and regulate rights and duties"]},
    {q:"6. Law that affects society as a whole is called ________.", opts:{a:"Private Law", b:"Public Law", c:"Adjective Law", d:"Substantive Law"}, key:["b","public law"]},
    {q:"7. Hospitality laws deal with the following industries except:", opts:{a:"Restaurants", b:"Hotels", c:"Spas", d:"Military camps"}, key:["d","military camps"]},
    {q:"8. The Constitution is considered the ________.", opts:{a:"basic and paramount law", b:"lowest form of law", c:"temporary guide", d:"code of ethics"}, key:["a","basic and paramount law"]},
    {q:"9. A compact between two or more nations is called a ________.", opts:{a:"contract", b:"treaty", c:"ordinance", d:"jurisprudence"}, key:["b","treaty"]},
    {q:"10. Jurisprudence refers to ________.", opts:{a:"decisions of local courts", b:"Supreme Court decisions", c:"executive memoranda", d:"Congressional hearings"}, key:["b","supreme court decisions","supreme court decision","supreme court"]},
    {q:"11. The waters around, between, and connecting the islands are considered ________.", opts:{a:"territorial seas", b:"internal waters", c:"exclusive zones", d:"open seas"}, key:["b","internal waters"]},
    {q:"12. Which inherent power allows the government to regulate behavior for public welfare?", opts:{a:"Police power", b:"Taxation", c:"Eminent domain", d:"Legislation"}, key:["a","police power"]},
    {q:"13. Taking private property for public use with just compensation is called ________.", opts:{a:"taxation", b:"regulation", c:"eminent domain", d:"police power"}, key:["c","eminent domain"]},
    {q:"14. The purpose of the Bill of Rights is to ________.", opts:{a:"grant privileges to senators", b:"protect citizens from abuses", c:"regulate tourism businesses", d:"limit private contracts"}, key:["b","protect citizens from abuses"]},
    {q:"15. A search warrant is issued ________.", opts:{a:"by police officers", b:"by mayors", c:"by judges", d:"by the barangay captain"}, key:["c","by judges","judges"]},
    {q:"16. Citizenship acquired by blood relationship is known as ________.", opts:{a:"jus soli", b:"jus sanguinis", c:"naturalization", d:"expatriation"}, key:["b","jus sanguinis"]},
    {q:"17. A person born of Filipino parents in Dubai is considered ________.", opts:{a:"not Filipino", b:"Filipino by jus soli", c:"Filipino by blood", d:"Filipino only if father is Filipino"}, key:["c","filipino by blood","filipino by jus sanguinis","filipino"]},
    {q:"18. A partnership must have at least one general partner because ________.", opts:{a:"the law requires trust", b:"to protect creditors", c:"to avoid taxes", d:"the government runs it"}, key:["b","to protect creditors","protect creditors"]},
    {q:"19. In a sole proprietorship, the owner’s liability is ________.", opts:{a:"limited to investment", b:"nonexistent", c:"equal to corporate shares", d:"unlimited"}, key:["d","unlimited"]},
    {q:"20. Delectus personae refers to ________.", opts:{a:"right to select one’s partners", b:"right to sue a partner", c:"right to dissolve a corporation", d:"right to join associations"}, key:["a","right to select one's partners","right to select one's partner","right to select ones partners"]}
  ];

  const tfs = [
    {q:"21. Law must be observed only by Filipino citizens.", key:false},
    {q:"22. Private law affects small groups and individuals.", key:true},
    {q:"23. Customs and traditions may be considered as bases of law.", key:true},
    {q:"24. The executive branch creates laws.", key:false},
    {q:"25. The Philippines follows both jus soli and jus sanguinis equally.", key:false},
    {q:"26. Natural-born citizens must perform an act to acquire citizenship.", key:false},
    {q:"27. Freedom of speech includes the right to peacefully assemble.", key:true},
    {q:"28. Search and seizure can never be conducted without a warrant.", key:false},
    {q:"29. Employees cannot be dismissed without due process.", key:true},
    {q:"30. Eminent domain requires just compensation.", key:true},
    {q:"31. A limited partner is liable beyond his contribution.", key:false},
    {q:"32. Articles of partnership must not be kept secret.", key:true},
    {q:"33. Police power is used only in times of war.", key:false},
    {q:"34. A corporation is the simplest form of business to register.", key:false},
    {q:"35. Extradition is an agreement for surrendering persons charged with crimes.", key:true}
  ];

  const ids = [
    {q:"1. The system of rules that regulate crime, business agreements, and social relationships.", key:["law","the law","system of rules"]},
    {q:"2. Laws that create, define, and regulate rights and duties.", key:["substantive law","substantive"]},
    {q:"3. Laws that provide the method or procedure for enforcing rights.", key:["adjective law","adjective","procedural law","procedural"]},
    {q:"4. Law that affects society as a whole.", key:["public law","public"]},
    {q:"5. Body of law relating to families, individuals, and small groups.", key:["private law","private"]},
    {q:"6. Supreme and paramount law of the Philippines.", key:["constitution","1987 constitution","the constitution"]},
    {q:"7. A compact or agreement made between two or more independent nations.", key:["treaty"]},
    {q:"8. Decisions of the Supreme Court that form part of the legal system.", key:["jurisprudence","supreme court decisions"]},
    {q:"9. Customs and traditions recognized as bases of law.", key:["customs","traditions","customs and traditions"]},
    {q:"10. The waters around, between, and connecting Philippine islands.", key:["internal waters","internal waters of the philippines"]},
    {q:"11. Branch of government that interprets the law.", key:["judicial branch","judiciary","judicial"]},
    {q:"12. Power of the state to regulate behavior for public welfare.", key:["police power","police"]},
    {q:"13. Power of the government to forcibly take private property for public use with just compensation.", key:["eminent domain","expropriation"]},
    {q:"14. Power of the state to collect revenues to support government expenses.", key:["taxation","tax"]},
    {q:"15. The list of the most important rights of the citizens, protecting them from abuses.", key:["bill of rights","bill of rights of the constitution"]},
    {q:"16. Written order issued by a judge commanding officers to search for personal property.", key:["search warrant","warrant to search","search warrant"]},
    {q:"17. An order issued upon probable cause to arrest a specific person.", key:["warrant of arrest","arrest warrant"]},
    {q:"18. Principle requiring fairness and reasonableness of the law itself.", key:["substantive due process","substantive due process (principle)"]},
    {q:"19. Citizenship acquired by blood relationship.", key:["jus sanguinis","citizenship by blood"]},
    {q:"20. Citizenship determined by place of birth.", key:["jus soli","citizenship by birth"]},
    {q:"21. A process by which an alien acquires citizenship.", key:["naturalization","naturalisation"]},
    {q:"22. Form of business where owner has full control and unlimited liability.", key:["sole proprietorship","sole proprietor"]},
    {q:"23. Form of business where two or more persons contribute to a common fund for profit.", key:["partnership","contract of partnership"]},
    {q:"24. A partner who is not publicly known and does not take part in management.", key:["silent partner","silent"]},
    {q:"25. Principle allowing a person to freely choose whom they want as partner.", key:["delectus personae","delectus"]},
    {q:"26. Partnership where partners are liable to the extent of their personal property.", key:["general partnership","general partners"]},
    {q:"27. Partnership composed of at least one general partner and one limited partner.", key:["limited partnership","lp","limited partnership (lp)"]},
    {q:"28. Partners whose liability is limited only to their investment.", key:["limited partners","limited partner"]},
    {q:"29. Character of partnership requiring trust and confidence among partners.", key:["fiduciary","fiduciary in character"]},
    {q:"30. Articles or documents that must not be kept secret in a partnership.", key:["articles of partnership","articles"]},
  ];

  const essays = [
    {q:"51. Explain the difference between procedural due process and substantive due process.", placeholder:"Type your essay answer here..."},
    {q:"52. Describe three situations when search and seizure may be conducted without a warrant.", placeholder:"Type your answer here..."},
    {q:"53. Why is the national economy and patrimony provision important to Philippine tourism development?", placeholder:"Type your answer here..."},
    {q:"54. Discuss the difference between public law and private law with examples.", placeholder:"Type your answer here..."},
    {q:"55. Compare general partners and limited partners in terms of liability and participation.", placeholder:"Type your answer here..."}
  ];

  /* ===== Utilities ===== */
  function normalize(s){
    return (s||"").toString().trim().toLowerCase().replace(/[^\w\s]/g," ");
  }
  function matchAnswer(user, keys){
    const u = normalize(user);
    if(!u) return false;
    for(const k of keys){
      if(normalize(k) === u) return true;
    }
    for(const k of keys){
      const kNorm = normalize(k);
      const tokens = kNorm.split(/\s+/).filter(Boolean);
      if(tokens.length === 0) continue;
      if(u.includes(kNorm) && kNorm.length>2) return true;
      let matches = 0;
      for(const t of tokens){
        if(t.length>2 && u.includes(t)) matches++;
      }
      if(matches >= Math.max(1, Math.floor(tokens.length*0.6))) return true;
    }
    return false;
  }

  /* ===== Render & Logic ===== */
  const mcqList = document.getElementById('mcqList'),
        tfList = document.getElementById('tfList'),
        idList = document.getElementById('idList'),
        essayList = document.getElementById('essayList'),
        scoreEl = document.getElementById('score'),
        totalEl = document.getElementById('total');

  const state = {};
  const mcqPoints = 20, tfPoints = 15, idPoints = 30, essayPoints = 20;
  totalEl.textContent = mcqPoints + tfPoints + idPoints + essayPoints;

  function createInputRow(idx, question, type){
    const wrapper = document.createElement('div');
    wrapper.className = 'q';
    const left = document.createElement('div');
    left.innerHTML = `<label>${question}</label>`;
    const right = document.createElement('div' );
    const input = document.createElement('input');
    input.type = 'text';
    input.placeholder = (type==='mcq'?'Type letter (a/b/c/d)':'Type answer here');
    input.dataset.qid = idx;
    input.dataset.qtype = type;

    const checkBtn = document.createElement('button');
    checkBtn.textContent = 'Check';
    checkBtn.style.marginLeft='8px';
    const feed = document.createElement('span');
    feed.className='feedback muted';
    feed.dataset.qid = idx;

    input.addEventListener('keydown', (e)=>{
      if(e.key === 'Enter'){ e.preventDefault(); doCheck(idx, input.value, type, input, feed); }
    });
    checkBtn.addEventListener('click', ()=> doCheck(idx, input.value, type, input, feed) );

    right.appendChild(input);
    right.appendChild(checkBtn);
    right.appendChild(feed);

    wrapper.appendChild(left);
    wrapper.appendChild(right);
    return {wrapper, input, feed};
  }

  function doCheck(idx, val, type, inputEl, feedEl){
    let correct=false, pts=0;
    if(type==='mcq'){
      const entry = mcqs[idx];
      const v = normalize(val);
      const letter = v.split(/\s+/)[0] || "";
      if(["a","b","c","d"].includes(letter)){
        if(entry.key.some(k=>k===letter)) correct=true;
      }
      if(!correct){
        for(const k of entry.key){
          if(normalize(k) === v || v.includes(normalize(k))) { correct=true; break; }
        }
      }
      pts = correct ? 1 : 0;
    } else if(type==='tf'){
      const entry = tfs[idx];
      const v = normalize(val);
      const truth = (v.startsWith('t') || v.startsWith('1') || v==='true');
      const fals = (v.startsWith('f') || v.startsWith('0') || v==='false');
      let userBool = null;
      if(truth) userBool = true;
      else if(fals) userBool = false;
      if(userBool !== null && userBool === entry.key) correct = true;
      pts = correct ? 1 : 0;
    } else if(type==='id'){
      const entry = ids[idx];
      correct = matchAnswer(val, entry.key);
      pts = correct ? 1 : 0;
    }
    state[type+'-'+(idx+1)] = {checked:true, correct, points:pts};
    feedEl.textContent = correct ? 'Correct' : 'Incorrect';
    feedEl.className = 'feedback ' + (correct ? 'ok' : 'bad');
    inputEl.style.borderColor = correct ? 'rgba(0,140,80,0.35)' : 'rgba(200,50,50,0.2)';
    updateScore();
  }

  function updateScore(){
    let sum=0;
    for(const k in state){
      if(state[k].points) sum += state[k].points;
    }
    scoreEl.textContent = sum;
  }

  // Populate question lists
  mcqs.forEach((m, i)=>{
    const {wrapper, input, feed} = createInputRow(i, `${m.q} (a) ${m.opts.a}  (b) ${m.opts.b}  (c) ${m.opts.c}  (d) ${m.opts.d}`, 'mcq');
    mcqList.appendChild(wrapper);
  });
  tfs.forEach((t, i)=>{
    const {wrapper, input, feed} = createInputRow(i, `${t.q}`, 'tf');
    tfList.appendChild(wrapper);
  });
  ids.forEach((it, i)=>{
    const {wrapper, input, feed} = createInputRow(i, `${it.q}`, 'id');
    idList.appendChild(wrapper);
  });
  essays.forEach((e, i)=>{
    const wrapper = document.createElement('div'); wrapper.className='q';
    const left = document.createElement('div'); left.innerHTML = `<label>${e.q}</label><small class="muted">(Essay answer — not auto-graded)</small>`;
    const right = document.createElement('div');
    const ta = document.createElement('textarea');
    ta.placeholder = e.placeholder;
    ta.style.width = '100%'; ta.style.minHeight='80px'; ta.style.padding='10px'; ta.style.borderRadius='8px'; ta.style.border='1px solid #d6dbe6';
    right.appendChild(ta);
    wrapper.appendChild(left); wrapper.appendChild(right);
    essayList.appendChild(wrapper);
  });

  // Controls
  document.getElementById('checkAll').addEventListener('click', ()=>{
    document.querySelectorAll('input[type="text"]').forEach(ipt=>{
      const qid = ipt.dataset.qid;
      const type = ipt.dataset.qtype;
      const feed = document.querySelector('.feedback[data-qid="'+qid+'"]');
      doCheck(parseInt(qid,10), ipt.value, type, ipt, feed);
    });
  });

  document.getElementById('resetAll').addEventListener('click', ()=>{
    if(!confirm('Reset all answers and scores?')) return;
    document.querySelectorAll('input[type="text"]').forEach(ipt=>{
      ipt.value=''; ipt.style.borderColor=''; 
      const feed = document.querySelector('.feedback[data-qid="'+ipt.dataset.qid+'"]');
      if(feed){ feed.textContent=''; feed.className='feedback muted'; }
    });
    document.querySelectorAll('textarea').forEach(t=>t.value='');
    for(const k in state) delete state[k];
    updateScore();
  });

  document.getElementById('showAnswers').addEventListener('click', ()=>{
    if(!confirm('Show correct answers? This will fill each input with a correct value.')) return;
    mcqs.forEach((m,i)=>{
      let val = '';
      for(const k of m.key){
        if(k.length===1 && ['a','b','c','d'].includes(k)) { val = k; break; }
      }
      if(!val) val = m.key[0];
      const ipt = document.querySelector('input[data-qtype="mcq"][data-qid="'+i+'"]');
      if(ipt){ ipt.value = val; const feed = document.querySelector('.feedback[data-qid="'+i+'"]'); doCheck(i, ipt.value, 'mcq', ipt, feed); }
    });
    tfs.forEach((t,i)=>{
      const ipt = document.querySelector('input[data-qtype="tf"][data-qid="'+i+'"]');
      if(ipt){ ipt.value = t.key ? 'T' : 'F'; const feed = document.querySelector('.feedback[data-qid="'+i+'"]'); doCheck(i, ipt.value, 'tf', ipt, feed); }
    });
    ids.forEach((it,i)=>{
      const ipt = document.querySelector('input[data-qtype="id"][data-qid="'+i+'"]');
      if(ipt){ ipt.value = it.key[0]; const feed = document.querySelector('.feedback[data-qid="'+i+'"]'); doCheck(i, ipt.value, 'id', ipt, feed); }
    });
    updateScore();
  });

  </script>
</body>
</html>

## Local testing
Open a terminal inside the folder and run:

### Python 3
