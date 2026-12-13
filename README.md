# Masmelo-en-el-cielo
Aprende jugando

Desarrollador Sergio Rafael Barón Porras


# Masmelo-en-el-cielo
Aprende jugando

Desarrollador Sergio Rafael Barón Porras

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Masmelo en el Cielo</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Inter:wght@500;600;700&display=swap" rel="stylesheet" />
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: 'Fredoka', 'Inter', sans-serif;
      background: linear-gradient(180deg, #38bdf8 0%, #bae6fd 65%, #e0f2fe 100%);
      touch-action: none;
    }

    #game-shell {
      position: relative;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    #game-canvas {
      display: block;
      width: 100%;
      height: 100%;
      cursor: pointer;
    }

    .arcade-btn {
      transition: transform 0.1s ease, box-shadow 0.12s ease, filter 0.12s ease;
    }

    .arcade-btn:active {
      transform: translateY(3px) scale(0.98);
    }

    @keyframes popIn {
      0% { opacity: 0; transform: scale(0.92) translateY(8px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }

    .animate-pop {
      animation: popIn 0.22s cubic-bezier(0.2, 0.9, 0.3, 1) forwards;
    }
  </style>
</head>
<body>
  <!-- Contenedor principal del juego -->
  <div id="game-shell">
    <!-- Lienzo HTML5 Canvas a pantalla completa -->
    <canvas id="game-canvas"></canvas>

    <!-- HUD Superior -->
    <header id="hud" class="pointer-events-none absolute top-0 left-0 right-0 z-20 p-2 sm:p-4 flex flex-col gap-2">
      <div class="max-w-6xl w-full mx-auto flex flex-wrap items-center justify-between gap-2">
        <!-- Vidas, Puntaje y Racha -->
        <div class="pointer-events-auto flex items-center gap-2 sm:gap-3 bg-white/90 backdrop-blur-md border-2 border-sky-200 rounded-2xl px-3 py-1.5 shadow-lg">
          <div id="hud-lives" class="flex items-center gap-0.5 text-lg sm:text-xl" aria-label="Vidas"></div>
          <div class="h-5 w-0.5 bg-slate-200"></div>
          <div class="flex flex-col leading-none">
            <span class="text-[10px] uppercase tracking-wider font-bold text-slate-400">Puntos</span>
            <span id="hud-score" class="text-base sm:text-xl font-bold text-slate-800">0</span>
          </div>
          <div class="h-5 w-0.5 bg-slate-200"></div>
          <div class="flex flex-col leading-none">
            <span class="text-[10px] uppercase tracking-wider font-bold text-amber-500">Racha</span>
            <span id="hud-streak" class="text-base sm:text-xl font-bold text-amber-600">0×</span>
          </div>
        </div>

        <!-- Operación Matemática Actual -->
        <div class="pointer-events-auto order-3 sm:order-2 w-full sm:w-auto flex justify-center">
          <div class="flex items-center gap-2 sm:gap-3 bg-amber-300/95 border-2 border-amber-500 rounded-2xl px-4 sm:px-6 py-1.5 shadow-lg">
            <span id="hud-mode-badge" class="text-xs sm:text-sm font-bold uppercase px-2 py-0.5 rounded-lg bg-amber-500 text-white">
              Todas
            </span>
            <span id="hud-problem" class="text-xl sm:text-3xl font-bold text-slate-900 tracking-wide">
              7 + 5 = ?
            </span>
          </div>
        </div>

        <!-- Controles de Audio y Pausa/Menú -->
        <div class="pointer-events-auto order-2 sm:order-3 flex items-center gap-2">
          <button
            id="btn-mute"
            type="button"
            class="arcade-btn bg-white/90 hover:bg-white border-2 border-sky-200 text-slate-700 rounded-2xl p-2.5 sm:px-3.5 sm:py-2 shadow-lg font-bold text-sm flex items-center gap-1"
            title="Activar o silenciar sonido"
            aria-label="Activar o silenciar sonido"
          >
            <span id="mute-icon">🔊</span>
          </button>
          <button
            id="btn-pause"
            type="button"
            class="arcade-btn bg-white/90 hover:bg-white border-2 border-sky-200 text-slate-700 rounded-2xl px-3 py-2 shadow-lg font-bold text-sm flex items-center gap-1.5"
            aria-label="Pausa o menú"
          >
            <span>⏸️</span>
            <span class="hidden md:inline">Pausa</span>
          </button>
        </div>
      </div>
    </header>

    <!-- Botones Táctiles Grandes en Pantalla (Subir / Impulso / Bajar) -->
    <div id="touch-controls" class="pointer-events-none fixed bottom-3 left-3 right-3 z-20 flex items-end justify-between sm:bottom-5 sm:px-6">
      <!-- Izquierda: Subir y Bajar -->
      <div class="pointer-events-auto flex flex-col gap-2.5 sm:flex-row sm:gap-3">
        <button
          id="btn-up"
          type="button"
          class="arcade-btn w-16 h-16 sm:w-20 sm:h-20 rounded-3xl bg-sky-500/90 hover:bg-sky-400 active:bg-sky-600 text-white border-b-4 border-sky-700 shadow-xl flex flex-col items-center justify-center font-bold"
          aria-label="Subir"
        >
          <span class="text-2xl sm:text-3xl leading-none">▲</span>
          <span class="text-[11px] uppercase tracking-wide mt-0.5">Subir</span>
        </button>

        <button
          id="btn-down"
          type="button"
          class="arcade-btn w-16 h-16 sm:w-20 sm:h-20 rounded-3xl bg-sky-500/90 hover:bg-sky-400 active:bg-sky-600 text-white border-b-4 border-sky-700 shadow-xl flex flex-col items-center justify-center font-bold"
          aria-label="Bajar"
        >
          <span class="text-2xl sm:text-3xl leading-none">▼</span>
          <span class="text-[11px] uppercase tracking-wide mt-0.5">Bajar</span>
        </button>
      </div>

      <!-- Derecha: Impulso hacia adelante -->
      <div class="pointer-events-auto">
        <button
          id="btn-boost"
          type="button"
          class="arcade-btn h-16 sm:h-20 px-5 sm:px-7 rounded-3xl bg-amber-400/95 hover:bg-amber-300 active:bg-amber-500 text-slate-900 border-b-4 border-amber-600 shadow-xl flex flex-col items-center justify-center font-bold"
          aria-label="Impulso"
        >
          <span class="text-xl sm:text-2xl leading-none">⚡</span>
          <span class="text-xs sm:text-sm uppercase tracking-wide mt-0.5">Impulso</span>
        </button>
      </div>
    </div>

    <!-- Modal de Inicio / Configuración -->
    <div id="start-modal" class="fixed inset-0 z-30 bg-sky-950/45 backdrop-blur-sm flex items-center justify-center p-3 sm:p-5 overflow-y-auto">
      <div class="animate-pop max-w-xl w-full bg-white rounded-3xl border-4 border-sky-200 shadow-2xl p-5 sm:p-7 text-slate-800 my-auto">
        <div class="text-center mb-4">
          <div class="inline-flex items-center gap-2 bg-sky-100 text-sky-700 font-bold text-xs sm:text-sm px-3.5 py-1 rounded-full mb-2">
            <span>☁️</span>
            <span>Aventura Matemática en las Nubes</span>
          </div>
          <h1 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
            Masmelo en el Cielo
          </h1>
          <p class="text-sm sm:text-base text-slate-600 mt-1">
            Vuela entre las nubes, toma la moneda con el resultado correcto y esquiva los <span class="font-semibold text-slate-800">masmelos negros</span>.
          </p>
        </div>

        <!-- Selector de Operación -->
        <div class="mb-4">
          <label class="block text-xs sm:text-sm font-bold uppercase tracking-wider text-slate-500 mb-2">
            Elige la operación
          </label>
          <div id="mode-selector" class="grid grid-cols-2 sm:grid-cols-5 gap-2">
            <button type="button" data-mode="all" class="mode-btn arcade-btn py-2.5 px-2 rounded-2xl border-2 font-bold text-sm bg-sky-500 text-white border-sky-600 shadow">
              Todas
            </button>
            <button type="button" data-mode="add" class="mode-btn arcade-btn py-2.5 px-2 rounded-2xl border-2 font-bold text-sm bg-slate-50 text-slate-700 border-slate-200 hover:border-sky-300">
              Sumar (+)
            </button>
            <button type="button" data-mode="sub" class="mode-btn arcade-btn py-2.5 px-2 rounded-2xl border-2 font-bold text-sm bg-slate-50 text-slate-700 border-slate-200 hover:border-sky-300">
              Restar (−)
            </button>
            <button type="button" data-mode="mul" class="mode-btn arcade-btn py-2.5 px-2 rounded-2xl border-2 font-bold text-sm bg-slate-50 text-slate-700 border-slate-200 hover:border-sky-300">
              Multiplicar (×)
            </button>
            <button type="button" data-mode="div" class="mode-btn arcade-btn py-2.5 px-2 rounded-2xl border-2 font-bold text-sm bg-slate-50 text-slate-700 border-slate-200 hover:border-sky-300 col-span-2 sm:col-span-1">
              Dividir (÷)
            </button>
          </div>
        </div>

        <!-- Selector de Dificultad -->
        <div class="mb-5">
          <label class="block text-xs sm:text-sm font-bold uppercase tracking-wider text-slate-500 mb-2">
            Dificultad
          </label>
          <div id="diff-selector" class="grid grid-cols-3 gap-2.5">
            <button type="button" data-diff="easy" class="diff-btn arcade-btn py-2.5 px-3 rounded-2xl border-2 font-bold text-sm bg-emerald-500 text-white border-emerald-600 shadow">
              🌱 Fácil
            </button>
            <button type="button" data-diff="medium" class="diff-btn arcade-btn py-2.5 px-3 rounded-2xl border-2 font-bold text-sm bg-slate-50 text-slate-700 border-slate-200 hover:border-emerald-300">
              ⚡ Medio
            </button>
            <button type="button" data-diff="hard" class="diff-btn arcade-btn py-2.5 px-3 rounded-2xl border-2 font-bold text-sm bg-slate-50 text-slate-700 border-slate-200 hover:border-emerald-300">
              🔥 Difícil
            </button>
          </div>
        </div>

        <!-- Reglas rápidas -->
        <div class="bg-sky-50 border border-sky-200 rounded-2xl p-3 mb-5 text-xs sm:text-sm text-slate-700 grid grid-cols-1 sm:grid-cols-3 gap-2">
          <div class="flex items-center gap-2">
            <span class="text-lg">🪙</span>
            <span><b>Respuesta exacta:</b> +puntos y racha</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-lg">🖤</span>
            <span><b>Masmelo negro:</b> −1 vida</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-lg">🎮</span>
            <span><b>Controles:</b> Táctil, ratón o ↑↓ / W-S</span>
          </div>
        </div>

        <button
          id="btn-start"
          type="button"
          class="arcade-btn w-full py-3.5 px-6 rounded-2xl bg-gradient-to-b from-emerald-400 to-emerald-600 hover:from-emerald-300 hover:to-emerald-500 text-white font-bold text-xl border-b-4 border-emerald-800 shadow-xl"
        >
          ¡Despegar con Masmelo!
        </button>
      </div>
    </div>

    <!-- Modal de Pausa -->
    <div id="pause-modal" class="hidden fixed inset-0 z-30 bg-slate-950/50 backdrop-blur-sm flex items-center justify-center p-4">
      <div class="animate-pop max-w-sm w-full bg-white rounded-3xl border-4 border-sky-200 shadow-2xl p-6 text-center">
        <div class="text-4xl mb-2">☁️⏸️</div>
        <h2 class="text-2xl font-bold text-slate-900 mb-1">Juego en pausa</h2>
        <p class="text-sm text-slate-600 mb-5">Masmelo está descansando sobre una nube esponjosa.</p>
        <div class="flex flex-col gap-2.5">
          <button
            id="btn-resume"
            type="button"
            class="arcade-btn w-full py-3 rounded-2xl bg-emerald-500 hover:bg-emerald-400 text-white font-bold text-lg border-b-4 border-emerald-700"
          >
            Continuar volando
          </button>
          <button
            id="btn-to-menu"
            type="button"
            class="arcade-btn w-full py-2.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-base border-2 border-slate-200"
          >
            Cambiar modo o dificultad
          </button>
        </div>
      </div>
    </div>

    <!-- Modal de Game Over -->
    <div id="gameover-modal" class="hidden fixed inset-0 z-30 bg-slate-950/55 backdrop-blur-sm flex items-center justify-center p-4">
      <div class="animate-pop max-w-md w-full bg-white rounded-3xl border-4 border-amber-300 shadow-2xl p-6 text-center">
        <div class="text-4xl mb-1">🏁</div>
        <h2 class="text-3xl font-bold text-slate-900">¡Fin del vuelo!</h2>
        <p class="text-sm text-slate-500 mb-4">¡Gran entrenamiento matemático con Masmelo!</p>

        <div class="grid grid-cols-2 gap-3 mb-4">
          <div class="bg-sky-50 border-2 border-sky-100 rounded-2xl p-3">
            <div class="text-xs font-bold uppercase text-sky-600">Puntaje Final</div>
            <div id="go-score" class="text-2xl sm:text-3xl font-bold text-slate-900">0</div>
          </div>
          <div class="bg-amber-50 border-2 border-amber-200 rounded-2xl p-3">
            <div class="text-xs font-bold uppercase text-amber-600">Mejor Puntaje</div>
            <div id="go-best" class="text-2xl sm:text-3xl font-bold text-amber-700">0</div>
          </div>
        </div>

        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 mb-5 text-sm text-slate-700 space-y-1.5">
          <div class="flex justify-between">
            <span>Precisión en respuestas:</span>
            <strong id="go-accuracy" class="text-slate-900">0%</strong>
          </div>
          <div class="flex justify-between">
            <span>Aciertos / Intentos:</span>
            <strong id="go-ratio" class="text-slate-900">0 / 0</strong>
          </div>
          <div class="flex justify-between">
            <span>Mejor racha:</span>
            <strong id="go-best-streak" class="text-amber-600">0×</strong>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row gap-2.5">
          <button
            id="btn-retry"
            type="button"
            class="arcade-btn flex-1 py-3 px-4 rounded-2xl bg-gradient-to-b from-emerald-400 to-emerald-600 hover:from-emerald-300 hover:to-emerald-500 text-white font-bold text-lg border-b-4 border-emerald-800 shadow-lg"
          >
            Jugar de nuevo
          </button>
          <button
            id="btn-go-menu"
            type="button"
            class="arcade-btn py-3 px-4 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-base border-2 border-slate-200"
          >
            Menú
          </button>
        </div>
      </div>
    </div>
  </div>

  <script>
    /**
     * Masmelo en el Cielo
     * Juego arcade educativo en HTML5 Canvas sin dependencias externas de audio/imágenes.
     */
    (() => {
      // =========================================================================
      // 1. SISTEMA DE SONIDO CON WEB AUDIO API (SIN ARCHIVOS EXTERNOS)
      // =========================================================================
      class SoundEngine {
        constructor() {
          this.ctx = null;
          this.muted = false;
        }

        ensureContext() {
          if (this.muted) return null;
          try {
            if (!this.ctx) {
              const AudioCtx = window.AudioContext || window.webkitAudioContext;
              if (AudioCtx) {
                this.ctx = new AudioCtx();
              }
            }
            if (this.ctx && this.ctx.state === 'suspended') {
              this.ctx.resume().catch(() => {});
            }
          } catch (_) {
            return null;
          }
          return this.ctx;
        }

        toggleMute() {
          this.muted = !this.muted;
          return this.muted;
        }

        playCoin() {
          const ctx = this.ensureContext();
          if (!ctx) return;
          const now = ctx.currentTime;
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(784, now);
          osc.frequency.exponentialRampToValueAtTime(1174.66, now + 0.09);
          gain.gain.setValueAtTime(0.14, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now);
          osc.stop(now + 0.13);
        }

        playRightAnswer(streak = 1) {
          const ctx = this.ensureContext();
          if (!ctx) return;
          const now = ctx.currentTime;
          const pitchBoost = Math.min(streak * 25, 220);
          const notes = [523.25 + pitchBoost, 659.25 + pitchBoost, 783.99 + pitchBoost];
          notes.forEach((freq, idx) => {
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.type = 'triangle';
            const t = now + idx * 0.065;
            osc.frequency.setValueAtTime(freq, t);
            gain.gain.setValueAtTime(0.16, t);
            gain.gain.exponentialRampToValueAtTime(0.001, t + 0.18);
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.start(t);
            osc.stop(t + 0.19);
          });
        }

        playWrongOrHit() {
          const ctx = this.ensureContext();
          if (!ctx) return;
          const now = ctx.currentTime;
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(210, now);
          osc.frequency.exponentialRampToValueAtTime(72, now + 0.24);
          gain.gain.setValueAtTime(0.18, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now);
          osc.stop(now + 0.27);
        }

        playGameOver() {
          const ctx = this.ensureContext();
          if (!ctx) return;
          const now = ctx.currentTime;
          const notes = [392.0, 349.23, 329.63, 261.63];
          notes.forEach((freq, idx) => {
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.type = 'triangle';
            const t = now + idx * 0.14;
            osc.frequency.setValueAtTime(freq, t);
            gain.gain.setValueAtTime(0.16, t);
            gain.gain.exponentialRampToValueAtTime(0.001, t + 0.24);
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.start(t);
            osc.stop(t + 0.25);
          });
        }
      }

      const sound = new SoundEngine();

      // =========================================================================
      // 2. GENERADOR DE PROBLEMAS MATEMÁTICOS Y DISTRACTORES
      // =========================================================================
      const MODE_LABELS = {
        all: 'Todas',
        add: 'Sumar (+)',
        sub: 'Restar (−)',
        mul: 'Multiplicar (×)',
        div: 'Dividir (÷)'
      };

      function randInt(min, max) {
        return Math.floor(Math.random() * (max - min + 1)) + min;
      }

      function pickRandom(arr) {
        return arr[Math.floor(Math.random() * arr.length)];
      }

      function generateMathProblem(mode, difficulty) {
        const activeMode = mode === 'all' ? pickRandom(['add', 'sub', 'mul', 'div']) : mode;

        if (activeMode === 'add') {
          let a, b;
          if (difficulty === 'easy') {
            a = randInt(1, 10);
            b = randInt(1, 10);
          } else if (difficulty === 'medium') {
            a = randInt(10, 35);
            b = randInt(5, 25);
          } else {
            a = randInt(25, 95);
            b = randInt(15, 75);
          }
          return {
            op: 'add',
            text: `${a} + ${b} = ?`,
            answer: a + b
          };
        }

        if (activeMode === 'sub') {
          let a, b;
          if (difficulty === 'easy') {
            a = randInt(3, 18);
            b = randInt(1, a);
          } else if (difficulty === 'medium') {
            a = randInt(15, 50);
            b = randInt(1, a);
          } else {
            a = randInt(30, 120);
            b = randInt(5, 95);
          }
          return {
            op: 'sub',
            text: `${a} − ${b} = ?`,
            answer: a - b
          };
        }

        if (activeMode === 'mul') {
          let a, b;
          if (difficulty === 'easy') {
            a = randInt(2, 6);
            b = randInt(2, 6);
          } else if (difficulty === 'medium') {
            a = randInt(3, 10);
            b = randInt(2, 10);
          } else {
            a = randInt(6, 14);
            b = randInt(4, 12);
          }
          return {
            op: 'mul',
            text: `${a} × ${b} = ?`,
            answer: a * b
          };
        }

        let divisor, quotient;
        if (difficulty === 'easy') {
          divisor = randInt(2, 6);
          quotient = randInt(1, 8);
        } else if (difficulty === 'medium') {
          divisor = randInt(2, 10);
          quotient = randInt(2, 10);
        } else {
          divisor = randInt(3, 12);
          quotient = randInt(3, 15);
        }
        const dividend = divisor * quotient;
        return {
          op: 'div',
          text: `${dividend} ÷ ${divisor} = ?`,
          answer: quotient
        };
      }

      function buildCoinValues(answer, difficulty, count = 4) {
        const values = [answer];
        const offsets =
          difficulty === 'easy'
            ? [-3, -2, -1, 1, 2, 3, 4]
            : difficulty === 'medium'
            ? [-6, -4, -2, -1, 1, 2, 4, 6]
            : [-10, -6, -3, -2, 2, 3, 6, 10];

        const minAllowed = difficulty === 'hard' && answer < 0 ? answer - 15 : 0;

        let safety = 0;
        while (values.length < count && safety < 80) {
          safety++;
          const delta = pickRandom(offsets);
          const candidate = answer + delta;
          if (candidate >= minAllowed && !values.includes(candidate)) {
            values.push(candidate);
          }
        }

        while (values.length < count) {
          const fallback = Math.max(0, answer + values.length * 2 + 1);
          if (!values.includes(fallback)) {
            values.push(fallback);
          } else {
            values.push(fallback + safety++);
          }
        }

        for (let i = values.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [values[i], values[j]] = [values[j], values[i]];
        }
        return values;
      }

      // =========================================================================
      // 3. REFERENCIAS DEL DOM Y ESTADO DEL JUEGO
      // =========================================================================
      const canvas = document.getElementById('game-canvas');
      const ctx = canvas.getContext('2d');

      const hudLives = document.getElementById('hud-lives');
      const hudScore = document.getElementById('hud-score');
      const hudStreak = document.getElementById('hud-streak');
      const hudModeBadge = document.getElementById('hud-mode-badge');
      const hudProblem = document.getElementById('hud-problem');
      const muteIcon = document.getElementById('mute-icon');

      const startModal = document.getElementById('start-modal');
      const pauseModal = document.getElementById('pause-modal');
      const gameoverModal = document.getElementById('gameover-modal');

      const goScore = document.getElementById('go-score');
      const goBest = document.getElementById('go-best');
      const goAccuracy = document.getElementById('go-accuracy');
      const goRatio = document.getElementById('go-ratio');
      const goBestStreak = document.getElementById('go-best-streak');

      const BEST_SCORE_KEY = 'masmelo_en_el_cielo_best_score_v1';

      function loadBestScore() {
        try {
          return Number(localStorage.getItem(BEST_SCORE_KEY) || 0);
        } catch (_) {
          return 0;
        }
      }

      function saveBestScore(value) {
        try {
          localStorage.setItem(BEST_SCORE_KEY, String(value));
        } catch (_) {
          // Ignorar errores de almacenamiento privado
        }
      }

      const state = {
        phase: 'menu',
        mode: 'all',
        difficulty: 'easy',
        score: 0,
        bestScore: loadBestScore(),
        lives: 3,
        maxLives: 3,
        streak: 0,
        bestStreak: 0,
        correctAnswers: 0,
        totalAttempts: 0,
        time: 0,
        width: 0,
        height: 0,
        dpr: 1,
        invulnTimer: 0,
        boostTimer: 0,
        screenShake: 0,
        coinSpawnTimer: 0,
        hazardSpawnTimer: 1.2,
        problem: { op: 'add', text: '7 + 5 = ?', answer: 12 }
      };

      const player = {
        x: 130,
        y: 260,
        vy: 0,
        radius: 28,
        tilt: 0
      };

      const input = {
        up: false,
        down: false,
        boost: false,
        pointerActive: false,
        pointerTargetY: null
      };

      let clouds = [];
      let coins = [];
      let hazards = [];
      let particles = [];
      let floatingTexts = [];
      let lastTimestamp = 0;

      // =========================================================================
      // 4. AJUSTE DE PANTALLA Y LÍMITES DE VUELO
      // =========================================================================
      function resizeCanvas() {
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        const w = Math.max(320, window.innerWidth);
        const h = Math.max(320, window.innerHeight);

        state.dpr = dpr;
        state.width = w;
        state.height = h;

        canvas.width = Math.floor(w * dpr);
        canvas.height = Math.floor(h * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

        player.x = Math.max(76, Math.min(w * 0.22, 180));
        if (!player.y) {
          player.y = h * 0.52;
        }
        const bounds = getPlayableBounds();
        player.y = Math.max(bounds.top + player.radius, Math.min(bounds.bottom - player.radius, player.y));
      }

      function getPlayableBounds() {
        const top = state.width < 640 ? 112 : 86;
        const bottom = state.height - (state.width < 640 ? 104 : 96);
        return {
          top,
          bottom: Math.max(top + 80, bottom)
        };
      }

      // =========================================================================
      // 5. INTERFAZ, ESTADOS Y GENERACIÓN DE OLEADAS
      // =========================================================================
      function renderHud() {
        let heartsHtml = '';
        for (let i = 0; i < state.maxLives; i++) {
          heartsHtml += i < state.lives ? '❤️' : '🤍';
        }
        hudLives.innerHTML = heartsHtml;
        hudScore.textContent = state.score.toLocaleString('es-ES');
        hudStreak.textContent = `${state.streak}×`;
        hudModeBadge.textContent = MODE_LABELS[state.mode] || 'Todas';
        hudProblem.textContent = state.problem ? state.problem.text : '7 + 5 = ?';
      }

      function setPhase(nextPhase) {
        state.phase = nextPhase;
        startModal.classList.toggle('hidden', nextPhase !== 'menu');
        pauseModal.classList.toggle('hidden', nextPhase !== 'paused');
        gameoverModal.classList.toggle('hidden', nextPhase !== 'gameover');

        if (nextPhase !== 'playing') {
          input.up = false;
          input.down = false;
          input.boost = false;
          input.pointerActive = false;
          input.pointerTargetY = null;
        }
      }

      function initClouds() {
        clouds = [];
        const count = Math.max(7, Math.floor(state.width / 170));
        for (let i = 0; i < count; i++) {
          clouds.push({
            x: (state.width / count) * i + randInt(-30, 40),
            y: randInt(40, Math.max(120, state.height - 60)),
            scale: 0.65 + Math.random() * 0.85,
            speed: 24 + Math.random() * 42,
            layer: i % 2 === 0 ? 'back' : 'front',
            opacity: i % 2 === 0 ? 0.55 : 0.88
          });
        }
      }

      function spawnCoinWave() {
        const bounds = getPlayableBounds();
        const span = Math.max(120, bounds.bottom - bounds.top - 56);
        const count = state.width < 520 ? 3 : 4;
        const values = buildCoinValues(state.problem.answer, state.difficulty, count);
        const coinRadius = state.width < 520 ? 24 : 27;

        const lanes = [];
        for (let i = 0; i < count; i++) {
          const baseFrac = (i + 0.5) / count;
          const jitter = ((Math.random() - 0.5) * 0.5) / count;
          const clampedFrac = Math.max(0.08, Math.min(0.92, baseFrac + jitter));
          lanes.push(bounds.top + 28 + clampedFrac * span);
        }

        for (let i = lanes.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [lanes[i], lanes[j]] = [lanes[j], lanes[i]];
        }

        const baseSpeed = getBaseScrollSpeed();
        values.forEach((val, idx) => {
          coins.push({
            x: state.width + 60 + idx * (state.width < 520 ? 115 : 130),
            y: lanes[idx],
            baseY: lanes[idx],
            radius: coinRadius,
            value: val,
            isCorrect: val === state.problem.answer,
            speed: baseSpeed * (0.95 + Math.random() * 0.12),
            bobPhase: Math.random() * Math.PI * 2
          });
        });
      }

      function nextProblemAndWave() {
        state.problem = generateMathProblem(state.mode, state.difficulty);
        renderHud();
        coins = [];
        spawnCoinWave();
        state.coinSpawnTimer = 5.2;
      }

      function spawnBlackMasmelo() {
        const bounds = getPlayableBounds();
        const radius = state.width < 520 ? 24 : 28;
        const y = randInt(bounds.top + radius + 8, Math.max(bounds.top + radius + 12, bounds.bottom - radius - 8));
        const baseSpeed = getBaseScrollSpeed();

        hazards.push({
          x: state.width + radius + 24,
          y,
          baseY: y,
          radius,
          speed: baseSpeed * (1.06 + Math.random() * 0.25),
          oscillateAmp: state.difficulty === 'easy' ? 0 : randInt(10, 26),
          oscillateFreq: 1.8 + Math.random() * 1.4,
          phase: Math.random() * Math.PI * 2,
          spin: (Math.random() - 0.5) * 1.4,
          angle: 0
        });
      }

      function getBaseScrollSpeed() {
        const diffFactor =
          state.difficulty === 'easy' ? 1.0 : state.difficulty === 'medium' ? 1.24 : 1.48;
        const streakBonus = Math.min(state.streak * 4, 95);
        const boostFactor = state.boostTimer > 0 ? 1.55 : 1.0;
        return (155 + streakBonus) * diffFactor * boostFactor;
      }

      function startNewGame() {
        sound.ensureContext();
        resizeCanvas();
        const bounds = getPlayableBounds();

        state.score = 0;
        state.lives = state.maxLives;
        state.streak = 0;
        state.bestStreak = 0;
        state.correctAnswers = 0;
        state.totalAttempts = 0;
        state.time = 0;
        state.invulnTimer = 0;
        state.boostTimer = 0;
        state.screenShake = 0;
        state.hazardSpawnTimer = 1.1;

        player.y = (bounds.top + bounds.bottom) * 0.5;
        player.vy = 0;
        player.tilt = 0;

        hazards = [];
        particles = [];
        floatingTexts = [];
        initClouds();
        nextProblemAndWave();
        renderHud();
        setPhase('playing');
      }

      function triggerGameOver() {
        if (state.phase === 'gameover') return;
        setPhase('gameover');
        sound.playGameOver();

        if (state.score > state.bestScore) {
          state.bestScore = state.score;
          saveBestScore(state.bestScore);
        }

        const accuracy =
          state.totalAttempts > 0
            ? Math.round((state.correctAnswers / state.totalAttempts) * 100)
            : 0;

        goScore.textContent = state.score.toLocaleString('es-ES');
        goBest.textContent = state.bestScore.toLocaleString('es-ES');
        goAccuracy.textContent = `${accuracy}%`;
        goRatio.textContent = `${state.correctAnswers} / ${state.totalAttempts}`;
        goBestStreak.textContent = `${state.bestStreak}×`;
      }

      // =========================================================================
      // 6. EFECTOS VISUALES (PARTÍCULAS Y TEXTOS FLOTANTES)
      // =========================================================================
      function spawnBurst(x, y, colors, count = 16) {
        for (let i = 0; i < count; i++) {
          const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.4;
          const speed = 60 + Math.random() * 170;
          particles.push({
            x,
            y,
            vx: Math.cos(angle) * speed,
            vy: Math.sin(angle) * speed,
            size: 4 + Math.random() * 5,
            color: pickRandom(colors),
            alpha: 1,
            life: 0.45 + Math.random() * 0.25
          });
        }
      }

      function addFloatingText(x, y, text, color = '#0f172a') {
        floatingTexts.push({
          x,
          y,
          vy: -58,
          text,
          color,
          alpha: 1,
          life: 0.9
        });
      }

      // =========================================================================
      // 7. ACTUALIZACIÓN DE FÍSICA, COLISIONES Y BUCLE PRINCIPAL
      // =========================================================================
      function update(dt) {
        state.time += dt;

        for (const c of clouds) {
          const boostMult = state.phase === 'playing' && state.boostTimer > 0 ? 1.55 : 1;
          c.x -= c.speed * boostMult * dt;
          if (c.x < -160) {
            c.x = state.width + 130;
            c.y = randInt(35, Math.max(120, state.height - 60));
          }
        }

        if (state.phase !== 'playing') {
          const bounds = getPlayableBounds();
          const centerY = (bounds.top + bounds.bottom) * 0.5;
          player.y = centerY + Math.sin(state.time * 2.6) * 14;
          player.tilt = Math.cos(state.time * 2.6) * 0.08;
          return;
        }

        if (state.invulnTimer > 0) state.invulnTimer = Math.max(0, state.invulnTimer - dt);
        if (state.boostTimer > 0) state.boostTimer = Math.max(0, state.boostTimer - dt);
        if (state.screenShake > 0) state.screenShake = Math.max(0, state.screenShake - dt * 28);

        const accelY = 2350;
        const maxSpeedY = 440;

        if (input.pointerActive && input.pointerTargetY !== null) {
          const diff = input.pointerTargetY - player.y;
          player.vy = Math.max(-maxSpeedY, Math.min(maxSpeedY, diff * 8.5));
          player.y += player.vy * dt;
        } else {
          let dirY = 0;
          if (input.up) dirY -= 1;
          if (input.down) dirY += 1;

          if (dirY !== 0) {
            player.vy += dirY * accelY * dt;
            player.vy = Math.max(-maxSpeedY, Math.min(maxSpeedY, player.vy));
          } else {
            player.vy *= Math.pow(0.0015, dt);
            if (Math.abs(player.vy) < 4) player.vy = 0;
          }
          player.y += player.vy * dt;
        }

        const { top, bottom } = getPlayableBounds();
        player.y = Math.max(top + player.radius, Math.min(bottom - player.radius, player.y));
        const targetTilt = Math.max(-0.35, Math.min(0.35, player.vy / 950));
        player.tilt += (targetTilt - player.tilt) * Math.min(1, dt * 14);

        state.coinSpawnTimer -= dt;
        if (coins.length === 0 || state.coinSpawnTimer <= 0) {
          spawnCoinWave();
          state.coinSpawnTimer = 5.4;
        }

        state.hazardSpawnTimer -= dt;
        if (state.hazardSpawnTimer <= 0) {
          spawnBlackMasmelo();
          const baseInterval =
            state.difficulty === 'easy' ? 1.85 : state.difficulty === 'medium' ? 1.35 : 1.0;
          state.hazardSpawnTimer = Math.max(0.65, baseInterval + (Math.random() - 0.5) * 0.45);
        }

        for (let i = coins.length - 1; i >= 0; i--) {
          const coin = coins[i];
          const boostMult = state.boostTimer > 0 ? 1.45 : 1;
          coin.x -= coin.speed * boostMult * dt;
          coin.y = coin.baseY + Math.sin(state.time * 3.4 + coin.bobPhase) * 7;

          const dx = player.x - coin.x;
          const dy = player.y - coin.y;
          const dist = Math.hypot(dx, dy);

          if (dist < player.radius + coin.radius - 2) {
            state.totalAttempts++;
            if (coin.isCorrect) {
              state.correctAnswers++;
              state.streak++;
              if (state.streak > state.bestStreak) {
                state.bestStreak = state.streak;
              }
              const multiplier = 1 + Math.floor(state.streak / 3);
              const pointsEarned = 100 * multiplier;
              state.score += pointsEarned;

              sound.playCoin();
              sound.playRightAnswer(state.streak);
              spawnBurst(coin.x, coin.y, ['#fbbf24', '#fde047', '#34d399', '#38bdf8'], 22);
              addFloatingText(coin.x, coin.y - 12, `+${pointsEarned}`, '#047857');
              renderHud();

              nextProblemAndWave();
              break;
            } else {
              state.streak = 0;
              state.lives = Math.max(0, state.lives - 1);
              state.invulnTimer = 1.0;
              state.screenShake = 9;

              sound.playWrongOrHit();
              spawnBurst(coin.x, coin.y, ['#f87171', '#fca5a5', '#cbd5e1'], 14);
              addFloatingText(coin.x, coin.y - 12, `${coin.value} ✗`, '#b91c1c');
              coins.splice(i, 1);
              renderHud();

              if (state.lives <= 0) {
                triggerGameOver();
                return;
              }
              continue;
            }
          }

          if (coin.x < -coin.radius - 50) {
            coins.splice(i, 1);
          }
        }

        for (let i = hazards.length - 1; i >= 0; i--) {
          const h = hazards[i];
          const boostMult = state.boostTimer > 0 ? 1.45 : 1;
          h.x -= h.speed * boostMult * dt;
          h.angle += h.spin * dt;
          if (h.oscillateAmp > 0) {
            h.y = h.baseY + Math.sin(state.time * h.oscillateFreq + h.phase) * h.oscillateAmp;
            h.y = Math.max(top + h.radius, Math.min(bottom - h.radius, h.y));
          }

          if (state.invulnTimer <= 0) {
            const dist = Math.hypot(player.x - h.x, player.y - h.y);
            if (dist < player.radius + h.radius - 5) {
              hazards.splice(i, 1);
              state.streak = 0;
              state.lives = Math.max(0, state.lives - 1);
              state.invulnTimer = 1.35;
              state.screenShake = 12;

              sound.playWrongOrHit();
              spawnBurst(h.x, h.y, ['#1e293b', '#475569', '#f87171'], 18);
              addFloatingText(h.x, h.y - 14, '¡Auch! −1 ❤️', '#dc2626');
              renderHud();

              if (state.lives <= 0) {
                triggerGameOver();
                return;
              }
              continue;
            }
          }

          if (h.x < -h.radius - 50) {
            hazards.splice(i, 1);
          }
        }

        for (let i = particles.length - 1; i >= 0; i--) {
          const p = particles[i];
          p.x += p.vx * dt;
          p.y += p.vy * dt;
          p.vy += 260 * dt;
          p.life -= dt;
          p.alpha = Math.max(0, p.life / 0.65);
          if (p.life <= 0) {
            particles.splice(i, 1);
          }
        }

        for (let i = floatingTexts.length - 1; i >= 0; i--) {
          const ft = floatingTexts[i];
          ft.y += ft.vy * dt;
          ft.life -= dt;
          ft.alpha = Math.max(0, ft.life / 0.9);
          if (ft.life <= 0) {
            floatingTexts.splice(i, 1);
          }
        }
      }

      // =========================================================================
      // 8. DIBUJO EN CANVAS (CIELO, NUBES, MONEDAS, MASMELOS NEGROS Y MASMELO)
      // =========================================================================
      function drawCloud(cloud) {
        ctx.save();
        ctx.translate(cloud.x, cloud.y);
        ctx.scale(cloud.scale, cloud.scale);
        ctx.globalAlpha = cloud.opacity;

        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        ctx.arc(0, 0, 28, 0, Math.PI * 2);
        ctx.arc(24, -6, 34, 0, Math.PI * 2);
        ctx.arc(54, 0, 26, 0, Math.PI * 2);
        ctx.arc(-22, 5, 22, 0, Math.PI * 2);
        ctx.roundRect(-24, 2, 80, 24, 12);
        ctx.fill();

        ctx.restore();
      }

      function drawCoin(coin) {
        ctx.save();
        ctx.translate(coin.x, coin.y);

        const r = coin.radius;
        ctx.fillStyle = 'rgba(15, 23, 42, 0.14)';
        ctx.beginPath();
        ctx.ellipse(0, r + 6, r * 0.72, 5, 0, 0, Math.PI * 2);
        ctx.fill();

        const grad = ctx.createRadialGradient(-r * 0.3, -r * 0.3, r * 0.15, 0, 0, r);
        grad.addColorStop(0, '#fef08a');
        grad.addColorStop(0.55, '#facc15');
        grad.addColorStop(1, '#d97706');

        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.arc(0, 0, r, 0, Math.PI * 2);
        ctx.fill();

        ctx.lineWidth = 3;
        ctx.strokeStyle = '#b45309';
        ctx.stroke();

        ctx.lineWidth = 1.5;
        ctx.strokeStyle = 'rgba(255, 255, 255, 0.75)';
        ctx.beginPath();
        ctx.arc(0, 0, r - 4.5, 0, Math.PI * 2);
        ctx.stroke();

        const label = String(coin.value);
        const fontSize = label.length >= 3 ? r * 0.72 : r * 0.88;
        ctx.fillStyle = '#451a03';
        ctx.font = `700 ${Math.round(fontSize)}px Fredoka, Inter, sans-serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(label, 0, 1);

        ctx.restore();
      }

      function drawBlackMasmelo(h) {
        ctx.save();
        ctx.translate(h.x, h.y);
        ctx.rotate(h.angle);

        const r = h.radius;

        ctx.fillStyle = 'rgba(239, 68, 68, 0.18)';
        ctx.beginPath();
        ctx.arc(0, 0, r + 6, 0, Math.PI * 2);
        ctx.fill();

        const grad = ctx.createLinearGradient(0, -r, 0, r);
        grad.addColorStop(0, '#334155');
        grad.addColorStop(0.6, '#1e293b');
        grad.addColorStop(1, '#090d16');

        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.roundRect(-r * 0.92, -r * 0.92, r * 1.84, r * 1.84, r * 0.55);
        ctx.fill();

        ctx.lineWidth = 2.5;
        ctx.strokeStyle = '#020617';
        ctx.stroke();

        ctx.strokeStyle = '#ef4444';
        ctx.lineWidth = 2.6;
        ctx.lineCap = 'round';

        ctx.beginPath();
        ctx.moveTo(-r * 0.48, -r * 0.25);
        ctx.lineTo(-r * 0.16, -r * 0.04);
        ctx.moveTo(-r * 0.48, -r * 0.04);
        ctx.lineTo(-r * 0.16, -r * 0.25);
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(r * 0.16, -r * 0.25);
        ctx.lineTo(r * 0.48, -r * 0.04);
        ctx.moveTo(r * 0.16, -r * 0.04);
        ctx.lineTo(r * 0.48, -r * 0.25);
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(0, r * 0.42, r * 0.28, Math.PI * 1.15, Math.PI * 1.85);
        ctx.stroke();

        ctx.restore();
      }

      function drawPlayer() {
        if (state.invulnTimer > 0 && Math.floor(state.time * 18) % 2 === 0) {
          return;
        }

        ctx.save();
        ctx.translate(player.x, player.y);
        ctx.rotate(player.tilt);

        const r = player.radius;

        if (state.boostTimer > 0) {
          ctx.fillStyle = 'rgba(251, 191, 36, 0.55)';
          ctx.beginPath();
          ctx.ellipse(-r * 1.2, 0, r * 0.75, r * 0.35, 0, 0, Math.PI * 2);
          ctx.fill();
        }

        const limbSwing = Math.sin(state.time * 12) * 4;
        ctx.fillStyle = '#e2e8f0';
        ctx.strokeStyle = '#94a3b8';
        ctx.lineWidth = 2;

        ctx.beginPath();
        ctx.roundRect(r * 0.55, -2 + limbSwing * 0.5, 13, 9, 4.5);
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.roundRect(-r * 0.45, r * 0.78 - limbSwing * 0.3, 10, 10, 4);
        ctx.roundRect(r * 0.12, r * 0.78 + limbSwing * 0.3, 10, 10, 4);
        ctx.fill();
        ctx.stroke();

        const bodyGrad = ctx.createLinearGradient(0, -r, 0, r);
        bodyGrad.addColorStop(0, '#ffffff');
        bodyGrad.addColorStop(0.65, '#f8fafc');
        bodyGrad.addColorStop(1, '#e2e8f0');

        ctx.fillStyle = bodyGrad;
        ctx.beginPath();
        ctx.roundRect(-r * 0.95, -r * 0.92, r * 1.9, r * 1.84, r * 0.68);
        ctx.fill();

        ctx.lineWidth = 2.6;
        ctx.strokeStyle = '#cbd5e1';
        ctx.stroke();

        ctx.fillStyle = 'rgba(251, 113, 133, 0.45)';
        ctx.beginPath();
        ctx.ellipse(-r * 0.48, r * 0.18, 6.5, 4, 0, 0, Math.PI * 2);
        ctx.ellipse(r * 0.48, r * 0.18, 6.5, 4, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#0f172a';
        ctx.beginPath();
        ctx.arc(-r * 0.24, -r * 0.08, 4.3, 0, Math.PI * 2);
        ctx.arc(r * 0.34, -r * 0.08, 4.3, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        ctx.arc(-r * 0.28, -r * 0.15, 1.6, 0, Math.PI * 2);
        ctx.arc(r * 0.3, -r * 0.15, 1.6, 0, Math.PI * 2);
        ctx.fill();

        ctx.strokeStyle = '#0f172a';
        ctx.lineWidth = 2.2;
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.arc(r * 0.05, r * 0.14, 5.5, 0.15 * Math.PI, 0.85 * Math.PI);
        ctx.stroke();

        ctx.restore();
      }

      function render() {
        ctx.save();

        if (state.screenShake > 0) {
          const sx = (Math.random() - 0.5) * state.screenShake;
          const sy = (Math.random() - 0.5) * state.screenShake;
          ctx.translate(sx, sy);
        }

        const skyGrad = ctx.createLinearGradient(0, 0, 0, state.height);
        skyGrad.addColorStop(0, '#0ea5e9');
        skyGrad.addColorStop(0.55, '#7dd3fc');
        skyGrad.addColorStop(1, '#e0f2fe');
        ctx.fillStyle = skyGrad;
        ctx.fillRect(0, 0, state.width, state.height);

        ctx.fillStyle = 'rgba(254, 240, 138, 0.35)';
        ctx.beginPath();
        ctx.arc(state.width * 0.84, Math.max(95, state.height * 0.18), 58, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#fde047';
        ctx.beginPath();
        ctx.arc(state.width * 0.84, Math.max(95, state.height * 0.18), 38, 0, Math.PI * 2);
        ctx.fill();

        for (const c of clouds) {
          if (c.layer === 'back') drawCloud(c);
        }

        for (const coin of coins) {
          drawCoin(coin);
        }

        for (const h of hazards) {
          drawBlackMasmelo(h);
        }

        drawPlayer();

        for (const c of clouds) {
          if (c.layer === 'front') drawCloud(c);
        }

        for (const p of particles) {
          ctx.save();
          ctx.globalAlpha = p.alpha;
          ctx.fillStyle = p.color;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }

        for (const ft of floatingTexts) {
          ctx.save();
          ctx.globalAlpha = ft.alpha;
          ctx.fillStyle = ft.color;
          ctx.font = '700 20px Fredoka, Inter, sans-serif';
          ctx.textAlign = 'center';
          ctx.strokeStyle = 'rgba(255,255,255,0.9)';
          ctx.lineWidth = 4;
          ctx.strokeText(ft.text, ft.x, ft.y);
          ctx.fillText(ft.text, ft.x, ft.y);
          ctx.restore();
        }

        ctx.restore();
      }

      function loop(timestamp) {
        if (!lastTimestamp) lastTimestamp = timestamp;
        const rawDt = (timestamp - lastTimestamp) / 1000;
        lastTimestamp = timestamp;
        const dt = Math.min(rawDt, 0.05);

        update(dt);
        render();

        requestAnimationFrame(loop);
      }

      // =========================================================================
      // 9. CONTROLES (TECLADO, RATÓN, TÁCTIL Y BOTONES DE UI)
      // =========================================================================
      document.querySelectorAll('.mode-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.mode = btn.dataset.mode;
          document.querySelectorAll('.mode-btn').forEach((b) => {
            const active = b.dataset.mode === state.mode;
            b.className = active
              ? 'mode-btn arcade-btn py-2.5 px-2 rounded-2xl border-2 font-bold text-sm bg-sky-500 text-white border-sky-600 shadow' +
                (b.dataset.mode === 'div' ? ' col-span-2 sm:col-span-1' : '')
              : 'mode-btn arcade-btn py-2.5 px-2 rounded-2xl border-2 font-bold text-sm bg-slate-50 text-slate-700 border-slate-200 hover:border-sky-300' +
                (b.dataset.mode === 'div' ? ' col-span-2 sm:col-span-1' : '');
          });
          renderHud();
        });
      });

      document.querySelectorAll('.diff-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.difficulty = btn.dataset.diff;
          document.querySelectorAll('.diff-btn').forEach((b) => {
            const active = b.dataset.diff === state.difficulty;
            b.className = active
              ? 'diff-btn arcade-btn py-2.5 px-3 rounded-2xl border-2 font-bold text-sm bg-emerald-500 text-white border-emerald-600 shadow'
              : 'diff-btn arcade-btn py-2.5 px-3 rounded-2xl border-2 font-bold text-sm bg-slate-50 text-slate-700 border-slate-200 hover:border-emerald-300';
          });
        });
      });

      document.getElementById('btn-start').addEventListener('click', startNewGame);
      document.getElementById('btn-retry').addEventListener('click', startNewGame);

      document.getElementById('btn-pause').addEventListener('click', () => {
        if (state.phase === 'playing') {
          setPhase('paused');
        } else if (state.phase === 'paused') {
          setPhase('playing');
        }
      });

      document.getElementById('btn-resume').addEventListener('click', () => {
        if (state.phase === 'paused') {
          setPhase('playing');
        }
      });

      document.getElementById('btn-to-menu').addEventListener('click', () => {
        setPhase('menu');
      });

      document.getElementById('btn-go-menu').addEventListener('click', () => {
        setPhase('menu');
      });

      document.getElementById('btn-mute').addEventListener('click', () => {
        const muted = sound.toggleMute();
        muteIcon.textContent = muted ? '🔇' : '🔊';
      });

      function bindHoldButton(id, keyName) {
        const el = document.getElementById(id);
        const activate = (e) => {
          e.preventDefault();
          sound.ensureContext();
          input.pointerActive = false;
          input[keyName] = true;
        };
        const deactivate = (e) => {
          e.preventDefault();
          input[keyName] = false;
        };

        el.addEventListener('pointerdown', activate);
        el.addEventListener('pointerup', deactivate);
        el.addEventListener('pointerleave', deactivate);
        el.addEventListener('pointercancel', deactivate);
      }

      bindHoldButton('btn-up', 'up');
      bindHoldButton('btn-down', 'down');
      bindHoldButton('btn-boost', 'boost');

      canvas.addEventListener('pointerdown', (e) => {
        if (state.phase !== 'playing') return;
        sound.ensureContext();
        input.pointerActive = true;
        input.pointerTargetY = e.clientY;
      });

      canvas.addEventListener('pointermove', (e) => {
        if (state.phase !== 'playing' || !input.pointerActive) return;
        input.pointerTargetY = e.clientY;
      });

      window.addEventListener('pointerup', () => {
        input.pointerActive = false;
        input.pointerTargetY = null;
      });

      window.addEventListener('keydown', (e) => {
        if (['ArrowUp', 'ArrowDown', 'Space', ' '].includes(e.key)) {
          e.preventDefault();
        }
        if (e.key === 'ArrowUp' || e.key === 'w' || e.key === 'W') {
          input.pointerActive = false;
          input.up = true;
        } else if (e.key === 'ArrowDown' || e.key === 's' || e.key === 'S') {
          input.pointerActive = false;
          input.down = true;
        } else if (e.key === ' ' || e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
          input.boost = true;
        } else if (e.key === 'Escape' || e.key === 'p' || e.key === 'P') {
          if (state.phase === 'playing') setPhase('paused');
          else if (state.phase === 'paused') setPhase('playing');
        }
      });

      window.addEventListener('keyup', (e) => {
        if (e.key === 'ArrowUp' || e.key === 'w' || e.key === 'W') {
          input.up = false;
        } else if (e.key === 'ArrowDown' || e.key === 's' || e.key === 'S') {
          input.down = false;
        } else if (e.key === ' ' || e.key === 'ArrowRight' || e.key === 'd' || e.key === 'D') {
          input.boost = false;
        }
      });

      window.addEventListener('resize', resizeCanvas);

      initClouds();
      resizeCanvas();
      state.problem = generateMathProblem(state.mode, state.difficulty);
      coins = [];
      spawnCoinWave();
      renderHud();
      setPhase('menu');
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
