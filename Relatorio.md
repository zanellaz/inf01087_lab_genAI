# inf01087_lab_genAI

- nome da ferramenta utilizada: Gemini;
- data de uso: 01/12/2026;
- versão gratuita;

Explique o que sao SLMs
Explique como aplicar SLMs para pessoas sem acesso a IAs mais potentes

As respostas do segundo prompt são mais específicas para a pergunta solicitada

Gere para mim um programa web pequeno que mede quantos cliques por segundo estou fazendo

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Medidor de Cliques por Segundo (CPS)</title>
  <style> 
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --accent: #38bdf8;
      --accent-hover: #0284c7;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .container {
      width: 100%;
      max-width: 520px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.35);
    }

    h1 {
      font-size: 1.4rem;
      margin-bottom: 6px;
      text-align: center;
    }

    .subtitle {
      color: var(--muted);
      font-size: 0.9rem;
      text-align: center;
      margin-bottom: 20px;
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 20px;
    }

    .stat-box {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 10px;
      text-align: center;
    }

    .stat-value {
      font-size: 1.6rem;
      font-weight: 700;
      color: var(--accent);
      font-variant-numeric: tabular-nums;
    }

    .stat-label {
      font-size: 0.78rem;
      color: var(--muted);
      margin-top: 4px;
    }

    #click-area {
      width: 100%;
      height: 220px;
      border: 2px dashed var(--accent);
      border-radius: 14px;
      background: rgba(56, 189, 248, 0.06);
      color: var(--text);
      font-size: 1.15rem;
      font-weight: 600;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 8px;
      user-select: none;
      touch-action: manipulation;
      transition: transform 0.05s ease, background 0.15s ease;
    }

    #click-area:hover {
      background: rgba(56, 189, 248, 0.12);
    }

    #click-area:active {
      transform: scale(0.985);
      background: rgba(56, 189, 248, 0.2);
    }

    .hint {
      font-size: 0.85rem;
      color: var(--muted);
      font-weight: 400;
    }

    .actions {
      margin-top: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .extra-info {
      font-size: 0.85rem;
      color: var(--muted);
      font-variant-numeric: tabular-nums;
    }

    button.reset-btn {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 14px;
      font-size: 0.9rem;
      cursor: pointer;
      transition: background 0.15s ease, border-color 0.15s ease;
    }

    button.reset-btn:hover {
      background: rgba(255, 255, 255, 0.06);
      border-color: var(--muted);
    }

    //apenas css aqui
  </style>
</head>
<body>
  <main class="container">
    <h1>Medidor de Cliques por Segundo</h1>
    <p class="subtitle">Clique repetidamente na área abaixo para medir sua velocidade.</p>

    <section class="stats" aria-label="Estatísticas de cliques">
      <div class="stat-box">
        <div class="stat-value" id="cps-live">0.00</div>
        <div class="stat-label">CPS (últimos 1s)</div>
      </div>
      <div class="stat-box">
        <div class="stat-value" id="cps-avg">0.00</div>
        <div class="stat-label">CPS médio</div>
      </div>
      <div class="stat-box">
        <div class="stat-value" id="total-clicks">0</div>
        <div class="stat-label">Cliques totais</div>
      </div>
    </section>

    <button id="click-area" type="button">
      <span>CLIQUE AQUI</span>
      <span class="hint">O cronômetro inicia no primeiro clique</span>
    </button>

    <div class="actions">
      <div class="extra-info">
        Tempo: <strong id="elapsed">0.0s</strong> · Pico: <strong id="cps-peak">0.00</strong> CPS
      </div>
      <button class="reset-btn" id="reset-btn" type="button">Zerar</button>
    </div> //html aqui
  </main>

  <script>
      // todos os comentarios sao meus!
    const clickArea = document.getElementById("click-area");
    const resetBtn = document.getElementById("reset-btn");

    const cpsLiveEl = document.getElementById("cps-live");
    const cpsAvgEl = document.getElementById("cps-avg");
    const totalClicksEl = document.getElementById("total-clicks");
    const elapsedEl = document.getElementById("elapsed");
    const cpsPeakEl = document.getElementById("cps-peak");
    // pega os elementos html

    let clickTimestamps = [];
    let totalClicks = 0;
    let firstClickTime = null;
    let peakCps = 0;
    let rafId = null;

   // declara variaveis

    function registerClick() {
      const now = performance.now();

      if (firstClickTime === null) {
        firstClickTime = now;
        startLoop();
      }

      totalClicks += 1;
      clickTimestamps.push(now);
      updateUI(now);

      //evento quando clicado
    }

    function updateUI(now) {
      // Remove cliques com mais de 1000ms para calcular o CPS instantâneo
      const oneSecondAgo = now - 1000;
      clickTimestamps = clickTimestamps.filter((t) => t > oneSecondAgo);

      const liveCps = clickTimestamps.length;
      const elapsedSec = firstClickTime !== null ? Math.max((now - firstClickTime) / 1000, 0.05) : 0;
      const avgCps = firstClickTime !== null ? totalClicks / elapsedSec : 0;

      if (liveCps > peakCps) {
        peakCps = liveCps;
      }

      cpsLiveEl.textContent = liveCps.toFixed(2);
      cpsAvgEl.textContent = avgCps.toFixed(2);
      totalClicksEl.textContent = String(totalClicks);
      elapsedEl.textContent = `${(firstClickTime !== null ? (now - firstClickTime) / 1000 : 0).toFixed(1)}s`;
      cpsPeakEl.textContent = peakCps.toFixed(2);

      //modifica os elementos 
    }

    function loop(now) {
      updateUI(now);
      rafId = requestAnimationFrame(loop);
    }

    function startLoop() {
      if (rafId === null) {
        rafId = requestAnimationFrame(loop);
      }
    }

    //eventos de animacoes

    function resetStats() {
      clickTimestamps = [];
      totalClicks = 0;
      firstClickTime = null;
      peakCps = 0;

      if (rafId !== null) {
        cancelAnimationFrame(rafId);
        rafId = null;
      }

      cpsLiveEl.textContent = "0.00";
      cpsAvgEl.textContent = "0.00";
      totalClicksEl.textContent = "0";
      elapsedEl.textContent = "0.0s";
      cpsPeakEl.textContent = "0.00";

      //reseta tudo
    }

    clickArea.addEventListener("pointerdown", (event) => {
      if (event.button !== undefined && event.button !== 0 && event.pointerType === "mouse") {
        return;
      }
      registerClick();
    });

    resetBtn.addEventListener("click", resetStats);

    //adiciona evento de clique
  </script>
</body>
</html>



Agora o segundo prompt


<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CPS Tester</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      max-width: 480px;
      margin: 40px auto;
      padding: 0 16px;
    }
    #click-area {
      width: 100%;
      height: 180px;
      border: 2px solid #333;
      background: #f5f5f5;
      font-size: 1.1rem;
      cursor: pointer;
      user-select: none;
      touch-action: manipulation;
    }
    #click-area:disabled {
      cursor: not-allowed;
      opacity: 0.6;
    }
    .stats {
      margin-top: 16px;
      display: flex;
      gap: 24px;
    }
    #reset-btn {
      margin-top: 16px;
      padding: 8px 14px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <button id="click-area" type="button">Clique aqui para iniciar</button>

  <div class="stats">
    <div>Tempo restante: <strong id="time-left">5.0s</strong></div>
    <div>Cliques: <strong id="clicks-count">0</strong></div>
    <div>CPS: <strong id="cps-result">0.00</strong></div>
  </div>

  <button id="reset-btn" type="button">Reiniciar</button>

  <script>
    const DURATION_MS = 5000;
    const TICK_MS = 50;

    const clickArea = document.getElementById("click-area");
    const resetBtn = document.getElementById("reset-btn");
    const timeLeftEl = document.getElementById("time-left");
    const clicksCountEl = document.getElementById("clicks-count");
    const cpsResultEl = document.getElementById("cps-result");

    const state = {
      status: "idle", // "idle" | "running" | "finished"
      clicks: 0,
      startTime: 0,
      timerId: null,
    };

    function render() {
      const now = performance.now();
      const elapsed = state.status === "running"
        ? Math.min(now - state.startTime, DURATION_MS)
        : state.status === "finished"
          ? DURATION_MS
          : 0;

      const remainingSec = Math.max(0, (DURATION_MS - elapsed) / 1000);
      const elapsedSec = elapsed / 1000;
      const cps = elapsedSec > 0 ? state.clicks / elapsedSec : 0;

      timeLeftEl.textContent = `${remainingSec.toFixed(1)}s`;
      clicksCountEl.textContent = String(state.clicks);
      cpsResultEl.textContent = cps.toFixed(2);

      if (state.status === "idle") {
        clickArea.disabled = false;
        clickArea.textContent = "Clique aqui para iniciar";
      } else if (state.status === "running") {
        clickArea.disabled = false;
        clickArea.textContent = "CLIQUE!";
      } else {
        clickArea.disabled = true;
        clickArea.textContent = `Finalizado — ${cps.toFixed(2)} CPS`;
      }
    }

    function finishTest() {
      clearInterval(state.timerId);
      state.timerId = null;
      state.status = "finished";
      render();
    }

    function startTest() {
      state.status = "running";
      state.clicks = 0;
      state.startTime = performance.now();

      state.timerId = setInterval(() => {
        if (performance.now() - state.startTime >= DURATION_MS) {
          finishTest();
        } else {
          render();
        }
      }, TICK_MS);
    }

    function handlePointerDown(event) {
      // Ignora botão direito ou cliques fora do botão primário do mouse
      if (event.pointerType === "mouse" && event.button !== 0) return;
      if (state.status === "finished") return;

      if (state.status === "idle") {
        startTest();
      }

      state.clicks += 1;
      render();
    }

    function resetTest() {
      clearInterval(state.timerId);
      state.timerId = null;
      state.status = "idle";
      state.clicks = 0;
      state.startTime = 0;
      render();
    }

    clickArea.addEventListener("pointerdown", handlePointerDown);
    resetBtn.addEventListener("click", resetTest);

    render();
  </script>
</body>
</html>

(1) como as respostas diferem? 

O segundo prompt está mais entendível e simples, como eu pedi

(2) O assistente de IA foi fiel ao seu comando? 

Foi fiel, mas no segundo prompt eu queria mais simples ainda.

(3) Você compreendeu a solução proposta pela IA? 

Sim.

(4) Como você verificou se os programas estavam corretos e adequados? 

Analisei o código.