Skip to content
rudrakshkarpe
rudrakshkarpe.com
Repository navigation
Code
Issues
Pull requests
Agents
Actions
Projects
Wiki
Security and quality
Insights
Settings
Commit 05368e7
rudrakshkarpe
rudrakshkarpe
committed
4 hours ago
·
merge: publish interactive inference presentation
upstream-live
2 parents 
ad2a749
 + 
d62bda4
 commit 
05368e7
3 files changed

+628
Lines changed: 628 additions & 0 deletions
File tree
Filter files…
pages/presentations
index.vue
inside-an-inference-request.vue
src/components
InferenceLifecycleFlow.vue
Search within code
 
‎pages/presentations/index.vue‎
+57
Lines changed: 57 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,57 @@
<script setup lang="ts">
useHead({
  title: 'Presentations - Rudraksh Karpe',
  meta: [
    { name: 'description', content: 'Interactive technical presentations by Rudraksh Karpe.' },
  ],
})
</script>
<template>
  <main class="presentations-index">
    <header>
      <span>VISUAL TALKS / 01</span>
      <h1>Presentations</h1>
      <p>Technical talks rebuilt as interactive, browser-native visual stories.</p>
    </header>
    <router-link class="talk-card" to="/presentations/inside-an-inference-request">
      <div class="talk-card__copy">
        <span class="talk-card__number">01 / INFERENCE SYSTEMS</span>
        <h2>What Really Happens Inside an AI Inference Request?</h2>
        <p>Follow one prompt through tokenization, prefill, the KV cache, autoregressive decode, and the final streamed response.</p>
        <div class="talk-card__meta">
          <span>Interactive workflow</span><span>7 chapters</span><span>Manual progression</span>
        </div>
      </div>
      <div class="talk-card__visual" aria-hidden="true">
        <i v-for="index in 7" :key="index" :style="{ '--index': index }" />
        <b>REQUEST</b><b>GPU</b><b>TOKEN</b>
      </div>
      <strong>Open presentation <span>↗</span></strong>
    </router-link>
  </main>
</template>
<style scoped>
.presentations-index { width: min(1050px, calc(100vw - 2rem)); margin: 4.5rem auto 6rem; color: var(--c-text); }
header { padding: 1.5rem 0 2.8rem; border-bottom: 1px solid color-mix(in srgb, var(--c-text) 14%, transparent); }
header > span,.talk-card__number,.talk-card__meta { color: var(--c-accent); font: .62rem ui-monospace, SFMono-Regular, Menlo, monospace; letter-spacing: .13em; text-transform: uppercase; }
h1 { margin: .8rem 0 .7rem; font-size: clamp(2.7rem, 7vw, 5.6rem); line-height: .95; letter-spacing: -.06em; }
header p { max-width: 580px; margin: 0; color: color-mix(in srgb, var(--c-text) 58%, transparent); }
.talk-card { position: relative; display: grid; grid-template-columns: 1.2fr .8fr; gap: 2rem; margin-top: 2.4rem; padding: clamp(1.5rem, 4vw, 3rem); overflow: hidden; color: inherit; background: color-mix(in srgb, var(--c-accent) 3%, var(--c-bg)); border: 1px solid color-mix(in srgb, var(--c-text) 15%, transparent); text-decoration: none; transition: border-color .25s ease, background .25s ease; }
.talk-card:hover { background: color-mix(in srgb, var(--c-accent) 5%, var(--c-bg)); border-color: color-mix(in srgb, var(--c-accent) 55%, transparent); }
.talk-card h2 { max-width: 600px; margin: 1rem 0 .9rem; font-size: clamp(1.9rem, 4vw, 3.5rem); line-height: 1; letter-spacing: -.045em; }
.talk-card p { max-width: 590px; margin: 0; color: color-mix(in srgb, var(--c-text) 62%, transparent); line-height: 1.65; }
.talk-card__meta { display: flex; flex-wrap: wrap; gap: 1rem; margin-top: 2rem; color: color-mix(in srgb, var(--c-text) 42%, transparent); letter-spacing: .06em; }
.talk-card__visual { position: relative; display: grid; grid-template-columns: repeat(7, 1fr); align-items: center; min-height: 230px; }
.talk-card__visual::before { content: ''; position: absolute; left: 0; right: 0; height: 1px; background: var(--c-accent); opacity: .35; }
.talk-card__visual i { position: relative; z-index: 1; width: calc(8px + var(--index) * 1px); aspect-ratio: 1; margin: auto; background: var(--c-bg); border: 1px solid var(--c-accent); border-radius: 50%; box-shadow: 0 0 18px color-mix(in srgb, var(--c-accent) 15%, transparent); animation: talk-pulse 1.8s ease-in-out calc(var(--index) * 100ms) infinite; }
.talk-card__visual b { position: absolute; color: color-mix(in srgb, var(--c-text) 38%, transparent); font: .55rem ui-monospace, monospace; letter-spacing: .1em; }
.talk-card__visual b:nth-of-type(1) { left: 0; top: 35%; }.talk-card__visual b:nth-of-type(2) { left: 48%; top: 35%; }.talk-card__visual b:nth-of-type(3) { right: 0; top: 35%; }
.talk-card > strong { position: absolute; right: 1.4rem; bottom: 1.2rem; color: color-mix(in srgb, var(--c-text) 55%, transparent); font: .7rem ui-monospace, monospace; font-weight: 400; }
.talk-card:hover > strong { color: var(--c-accent); }
@keyframes talk-pulse { 50% { background: var(--c-accent); transform: scale(1.35); } }
@media (max-width: 720px) { .talk-card { grid-template-columns: 1fr; }.talk-card__visual { min-height: 150px; }.talk-card > strong { position: static; } }
@media (prefers-reduced-motion: reduce) { .talk-card__visual i { animation: none; } }
</style>
‎pages/presentations/inside-an-inference-request.vue‎
+12
Lines changed: 12 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,12 @@
<script setup lang="ts">
useHead({
  title: 'What Really Happens Inside an AI Inference Request? - Rudraksh Karpe',
  meta: [
    { name: 'description', content: 'An interactive breakdown of an LLM inference request, from prompt to streamed tokens.' },
  ],
})
</script>
<template>
  <InferenceLifecycleFlow />
</template>
‎src/components/InferenceLifecycleFlow.vue‎
+559
Lines changed: 559 additions & 0 deletions
Original file line number	Diff line number	Diff line change
@@ -0,0 +1,559 @@
<script setup lang="ts">
interface Phase {
  name: string
  short: string
  resource: string
  description: string
  facts: Array<{ label: string; value: string }>
}
const phases: Phase[] = [
  { name: 'User query', short: 'QUERY', resource: 'CPU + NETWORK', description: 'Prompt, generation settings, and trace identity enter the serving endpoint.', facts: [{ label: 'PAYLOAD', value: 'prompt + params' }, { label: 'LIMIT', value: 'context window' }, { label: 'SIGNAL', value: 'request bytes' }] },
  { name: 'Tokenization', short: 'TOKENS', resource: 'CPU-BOUND', description: 'Subword pieces are mapped into vocabulary IDs.', facts: [{ label: 'OPERATION', value: 'vocab lookup' }, { label: 'SHAPE', value: 'text → [N]' }, { label: 'SIGNAL', value: 'input tokens' }] },
  { name: 'Prefill', short: 'PREFILL', resource: 'COMPUTE-BOUND · TTFT', description: 'All prompt tokens cross every transformer layer in parallel.', facts: [{ label: 'OPERATION', value: 'GEMM + attention' }, { label: 'SHAPE', value: '[B, N, D]' }, { label: 'SIGNAL', value: 'TTFT' }] },
  { name: 'KV cache', short: 'K/V', resource: 'MEMORY-CAPACITY-BOUND', description: 'Each attention layer stores reusable key and value tensors.', facts: [{ label: 'CONTENTS', value: 'K and V / layer' }, { label: 'SHAPE', value: '[B, H, N, d]' }, { label: 'SIGNAL', value: 'KV usage %' }] },
  { name: 'Decode', short: 'DECODE', resource: 'MEMORY-BANDWIDTH-BOUND · TPOT', description: 'One forward pass reads weights and cache to produce one token.', facts: [{ label: 'OPERATION', value: 'GEMV + sampling' }, { label: 'SHAPE', value: '[B, 1, D]' }, { label: 'SIGNAL', value: 'TPOT / TPS' }] },
  { name: 'Detokenization', short: 'STREAM', resource: 'CPU + NETWORK', description: 'Token IDs merge into text and stream back to the user.', facts: [{ label: 'OPERATION', value: 'ID → UTF-8' }, { label: 'OUTPUT', value: 'text chunks' }, { label: 'SIGNAL', value: 'stream gap' }] },
  { name: 'Inference serving', short: 'SERVING', resource: 'RUNTIME · INFRA · TOOLING', description: 'A fast model worker becomes a reliable, globally scalable inference system.', facts: [{ label: 'SCOPE', value: '1 GPU → global pool' }, { label: 'GOAL', value: 'SLO + throughput' }, { label: 'SIGNAL', value: 'cost / token' }] },
]
const active = ref(0)
const animationRun = ref(0)
const phase = computed(() => phases[active.value])
function selectPhase(index: number) {
  active.value = index
  animationRun.value += 1
}
function nextPhase() {
  if (active.value < phases.length - 1) {
    active.value += 1
    animationRun.value += 1
  }
}
function previousPhase() {
  if (active.value > 0) {
    active.value -= 1
    animationRun.value += 1
  }
}
function onKeydown(event: KeyboardEvent) {
  if (event.key === 'ArrowRight')
    nextPhase()
  if (event.key === 'ArrowLeft')
    previousPhase()
}
onMounted(() => {
  window.addEventListener('keydown', onKeydown)
})
onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
})
</script>
<template>
  <main class="inference-flow">
    <header class="flow-header">
      <router-link to="/presentations">
        RK / PRESENTATIONS
      </router-link>
      <span>ANATOMY OF AN INFERENCE REQUEST</span>
      <span>CLICK NEXT TO ADVANCE</span>
    </header>
    <section class="flow-intro">
      <p>ONE REQUEST · UNFOLDED</p>
      <h1>From query to first streamed tokens.</h1>
    </section>
    <nav class="phase-spine" aria-label="Inference lifecycle phases">
      <div class="phase-buttons" :style="{ gridTemplateColumns: `repeat(${phases.length}, 1fr)` }">
        <button v-for="(item, index) in phases" :key="item.name" type="button" :class="{ active: active === index }" :aria-current="active === index ? 'step' : undefined" @click="selectPhase(index)">
          <span>{{ item.short }}</span>
          <small>{{ item.resource }}</small>
        </button>
      </div>
    </nav>
    <section class="phase-stage" aria-live="polite">
      <div class="phase-copy">
        <span>{{ String(active + 1).padStart(2, '0') }} / {{ String(phases.length).padStart(2, '0') }}</span>
        <h2>{{ phase.name }}</h2>
        <p>{{ phase.description }}</p>
        <strong>{{ phase.resource }}</strong>
        <dl class="phase-facts">
          <div v-for="fact in phase.facts" :key="fact.label">
            <dt>{{ fact.label }}</dt>
            <dd>{{ fact.value }}</dd>
          </div>
        </dl>
      </div>
      <div :key="`${active}-${animationRun}`" class="phase-visual">
        <svg v-if="active === 0" viewBox="0 0 1040 560" role="img" aria-label="A browser packages a prompt as an HTTPS JSON request, passes gateway checks, and enters a model endpoint queue">
          <defs>
            <marker id="queryArrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path class="arrow-head" d="M0 0L7 3.5L0 7Z" /></marker>
          </defs>
          <text class="diagram-kicker" x="28" y="32">CLIENT</text>
          <text class="diagram-kicker" x="323" y="32">WIRE FORMAT</text>
          <text class="diagram-kicker" x="700" y="32">SERVING EDGE</text>
          <g class="browser-client flow-step step-1" transform="translate(28 72)">
            <rect class="diagram-shell" width="245" height="372" rx="6" />
            <path class="section-rule" d="M0 38H245" />
            <circle cx="18" cy="19" r="3" /><circle cx="30" cy="19" r="3" /><circle cx="42" cy="19" r="3" />
            <text class="svg-label" x="62" y="24">rudrakshkarpe.com</text>
            <text class="svg-title" x="18" y="78">Ask the model</text>
            <rect class="field" x="18" y="98" width="209" height="108" rx="4" />
            <text class="svg-value" x="30" y="130">Explain GPU inference</text>
            <text class="svg-value" x="30" y="151">in two sentences.</text>
            <rect class="send-control" x="145" y="220" width="82" height="32" rx="3" />
            <text class="svg-label bright" x="186" y="241">SEND ↗</text>
            <path class="client-stack" d="M18 286H227M18 310H190M18 334H212" />
            <text class="svg-label" x="18" y="276">FETCH() PROMISE</text>
            <text class="svg-label" x="18" y="362">BROWSER / SDK</text>
          </g>
          <path class="flow-wire flow-link link-1" marker-end="url(#queryArrow)" d="M273 258H310" />
          <g class="http-envelope flow-step step-2" transform="translate(316 54)">
            <path class="diagram-shell" d="M0 0H327L357 30V426H0Z" />
            <path class="section-rule" d="M327 0V30H357M0 58H357M0 158H357" />
            <text class="svg-title" x="18" y="36">HTTPS REQUEST</text>
            <text class="protocol-tag" x="333" y="50">H2</text>
            <text class="http-method" x="18" y="91">POST</text>
            <text class="svg-value bright" x="70" y="91">/v1/chat/completions</text>
            <text class="svg-label" x="18" y="120">HOST</text><text class="svg-value" x="82" y="120">api.rudrakshkarpe.com</text>
            <text class="svg-label" x="18" y="143">CONTENT-TYPE</text><text class="svg-value" x="126" y="143">application/json</text>
            <text class="svg-label" x="18" y="190">{</text>
            <text class="svg-value" x="35" y="218">"model": "rk-inference-8b",</text>
            <text class="svg-value" x="35" y="248">"messages": [{</text>
            <text class="svg-value bright" x="53" y="276">"role": "user",</text>
            <text class="svg-value bright" x="53" y="304">"content": "Explain GPU…"</text>
            <text class="svg-value" x="35" y="332">}],</text>
            <text class="svg-value" x="35" y="360">"temperature": 0.7,</text>
            <text class="svg-value" x="35" y="388">"stream": true</text>
            <text class="svg-label" x="18" y="414">}</text>
          </g>
          <path class="flow-wire flow-link link-2" marker-end="url(#queryArrow)" d="M673 258H699" />
          <g class="gateway flow-step step-3" transform="translate(705 74)">
            <rect class="diagram-shell" width="122" height="368" rx="5" />
            <text class="svg-title" x="61" y="35">GATEWAY</text>
            <g v-for="(check, index) in ['TLS', 'AUTH', 'RATE', 'SCHEMA', 'TRACE']" :key="check" :transform="`translate(15 ${62 + index * 52})`">
              <rect class="check-cell" width="92" height="34" rx="3" />
              <text class="svg-label" x="14" y="22">{{ check }}</text>
              <text class="checkmark" x="78" y="22">✓</text>
            </g>
            <text class="svg-label" x="61" y="346">ROUTE / MODEL</text>
          </g>
          <path class="flow-wire flow-link link-3" marker-end="url(#queryArrow)" d="M827 258H849" />
          <g class="model-endpoint flow-step step-4" transform="translate(855 88)">
            <rect class="diagram-shell" width="158" height="336" rx="5" />
            <text class="svg-title" x="79" y="35">MODEL ENDPOINT</text>
            <path class="section-rule" d="M0 52H158" />
            <text class="svg-label" x="14" y="78">REQUEST QUEUE</text>
            <g v-for="index in 4" :key="index"><rect class="queue-slot" :x="14 + (index - 1) * 34" y="92" width="25" height="32" rx="2" /><text class="svg-label" :x="26 + (index - 1) * 34" y="113">{{ index }}</text></g>
            <path class="queue-drop" d="M79 126V160" marker-end="url(#queryArrow)" />
            <rect class="scheduler-core" x="22" y="165" width="114" height="58" rx="4" />
            <text class="svg-value bright" x="79" y="190">SCHEDULER</text><text class="svg-label" x="79" y="209">BATCH / ADMIT</text>
            <path class="queue-drop" d="M79 224V256" marker-end="url(#queryArrow)" />
            <rect class="model-worker" x="22" y="261" width="114" height="48" rx="4" />
            <text class="svg-value bright" x="79" y="282">MODEL WORKER</text><text class="svg-label" x="79" y="299">GPU 0</text>
          </g>
          <g class="flow-step step-5"><path class="response-wire flow-link link-4" marker-end="url(#queryArrow)" d="M934 442V506H150V444" /><text class="caption" x="542" y="530">RESPONSE: 200 OK · CONTENT-TYPE: TEXT/EVENT-STREAM</text></g>
        </svg>
        <svg v-else-if="active === 1" viewBox="0 0 1040 560" role="img" aria-label="A chat template becomes UTF-8 bytes, subword pieces, vocabulary IDs, and model input tensors">
          <defs><marker id="tokenArrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path class="arrow-head" d="M0 0L7 3.5L0 7Z" /></marker></defs>
          <text class="diagram-kicker" x="26" y="31">TEXT</text><text class="diagram-kicker" x="257" y="31">TEMPLATE</text><text class="diagram-kicker" x="503" y="31">SUBWORDS</text><text class="diagram-kicker" x="738" y="31">MODEL INPUT</text>
          <g class="raw-message flow-step step-1" transform="translate(26 88)">
            <rect class="diagram-shell" width="192" height="302" rx="5" />
            <text class="svg-title" x="18" y="36">USER MESSAGE</text>
            <path class="section-rule" d="M0 54H192" />
            <text class="svg-value bright" x="18" y="94">Inference is fast</text>
            <text class="svg-label" x="18" y="128">UNICODE STRING</text>
            <g class="byte-row" transform="translate(18 162)">
              <rect v-for="index in 8" :key="index" :x="(index - 1) * 20" width="16" height="26" rx="1" />
              <text v-for="(byte, index) in ['49', '6E', '66', '65', '72', '65', '6E', '63']" :key="byte + index" :x="8 + index * 20" y="18">{{ byte }}</text>
            </g>
            <text class="svg-label" x="18" y="215">UTF-8 BYTES</text>
            <path class="section-rule" d="M18 238H174" />
            <text class="svg-label" x="18" y="268">NORMALIZE</text><text class="checkmark" x="164" y="268">✓</text>
            <text class="svg-label" x="18" y="290">NO MODEL COMPUTE</text>
          </g>
          <path class="flow-wire flow-link link-1" marker-end="url(#tokenArrow)" d="M218 240H242" />
          <g class="chat-template flow-step step-2" transform="translate(248 70)">
            <path class="diagram-shell" d="M0 0H200L222 22V340H0Z" />
            <path class="section-rule" d="M200 0V22H222M0 52H222" />
            <text class="svg-title" x="16" y="33">CHAT TEMPLATE</text>
            <text class="special-token" x="16" y="86">&lt;|system|&gt;</text>
            <text class="svg-value" x="16" y="112">You are concise.</text>
            <text class="special-token" x="16" y="151">&lt;|user|&gt;</text>
            <text class="svg-value bright" x="16" y="177">Inference is fast</text>
            <text class="special-token" x="16" y="216">&lt;|assistant|&gt;</text>
            <path class="section-rule" d="M16 244H206" />
            <text class="svg-label" x="16" y="274">BOS / ROLE / TURN</text>
            <text class="svg-label" x="16" y="298">MODEL-SPECIFIC FORMAT</text>
            <text class="svg-label" x="16" y="322">DETERMINISTIC</text>
          </g>
          <path class="flow-wire flow-link link-2" marker-end="url(#tokenArrow)" d="M470 240H494" />
          <g class="bpe-workbench flow-step step-3" transform="translate(500 66)">
            <rect class="diagram-shell" width="210" height="350" rx="5" />
            <text class="svg-title" x="105" y="32">BPE / SENTENCEPIECE</text>
            <path class="section-rule" d="M0 50H210" />
            <text class="svg-label" x="105" y="76">MATCH LONGEST VOCAB PIECES</text>
            <path class="merge-tree" d="M40 116H170M40 116V146M170 116V146M40 146H90M170 146H120M90 146L105 180M120 146L105 180" />
            <text class="byte-text" x="40" y="108">I n f e r</text><text class="byte-text" x="170" y="108">e n c e</text>
            <rect class="merge-piece" x="26" y="194" width="76" height="42" rx="3" /><text class="svg-value bright" x="64" y="219">Infer</text>
            <rect class="merge-piece" x="110" y="194" width="76" height="42" rx="3" /><text class="svg-value bright" x="148" y="219">ence</text>
            <rect class="merge-piece" x="26" y="250" width="76" height="42" rx="3" /><text class="svg-value bright" x="64" y="275">▁is</text>
            <rect class="merge-piece" x="110" y="250" width="76" height="42" rx="3" /><text class="svg-value bright" x="148" y="275">▁fast</text>
            <text class="svg-label" x="105" y="326">4 SUBWORD PIECES</text>
          </g>
          <path class="flow-wire flow-link link-3" marker-end="url(#tokenArrow)" d="M710 240H734" />
          <g class="model-tensors flow-step step-4" transform="translate(740 58)">
            <rect class="diagram-shell" width="272" height="376" rx="5" />
            <text class="svg-title" x="136" y="32">VOCABULARY LOOKUP</text>
            <path class="section-rule" d="M0 50H272" />
            <g class="lookup-table" transform="translate(18 72)">
              <text class="svg-label" x="0" y="0">PIECE</text><text class="svg-label" x="105" y="0">TOKEN ID</text>
              <g v-for="(token, index) in [{ p: 'Infer', id: '431' }, { p: 'ence', id: '982' }, { p: '▁is', id: '8921' }, { p: '▁fast', id: '338' }]" :key="token.p" :transform="`translate(0 ${22 + index * 32})`">
                <path class="section-rule" d="M0 0H236" /><text class="svg-value bright" x="0" y="21">{{ token.p }}</text><text class="svg-value" x="105" y="21">{{ token.id }}</text>
              </g>
            </g>
            <text class="svg-label" x="18" y="246">INPUT_IDS [1 × 4]</text>
            <g class="tensor-strip" transform="translate(18 260)"><rect v-for="(id, index) in ['431', '982', '8921', '338']" :key="id" :x="index * 58" width="52" height="38" rx="2" /><text v-for="(id, index) in ['431', '982', '8921', '338']" :key="`t-${id}`" :x="26 + index * 58" y="24">{{ id }}</text></g>
            <text class="svg-label" x="18" y="322">POSITION_IDS</text><text class="svg-value bright" x="252" y="322">[0 1 2 3]</text>
            <text class="svg-label" x="18" y="348">ATTENTION_MASK</text><text class="svg-value bright" x="252" y="348">[1 1 1 1]</text>
          </g>
          <text class="caption" x="520" y="512">STRING → BYTES → SUBWORDS → VOCABULARY IDS → INTEGER TENSORS</text>
        </svg>
        <svg v-else-if="active === 2" viewBox="0 0 1040 560" role="img" aria-label="The full prompt tensor moves through embeddings and every transformer operation in parallel while keys and values are written to cache">
          <defs><marker id="prefillArrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path class="arrow-head" d="M0 0L7 3.5L0 7Z" /></marker><linearGradient id="prefillBeam"><stop stop-color="currentColor" stop-opacity="0" /><stop offset=".5" stop-color="currentColor" stop-opacity=".45" /><stop offset="1" stop-color="currentColor" stop-opacity="0" /></linearGradient></defs>
          <text class="diagram-kicker" x="24" y="30">PROMPT MATRIX [N × D]</text><text class="diagram-kicker" x="305" y="30">TRANSFORMER BLOCK × L</text><text class="diagram-kicker" x="864" y="30">OUTPUTS</text>
          <g class="prompt-matrix flow-step step-1" transform="translate(24 102)">
            <text class="axis-label" x="-8" y="-18">D MODEL →</text>
            <g v-for="row in 8" :key="row"><text class="svg-label" x="-8" :y="17 + (row - 1) * 35">T{{ row - 1 }}</text><rect v-for="column in 8" :key="column" class="matrix-cell" :class="[{ hot: (row + column) % 4 === 0 }]" :x="20 + (column - 1) * 24" :y="(row - 1) * 35" width="19" height="27" rx="1" /></g>
            <path class="matrix-bracket" d="M8 0H0V272H8M218 0H226V272H218" />
            <text class="svg-label" x="113" y="300">ALL N TOKENS TOGETHER</text>
          </g>
          <g class="flow-step step-2"><path class="flow-wire flow-link link-1" marker-end="url(#prefillArrow)" d="M252 238H290" /><text class="wire-label" x="274" y="222">EMBED</text></g>
          <g class="transformer-cutaway flow-step step-3" transform="translate(296 58)">
            <rect class="diagram-shell" width="530" height="424" rx="6" />
            <text class="svg-title" x="265" y="29">ONE TRANSFORMER BLOCK</text>
            <path class="residual-rail" d="M28 70V378" marker-end="url(#prefillArrow)" />
            <text class="wire-label vertical-label" x="16" y="224">RESIDUAL STREAM</text>
            <g class="pipeline-node" transform="translate(64 70)"><rect width="86" height="54" rx="3" /><text class="svg-value bright" x="43" y="25">RMSNORM</text><text class="svg-label" x="43" y="42">SCALE</text></g>
            <path class="flow-wire" marker-end="url(#prefillArrow)" d="M150 97H170" />
            <g class="pipeline-node" transform="translate(176 70)"><rect width="96" height="54" rx="3" /><text class="svg-value bright" x="48" y="24">Q · K · V</text><text class="svg-label" x="48" y="42">3 PROJECTIONS</text></g>
            <path class="flow-wire" marker-end="url(#prefillArrow)" d="M272 97H294" />
            <g class="attention-unit" transform="translate(300 58)">
              <rect class="attention-shell" width="198" height="116" rx="4" />
              <text class="svg-value bright" x="99" y="20">CAUSAL SELF-ATTENTION</text>
              <g class="attention-map" transform="translate(16 34)"><template v-for="row in 6" :key="row"><rect v-for="column in 6" :key="`${row}-${column}`" class="attention-cell" :class="[{ masked: column > row, strong: column === row }]" :x="(column - 1) * 12" :y="(row - 1) * 12" width="9" height="9" rx="1" /></template></g>
              <text class="svg-label" x="150" y="48">QKᵀ / √d</text><text class="svg-label" x="150" y="68">CAUSAL MASK</text><text class="svg-label" x="150" y="88">SOFTMAX · V</text>
            </g>
            <path class="flow-wire down-wire" marker-end="url(#prefillArrow)" d="M399 174V202" />
            <g class="pipeline-node" transform="translate(347 208)"><rect width="104" height="50" rx="3" /><text class="svg-value bright" x="52" y="22">O PROJECTION</text><text class="svg-label" x="52" y="39">HEADS MERGED</text></g>
            <path class="residual-add" d="M28 236H312" marker-end="url(#prefillArrow)" /><circle class="add-node" cx="332" cy="236" r="14" /><text class="bright" x="332" y="241">+</text>
            <g class="pipeline-node" transform="translate(64 294)"><rect width="86" height="54" rx="3" /><text class="svg-value bright" x="43" y="25">RMSNORM</text><text class="svg-label" x="43" y="42">SCALE</text></g>
            <path class="flow-wire" marker-end="url(#prefillArrow)" d="M150 321H178" />
            <g class="mlp-unit" transform="translate(184 282)"><rect width="236" height="78" rx="4" /><text class="svg-value bright" x="118" y="25">FEED-FORWARD / MLP</text><text class="svg-label" x="118" y="46">UP + GATE → SiLU → DOWN</text><path class="mlp-bars" d="M20 62H216M54 54V70M88 52V72M122 48V76M156 52V72M190 54V70" /></g>
            <path class="residual-add" d="M28 379H426" marker-end="url(#prefillArrow)" /><circle class="add-node" cx="446" cy="379" r="14" /><text class="bright" x="446" y="384">+</text>
            <path class="kv-write" marker-end="url(#prefillArrow)" d="M224 70V30H490" /><text class="wire-label" x="356" y="22">WRITE K,V FOR EVERY TOKEN</text>
          </g>
          <path class="flow-wire flow-link link-3" marker-end="url(#prefillArrow)" d="M826 210H848" />
          <g class="prefill-outputs flow-step step-4" transform="translate(854 74)">
            <rect class="diagram-shell" width="160" height="160" rx="4" />
            <text class="svg-title" x="80" y="28">KV CACHE</text>
            <g class="mini-cache" transform="translate(15 48)"><rect v-for="cell in 24" :key="cell" :x="(cell - 1) % 6 * 21" :y="Math.floor((cell - 1) / 6) * 21" width="16" height="16" rx="1" /></g>
            <text class="svg-label" x="80" y="144">L × H × N × d</text>
            <rect class="diagram-shell logits-output" x="0" y="196" width="160" height="146" rx="4" />
            <text class="svg-title" x="80" y="224">LAST-POSITION LOGITS</text>
            <g class="logit-bars" transform="translate(18 250)"><rect v-for="(height, index) in [24, 38, 52, 32, 68, 44, 28]" :key="index" :x="index * 18" :y="70 - height" width="11" :height="height" /></g>
            <text class="svg-label" x="80" y="326">VOCAB-LENGTH VECTOR</text>
          </g>
          <rect class="prefill-sweep flow-step step-3" x="302" y="65" width="80" height="410" />
          <text class="caption" x="520" y="526">COMPUTE-BOUND: WEIGHTS LOADED ONCE · LARGE MATRIX–MATRIX MULTIPLICATIONS ACROSS N TOKENS</text>
        </svg>
        <svg v-else-if="active === 3" viewBox="0 0 1040 560" role="img" aria-label="A paged KV cache stores key and value vectors for every token, layer, and attention head, with logical pages mapped to device memory">
          <defs><marker id="cacheArrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path class="arrow-head" d="M0 0L7 3.5L0 7Z" /></marker></defs>
          <text class="diagram-kicker" x="24" y="30">PER-REQUEST ATTENTION MEMORY</text><text class="diagram-kicker" x="770" y="30">PAGED DEVICE MEMORY</text>
          <g class="cache-axis flow-step step-1" transform="translate(112 60)">
            <text v-for="(label, index) in ['T0', 'T1', 'T2', 'T3', 'T4', 'T5', 'NEW']" :key="label" class="svg-label" :class="{ bright: index === 6 }" :x="index * 72 + 34" y="0">{{ label }}</text>
            <path class="section-rule" d="M0 18H504" />
          </g>
          <g class="kv-tensor flow-step step-2" transform="translate(24 88)">
            <path class="layer-bracket" d="M58 0H40V374H58" />
            <text class="wire-label vertical-label" x="15" y="190">TRANSFORMER LAYERS</text>
            <g v-for="(layer, layerIndex) in ['L00', 'L01', 'L02', '⋮', 'L31']" :key="layer" :transform="`translate(70 ${layerIndex * 77})`">
              <text class="svg-label bright" x="0" y="27">{{ layer }}</text>
              <text class="key-label" x="50" y="18">K</text><text class="value-label" x="50" y="49">V</text>
              <g v-for="token in 7" :key="token">
                <rect class="cache-page key-page" :class="[{ newest: token === 7 }]" :x="76 + (token - 1) * 72" y="0" width="62" height="26" rx="2" />
                <rect class="cache-page value-page" :class="[{ newest: token === 7 }]" :x="76 + (token - 1) * 72" y="32" width="62" height="26" rx="2" />
                <path v-if="layer !== '⋮'" class="head-slices" :d="`M${86 + (token - 1) * 72} 7H${126 + (token - 1) * 72}M${86 + (token - 1) * 72} 15H${126 + (token - 1) * 72}M${86 + (token - 1) * 72} 39H${126 + (token - 1) * 72}M${86 + (token - 1) * 72} 47H${126 + (token - 1) * 72}`" />
              </g>
            </g>
          </g>
          <g class="flow-step step-3"><path class="cache-append-wire flow-link link-2" marker-end="url(#cacheArrow)" d="M608 492V462" /><text class="wire-label" x="608" y="516">APPEND ONE K,V SLICE PER DECODED TOKEN</text></g>
          <g class="flow-step step-3"><path class="flow-wire flow-link link-2" marker-end="url(#cacheArrow)" d="M642 264H760" /><text class="wire-label" x="702" y="248">PAGE TABLE</text></g>
          <g class="page-table flow-step step-4" transform="translate(770 70)">
            <rect class="diagram-shell" width="244" height="396" rx="5" />
            <text class="svg-title" x="122" y="30">BLOCK MANAGER</text>
            <path class="section-rule" d="M0 48H244" />
            <text class="svg-label" x="18" y="76">LOGICAL BLOCK</text><text class="svg-label" x="184" y="76">GPU PAGE</text>
            <g v-for="(page, index) in [12, 4, 27, 19, 8]" :key="page" :transform="`translate(18 ${92 + index * 43})`">
              <rect class="logical-page" width="78" height="28" rx="2" /><text class="svg-value" x="39" y="19">B{{ index }}</text>
              <path class="page-map-wire" d="M78 14H132" marker-end="url(#cacheArrow)" />
              <rect class="physical-page" x="142" width="66" height="28" rx="2" /><text class="svg-value bright" x="175" y="19">P{{ page }}</text>
            </g>
            <path class="section-rule" d="M18 324H226" />
            <text class="svg-label" x="18" y="350">ALLOCATED</text><text class="svg-value bright" x="220" y="350">5 PAGES</text>
            <text class="svg-label" x="18" y="376">FREE</text><text class="svg-value" x="220" y="376">23 PAGES</text>
          </g>
          <text class="caption" x="365" y="538">MEMORY ≈ 2 × LAYERS × KV HEADS × TOKENS × HEAD DIM × BYTES / ELEMENT</text>
        </svg>
        <svg v-else-if="active === 4" viewBox="0 0 1040 560" role="img" aria-label="One decode iteration embeds the latest token, reads model weights and KV cache, produces logits, samples one token, and appends it to the sequence">
          <defs><marker id="decodeArrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path class="arrow-head" d="M0 0L7 3.5L0 7Z" /></marker></defs>
          <text class="diagram-kicker" x="24" y="30">AUTOREGRESSIVE LOOP · ONE ITERATION = ONE NEW TOKEN</text>
          <g class="decode-input flow-step step-1" transform="translate(24 198)"><rect class="diagram-shell" width="126" height="98" rx="4" /><text class="svg-label" x="63" y="24">LATEST TOKEN</text><text class="token-number" x="63" y="58">338</text><text class="svg-value bright" x="63" y="82">▁fast</text></g>
          <g class="flow-step step-2"><path class="flow-wire flow-link link-1" marker-end="url(#decodeArrow)" d="M150 247H182" /><text class="wire-label" x="169" y="232">EMBED</text></g>
          <g class="decode-engine flow-step step-3" transform="translate(188 104)">
            <rect class="diagram-shell" width="382" height="286" rx="6" />
            <text class="svg-title" x="191" y="30">TRANSFORMER DECODE STEP</text>
            <path class="section-rule" d="M0 48H382" />
            <g class="vector-column" transform="translate(24 78)"><rect v-for="index in 8" :key="index" :y="(index - 1) * 20" width="34" height="15" rx="1" /></g>
            <text class="svg-label" x="41" y="252">[1 × D]</text>
            <path class="flow-wire" marker-end="url(#decodeArrow)" d="M62 153H96" />
            <g class="decoder-stack" transform="translate(102 68)">
              <rect class="stack-layer back-2" x="12" y="12" width="154" height="164" rx="4" /><rect class="stack-layer back-1" x="6" y="6" width="154" height="164" rx="4" /><rect class="stack-layer front" width="154" height="164" rx="4" />
              <text class="svg-value bright" x="77" y="30">BLOCK × L</text><path class="section-rule" d="M14 45H140" />
              <text class="svg-label" x="77" y="68">RMSNORM</text><text class="svg-label" x="77" y="92">QKV + ATTENTION</text><text class="svg-label" x="77" y="116">MLP</text><text class="svg-label" x="77" y="140">RESIDUAL</text>
            </g>
            <path class="flow-wire" marker-end="url(#decodeArrow)" d="M274 153H342" />
            <g class="vector-column" transform="translate(348 78)"><rect v-for="index in 8" :key="index" :y="(index - 1) * 20" width="20" height="15" rx="1" /></g>
            <text class="svg-label" x="358" y="252">[1 × D]</text>
          </g>
          <g class="weight-memory flow-step step-3" transform="translate(210 420)"><text class="svg-label" x="0" y="0">MODEL WEIGHTS · HBM</text><rect v-for="index in 7" :key="index" :x="(index - 1) * 48" y="14" width="40" height="30" rx="2" /><path class="memory-read" marker-end="url(#decodeArrow)" d="M166 14V-24" /><text class="wire-label" x="166" y="62">READ AGAIN FOR EVERY TOKEN</text></g>
          <g class="decode-cache flow-step step-3" transform="translate(590 382)"><rect class="diagram-shell" width="176" height="112" rx="4" /><text class="svg-title" x="88" y="24">KV CACHE</text><g transform="translate(14 40)"><rect v-for="cell in 18" :key="cell" :x="(cell - 1) % 6 * 25" :y="Math.floor((cell - 1) / 6) * 22" width="19" height="16" rx="1" /></g></g>
          <g class="cache-io flow-step step-3">
            <path class="cache-read" marker-end="url(#decodeArrow)" d="M590 438H580V330H576" />
            <text class="wire-label cache-read-label" x="558" y="352">READ K,V</text>
            <path class="cache-write" marker-end="url(#decodeArrow)" d="M520 390V414H650V388" />
            <text class="wire-label cache-write-label" x="584" y="432">APPEND K,V</text>
          </g>
          <path class="flow-wire flow-link link-3" marker-end="url(#decodeArrow)" d="M570 247H602" />
          <g class="logits-vector flow-step step-4" transform="translate(608 116)"><rect class="diagram-shell" width="170" height="260" rx="4" /><text class="svg-title" x="85" y="28">LM HEAD → LOGITS</text><path class="section-rule" d="M0 45H170" /><g class="logit-bars horizontal" transform="translate(20 66)"><rect v-for="(width, index) in [62, 91, 38, 126, 76, 108]" :key="index" x="0" :y="index * 28" :width="width" height="14" rx="1" /><text v-for="(label, index) in ['the', 'is', 'fast', 'because', 'GPU', '…']" :key="label" :x="148" :y="11 + index * 28">{{ label }}</text></g><text class="svg-label" x="85" y="242">|VOCAB| SCORES</text></g>
          <path class="flow-wire flow-link link-4" marker-end="url(#decodeArrow)" d="M778 247H804" />
          <g class="sampler flow-step step-5" transform="translate(810 110)"><path class="sampler-funnel" d="M0 0H204L145 116V206H59V116Z" /><text class="svg-title" x="102" y="32">SAMPLER</text><text class="svg-label" x="102" y="62">TEMPERATURE 0.7</text><text class="svg-label" x="102" y="84">TOP-K 40</text><text class="svg-label" x="102" y="106">TOP-P 0.9</text><text class="svg-label" x="102" y="150">PROBABILITY DRAW</text><text class="token-number" x="102" y="192">621</text><text class="svg-value bright" x="102" y="230">▁on</text></g>
          <g class="flow-step step-6"><path class="decode-loop flow-link link-5" marker-end="url(#decodeArrow)" d="M912 348V520H86V302" /><text class="caption" x="520" y="544">APPEND TOKEN 621 + K,V · CHECK EOS / MAX TOKENS · RUN THE LOOP AGAIN</text></g>
        </svg>
        <svg v-else-if="active === 5" viewBox="0 0 1040 560" role="img" aria-label="Generated token IDs map to vocabulary pieces, merge into UTF-8 text, become server-sent events, and render incrementally in the browser">
          <defs><marker id="streamArrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path class="arrow-head" d="M0 0L7 3.5L0 7Z" /></marker></defs>
          <text class="diagram-kicker" x="24" y="30">TOKEN IDS</text><text class="diagram-kicker" x="250" y="30">BYTE DECODER</text><text class="diagram-kicker" x="548" y="30">STREAM TRANSPORT</text><text class="diagram-kicker" x="824" y="30">CLIENT</text>
          <g class="generated-ids flow-step step-1" transform="translate(24 94)">
            <rect class="diagram-shell" width="188" height="326" rx="5" />
            <text class="svg-title" x="94" y="30">OUTPUT QUEUE</text><path class="section-rule" d="M0 48H188" />
            <g v-for="(token, index) in [{ id: '431', p: 'Infer' }, { id: '982', p: 'ence' }, { id: '8921', p: '▁is' }, { id: '338', p: '▁fast' }]" :key="token.id" :transform="`translate(18 ${68 + index * 54})`">
              <rect class="id-cell" width="58" height="38" rx="2" /><text class="svg-value bright" x="29" y="24">{{ token.id }}</text><path class="lookup-wire" d="M58 19H86" /><text class="svg-value" x="126" y="24">{{ token.p }}</text>
            </g>
            <text class="svg-label" x="94" y="304">VOCAB ID → PIECE</text>
          </g>
          <path class="flow-wire flow-link link-1" marker-end="url(#streamArrow)" d="M212 254H238" />
          <g class="byte-decoder flow-step step-2" transform="translate(244 76)">
            <rect class="diagram-shell" width="266" height="362" rx="5" />
            <text class="svg-title" x="133" y="30">INCREMENTAL DETOKENIZER</text><path class="section-rule" d="M0 48H266" />
            <text class="svg-label" x="18" y="78">PIECE BUFFER</text>
            <g class="piece-buffer" transform="translate(18 94)"><rect v-for="index in 4" :key="index" :x="(index - 1) * 57" width="51" height="36" rx="2" /><text v-for="(piece, index) in ['Infer', 'ence', '▁is', '▁fast']" :key="piece" :x="25 + index * 57" y="23">{{ piece }}</text></g>
            <path class="decoder-merge" marker-end="url(#streamArrow)" d="M133 136V174" />
            <rect class="utf8-buffer" x="18" y="178" width="230" height="74" rx="3" />
            <text class="svg-label" x="133" y="201">UTF-8 SAFE BOUNDARY</text>
            <text class="svg-value bright" x="133" y="230">Inference is fast</text>
            <path class="decoder-merge" marker-end="url(#streamArrow)" d="M133 252V285" />
            <g class="chunk-strip" transform="translate(18 290)"><rect x="0" width="82" height="34" rx="2" /><rect x="88" width="64" height="34" rx="2" /><rect x="158" width="72" height="34" rx="2" /><text x="41" y="22">Inference</text><text x="120" y="22"> is</text><text x="194" y="22"> fast</text></g>
            <text class="svg-label" x="133" y="346">TEXT CHUNKS</text>
          </g>
          <path class="flow-wire flow-link link-2" marker-end="url(#streamArrow)" d="M510 254H536" />
          <g class="sse-transport flow-step step-3" transform="translate(542 66)">
            <rect class="diagram-shell" width="248" height="382" rx="5" />
            <text class="svg-title" x="124" y="30">HTTP RESPONSE</text><path class="section-rule" d="M0 48H248" />
            <text class="svg-value bright http-status" x="18" y="78">HTTP/2 200 OK</text>
            <text class="svg-label" x="18" y="104">CONTENT-TYPE</text><text class="svg-value content-type-value" x="230" y="104">text/event-stream</text>
            <path class="section-rule" d="M18 124H230" />
            <g v-for="(chunk, index) in ['Inference', ' is', ' fast', '[DONE]']" :key="chunk" class="sse-frame" :style="{ animationDelay: `${index * 380}ms` }" :transform="`translate(18 ${142 + index * 52})`">
              <rect width="212" height="38" rx="2" /><text class="svg-label" x="10" y="15">EVENT {{ index + 1 }}</text><text class="svg-value bright" x="202" y="26">data: {{ chunk }}</text>
            </g>
            <text class="svg-label" x="124" y="368">FLUSH AFTER EACH TOKEN / CHUNK</text>
          </g>
          <path class="flow-wire flow-link link-3" marker-end="url(#streamArrow)" d="M790 254H812" />
          <g class="client-render flow-step step-4" transform="translate(818 94)">
            <rect class="diagram-shell" width="196" height="326" rx="5" />
            <path class="section-rule" d="M0 38H196" /><circle cx="16" cy="19" r="3" /><circle cx="28" cy="19" r="3" /><circle cx="40" cy="19" r="3" />
            <text class="svg-label" x="58" y="23">RESPONSE</text>
            <text class="svg-label" x="18" y="76">ASSISTANT</text>
            <text class="stream-line first" x="18" y="116">Inference</text>
            <text class="stream-line second" x="18" y="151">Inference is</text>
            <text class="stream-line final bright" x="18" y="186">Inference is fast</text>
            <path class="typing-cursor" d="M150 169V191" />
            <path class="section-rule" d="M18 228H178" />
            <text class="svg-label" x="18" y="256">FIRST BYTE</text><text class="svg-value bright" x="178" y="256">TTFT</text>
            <text class="svg-label" x="18" y="282">TOKEN GAPS</text><text class="svg-value bright" x="178" y="282">TPOT</text>
            <text class="svg-label" x="18" y="308">COMPLETE</text><text class="checkmark" x="178" y="308">✓</text>
          </g>
          <text class="caption" x="520" y="520">INTEGER IDS → VOCAB PIECES → VALID UTF-8 → SSE FRAMES → INCREMENTAL DOM UPDATE</text>
        </svg>
        <svg v-else viewBox="0 0 1040 620" role="img" aria-label="Inference serving architecture across infrastructure, runtime, and tooling layers">
          <defs><marker id="servingArrow" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto"><path class="arrow-head" d="M0 0L7 3.5L0 7Z" /></marker></defs>
          <text class="diagram-kicker" x="20" y="28">INFERENCE SERVING · THREE ENGINEERING LAYERS</text>
          <g class="serving-layer infrastructure-layer flow-step step-1" transform="translate(20 54)">
            <rect class="layer-shell" width="1000" height="174" rx="5" />
            <rect class="layer-label" width="126" height="174" rx="5" />
            <text class="layer-title" x="63" y="78">INFRA</text><text class="layer-title" x="63" y="99">STRUCTURE</text>
            <text class="layer-subtitle" x="63" y="123">GLOBAL SCALE</text>
            <g class="traffic-source" transform="translate(150 49)">
              <path class="user-fan" d="M0 18H34M8 18V0M18 18V-8M28 18V3" />
              <text class="svg-label" x="17" y="42">REQUESTS</text>
            </g>
            <path class="serving-wire flow-link link-1" marker-end="url(#servingArrow)" d="M190 86H232" />
            <g class="infra-node" transform="translate(238 40)"><rect width="124" height="82" rx="4" /><text class="svg-value bright" x="62" y="29">GLOBAL ROUTER</text><text class="svg-label" x="62" y="50">HEALTH + LATENCY</text><text class="svg-label" x="62" y="68">CAPACITY AWARE</text></g>
            <path class="serving-wire flow-link link-2" marker-end="url(#servingArrow)" d="M362 81H404" />
            <g class="regional-pools" transform="translate(410 23)">
              <text class="svg-label" x="116" y="0">REGION / CLUSTER POOLS</text>
              <g v-for="(region, index) in ['US-EAST', 'EU-WEST', 'EDGE']" :key="region" :transform="`translate(${index * 82} 18)`">
                <rect class="region-cell" width="72" height="72" rx="3" /><text class="svg-label bright" x="36" y="25">{{ region }}</text><rect x="12" y="39" width="12" height="17" /><rect x="30" y="39" width="12" height="17" /><rect x="48" y="39" width="12" height="17" />
              </g>
            </g>
            <path class="serving-wire flow-link link-3" marker-end="url(#servingArrow)" d="M656 81H698" />
            <g class="infra-node" transform="translate(704 40)"><rect width="124" height="82" rx="4" /><text class="svg-value bright" x="62" y="29">AUTOSCALER</text><text class="svg-label" x="62" y="50">QUEUE + TOKENS/S</text><text class="svg-label" x="62" y="68">ADD / DRAIN</text></g>
            <path class="serving-wire flow-link link-4" marker-end="url(#servingArrow)" d="M828 81H860" />
            <g class="capacity-pool" transform="translate(866 30)"><rect width="112" height="102" rx="4" /><text class="svg-value bright" x="56" y="25">UNIFIED POOL</text><text class="svg-label" x="56" y="46">GPU</text><text class="svg-label" x="56" y="64">STORAGE</text><text class="svg-label" x="56" y="82">NETWORK</text></g>
            <text class="lane-caption" x="575" y="154">ROUTING · LOAD BALANCING · AUTOSCALING · MULTI-REGION CAPACITY</text>
          </g>
          <path class="layer-handoff flow-link link-4" marker-end="url(#servingArrow)" d="M942 186V244H920V252" />
          <g class="serving-layer runtime-layer flow-step step-5" transform="translate(20 258)">
            <rect class="layer-shell" width="1000" height="222" rx="5" />
            <rect class="layer-label" width="126" height="222" rx="5" />
            <text class="layer-title" x="63" y="100">RUNTIME</text><text class="layer-subtitle" x="63" y="124">ONE REPLICA</text>
            <g class="runtime-stack" transform="translate(150 26)">
              <rect class="runtime-tier techniques-tier" width="600" height="78" rx="4" />
              <text class="svg-label" x="18" y="22">MODEL PERFORMANCE TECHNIQUES</text>
              <g v-for="(technique, index) in ['BATCHING', 'CACHING', 'QUANTIZATION', 'SPECULATION', 'PARALLELISM', 'DISAGGREGATION']" :key="technique" :transform="`translate(${18 + (index % 3) * 190} ${31 + Math.floor(index / 3) * 24})`">
                <rect class="technique-cell" width="176" height="19" rx="2" /><text class="svg-label bright" x="88" y="13">{{ technique }}</text>
              </g>
              <rect class="runtime-tier engine-tier" y="88" width="600" height="36" rx="3" /><text class="svg-value bright" x="300" y="111">vLLM · SGLang · TensorRT-LLM</text>
              <rect class="runtime-tier framework-tier" y="132" width="600" height="30" rx="3" /><text class="svg-label bright" x="300" y="152">PYTORCH / JAX</text>
              <rect class="runtime-tier hardware-tier" y="170" width="600" height="28" rx="3" /><text class="svg-label bright" x="300" y="189">CUDA → GPU / NPU</text>
            </g>
            <g class="runtime-worker" transform="translate(778 42)"><rect width="200" height="138" rx="4" /><text class="svg-title" x="100" y="25">MODEL WORKER</text><path class="section-rule" d="M14 38H186" /><text class="svg-label" x="100" y="62">SCHEDULER</text><text class="svg-label" x="100" y="84">PREFILL / DECODE</text><text class="svg-label" x="100" y="106">KV BLOCK MANAGER</text><text class="svg-value bright" x="100" y="130">TOKENS ↗</text></g>
            <path class="runtime-feed" marker-end="url(#servingArrow)" d="M750 139H772" />
          </g>
          <g class="serving-layer tooling-layer flow-step step-6" transform="translate(20 510)">
            <rect class="layer-shell" width="1000" height="86" rx="5" />
            <rect class="layer-label" width="126" height="86" rx="5" />
            <text class="layer-title" x="63" y="42">TOOLING</text><text class="layer-subtitle" x="63" y="61">FEEDBACK</text>
            <g v-for="(tool, index) in ['TRACES', 'METRICS', 'PROFILES', 'LOAD TESTS', 'EVALS', 'DEPLOYMENTS']" :key="tool" :transform="`translate(${150 + index * 136} 24)`">
              <rect class="tool-cell" width="122" height="38" rx="3" /><text class="svg-label bright" x="61" y="24">{{ tool }}</text>
            </g>
          </g>
          <path class="telemetry-return flow-link link-5" marker-end="url(#servingArrow)" d="M916 510V492H230V480" />
          <text class="telemetry-label" x="576" y="500">OTEL SIGNALS + SLO FEEDBACK → ROUTING / AUTOSCALING / RUNTIME TUNING</text>
        </svg>
      </div>
    </section>
    <footer class="flow-footer">
      <button type="button" :disabled="active === 0" @click="previousPhase">
        ← PREVIOUS
      </button>
      <span>PHASE {{ String(active + 1).padStart(2, '0') }} / {{ String(phases.length).padStart(2, '0') }}</span>
      <button type="button" :disabled="active === phases.length - 1" @click="nextPhase">
        NEXT →
      </button>
    </footer>
  </main>
</template>
<style scoped>
.inference-flow { --line: color-mix(in srgb, var(--c-text) 15%, transparent); width: min(1560px, calc(100% - 2rem)); max-width: 100%; margin: 2rem auto 1rem; overflow-x: clip; color: var(--c-text); font-family: ui-monospace, SFMono-Regular, Menlo, monospace; }
.flow-header { display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; padding: .75rem 0; border-bottom: 1px solid var(--line); color: color-mix(in srgb, var(--c-text) 44%, transparent); font-size: .62rem; letter-spacing: .12em; }.flow-header a { color: inherit; text-decoration: none; }.flow-header > span:last-child { justify-self: end; }
.flow-intro { padding: 2.4rem 0 1.2rem; }.flow-intro p { margin: 0 0 .7rem; color: var(--c-accent); font-size: .62rem; letter-spacing: .15em; }.flow-intro h1 { max-width: 900px; margin: 0; font-family: inherit; font-size: clamp(2rem, 4.7vw, 4.8rem); font-weight: 400; line-height: .95; letter-spacing: -.055em; }
.phase-spine { position: relative; margin-top: 2rem; border-bottom: 1px solid var(--line); }
.phase-buttons { display: grid; }.phase-buttons button { position: relative; min-width: 0; padding: .9rem .35rem 1.15rem; color: color-mix(in srgb, var(--c-text) 34%, transparent); background: none; border: 0; font: .7rem ui-monospace, monospace; cursor: pointer; transition: color .35s ease; }.phase-buttons button::after { position: absolute; right: 18%; bottom: -1px; left: 18%; height: 1px; background: var(--c-accent); content: ''; opacity: 0; transform: scaleX(.35); transition: opacity .35s ease, transform .35s ease; }.phase-buttons button span,.phase-buttons button small { display: block; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }.phase-buttons button small { margin-top: .45rem; font-size: .53rem; letter-spacing: .08em; }.phase-buttons button.active { color: var(--c-accent); }.phase-buttons button.active::after { opacity: 1; transform: scaleX(1); }
.phase-stage { display: grid; grid-template-columns: minmax(340px, .34fr) minmax(0, 1.66fr); gap: clamp(1.25rem, 2.4vw, 3rem); align-items: center; min-height: 750px; border-top: 1px solid var(--line); border-bottom: 1px solid var(--line); }.phase-copy { min-width: 0; }.phase-copy span { color: var(--c-accent); font-size: .68rem; letter-spacing: .14em; }.phase-copy h2 { max-width: 100%; margin: .8rem 0 1rem; font-family: inherit; font-size: clamp(2rem, 2.7vw, 2.75rem); font-weight: 400; line-height: 1; letter-spacing: -.055em; }.phase-copy p { max-width: 320px; color: color-mix(in srgb, var(--c-text) 67%, transparent); font-family: system-ui, sans-serif; font-size: 1.05rem; line-height: 1.55; }.phase-copy strong { display: block; margin-top: 1.6rem; color: var(--c-accent); font-size: .65rem; font-weight: 400; letter-spacing: .12em; }
.phase-facts { display: grid; gap: .75rem; margin: 2rem 0 0; }.phase-facts div { padding-top: .6rem; border-top: 1px solid var(--line); }.phase-facts dt { color: color-mix(in srgb, var(--c-text) 36%, transparent); font-size: .52rem; letter-spacing: .12em; }.phase-facts dd { margin: .25rem 0 0; color: color-mix(in srgb, var(--c-text) 72%, transparent); font-size: .72rem; }
.phase-visual { min-width: 0; color: var(--c-accent); animation: visual-enter .8s cubic-bezier(.16,1,.3,1) both; }
.phase-visual svg { display: block; width: 100%; max-height: 730px; overflow: visible; }
.phase-visual text { fill: color-mix(in srgb, var(--c-text) 56%, transparent); font: 12px ui-monospace, monospace; text-anchor: middle; }
.phase-visual path,.phase-visual circle,.phase-visual rect { fill: color-mix(in srgb, var(--c-accent) 2%, var(--c-bg)); stroke: color-mix(in srgb, var(--c-accent) 58%, transparent); stroke-width: 1.1; }
.phase-visual .bright { fill: var(--c-text); }
.phase-visual .caption { fill: color-mix(in srgb, var(--c-accent) 74%, transparent); font-size: 10px; letter-spacing: .09em; }
.diagram-kicker { fill: color-mix(in srgb, var(--c-accent) 82%, transparent) !important; font-size: 9px !important; letter-spacing: .14em; text-anchor: start !important; }
.svg-title { fill: color-mix(in srgb, var(--c-text) 84%, transparent) !important; font-size: 11px !important; font-weight: 650 !important; letter-spacing: .025em; }
.svg-label,.wire-label { fill: color-mix(in srgb, var(--c-text) 42%, transparent) !important; font-size: 8px !important; letter-spacing: .055em; }
.svg-value { fill: color-mix(in srgb, var(--c-text) 67%, transparent) !important; font-size: 10px !important; }
.diagram-shell { fill: color-mix(in srgb, var(--c-accent) 2.5%, var(--c-bg)) !important; stroke: color-mix(in srgb, var(--c-accent) 44%, transparent) !important; }
.section-rule,.flow-wire,.response-wire,.queue-drop,.client-stack,.merge-tree,.matrix-bracket,.residual-rail,.residual-add,.kv-write,.mlp-bars,.layer-bracket,.head-slices,.cache-append-wire,.page-map-wire,.memory-read,.cache-read,.cache-write,.decode-loop,.lookup-wire,.decoder-merge { fill: none !important; }
.section-rule { stroke: color-mix(in srgb, var(--c-text) 14%, transparent) !important; }
.flow-wire,.queue-drop,.cache-append-wire,.page-map-wire,.memory-read,.cache-read,.cache-write,.decoder-merge { stroke: color-mix(in srgb, var(--c-accent) 68%, transparent) !important; stroke-width: 1.15 !important; stroke-dasharray: 7 9; stroke-linecap: round; animation: energy 1.9s linear infinite; }
.arrow-head { fill: color-mix(in srgb, var(--c-accent) 82%, transparent) !important; stroke: none !important; }
.flow-step { opacity: 0; animation: diagram-step-in .52s cubic-bezier(.16, 1, .3, 1) forwards; }
.flow-step.step-1 { animation-delay: .08s; }.flow-step.step-2 { animation-delay: .48s; }.flow-step.step-3 { animation-delay: .88s; }.flow-step.step-4 { animation-delay: 1.28s; }.flow-step.step-5 { animation-delay: 1.68s; }.flow-step.step-6 { animation-delay: 2.08s; }
.flow-link { opacity: 0; stroke-dasharray: 7 9 !important; animation-name: link-opacity, energy !important; animation-duration: .28s, 1.9s !important; animation-timing-function: ease-out, linear !important; animation-fill-mode: forwards, none !important; animation-iteration-count: 1, infinite !important; }
.flow-link.link-1 { animation-delay: .36s, .36s !important; }.flow-link.link-2 { animation-delay: .76s, .76s !important; }.flow-link.link-3 { animation-delay: 1.16s, 1.16s !important; }.flow-link.link-4 { animation-delay: 1.56s, 1.56s !important; }.flow-link.link-5 { animation-delay: 1.96s, 1.96s !important; }
.checkmark,.special-token,.http-method,.protocol-tag,.key-label,.value-label,.token-number { fill: var(--c-accent) !important; }
.browser-client text,.http-envelope text,.raw-message text,.chat-template text,.lookup-table text,.generated-ids > text,.client-render text { text-anchor: start; }
.browser-client .send-control,.scheduler-core,.model-worker,.merge-piece,.utf8-buffer { fill: color-mix(in srgb, var(--c-accent) 7%, var(--c-bg)) !important; }
.field { fill: var(--c-bg) !important; }.client-stack { stroke: color-mix(in srgb, var(--c-text) 18%, transparent) !important; }
.http-envelope .http-method { font-weight: 700; }.http-envelope .protocol-tag { font-size: 8px; }
.check-cell,.queue-slot { fill: color-mix(in srgb, var(--c-accent) 4%, var(--c-bg)) !important; }.queue-slot { animation: queue-fill 2.2s ease-in-out infinite; }.queue-slot:nth-of-type(2) { animation-delay: .2s; }.queue-slot:nth-of-type(3) { animation-delay: .4s; }.queue-slot:nth-of-type(4) { animation-delay: .6s; }
.response-wire { stroke: color-mix(in srgb, var(--c-accent) 36%, transparent) !important; stroke-dasharray: 9 8; animation: energy 4s linear infinite; }
.byte-row text { font-size: 7px; }.byte-row rect,.tensor-strip rect,.piece-buffer rect,.chunk-strip rect,.id-cell { fill: color-mix(in srgb, var(--c-accent) 5%, var(--c-bg)) !important; }
.merge-tree { stroke: color-mix(in srgb, var(--c-accent) 42%, transparent) !important; }.bpe-workbench .merge-piece { animation: token-fade .7s ease both; }.bpe-workbench .merge-piece:nth-of-type(2) { animation-delay: .18s; }
.tensor-strip text,.piece-buffer text,.chunk-strip text { font-size: 9px; }.model-tensors > .svg-label { text-anchor: start; }.model-tensors > .svg-value { text-anchor: end; }
.matrix-cell { fill: color-mix(in srgb, var(--c-accent) 5%, var(--c-bg)) !important; stroke: color-mix(in srgb, var(--c-accent) 24%, transparent) !important; }.matrix-cell.hot { fill: color-mix(in srgb, var(--c-accent) 28%, var(--c-bg)) !important; animation: matrix-pulse 1.6s ease-in-out infinite alternate; }
.matrix-bracket,.layer-bracket { stroke: color-mix(in srgb, var(--c-text) 28%, transparent) !important; }.pipeline-node rect,.attention-shell,.mlp-unit rect { fill: color-mix(in srgb, var(--c-accent) 4%, var(--c-bg)) !important; }.residual-rail,.residual-add { stroke: color-mix(in srgb, var(--c-text) 28%, transparent) !important; }.kv-write { stroke: var(--c-accent) !important; stroke-dasharray: 5 5; animation: energy 2.8s linear infinite; }
.attention-cell { fill: color-mix(in srgb, var(--c-accent) 24%, var(--c-bg)) !important; stroke: none !important; }.attention-cell.strong { fill: color-mix(in srgb, var(--c-accent) 74%, var(--c-bg)) !important; }.attention-cell.masked { fill: transparent !important; stroke: color-mix(in srgb, var(--c-text) 10%, transparent) !important; }.add-node { fill: var(--c-bg) !important; }.vertical-label { transform: rotate(-90deg); transform-box: fill-box; transform-origin: center; }
.mini-cache rect,.logit-bars rect,.vector-column rect,.weight-memory rect,.decode-cache g rect { fill: color-mix(in srgb, var(--c-accent) 18%, var(--c-bg)) !important; }.logit-bars rect:nth-child(5),.logit-bars.horizontal rect:nth-child(4) { fill: color-mix(in srgb, var(--c-accent) 72%, var(--c-bg)) !important; }.prefill-sweep { fill: url(#prefillBeam) !important; stroke: none !important; animation: prefill-sweep 3.8s ease-in-out infinite; }
.cache-page { fill: color-mix(in srgb, var(--c-accent) 6%, var(--c-bg)) !important; }.key-page { stroke: color-mix(in srgb, var(--c-accent) 64%, transparent) !important; }.value-page { stroke: color-mix(in srgb, var(--c-accent) 36%, transparent) !important; }.cache-page.newest { fill: color-mix(in srgb, var(--c-accent) 25%, var(--c-bg)) !important; animation: cache-write-pulse 1.6s ease-in-out infinite; }.head-slices { stroke: color-mix(in srgb, var(--c-accent) 25%, transparent) !important; }.cache-append-wire { animation-duration: 2s; }.page-table > .svg-label { text-anchor: start; }.page-table > .svg-value { text-anchor: end; }.physical-page { fill: color-mix(in srgb, var(--c-accent) 15%, var(--c-bg)) !important; }
.token-number { font-size: 24px !important; font-weight: 650; }.stack-layer { fill: color-mix(in srgb, var(--c-accent) 3%, var(--c-bg)) !important; }.stack-layer.back-1 { opacity: .55; }.stack-layer.back-2 { opacity: .28; }.memory-read,.cache-read { stroke-dasharray: 5 5; }.cache-write { stroke: var(--c-accent) !important; }.cache-read-label { text-anchor: end !important; }.sampler-funnel { fill: color-mix(in srgb, var(--c-accent) 3%, var(--c-bg)) !important; }.decode-loop { stroke: color-mix(in srgb, var(--c-accent) 48%, transparent) !important; stroke-dasharray: 9 7; animation: energy 3.4s linear infinite; }.logit-bars.horizontal text { text-anchor: end; font-size: 8px; }
.lookup-wire { stroke: color-mix(in srgb, var(--c-accent) 30%, transparent) !important; }.sse-transport > .svg-label,.sse-transport > .http-status { text-anchor: start; }.sse-transport > .content-type-value { text-anchor: end; }.sse-frame { opacity: 0; animation: stream-frame .55s ease forwards; }.sse-frame text:first-of-type { text-anchor: start; }.sse-frame text:last-of-type { text-anchor: end; }.stream-line { font-size: 11px !important; opacity: .28; }.stream-line.second { opacity: .58; }.stream-line.final { opacity: 1; font-size: 13px !important; }.typing-cursor { stroke: var(--c-accent) !important; animation: blink .8s steps(1) infinite; }
.layer-shell { fill: color-mix(in srgb, var(--c-accent) 1.5%, var(--c-bg)) !important; stroke: color-mix(in srgb, var(--c-accent) 38%, transparent) !important; }.layer-label { fill: color-mix(in srgb, var(--c-accent) 7%, var(--c-bg)) !important; stroke: color-mix(in srgb, var(--c-accent) 58%, transparent) !important; }.layer-title { fill: var(--c-accent) !important; font-size: 13px !important; font-weight: 650 !important; letter-spacing: .04em; }.layer-subtitle { fill: color-mix(in srgb, var(--c-text) 38%, transparent) !important; font-size: 8px !important; letter-spacing: .08em; }.infra-node rect,.capacity-pool rect,.runtime-worker rect { fill: color-mix(in srgb, var(--c-accent) 4%, var(--c-bg)) !important; }.region-cell,.tool-cell,.technique-cell { fill: color-mix(in srgb, var(--c-accent) 3%, var(--c-bg)) !important; }.runtime-tier { fill: color-mix(in srgb, var(--c-accent) 3%, var(--c-bg)) !important; }.techniques-tier { stroke-dasharray: 4 3; }.engine-tier { fill: color-mix(in srgb, var(--c-accent) 8%, var(--c-bg)) !important; }.framework-tier { fill: color-mix(in srgb, var(--c-accent) 5%, var(--c-bg)) !important; }.hardware-tier { fill: color-mix(in srgb, var(--c-accent) 11%, var(--c-bg)) !important; }.serving-wire,.layer-handoff,.runtime-feed,.telemetry-return,.request-stream,.user-fan { fill: none !important; stroke: color-mix(in srgb, var(--c-accent) 68%, transparent) !important; }.runtime-feed { stroke-dasharray: 5 5; animation: energy 2.6s linear infinite; }.request-stream { opacity: .28; stroke-dasharray: 8 9; animation: energy 3.2s linear infinite; }.lane-caption,.telemetry-label { fill: color-mix(in srgb, var(--c-accent) 62%, transparent) !important; font-size: 8px !important; letter-spacing: .06em; }.telemetry-return { stroke-dasharray: 6 7; }.traffic-source .svg-label { text-anchor: middle; }
.flow-wire,.response-wire,.queue-drop,.kv-write,.cache-append-wire,.page-map-wire,.memory-read,.cache-read,.cache-write,.decode-loop,.decoder-merge,.serving-wire,.layer-handoff,.runtime-feed,.telemetry-return,.request-stream { stroke: color-mix(in srgb, var(--c-accent) 68%, transparent) !important; stroke-width: 1.15 !important; stroke-dasharray: 7 9 !important; stroke-linecap: round; animation: energy 1.9s linear infinite; }
.flow-footer { display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; padding: 1rem 0; color: color-mix(in srgb, var(--c-text) 44%, transparent); font-size: .62rem; letter-spacing: .1em; }.flow-footer button { color: color-mix(in srgb, var(--c-text) 68%, transparent); background: none; border: 0; font: inherit; letter-spacing: inherit; cursor: pointer; }.flow-footer button:first-child { justify-self: start; }.flow-footer button:last-child { justify-self: end; }.flow-footer button:disabled { opacity: .18; cursor: default; }
@keyframes energy { to { stroke-dashoffset: -64; } }@keyframes visual-enter { from { opacity: 0; filter: blur(8px); transform: translateX(25px); } }@keyframes diagram-step-in { from { opacity: 0; filter: blur(7px); } to { opacity: 1; filter: blur(0); } }@keyframes link-opacity { from { opacity: 0; } to { opacity: 1; } }@keyframes token-fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }@keyframes matrix-pulse { to { opacity: .28; } }@keyframes prefill-sweep { 50% { transform: translateX(440px); } }@keyframes queue-fill { 50% { fill: color-mix(in srgb, var(--c-accent) 28%, var(--c-bg)); } }@keyframes cache-write-pulse { 50% { fill: color-mix(in srgb, var(--c-accent) 55%, var(--c-bg)); } }@keyframes stream-frame { to { opacity: 1; } }@keyframes blink { 50% { opacity: 0; } }
@media (max-width: 900px) { .inference-flow { margin-top: 3.5rem; }.flow-header { grid-template-columns: 1fr auto; }.flow-header > span { display: none; }.flow-intro { padding-top: 1.6rem; }.phase-stage { grid-template-columns: 1fr; gap: 1rem; min-height: auto; padding: 2.2rem 0; }.phase-copy p { margin-bottom: .5rem; }.phase-copy strong { margin-top: .8rem; }.phase-visual svg { max-height: 520px; }.phase-buttons button small { display: none; } }
@media (max-width: 560px) { .phase-buttons button { font-size: .55rem; }.phase-buttons button span { white-space: normal; }.phase-visual svg { max-height: 430px; }.flow-footer span { font-size: .5rem; } }
@media (prefers-reduced-motion: reduce) { .inference-flow * { animation-duration: .001ms !important; animation-delay: 0ms !important; animation-iteration-count: 1 !important; } }
</style>
0 commit comments
Comments
0
 (0)
Comment
You're not receiving notifications from this thread.

2 files remain


<script setup lang="ts">
useHead({
  title: 'Presentations - Rudraksh Karpe',
  meta: [
    { name: 'description', content: 'Interactive technical presentations by Rudraksh Karpe.' },
  ],
})
</script>

<template>
  <main class="presentations-index">
    <header>
      <span>VISUAL TALKS / 01</span>
      <h1>Presentations</h1>
      <p>Technical talks rebuilt as interactive, browser-native visual stories.</p>
    </header>

    <router-link class="talk-card" to="/presentations/inside-an-inference-request">
      <div class="talk-card__copy">
        <span class="talk-card__number">01 / INFERENCE SYSTEMS</span>
        <h2>What Really Happens Inside an AI Inference Request?</h2>
        <p>Follow one prompt through tokenization, prefill, the KV cache, autoregressive decode, and the final streamed response.</p>
        <div class="talk-card__meta">
          <span>Interactive workflow</span><span>7 chapters</span><span>Manual progression</span>
        </div>
      </div>
      <div class="talk-card__visual" aria-hidden="true">
        <i v-for="index in 7" :key="index" :style="{ '--index': index }" />
        <b>REQUEST</b><b>GPU</b><b>TOKEN</b>
      </div>
      <strong>Open presentation <span>↗</span></strong>
    </router-link>
  </main>
</template>

<style scoped>
.presentations-index { width: min(1050px, calc(100vw - 2rem)); margin: 4.5rem auto 6rem; color: var(--c-text); }
header { padding: 1.5rem 0 2.8rem; border-bottom: 1px solid color-mix(in srgb, var(--c-text) 14%, transparent); }
header > span,.talk-card__number,.talk-card__meta { color: var(--c-accent); font: .62rem ui-monospace, SFMono-Regular, Menlo, monospace; letter-spacing: .13em; text-transform: uppercase; }
h1 { margin: .8rem 0 .7rem; font-size: clamp(2.7rem, 7vw, 5.6rem); line-height: .95; letter-spacing: -.06em; }
header p { max-width: 580px; margin: 0; color: color-mix(in srgb, var(--c-text) 58%, transparent); }
.talk-card { position: relative; display: grid; grid-template-columns: 1.2fr .8fr; gap: 2rem; margin-top: 2.4rem; padding: clamp(1.5rem, 4vw, 3rem); overflow: hidden; color: inherit; background: color-mix(in srgb, var(--c-accent) 3%, var(--c-bg)); border: 1px solid color-mix(in srgb, var(--c-text) 15%, transparent); text-decoration: none; transition: border-color .25s ease, background .25s ease; }
.talk-card:hover { background: color-mix(in srgb, var(--c-accent) 5%, var(--c-bg)); border-color: color-mix(in srgb, var(--c-accent) 55%, transparent); }
.talk-card h2 { max-width: 600px; margin: 1rem 0 .9rem; font-size: clamp(1.9rem, 4vw, 3.5rem); line-height: 1; letter-spacing: -.045em; }
.talk-card p { max-width: 590px; margin: 0; color: color-mix(in srgb, var(--c-text) 62%, transparent); line-height: 1.65; }
.talk-card__meta { display: flex; flex-wrap: wrap; gap: 1rem; margin-top: 2rem; color: color-mix(in srgb, var(--c-text) 42%, transparent); letter-spacing: .06em; }
.talk-card__visual { position: relative; display: grid; grid-template-columns: repeat(7, 1fr); align-items: center; min-height: 230px; }
.talk-card__visual::before { content: ''; position: absolute; left: 0; right: 0; height: 1px; background: var(--c-accent); opacity: .35; }
.talk-card__visual i { position: relative; z-index: 1; width: calc(8px + var(--index) * 1px); aspect-ratio: 1; margin: auto; background: var(--c-bg); border: 1px solid var(--c-accent); border-radius: 50%; box-shadow: 0 0 18px color-mix(in srgb, var(--c-accent) 15%, transparent); animation: talk-pulse 1.8s ease-in-out calc(var(--index) * 100ms) infinite; }
.talk-card__visual b { position: absolute; color: color-mix(in srgb, var(--c-text) 38%, transparent); font: .55rem ui-monospace, monospace; letter-spacing: .1em; }
.talk-card__visual b:nth-of-type(1) { left: 0; top: 35%; }.talk-card__visual b:nth-of-type(2) { left: 48%; top: 35%; }.talk-card__visual b:nth-of-type(3) { right: 0; top: 35%; }
.talk-card > strong { position: absolute; right: 1.4rem; bottom: 1.2rem; color: color-mix(in srgb, var(--c-text) 55%, transparent); font: .7rem ui-monospace, monospace; font-weight: 400; }
.talk-card:hover > strong { color: var(--c-accent); }
@keyframes talk-pulse { 50% { background: var(--c-accent); transform: scale(1.35); } }
@media (max-width: 720px) { .talk-card { grid-template-columns: 1fr; }.talk-card__visual { min-height: 150px; }.talk-card > strong { position: static; } }
@media (prefers-reduced-motion: reduce) { .talk-card__visual i { animation: none; } }
</style>
