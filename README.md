<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>집결 계산기(오더용)</title>
    <style>
        html { font-size: clamp(11px, 0.85vw, 15px); }
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; background: #020202; color: #ffffff; padding: 0.5rem 0.7rem; width: 100%; max-width: none; margin: 0; text-align: center; box-sizing: border-box; -webkit-user-select: none; user-select: none; overflow-x: hidden; }
        #toast { visibility: hidden; min-width: 60px; background-color: #050505; color: #666666; text-align: center; border-radius: 4px; padding: 0.4rem 0.75rem; position: fixed; z-index: 1000; left: 50%; bottom: 0.8rem; transform: translateX(-50%); font-size: 0.78rem; border: 1px solid #1e1e1e; transition: opacity 0.4s, visibility 0.4s; opacity: 0; }
        #toast.show { visibility: visible; opacity: 0.92; }

        .top-bar { display: flex; justify-content: center; align-items: center; gap: 0.75rem; margin: 0 0 0.45rem 0; position: relative; }
        .clock-container { display: flex; justify-content: center; align-items: center; gap: 0.45rem; position: relative; }
        .utc-label { font-size: 0.88rem; color: #999999; font-weight: bold; }
        .clock { font-size: 1.45rem; color: #2EB82E; font-weight: bold; font-family: monospace; line-height: 1.1; text-shadow: 0 0 8px rgba(46, 184, 46, 0.25); }

        .vs-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.55rem; align-items: start; width: 100%; }

        .side-box { padding: 0.45rem 0.5rem; border-radius: 5px; background: rgba(16, 16, 16, 0.78); border: 1px solid #242424; text-align: left; position: relative; min-width: 0; }
        .ally-box { border-top: 2px solid #2EB82E; }
        .enemy-box { border-top: 2px solid #ff6666; }

        .eta-panel { margin-bottom: 0.4rem; padding: 0.4rem 0.55rem; border-radius: 4px; background: #0b0b0b; border: 1px solid #202020; }
        .eta-main-row { display: flex; justify-content: space-between; align-items: center; gap: 0.35rem; }
        .eta-label { font-size: 0.65rem; color: #999999; font-weight: bold; }
        .eta-value { font-family: monospace; font-size: 1.05rem; color: #2EB82E; font-weight: bold; line-height: 1.15; }
        .eta-sub { font-size: 0.62rem; color: #777777; font-family: monospace; margin-top: 0.15rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

        .wait-wrap { position: relative; display: inline-flex; align-items: center; gap: 0.2rem; padding: 0.15rem 0.35rem; border-radius: 4px; background: #141414; border: 1px solid #323232; font-size: 0.68rem; color: #cccccc; }
        .wait-wrap input { width: 2.3rem; padding: 0.12rem; font-size: 0.7rem; font-family: monospace; color: #2EB82E; font-weight: bold; }
        .wait-hover-btns { position: absolute; right: -2.8rem; top: 50%; transform: translateY(-50%); display: flex; gap: 0.15rem; opacity: 0; visibility: hidden; transition: opacity 0.15s ease, visibility 0.15s ease; z-index: 50; }
        .wait-wrap:hover .wait-hover-btns,
        .wait-wrap:focus-within .wait-hover-btns { opacity: 1; visibility: visible; }
        .wait-plus-btn { padding: 0.15rem 0.3rem; border-radius: 3px; border: 1px solid #2EB82E; background: #122212; color: #2EB82E; font-size: 0.64rem; font-weight: bold; cursor: pointer; white-space: nowrap; }
        .wait-plus-btn:hover { background: #1b341b; }

        .eta-actions { display: grid; grid-template-columns: 3fr 1fr; gap: 0.3rem; margin-bottom: 0.45rem; }
        .copy-eta-btn { padding: 0.32rem 0.4rem; background: #2EB82E; color: #000000; font-weight: 700; cursor: pointer; border-radius: 4px; border: none; font-size: 0.7rem; transition: background 0.1s; }
        .copy-eta-btn:hover { background: #28a028; }
        .reset-btn { padding: 0.32rem 0.4rem; background: #171717; color: #bbbbbb; font-weight: 600; cursor: pointer; border-radius: 4px; border: 1px solid #353535; font-size: 0.68rem; transition: all 0.15s; }
        .reset-btn:hover { color: #ffffff; border-color: #666666; background: #222222; }

        .ally-section { position: relative; }
        .header-container { display: grid; grid-template-columns: 0.9fr 0.58fr 0.38fr 0.72fr 0.2fr; gap: 0.18rem; margin-bottom: 0.25rem; font-size: 0.63rem; color: #999999; font-weight: bold; padding-right: 1.2rem; align-items: center; text-align: center; }
        .add-btn { background: #1a1a1a; color: #888888; width: 1.2rem; height: 1.05rem; border: 1px solid #404040; border-radius: 3px; cursor: pointer; font-size: 0.68rem; display: flex; align-items: center; justify-content: center; position: absolute; right: 0; top: 0; font-weight: bold; padding: 0; }
        .add-btn:hover { color: #2EB82E; border-color: #2EB82E; }
        #slots { margin-bottom: 0.15rem; }
        .slot { display: grid; grid-template-columns: 0.9fr 0.58fr 0.38fr 0.72fr 0.2fr; gap: 0.18rem; margin-bottom: 0.2rem; align-items: center; background: rgba(24,24,24,0.5); padding: 0.12rem 0.15rem; border-radius: 3px; transition: opacity 0.2s; }
        .slot.disabled, .enemy-item.disabled { opacity: 0.3; }
        .slot.disabled input, .enemy-item.disabled input { cursor: not-allowed; }
        input { background: #141414; border: 1px solid #3a3a3a; color: #ffffff; padding: 0.2rem 0.15rem; border-radius: 3px; font-size: 0.7rem; width: 100%; box-sizing: border-box; outline: none; text-align: center; transition: all 0.15s; min-width: 0; }
        input:focus { background-color: #202020; border-color: #666666; }
        .pet-container { display: flex; justify-content: center; align-items: center; }
        .ally-chk, .enemy-chk { transform: scale(0.85); cursor: pointer; accent-color: #555555; margin: 0; }
        .enemy-chk { accent-color: #ff6666; }

        .ally-timer { font-family: monospace; color: #888888; font-size: 0.62rem; opacity: 0; transition: opacity 0.15s; white-space: nowrap; text-align: center; }
        .ally-timer.warning { color: #2EB82E; font-weight: bold; }
        .slot:hover .ally-timer,
        .ally-timer:hover { opacity: 1; }

        .del-btn { color: #666666; cursor: pointer; font-weight: bold; font-size: 0.78rem; border: none; background: none; padding: 0; line-height: 1; }
        .del-btn:hover { color: #ff6666; }

        .enemy-title { color: #ff6666; font-size: 0.7rem; font-weight: bold; margin-bottom: 0.45rem; letter-spacing: 0.2px; }
        .add-btn-enemy { background: #1a1a1a; color: #888888; width: 1.3rem; height: 1.05rem; border: 1px solid #404040; border-radius: 3px; cursor: pointer; font-size: 0.68rem; position: absolute; right: 0.5rem; top: 0.42rem; padding: 0; }
        .add-btn-enemy:hover { color: #ff6666; border-color: #ff6666; }
        .copy-all-btn, .apply-all-btn { background: #1a1a1a; color: #888888; height: 1.05rem; padding: 0 0.35rem; border: 1px solid #404040; border-radius: 3px; cursor: pointer; font-size: 0.6rem; position: absolute; top: 0.42rem; transition: 0.15s; }
        .copy-all-btn { right: 1.95rem; }
        .apply-all-btn { right: 3.85rem; }
        .copy-all-btn:hover, .apply-all-btn:hover { color: #ccc; border-color: #555; background: #2a2a2a; }
        .enemy-item { display: grid; grid-template-columns: 1.15fr 0.5fr 0.22fr 0.72fr 0.84fr 0.72fr 0.22fr; gap: 0.18rem; align-items: center; justify-items: center; margin-bottom: 0.2rem; background: rgba(24,24,24,0.45); padding: 0.12rem 0.15rem; border-radius: 3px; transition: opacity 0.2s; }
        .enemy-item input { padding: 0.2rem 0.12rem; font-size: 0.7rem; }
        .timer-display { font-family: monospace; color: #888888; font-size: 0.62rem; transition: opacity 0.2s; }
        .timer-display.warning { color: #ff6666; }
        .timer-display.faded { opacity: 0; }
        .enemy-item:has(input[id^="e-n"]:hover) .timer-display,
        .timer-display:hover { opacity: 1 !important; }
        .arrival-utc { font-family: monospace; color: #888888; font-size: 0.62rem; white-space: nowrap; }
        .arrival-utc.active { color: #ff6666; }
        .rally-time-box { display: flex; align-items: center; justify-content: center; gap: 0.08rem; font-size: 0.64rem; }
        .rally-time-box input { width: 1.65rem; padding: 0.15rem 0.08rem; }

        .depart-section { margin-top: 0.45rem; padding: 0.45rem 0.55rem; border: 1px solid #262626; border-top: 2px solid #66b3ff; background: rgba(15, 17, 21, 0.8); border-radius: 5px; text-align: left; width: 100%; box-sizing: border-box; }
        .depart-header { display: flex; justify-content: space-between; align-items: center; gap: 0.45rem; flex-wrap: wrap; margin-bottom: 0.35rem; font-size: 0.7rem; color: #cccccc; }
        .depart-title { color: #66b3ff; font-weight: bold; }
        .target-inputs { display: inline-flex; align-items: center; gap: 0.15rem; font-family: monospace; }
        .target-inputs input { width: 2rem; padding: 0.15rem 0.1rem; font-size: 0.7rem; font-family: monospace; color: #66b3ff; font-weight: bold; }
        .depart-btns { display: inline-flex; gap: 0.25rem; }
        .mini-btn { padding: 0.16rem 0.4rem; border-radius: 3px; border: 1px solid #363636; background: #161616; color: #dddddd; font-size: 0.64rem; cursor: pointer; }
        .mini-btn:hover { border-color: #66b3ff; color: #66b3ff; }

        .depart-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 0.25rem 0.4rem; }
        .depart-entry { display: grid; grid-template-columns: 0.72fr 1fr 0.2fr; gap: 0.15rem; align-items: center; background: rgba(255,255,255,0.03); padding: 0.12rem 0.25rem; border-radius: 3px; min-width: 0; }
        .depart-entry input { padding: 0.16rem 0.12rem; font-size: 0.68rem; }
        .depart-out { font-family: monospace; font-size: 0.7rem; color: #66b3ff; font-weight: bold; text-align: center; white-space: nowrap; }

        .footer-tag { position: fixed; bottom: 0.3rem; right: 0.6rem; font-size: 0.6rem; color: #2b2b2b; letter-spacing: 0.4px; z-index: 9999; pointer-events: none; }

        #clock-adjust-ui { position: absolute; right: -4.8rem; top: 50%; transform: translateY(-50%); display: flex; gap: 0.18rem; opacity: 0; visibility: hidden; transition: opacity 0.25s ease, visibility 0.25s ease; z-index: 100; }
        #clock-adjust-ui.show { opacity: 1; visibility: visible; }
        .adjust-btn { padding: 0.15rem 0.32rem; border-radius: 3px; border: 1px solid #333333; background: #161616; color: #cccccc; font-size: 0.62rem; cursor: pointer; }
        .adjust-btn:hover { background: #222222; border-color: #555555; color: #ffffff; }

        @media (max-width: 768px) {
            html { font-size: clamp(14px, 3.2vw, 17px); }
            body { padding: 0.6rem 0.55rem 1.4rem 0.55rem; }
            .clock { font-size: 1.65rem; }
            .eta-value { font-size: 1.2rem; }
            .eta-label, .eta-sub { font-size: 0.72rem; }
            input { padding: 0.34rem 0.2rem; font-size: 0.85rem; }
            .wait-wrap { padding: 0.24rem 0.4rem; font-size: 0.78rem; }
            .wait-wrap input { width: 2.8rem; font-size: 0.82rem; }
            .copy-eta-btn, .reset-btn { padding: 0.45rem 0.5rem; font-size: 0.8rem; }
            .header-container { font-size: 0.72rem; padding-right: 1.55rem; }
            .add-btn { width: 1.45rem; height: 1.3rem; font-size: 0.85rem; }
            .enemy-title { font-size: 0.78rem; padding-right: 5.5rem; }
            .add-btn-enemy { width: 1.5rem; height: 1.3rem; font-size: 0.85rem; }
            .copy-all-btn, .apply-all-btn { height: 1.3rem; padding: 0 0.45rem; font-size: 0.7rem; }
            .copy-all-btn { right: 2.25rem; }
            .apply-all-btn { right: 4.55rem; }
            .ally-chk, .enemy-chk { transform: scale(1.1); }
            .ally-timer, .timer-display, .arrival-utc { font-size: 0.72rem; opacity: 1; }
            .rally-time-box input { width: 2.1rem; padding: 0.25rem 0.1rem; font-size: 0.78rem; }
            .depart-header { font-size: 0.8rem; }
            .target-inputs input { width: 2.5rem; padding: 0.26rem 0.12rem; font-size: 0.82rem; }
            .mini-btn { padding: 0.28rem 0.5rem; font-size: 0.74rem; }
            .depart-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.35rem 0.45rem; }
            .depart-entry input { padding: 0.3rem 0.18rem; font-size: 0.8rem; }
            .depart-out { font-size: 0.82rem; }
        }
    </style>
</head>
<body>
    <div id="toast">복사 완료</div>
    <div id="main-content">
        <div class="top-bar">
            <div class="clock-container">
                <div class="utc-label">UTC</div>
                <div class="clock" id="utc-clock" ondblclick="toggleClockAdjust()">00:00:00</div>
                <div id="clock-adjust-ui">
                    <button class="adjust-btn" tabindex="-1" onclick="adjustClock(-1)">-1초</button>
                    <button class="adjust-btn" tabindex="-1" onclick="adjustClock(1)">+1초</button>
                </div>
            </div>
        </div>

        <div class="vs-grid">
            <div class="side-box ally-box">
                <div class="eta-panel">
                    <div class="eta-main-row">
                        <div>
                            <div class="eta-label">공통 도착예정시간 (ETA)</div>
                            <div class="eta-value" id="common-eta">--:--:--</div>
                        </div>
                        <div class="wait-wrap" title="대기시간(초)을 입력하거나 커서를 올려 +5초를 누르세요">
                            <span>대기</span>
                            <input type="text" id="wait-sec" value="0" onfocus="this.select()" oninput="onWaitInput()">
                            <span>초</span>
                            <div class="wait-hover-btns">
                                <button class="wait-plus-btn" tabindex="-1" onclick="addWaitSeconds(5)">+5초</button>
                            </div>
                        </div>
                    </div>
                    <div class="eta-sub" id="eta-formula-info">기준: UTC + 대기 0초 + 300초 + 최대행군 0초</div>
                </div>

                <div class="eta-actions">
                    <button class="copy-eta-btn" tabindex="-1" onclick="copyEta()">도착예정시간 복사</button>
                    <button class="reset-btn" tabindex="-1" onclick="resetEtaAndAllies()">초기화</button>
                </div>

                <div class="ally-section">
                    <button class="add-btn" tabindex="-1" onclick="addSlot(true)" title="집결장 추가">+</button>
                    <div class="header-container">
                        <div>아군</div>
                        <div ondblclick="copyMarchOnly()">행군(초)</div>
                        <div>펫(2H)</div>
                        <div>타이머</div>
                        <div></div>
                    </div>
                    <div id="slots"></div>
                </div>
            </div>

            <div class="side-box enemy-box">
                <div class="enemy-title" ondblclick="copyEnemyMarchOnly()">적군 (펫 타이머 & 도착시간)</div>
                <button class="add-btn-enemy" tabindex="-1" onclick="addEnemy()">+</button>
                <button class="copy-all-btn" tabindex="-1" onclick="copyAllEnemies()">복사</button>
                <button class="apply-all-btn" tabindex="-1" onclick="applyAllArrivals()">적용</button>
                <div id="enemy-inputs"></div>
            </div>
        </div>

        <div class="depart-section">
            <div class="depart-header">
                <span class="depart-title">출발시간 계산기 (목표 - 행군)</span>
                <div class="target-inputs">
                    <input type="text" id="target-h" placeholder="시" maxlength="2" onfocus="this.select()" oninput="onTargetInput()">:
                    <input type="text" id="target-m" placeholder="분" maxlength="2" onfocus="this.select()" oninput="onTargetInput()">:
                    <input type="text" id="target-s" placeholder="초" maxlength="2" onfocus="this.select()" oninput="onTargetInput()">
                </div>
                <div class="depart-btns">
                    <button class="mini-btn" tabindex="-1" onclick="addDepartEntry()">+추가</button>
                    <button class="mini-btn" tabindex="-1" onclick="copyDepartures()">복사</button>
                    <button class="mini-btn" tabindex="-1" onclick="clearTargetTime()">초기화</button>
                </div>
            </div>
            <div class="depart-grid" id="depart-entries"></div>
        </div>

        <div class="footer-tag">by 빼 꼼</div>
    </div>

    <script>
        const DATA_KEY = 'alliance_utc_controller_v9';
        const PET_DURATION = 7200000;
        const RALLY_WAIT_SEC = 300; // 집결 5분

        let enemyPetEndTimes = {}, allyPetEndTimes = {}, arrivalTimestamps = {}, petStartTimestamps = {}, saveTimeout;
        let waitSeconds = 0;
        let currentCommonEtaStr = '--:--:--';

        function pad(n) { return String(n).padStart(2, '0'); }

        let globalTimeOffset = 0, clockAdjustTimer = null;
        function getNow() { return Date.now() + globalTimeOffset; }

        function toggleClockAdjust() {
            const ui = document.getElementById('clock-adjust-ui');
            if (ui.classList.contains('show')) {
                ui.classList.remove('show');
                clearTimeout(clockAdjustTimer);
            } else {
                ui.classList.add('show');
                resetClockAdjustTimer();
            }
        }

        function adjustClock(sec) {
            globalTimeOffset += sec * 1000;
            resetClockAdjustTimer();
            renderCalculations();
            saveDataDebounced();
        }

        function resetClockAdjustTimer() {
            clearTimeout(clockAdjustTimer);
            clockAdjustTimer = setTimeout(() => {
                document.getElementById('clock-adjust-ui').classList.remove('show');
            }, 3000);
        }

        function onWaitInput() {
            const el = document.getElementById('wait-sec');
            el.value = el.value.replace(/[^0-9]/g, '');
            waitSeconds = parseInt(el.value || '0', 10);
            renderCalculations();
            saveDataDebounced();
        }

        function addWaitSeconds(sec) {
            waitSeconds += sec;
            document.getElementById('wait-sec').value = waitSeconds;
            renderCalculations();
            saveDataDebounced();
        }

        function resetEtaAndAllies() {
            waitSeconds = 0;
            document.getElementById('wait-sec').value = '0';
            document.querySelectorAll('#slots .slot').forEach(slotEl => {
                const id = slotEl.id.replace('slot-', '');
                const n = document.getElementById('n' + id);
                const s = document.getElementById('s' + id);
                const chk = document.getElementById('chk' + id);
                const t = document.getElementById('a-timer' + id);
                if (n) n.value = '';
                if (s) {
                    s.value = '0';
                    delete s.dataset.original;
                }
                if (chk) chk.checked = false;
                if (t) {
                    t.innerText = '';
                    t.classList.remove('warning');
                }
                slotEl.classList.remove('disabled');
                delete allyPetEndTimes[id];
            });
            renderCalculations();
            saveDataDebounced();
            showToast("초기화 완료");
        }

        function onTargetInput() {
            ['target-h', 'target-m', 'target-s'].forEach(id => {
                const el = document.getElementById(id);
                el.value = el.value.replace(/[^0-9]/g, '');
            });
            renderCalculations();
            saveDataDebounced();
        }

        function clearTargetTime() {
            document.getElementById('target-h').value = '';
            document.getElementById('target-m').value = '';
            document.getElementById('target-s').value = '';
            document.querySelectorAll('#depart-entries .depart-entry').forEach(row => {
                const id = row.id.replace('dep-', '');
                const s = document.getElementById('dep-s' + id);
                if (s) s.value = '0';
            });
            renderCalculations();
            saveDataDebounced();
        }

        function syncTargetFromActiveEnemies() {
            let latestArrivalMs = 0;
            document.querySelectorAll('#enemy-inputs .enemy-item').forEach(el => {
                if (el.classList.contains('disabled')) return;
                const id = el.id.replace('enemy-', '');
                if (arrivalTimestamps[id] && arrivalTimestamps[id] > latestArrivalMs) {
                    latestArrivalMs = arrivalTimestamps[id];
                }
            });
            if (latestArrivalMs > 0) {
                const d = new Date(latestArrivalMs);
                document.getElementById('target-h').value = pad(d.getUTCHours());
                document.getElementById('target-m').value = pad(d.getUTCMinutes());
                document.getElementById('target-s').value = pad(d.getUTCSeconds());
            }
        }

        function addDepartEntry(sec = '0', forcedId = null) {
            const id = forcedId || 'dep_' + Date.now() + '_' + Math.floor(Math.random() * 1000);
            const div = document.createElement('div');
            div.className = 'depart-entry';
            div.id = 'dep-' + id;
            div.innerHTML = `<input type="text" id="dep-s${id}" value="${sec}" placeholder="행군(초)" onfocus="this.select()" oninput="this.value=this.value.replace(/[^0-9]/g,''); renderCalculations(); saveDataDebounced()">
                             <div class="depart-out" id="dep-out${id}">--:--:--</div>
                             <button class="del-btn" tabindex="-1" onclick="removeDepartEntry('${id}')">x</button>`;
            document.getElementById('depart-entries').appendChild(div);
            renderCalculations();
            if (!forcedId) saveDataDebounced();
        }

        function removeDepartEntry(id) {
            document.getElementById('dep-' + id)?.remove();
            renderCalculations();
            saveDataDebounced();
        }

        function getTargetMs(nowMs) {
            const hRaw = document.getElementById('target-h').value.trim();
            const mRaw = document.getElementById('target-m').value.trim();
            const sRaw = document.getElementById('target-s').value.trim();
            if (hRaw === '' && mRaw === '' && sRaw === '') return null;
            const h = Math.min(23, Math.max(0, parseInt(hRaw || '0', 10)));
            const m = Math.min(59, Math.max(0, parseInt(mRaw || '0', 10)));
            const s = Math.min(59, Math.max(0, parseInt(sRaw || '0', 10)));
            const d = new Date(nowMs);
            let target = Date.UTC(d.getUTCFullYear(), d.getUTCMonth(), d.getUTCDate(), h, m, s, 0);
            if (target < nowMs - 60000) target += 86400000;
            return target;
        }

        function renderCalculations() {
            const now = getNow();
            const utc = new Date(now);
            document.getElementById('utc-clock').innerText = `${pad(utc.getUTCHours())}:${pad(utc.getUTCMinutes())}:${pad(utc.getUTCSeconds())}`;

            let maxMarchSec = 0;
            document.querySelectorAll('#slots .slot').forEach(slotEl => {
                if (slotEl.classList.contains('disabled')) return;
                const id = slotEl.id.replace('slot-', '');
                const marchInput = document.getElementById('s' + id);
                if (!marchInput) return;
                const marchSec = parseInt(marchInput.value || '0', 10);
                if (marchSec > maxMarchSec) maxMarchSec = marchSec;
            });

            const etaMs = now + ((waitSeconds + RALLY_WAIT_SEC + maxMarchSec) * 1000);
            const etaDate = new Date(etaMs);
            currentCommonEtaStr = `${pad(etaDate.getUTCHours())}:${pad(etaDate.getUTCMinutes())}:${pad(etaDate.getUTCSeconds())}`;
            document.getElementById('common-eta').innerText = currentCommonEtaStr;
            document.getElementById('eta-formula-info').innerText = `기준: UTC + 대기 ${waitSeconds}초 + 300초 + 최대행군 ${maxMarchSec}초`;

            const targetMs = getTargetMs(now);
            document.querySelectorAll('#depart-entries .depart-entry').forEach(row => {
                const id = row.id.replace('dep-', '');
                const secInput = document.getElementById('dep-s' + id);
                const outEl = document.getElementById('dep-out' + id);
                if (!outEl) return;
                if (targetMs === null) {
                    outEl.innerText = '--:--:--';
                } else {
                    const secVal = parseInt(secInput?.value || '0', 10);
                    const depDate = new Date(targetMs - (secVal * 1000));
                    outEl.innerText = `${pad(depDate.getUTCHours())}:${pad(depDate.getUTCMinutes())}:${pad(depDate.getUTCSeconds())}`;
                }
            });
        }

        function copyDepartures() {
            const targetH = pad(document.getElementById('target-h').value.trim() || '0');
            const targetM = pad(document.getElementById('target-m').value.trim() || '0');
            const targetS = pad(document.getElementById('target-s').value.trim() || '0');
            const hasTarget = document.getElementById('target-h').value.trim() !== '' ||
                              document.getElementById('target-m').value.trim() !== '' ||
                              document.getElementById('target-s').value.trim() !== '';
            const lines = [];
            document.querySelectorAll('#depart-entries .depart-entry').forEach(row => {
                const id = row.id.replace('dep-', '');
                const sec = parseInt(document.getElementById('dep-s' + id)?.value || '0', 10);
                const outStr = document.getElementById('dep-out' + id)?.innerText || '--:--:--';
                if (outStr !== '--:--:--') {
                    lines.push(`${sec}초 → 출발 ${outStr}`);
                }
            });
            if (lines.length === 0) return showToast("목표시간을 입력하세요");
            const header = hasTarget ? `🎯 목표시간 ${targetH}:${targetM}:${targetS}\n` : '';
            navigator.clipboard.writeText(header + lines.join("\n")).then(() => showToast("출발시간 복사 완료!"));
        }

        window.addEventListener('DOMContentLoaded', () => {
            loadAllData();
            renderCalculations();
            requestAnimationFrame(update);
        });

        function showToast(msg) {
            const t = document.getElementById("toast");
            t.innerText = msg;
            t.className = "show";
            setTimeout(() => { t.className = t.className.replace("show", ""); }, 2000);
        }

        function applyPetMod(input) {
            if (!input) return;
            const val = parseInt(input.value);
            let target = 0;
            if (val === 43) target = 36;
            else if (val === 39) target = 32;
            else if (val === 36) target = 30;
            if (target > 0) {
                input.dataset.original = val;
                input.value = target;
            }
        }

        function revertPetMod(input) {
            if (!input) return;
            if (input.dataset.original) {
                input.value = input.dataset.original;
                delete input.dataset.original;
            }
        }

        function toggleSlotState(id) {
            const slot = document.getElementById('slot-'+id);
            if (!slot) return;
            slot.classList.toggle('disabled');
            renderCalculations();
            saveDataDebounced();
        }

        function toggleEnemyState(id) {
            const el = document.getElementById('enemy-'+id);
            if (!el) return;
            el.classList.toggle('disabled');
            syncTargetFromActiveEnemies();
            renderCalculations();
            saveDataDebounced();
        }

        document.addEventListener('keydown', function(e) {
            if (e.key === 'Tab') {
                e.preventDefault();
                const activeEl = document.activeElement;
                let group = [];
                if (activeEl.closest('#slots')) {
                    group = Array.from(document.querySelectorAll('#slots input:not([type="checkbox"]):not([tabindex="-1"])'));
                } else if (activeEl.closest('#depart-entries')) {
                    group = Array.from(document.querySelectorAll('#depart-entries input:not([tabindex="-1"])'));
                } else if (activeEl.matches('[id^="e-rmin"], [id^="e-rsec"]')) {
                    group = Array.from(document.querySelectorAll('#enemy-inputs input[id^="e-rmin"], #enemy-inputs input[id^="e-rsec"]'));
                } else if (activeEl.closest('#enemy-inputs')) {
                    group = Array.from(document.querySelectorAll('#enemy-inputs input:not([type="checkbox"]):not([tabindex="-1"]):not([id^="e-rmin"]):not([id^="e-rsec"])'));
                }
                if (group.length === 0) return;
                const index = group.indexOf(activeEl);
                let nextIndex = e.shiftKey ? index - 1 : index + 1;
                if (nextIndex < 0) nextIndex = group.length - 1;
                else if (nextIndex >= group.length) nextIndex = 0;
                group[nextIndex].focus();
                group[nextIndex].select();
            }
        });

        function checkFocus(el) {
            if (el.id.startsWith('e-rmin') && el.value.length >= 1) {
                const nextInput = el.parentElement.querySelector('input:nth-of-type(2)');
                if(nextInput) nextInput.focus();
            } else if (el.value.length >= 2) {
                el.parentElement.querySelector('input:nth-of-type(2)')?.focus();
            }
        }

        const saveDataDebounced = () => { clearTimeout(saveTimeout); saveTimeout = setTimeout(saveAllData, 500); };

        function checkModification(id) {
            const utcEl = document.getElementById('e-utc'+id);
            if (!arrivalTimestamps[id]) { utcEl.classList.remove('active'); return; }
            const savedData = utcEl.dataset.applied;
            if (!savedData) return;
            const m = parseInt(document.getElementById('e-march'+id).value || 0);
            const rm = parseInt(document.getElementById('e-rmin'+id).value || 0);
            const rs = parseInt(document.getElementById('e-rsec'+id).value || 0);
            const currentData = JSON.stringify({ m, rm, rs });
            if (savedData === currentData) { utcEl.classList.add('active'); } else { utcEl.classList.remove('active'); }
        }

        function applyAllArrivals() {
            const now = getNow();
            let updatedAny = false;
            document.querySelectorAll('#enemy-inputs .enemy-item').forEach(el => {
                if (el.classList.contains('disabled')) return;
                const id = el.id.replace('enemy-', '');
                const mInput = document.getElementById('e-march'+id);
                const rmInput = document.getElementById('e-rmin'+id);
                const rsInput = document.getElementById('e-rsec'+id);
                const utcEl = document.getElementById('e-utc'+id);
                if (rmInput.value === '' && rsInput.value === '') return;
                const m = parseInt(mInput.value || 0);
                const rm = parseInt(rmInput.value || 0);
                const rs = parseInt(rsInput.value || 0);
                const currentInputs = { m, rm, rs };
                const savedData = utcEl.dataset.applied;
                const isExpired = !arrivalTimestamps[id];
                const isSame = (savedData && savedData === JSON.stringify(currentInputs));
                if (!isExpired && isSame) {
                    updatedAny = true;
                    return;
                }
                const totalSec = (rm * 60) + rs + m;
                const targetMs = now + (totalSec * 1000);
                arrivalTimestamps[id] = targetMs;
                const targetDate = new Date(targetMs);
                utcEl.innerText = `${pad(targetDate.getUTCHours())}:${pad(targetDate.getUTCMinutes())}:${pad(targetDate.getUTCSeconds())}`;
                utcEl.classList.add('active');
                utcEl.dataset.applied = JSON.stringify(currentInputs);
                updatedAny = true;
            });
            if (updatedAny) {
                syncTargetFromActiveEnemies();
                renderCalculations();
            }
            saveDataDebounced();
        }

        function copyAllEnemies() {
            const items = [];
            const uniqueTimes = new Set();
            document.querySelectorAll('#enemy-inputs .enemy-item').forEach(el => {
                if (el.classList.contains('disabled')) return;
                const id = el.id.replace('enemy-', '');
                const name = document.getElementById('e-n'+id).value.trim();
                const march = parseInt(document.getElementById('e-march'+id).value || "0");
                const utcEl = document.getElementById('e-utc'+id);
                const utc = utcEl.innerText;
                if(utcEl.classList.contains('active')) {
                    items.push({name, march, utc});
                    uniqueTimes.add(utc);
                }
            });
            if(items.length === 0) return showToast("데이터가 없습니다");
            items.sort((a, b) => {
                if (uniqueTimes.size === 1) return a.march - b.march;
                if (a.utc !== b.utc) return a.utc.localeCompare(b.utc);
                return a.march - b.march;
            });
            let resultText = "";
            if (uniqueTimes.size === 1) {
                let list = items.map(i => ((!i.name && i.march === 0) ? "" : `${i.name || "적"}  (${i.march}초)`)).filter(s => s !== "").join("\n");
                resultText = `📍 도착 시간 - ${[...uniqueTimes][0]}` + (list ? "\n" + list : "");
            } else {
                resultText = "📍 적 도착 시간\n" + items.map(i => {
                    let info = ((!i.name && i.march === 0) ? "" : `${i.name || "적"}  (${i.march}초)    `);
                    return info + i.utc;
                }).join("\n");
            }
            navigator.clipboard.writeText(resultText).then(() => showToast("복사 완료!"));
        }

        function createRow(containerId, isEnemy, id, data) {
            const div = document.createElement('div');
            div.className = isEnemy ? 'enemy-item' : 'slot';
            if (data.disabled) div.classList.add('disabled');
            div.id = (isEnemy ? 'enemy-' : 'slot-') + id;
            if (isEnemy) {
                div.innerHTML = `<input type="text" id="e-n${id}" value="${data.name || ''}" placeholder="이름" lang="ko" ondblclick="toggleEnemyState('${id}')" onfocus="this.select()" oninput="saveDataDebounced()">
                                 <input type="text" id="e-march${id}" value="${data.march || '0'}" onfocus="this.select()" oninput="this.value=this.value.replace(/[^0-9]/g,''); checkModification('${id}'); saveDataDebounced()">
                                 <div class="chk-center"><input type="checkbox" tabindex="-1" class="enemy-chk" id="e-chk${id}" ${data.checked ? 'checked' : ''} onchange="toggleEnemy('${id}')"></div>
                                 <div class="timer-display" id="e-timer${id}" style="visibility: ${data.checked ? 'visible' : 'hidden'}">${data.checked ? '00:00:00' : ''}</div>
                                 <div class="rally-time-box">
                                 <input type="text" id="e-rmin${id}" value="${data.rmin || ''}" placeholder="분" onfocus="this.select()" oninput="this.value=this.value.replace(/[^0-9]/g,''); checkFocus(this); checkModification('${id}'); saveDataDebounced()">:
                                 <input type="text" id="e-rsec${id}" value="${data.rsec || ''}" placeholder="초" onfocus="this.select()" oninput="this.value=this.value.replace(/[^0-9]/g,''); checkModification('${id}'); saveDataDebounced()">
                                 </div>
                                 <div class="arrival-utc ${data.utc && data.utc !== '--:--:--' ? 'active' : ''}" id="e-utc${id}" data-applied='${data.applied || ''}'>${data.utc || '--:--:--'}</div>
                                 <button class="del-btn" tabindex="-1" onclick="removeEl('enemy-${id}')">x</button>`;
            } else {
                div.innerHTML = `<input type="text" id="n${id}" value="${data.name || ''}" placeholder="이름" lang="ko" ondblclick="toggleSlotState('${id}')" onfocus="this.select()" oninput="renderCalculations(); saveDataDebounced()">
                                 <input type="text" id="s${id}" value="${data.sec || '0'}" class="ally-march-input" onfocus="this.select()" oninput="this.value=this.value.replace(/[^0-9]/g,''); renderCalculations(); saveDataDebounced()">
                                 <div class="pet-container"><input type="checkbox" tabindex="-1" class="ally-chk" id="chk${id}" ${data.checked ? 'checked' : ''} onchange="toggleAllyPet('${id}')"></div>
                                 <div class="ally-timer" id="a-timer${id}">${data.checked ? '02:00:00' : ''}</div>
                                 ${data.isAdded ? `<button class="del-btn" tabindex="-1" onclick="removeEl('slot-${id}')">x</button>` : `<div class="empty-space"></div>`}`;
            }
            document.getElementById(containerId).appendChild(div);
        }

        function addSlot(isAdded = true, name = '', sec = '0', checked = false, disabled = false, forcedId = null) {
            const id = forcedId || 'id_' + Date.now() + '_' + Math.floor(Math.random()*1000);
            createRow('slots', false, id, { name, sec, checked, isAdded, disabled });
            renderCalculations();
            if(!forcedId) saveDataDebounced();
        }

        function addEnemy(name = '', checked = false, march = '0', rmin = '', rsec = '', utc = '--:--:--', applied = '', disabled = false, forcedId = null) {
            const id = forcedId || 'id_' + Date.now() + '_' + Math.floor(Math.random()*1000);
            createRow('enemy-inputs', true, id, { name, checked, march, rmin, rsec, utc, applied, disabled });
            if(!forcedId) saveDataDebounced();
        }

        function removeEl(id) {
            document.getElementById(id)?.remove();
            const rawId = id.replace(/slot-|enemy-/, '');
            if(id.startsWith('slot-')) delete allyPetEndTimes[rawId];
            else {
                delete enemyPetEndTimes[rawId];
                delete arrivalTimestamps[rawId];
                delete petStartTimestamps[rawId];
                syncTargetFromActiveEnemies();
            }
            renderCalculations();
            saveDataDebounced();
        }

        function toggleAllyPet(id) {
            const chk = document.getElementById('chk' + id);
            const input = document.getElementById('s' + id);
            const t = document.getElementById('a-timer' + id);
            if (chk.checked) {
                applyPetMod(input);
                allyPetEndTimes[id] = getNow() + PET_DURATION;
                if (t) t.innerText = "02:00:00";
            } else {
                revertPetMod(input);
                delete allyPetEndTimes[id];
                if (t) {
                    t.innerText = "";
                    t.classList.remove('warning');
                }
            }
            renderCalculations();
            saveDataDebounced();
        }

        function toggleEnemy(id) {
            const chk = document.getElementById('e-chk'+id), timerEl = document.getElementById('e-timer'+id);
            const input = document.getElementById('e-march'+id);
            if (chk.checked) {
                applyPetMod(input);
                enemyPetEndTimes[id] = getNow() + PET_DURATION;
                petStartTimestamps[id] = getNow();
                timerEl.style.visibility = 'visible';
                timerEl.innerText = "00:00:00";
            } else {
                revertPetMod(input);
                enemyPetEndTimes[id] = 0;
                timerEl.style.visibility = 'hidden';
                timerEl.innerText = "";
                delete petStartTimestamps[id];
            }
            saveDataDebounced();
        }

        function saveAllData() {
            const departEntries = [];
            document.querySelectorAll('#depart-entries .depart-entry').forEach(row => {
                const id = row.id.replace('dep-', '');
                departEntries.push({
                    id,
                    sec: document.getElementById('dep-s' + id)?.value || '0'
                });
            });

            const data = {
                globalTimeOffset,
                waitSeconds,
                targetH: document.getElementById('target-h').value,
                targetM: document.getElementById('target-m').value,
                targetS: document.getElementById('target-s').value,
                departEntries,
                allyPetEndTimes,
                enemyPetEndTimes,
                arrivalTimestamps,
                petStartTimestamps,
                allySlots: [],
                enemySlots: []
            };
            document.querySelectorAll('#slots .slot').forEach(el => {
                const id = el.id.replace('slot-', '');
                const n = document.getElementById('n'+id), s = document.getElementById('s'+id), c = document.getElementById('chk'+id);
                if(n && s && c) data.allySlots.push({ id, name: n.value, sec: s.value, checked: c.checked, isAdded: !!el.querySelector('.del-btn'), disabled: el.classList.contains('disabled') });
            });
            document.querySelectorAll('#enemy-inputs .enemy-item').forEach(el => {
                const id = el.id.replace('enemy-', '');
                const n = document.getElementById('e-n'+id), march = document.getElementById('e-march'+id), rmin = document.getElementById('e-rmin'+id), rsec = document.getElementById('e-rsec'+id), c = document.getElementById('e-chk'+id), utc = document.getElementById('e-utc'+id);
                if(n && march && rmin && rsec && c) data.enemySlots.push({ id, name: n.value, march: march.value, rmin: rmin.value, rsec: rsec.value, checked: c.checked, utc: utc.innerText, applied: utc.dataset.applied, disabled: el.classList.contains('disabled') });
            });
            localStorage.setItem(DATA_KEY, JSON.stringify(data));
        }

        function loadAllData() {
            const raw = localStorage.getItem(DATA_KEY);
            document.getElementById('slots').innerHTML = '';
            document.getElementById('enemy-inputs').innerHTML = '';
            document.getElementById('depart-entries').innerHTML = '';
            try {
                if(!raw) {
                    for(let i=0; i<4; i++) addSlot(false);
                    for(let i=0; i<4; i++) addDepartEntry('0');
                    return;
                }
                const data = JSON.parse(raw);
                globalTimeOffset = data.globalTimeOffset || 0;
                waitSeconds = data.waitSeconds || 0;
                document.getElementById('wait-sec').value = waitSeconds;
                document.getElementById('target-h').value = data.targetH || '';
                document.getElementById('target-m').value = data.targetM || '';
                document.getElementById('target-s').value = data.targetS || '';
                allyPetEndTimes = data.allyPetEndTimes || {};
                enemyPetEndTimes = data.enemyPetEndTimes || {};
                arrivalTimestamps = data.arrivalTimestamps || {};
                petStartTimestamps = data.petStartTimestamps || {};
                (data.allySlots || []).forEach(s => addSlot(s.isAdded, s.name, s.sec, s.checked, s.disabled, s.id));
                if ((data.departEntries || []).length > 0) {
                    data.departEntries.forEach(d => addDepartEntry(d.sec, d.id));
                } else {
                    for(let i=0; i<4; i++) addDepartEntry('0');
                }
                (data.enemySlots || []).forEach(e => addEnemy(e.name, e.checked, e.march, e.rmin, e.rsec, e.utc, e.applied, e.disabled, e.id));
            } catch(e) {
                localStorage.removeItem(DATA_KEY);
                for(let i=0; i<4; i++) addSlot(false);
                for(let i=0; i<4; i++) addDepartEntry('0');
            }
        }

        function update() {
            const now = getNow();
            let changed = false;
            for (let id in arrivalTimestamps) {
                if (now >= arrivalTimestamps[id]) {
                    const utcDisplay = document.getElementById('e-utc' + id);
                    if (utcDisplay) {
                        utcDisplay.innerText = '--:--:--';
                        utcDisplay.classList.remove('active');
                        delete utcDisplay.dataset.applied;
                    }
                    delete arrivalTimestamps[id];
                    changed = true;
                }
            }
            [allyPetEndTimes, enemyPetEndTimes].forEach((obj, idx) => {
                for (let id in obj) {
                    if (obj[id] > 0 && now >= obj[id]) {
                        const chk = document.getElementById((idx===0?'chk':'e-chk') + id);
                        if (chk?.checked) {
                            chk.checked = false;
                            if (idx === 0) {
                                revertPetMod(document.getElementById('s' + id));
                                const at = document.getElementById('a-timer' + id);
                                if (at) { at.innerText = ""; at.classList.remove('warning'); }
                            }
                            if (idx === 1) revertPetMod(document.getElementById('e-march'+id));
                            changed = true;
                        }
                        if(idx===1) {
                            const t = document.getElementById('e-timer'+id);
                            t.style.visibility = 'hidden';
                            t.innerText = "";
                        }
                        delete obj[id];
                    }
                }
            });
            if(changed) saveAllData();

            renderCalculations();

            for (let id in allyPetEndTimes) {
                const t = document.getElementById('a-timer' + id);
                const diff = allyPetEndTimes[id] - now;
                if (t) {
                    if (diff > 0) {
                        t.classList.toggle('warning', diff < 600000);
                        t.innerText = `${pad(Math.floor(diff/3600000))}:${pad(Math.floor((diff%3600000)/60000))}:${pad(Math.floor((diff%60000)/1000))}`;
                    } else {
                        t.innerText = "00:00:00";
                    }
                }
            }

            for(let id in enemyPetEndTimes) {
                const t = document.getElementById('e-timer'+id), diff = enemyPetEndTimes[id] - now;
                if(t && t.style.visibility === 'visible') {
                    if(diff > 0) {
                        const isWarning = diff < 600000;
                        t.classList.toggle('warning', isWarning);
                        t.classList.toggle('faded', !isWarning && petStartTimestamps[id] && (now - petStartTimestamps[id] > 5000));
                        t.innerText = `${pad(Math.floor(diff/3600000))}:${pad(Math.floor((diff%3600000)/60000))}:${pad(Math.floor((diff%60000)/1000))}`;
                    } else t.innerText = "00:00:00";
                }
            }

            requestAnimationFrame(update);
        }

        function copyEta() {
            const text = `📍 도착예정시간 - ${currentCommonEtaStr}`;
            navigator.clipboard.writeText(text).then(() => showToast("ETA 복사 완료!"));
        }

        function copyMarchOnly() {
            const res = Array.from(document.querySelectorAll('#slots .slot')).map(el => {
                const id = el.id.replace('slot-', '');
                if (el.classList.contains('disabled')) return null;
                return { n: document.getElementById('n'+id)?.value.trim(), s: document.getElementById('s'+id)?.value.trim() || "" };
            }).filter(o => o && o.n && o.s && o.s !== "0").map(o => `${o.n}   (${o.s}초)`);
            if(res.length === 0) return showToast("활성화된 데이터가 없습니다");
            navigator.clipboard.writeText(res.join("\n")).then(() => showToast("행군 복사 완료!"));
        }

        function copyEnemyMarchOnly() {
            const res = Array.from(document.querySelectorAll('#enemy-inputs .enemy-item')).map(el => {
                const id = el.id.replace('enemy-', '');
                if (el.classList.contains('disabled')) return null;
                return { n: document.getElementById('e-n'+id)?.value.trim(), s: document.getElementById('e-march'+id)?.value.trim() || "" };
            }).filter(o => o && o.n && o.s && o.s !== "0").map(o => `${o.n}   (${o.s}초)`);
            if(res.length === 0) return showToast("활성화된 데이터가 없습니다");
            navigator.clipboard.writeText(res.join("\n")).then(() => showToast("적 행군 복사 완료!"));
        }
    </script>
</body>
</html>
