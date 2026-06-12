<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🏐 チーム分け Pro Max</title>
  <style>
    body { font-family: sans-serif; background-color: #f0f8ff; color: #333; padding: 10px; }
    h1, h2, h3 { text-align: center; color: #0056b3; }
    .card { background: white; padding: 15px; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); margin-bottom: 20px; }
    input[type="text"], input[type="number"] { padding: 8px; border: 1px solid #ccc; border-radius: 5px; width: calc(100% - 20px); margin-bottom: 10px; }
    .flex { display: flex; gap: 10px; align-items: center; margin-bottom: 10px; }
    .flex input[type="text"] { flex: 2; margin-bottom: 0; }
    .flex input[type="number"] { flex: 1; margin-bottom: 0; }
    button { background: #0056b3; color: white; border: none; padding: 10px 15px; border-radius: 5px; font-weight: bold; width: 100%; font-size: 16px; margin-top: 10px; }
    button.remove { background: #dc3545; width: auto; }
    .member-item { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #eee; padding: 5px 0; }
    .team-box { background: #e9ecef; padding: 10px; border-radius: 8px; margin-bottom: 10px; }
    .team-title { font-weight: bold; font-size: 1.2em; border-bottom: 2px solid #ccc; padding-bottom: 5px; margin-bottom: 10px; }
    #teamA .team-title { color: #0056b3; border-color: #0056b3; }
    #teamB .team-title { color: #c82333; border-color: #c82333; }
  </style>
</head>
<body>

  <h1>🏐 チーム分け Pro Max</h1>

  <div class="card">
    <h3>1. メンバー追加（データは自動保存されます）</h3>
    <div class="flex">
      <input type="text" id="newName" placeholder="名前">
      <input type="number" id="newPower" placeholder="実力(1-5)" min="1" max="5" value="3">
      <button onclick="addMember()" style="width: auto; margin-top: 0;">追加</button>
    </div>
    <div id="memberList"></div>
  </div>

  <div class="card">
    <h3>2. ペア条件（名前を正確に入力）</h3>
    <p style="font-size: 0.8em; color: #666;">※必須ペア・禁止ペアをカンマ(,)区切りで入力。例: 田中,佐藤</p>
    <input type="text" id="mustPairs" placeholder="必須ペア (例: 田中,佐藤 / 鈴木,高橋)">
    <input type="text" id="cantPairs" placeholder="禁止ペア (例: 伊藤,渡辺)">
  </div>

  <button onclick="generateTeams()" style="background: #28a745; padding: 15px; font-size: 1.2em;">チーム分けを実行！</button>

  <div class="card" style="margin-top: 20px;">
    <h2>結果発表</h2>
    <div id="teamA" class="team-box">
      <div class="team-title">🔵 Aチーム</div>
      <div id="resultA">ここに結果が出ます</div>
    </div>
    <div id="teamB" class="team-box">
      <div class="team-title">🔴 Bチーム</div>
      <div id="resultB">ここに結果が出ます</div>
    </div>
  </div>

  <script>
    let members = JSON.parse(localStorage.getItem('volleyMembers')) || [];

    function saveData() {
      localStorage.setItem('volleyMembers', JSON.stringify(members));
      renderMembers();
    }

    function addMember() {
      const name = document.getElementById('newName').value.trim();
      const power = parseInt(document.getElementById('newPower').value) || 3;
      if (!name) return alert('名前を入力してください');
      
      members.push({ id: Date.now(), name, power, attend: true, history: [] });
      document.getElementById('newName').value = '';
      saveData();
    }

    function removeMember(id) {
      members = members.filter(m => m.id !== id);
      saveData();
    }

    function toggleAttend(id) {
      const member = members.find(m => m.id === id);
      if (member) {
        member.attend = !member.attend;
        saveData();
      }
    }

    function renderMembers() {
      const list = document.getElementById('memberList');
      list.innerHTML = '';
      members.forEach(m => {
        const div = document.createElement('div');
        div.className = 'member-item';
        div.innerHTML = `
          <label style="flex: 1; cursor: pointer;">
            <input type="checkbox" ${m.attend ? 'checked' : ''} onchange="toggleAttend(${m.id})">
            ${m.name} <span style="color:#888; font-size:0.8em;">(実力:${m.power})</span>
          </label>
          <button class="remove" onclick="removeMember(${m.id})">削除</button>
        `;
        list.appendChild(div);
      });
      // ペア条件も保存から復元
      document.getElementById('mustPairs').value = localStorage.getItem('volleyMust') || '';
      document.getElementById('cantPairs').value = localStorage.getItem('volleyCant') || '';
    }

    function parsePairs(inputStr) {
      if(!inputStr) return [];
      return inputStr.split('/').map(p => p.split(',').map(n => n.trim())).filter(p => p.length === 2);
    }

    function generateTeams() {
      // 条件の保存
      localStorage.setItem('volleyMust', document.getElementById('mustPairs').value);
      localStorage.setItem('volleyCant', document.getElementById('cantPairs').value);

      const activeMembers = members.filter(m => m.attend);
      if (activeMembers.length < 2) return alert('出席者が2名以上必要です！');

      const mustPairs = parsePairs(document.getElementById('mustPairs').value);
      const cantPairs = parsePairs(document.getElementById('cantPairs').value);

      let bestTeamA = [], bestTeamB = [];
      let minPenalty = Infinity;
      let bestDiff = Infinity;
      let success = false;

      // 5000回のシミュレーションで最適なチームを探す
      for (let attempt = 0; attempt < 5000; attempt++) {
        let teamA = [], teamB = [];
        let scoreA = 0, scoreB = 0;
        
        let shuffled = [...activeMembers].sort(() => Math.random() - 0.5);
        
        shuffled.forEach(p => {
          if (teamA.length <= teamB.length) {
            teamA.push(p);
            scoreA += p.power;
          } else {
            teamB.push(p);
            scoreB += p.power;
          }
        });

        const namesA = teamA.map(p => p.name);
        const namesB = teamB.map(p => p.name);

        // ペア条件チェック
        let ok = true;
        for (let [p1, p2] of mustPairs) {
          if ((namesA.includes(p1) && !namesA.includes(p2)) || (namesB.includes(p1) && !namesB.includes(p2))) { ok = false; break; }
        }
        if (!ok) continue;

        for (let [p1, p2] of cantPairs) {
          if ((namesA.includes(p1) && namesA.includes(p2)) || (namesB.includes(p1) && namesB.includes(p2))) { ok = false; break; }
        }
        if (!ok) continue;

        let diff = Math.abs(scoreA - scoreB);
        if (diff > 2 && attempt < 4500) continue; // 実力差の許容

        // 過去履歴のマンネリ度チェック
        let penalty = 0;
        const calcPenalty = (team) => {
          for (let x = 0; x < team.length; x++) {
            for (let y = x + 1; y < team.length; y++) {
              for (let h = 0; h < 5; h++) {
                if (team[x].history[h] && team[x].history[h] === team[y].history[h]) {
                  penalty += (5 - h) * 10;
                }
              }
            }
          }
        };
        calcPenalty(teamA);
        calcPenalty(teamB);

        if (penalty < minPenalty || (penalty === minPenalty && diff < bestDiff)) {
          minPenalty = penalty;
          bestDiff = diff;
          bestTeamA = teamA;
          bestTeamB = teamB;
          success = true;
        }

        if (minPenalty === 0 && bestDiff <= 1) break;
      }

      if (success) {
        document.getElementById('resultA').innerHTML = bestTeamA.map(p => p.name).join('、');
        document.getElementById('resultB').innerHTML = bestTeamB.map(p => p.name).join('、');

        // 履歴の更新と保存
        const finalNamesA = bestTeamA.map(p => p.name);
        members.forEach(m => {
          if(m.attend) {
            const currentTeam = finalNamesA.includes(m.name) ? 'A' : 'B';
            m.history.unshift(currentTeam); // 先頭に新しい結果を追加
            if (m.history.length > 5) m.history.pop(); // 5回分を超えたら古いものを削除
          }
        });
        saveData();
      } else {
        alert("条件が厳しすぎてチームを組めませんでした。条件を減らしてください。");
      }
    }

    // 初回読み込み
    renderMembers();
  </script>
</body>
</html>
