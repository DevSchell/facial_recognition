<script>
  import { onMount, onDestroy } from 'svelte';
  import * as faceapi from '@vladmandic/face-api';

  // ---------------------------------------------------------------------------
  // Constantes
  // ---------------------------------------------------------------------------

  /** CDN público com os pesos dos modelos face-api */
  const MODEL_URL = 'https://cdn.jsdelivr.net/npm/@vladmandic/face-api/model';

  /** Rótulos das expressões em português */
  const EXPRESSION_LABELS = {
    neutral: 'Neutro',
    happy: 'Alegria',
    sad: 'Tristeza',
    angry: 'Raiva',
    fearful: 'Medo',
    disgusted: 'Nojo',
    surprised: 'Surpresa',
  };

  /** Ordem de exibição das expressões no painel */
  const EXPRESSION_ORDER = [
    'happy',
    'sad',
    'surprised',
    'angry',
    'fearful',
    'disgusted',
    'neutral',
  ];

  /** Cores Tailwind por expressão (barra de progresso) */
  const EXPRESSION_COLORS = {
    happy: 'bg-amber-400',
    sad: 'bg-blue-400',
    surprised: 'bg-violet-400',
    angry: 'bg-red-400',
    fearful: 'bg-purple-400',
    disgusted: 'bg-lime-600',
    neutral: 'bg-gray-400',
  };

  // ---------------------------------------------------------------------------
  // Estado reativo
  // ---------------------------------------------------------------------------

  /** idle | loading | ready | error */
  let appStatus = $state('idle');
  let statusMessage = $state('Inicializando...');
  let errorMessage = $state('');

  let videoEl = $state(null);
  let canvasEl = $state(null);
  let stream = $state(null);

  /** Resultados da detecção em tempo real */
  let expressions = $state({});
  let dominantExpression = $state('');
  let age = $state(null);
  let gender = $state('');
  let genderProbability = $state(0);
  let faceDetected = $state(false);

  let animationId = null;
  let detecting = false;

  // ---------------------------------------------------------------------------
  // Carregamento dos modelos de IA
  // ---------------------------------------------------------------------------

  async function loadModels() {
    appStatus = 'loading';
    statusMessage = 'Baixando modelos de IA...';

    // No fork @vladmandic/face-api o modelo de idade/gênero é ageGenderNet
    // (na face-api.js original o nome era faceAgeGenderNet)
    const modelSteps = [
      { fn: () => faceapi.nets.tinyFaceDetector.load(MODEL_URL), label: 'Detector facial' },
      { fn: () => faceapi.nets.faceLandmark68Net.load(MODEL_URL), label: 'Pontos faciais' },
      { fn: () => faceapi.nets.faceExpressionNet.load(MODEL_URL), label: 'Expressões' },
      { fn: () => faceapi.nets.ageGenderNet.load(MODEL_URL), label: 'Idade e gênero' },
    ];

    for (const step of modelSteps) {
      statusMessage = `Carregando: ${step.label}...`;
      await step.fn();
    }
  }

  // ---------------------------------------------------------------------------
  // Acesso à câmera
  // ---------------------------------------------------------------------------

  async function startCamera() {
    statusMessage = 'Solicitando acesso à câmera...';

    const mediaStream = await navigator.mediaDevices.getUserMedia({
      video: {
        facingMode: 'user',
        width: { ideal: 640 },
        height: { ideal: 480 },
      },
      audio: false,
    });

    stream = mediaStream;
    videoEl.srcObject = mediaStream;

    await new Promise((resolve) => {
      videoEl.onloadedmetadata = () => resolve();
    });

    await videoEl.play();

    // Ajusta o canvas ao tamanho real do vídeo
    canvasEl.width = videoEl.videoWidth;
    canvasEl.height = videoEl.videoHeight;
  }

  // ---------------------------------------------------------------------------
  // Loop de detecção contínua
  // ---------------------------------------------------------------------------

  async function detectFace() {
    if (!videoEl || !canvasEl || detecting || appStatus !== 'ready') return;

    detecting = true;

    try {
      const options = new faceapi.TinyFaceDetectorOptions({
        inputSize: 320,
        scoreThreshold: 0.5,
      });

      const result = await faceapi
        .detectSingleFace(videoEl, options)
        .withFaceLandmarks()
        .withFaceExpressions()
        .withAgeAndGender();

      const ctx = canvasEl.getContext('2d');
      ctx.clearRect(0, 0, canvasEl.width, canvasEl.height);

      if (result) {
        faceDetected = true;

        // Desenha caixa e landmarks no overlay
        const dims = faceapi.matchDimensions(canvasEl, videoEl, true);
        const resized = faceapi.resizeResults(result, dims);
        faceapi.draw.drawDetections(canvasEl, resized);
        faceapi.draw.drawFaceLandmarks(canvasEl, resized);

        // Atualiza expressões
        expressions = { ...result.expressions };
        dominantExpression = result.expressions.asSortedArray()[0]?.expression ?? '';

        // Atualiza idade e gênero
        age = Math.round(result.age);
        gender = result.gender;
        genderProbability = result.genderProbability;
      } else {
        faceDetected = false;
        expressions = {};
        dominantExpression = '';
        age = null;
        gender = '';
        genderProbability = 0;
      }
    } catch (err) {
      console.error('Erro na detecção:', err);
    } finally {
      detecting = false;
      animationId = requestAnimationFrame(detectFace);
    }
  }

  function startDetectionLoop() {
    if (animationId) cancelAnimationFrame(animationId);
    animationId = requestAnimationFrame(detectFace);
  }

  function stopDetectionLoop() {
    if (animationId) {
      cancelAnimationFrame(animationId);
      animationId = null;
    }
  }

  // ---------------------------------------------------------------------------
  // Inicialização e limpeza
  // ---------------------------------------------------------------------------

  async function initialize() {
    try {
      if (!navigator.mediaDevices?.getUserMedia) {
        throw new Error('Seu navegador não suporta acesso à câmera.');
      }

      await loadModels();
      await startCamera();

      appStatus = 'ready';
      statusMessage = 'Sistema pronto';
      startDetectionLoop();
    } catch (err) {
      appStatus = 'error';
      errorMessage = err?.message ?? 'Erro desconhecido ao inicializar.';
      console.error(err);
    }
  }

  function cleanup() {
    stopDetectionLoop();

    if (stream) {
      stream.getTracks().forEach((track) => track.stop());
      stream = null;
    }

    if (videoEl) {
      videoEl.srcObject = null;
    }
  }

  onMount(() => {
    initialize();
  });

  onDestroy(() => {
    cleanup();
  });

  // ---------------------------------------------------------------------------
  // Helpers de UI
  // ---------------------------------------------------------------------------

  /** Converte probabilidade (0–1) em porcentagem inteira */
  function toPercent(value) {
    return Math.round((value ?? 0) * 100);
  }

  /** Rótulo de gênero em português */
  function genderLabel(value) {
    if (value === 'male') return 'Masculino';
    if (value === 'female') return 'Feminino';
    return '—';
  }
</script>

<!-- ========================================================================= -->
<!-- Template: SPA de reconhecimento facial em tempo real                      -->
<!-- ========================================================================= -->

<div class="min-h-screen bg-gray-50">
  <!-- Cabeçalho -->
  <header class="border-b border-gray-200 bg-white shadow-sm">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-4 sm:px-6">
      <div>
        <h1 class="text-lg font-semibold text-gray-900 sm:text-xl">
          Análise Facial em Tempo Real
        </h1>
        <p class="mt-0.5 text-sm text-gray-500">
          Reconhecimento 100% no cliente via face-api.js
        </p>
      </div>

      <!-- Badge de status -->
      <div
        class="flex items-center gap-2 rounded-full px-3 py-1.5 text-xs font-medium sm:text-sm
          {appStatus === 'ready'
          ? 'bg-emerald-50 text-emerald-700 ring-1 ring-emerald-200'
          : appStatus === 'loading' || appStatus === 'idle'
            ? 'bg-amber-50 text-amber-700 ring-1 ring-amber-200'
            : appStatus === 'error'
              ? 'bg-red-50 text-red-700 ring-1 ring-red-200'
              : 'bg-gray-100 text-gray-600'}"
      >
        {#if appStatus === 'loading' || appStatus === 'idle'}
          <span class="inline-block h-2 w-2 animate-pulse rounded-full bg-amber-500"></span>
        {:else if appStatus === 'ready'}
          <span class="inline-block h-2 w-2 rounded-full bg-emerald-500"></span>
        {:else if appStatus === 'error'}
          <span class="inline-block h-2 w-2 rounded-full bg-red-500"></span>
        {/if}
        <span>{statusMessage}</span>
      </div>
    </div>
  </header>

  <main class="mx-auto max-w-6xl px-4 py-6 sm:px-6 sm:py-8">
    <!-- Erro fatal -->
    {#if appStatus === 'error'}
      <div class="rounded-xl border border-red-200 bg-white p-6 text-center shadow-sm">
        <p class="text-sm font-medium text-red-700">{errorMessage}</p>
        <button
          onclick={initialize}
          class="mt-4 rounded-lg bg-gray-900 px-4 py-2 text-sm font-medium text-white transition hover:bg-gray-800"
        >
          Tentar novamente
        </button>
      </div>
    {:else}
      <!-- Layout responsivo: 1 coluna (mobile) / 2 colunas (desktop) -->
      <div class="grid grid-cols-1 gap-6 lg:grid-cols-2 lg:gap-8">
        <!-- Coluna: vídeo da câmera -->
        <section class="rounded-2xl bg-white p-4 shadow-sm ring-1 ring-gray-100 sm:p-6">
          <h2 class="mb-4 text-sm font-semibold uppercase tracking-wide text-gray-500">
            Câmera
          </h2>

          <div class="relative overflow-hidden rounded-xl bg-gray-900">
            <!-- Stream de vídeo -->
            <video
              bind:this={videoEl}
              class="block h-auto w-full -scale-x-100 object-cover"
              autoplay
              muted
              playsinline
            ></video>

            <!-- Canvas overlay para detecções -->
            <canvas
              bind:this={canvasEl}
              class="pointer-events-none absolute inset-0 h-full w-full -scale-x-100"
            ></canvas>

            <!-- Overlay de carregamento -->
            {#if appStatus !== 'ready'}
              <div
                class="absolute inset-0 flex flex-col items-center justify-center bg-gray-900/80 text-white"
              >
                <div
                  class="mb-3 h-10 w-10 animate-spin rounded-full border-4 border-white/20 border-t-white"
                ></div>
                <p class="text-sm font-medium">{statusMessage}</p>
                <p class="mt-1 text-xs text-gray-300">Aguarde enquanto os modelos são carregados</p>
              </div>
            {/if}

            <!-- Aviso quando nenhum rosto é detectado -->
            {#if appStatus === 'ready' && !faceDetected}
              <div
                class="absolute bottom-3 left-3 right-3 rounded-lg bg-black/60 px-3 py-2 text-center text-xs text-white backdrop-blur-sm"
              >
                Posicione seu rosto em frente à câmera
              </div>
            {/if}
          </div>
        </section>

        <!-- Coluna: resultados da análise -->
        <section class="rounded-2xl bg-white p-4 shadow-sm ring-1 ring-gray-100 sm:p-6">
          <h2 class="mb-4 text-sm font-semibold uppercase tracking-wide text-gray-500">
            Resultados
          </h2>

          {#if appStatus !== 'ready'}
            <!-- Placeholder durante carregamento -->
            <div class="space-y-4">
              {#each Array(5) as _, i (i)}
                <div class="animate-pulse">
                  <div class="mb-2 h-3 w-24 rounded bg-gray-200"></div>
                  <div class="h-2 w-full rounded-full bg-gray-100"></div>
                </div>
              {/each}
            </div>
          {:else if !faceDetected}
            <div class="flex h-64 flex-col items-center justify-center text-center text-gray-400">
              <svg
                class="mb-3 h-12 w-12 text-gray-300"
                fill="none"
                viewBox="0 0 24 24"
                stroke="currentColor"
                stroke-width="1.5"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.5 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z"
                />
              </svg>
              <p class="text-sm">Aguardando detecção facial...</p>
            </div>
          {:else}
            <!-- Expressão predominante -->
            <div class="mb-6 rounded-xl bg-gray-50 p-4">
              <p class="text-xs font-medium uppercase tracking-wide text-gray-500">
                Expressão predominante
              </p>
              <div class="mt-2 flex items-center gap-3">
                <span
                  class="inline-flex items-center rounded-full px-3 py-1 text-sm font-semibold text-white
                    {EXPRESSION_COLORS[dominantExpression] ?? 'bg-gray-500'}"
                >
                  {EXPRESSION_LABELS[dominantExpression] ?? '—'}
                </span>
                <span class="text-2xl font-bold text-gray-900">
                  {toPercent(expressions[dominantExpression])}%
                </span>
              </div>
            </div>

            <!-- Idade e gênero -->
            <div class="mb-6 grid grid-cols-2 gap-3">
              <div class="rounded-xl border border-gray-100 bg-gray-50 p-4">
                <p class="text-xs font-medium uppercase tracking-wide text-gray-500">Idade</p>
                <p class="mt-1 text-2xl font-bold text-gray-900">{age ?? '—'}</p>
                <p class="text-xs text-gray-400">anos estimados</p>
              </div>
              <div class="rounded-xl border border-gray-100 bg-gray-50 p-4">
                <p class="text-xs font-medium uppercase tracking-wide text-gray-500">Gênero</p>
                <p class="mt-1 text-2xl font-bold text-gray-900">{genderLabel(gender)}</p>
                <p class="text-xs text-gray-400">{toPercent(genderProbability)}% confiança</p>
              </div>
            </div>

            <!-- Barras de progresso das expressões -->
            <div>
              <p class="mb-3 text-xs font-medium uppercase tracking-wide text-gray-500">
                Todas as expressões
              </p>
              <div class="space-y-3">
                {#each EXPRESSION_ORDER as key (key)}
                  {@const value = expressions[key] ?? 0}
                  {@const percent = toPercent(value)}
                  <div>
                    <div class="mb-1 flex items-center justify-between text-sm">
                      <span class="font-medium text-gray-700">
                        {EXPRESSION_LABELS[key]}
                      </span>
                      <span class="tabular-nums text-gray-500">{percent}%</span>
                    </div>
                    <div class="h-2 overflow-hidden rounded-full bg-gray-100">
                      <div
                        class="h-full rounded-full transition-all duration-150 ease-out
                          {EXPRESSION_COLORS[key]}"
                        style="width: {percent}%"
                      ></div>
                    </div>
                  </div>
                {/each}
              </div>
            </div>
          {/if}
        </section>
      </div>
    {/if}
  </main>

  <!-- Rodapé -->
  <footer class="border-t border-gray-200 bg-white py-4 text-center text-xs text-gray-400">
    Processamento local — nenhum dado é enviado a servidores externos
  </footer>
</div>
