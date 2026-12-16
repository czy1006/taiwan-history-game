
from IPython.display import HTML, display
import json

# ==========================================
# 1. 台灣歷史題庫：16組
# ==========================================

history_data = [
    {"year":"1624", "event":"荷蘭人進入台灣", "person":"荷蘭東印度公司"},
    {"year":"1661", "event":"鄭成功攻台", "person":"鄭成功"},
    {"year":"1683", "event":"清朝攻台", "person":"施琅"},
    {"year":"1721", "event":"朱一貴事件", "person":"朱一貴"},
    {"year":"1786", "event":"林爽文事件", "person":"林爽文"},
    {"year":"1862", "event":"戴潮春事件", "person":"戴潮春"},
    {"year":"1874", "event":"牡丹社事件", "person":"沈葆楨"},
    {"year":"1884", "event":"清法戰爭", "person":"劉銘傳"},
    {"year":"1895", "event":"乙未戰爭", "person":"劉永福"},
    {"year":"1915", "event":"西來庵事件", "person":"余清芳"},
    {"year":"1930", "event":"霧社事件", "person":"莫那魯道"},
    {"year":"1947", "event":"二二八事件", "person":"陳儀"},
    {"year":"1979", "event":"美麗島事件", "person":"黃信介"},
    {"year":"1987", "event":"台灣解除戒嚴", "person":"蔣經國"},
    {"year":"1990", "event":"野百合學運", "person":"學生運動代表"},
    {"year":"1996", "event":"首次總統直接民選", "person":"李登輝"},
]

data_json = json.dumps(history_data, ensure_ascii=False)

# ==========================================
# 2. 遊戲介面
# ==========================================

html = r"""
<div id="history-game">

<style>
#history-game {
  font-family: "Noto Sans TC", "Microsoft JhengHei", sans-serif;
  color: #302b25;
  max-width: 1100px;
  margin: 10px auto;
}
#history-game * { box-sizing: border-box; }

.hg-header {
  background: #79583e;
  color: white;
  border-radius: 15px;
  padding: 22px;
  text-align: center;
  margin-bottom: 15px;
}
.hg-header h2 { margin: 0 0 8px; font-size: 27px; }
.hg-header p { margin: 0; font-size: 14px; opacity: .9; }

.hg-layout {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 16px;
  align-items: start;
}

.hg-panel {
  background: #fbf8f1;
  border: 1px solid #e8dfd1;
  border-radius: 15px;
  padding: 17px;
}

.hg-panel h3 {
  margin: 0 0 13px;
  font-size: 20px;
}

.hg-stats {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 8px;
  margin-bottom: 13px;
}
.hg-stat {
  background: #efe8dc;
  border-radius: 10px;
  padding: 10px 4px;
  text-align: center;
}
.hg-stat span {
  display: block;
  color: #786d60;
  font-size: 12px;
}
.hg-stat strong {
  display: block;
  font-size: 20px;
  margin-top: 3px;
}

.hg-board {
  display: grid;
  grid-template-columns: repeat(4,minmax(0,1fr));
  gap: 9px;
}

.hg-card {
  min-width: 0;
  height: 105px;
  border: 2px solid #d8c7b2;
  border-radius: 12px;
  background: #79583e;
  color: white;
  cursor: pointer;
  font-size: clamp(13px,2vw,19px);
  font-weight: bold;
  padding: 5px;
  overflow-wrap: anywhere;
  transition: .15s;
}
.hg-card:hover:not(:disabled) {
  background: #967454;
  transform: translateY(-2px);
}
.hg-card.open {
  background: #fffdf8;
  color: #302b25;
}
.hg-card.matched {
  background: #dcebd9;
  border-color: #8cae88;
  color: #315c37;
}
.hg-card small {
  display: block;
  font-size: 10px;
  color: #9a846d;
  margin-bottom: 5px;
}
.hg-card:disabled { cursor: default; }

.hg-button {
  background: #79583e;
  color: white;
  border: 0;
  border-radius: 9px;
  padding: 11px 18px;
  font-weight: bold;
  cursor: pointer;
  margin: 5px 3px;
}
.hg-button:hover { background: #5e432e; }

.hg-message {
  text-align: center;
  min-height: 45px;
  padding: 12px 3px;
  font-weight: bold;
  color: #79583e;
}

.hg-search {
  width: 100%;
  padding: 10px;
  border: 1px solid #d8c7b2;
  border-radius: 8px;
  margin-bottom: 10px;
  font-size: 14px;
}

.hg-list {
  max-height: 550px;
  overflow-y: auto;
}

.hg-item {
  padding: 11px;
  border-bottom: 1px solid #e8dfd1;
}
.hg-item:last-child { border-bottom: 0; }
.hg-year {
  display: inline-block;
  background: #e8dfd1;
  color: #79583e;
  border-radius: 5px;
  padding: 3px 7px;
  font-size: 12px;
  font-weight: bold;
}
.hg-event { font-weight: bold; margin: 5px 0; }
.hg-person { color: #79644d; font-size: 13px; }

.hg-note {
  color: #877b6e;
  font-size: 12px;
  margin-top: 12px;
  line-height: 1.6;
}

@media(max-width:700px) {
  .hg-layout { grid-template-columns: 1fr; }
  .hg-card { height: 85px; }
}
</style>

<div class="hg-header">
  <h2>🏛️ 台灣歷史翻牌配對遊戲</h2>
  <p>認識台灣歷史，找出重大事件與主要人物！</p>
</div>

<div class="hg-layout">

  <!-- 左側遊戲區 -->

  <section class="hg-panel">
    <h3>🎮 歷史配對挑戰</h3>

    <div class="hg-stats">
      <div class="hg-stat">
        <span>⏱ 遊戲時間</span>
        <strong id="hg-time">00:00</strong>
      </div>
      <div class="hg-stat">
        <span>🔄 翻牌次數</span>
        <strong id="hg-moves">0</strong>
      </div>
      <div class="hg-stat">
        <span>✅ 配對進度</span>
        <strong id="hg-progress">0/8</strong>
      </div>
    </div>

    <div id="hg-board" class="hg-board"></div>

    <div id="hg-message" class="hg-message">
      按下開始遊戲，挑戰你的台灣歷史知識！
    </div>

    <div style="text-align:center">
      <button class="hg-button" id="hg-start">
        開始／重新開始
      </button>
    </div>

    <div class="hg-note">
      遊戲規則：每次隨機抽出8組題目，共16張卡片。
      找出相同歷史事件與人物，即可完成配對。
    </div>
  </section>

  <!-- 右側題庫區 -->

  <section class="hg-panel">
    <h3>📚 台灣歷史題庫</h3>

    <input
      id="hg-search"
      class="hg-search"
      placeholder="搜尋年代、事件或人物..."
      type="text"
    >

    <div id="hg-count" style="font-size:13px;color:#877b6e;margin-bottom:8px">
      共16組歷史資料
    </div>

    <div id="hg-list" class="hg-list"></div>

    <div class="hg-note">
      題庫收錄16組台灣歷史事件與代表性人物或組織，
      可在開始遊戲前先閱讀。
    </div>
  </section>

</div>

<script>
(() => {
  const root = document.getElementById('history-game');
  if (root.dataset.ready) return;
  root.dataset.ready = '1';

  const historyData = HISTORY_DATA;

  const board = root.querySelector('#hg-board');
  const message = root.querySelector('#hg-message');
  const timeDisplay = root.querySelector('#hg-time');
  const movesDisplay = root.querySelector('#hg-moves');
  const progressDisplay = root.querySelector('#hg-progress');
  const list = root.querySelector('#hg-list');
  const search = root.querySelector('#hg-search');

  let first = null;
  let second = null;
  let locked = false;
  let moves = 0;
  let matched = 0;
  let seconds = 0;
  let timer = null;
  let started = false;

  // 隨機排序
  function shuffle(array) {
    const a = [...array];

    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }

    return a;
  }

  // 時間格式
  function formatTime(s) {
    const min = String(Math.floor(s / 60)).padStart(2,'0');
    const sec = String(s % 60).padStart(2,'0');
    return min + ':' + sec;
  }

  // 啟動計時器
  function startTimer() {
    if (started) return;

    started = true;

    timer = setInterval(() => {
      seconds++;
      timeDisplay.textContent = formatTime(seconds);
    },1000);
  }

  // 更新成績
  function updateStats() {
    movesDisplay.textContent = moves;
    progressDisplay.textContent = matched + '/8';
  }

  // 翻牌
  function flipCard(card, item) {
    if (
      locked ||
      card.classList.contains('open') ||
      card.classList.contains('matched')
    ) return;

    startTimer();

    card.classList.add('open');
    card.innerHTML =
      '<small>' +
      (item.type === 'event' ? '歷史事件' : '主要人物／組織') +
      '</small>' + item.value;

    if (!first) {
      first = {card,item};
      return;
    }

    second = {card,item};
    moves++;

    updateStats();

    // 判斷是否配對成功
    if (
      first.item.id === second.item.id &&
      first.item.type !== second.item.type
    ) {

      first.card.classList.add('matched');
      second.card.classList.add('matched');

      first = null;
      second = null;

      matched++;
      updateStats();

      if (matched === 8) {
        clearInterval(timer);

        message.textContent =
          '🎉 恭喜完成！用時 ' +
          formatTime(seconds) +
          '，總翻牌次數：' + moves + ' 次！';
      } else {
        message.textContent = '🎉 配對成功！繼續挑戰！';
      }

    } else {

      locked = true;

      message.textContent = '❌ 配對錯誤，再試一次！';

      const a = first;
      const b = second;

      setTimeout(() => {

        [a,b].forEach(x => {
          x.card.classList.remove('open');
          x.card.textContent = '？';
        });

        first = null;
        second = null;
        locked = false;

        message.textContent = '繼續尋找正確的配對！';

      },1000);
    }
  }

  // 建立遊戲
  function restart() {

    clearInterval(timer);

    first = null;
    second = null;
    locked = false;

    moves = 0;
    matched = 0;
    seconds = 0;
    started = false;

    timeDisplay.textContent = '00:00';

    message.textContent =
      '開始尋找歷史事件與主要人物！';

    updateStats();

    // 每次從16組題庫中隨機抽出8組
    const selected = shuffle(historyData).slice(0,8);

    let cards = [];

    selected.forEach((item,index) => {

      cards.push({
        id:item.year + '-' + index,
        type:'event',
        value:item.event
      });

      cards.push({
        id:item.year + '-' + index,
        type:'person',
        value:item.person
      });

    });

    // 隨機排列16張牌
    cards = shuffle(cards);

    board.innerHTML = '';

    cards.forEach(item => {

      const card = document.createElement('button');

      card.className = 'hg-card';
      card.type = 'button';
      card.textContent = '？';
      card.setAttribute('aria-label','未翻開的卡片');

      card.addEventListener('click',() => {
        flipCard(card,item);
      });

      board.appendChild(card);

    });
  }

  // 顯示完整題庫
  function renderList(keyword='') {

    const key = keyword.trim().toLowerCase();

    const filtered = historyData.filter(item => {
      return (
        item.year.toLowerCase().includes(key) ||
        item.event.toLowerCase().includes(key) ||
        item.person.toLowerCase().includes(key)
      );
    });

    list.innerHTML = '';

    root.querySelector('#hg-count').textContent =
      '顯示 ' + filtered.length + ' / 16 組歷史資料';

    filtered.forEach(item => {

      const div = document.createElement('div');
      div.className = 'hg-item';

      const year = document.createElement('span');
      year.className = 'hg-year';
      year.textContent = item.year;

      const event = document.createElement('div');
      event.className = 'hg-event';
      event.textContent = item.event;

      const person = document.createElement('div');
      person.className = 'hg-person';
      person.textContent = '主要人物／組織：' + item.person;

      div.append(year,event,person);
      list.appendChild(div);

    });

    if (filtered.length === 0) {
      list.textContent = '找不到相關題目。';
    }
  }

  // 事件監聽
  root.querySelector('#hg-start').addEventListener('click',restart);

  search.addEventListener('input',() => {
    renderList(search.value);
  });

  // 初始化
  renderList();
  restart();

})();
</script>
""".replace("HISTORY_DATA", data_json)

display(HTML(html))
