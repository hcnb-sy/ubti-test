<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<title>斯凤小学</title>
<style>
*{box-sizing:border-box}
body{font-family:'Segoe UI',Roboto,sans-serif;background:#f8f5f0;text-align:center;padding:20px;margin:0;color:#2d2d2d}
.container{max-width:1100px;margin:0 auto;background:#fffdf9;border-radius:32px;box-shadow:0 12px 30px rgba(0,0,0,.1);padding:25px 20px 35px;border:1px solid #f0e2d0}
h1{font-size:26px;margin:5px 0 15px;letter-spacing:2px;color:#b45f3b}
.rules-box{background:#fdf6ee;border-radius:24px;padding:16px 22px;margin:16px 0 22px;text-align:left;font-size:14.5px;line-height:1.9;color:#4a3729;border:1.5px dashed #d9c6b0}
.rules-box b{color:#b45f3b}
.password-area{display:flex;flex-wrap:wrap;justify-content:center;gap:12px;margin:20px 0 25px}
input,button,select{font-size:16px;padding:10px 20px;border-radius:60px;border:1.5px solid #d9c6b0;font-family:inherit}
input{width:260px;background:#fff;text-align:center;outline:none}
select{padding:8px 16px;background:#fff;cursor:pointer}
button{background:#e7d9cb;border:none;color:#3e2e22;font-weight:600;cursor:pointer;box-shadow:0 3px 0 #bbaa99;padding:10px 22px}
button:active{box-shadow:0 1px 0 #bbaa99;transform:translateY(2px)}
button:disabled{opacity:.6;transform:translateY(2px);pointer-events:none}
.grade-grid{display:flex;flex-wrap:wrap;justify-content:center;gap:18px;margin:25px 0 10px}
.grade-card{background:#fefaf5;border-radius:28px;padding:18px 15px 15px;box-shadow:0 5px 0 #e2d2c0;border:1px solid #eadccc;flex:1 1 280px;max-width:320px;text-align:left;display:flex;flex-direction:column}
.grade-title{font-size:20px;font-weight:700;color:#8b5e3c;margin-bottom:8px;display:flex;justify-content:space-between;align-items:baseline;border-bottom:2px dashed #eddccb;padding-bottom:5px}
.leader-name{font-size:15px;font-weight:400;color:#6b4f38}
.stat-row{font-size:15px;margin:6px 0;display:flex;flex-wrap:wrap;gap:8px 12px;align-items:center}
.stat-item{background:#f3ebe2;padding:3px 12px;border-radius:40px;white-space:nowrap}
.count-badge{background:#d9c6b0;color:#2e1e12;font-weight:700;padding:2px 12px;border-radius:40px;font-size:16px;margin-left:6px}
.btn-small{padding:6px 16px;font-size:14px;border-radius:40px;background:#f0e3d6;box-shadow:0 2px 0 #bba48b;border:1px solid #dacbbc;font-weight:500;margin:4px 4px 0 0;cursor:pointer}
.btn-checkin{background:#c4a484;color:#fff9f0;box-shadow:0 3px 0 #8f6f55;border:none;font-weight:600;padding:7px 14px}
.btn-checkin:disabled{background:#b9a38e;box-shadow:0 1px 0 #7e6852;opacity:.8}
.today-fight{background:#f2e3d5;border-radius:40px;padding:12px 18px;margin:20px 0 10px;font-size:17px;display:flex;flex-wrap:wrap;justify-content:center;gap:20px;align-items:center}
.today-fight span{background:#fff3e8;padding:5px 18px;border-radius:30px}
.footnote{font-size:13px;color:#927a66;margin-top:20px;border-top:1px dashed #e4d3c2;padding-top:15px}
.content-message{font-size:20px;color:#b13e3e;margin:15px 0 5px;font-weight:500;min-height:30px}
.admin-panel{background:#f3e7dc;border-radius:28px;padding:18px 15px;margin:20px 0 10px;border:2px dashed #c4a484}
.admin-panel h2{margin:0 0 12px;font-size:22px;color:#8b5e3c}
.admin-panel h3{margin:18px 0 8px;font-size:18px;color:#7d5f47}
.admin-buttons{display:flex;flex-wrap:wrap;justify-content:center;gap:10px 14px}
.admin-btn{background:#dac5b0;box-shadow:0 3px 0 #a88b72;font-weight:600;font-size:14px;padding:8px 16px;border:none;border-radius:40px;cursor:pointer;color:#2f1f13;white-space:nowrap}
.admin-btn.people{background:#b8d9b0;box-shadow:0 3px 0 #7ea874}
.admin-btn.rep{background:#f0d9a8;box-shadow:0 3px 0 #c4a668}
.admin-btn.money{background:#b8cfe0;box-shadow:0 3px 0 #7a9bb5}
.admin-btn.negative{background:#e0b8b8;box-shadow:0 3px 0 #b57a7a}
.admin-row{display:flex;flex-wrap:wrap;justify-content:center;align-items:center;gap:10px 18px;margin:8px 0;font-size:15px}
.admin-row label{font-weight:600;color:#6b4f38}
.admin-row select,.admin-row input{padding:6px 14px;border-radius:40px;border:1.5px solid #d9c6b0}
.admin-row input{width:160px;text-align:left}
.confirm-btn{background:#c4a484;color:#fff9f0;box-shadow:0 3px 0 #8f6f55;border:none;padding:8px 24px;font-weight:600}
.shop-panel{background:#fef7e9;border-radius:28px;padding:18px 15px;margin:20px 0 10px;border:2px solid #e6c8a8;box-shadow:0 6px 0 #e0cbb8}
.shop-panel h2{margin:0 0 12px;font-size:22px;color:#b45f3b;display:flex;align-items:center;justify-content:center;gap:10px}
.shop-item{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;background:#fffaf2;border-radius:40px;padding:10px 20px;margin:10px 0;border:1px solid #f0ddcc}
.shop-info{display:flex;gap:20px;font-size:17px;align-items:center}
.shop-info .price{color:#b45f3b;font-weight:700}
.inventory-badge{background:#e7d9cb;padding:4px 14px;border-radius:30px;font-weight:600;color:#4a3729}
.btn-shop{background:#c4a484;color:#fff;box-shadow:0 3px 0 #8f6f55;border:none;padding:8px 20px;border-radius:40px;font-weight:600;cursor:pointer}
.btn-shop:disabled{opacity:.5;pointer-events:none}
.war-selector{display:flex;flex-wrap:wrap;justify-content:center;align-items:center;gap:15px;margin-top:10px;padding-top:12px;border-top:1px dashed #dac5b0}
.war-selector select{min-width:130px}
.btn-war{background:#b8cfe0;box-shadow:0 3px 0 #7a9bb5;color:#2f1f13;padding:8px 26px;border-radius:40px;font-weight:700}
.btn-war:disabled{opacity:.5;pointer-events:none}
.roster-panel{margin-top:10px;padding-top:10px;border-top:1px dashed #e0d0c0;text-align:left}
.roster-row{display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin:6px 0;font-size:14px}
.roster-row label{font-weight:600;color:#6b4f38;width:65px;flex-shrink:0}
.roster-row input{width:140px;padding:5px 12px;font-size:14px;border-radius:30px}
.roster-row button{padding:4px 14px;font-size:13px;border-radius:30px;background:#dac5b0;box-shadow:0 2px 0 #a88b72;border:none;font-weight:600}
.minion-tag{display:inline-flex;align-items:center;gap:4px;background:#f0e3d6;padding:2px 10px;border-radius:30px;font-size:13px;margin:2px 4px 2px 0}
.minion-tag .remove-minion{cursor:pointer;color:#b13e3e;font-weight:700;padding:0 2px}
.war-log{background:#fff8f0;border-radius:24px;padding:15px 20px;margin:20px 0 10px;border:1.5px solid #e6c8a8;text-align:left}
.war-log h3{margin:0 0 10px;font-size:18px;color:#8b5e3c;display:flex;align-items:center;gap:8px}
.war-log-list{list-style:none;padding:0;margin:0}
.war-log-list li{padding:8px 12px;background:#fef7ee;border-radius:16px;margin-bottom:6px;font-size:14.5px;display:flex;flex-wrap:wrap;gap:8px;align-items:center;border:1px solid #f0ddcc}
.war-log-list li .war-time{color:#927a66;font-size:12.5px;margin-left:auto;white-space:nowrap}
.war-log-empty{color:#927a66;font-size:14px;text-align:center;padding:12px}
.admin-war-edit{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-top:8px;padding-top:8px;border-top:1px dashed #e0d0c0}
.admin-war-edit select{min-width:100px}
.winner-tag{font-weight:700;padding:2px 10px;border-radius:30px;font-size:12px}
.winner-attacker{background:#d4edda;color:#155724}
.winner-defender{background:#f8d7da;color:#721c24}
.winner-none{background:#e2e3e5;color:#383d41}
</style>
</head>
<body>
<div class="container">
  <h1>🏫 斯凤小学</h1>

  <div class="rules-box">
    <b>📜 斯凤小学 · 生存规则</b><br>
    1. 在这里面你可以做任务给自己的年级增涨人数。<br>
    2. 老母每天都会给你2元，可以买辣条、棒棒糖、纹身贴、大辣片。<br>
    3. 每天都会随机抽选两个年级争斗，还想打只能买大辣片（年级人数多的一方胜率更大，全由代码决定）。<br>
    4. 每天随机抽取两人上厕所（由代码决定），被人偷拍会掉声望。<br>
    5. 只有六个年级龙头，被站满了只能去某个年级当小弟。<br>
    6. 小弟1点声望可带5人（可以分两次打，增加胜率）。<br>
    7. 小弟声望过12可以发动叛变，获胜可当本年级龙头。<br>
    8. 打斗胜利方可向失败方提条件（不能太过份）。<br>
    9. 打斗只能叫一个人帮一个人帮你（小弟无限制）。<br>
    10.(最重要)你要对你的年级进行 购买物品 宣战 签到 都必须先到输入框输入你的年级密码点进入才可以进行这些操作。
  </div>

  <div class="password-area">
    <input id="pwd" type="text" placeholder="请输入密码" autocomplete="off">
    <button onclick="check()">进入</button>
  </div>
  <div id="content" class="content-message"></div>

  <div id="adminPanel" class="admin-panel" style="display:none">
    <h2>🔧 管理员操作</h2>
    <div class="admin-buttons" id="adminButtons"></div>
    <h3>👑 设置龙头与小弟</h3>
    <div class="admin-row" style="flex-direction:column;align-items:stretch;gap:6px">
      <div class="admin-row" style="justify-content:center">
        <label>选择年级：</label>
        <select id="rosterGradeSelect" onchange="loadRoster()">
          <option value="0">1年级</option><option value="1">2年级</option><option value="2">3年级</option>
          <option value="3">4年级</option><option value="4">5年级</option><option value="5">6年级</option>
        </select>
      </div>
      <div id="rosterEditor" class="roster-panel" style="background:#fefaf5;border-radius:20px;padding:10px 15px;margin-top:6px"></div>
    </div>
    <h3>⚔️ 设置每日打斗</h3>
    <div class="admin-row">
      <label>攻方：</label><select id="attackGrade"></select>
      <label>守方：</label><select id="defendGrade"></select>
      <label>胜利方：</label><select id="winnerGrade"></select>
      <label>战斗地点：</label><select id="battleLocation"><option value="无">无</option><option value="厕所">厕所</option><option value="校门口">校门口</option></select>
    </div>
    <h3>🚽 设置尿急</h3>
    <div class="admin-row"><label>尿急年级：</label><select id="peeGrade"></select></div>
    <div class="admin-row" style="margin-top:12px">
      <button class="confirm-btn" onclick="applyFight()">✅ 应用打斗与尿急设置</button>
    </div>
    <h3>📜 管理宣战记录胜负</h3>
    <div class="admin-row" style="flex-direction:column;align-items:stretch;gap:6px">
      <div id="adminWarLogEditor" class="roster-panel" style="background:#fefaf5;border-radius:20px;padding:10px 15px"></div>
    </div>
  </div>

  <div id="shopPanel" class="shop-panel" style="display:none">
    <h2>🏪 小卖铺 · <span id="shopGradeName">年级</span></h2>
    <div class="shop-item">
      <div class="shop-info"><span>🌶️ 大辣片</span><span class="price">💰 2元</span><span class="inventory-badge" id="inventorySpicy">库存：0</span></div>
      <button id="buySpicyBtn" class="btn-shop" onclick="buyItem('spicy')">购买</button>
    </div>
    <div class="shop-item">
      <div class="shop-info"><span>🍭 棒棒糖</span><span class="price">💰 1元</span><span class="inventory-badge" id="inventoryCandy">库存：0</span></div>
      <button id="buyCandyBtn" class="btn-shop" onclick="buyItem('candy')">购买</button>
    </div>
    <div class="shop-item">
      <div class="shop-info"><span>🩹 纹身贴</span><span class="price">💰 1元</span><span class="inventory-badge" id="inventoryTattoo">库存：0</span></div>
      <button id="buyTattooBtn" class="btn-shop" onclick="buyItem('tattoo')">购买</button>
    </div>
    <div class="war-selector">
      <label style="font-weight:600;color:#6b4f38">⚔️ 使用大辣片宣战：</label>
      <select id="targetGradeSelect"><option value="">-- 选择目标年级 --</option></select>
      <button id="declareWarBtn" class="btn-war" onclick="declareWar()">宣战</button>
    </div>
    <div style="font-size:13px;color:#927a66;margin-top:8px">⚠️ 宣战后：自己为攻方，目标为守方（不可对自己宣战）</div>
  </div>

  <div class="grade-grid" id="gradeGrid"></div>

  <div class="today-fight" id="todayFightDisplay">
    <span id="attackDisplay">⚔️ 攻：无</span>
    <span id="defendDisplay">🛡️ 守：无</span>
    <span id="winnerDisplay">🏆 胜利：无</span>
    <span id="peeDisplay">🚽 尿急：无</span>
    <span id="locationDisplay">📍 地点：无</span>
  </div>

  <div class="war-log" id="warLogPanel">
    <h3>📜 宣战记录（最近7条）</h3>
    <ul class="war-log-list" id="warLogList"><li class="war-log-empty">暂无宣战记录</li></ul>
  </div>

  <div class="footnote">
    👑 管理员 —— 可增减属性、设置龙头小弟、每日打斗、尿急、战斗地点，并管理宣战记录胜负。<br>
    🏪 登录年级密码后出现小卖铺，可购买辣片、棒棒糖、纹身贴、大辣片，并用大辣片对任意年级宣战。
  </div>
</div>

<script>
var grades=[
  {name:'1年级',leader:'陈#瀚cjh',count:0,reputation:0,money:0,minions:[],nextCheckin:0,spicyCount:0,candyCount:0,tattooCount:0},
  {name:'2年级',leader:'王#杰wyj',count:0,reputation:0,money:0,minions:[],nextCheckin:0,spicyCount:0,candyCount:0,tattooCount:0},
  {name:'3年级',leader:'肖#骑xsq',count:0,reputation:0,money:0,minions:[],nextCheckin:0,spicyCount:0,candyCount:0,tattooCount:0},
  {name:'4年级',leader:'冉#豪rjh',count:0,reputation:0,money:0,minions:[],nextCheckin:0,spicyCount:0,candyCount:0,tattooCount:0},
  {name:'5年级',leader:'张#语zay',count:0,reputation:0,money:0,minions:[],nextCheckin:0,spicyCount:0,candyCount:0,tattooCount:0},
  {name:'6年级',leader:'李#庆lgq',count:0,reputation:0,money:0,minions:['吴#诚wrc'],nextCheckin:0,spicyCount:0,candyCount:0,tattooCount:0}
];
var pwdMap={'2324':0,'3334':1,'4344':2,'5354':3,'6364':4,'7374':5};
var ADMIN_PWD='管理19880517';
var currentIdx=null,isAdmin=false;
var fight={attack:'无',defend:'无',winner:'无',pee:'无',location:'无'};
var logs=[],MAX_LOG=7;

function $(id){return document.getElementById(id)}

function addLog(a,d){
  logs.unshift({a:a,d:d,t:new Date(),winner:''});
  if(logs.length>MAX_LOG)logs.length=MAX_LOG;
  renderLogs();
  if(isAdmin) renderAdminWarEditor();
}
function renderLogs(){
  var l=$('warLogList');if(!l)return;
  if(!logs.length){l.innerHTML='<li class="war-log-empty">暂无宣战记录</li>';return;}
  l.innerHTML=logs.map(function(w,i){
    var t=w.t,pad=function(n){return n<10?'0'+n:''+n};
    var ts=(t.getMonth()+1)+'/'+t.getDate()+' '+pad(t.getHours())+':'+pad(t.getMinutes())+':'+pad(t.getSeconds());
    var wtag='';
    if(w.winner==='attacker') wtag='<span class="winner-tag winner-attacker">攻方胜</span>';
    else if(w.winner==='defender') wtag='<span class="winner-tag winner-defender">守方胜</span>';
    else wtag='<span class="winner-tag winner-none">未定</span>';
    return '<li>⚔️ <b>'+w.a+'</b> → <b>'+w.d+'</b> '+wtag+'<span class="war-time">'+ts+'</span></li>';
  }).join('');
}
function renderAdminWarEditor(){
  var ed=$('adminWarLogEditor');if(!ed)return;
  if(!logs.length){ed.innerHTML='<div style="color:#927a66;font-size:14px;text-align:center;padding:8px">暂无宣战记录</div>';return;}
  var html='';
  logs.forEach(function(w,i){
    var opts='<option value="">未定</option><option value="attacker"'+(w.winner==='attacker'?' selected':'')+'>攻方胜</option><option value="defender"'+(w.winner==='defender'?' selected':'')+'>守方胜</option>';
    html+='<div class="admin-war-edit" style="margin-bottom:8px">'+
      '<span style="font-size:14px"><b>'+w.a+'</b> → <b>'+w.d+'</b></span>'+
      '<select id="winSel-'+i+'" onchange="setWinner('+i+')">'+opts+'</select>'+
      '</div>';
  });
  ed.innerHTML=html;
}
function setWinner(i){
  var sel=$('winSel-'+i);if(!sel||!logs[i])return;
  logs[i].winner=sel.value;
  renderLogs();
  alert('✅ 已设置第'+(i+1)+'条宣战记录胜负');
}

function fillSelects(){
  ['attackGrade','defendGrade','winnerGrade','peeGrade'].forEach(function(id){
    var s=$(id);if(!s)return;
    s.innerHTML='<option value="无">无</option>';
    grades.forEach(function(g){
      var o=document.createElement('option');o.value=g.name;o.textContent=g.name;s.appendChild(o);
    });
  });
}

function statHtml(idx){
  var g=grades[idx];
  return '<span class="stat-item">👥 人数 <span class="count-badge" id="count-'+idx+'">'+g.count+'</span></span>'+
    '<span class="stat-item">⭐ 声望 '+g.reputation+'</span>'+
    '<span class="stat-item">💰 钱 '+g.money+'</span>'+
    '<span class="stat-item">🌶️ 辣片 '+(g.spicyCount||0)+'</span>'+
    '<span class="stat-item">🍭 糖 '+(g.candyCount||0)+'</span>'+
    '<span class="stat-item">🩹 贴 '+(g.tattooCount||0)+'</span>'+
    '<span class="stat-item">🧑‍🤝‍🧑 小弟 '+(g.minions.length?g.minions.join(','):'无')+'</span>';
}

function renderAllGrades(){
  var grid=$('gradeGrid');grid.innerHTML='';
  grades.forEach(function(g,idx){
    var card=document.createElement('div');
    card.className='grade-card';
    card.innerHTML='<div class="grade-title"><span>'+g.name+'</span><span class="leader-name">龙头：'+g.leader+'</span></div>'+
      '<div class="stat-row">'+statHtml(idx)+'</div>';
    var btnRow=document.createElement('div');
    btnRow.style.cssText='display:flex;flex-wrap:wrap;align-items:center;margin-top:8px;gap:8px';
    var add=document.createElement('button');
    add.className='btn-small';add.textContent='➕ 增加1人';
    add.onclick=function(){grades[idx].count+=1;$('count-'+idx).textContent=grades[idx].count;};
    var ck=document.createElement('button');
    ck.className='btn-small btn-checkin';ck.id='checkin-'+idx;
    updCk(ck,idx);
    ck.onclick=function(){
      if(currentIdx!==idx){alert('❌ 请先登录对应年级。');return;}
      if(grades[idx].nextCheckin>Date.now()){alert('⏳ 冷却中。');return;}
      grades[idx].count+=1500;grades[idx].nextCheckin=Date.now()+86400000;
      $('count-'+idx).textContent=grades[idx].count;updCk(ck,idx);
      alert('✅ 签到成功 +1500人。');
    };
    btnRow.appendChild(add);btnRow.appendChild(ck);
    card.appendChild(btnRow);grid.appendChild(card);
  });
}

function updCk(btn,idx){
  if(grades[idx].nextCheckin>Date.now()){btn.disabled=true;btn.textContent='⏳ 冷却中';}
  else{btn.disabled=false;btn.textContent='📅 签到 +1500人';}
}
function refreshCk(){grades.forEach(function(_,i){var b=$('checkin-'+i);if(b)updCk(b,i);});}

function buildAdminBtns(){
  var c=$('adminButtons');c.innerHTML='';
  var cfgs=[
    ['+100人','count',100,'people'],['+1声望','reputation',1,'rep'],
    ['+10声望','reputation',10,'rep'],['+2钱','money',2,'money'],
    ['-100人','count',-100,'negative'],['-1声望','reputation',-1,'negative'],
    ['-10声望','reputation',-10,'negative'],['-2钱','money',-2,'negative']
  ];
  grades.forEach(function(g,idx){
    var lbl=document.createElement('span');
    lbl.style.cssText='font-size:13px;color:#7d5f47;font-weight:600;margin:0 4px 0 10px';
    lbl.textContent=g.name+':';c.appendChild(lbl);
    cfgs.forEach(function(cf){
      var b=document.createElement('button');
      b.className='admin-btn '+cf[3];b.textContent=cf[0];
      b.onclick=function(){
        if(cf[1]==='count')grades[idx].count=Math.max(0,grades[idx].count+cf[2]);
        else if(cf[1]==='reputation')grades[idx].reputation=Math.max(0,grades[idx].reputation+cf[2]);
        else grades[idx].money=Math.max(0,grades[idx].money+cf[2]);
        refreshCard(idx);
      };
      c.appendChild(b);
    });
  });
}

function refreshCard(idx){
  var cards=document.querySelectorAll('#gradeGrid .grade-card');
  if(!cards[idx])return;
  cards[idx].querySelector('.stat-row').innerHTML=statHtml(idx);
  cards[idx].querySelector('.leader-name').textContent='龙头：'+grades[idx].leader;
  var b=$('checkin-'+idx);if(b)updCk(b,idx);
  if(currentIdx===idx&&!isAdmin&&$('shopPanel').style.display==='block')updateShop(idx);
}

function loadRoster(){
  var gi=parseInt($('rosterGradeSelect').value),g=grades[gi],ed=$('rosterEditor');
  if(!ed)return;
  var mh=g.minions.length?g.minions.map(function(m,i){
    return '<span class="minion-tag">'+m+'<span class="remove-minion" onclick="removeMinion('+gi+','+i+')">✕</span></span>';
  }).join(''):'<span style="color:#927a66">无</span>';
  ed.innerHTML='<div class="roster-row"><label>龙头：</label><input type="text" id="rLeader" value="'+g.leader+'"><button onclick="saveLeader('+gi+')">保存</button></div>'+
    '<div class="roster-row" style="margin-top:6px"><label>小弟：</label><input type="text" id="rMinion" placeholder="输入名字" style="width:140px"><button onclick="addMinion('+gi+')">+ 添加</button></div>'+
    '<div class="roster-row" style="margin-top:4px;flex-wrap:wrap"><label style="width:auto">当前小弟：</label><span>'+mh+'</span></div>';
}
function saveLeader(gi){
  var v=$('rLeader').value.trim();if(!v){alert('不能为空');return;}
  grades[gi].leader=v;refreshCard(gi);loadRoster();alert('✅ 已更新龙头');
}
function addMinion(gi){
  var v=$('rMinion').value.trim();if(!v){alert('不能为空');return;}
  if(grades[gi].minions.indexOf(v)>-1){alert('已存在');return;}
  grades[gi].minions.push(v);refreshCard(gi);loadRoster();alert('✅ 已添加小弟');
}
function removeMinion(gi,mi){
  var g=grades[gi];if(mi<0||mi>=g.minions.length)return;
  var r=g.minions[mi];g.minions.splice(mi,1);refreshCard(gi);loadRoster();alert('✅ 已移除 '+r);
}
function initRoster(){$('rosterGradeSelect').value='0';loadRoster();}

function applyFight(){
  fight.attack=$('attackGrade').value;fight.defend=$('defendGrade').value;
  fight.winner=$('winnerGrade').value;fight.pee=$('peeGrade').value;
  fight.location=$('battleLocation').value;renderFight();
  alert('✅ 已更新打斗与尿急');
}
function renderFight(){
  $('attackDisplay').innerHTML='⚔️ 攻：'+fight.attack;
  $('defendDisplay').innerHTML='🛡️ 守：'+fight.defend;
  $('winnerDisplay').innerHTML='🏆 胜利：'+fight.winner;
  $('peeDisplay').innerHTML='🚽 尿急：'+fight.pee;
  $('locationDisplay').innerHTML='📍 地点：'+fight.location;
}

function check(){
  var pwd=$('pwd').value.trim(),cd=$('content');
  $('adminPanel').style.display='none';
  $('shopPanel').style.display='none';
  isAdmin=false;

  if(pwd===ADMIN_PWD){
    currentIdx=null;isAdmin=true;
    cd.innerText='👑 管理员已登录';
    $('adminPanel').style.display='block';
    buildAdminBtns();refreshCk();initRoster();fillSelects();
    $('attackGrade').value=fight.attack;$('defendGrade').value=fight.defend;
    $('winnerGrade').value=fight.winner;$('peeGrade').value=fight.pee;
    $('battleLocation').value=fight.location;
    renderAdminWarEditor();
    return;
  }
  if(pwdMap.hasOwnProperty(pwd)){
    var gi=pwdMap[pwd];currentIdx=gi;
    var g=grades[gi];
    cd.innerText='✅ 已登录 '+g.name+'（龙头：'+g.leader+'）';
    refreshCk();
    $('shopPanel').style.display='block';
    $('shopGradeName').textContent=g.name;
    updateShop(gi);
  }else{
    currentIdx=null;cd.innerText='❌ 密码错误';refreshCk();
  }
}

function updateShop(gi){
  var g=grades[gi];
  $('inventorySpicy').textContent='库存：'+(g.spicyCount||0);
  $('inventoryCandy').textContent='库存：'+(g.candyCount||0);
  $('inventoryTattoo').textContent='库存：'+(g.tattooCount||0);
  $('buySpicyBtn').disabled=g.money<2;
  $('buyCandyBtn').disabled=g.money<1;
  $('buyTattooBtn').disabled=g.money<1;
  var sel=$('targetGradeSelect');
  sel.innerHTML='<option value="">-- 选择目标年级 --</option>';
  grades.forEach(function(gg,i){
    if(i!==gi){var o=document.createElement('option');o.value=i;o.textContent=gg.name;sel.appendChild(o);}
  });
  $('declareWarBtn').disabled=(g.spicyCount||0)<=0;
}

function buyItem(type){
  if(currentIdx===null||isAdmin){alert('请先登录年级');return;}
  var g=grades[currentIdx];
  if(type==='spicy'){
    if(g.money<2){alert('💰 余额不足2元');return;}
    g.money-=2;g.spicyCount=(g.spicyCount||0)+1;alert('✅ 购买大辣片成功');
  }else if(type==='candy'){
    if(g.money<1){alert('💰 余额不足1元');return;}
    g.money-=1;g.candyCount=(g.candyCount||0)+1;alert('✅ 购买棒棒糖成功');
  }else if(type==='tattoo'){
    if(g.money<1){alert('💰 余额不足1元');return;}
    g.money-=1;g.tattooCount=(g.tattooCount||0)+1;alert('✅ 购买纹身贴成功');
  }
  refreshCard(currentIdx);updateShop(currentIdx);
}

function declareWar(){
  if(currentIdx===null&&!isAdmin){alert('请先登录年级或管理员');return;}
  var g=null;
  if(isAdmin){
    // 管理员也可以宣战：默认用第一个年级攻方，目标选择
    g=grades[0];
  }else{
    g=grades[currentIdx];
  }
  if((g.spicyCount||0)<=0){alert('❌ 没有大辣片');return;}
  var t=$('targetGradeSelect').value;
  if(t===''){alert('请选择目标');return;}
  if(parseInt(t)===currentIdx){alert('❌ 不能对自己宣战');return;}
  g.spicyCount-=1;
  if(isAdmin){
    // 管理员宣战，攻方默认1年级，如果管理员在商店面板操作的话
  }else{
    refreshCard(currentIdx);updateShop(currentIdx);
  }
  fight.attack=g.name;fight.defend=grades[parseInt(t)].name;
  renderFight();
  addLog(g.name,grades[parseInt(t)].name);
  alert('⚔️ '+g.name+' 对 '+grades[parseInt(t)].name+' 宣战成功！');
}

// 管理员在商店面板也可以看到宣战控件（通过管理员登录后显示商店？）
// 实际上管理员不显示商店，所以管理员宣战逻辑需要在管理员面板添加一个按钮
// 我们在管理员面板添加一个管理员快速宣战区域
(function(){
  var adminPanel=$('adminPanel');
  if(adminPanel){
    var h3=document.createElement('h3');
    h3.textContent='⚔️ 管理员快速宣战（需大辣片）';
    adminPanel.appendChild(h3);
    var row=document.createElement('div');
    row.className='admin-row';
    row.innerHTML='<label>攻方：</label><select id="adminWarAttacker"></select>'+
      '<label>守方：</label><select id="adminWarDefender"></select>'+
      '<button class="confirm-btn" onclick="adminQuickWar()">宣战</button>';
    adminPanel.appendChild(row);
  }
})();

function fillAdminWarSelects(){
  ['adminWarAttacker','adminWarDefender'].forEach(function(id){
    var s=$(id);if(!s)return;
    s.innerHTML='';
    grades.forEach(function(g){
      var o=document.createElement('option');o.value=g.name;o.textContent=g.name;s.appendChild(o);
    });
  });
}

function adminQuickWar(){
  var a=$('adminWarAttacker').value;
  var d=$('adminWarDefender').value;
  if(a===d){alert('不能对自己宣战');return;}
  var ga=grades.filter(function(g){return g.name===a})[0];
  if(!ga){alert('攻方不存在');return;}
  if((ga.spicyCount||0)<=0){alert('攻方没有大辣片');return;}
  ga.spicyCount-=1;
  fight.attack=a;fight.defend=d;
  renderFight();
  addLog(a,d);
  alert('⚔️ '+a+' 对 '+d+' 宣战成功！');
  refreshCard(grades.indexOf(ga));
  renderAdminWarEditor();
}

// 覆盖 check 函数，确保管理员登录时初始化 admin war selects
var originalCheck=check;
check=function(){
  originalCheck();
  if(isAdmin){
    fillAdminWarSelects();
  }
};

setInterval(refreshCk,1000);
window.onload=function(){
  renderAllGrades();
  renderFight();
  fillSelects();
  renderLogs();
  fillAdminWarSelects();
};
</script>
</body>
</html>
