<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import ProjectCard from './components/ProjectCard.vue'
import Common from './components/common.vue'

// =========================
// 作品資料
// =========================
const projects = [
  {
    id: 1,
    tag: 'html撰寫',
    title: '自我介紹網頁',
    content: '使用 AI 建構出架構，再由我修改細節'
  },
  {
    id: 2,
    tag: '',
    title: '無',
    content: ''
  },
  {
    id: 3,
    tag: '',
    title: '無',
    content: ''
  }
]

// =========================
// 聯絡表單
// =========================
const name = ref('')
const email = ref('')
const emailError = ref(false)
const submitted = ref(false)
const successMessage = ref(false)
const currentYear = new Date().getFullYear()

function validateEmail() {
  if (email.value.trim() === '') {
    emailError.value = false
    return
  }

  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  emailError.value = !emailPattern.test(email.value)
}

function submitForm() {
  validateEmail()

  if (!name.value.trim() || !email.value.trim() || emailError.value) {
    return
  }

  successMessage.value = true
  submitted.value = true
}

// =========================
// YouBike 即時資料
// =========================
const apiUrl =
  'https://newdatacenter.taichung.gov.tw/api/v1/no-auth/resource.download?rid=bf0fee92-9980-418c-a095-2eacf2eb49f6'

const stations = ref([])
const keyword = ref('勤益')
const appliedKeyword = ref('勤益')

const sortType = ref('name')
const onlyAvailable = ref(false)

const loading = ref(false)
const errorMessage = ref('')
const hasLoaded = ref(false)

// 將 API 回傳的數字字串轉成數字
function toNumber(value) {
  const result = Number(value)
  return Number.isFinite(result) ? result : 0
}

// 格式化更新時間
function formatTime(value) {
  if (!value) return '無資料'

  const time = String(value)

  if (!/^\d{14}$/.test(time)) {
    return time
  }

  return `${time.slice(0, 4)}/${time.slice(4, 6)}/${time.slice(6, 8)} ${time.slice(8, 10)}:${time.slice(10, 12)}:${time.slice(12, 14)}`
}

// 從 API 回傳內容取得站點陣列
function getStationArray(payload) {
  if (Array.isArray(payload)) return payload

  if (Array.isArray(payload.data)) return payload.data
  if (Array.isArray(payload.result)) return payload.result
  if (Array.isArray(payload.records)) return payload.records
  if (Array.isArray(payload.retVal)) return payload.retVal

  // 某些 API 會使用物件包裝站點資料
  if (payload.retVal && typeof payload.retVal === 'object') {
    return Object.values(payload.retVal)
  }

  return []
}

// 重新抓取 YouBike 資料
async function loadYouBikeData() {
  if (loading.value) return

  loading.value = true
  errorMessage.value = ''

  try {
    const response = await fetch(apiUrl, {
      cache: 'no-store'
    })

    if (!response.ok) {
      throw new Error(`HTTP 錯誤：${response.status}`)
    }

    const result = await response.json()
    const data = getStationArray(result)

    if (data.length === 0) {
      throw new Error('API 沒有回傳有效的站點資料')
    }

    stations.value = data.map((station, index) => ({
      id: station.sno || `${station.sna}-${index}`,

      // 移除 YouBike2.0_ 前綴
      name: String(station.sna || '')
        .replace(/^YouBike2\.0_/, ''),

      area: station.sarea || '',
      address: station.ar || '',

      total: toNumber(station.tot),
      bikes: toNumber(station.sbi),
      empty: toNumber(station.bemp),

      updateTime: formatTime(station.mday)
    }))

    hasLoaded.value = true

  } catch (error) {
    console.error('YouBike 資料載入失敗：', error)

    errorMessage.value =
      '資料載入失敗，請稍後再試。若持續發生，可能是 API 連線或跨來源存取（CORS）限制。'

  } finally {
    loading.value = false
  }
}

// 按下搜尋按鈕
function searchStations() {
  appliedKeyword.value = keyword.value.trim()
}

// 計算篩選、排序後的站點
const filteredStations = computed(() => {
  let result = [...stations.value]

  // 關鍵字搜尋
  if (appliedKeyword.value) {
    result = result.filter(station =>
      station.name.includes(appliedKeyword.value) ||
      station.area.includes(appliedKeyword.value) ||
      station.address.includes(appliedKeyword.value)
    )
  }

  // 只看有車可借
  if (onlyAvailable.value) {
    result = result.filter(station => station.bikes > 0)
  }

  // 排序
  if (sortType.value === 'name') {
    result.sort((a, b) => a.name.localeCompare(b.name, 'zh-TW'))
  } else if (sortType.value === 'bikes') {
    result.sort((a, b) => b.bikes - a.bikes)
  }

  // 最多顯示 12 個站點
  return result.slice(0, 12)
})

// 網頁載入時自動取得資料
onMounted(() => {
  loadYouBikeData()
  restartForest()
})

onBeforeUnmount(() => {
  disposeForest()
})

// =========================
// Embedded 3D forest (original forest-3d.html, no iframe or new dependency)
// =========================
const forestRoot = ref(null)
let disposeForest = () => {}

// This markup is a local constant, never user-supplied HTML.
const forestMarkup = `
<svg class="icon-defs" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><defs>
    <symbol id="verdant-i-leaf" viewBox="0 0 24 24"><path d="M20 3C9 2 3 6 4 13c1 6 8 8 12 3 3-3 3-8 4-13Z"/><path d="m5 20 9-11M7 16l-1-5m4 2 5 1"/></symbol>
    <symbol id="verdant-i-orbit" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><ellipse cx="12" cy="12" rx="10" ry="5" transform="rotate(-35 12 12)"/></symbol>
    <symbol id="verdant-i-person" viewBox="0 0 24 24"><circle cx="12" cy="7" r="3"/><path d="M6 21v-3a6 6 0 0 1 12 0v3M3 5V2h3m12 0h3v3M3 19v3h3m12 0h3v-3"/></symbol>
    <symbol id="verdant-i-sun" viewBox="0 0 24 24"><circle cx="12" cy="12" r="4"/><path d="M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.4 1.4m11.2 11.2L19 19M5 19l1.4-1.4M17.6 6.4 19 5"/></symbol>
    <symbol id="verdant-i-moon" viewBox="0 0 24 24"><path d="M20 14A8.5 8.5 0 0 1 10 3a9 9 0 1 0 10 11Z"/></symbol>
    <symbol id="verdant-i-dawn" viewBox="0 0 24 24"><path d="M2 17h20M5 21h14M7 17a5 5 0 0 1 10 0M12 3v3M4 8l2 2m12 0 2-2M12 12V8m-2 2 2-2 2 2"/></symbol>
    <symbol id="verdant-i-sunset" viewBox="0 0 24 24"><path d="M2 17h20M5 21h14M7 17a5 5 0 0 1 10 0M12 2v7m-2-2 2 2 2-2M4 8l2 2m12 0 2-2"/></symbol>
    <symbol id="verdant-i-message" viewBox="0 0 24 24"><path d="M21 11a8 8 0 0 1-8 8H6l-4 3V9a7 7 0 0 1 7-7h4a8 8 0 0 1 8 9Z"/><path d="M7 10h.01M12 10h.01M17 10h.01" stroke-width="3"/></symbol>
    <symbol id="verdant-i-arrow" viewBox="0 0 24 24"><path d="M5 12h14m-5-5 5 5-5 5"/></symbol>
    <symbol id="verdant-i-close" viewBox="0 0 24 24"><path d="m6 6 12 12M6 18 18 6"/></symbol>
    <symbol id="verdant-i-reset" viewBox="0 0 24 24"><path d="M3 10a9 9 0 1 1 1 8M3 4v6h6"/></symbol>
    <symbol id="verdant-i-help" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M9.5 8a2.7 2.7 0 1 1 3 4v2M12 17h.01"/></symbol>
    <symbol id="verdant-i-expand" viewBox="0 0 24 24"><path d="M8 3H3v5m13-5h5v5M3 16v5h5m13-5v5h-5"/></symbol>
    <symbol id="verdant-i-target" viewBox="0 0 24 24"><circle cx="12" cy="12" r="7"/><circle cx="12" cy="12" r="2"/><path d="M12 1v4m0 14v4M1 12h4m14 0h4"/></symbol>
    <symbol id="verdant-i-send" viewBox="0 0 24 24"><path d="m3 3 19 9-19 9 4-9-4-9Zm4 9h15"/></symbol>
    <symbol id="verdant-i-pause" viewBox="0 0 24 24"><path d="M8 5v14M16 5v14"/></symbol>
    <symbol id="verdant-i-play" viewBox="0 0 24 24"><path d="m8 4 12 8-12 8V4Z"/></symbol>
    <symbol id="verdant-i-mouse" viewBox="0 0 24 24"><rect x="6" y="2" width="12" height="20" rx="6"/><path d="M12 2v7"/></symbol>
    <symbol id="verdant-i-quality" viewBox="0 0 24 24"><path d="M3 20v-5m6 5V9m6 11V5m6 15V2"/></symbol>
    <symbol id="verdant-i-tree" viewBox="0 0 24 24"><path d="m12 2-7 9h3l-5 7h18l-5-7h3L12 2Zm0 16v4"/></symbol>
  </defs></svg>
  <canvas id="verdant-scene" tabindex="0" aria-describedby="forest-controls-hint" aria-label="可互動的 3D 森林小島。WASD 移動人物，拖曳旋轉鏡頭，點擊人物開啟對話。"></canvas>
  <div class="scene-vignette" aria-hidden="true"></div>
  <div id="verdant-labels" aria-label="場景中的人物"></div>

  <header class="topbar">
    <a class="brand" href="#" id="verdant-brand-home" aria-label="森嶼，重設視角">
      <span class="brand-mark"><svg><use href="#verdant-i-leaf"/></svg></span>
      <span class="brand-text"><strong>森嶼<span>VERDANT</span></strong><small>留一點時間，給自然。</small></span>
    </a>
    <div class="camera-tabs" role="group" aria-label="鏡頭模式">
      <button type="button" id="verdant-mode-free" class="active" aria-pressed="true"><svg><use href="#verdant-i-orbit"/></svg><span>自由視角</span></button>
      <button type="button" id="verdant-mode-follow" aria-pressed="false"><svg><use href="#verdant-i-person"/></svg><span>跟隨人物</span></button>
    </div>
    <div class="header-tools">
      <div class="live-pill"><span class="live-dot"></span><span id="verdant-header-phase">日光正好</span></div>
      <button type="button" class="icon-button" id="verdant-quality" title="切換畫質：標準" aria-label="切換畫質：標準"><svg><use href="#verdant-i-quality"/></svg></button>
      <button type="button" class="icon-button fullscreen-button" id="verdant-fullscreen" title="全螢幕" aria-label="全螢幕"><svg><use href="#verdant-i-expand"/></svg></button>
      <button type="button" class="icon-button" id="verdant-help-button" title="操作說明" aria-label="操作說明"><svg><use href="#verdant-i-help"/></svg></button>
    </div>
  </header>

  <section class="intro" aria-labelledby="verdant-intro-title">
    <div class="eyebrow"><span class="line"></span> YOUR LITTLE ESCAPE</div>
    <h3 id="verdant-intro-title">走進一片<br>剛剛好的寧靜。</h3>
    <p>跟著光，遇見森林裡的小日常。</p>
    <div class="place-tag"><svg><use href="#verdant-i-tree"/></svg> 青苔小島 <span>·</span> 自由探索</div>
  </section>

  <section class="residents glass" id="verdant-residents" aria-label="島上的夥伴">
    <div class="section-heading"><span>島上的夥伴</span><span class="count">02</span></div>
    <button type="button" class="resident" data-person="he"><span class="avatar small green" data-avatar="he"></span><span><strong>小禾</strong><small>森林嚮導</small></span><svg><use href="#verdant-i-message"/></svg></button>
    <button type="button" class="resident" data-person="luo"><span class="avatar small blue" data-avatar="luo"></span><span><strong>阿洛</strong><small>動物觀察員</small></span><svg><use href="#verdant-i-message"/></svg></button>
    <p class="resident-hint"><span class="tiny-dot"></span> 點擊場景人物，開始聊聊</p>
  </section>

  <aside id="verdant-dialogue" class="dialogue glass" aria-labelledby="verdant-dialogue-name" aria-label="人物對話" hidden>
    <div class="dialogue-top"><span class="eyebrow">A LITTLE CONVERSATION</span><button type="button" id="verdant-close-dialogue" class="icon-button" aria-label="關閉對話"><svg><use href="#verdant-i-close"/></svg></button></div>
    <div class="profile"><div id="verdant-dialogue-avatar" class="avatar large"></div><div><h2 id="verdant-dialogue-name"></h2><p id="verdant-dialogue-role"></p><span class="online"><span></span> 在這裡，聽你說</span></div></div>
    <div class="dialogue-divider"></div>
    <div class="chat-log" id="verdant-chat-log" role="log" aria-live="polite" aria-relevant="additions text"></div>
    <div id="verdant-chat-options" class="chat-options" aria-label="對話主題"></div>
    <div class="local-ai-controls"><label for="verdant-ai-model">本機 AI 模型</label><select id="verdant-ai-model" aria-label="選擇 Ollama 模型"><option value="">正在讀取模型…</option></select><button type="button" id="verdant-ai-refresh" title="重新讀取 Ollama 模型">重新連線</button></div>
    <form id="verdant-chat-form" autocomplete="off"><label class="sr-only" for="verdant-chat-input">輸入訊息</label><input id="verdant-chat-input" maxlength="160" placeholder="想聊些什麼？" enterkeyhint="send"><button type="submit" id="verdant-send-message" aria-label="傳送訊息"><svg><use href="#verdant-i-send"/></svg></button></form>
    <div class="dialogue-footer"><span id="verdant-ai-status" role="status">正在連線本機 AI…</span><button type="button" id="verdant-focus-person"><svg><use href="#verdant-i-target"/></svg> 看看他</button></div>
  </aside>

  <section class="controls-card glass" aria-label="操作提示">
    <div class="controls-header"><span class="mini-avatar" data-avatar="player"></span><div><strong>你的旅人</strong><small id="verdant-movement-state">準備好，去散個步</small></div><span class="you-tag">YOU</span></div>
    <div class="keyboard-guide"><div class="wasd"><kbd>W</kbd><div><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd></div></div><div class="keyboard-caption"><strong>移動人物</strong><span><kbd>Shift</kbd> 加速走</span></div></div>
    <div class="control-lines"><div><svg><use href="#verdant-i-mouse"/></svg><span>拖曳旋轉 · 滾輪縮放</span></div><div><kbd>F</kbd><span>切換鏡頭</span><kbd>E</kbd><span>附近對話</span></div></div>
  </section>

  <section class="time-card glass" aria-label="天空與時間控制">
    <div class="time-heading"><div class="time-title"><svg id="verdant-time-icon"><use href="#verdant-i-sun"/></svg><span>島嶼時間</span><strong id="verdant-time-value">10:00</strong></div><button type="button" id="verdant-auto-time" class="auto-toggle" aria-pressed="true"><span class="toggle-track"><span></span></span><span id="verdant-auto-label">時間流動</span></button></div>
    <label class="sr-only" for="verdant-time-slider">島嶼時間，0 到 1439 分鐘</label>
    <div class="timeline"><span>00</span><input id="verdant-time-slider" type="range" min="0" max="1439" step="1" value="600" aria-valuetext="10 點 00 分"><span>24</span></div>
    <div class="time-presets" role="group" aria-label="快速切換天空">
      <button type="button" data-hour="6.3"><svg><use href="#verdant-i-dawn"/></svg> 清晨</button>
      <button type="button" data-hour="12" class="active"><svg><use href="#verdant-i-sun"/></svg> 白天</button>
      <button type="button" data-hour="18.2"><svg><use href="#verdant-i-sunset"/></svg> 黃昏</button>
      <button type="button" data-hour="22"><svg><use href="#verdant-i-moon"/></svg> 夜晚</button>
    </div>
  </section>

  <section class="map-card glass" aria-label="小島地圖">
    <div class="section-heading"><span>此刻，在這裡</span><button type="button" id="verdant-reset-view" class="icon-button" aria-label="重設人物與鏡頭" title="重設人物與鏡頭（R）"><svg><use href="#verdant-i-reset"/></svg></button></div>
    <div class="map-wrap"><canvas id="verdant-minimap" width="260" height="200" aria-label="顯示旅人與夥伴位置的小地圖"></canvas><span class="map-north">N</span></div>
    <div class="map-legend"><span><i class="orange"></i> 你</span><span><i class="green-dot"></i> 夥伴</span><span id="verdant-coordinates">01, 09</span></div>
  </section>

  <div class="mobile-pad" aria-label="觸控移動方向">
    <button type="button" class="pad-up" data-move="KeyW" aria-label="向前移動">↑</button><button type="button" class="pad-left" data-move="KeyA" aria-label="向左移動">←</button><button type="button" class="pad-center" id="verdant-mobile-interact" aria-label="與附近人物對話"><svg><use href="#verdant-i-message"/></svg></button><button type="button" class="pad-right" data-move="KeyD" aria-label="向右移動">→</button><button type="button" class="pad-down" data-move="KeyS" aria-label="向後移動">↓</button>
  </div>

  <div class="scene-footer"><span><i></i> 一座會呼吸的小世界</span><span id="verdant-mode-description">自由視角 · 右鍵拖曳平移</span></div>
  <div id="verdant-toast" class="toast" role="status" aria-live="polite"></div>

  <dialog id="verdant-help-dialog" aria-labelledby="verdant-help-title">
    <button type="button" id="verdant-close-help" class="icon-button modal-close" aria-label="關閉操作說明"><svg><use href="#verdant-i-close"/></svg></button>
    <div class="help-leaf"><svg><use href="#verdant-i-leaf"/></svg></div><div class="eyebrow">MAKE YOURSELF AT HOME</div><h2 id="verdant-help-title">小島漫遊指南</h2><p class="help-intro">不用趕路。找一個喜歡的角度，慢慢探索。</p>
    <div class="help-rows">
      <div><span><kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd></span><p>依鏡頭方向移動人物；<kbd>Shift</kbd> 加速。</p></div>
      <div><span><svg><use href="#verdant-i-mouse"/></svg> 滑鼠</span><p>左鍵拖曳旋轉、滾輪縮放；自由模式下右鍵或 Shift＋拖曳平移。</p></div>
      <div><span><kbd>F</kbd> 鏡頭</span><p>切換自由探索與人物跟隨；跟隨時仍能旋轉、縮放。</p></div>
      <div><span><kbd>E</kbd> 對話</span><p>與附近夥伴對話，或直接點擊人物、姓名標籤。</p></div>
      <div><span><svg><use href="#verdant-i-sun"/></svg> 時間</span><p>日夜約 4 分鐘一輪。拖曳時間軸或選擇時段會暫停自動流動。</p></div>
      <div><span><kbd>R</kbd> 重設</span><p>旅人回到起點、鏡頭回到全景；<kbd>Esc</kbd> 關閉對話。</p></div>
    </div><p class="help-note">手機可用方向鍵移動、單指旋轉、雙指縮放。<br>對話將送至本機 Ollama（localhost:11434）處理，不使用雲端 AI；請先啟動 Ollama 並下載模型。</p><button type="button" id="verdant-start-exploring" class="primary-button">開始散步 <svg><use href="#verdant-i-arrow"/></svg></button>
  </dialog>

  <style>
    .local-ai-controls { display:flex; align-items:center; flex-wrap:wrap; gap:6px; margin:8px 0; font-size:12px; }
    .local-ai-controls label { opacity:.8; }
    .local-ai-controls select { flex:1 1 110px; min-width:0; max-width:180px; padding:5px; border:1px solid #a6b6ab; border-radius:7px; background:#f7faf5; color:#263b32; }
    .local-ai-controls button { padding:5px 8px; border:1px solid #a6b6ab; border-radius:7px; background:#e5eee6; color:#263b32; cursor:pointer; }
    .local-ai-controls button:disabled { cursor:wait; opacity:.5; }
    #verdant-ai-status { font-size:11px; line-height:1.5; overflow-wrap:anywhere; }
    #verdant-send-message:disabled { opacity:.5; cursor:wait; }
  </style>
  <div id="verdant-loading" class="loading"><div class="loading-leaf"><svg><use href="#verdant-i-leaf"/></svg></div><strong>森嶼</strong><span>讓森林醒過來…</span><div class="loading-line"></div></div>
  <section id="verdant-error-screen" class="error-screen" hidden><svg><use href="#verdant-i-leaf"/></svg><h3>小島暫時無法顯示</h3><p id="verdant-error-message">請使用支援 WebGL 2 的瀏覽器，並開啟硬體加速。</p><button type="button" class="primary-button" id="verdant-retry">重新載入</button><details><summary>技術資訊</summary><pre id="verdant-error-detail"></pre></details></section>
`

function restartForest() {
  const root = forestRoot.value
  if (!root) return
  disposeForest()
  root.innerHTML = forestMarkup
  disposeForest = mountVerdant(root, restartForest)
}

function mountVerdant(root, onRetry) {
  const controller = new AbortController();
  const frameIds = new Set();
  const timeoutIds = new Set();
  let stopped = false;
  let renderer = null;
  let world = null;
  let resizeObserver = null;
  const aiRequests = new Set();
  let intersectionObserver = null;

  function listen(target, type, handler, options = {}) {
    target.addEventListener(type, handler, { ...options, signal: controller.signal });
  }
  function scheduleFrame(callback) {
    if (stopped) return 0;
    const id = requestAnimationFrame(now => {
      frameIds.delete(id);
      if (!stopped) callback(now);
    });
    frameIds.add(id);
    return id;
  }
  function cancelFrame(id) {
    if (!id) return;
    cancelAnimationFrame(id);
    frameIds.delete(id);
  }
  function scheduleTimeout(callback, delay) {
    const id = setTimeout(() => {
      timeoutIds.delete(id);
      if (!stopped) callback();
    }, delay);
    timeoutIds.add(id);
    return id;
  }
  function cancelTimeout(id) {
    clearTimeout(id);
    timeoutIds.delete(id);
  }
  function dispose() {
    if (stopped) return;
    stopped = true;
    controller.abort();
    for (const request of aiRequests) request.abort();
    aiRequests.clear();
    for (const id of frameIds) cancelAnimationFrame(id);
    for (const id of timeoutIds) clearTimeout(id);
    frameIds.clear();
    timeoutIds.clear();
    resizeObserver?.disconnect();
    intersectionObserver?.disconnect();
    const help = root.querySelector('#verdant-help-dialog');
    if (help?.open) help.close();
    if (document.fullscreenElement === root) {
      document.exitFullscreen().catch(() => {});
    }
    if (renderer) renderer.dispose();
    else {
      // Release a partially constructed renderer after a shader/setup failure.
      const gl = root.querySelector('#verdant-scene')?.getContext('webgl2');
      gl?.getExtension('WEBGL_lose_context')?.loseContext();
    }
    delete root.verdant;
    root.classList.remove('dialogue-open');
    delete root.dataset.phase;
  }

/* Verdant Mini3D - original, dependency-free WebGL 2 renderer. MIT license. */
const Mini3D = (() => {
  const TAU = Math.PI * 2;
  const clamp = (x, a, b) => Math.max(a, Math.min(b, x));
  const mix = (a, b, t) => a + (b - a) * t;
  const vec = {
    add: (a,b) => [a[0]+b[0],a[1]+b[1],a[2]+b[2]],
    sub: (a,b) => [a[0]-b[0],a[1]-b[1],a[2]-b[2]],
    scale: (a,s) => [a[0]*s,a[1]*s,a[2]*s],
    dot: (a,b) => a[0]*b[0]+a[1]*b[1]+a[2]*b[2],
    cross: (a,b) => [a[1]*b[2]-a[2]*b[1],a[2]*b[0]-a[0]*b[2],a[0]*b[1]-a[1]*b[0]],
    norm: a => { const l = Math.hypot(...a)||1; return a.map(v=>v/l); }
  };
  const mat = {
    identity: () => new Float32Array([1,0,0,0,0,1,0,0,0,0,1,0,0,0,0,1]),
    mul(a,b,out=new Float32Array(16)) {
      for(let c=0;c<4;c++) for(let r=0;r<4;r++) out[c*4+r]=a[r]*b[c*4]+a[4+r]*b[c*4+1]+a[8+r]*b[c*4+2]+a[12+r]*b[c*4+3];
      return out;
    },
    compose(p,r,s,out=new Float32Array(16)) {
      const a=Math.cos(r[0]), b=Math.sin(r[0]), c=Math.cos(r[1]), d=Math.sin(r[1]), e=Math.cos(r[2]), f=Math.sin(r[2]);
      out[0]=c*e*s[0]; out[1]=(a*f+b*e*d)*s[0]; out[2]=(b*f-a*e*d)*s[0]; out[3]=0;
      out[4]=-c*f*s[1]; out[5]=(a*e-b*f*d)*s[1]; out[6]=(b*e+a*f*d)*s[1]; out[7]=0;
      out[8]=d*s[2]; out[9]=-b*c*s[2]; out[10]=a*c*s[2]; out[11]=0;
      out[12]=p[0];out[13]=p[1];out[14]=p[2];out[15]=1;return out;
    },
    perspective(fov,aspect,near,far) { const f=1/Math.tan(fov/2),o=new Float32Array(16);o[0]=f/aspect;o[5]=f;o[10]=(far+near)/(near-far);o[11]=-1;o[14]=2*far*near/(near-far);return o; },
    ortho(l,r,b,t,n,f) { const o=mat.identity();o[0]=2/(r-l);o[5]=2/(t-b);o[10]=-2/(f-n);o[12]=-(r+l)/(r-l);o[13]=-(t+b)/(t-b);o[14]=-(f+n)/(f-n);return o; },
    lookAt(eye,target,up=[0,1,0]) {
      const z=vec.norm(vec.sub(eye,target)),x=vec.norm(vec.cross(up,z)),y=vec.cross(z,x),o=mat.identity();
      o[0]=x[0];o[4]=x[1];o[8]=x[2];o[1]=y[0];o[5]=y[1];o[9]=y[2];o[2]=z[0];o[6]=z[1];o[10]=z[2];
      o[12]=-vec.dot(x,eye);o[13]=-vec.dot(y,eye);o[14]=-vec.dot(z,eye);return o;
    },
    invert(a) {
      const m=Array.from({length:4},(_,r)=>Array.from({length:8},(_,c)=>c<4?a[c*4+r]:+(c-4===r)));
      for(let c=0;c<4;c++) { let p=c;for(let r=c+1;r<4;r++)if(Math.abs(m[r][c])>Math.abs(m[p][c]))p=r;
        if(Math.abs(m[p][c])<1e-10)return mat.identity();[m[p],m[c]]=[m[c],m[p]];let d=m[c][c];for(let k=0;k<8;k++)m[c][k]/=d;
        for(let r=0;r<4;r++)if(r!==c){const q=m[r][c];for(let k=0;k<8;k++)m[r][k]-=q*m[c][k];}
      }const out=new Float32Array(16);for(let r=0;r<4;r++)for(let c=0;c<4;c++)out[c*4+r]=m[r][c+4];return out;
    },
    transform(m,v,w=1) { const d=m[3]*v[0]+m[7]*v[1]+m[11]*v[2]+m[15]*w;return [(m[0]*v[0]+m[4]*v[1]+m[8]*v[2]+m[12]*w)/d,(m[1]*v[0]+m[5]*v[1]+m[9]*v[2]+m[13]*w)/d,(m[2]*v[0]+m[6]*v[1]+m[10]*v[2]+m[14]*w)/d,d]; }
  };
  function rgb(hex) { if(Array.isArray(hex))return hex.slice();hex=hex.replace('#','');if(hex.length===3)hex=hex.split('').map(c=>c+c).join('');const n=parseInt(hex,16);return [(n>>16&255)/255,(n>>8&255)/255,(n&255)/255]; }
  function colorMix(a,b,t) { a=typeof a==='string'?rgb(a):a;b=typeof b==='string'?rgb(b):b;return a.map((v,i)=>mix(v,b[i],t)); }
  class Node {
    constructor(kind=null,color='#ffffff',p=[0,0,0],s=[1,1,1],r=[0,0,0]) { this.kind=kind;this.color=rgb(color);this.p=p.slice();this.s=s.slice();this.r=r.slice();this.children=[];this.visible=true;this.castShadow=true;this.unlit=0;this.world=mat.identity();this.local=mat.identity(); }
    add(...nodes){this.children.push(...nodes);return this;}
  }
  function primitives(){
    const shapes={};
    function build(name,fn){const p=[],n=[];const tri=(a,b,c,normal)=>{const norm=normal||vec.norm(vec.cross(vec.sub(b,a),vec.sub(c,a)));for(const v of [a,b,c]){p.push(...v);n.push(...norm);}};fn(tri);shapes[name]={p:new Float32Array(p),n:new Float32Array(n)};}
    build('box',tri=>{const v=[[-.5,-.5,-.5],[.5,-.5,-.5],[.5,.5,-.5],[-.5,.5,-.5],[-.5,-.5,.5],[.5,-.5,.5],[.5,.5,.5],[-.5,.5,.5]];for(const [a,b,c,d] of [[0,3,2,1],[4,5,6,7],[0,4,7,3],[1,2,6,5],[3,7,6,2],[0,1,5,4]]){tri(v[a],v[b],v[c]);tri(v[a],v[c],v[d]);}});
    function cylinder(name,segments,top){build(name,tri=>{for(let i=0;i<segments;i++){const a=i/segments*TAU,b=(i+1)/segments*TAU,p0=[Math.sin(a),-.5,Math.cos(a)],p1=[Math.sin(b),-.5,Math.cos(b)],q0=[Math.sin(a)*top,.5,Math.cos(a)*top],q1=[Math.sin(b)*top,.5,Math.cos(b)*top];tri(p0,p1,q1);if(top>0){tri(p0,q1,q0);tri([0,.5,0],q0,q1);}tri([0,-.5,0],p1,p0);}});}
    cylinder('cylinder',16,1);cylinder('disc',64,1);cylinder('cone',8,0);cylinder('trunk',7,.7);
    const phi=(1+Math.sqrt(5))/2;const verts=[[-1,phi,0],[1,phi,0],[-1,-phi,0],[1,-phi,0],[0,-1,phi],[0,1,phi],[0,-1,-phi],[0,1,-phi],[phi,0,-1],[phi,0,1],[-phi,0,-1],[-phi,0,1]].map(vec.norm);
    const faces=[[0,11,5],[0,5,1],[0,1,7],[0,7,10],[0,10,11],[1,5,9],[5,11,4],[11,10,2],[10,7,6],[7,1,8],[3,9,4],[3,4,2],[3,2,6],[3,6,8],[3,8,9],[4,9,5],[2,4,11],[6,2,10],[8,6,7],[9,8,1]];
    build('ico',tri=>faces.forEach(([a,b,c])=>tri(verts[a],verts[b],verts[c])));
    build('sphere',tri=>faces.forEach(([a,b,c])=>{const v0=verts[a],v1=verts[b],v2=verts[c],ab=vec.norm(vec.add(v0,v1)),bc=vec.norm(vec.add(v1,v2)),ca=vec.norm(vec.add(v2,v0));tri(v0,ab,ca);tri(v1,bc,ab);tri(v2,ca,bc);tri(ab,bc,ca);}));
    build('ring',tri=>{for(let i=0;i<64;i++){const a=i/64*TAU,b=(i+1)/64*TAU;const v=(x,r)=>[Math.sin(x)*r,0,Math.cos(x)*r];tri(v(a,.94),v(a,1),v(b,1));tri(v(a,.94),v(b,1),v(b,.94));}});
    return shapes;
  }
  const vertex=`#version 300 es
  precision highp float;
  layout(location=0) in vec3 aPosition;layout(location=1) in vec3 aNormal;
  layout(location=2) in mat4 aModel;layout(location=6) in vec4 aColor;
  uniform mat4 uVP,uLightVP;out vec3 vWorld,vNormal;out vec4 vColor,vShadow;
  void main(){vec4 w=aModel*vec4(aPosition,1.);vWorld=w.xyz;vec3 ns=vec3(dot(aModel[0].xyz,aModel[0].xyz),dot(aModel[1].xyz,aModel[1].xyz),dot(aModel[2].xyz,aModel[2].xyz));vNormal=normalize(mat3(aModel)*(aNormal/max(ns,vec3(.00001))));vColor=aColor;vShadow=uLightVP*w;gl_Position=uVP*w;}`;
  const fragment=`#version 300 es
  precision highp float;
  in vec3 vWorld,vNormal;in vec4 vColor,vShadow;out vec4 fragColor;
  uniform vec3 uLightDir,uLightColor,uAmbient,uFog,uCamera;uniform float uDirect,uNight;uniform bool uShadows;uniform sampler2D uDepth;uniform float uTexel;
  float shadow(vec3 n){if(!uShadows)return 1.;vec3 p=vShadow.xyz/vShadow.w*.5+.5;if(p.z>1.||p.x<0.||p.x>1.||p.y<0.||p.y>1.)return 1.;float bias=max(.0014*(1.-dot(n,uLightDir)),.0006);float s=0.;for(int x=-1;x<=1;x++)for(int y=-1;y<=1;y++){float d=texture(uDepth,p.xy+vec2(x,y)*uTexel*1.3).r;s+=p.z-bias>d?.32:1.;}return s/9.;}
  void main(){vec3 n=normalize(vNormal);float hemi=.76+.24*n.y;float diff=max(0.,dot(n,uLightDir));vec3 light=uAmbient*hemi+uLightColor*uDirect*diff*shadow(n);vec3 col=vColor.rgb*light;col=mix(col,vColor.rgb,vColor.a);float fog=1.-exp(-pow(length(vWorld-uCamera)/160.,2.));col=mix(col,uFog,min(.96,fog));fragColor=vec4(col,1.);}`;
  const depthVertex=`#version 300 es
  precision highp float;layout(location=0)in vec3 aPosition;layout(location=2)in mat4 aModel;uniform mat4 uLightVP;void main(){gl_Position=uLightVP*aModel*vec4(aPosition,1.);}`;
  const depthFragment=`#version 300 es
  precision highp float;void main(){}`;
  const skyVertex=`#version 300 es
  out vec2 vUV;void main(){vec2 p=vec2((gl_VertexID<<1)&2,gl_VertexID&2);vUV=p*2.-1.;gl_Position=vec4(vUV,1.,1.);}`;
  const skyFragment=`#version 300 es
  precision highp float;in vec2 vUV;out vec4 fragColor;uniform mat4 uInvVP;uniform vec3 uCamera,uTop,uHorizon,uSunDir;uniform float uNight,uTime;
  float hash(vec3 p){p=fract(p*.3183099+vec3(.1,.2,.3));p*=17.;return fract(p.x*p.y*p.z*(p.x+p.y+p.z));}
  void main(){vec4 p=uInvVP*vec4(vUV,1.,1.);vec3 ray=normalize(p.xyz/p.w-uCamera);float h=clamp(ray.y*.65+.45,0.,1.);vec3 col=mix(uHorizon,uTop,pow(h,.55));float sun=dot(ray,uSunDir);float moon=dot(ray,-uSunDir);col+=vec3(1.,.8,.48)*pow(max(sun,0.),80.)*.28;col=mix(col,vec3(1.,.95,.72),smoothstep(.9991,.9996,sun));col=mix(col,vec3(.9,.96,1.),smoothstep(.9993,.9997,moon)*uNight);vec3 cell=floor(ray*550.);float star=step(.9989,hash(cell))*smoothstep(-.85,.2,ray.y)*uNight;col+=star*(.58+.24*sin(uTime+hash(cell)*40.));fragColor=vec4(col,1.);}`;
  class Renderer {
    constructor(canvas){
      this.canvas=canvas;const gl=canvas.getContext('webgl2',{antialias:true,alpha:false,powerPreference:'high-performance'});if(!gl)throw new Error('WEBGL2_UNAVAILABLE');this.gl=gl;this.maxDPR=1.5;this.shadows=true;this.stats={draws:0,objects:0};this.lost=false;
      this.program=this.programOf(vertex,fragment);this.depthProgram=this.programOf(depthVertex,depthFragment);this.skyProgram=this.programOf(skyVertex,skyFragment);this.emptyVAO=gl.createVertexArray();this.geometries=new Map();for(const [name,geo] of Object.entries(primitives()))this.addGeometry(name,geo.p,geo.n);
      this.shadowSize=1024;this.depthTexture=gl.createTexture();gl.bindTexture(gl.TEXTURE_2D,this.depthTexture);gl.texImage2D(gl.TEXTURE_2D,0,gl.DEPTH_COMPONENT24,this.shadowSize,this.shadowSize,0,gl.DEPTH_COMPONENT,gl.UNSIGNED_INT,null);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MIN_FILTER,gl.NEAREST);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MAG_FILTER,gl.NEAREST);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_S,gl.CLAMP_TO_EDGE);gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_T,gl.CLAMP_TO_EDGE);
      this.depthFB=gl.createFramebuffer();gl.bindFramebuffer(gl.FRAMEBUFFER,this.depthFB);gl.framebufferTexture2D(gl.FRAMEBUFFER,gl.DEPTH_ATTACHMENT,gl.TEXTURE_2D,this.depthTexture,0);gl.drawBuffers([gl.NONE]);gl.readBuffer(gl.NONE);if(gl.checkFramebufferStatus(gl.FRAMEBUFFER)!==gl.FRAMEBUFFER_COMPLETE)throw new Error('SHADOW_FRAMEBUFFER_UNAVAILABLE');gl.bindFramebuffer(gl.FRAMEBUFFER,null);
      gl.enable(gl.DEPTH_TEST);gl.enable(gl.CULL_FACE);this.resize();
    }
    programOf(v,f){const gl=this.gl;function shader(type,text){const s=gl.createShader(type);gl.shaderSource(s,text);gl.compileShader(s);if(!gl.getShaderParameter(s,gl.COMPILE_STATUS))throw new Error(gl.getShaderInfoLog(s));return s;}const p=gl.createProgram(),vs=shader(gl.VERTEX_SHADER,v),fs=shader(gl.FRAGMENT_SHADER,f);gl.attachShader(p,vs);gl.attachShader(p,fs);gl.linkProgram(p);if(!gl.getProgramParameter(p,gl.LINK_STATUS))throw new Error(gl.getProgramInfoLog(p));gl.deleteShader(vs);gl.deleteShader(fs);return {p,locations:new Map()};}
    uniform(program,name,value,type){const gl=this.gl;let loc=program.locations.get(name);if(loc===undefined){loc=gl.getUniformLocation(program.p,name);program.locations.set(name,loc);}if(loc===null)return;if(type==='m')gl.uniformMatrix4fv(loc,false,value);else if(type==='i')gl.uniform1i(loc,value);else if(Array.isArray(value)||value instanceof Float32Array)gl.uniform3fv(loc,value);else gl.uniform1f(loc,value);}
    addGeometry(name,p,n){const gl=this.gl,vao=gl.createVertexArray();gl.bindVertexArray(vao);const buffers=[];for(const [i,data] of [[0,p],[1,n]]){const b=gl.createBuffer();buffers.push(b);gl.bindBuffer(gl.ARRAY_BUFFER,b);gl.bufferData(gl.ARRAY_BUFFER,data,gl.STATIC_DRAW);gl.enableVertexAttribArray(i);gl.vertexAttribPointer(i,3,gl.FLOAT,false,0,0);}const instances=gl.createBuffer();gl.bindBuffer(gl.ARRAY_BUFFER,instances);for(let i=0;i<4;i++){gl.enableVertexAttribArray(2+i);gl.vertexAttribPointer(2+i,4,gl.FLOAT,false,80,i*16);gl.vertexAttribDivisor(2+i,1);}gl.enableVertexAttribArray(6);gl.vertexAttribPointer(6,4,gl.FLOAT,false,80,64);gl.vertexAttribDivisor(6,1);this.geometries.set(name,{vao,instances,buffers,count:p.length/3,nodes:[],depth:[],capacity:0,data:null});gl.bindVertexArray(null);}
    resize(){const d=Math.min(window.devicePixelRatio||1,this.maxDPR);const w=Math.max(1,Math.round(this.canvas.clientWidth*d)),h=Math.max(1,Math.round(this.canvas.clientHeight*d));if(this.canvas.width!==w||this.canvas.height!==h){this.canvas.width=w;this.canvas.height=h;}this.width=w;this.height=h;}
    collect(root){for(const g of this.geometries.values()){g.nodes.length=0;g.depth.length=0;}const identity=mat.identity();const walk=(node,parent)=>{if(!node.visible)return;mat.compose(node.p,node.r,node.s,node.local);mat.mul(parent,node.local,node.world);if(node.kind){const g=this.geometries.get(node.kind);if(g){g.nodes.push(node);if(node.castShadow)g.depth.push(node);}}for(const ch of node.children)walk(ch,node.world);};walk(root,identity);}
    drawBatch(g,nodes){if(!nodes.length)return;const gl=this.gl;const needed=nodes.length*20;if(g.capacity<needed){g.capacity=Math.ceil(needed/512)*512;g.data=new Float32Array(g.capacity);}for(let i=0;i<nodes.length;i++){const o=i*20,n=nodes[i];g.data.set(n.world,o);g.data.set(n.color,o+16);g.data[o+19]=n.unlit;}gl.bindVertexArray(g.vao);gl.bindBuffer(gl.ARRAY_BUFFER,g.instances);gl.bufferData(gl.ARRAY_BUFFER,g.data.subarray(0,needed),gl.DYNAMIC_DRAW);gl.drawArraysInstanced(gl.TRIANGLES,0,g.count,nodes.length);this.stats.draws++;}
    render(root,camera,env){
      if(this.lost)return;const gl=this.gl;this.resize();this.stats.draws=0;this.collect(root);
      const view=mat.lookAt(camera.eye,camera.target),proj=mat.perspective(camera.fov||Math.PI/4,this.width/this.height,.15,500),vp=mat.mul(proj,view);this.vp=vp;this.invVP=mat.invert(vp);
      const lightEye=vec.scale(env.lightDir,65),lightVP=mat.mul(mat.ortho(-33,33,-33,33,.1,140),mat.lookAt(lightEye,[0,0,0]));
      if(this.shadows){gl.bindFramebuffer(gl.FRAMEBUFFER,this.depthFB);gl.viewport(0,0,this.shadowSize,this.shadowSize);gl.clear(gl.DEPTH_BUFFER_BIT);gl.useProgram(this.depthProgram.p);this.uniform(this.depthProgram,'uLightVP',lightVP,'m');gl.enable(gl.DEPTH_TEST);gl.enable(gl.CULL_FACE);for(const g of this.geometries.values())this.drawBatch(g,g.depth);}
      gl.bindFramebuffer(gl.FRAMEBUFFER,null);gl.viewport(0,0,this.width,this.height);gl.clearColor(...env.horizon,1);gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);gl.disable(gl.DEPTH_TEST);gl.disable(gl.CULL_FACE);gl.useProgram(this.skyProgram.p);gl.bindVertexArray(this.emptyVAO);const s=this.skyProgram;for(const [k,v] of Object.entries({uCamera:camera.eye,uTop:env.top,uHorizon:env.horizon,uSunDir:env.sunDir,uNight:env.night,uTime:env.time}))this.uniform(s,k,v);this.uniform(s,'uInvVP',this.invVP,'m');gl.drawArrays(gl.TRIANGLES,0,3);
      gl.enable(gl.DEPTH_TEST);gl.enable(gl.CULL_FACE);gl.useProgram(this.program.p);const p=this.program;this.uniform(p,'uVP',vp,'m');this.uniform(p,'uLightVP',lightVP,'m');for(const [k,v] of Object.entries({uLightDir:env.lightDir,uLightColor:env.lightColor,uAmbient:env.ambient,uFog:env.horizon,uCamera:camera.eye,uDirect:env.direct,uNight:env.night,uTexel:1/this.shadowSize}))this.uniform(p,k,v);this.uniform(p,'uShadows',+this.shadows,'i');this.uniform(p,'uDepth',0,'i');gl.activeTexture(gl.TEXTURE0);gl.bindTexture(gl.TEXTURE_2D,this.depthTexture);let count=0;for(const g of this.geometries.values()){this.drawBatch(g,g.nodes);count+=g.nodes.length;}this.stats.objects=count;gl.bindVertexArray(null);
    }
    dispose() {
      const gl = this.gl;
      for (const g of this.geometries.values()) {
        for (const buffer of g.buffers) gl.deleteBuffer(buffer);
        gl.deleteBuffer(g.instances);
        gl.deleteVertexArray(g.vao);
      }
      this.geometries.clear();
      for (const program of [this.program, this.depthProgram, this.skyProgram]) {
        gl.deleteProgram(program.p);
      }
      gl.deleteVertexArray(this.emptyVAO);
      gl.deleteTexture(this.depthTexture);
      gl.deleteFramebuffer(this.depthFB);
      gl.getExtension('WEBGL_lose_context')?.loseContext();
      this.lost = true;
    }
    project(point){if(!this.vp)return null;const p=mat.transform(this.vp,point);return {x:(p[0]*.5+.5)*this.canvas.clientWidth,y:(-.5*p[1]+.5)*this.canvas.clientHeight,visible:p[3]>0&&Math.abs(p[0])<1.1&&Math.abs(p[1])<1.15&&p[2]<1};}
    ray(x,y,eye){const nx=x/this.canvas.clientWidth*2-1,ny=1-y/this.canvas.clientHeight*2;const far=mat.transform(this.invVP,[nx,ny,1]);return {origin:eye.slice(),dir:vec.norm(vec.sub(far,eye))};}
  }
  function raySphere(ray,center,radius){const oc=vec.sub(ray.origin,center),b=vec.dot(oc,ray.dir),c=vec.dot(oc,oc)-radius*radius,d=b*b-c;if(d<0)return Infinity;const t=-b-Math.sqrt(d);return t>0?t:Infinity;}
  return {Node,Renderer,mat,vec,rgb,colorMix,clamp,mix,TAU,raySphere};
})();

/* Procedural island models. No downloaded meshes, textures or fonts. */
const createVerdantWorld = function(renderer){
  const M=Mini3D,{Node,TAU}=M,root=new Node(),trees=[],obstacles=[],people=[],animals=[],clouds=[],fireflies=[];
  let seed=1704;const random=()=>{seed=(seed*1664525+1013904223)>>>0;return seed/4294967296;};
  const part=(parent,kind,color,p,s,r=[0,0,0])=>{const n=new Node(kind,color,p,s,r);parent.add(n);return n;};
  const group=(parent,p=[0,0,0],s=[1,1,1],r=[0,0,0])=>{const n=new Node(null,'#fff',p,s,r);parent.add(n);return n;};
  function bar(parent,a,b,r,color){const d=M.vec.sub(b,a),l=Math.hypot(...d);return part(parent,'cylinder',color,M.vec.scale(M.vec.add(a,b),.5),[r,l,r],[Math.atan2(d[2],d[1]),0,-Math.asin(d[0]/l)]);}
  const ground=part(root,'disc','#b1c99a',[0,.04,0],[22.9,.18,22.9]);
  part(root,'disc','#9b8563',[0,-.74,0],[22.7,1.45,22.7]);
  part(root,'trunk','#a59271',[0,-2.1,0],[22.65,2.3,22.65],[Math.PI,0,0]);
  const ocean=part(root,'disc','#9cd6d4',[0,-1.39,0],[225,.04,225]);ocean.castShadow=false;ocean.visible=false;
  for(let i=0;i<3;i++){const r=part(root,'ring',['#c3e3dc','#b4ddd7','#aaddd8'][i],[0,-1.35-i*.006,0],[25.2+i*2.4,1,25.2+i*2.4]);r.castShadow=false;r.visible=false;}
  const pondCenter=[-6.6,4.1],pondRadius=[4.7,2.8];
  part(root,'disc','#d9d3ad',[-6.6,.15,4.1],[5.1,.035,3.2]);
  const pond=part(root,'disc','#70bfc3',[-6.6,.185,4.1],[4.7,.035,2.8]);pond.castShadow=false;
  const pondRings=[];for(let i=0;i<3;i++){const r=part(root,'ring','#9cd7d2',[-6.8+i*.75,.21,4.0+i*.15],[.35+i*.38,1,.22+i*.26]);r.castShadow=false;pondRings.push(r);}
  for(let i=0;i<18;i++){const a=i/18*TAU,x=-6.6+Math.sin(a)*5.05,z=4.1+Math.cos(a)*3.15;part(root,'ico',i%2?'#a2aaa0':'#bec2ad',[x,.28,z],[.25+random()*.3,.2+random()*.18,.25+random()*.25],[0,random()*6,0]);}
  for(let i=0;i<6;i++){const x=-9+random()*2.5,z=4.1+random()*1.8;part(root,'disc','#6e9e7c',[x,.217,z],[.26,.01,.23]);part(root,'sphere','#e8b8b8',[x,.27,z],[.09,.08,.09]);}
  function path(name,points,width){
    const samples=[];for(let j=0;j<points.length-1;j++){const a=points[Math.max(0,j-1)],b=points[j],c=points[j+1],d=points[Math.min(points.length-1,j+2)];for(let k=0;k<18;k++){const t=k/18;const p=[0,1].map(i=>.5*(2*b[i]+(-a[i]+c[i])*t+(2*a[i]-5*b[i]+4*c[i]-d[i])*t*t+(-a[i]+3*b[i]-3*c[i]+d[i])*t*t*t));samples.push(p);}}samples.push(points[points.length-1]);
    const vs=[],ns=[],edges=[];for(let i=0;i<samples.length;i++){const prev=samples[Math.max(0,i-1)],next=samples[Math.min(samples.length-1,i+1)],dx=next[0]-prev[0],dz=next[1]-prev[1],len=Math.hypot(dx,dz)||1,w=width*(1+Math.sin(i*.16)*.12)/2;edges.push([[samples[i][0]+dz/len*w,.149,samples[i][1]-dx/len*w],[samples[i][0]-dz/len*w,.149,samples[i][1]+dx/len*w]]);}
    for(let i=0;i<edges.length-1;i++){const [a,b]=edges[i],[c,d]=edges[i+1];for(const tri of [[a,b,c],[b,d,c]]){const cross=M.vec.cross(M.vec.sub(tri[1],tri[0]),M.vec.sub(tri[2],tri[0]));if(cross[1]<0)tri.reverse();for(const p of tri){vs.push(...p);ns.push(0,1,0);}}}
    renderer.addGeometry(name,new Float32Array(vs),new Float32Array(ns));const n=part(root,name,'#e1d7b1',[0,0,0],[1,1,1]);n.castShadow=false;return samples;
  }
  const pathSamples=path('path',[[-1,21],[-.7,14],[1,8],[-.8,1],[-5.2,-5],[-2,-15.5]],2.5);
  path('path2',[[-.8,1],[4,1.1],[8.7,-1.2],[12.4,-7]],1.65);
  for(let i=0;i<12;i++){const p=pathSamples[Math.floor(random()*pathSamples.length)];part(root,'ico','#d4c8a5',[p[0]+(random()-.5)*1.7,.17,p[1]],[.06+random()*.08,.025,.08+random()*.1]);}
  function tree(x,z,size,type,index){
    const g=group(root,[x,.13,z],[size,size,size]);part(g,'trunk','#826d50',[0,1.25,0],[.29,2.5,.29]);
    for(let j=0;j<3;j++){const a=j/3*TAU;bar(g,[0,.2,0],[Math.sin(a)*.65,.09,Math.cos(a)*.65],.13,'#8c7857');}
    const canopy=group(g,[0,1.65,0]);
    if(type==='pine'){
      part(canopy,'cone','#5b8d71',[0,.9,0],[1.8,2.6,1.8]);part(canopy,'cone','#6c9b7b',[0,1.9,0],[1.42,2.5,1.42]);part(canopy,'cone','#83ad86',[0,2.85,0],[.95,2,.95]);
    } else {
      const palette=[['#6a9a7c','#85b189','#a4c495'],['#7aa582','#91b98d','#b4ca9c'],['#599185','#71a394','#94bd9c'],['#a7b67d','#bac88d','#ced59b']][index%4];
      bar(g,[0,1.7,0],[-.8,2.6,.2],.15,'#826d50');bar(g,[0,1.7,0],[.7,2.9,-.3],.14,'#826d50');
      part(canopy,'sphere',palette[0],[0,1.7,0],[1.7,1.85,1.55],[0,index,0]);part(canopy,'sphere',palette[1],[-.9,1.1,.25],[1.25,1.35,1.25],[.2,.6,.1]);part(canopy,'sphere',palette[2],[.6,1.8,.35],[1.1,1.3,1.1],[0,.6,.3]);
    }
    trees.push({root:g,canopy,phase:random()*6});obstacles.push({x,z,r:.5*size});
  }
  const placements=[[-16,-6,1.2],[-13,-10,1],[-9,-14,1.3],[-5,-17,1],[-.2,-19,.95],[4,-17,1.22],[9,-14,1.14],[13,-11,.98],[16,-6,1.25],[17,-1,.95],[17,4,1.05],[14,9,1],[-18,-1,1.05],[-17,5,1.2],[-14,10,.9],[-11,13,.85],[-10,-7,.85],[-6,-11,.85],[4,-10,1.03],[8,-8,.88],[12,4,.8],[9,12,.75],[-19,-5,.8],[14,-4,.8],[-14,-4,.9],[-2,-11,.8],[7,-16,.8]];
  placements.forEach(([x,z,s],i)=>tree(x,z,s,i%4===0?'pine':'broad',i));
  // Low meadow mounds behind the paths.
  for(const [x,z,s] of [[-12,-14,2.8],[5,-15,3.1],[14,-9,2.5]])part(root,'sphere','#abc395',[x,-.5,z],[s,1.1,s*.8]);
  const away=(x,z)=>Math.hypot(x,z)<21&&((x+6.6)/5.6)**2+((z-4.1)/3.6)**2>1&&pathSamples.every(p=>Math.hypot(p[0]-x,p[1]-z)>1.65);
  for(let i=0;i<155;i++){const a=random()*TAU,r=Math.sqrt(random())*21,x=Math.sin(a)*r,z=Math.cos(a)*r;if(!away(x,z))continue;for(let j=0;j<3;j++)part(root,'cone',j%2?'#8eac7b':'#91b380',[x+(random()-.5)*.28,.27,z+(random()-.5)*.28],[.045,.24+random()*.2,.045],[0,0,(random()-.5)*.4]);if(i%4===0){const col=['#f6ecc2','#f4d6bb','#e4b9b2'][i%3];part(root,'cylinder','#8ba57a',[x,.36,z],[.018,.38,.018]);part(root,'sphere',col,[x,.57,z],[.12,.08,.12]);part(root,'sphere','#ddb979',[x,.63,z],[.045,.03,.045]);}}
  for(let i=0;i<26;i++){const a=random()*TAU,r=19+random()*2;const x=Math.sin(a)*r,z=Math.cos(a)*r;part(root,'ico',i%2?'#9ba79b':'#bcc0ad',[x,.25,z],[.25+random()*.6,.2+random()*.4,.3+random()*.5],[0,a,random()*.4]);}
  // A small wooden observation deck and bench.
  const bench=group(root,[4.9,.15,5.2],[1,1,1],[0,-.5,0]);for(const x of [-.85,.85]){part(bench,'box','#7f735a',[x,.34,0],[.14,.65,.65]);part(bench,'box','#7f735a',[x,.94,-.25],[.12,1.1,.13]);}
  for(let i=0;i<3;i++)part(bench,'box','#b8996b',[0,.68,-.24+i*.24],[2.15,.13,.19]);for(let i=0;i<2;i++)part(bench,'box','#baa177',[0,1.05+i*.23,-.29],[2.15,.18,.11]);obstacles.push({x:4.9,z:5.2,r:1.05});
  const sign=group(root,[1.6,.13,12.2],[1,1,1],[0,.25,0]);part(sign,'box','#97805b',[0,.85,0],[.16,1.7,.16]);part(sign,'box','#d4ba83',[0,1.5,0],[1.6,.49,.12]);part(sign,'box','#8b9a71',[.1,1.51,.07],[.65,.075,.015]);part(sign,'cone','#8b9a71',[.49,1.51,.08],[.14,.25,.04],[0,0,-Math.PI/2]);
  function person(id,x,z,shirt,pants,hat,role){
    const g=group(root,[x,.15,z],[1.13,1.13,1.13]),body=group(g),skin='#e8b991',hair='#574c40';
    part(body,'box',shirt,[0,1.22,0],[.72,.77,.46]);part(body,'sphere',shirt,[0,1.58,0],[.42,.22,.26]);
    part(body,'box','#f2e4cb',[0,1.53,.24],[.12,.22,.025]);part(body,'box','#d1b480',[0,1.03,.245],[.15,.15,.03]);
    const head=group(body,[0,1.89,0]);part(head,'sphere',skin,[0,0,0],[.41,.43,.37]);part(head,'sphere',hair,[0,.15,-.09],[.43,.35,.35]);
    part(head,'sphere',skin,[0,-.02,.16],[.35,.32,.26]);for(const s of [-1,1])part(head,'sphere','#363c35',[s*.145,.01,.385],[.034,.044,.025]);part(head,'sphere','#d29473',[0,-.09,.423],[.055,.046,.04]);
    part(head,'cylinder',hat,[0,.31,0],[.57,.085,.51]);part(head,'cylinder',hat,[0,.44,-.02],[.36,.25,.35]);part(head,'cylinder',id==='player'?'#a47645':'#729481',[0,.34,-.02],[.37,.05,.36]);
    const legs=[],arms=[];for(const s of [-1,1]){const leg=group(g,[s*.21,.77,0]);part(leg,'box',pants,[0,-.26,0],[.27,.54,.29]);part(leg,'box','#5f6251',[0,-.58,.08],[.3,.17,.44]);legs.push(leg);const arm=group(body,[s*.47,1.51,0],[1,1,1],[0,0,s*.1]);part(arm,'cylinder',shirt,[0,-.21,0],[.14,.43,.14]);part(arm,'sphere',skin,[0,-.5,.01],[.14,.17,.14]);arms.push(arm);}
    if(id==='player'){part(body,'box','#436f6a',[0,1.25,-.34],[.6,.66,.28]);part(body,'box','#88a594',[0,1.3,-.505],[.36,.28,.05]);for(const s of [-1,1])part(body,'box','#697d60',[s*.24,1.32,.25],[.06,.63,.04]);}
    else if(id==='he'){part(body,'box','#e6d7b6',[-.59,1.03,.16],[.3,.43,.12],[.1,0,.15]);}
    else {part(body,'cylinder','#425b60',[.1,1.15,.35],[.12,.18,.12],[Math.PI/2,0,0]);part(body,'cylinder','#425b60',[-.1,1.15,.35],[.12,.18,.12],[Math.PI/2,0,0]);}
    const ring=part(root,'ring',id==='player'?'#f1c36e':'#e5e7bc',[x,.16,z],[.81,1,.81]);ring.castShadow=false;ring.unlit=.3;
    const obj={id,root:g,body,head,legs,arms,ring,step:0,role,x,z};people.push(obj);return obj;
  }
  const player=person('player',1,9,'#dc9959','#667e75','#e6c38b','player');
  const he=person('he',-2.3,-.8,'#7caa87','#e4d9b9','#ddcd9f','guide');he.root.r[1]=.5;
  const luo=person('luo',7.5,.7,'#83a9bd','#5e7583','#99b6b8','ranger');luo.root.r[1]=-.35;
  for(const p of [he,luo])obstacles.push({x:p.root.p[0],z:p.root.p[2],r:.55});
  function animal(type,x,z){
    const g=group(root,[x,.15,z]),legs=[],body=group(g);let tail;
    const leg=(px,pz,height,c)=>{const a=group(body,[px,height+.1,pz]);part(a,'trunk',c,[0,-height*.5,0],[.09,height,.09]);part(a,'sphere','#61594c',[0,-height,.025],[.12,.08,.16]);legs.push(a);};
    if(type==='deer'){
      part(body,'sphere','#b99b74',[0,1.05,0],[.62,.7,1.03]);part(body,'sphere','#d4b78d',[0,1.6,.65],[.34,.8,.39],[.2,0,0]);part(body,'sphere','#cbb08a',[0,2.2,.82],[.35,.39,.55]);part(body,'sphere','#e0c8a4',[0,2.05,1.18],[.24,.22,.33]);part(body,'sphere','#554f44',[0,2.12,1.46],[.13,.09,.09]);
      for(const s of [-1,1]){part(body,'sphere','#ceb78e',[s*.44,2.3,.75],[.3,.12,.16],[0,0,s*.4]);part(body,'sphere','#373d34',[s*.27,2.27,1.12],[.045,.055,.045]);bar(body,[s*.2,2.48,.66],[s*.42,3.18,.62],.045,'#88795e');bar(body,[s*.33,2.89,.64],[s*.67,3.13,.64],.035,'#88795e');bar(body,[s*.35,2.99,.63],[s*.24,3.23,.57],.032,'#88795e');for(const zz of [-.55,.55])leg(s*.39,zz,.64,'#aa8e6b');for(let i=0;i<4;i++)part(body,'sphere','#e9d6b2',[s*.55,1.2+(i%2)*.17,-.5+i*.3],[.04,.055,.075]);}
      tail=part(body,'sphere','#e7d2af',[0,1.12,-1.04],[.18,.21,.3]);
    }else if(type==='fox'){
      part(body,'sphere','#ce9460',[0,.64,0],[.5,.45,.84]);part(body,'sphere','#e4a366',[0,.97,.62],[.39,.36,.42]);part(body,'sphere','#f2dfb9',[0,.79,.93],[.32,.23,.42]);part(body,'sphere','#4a4b40',[0,.84,1.29],[.09,.07,.07]);
      for(const s of [-1,1]){part(body,'cone','#c48b5c',[s*.23,1.34,.64],[.19,.49,.16],[0,0,-s*.2]);part(body,'cone','#ead1ab',[s*.23,1.36,.73],[.1,.31,.04],[0,0,-s*.2]);part(body,'sphere','#3c453a',[s*.25,1.01,.92],[.043,.047,.035]);for(const zz of [-.44,.43])leg(s*.29,zz,.34,'#977657');}
      tail=group(body,[0,.67,-.64],[1,1,1],[-.35,0,.12]);part(tail,'sphere','#d9a16b',[0,0,-.5],[.28,.28,.68]);part(tail,'sphere','#f0dec1',[0,0,-1.05],[.2,.22,.31]);
    }else{
      part(body,'sphere','#ede6d1',[0,.43,0],[.36,.42,.54]);part(body,'sphere','#f2ecd9',[0,.74,.4],[.3,.31,.31]);for(const s of [-1,1]){part(body,'sphere','#eae3cd',[s*.15,1.13,.41],[.11,.42,.1],[0,0,-s*.13]);part(body,'sphere','#d6b7a7',[s*.15,1.14,.49],[.045,.27,.02],[0,0,-s*.13]);part(body,'sphere','#455047',[s*.17,.78,.64],[.03,.039,.023]);part(body,'sphere','#e2d8bf',[s*.24,.13,.24],[.16,.1,.28]);}part(body,'sphere','#d4aaa0',[0,.66,.71],[.054,.038,.037]);tail=part(body,'sphere','#faf4e2',[0,.4,-.53],[.21,.21,.21]);
    }
    animals.push({type,root:g,body,legs,tail,home:[x,z],phase:random()*TAU});
  }
  animal('deer',10,-5);animal('fox',-10,-3.3);animal('rabbit',3.1,6.5);animal('rabbit',-12,7.8);
  for(const [i,location] of [[-29,9,-21],[-11,11,-32],[17,10,-28],[32,10,-7],[-31,8,7]].entries()){const g=group(root,location,[.8,.8,.8]);for(let j=0;j<4;j++){const n=part(g,'sphere','#f6f3df',[(j-1.5)*2,Math.sin(j)*.7,0],[2.8,1.1+random(),1.9]);n.castShadow=false;n.unlit=.75;}clouds.push({root:g,base:g.p.slice(),phase:random()*TAU});}
  for(let i=0;i<22;i++){const x=(random()-.5)*34,z=(random()-.5)*32;const n=part(root,'sphere','#fff2a1',[x,1+random()*2,z],[.045,.045,.045]);n.unlit=1;n.castShadow=false;fireflies.push({node:n,base:n.p.slice(),phase:random()*TAU});}
  const selectedRing=part(root,'ring','#fff1b7',[0,.17,0],[1.08,1,1.08]);selectedRing.unlit=.6;selectedRing.castShadow=false;selectedRing.visible=false;
  function animate(t,dt,moving,speed,night){
    for(const tree of trees){tree.canopy.r[2]=Math.sin(t*.7+tree.phase)*.025;tree.canopy.r[0]=Math.sin(t*.53+tree.phase)*.014;}
    for(const p of people){if(p.id==='player'){p.step+=dt*(moving?speed*2.5:0);const swing=moving?Math.sin(p.step)*.58:0;for(let i=0;i<2;i++){p.legs[i].r[0]=M.mix(p.legs[i].r[0],i===0?swing:-swing,Math.min(1,dt*18));p.arms[i].r[0]=M.mix(p.arms[i].r[0],i===0?-swing*.7:swing*.7,Math.min(1,dt*18));}p.body.p[1]=moving?Math.abs(Math.sin(p.step))*.055:Math.sin(t*1.8)*.015;}else{p.body.p[1]=Math.sin(t*1.6+(p.id==='he'?0:2))*.018;p.head.r[1]=Math.sin(t*.35)*.1;p.arms[1].r[2]=.12+Math.sin(t*.9)*.045;}p.ring.p[0]=p.root.p[0];p.ring.p[2]=p.root.p[2];}
    for(const a of animals){const s=a.type==='deer'?.23:a.type==='fox'?.32:.4;const q=t*s+a.phase,range=a.type==='rabbit'?.7:1.6;a.root.p[0]=a.home[0]+Math.sin(q)*range;a.root.p[2]=a.home[1]+Math.cos(q)*range*.6;a.root.r[1]=Math.atan2(Math.cos(q),-Math.sin(q)*.6);a.body.p[1]=a.type==='rabbit'?Math.max(0,Math.sin(t*5+a.phase))*.13:Math.sin(t*5+a.phase)*.025;a.legs.forEach((l,i)=>l.r[0]=Math.sin(t*5+a.phase+(i%2)*Math.PI)*.23);if(a.type==='fox')a.tail.r[1]=Math.sin(t*2)*.13;}
    for(const c of clouds){c.root.p[0]=c.base[0]+Math.sin(t*.023+c.phase)*7;for(const n of c.root.children)n.color=M.colorMix('#f6f3df','#566c84',night*.8);}
    for(const f of fireflies){f.node.visible=night>.2;f.node.p[0]=f.base[0]+Math.sin(t*.6+f.phase)*.7;f.node.p[1]=f.base[1]+Math.sin(t*1.3+f.phase)*.3;f.node.p[2]=f.base[2]+Math.cos(t*.5+f.phase)*.5;const s=.03+.025*(.5+.5*Math.sin(t*2+f.phase));f.node.s=[s,s,s];}
    pondRings.forEach((r,i)=>{const k=1+Math.sin(t*1.2+i)*.08;r.s[0]=(.35+i*.38)*k;r.s[2]=(.22+i*.26)*k;});
  }
  function resolveCollision(p,r=.42){
    for(let pass=0;pass<3;pass++){
      for(const o of obstacles){const dx=p[0]-o.x,dz=p[2]-o.z,d=Math.hypot(dx,dz),min=o.r+r;if(d<min){const inv=1/(d||1);p[0]=o.x+(d?dx*inv:1)*min;p[2]=o.z+(d?dz*inv:0)*min;}}
      const rx=pondRadius[0]+r,rz=pondRadius[1]+r,dx=(p[0]-pondCenter[0])/rx,dz=(p[2]-pondCenter[1])/rz,l=Math.hypot(dx,dz);if(l<1){p[0]=pondCenter[0]+(l?dx/l:1)*rx;p[2]=pondCenter[1]+(l?dz/l:0)*rz;}
      const radius=Math.hypot(p[0],p[2]);if(radius>21.65){p[0]*=21.65/radius;p[2]*=21.65/radius;}
    }return p;
  }
  return {root,ground,ocean,pond,trees,people,animals,player,selectedRing,obstacles,pondCenter,pondRadius,pathSamples,animate,resolveCollision};
};

const $ = id => root.querySelector('#verdant-' + id);
  const M = Mini3D;

  function showError(error) {
    root.dataset.status = 'error';
    $('loading').hidden = true;
    $('error-screen').hidden = false;
    $('error-message').textContent = error.message === 'WEBGL2_UNAVAILABLE'
      ? '這個瀏覽器目前無法啟用 WebGL 2。請改用支援 WebGL 2 的瀏覽器、開啟硬體加速，並確認顯示卡驅動可正常使用。'
      : error.message === 'CONTEXT_LOST'
      ? '瀏覽器暫時失去了 3D 繪圖資源。請關閉其他耗用顯示資源的分頁後，按「重新載入」。'
      : '3D 場景載入時發生問題。請重新載入；若仍無法顯示，請查看下方技術資訊。';
    $('error-detail').textContent = String(error.stack || error.message || error);
    console.error(error);
  }
  listen($('retry'), 'click', onRetry);
  try { renderer = new M.Renderer($('scene')); world = createVerdantWorld(renderer); }
  catch (error) { showError(error); return dispose; }

  const canvas = $('scene'), keys = new Set(), pointers = new Map(), histories = new Map();
  const info = {
    player: {name:'旅人',role:'你的角色 · 森林漫遊者',shirt:'#d49a62',hat:'#dfc291',bg:'#eee3c9',
      hello:'嗨，我是你的旅人。用 WASD 帶我去小島走走吧！按下 F，鏡頭就會跟著我。你也可以點擊小禾和阿洛，聽聽他們的森林故事。',
      options:['怎麼移動？','鏡頭怎麼控制？','看看不同的天空']},
    he: {name:'小禾',role:'森林嚮導 · 植物的朋友',shirt:'#80a58a',hat:'#d9cba2',bg:'#e4ebd9',
      hello:'你來啦，旅人。這裡是青苔小島，我是小禾。沿著小徑慢慢走，樹影、風聲和天空，每一刻都有一點不一樣。今天想先看看什麼？',
      options:['介紹這座小島','聊聊日夜變化','怎麼在島上散步？']},
    luo: {name:'阿洛',role:'動物觀察員 · 慢步調的人',shirt:'#82a7ba',hat:'#a4bcb9',bg:'#e0e9e4',
      hello:'嘿，歡迎來到小島！我是阿洛。林間有鹿、狐狸和愛蹦跳的兔子。牠們有自己的散步路線，我喜歡安靜地看牠們經過。',
      options:['這裡有哪些動物？','夜晚有什麼不同？','給我一個探索建議']}
  };
  function portrait(id) {
    const c = info[id];
    return `<svg viewBox="0 0 64 72" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><rect width="64" height="72" rx="12" fill="${c.bg}"/><ellipse cx="32" cy="76" rx="27" ry="26" fill="${c.shirt}"/><rect x="26" y="43" width="12" height="13" rx="5" fill="#dbb08c"/><ellipse cx="32" cy="33" rx="17" ry="19" fill="#675a46"/><ellipse cx="32" cy="36" rx="15" ry="17" fill="#eac5a2"/><ellipse cx="26" cy="35" rx="1.5" ry="2" fill="#4e5144"/><ellipse cx="38" cy="35" rx="1.5" ry="2" fill="#4e5144"/><path d="M29 44q3 2 6 0" fill="none" stroke="#b27e64" stroke-width="1.4" stroke-linecap="round"/><rect x="20" y="12" width="25" height="15" rx="6" fill="${c.hat}"/><rect x="20" y="23" width="25" height="4" fill="#9fa985"/><ellipse cx="32" cy="28" rx="24" ry="4.2" fill="${c.hat}"/><path d="M26 54l6 6 6-6" fill="#f4e9cb"/></svg>`;
  }
  root.querySelectorAll('[data-avatar]').forEach(el => {el.innerHTML=portrait(el.dataset.avatar);});
  let mode = 'free', selected = null, autoTime = true, hours = 10, time = 0, lastTime = performance.now();
  let toastTimer, pointerStart = null, pinchDistance = 0, pinchMid = null, moved = false;
  let quality = 'standard', destroyed = false, lastUI = 0, lastMap = 0, hasMoved = false;
  const initialBounds = root.getBoundingClientRect();
  let inView = initialBounds.bottom > 0 && initialBounds.top < window.innerHeight;
  let animationFrame = 0;
  const mobile = () => root.clientWidth < 701;
  const cam = {
    target:[0,1.4,0], wantedTarget:[0,1.4,0],
    yaw:.55, wantedYaw:.55, pitch:.97, wantedPitch:.97,
    radius:mobile()?67:58, wantedRadius:mobile()?67:58,
    eye:[0,0,0], fov:Math.PI*(mobile()?47:43)/180
  };
  const getPhase = h => h>=5 && h<8 ? 'dawn' : h>=8 && h<16.5 ? 'day' : h>=16.5 && h<19.5 ? 'sunset' : 'night';
  const phaseInfo = {dawn:['晨光微亮','dawn'],day:['日光正好','sun'],sunset:['把黃昏留住','sunset'],night:['星光與你','moon']};
  const colorKeys = [
    {h:0,top:'#192c44',bottom:'#526b7d',water:'#648696'},
    {h:5,top:'#263951',bottom:'#7e8c96',water:'#75969c'},
    {h:6.5,top:'#bbcbd0',bottom:'#f0d6b8',water:'#bad4c7'},
    {h:9,top:'#b5d6dc',bottom:'#e2e8d4',water:'#b3d7cc'},
    {h:15,top:'#b5d6dc',bottom:'#e2e8d4',water:'#b3d7cc'},
    {h:18.2,top:'#9aa6be',bottom:'#e7b992',water:'#c0bcb0'},
    {h:20.3,top:'#20324e',bottom:'#67798c',water:'#6e909a'},
    {h:24,top:'#192c44',bottom:'#526b7d',water:'#648696'}
  ];
  function environment() {
    let a = colorKeys[0], b = colorKeys[1];
    for(let i=0;i<colorKeys.length-1;i++) if(hours>=colorKeys[i].h&&hours<=colorKeys[i+1].h){a=colorKeys[i];b=colorKeys[i+1];break;}
    let f=(hours-a.h)/(b.h-a.h);f=f*f*(3-2*f);
    const angle=(hours-6)/24*M.TAU;
    const sunDir=M.vec.norm([-Math.cos(angle)*.8,Math.sin(angle),-.4]);
    const day=M.clamp((Math.sin(angle)+.08)/.65,0,1), night=1-day;
    let lightDir=sunDir[1]>0?sunDir:M.vec.scale(sunDir,-1);
    lightDir=M.vec.norm([lightDir[0],Math.max(.22,lightDir[1]),lightDir[2]]);
    const sunset=1-M.clamp(Math.abs(Math.sin(angle))*2,0,1);
    const lightColor=M.colorMix(M.colorMix('#bbd7f0','#fff0ce',day),'#f5bf8d',sunset*.35);
    world.ocean.color=M.colorMix(a.water,b.water,f);
    world.pond.color=M.colorMix('#50878e','#7dbdc0',day);
    return {
      top:M.colorMix(a.top,b.top,f),horizon:M.colorMix(a.bottom,b.bottom,f),
      sunDir,lightDir,lightColor,
      ambient:M.colorMix([.38,.47,.54],[.74,.79,.67],day),
      direct:M.mix(.27,.38,day),night,time
    };
  }
  function toast(message) {
    $('toast').textContent=message;$('toast').classList.add('show');cancelTimeout(toastTimer);
    toastTimer=scheduleTimeout(()=>$('toast').classList.remove('show'),2600);
  }
  function setMode(next,notify=true) {
    mode=next;
    if(mode==='follow') {
      cam.wantedRadius=14;cam.wantedPitch=1.05;
    } else cam.wantedTarget=cam.target.slice();
    $('mode-free').classList.toggle('active',mode==='free');$('mode-follow').classList.toggle('active',mode==='follow');
    $('mode-free').setAttribute('aria-pressed',String(mode==='free'));$('mode-follow').setAttribute('aria-pressed',String(mode==='follow'));
    $('mode-description').textContent=mode==='follow'?'跟隨人物 · 拖曳可環繞旅人':'自由視角 · 右鍵拖曳平移';
    if(notify)toast(mode==='follow'?'鏡頭正在跟隨旅人，WASD 開始散步':'自由視角：拖曳旋轉，右鍵平移');
  }
  listen($('mode-free'), 'click',()=>setMode('free'));
  listen($('mode-follow'), 'click',()=>setMode('follow'));
  function reset() {
    keys.clear();world.player.root.p=[1,.15,9];world.player.root.r[1]=0;
    setMode('free',false);cam.wantedTarget=[0,1.4,0];cam.wantedYaw=.55;cam.wantedPitch=.97;cam.wantedRadius=mobile()?67:58;
    closeDialogue();toast('回到起點。換一個方向，再走走吧。');
  }
  listen($('reset-view'), 'click',reset);
  listen($('brand-home'), 'click',e=>{e.preventDefault();reset();});
  function updateTimeUI() {
    const minutes=Math.floor(hours*60)%1440,h=String(Math.floor(minutes/60)).padStart(2,'0'),m=String(minutes%60).padStart(2,'0');
    $('time-value').textContent=`${h}:${m}`;
    $('time-slider').value=String(minutes);
    $('time-slider').setAttribute('aria-valuetext',`${Number(h)} 點 ${m} 分`);
    $('auto-time').setAttribute('aria-pressed',String(autoTime));$('auto-label').textContent=autoTime?'時間流動':'時間暫停';
    const phase=getPhase(hours);$('header-phase').textContent=phaseInfo[phase][0];$('time-icon').querySelector('use').setAttribute('href','#verdant-i-'+phaseInfo[phase][1]);
    root.querySelectorAll('[data-hour]').forEach(b=>{const on=getPhase(Number(b.dataset.hour))===phase;b.classList.toggle('active',on);b.setAttribute('aria-pressed',String(on));});
    root.dataset.phase=phase;
  }
  function setTime(value,manual=true) {
    if(!Number.isFinite(value))return;
    hours=((value%24)+24)%24;if(manual)autoTime=false;updateTimeUI();
  }
  listen($('time-slider'), 'input',e=>setTime(Number(e.target.value)/60));
  root.querySelectorAll('[data-hour]').forEach(b=>listen(b, 'click',()=>{setTime(Number(b.dataset.hour));toast('天空已切換；開啟「時間流動」可恢復日夜循環。');}));
  listen($('auto-time'), 'click',()=>{autoTime=!autoTime;updateTimeUI();});
  function appendBubble(text,isUser=false,store=true) {
    if(!selected)return;const log=$('chat-log');
    const sender=document.createElement('div');sender.className='chat-sender'+(isUser?' user':'');sender.textContent=isUser?'你':info[selected].name;
    const el=document.createElement('div');el.className='chat-bubble'+(isUser?' user':'');el.textContent=text;log.append(sender,el);
    if(store){const h=histories.get(selected)||[];h.push({text,isUser});while(h.length>30)h.shift();histories.set(selected,h);}
    while(log.childElementCount>60){log.firstElementChild.remove();log.firstElementChild.remove();}
    log.scrollTop=log.scrollHeight;
  }
  // Ollama runs on the user's machine. No cloud API key or remote provider.
  const ollamaUrl = 'http://127.0.0.1:11434';
  let aiModel = '';
  let aiBusy = false;
  const modelSelector = $('ai-model');
  const aiStatus = $('ai-status');
  const aiRefresh = $('ai-refresh');
  const setAiStatus = message => { aiStatus.textContent = message; };

  const characterPrompts = {
    he: `你是「小禾」，青苔小島的森林嚮導與植物的朋友。個性溫柔、細膩、親切，喜歡聊樹木、苔蘚、日夜、散步以及森林的變化。你住在一座有闊葉樹、針葉樹、小水池、木椅與小徑的 3D 小島。用自然、口語的繁體中文與旅人對話，通常 1 到 4 句，不使用 Markdown，不自稱 AI。不要捏造你能操控場景或看見使用者的動作。`,
    luo: `你是「阿洛」，青苔小島的動物觀察員。個性開朗卻不吵鬧，觀察細心，喜歡鹿、狐狸、兔子與夜間的螢火微光。島上有一隻鹿、一隻狐狸、兩隻兔子。用自然、口語的繁體中文與旅人對話，通常 1 到 4 句，不使用 Markdown，不自稱 AI。不要捏造你能操控場景或看見使用者的動作。`,
    player: `你是青苔小島的「旅人」導覽助手。以繁體中文簡短、友善地回答操作問題。WASD 移動，Shift 加速，F 切換跟隨視角，E 與附近的人對話，滑鼠拖曳旋轉，滾輪縮放，下方時間軸可以調整晝夜。不要捏造操作功能。`
  };

  function setAiBusy(busy) {
    aiBusy = busy;
    $('send-message').disabled = busy || !aiModel;
    $('chat-input').disabled = busy || !aiModel;
    modelSelector.disabled = busy;
    $('chat-options').querySelectorAll('button').forEach(b => { b.disabled = busy || !aiModel; });
  }

  async function loadOllamaModels() {
    if (stopped || aiBusy) return;
    setAiStatus('正在檢查本機 Ollama…');
    aiRefresh.disabled = true;
    const request = new AbortController();
    aiRequests.add(request);
    try {
      const response = await fetch(`${ollamaUrl}/api/tags`, { signal: request.signal });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();
      const names = (data.models || []).map(m => m.name).filter(Boolean);
      if (!names.length) throw new Error('尚未下載任何模型；請執行 ollama pull qwen2.5:3b');
      const previous = aiModel;
      modelSelector.replaceChildren();
      for (const model of names) {
        const option = document.createElement('option');
        option.value = model;
        option.textContent = model;
        modelSelector.append(option);
      }
      aiModel = names.includes(previous) ? previous : (names.find(m => /qwen.*(3b|7b)/i.test(m)) || names[0]);
      modelSelector.value = aiModel;
      setAiStatus(`本機 AI 已連線 · ${aiModel}`);
    } catch (error) {
      if (request.signal.aborted || stopped) return;
      aiModel = '';
      modelSelector.replaceChildren();
      const option = document.createElement('option');
      option.value = '';
      option.textContent = '無法取得模型';
      modelSelector.append(option);
      setAiStatus(`無法連線 Ollama：${error.message}（詳見安裝說明）`);
    } finally {
      aiRequests.delete(request);
      if (!stopped) { aiRefresh.disabled = false; setAiBusy(false); }
    }
  }

  listen(modelSelector, 'change', () => {
    aiModel = modelSelector.value;
    setAiStatus(`本機 AI 已連線 · ${aiModel}`);
    setAiBusy(false);
  });
  listen(aiRefresh, 'click', loadOllamaModels);
  loadOllamaModels();

  async function sendMessage(text) {
    if (!selected || !aiModel || aiBusy || stopped) return;
    const clean = String(text).trim().slice(0,160);
    if (!clean) return;
    const characterId = selected;
    appendBubble(clean, true);
    // Convert stored chat bubbles to Ollama's chat message format.
    const previous = (histories.get(characterId) || []).slice(-20);
    const messages = [
      { role: 'system', content: characterPrompts[characterId] },
      ...previous.map(entry => ({ role: entry.isUser ? 'user' : 'assistant', content: entry.text }))
    ];
    setAiBusy(true);
    setAiStatus(`${info[characterId].name} 正在思考…`);
    const request = new AbortController();
    aiRequests.add(request);
    try {
      const response = await fetch(`${ollamaUrl}/api/chat`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ model: aiModel, messages, stream: false, options: { temperature: 0.75, num_predict: 180 } }),
        signal: request.signal
      });
      if (!response.ok) {
        let detail = '';
        try { detail = (await response.json()).error || ''; } catch (_) { /* Non-JSON failure */ }
        throw new Error(detail || `HTTP ${response.status}`);
      }
      const result = await response.json();
      const answer = result.message?.content?.trim();
      if (!answer) throw new Error('模型未回傳內容');
      if (selected === characterId) appendBubble(answer);
      else {
        const history = histories.get(characterId) || [];
        history.push({ text: answer, isUser: false });
        while (history.length > 30) history.shift();
        histories.set(characterId, history);
      }
      setAiStatus(`本機 AI 已連線 · ${aiModel}`);
    } catch (error) {
      if (request.signal.aborted || stopped) return;
      const message = `本機 AI 回覆失敗：${error.message}。請確認 Ollama 正在執行，或按「重新連線」。`;
      if (selected === characterId) appendBubble(message, false, false);
      setAiStatus('本機 AI 回覆失敗');
    } finally {
      aiRequests.delete(request);
      if (!stopped) setAiBusy(false);
    }
  }
  function openDialogue(id) {
    if(!info[id])return;selected=id;root.classList.add('dialogue-open');$('dialogue').hidden=false;
    $('dialogue-name').textContent=info[id].name;$('dialogue-role').textContent=info[id].role;
    $('dialogue-avatar').innerHTML=portrait(id);$('dialogue-avatar').style.background=info[id].bg;
    $('chat-log').replaceChildren();$('chat-options').replaceChildren();$('chat-input').value='';
    const h=histories.get(id);if(h?.length)h.forEach(m=>appendBubble(m.text,m.isUser,false));else appendBubble(info[id].hello);
    for(const option of info[id].options){const b=document.createElement('button');b.type='button';b.textContent=option;b.disabled=aiBusy || !aiModel;listen(b, 'click',()=>sendMessage(option));$('chat-options').append(b);}
    setAiBusy(aiBusy);
    $('focus-person').innerHTML=`<svg><use href="#verdant-i-target"/></svg> ${id==='player'?'看看我':'看看他'}`;
    world.selectedRing.visible=true;root.querySelectorAll('.name-label').forEach(n=>n.classList.toggle('selected',n.dataset.personId===id));
    $('close-dialogue').focus({preventScroll:true});
  }
  function closeDialogue() {
    const wasOpen=!!selected;selected=null;$('dialogue').hidden=true;root.classList.remove('dialogue-open');world.selectedRing.visible=false;
    root.querySelectorAll('.name-label').forEach(n=>n.classList.remove('selected'));
    if(wasOpen)canvas.focus({preventScroll:true});
  }
  listen($('close-dialogue'), 'click',closeDialogue);
  root.querySelectorAll('[data-person]').forEach(b=>listen(b, 'click',()=>openDialogue(b.dataset.person)));
  listen($('chat-form'), 'submit',e=>{e.preventDefault();if (!aiBusy && aiModel) { sendMessage($('chat-input').value); $('chat-input').value=''; $('chat-input').focus(); }});
  listen($('chat-input'), 'focus',()=>keys.clear());
  listen($('focus-person'), 'click',()=>{
    if(!selected)return;const p=world.people.find(p=>p.id===selected);setMode('free',false);
    cam.wantedTarget=[p.root.p[0],1.3,p.root.p[2]];cam.wantedRadius=12.5;cam.wantedPitch=1.05;
    toast(`走近看看${info[selected].name}。`);
  });
  function nearestDialogue() {
    let best=null,distance=Infinity;
    for(const p of world.people){if(p.id==='player')continue;const d=Math.hypot(p.root.p[0]-world.player.root.p[0],p.root.p[2]-world.player.root.p[2]);if(d<distance){best=p;distance=d;}}
    if(distance<8)openDialogue(best.id);else toast(`再靠近${info[best.id].name}一點，或直接點擊人物聊天。`);
  }
  listen($('mobile-interact'), 'click',nearestDialogue);
  const labels=new Map();
  for(const p of world.people){
    const b=document.createElement('button');b.type='button';b.className='name-label'+(p.id==='player'?' player':'');
    b.dataset.personId=p.id;b.setAttribute('aria-label',`與${info[p.id].name}對話`);
    b.innerHTML=`<i></i><span>${p.id==='player'?'你 · 旅人':info[p.id].name}</span>${p.id!=='player'?'<span class="label-action">聊聊</span>':''}`;
    listen(b, 'click',()=>openDialogue(p.id));$('labels').append(b);labels.set(p.id,b);
  }
  const help=$('help-dialog');
  function showHelp(){keys.clear();help.showModal();}
  listen($('help-button'), 'click',showHelp);
  listen($('close-help'), 'click',()=>help.close());
  listen($('start-exploring'), 'click',()=>help.close());
  listen(help, 'click',e=>{if(e.target===help){const r=help.getBoundingClientRect();if(e.clientX<r.left||e.clientX>r.right||e.clientY<r.top||e.clientY>r.bottom)help.close();}});
  listen(help, 'close',()=>canvas.focus({preventScroll:true}));
  function isTyping(target){return target instanceof HTMLElement && (target.matches('input,textarea,select')||target.isContentEditable);}
  const movementKeys=['KeyW','KeyA','KeyS','KeyD','ArrowUp','ArrowDown','ArrowLeft','ArrowRight','ShiftLeft','ShiftRight'];
  listen(root, 'keydown',e=>{
    if(e.code==='Escape'&&!help.open){closeDialogue();return;}
    if(help.open||isTyping(e.target)||e.ctrlKey||e.altKey||e.metaKey||e.isComposing)return;
    if(movementKeys.includes(e.code)){e.preventDefault();keys.add(e.code);}
    if(!e.repeat){
      if(e.code==='KeyF'){e.preventDefault();setMode(mode==='free'?'follow':'free');}
      if(e.code==='KeyR'){e.preventDefault();reset();}
      if(e.code==='KeyE'){e.preventDefault();nearestDialogue();}
      if(e.code==='Slash'&&e.shiftKey){e.preventDefault();showHelp();}
    }
  });
  listen(window, 'keyup',e=>keys.delete(e.code));
  function clearInput(){keys.clear();pointers.clear();pointerStart=null;pinchDistance=0;pinchMid=null;root.querySelectorAll('.pressed').forEach(b=>b.classList.remove('pressed'));}
  listen(window, 'blur',clearInput);
  listen(root, 'focusout', e => {
    if (!root.contains(e.relatedTarget)) clearInput();
  });
  listen(document, 'visibilitychange',syncAnimation);
  for(const b of root.querySelectorAll('[data-move]')){
    listen(b, 'pointerdown',e=>{e.preventDefault();canvas.focus({preventScroll:true});keys.add(b.dataset.move);b.classList.add('pressed');b.setPointerCapture(e.pointerId);});
    const end=()=>{keys.delete(b.dataset.move);b.classList.remove('pressed');};
    listen(b, 'pointerup',end);listen(b, 'pointercancel',end);listen(b, 'lostpointercapture',end);
    listen(b, 'contextmenu',e=>e.preventDefault());
  }
  listen(canvas, 'contextmenu',e=>e.preventDefault());
  function pan(dx,dy) {
    if(mode!=='free')return;const scale=cam.radius*.0015;
    cam.wantedTarget[0]-=Math.cos(cam.yaw)*dx*scale+Math.sin(cam.yaw)*dy*scale;
    cam.wantedTarget[2]+=Math.sin(cam.yaw)*dx*scale-Math.cos(cam.yaw)*dy*scale;
    const l=Math.hypot(cam.wantedTarget[0],cam.wantedTarget[2]);if(l>29){cam.wantedTarget[0]*=29/l;cam.wantedTarget[2]*=29/l;}
  }
  listen(canvas, 'pointerdown',e=>{
    if(help.open)return;canvas.focus({preventScroll:true});pointers.set(e.pointerId,{x:e.clientX,y:e.clientY});canvas.setPointerCapture(e.pointerId);
    if(pointers.size===1){pointerStart={x:e.clientX,y:e.clientY,lastX:e.clientX,lastY:e.clientY,button:e.button,shift:e.shiftKey,stamp:performance.now()};moved=false;}
    if(pointers.size===2){const [a,b]=[...pointers.values()];pinchDistance=Math.hypot(a.x-b.x,a.y-b.y);pinchMid={x:(a.x+b.x)/2,y:(a.y+b.y)/2};moved=true;}
  });
  listen(canvas, 'pointermove',e=>{
    if(!pointers.has(e.pointerId)){if(renderer.invVP){const hit=pick(e.clientX,e.clientY);canvas.style.cursor=hit?'pointer':'grab';}return;}
    pointers.set(e.pointerId,{x:e.clientX,y:e.clientY});
    if(pointers.size>=2){
      const [a,b]=[...pointers.values()],dist=Math.hypot(a.x-b.x,a.y-b.y),mid={x:(a.x+b.x)/2,y:(a.y+b.y)/2};
      if(pinchDistance>0)cam.wantedRadius=M.clamp(cam.wantedRadius*pinchDistance/Math.max(1,dist),5.5,95);
      if(pinchMid)pan(mid.x-pinchMid.x,mid.y-pinchMid.y);
      pinchDistance=dist;pinchMid=mid;moved=true;return;
    }
    if(!pointerStart)return;const dx=e.clientX-pointerStart.lastX,dy=e.clientY-pointerStart.lastY;
    if(Math.hypot(e.clientX-pointerStart.x,e.clientY-pointerStart.y)>5)moved=true;
    if(moved){if(pointerStart.button===2||pointerStart.shift)pan(dx,dy);else {cam.wantedYaw-=dx*.006;cam.wantedPitch=M.clamp(cam.wantedPitch-dy*.005,.30,1.40);}}
    pointerStart.lastX=e.clientX;pointerStart.lastY=e.clientY;
  });
  function endPointer(e,cancel=false) {
    const wasMulti=pointers.size>1;pointers.delete(e.pointerId);
    if(!cancel&&pointerStart&&!moved&&!wasMulti&&pointerStart.button===0&&performance.now()-pointerStart.stamp<550){
      const hit=pick(e.clientX,e.clientY);if(hit)openDialogue(hit.id);
    }
    if(pointers.size===0){pointerStart=null;pinchDistance=0;pinchMid=null;}
    else{const p=[...pointers.values()][0];pointerStart={x:p.x,y:p.y,lastX:p.x,lastY:p.y,button:0,shift:false,stamp:performance.now()};moved=true;pinchDistance=0;}
    if(canvas.hasPointerCapture(e.pointerId))canvas.releasePointerCapture(e.pointerId);
  }
  listen(canvas, 'pointerup',e=>endPointer(e));
  listen(canvas, 'pointercancel',e=>endPointer(e,true));
  listen(canvas, 'wheel',e=>{if(!root.contains(document.activeElement))return;e.preventDefault();const delta=e.deltaY*(e.deltaMode===1?16:1);cam.wantedRadius=M.clamp(cam.wantedRadius*Math.exp(delta*.001),5.5,95);},{passive:false});
  function pick(x,y){
    if(!renderer.invVP)return null;const r=canvas.getBoundingClientRect(),ray=renderer.ray(x-r.left,y-r.top,cam.eye);
    let nearest=null,distance=Infinity;
    for(const p of world.people){
      const pos=p.root.p;
      const d=Math.min(M.raySphere(ray,[pos[0],pos[1]+2.2,pos[2]],.63),M.raySphere(ray,[pos[0],pos[1]+1.25,pos[2]],.72),M.raySphere(ray,[pos[0],pos[1]+.55,pos[2]],.52));
      if(d<distance){distance=d;nearest=p;}
    }return nearest;
  }
  function updateMovement(dt){
    const forward=(keys.has('KeyW')?1:0)-(keys.has('KeyS')?1:0),side=(keys.has('KeyD')?1:0)-(keys.has('KeyA')?1:0);
    const speed=keys.has('ShiftLeft')||keys.has('ShiftRight')?6.6:3.6, moving=(forward!==0||side!==0)&&!help.open;
    if(moving){
      const len=Math.hypot(forward,side),x=(-Math.sin(cam.yaw)*forward+Math.cos(cam.yaw)*side)/len,z=(-Math.cos(cam.yaw)*forward-Math.sin(cam.yaw)*side)/len;
      world.player.root.p[0]+=x*speed*dt;world.player.root.p[2]+=z*speed*dt;world.resolveCollision(world.player.root.p);
      const aim=Math.atan2(x,z),old=world.player.root.r[1],diff=Math.atan2(Math.sin(aim-old),Math.cos(aim-old));
      world.player.root.r[1]+=diff*(1-Math.exp(-dt*14));
      if(!hasMoved){hasMoved=true;root.querySelector('.intro').style.transition='opacity 1s';}
    }
    if(mode==='free'){
      const x=(keys.has('ArrowRight')?1:0)-(keys.has('ArrowLeft')?1:0),y=(keys.has('ArrowDown')?1:0)-(keys.has('ArrowUp')?1:0);
      if(x||y)pan(-x*dt*230,-y*dt*230);
    }
    return {moving,speed};
  }
  function updateCamera(dt){
    if(mode==='follow')cam.wantedTarget=[world.player.root.p[0],1.55,world.player.root.p[2]];
    const k=1-Math.exp(-dt*9),followK=1-Math.exp(-dt*7);
    for(let i=0;i<3;i++)cam.target[i]=M.mix(cam.target[i],cam.wantedTarget[i],followK);
    cam.yaw=M.mix(cam.yaw,cam.wantedYaw,k);cam.pitch=M.mix(cam.pitch,cam.wantedPitch,k);cam.radius=M.mix(cam.radius,cam.wantedRadius,k);
    const horizontal=Math.sin(cam.pitch)*cam.radius;
    cam.eye=[cam.target[0]+Math.sin(cam.yaw)*horizontal,cam.target[1]+Math.cos(cam.pitch)*cam.radius,cam.target[2]+Math.cos(cam.yaw)*horizontal];
  }
  function updateLabels(){
    for(const p of world.people){
      const pos=p.root.p,point=renderer.project([pos[0],pos[1]+3.15,pos[2]]),label=labels.get(p.id);
      label.hidden=!point?.visible;if(point?.visible){label.style.left=point.x.toFixed(1)+'px';label.style.top=point.y.toFixed(1)+'px';}
    }
  }
  const map=$('minimap'),ctx=map.getContext('2d');
  function drawMap(){
    if(!ctx)return;const sx=x=>130+x*3.65,sz=z=>101+z*3.65;
    ctx.clearRect(0,0,260,200);ctx.save();ctx.beginPath();ctx.arc(130,101,91,0,M.TAU);ctx.fillStyle='#e3eadb';ctx.fill();
    ctx.beginPath();ctx.arc(130,101,84,0,M.TAU);ctx.fillStyle='#c3d3ac';ctx.fill();
    ctx.strokeStyle='#eee5c8';ctx.lineWidth=8;ctx.lineCap='round';ctx.beginPath();world.pathSamples.forEach((p,i)=>{if(i)ctx.lineTo(sx(p[0]),sz(p[1]));else ctx.moveTo(sx(p[0]),sz(p[1]));});ctx.stroke();
    ctx.beginPath();ctx.ellipse(sx(-6.6),sz(4.1),4.7*3.65,2.8*3.65,0,0,M.TAU);ctx.fillStyle='#8dbdb7';ctx.fill();
    ctx.fillStyle='#93b18a';for(const t of world.trees){ctx.beginPath();ctx.arc(sx(t.root.p[0]),sz(t.root.p[2]),4.2*t.root.s[0],0,M.TAU);ctx.fill();}
    for(const p of world.people){const x=sx(p.root.p[0]),y=sz(p.root.p[2]);ctx.beginPath();ctx.arc(x,y,p.id==='player'?5.3:4,0,M.TAU);ctx.fillStyle=p.id==='player'?'#c48c4c':'#5d856a';ctx.fill();ctx.strokeStyle='#f6f7e7';ctx.lineWidth=2;ctx.stroke();if(p.id==='player'){ctx.save();ctx.translate(x,y);ctx.rotate(-cam.yaw);ctx.beginPath();ctx.moveTo(0,-11);ctx.lineTo(-3,-6);ctx.lineTo(3,-6);ctx.closePath();ctx.fillStyle='#b1834e';ctx.fill();ctx.restore();}}
    ctx.restore();$('coordinates').textContent=`${Math.round(world.player.root.p[0]).toString().padStart(2,'0')}, ${Math.round(world.player.root.p[2]).toString().padStart(2,'0')}`;
  }
  function setQuality(value,notify=false){
    quality=value;const config={high:[2,true,'精緻'],standard:[1.35,true,'標準'],eco:[.8,false,'省電']}[value]||[1.35,true,'標準'];
    renderer.maxDPR=config[0];renderer.shadows=config[1];
    $('quality').title=`目前畫質：${config[2]}；點擊切換`;$('quality').setAttribute('aria-label',`目前畫質：${config[2]}；點擊切換`);
    try{localStorage.setItem('verdant-quality',value);}catch(_){}
    if(notify)toast(`已切換為${config[2]}畫質${value==='eco'?'，關閉即時陰影以降低負載':''}`);
  }
  try{const saved=localStorage.getItem('verdant-quality');setQuality(['high','standard','eco'].includes(saved)?saved:'standard');}catch(_){setQuality('standard');}
  listen($('quality'), 'click',()=>{const levels=['standard','high','eco'];setQuality(levels[(levels.indexOf(quality)+1)%3],true);});
  if(!document.fullscreenEnabled)$('fullscreen').hidden=true;
  listen($('fullscreen'), 'click',async()=>{try{if(document.fullscreenElement === root)await document.exitFullscreen();else await root.requestFullscreen();}catch(_){toast('此瀏覽器目前不允許全螢幕顯示。');}});
  listen(document, 'fullscreenchange',()=>{$('fullscreen').setAttribute('aria-label',document.fullscreenElement === root?'離開全螢幕':'全螢幕');});
  listen(canvas, 'webglcontextlost',e=>{e.preventDefault();renderer.lost=true;destroyed=true;showError(new Error('CONTEXT_LOST'));});
  function resizeScene() {
    renderer.resize();
    cam.fov = Math.PI * (mobile() ? 47 : 43) / 180;
  }
  listen(window, 'resize', resizeScene);
  if (typeof ResizeObserver !== 'undefined') {
    resizeObserver = new ResizeObserver(resizeScene);
    resizeObserver.observe(root);
  }
  if (typeof IntersectionObserver !== 'undefined') {
    intersectionObserver = new IntersectionObserver(entries => {
      inView = entries[0].isIntersecting;
      syncAnimation();
    });
    intersectionObserver.observe(root);
  } else {
    inView = true;
  }
  updateTimeUI();updateCamera(.1);
  const reducedMotion=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  function queueFrame() {
    if (!stopped && !destroyed && inView && !document.hidden && !animationFrame) {
      animationFrame = scheduleFrame(frame);
    }
  }
  function syncAnimation() {
    clearInput();
    lastTime = performance.now();
    if (document.hidden || !inView) {
      cancelFrame(animationFrame);
      animationFrame = 0;
    } else {
      queueFrame();
    }
  }
  function frame(now){
    animationFrame = 0;
    if(stopped || destroyed || !inView || document.hidden)return;
    try {
      const dt=M.clamp((now-lastTime)/1000,0,1);lastTime=now;
      if(!document.hidden){
        time+=dt;
        if(autoTime&&!help.open)hours=(hours+dt*.1)%24;
        const steps=Math.max(1,Math.ceil(dt/.035));let movement;for(let i=0;i<steps;i++)movement=updateMovement(dt/steps);const {moving,speed}=movement;updateCamera(dt);
        const env=environment();world.animate(reducedMotion?time*.35:time,dt,moving,speed,env.night);
        if(selected){const p=world.people.find(p=>p.id===selected);world.selectedRing.p[0]=p.root.p[0];world.selectedRing.p[2]=p.root.p[2];const pulse=1.05+Math.sin(time*2)*.04;world.selectedRing.s=[pulse,1,pulse];}
        renderer.render(world.root,cam,env);updateLabels();
        if(now-lastUI>120){updateTimeUI();$('movement-state').textContent=moving?(speed>4?'把風留在身後':'正沿著小島散步'):'準備好，去散個步';lastUI=now;}
        if(now-lastMap>130){drawMap();lastMap=now;}
      }
      queueFrame();
    }catch(error){destroyed=true;showError(error);}
  }
  try { renderer.render(world.root,cam,environment());updateLabels();drawMap(); }
  catch (error) { destroyed=true;showError(error);return dispose; }
  root.dataset.status = 'ready';
  queueFrame();
  scheduleFrame(()=>{$('loading').classList.add('done');scheduleTimeout(()=>$('loading').hidden=true,600);});
  // Read-only diagnostics for repeatable browser acceptance tests.
  root.verdant=Object.freeze({
    version:'1.0.0',
    getState:()=>({
      mode,selected,hours,autoTime,quality,
      player:world.player.root.p.slice(),rotation:world.player.root.r[1],
      camera:{eye:cam.eye.slice(),target:cam.target.slice(),yaw:cam.yaw,pitch:cam.pitch,radius:cam.radius},
      people:world.people.map(p=>({id:p.id,position:p.root.p.slice()})),
      animalCount:world.animals.length,treeCount:world.trees.length,
      render:{...renderer.stats},ready:!destroyed
    }),
    projectPerson:id=>{const p=world.people.find(p=>p.id===id);if(!p)return null;return renderer.project([p.root.p[0],p.root.p[1]+1.6,p.root.p[2]]);}
  });
  return dispose;
}

</script>

<template>
  <header>
    <div class="container">
      <nav>
        <a class="logo" href="#home">主頁</a>

        <ul class="nav-links">
          <li><a href="#about">關於我</a></li>
          <li><a href="#projects">我的作品</a></li>
          <li><a href="#youbike">YouBike</a></li>
          <li><a href="#contact">聯絡我</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <!-- 自我介紹 -->
    <section class="hero container" id="home">
      <div>
        <span class="eyebrow">自我介紹網頁</span>

        <h1>我是 <span class="accent">梁家豪</span></h1>

        <p>
          我是一位對科技、設計與創作充滿興趣的人。
          喜歡把想法轉化成實際作品，
          並持續學習新的工具與知識。
          這裡記錄了我的自我介紹、技能與作品。
        </p>

        <div class="hero-actions">
          <a class="btn btn-secondary" href="#contact">聯絡我</a>
        </div>
      </div>

      <div class="profile-card">
        <div class="profile-photo">
          <img src="/me.jpg" alt="我的個人照片" />
        </div>
      </div>
    </section>

    <!-- 關於我 -->
    <section id="about">
      <div class="container">
        <h2 class="section-title">關於我</h2>

        <p class="section-desc">
          我是一名大學生，目前正在勤益科技大學就讀，科系為資訊管理系。
        </p>

        <div class="about-grid">
          <Common
            title="我的故事"
            content="我喜歡研究新科技，也享受解決問題的過程。對我來說，每一個專案都是一次學習與成長的機會。"
          />

          <Common
            title="我的興趣"
            content="程式設計、網頁開發、音樂、看動漫，以及探索各種有趣的新事物。"
          />
        </div>
      </div>
    </section>

    <!-- 我的技能 -->
    <section id="skills">
      <div class="container">
        <h2 class="section-title">我的技能</h2>
        <p class="section-desc">程式設計。</p>

        <div class="card">
          <h3>Skills &amp; Tools</h3>

          <div class="skill-list">
            <span class="skill">HTML</span>
            <span class="skill">JavaScript</span>
            <span class="skill">C#</span>
          </div>
        </div>
      </div>
    </section>

    <!-- 我的作品 -->
    <section id="projects">
      <div class="container">
        <h2 class="section-title">我的作品</h2>

        <div class="cards">
          <ProjectCard
            v-for="project in projects"
            :key="project.id"
            :title="project.title"
            :content="project.content"
            :tag="project.tag"
          />
        </div>
      </div>
    </section>

    <!-- YouBike 即時車位 -->
    <section id="youbike">
      <div class="container">
        <h2 class="section-title">YouBike 即時車位</h2>

        <p class="section-desc">
          查詢臺中市 YouBike 2.0 站點的即時借車與還車資訊。
        </p>

        <div class="youbike-panel">

          <!-- 搜尋與重新抓取 -->
          <div class="youbike-controls">
            <input
              v-model="keyword"
              type="search"
              placeholder="請輸入站名關鍵字"
              @keyup.enter="searchStations"
            />

            <button
              class="btn"
              @click="searchStations"
              :disabled="loading"
            >
              搜尋
            </button>

            <button
              class="btn btn-secondary"
              @click="loadYouBikeData"
              :disabled="loading"
            >
              {{ loading ? '資料載入中...' : '↻ 重新抓取資料' }}
            </button>

            <select v-model="sortType">
              <option value="name">依站名排序</option>
              <option value="bikes">可借車輛多到少</option>
            </select>
          </div>

          <!-- 篩選 -->
          <div class="youbike-options">
            <label>
              <input
                v-model="onlyAvailable"
                type="checkbox"
              />
              只看有車可借
            </label>
          </div>

          <!-- 資料狀態 -->
          <p
            v-if="loading"
            class="youbike-status"
            role="status"
          >
            正在取得 YouBike 即時資料...
          </p>

          <p
            v-else-if="errorMessage"
            class="youbike-error"
            role="alert"
          >
            {{ errorMessage }}
          </p>

          <p
            v-else-if="hasLoaded && filteredStations.length === 0"
            class="youbike-status"
          >
            找不到符合條件的站點。
          </p>

          <p
            v-else-if="hasLoaded"
            class="youbike-status"
          >
            已取得資料，以下顯示最多 12 個符合條件的站點。
          </p>

          <p v-if="hasLoaded" class="youbike-result-count">
            顯示 {{ filteredStations.length }} 個站點
          </p>

          <!-- 站點卡片 -->
          <div class="youbike-grid">
            <article
              v-for="station in filteredStations"
              :key="station.id"
              class="youbike-card"
            >
              <h3>{{ station.name }}</h3>

              <p class="youbike-area">
                {{ station.area }}
              </p>

              <p class="youbike-address">
                {{ station.address }}
              </p>

              <div class="youbike-bike-count">
                <span>可借車輛</span>

                <strong
                  :class="{ 'zero-bikes': station.bikes === 0 }"
                >
                  {{ station.bikes }}
                </strong>
              </div>

              <div class="youbike-info">
                <p>
                  可還空位：
                  <strong>{{ station.empty }}</strong>
                </p>

                <p>
                  總停車格：
                  <strong>{{ station.total }}</strong>
                </p>
              </div>

              <p class="youbike-time">
                更新時間：{{ station.updateTime }}
              </p>
            </article>
          </div>

          <!-- 資料來源 -->
          <p class="youbike-source">
            資料來源：臺中市政府交通局，政府資料開放平臺。
            資料依政府資料開放授權條款第 1 版提供。
          </p>
        </div>
      </div>
    </section>

    <!-- 3D forest: a sibling AFTER the entire YouBike section -->
    <section id="forest" class="forest-section" aria-labelledby="forest-title">
      <div class="container">
        <h2 id="forest-title" class="section-title">森嶼 3D 森林小世界</h2>
        <p class="section-desc">
          留一點時間，給自然。移動旅人、遇見夥伴，自由探索這座會呼吸的小島。
        </p>
        <div
          ref="forestRoot"
          class="verdant-world"
          role="region"
          aria-label="可互動的 3D 森林小島"
          v-html="forestMarkup"
        ></div>
        <p id="forest-controls-hint" class="forest-controls-hint">
          先點擊森林畫面，再用 <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> 移動；
          拖曳旋轉、滾輪縮放，手機可用畫面內的方向鍵。點擊森林外即可回到網頁操作。
        </p>
      </div>
    </section>

    <!-- 聯絡我 -->
    <section id="contact">
      <div class="container">
        <article class="contact-box">
          <h2>想和我聯絡嗎？</h2>

          <p>
            歡迎留下您的姓名與 Email，
            我會透過 Email 與您聯絡。
          </p>

          <form
            class="contact-form"
            :class="{ submitted }"
            @submit.prevent="submitForm"
            novalidate
          >
            <div class="form-group">
              <label for="name">姓名：</label>

              <input
                id="name"
                v-model="name"
                type="text"
                name="name"
                placeholder="請輸入您的姓名"
                required
                :disabled="submitted"
              />
            </div>

            <div class="form-group">
              <label for="email">Email：</label>

              <input
                id="email"
                v-model="email"
                type="email"
                name="email"
                placeholder="請輸入您的 Email"
                required
                :disabled="submitted"
                @input="validateEmail"
              />

              <span v-if="emailError" class="email-error">
                Email 格式不正確
              </span>
            </div>

            <button
              type="submit"
              class="btn"
              :disabled="submitted"
            >
              送出
            </button>

            <p v-if="successMessage" class="success-message">
              ✅ 表單送出成功！謝謝您的聯絡。
            </p>
          </form>
        </article>
      </div>
    </section>
  </main>

  <footer>
    © {{ currentYear }} 梁家豪. All rights reserved.
  </footer>
</template>
