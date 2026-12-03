<script setup>
const url = 'https://ksagithub1.github.io/longsocialbench-paper-presentation/demo/'

const rounds = [
  { icon: '/icons/feather/git-branch.svg', name: 'Untangle', what: 'Follow one argument through a flat list.' },
  { icon: '/icons/feather/message-circle.svg', name: 'Be the AI', what: 'Answer 2 questions using only the list.' },
  { icon: '/icons/feather/search.svg', name: 'Beat the search', what: 'Pick the 3 most useful messages, then race keyword search.' },
  { icon: '/icons/feather/check-circle.svg', name: 'Judge it', what: 'Sort 6 replies: for, against, or off topic.' },
]
</script>

<template>
  <div class="demo-layout">
    <div class="demo-left">
      <div class="demo-card card-panel">
        <p class="demo-step"><span class="demo-num">1</span><span>Open the link to begin the game.</span></p>
        <p class="demo-step"><span class="demo-num">2</span><span>There are <b>4 rounds</b>.</span></p>
        <p class="demo-step"><span class="demo-num">3</span><span>Finish and see <b>your score</b> compared to frontier models from earlier this year.</span></p>
      </div>
      <div class="demo-card card-panel demo-q">
        <p class="demo-q-label">THE FOUR ROUNDS · ABOUT 5 MINUTES</p>
        <div class="demo-rounds">
          <p class="demo-round" v-for="(r, i) in rounds" :key="r.name">
            <span class="demo-round-num">{{ i + 1 }}</span>
            <img :src="r.icon" alt="" />
            <span class="demo-round-body"><b>{{ r.name }}</b>{{ r.what }}</span>
          </p>
        </div>
      </div>
    </div>

    <div class="demo-right card-panel">
      <a class="demo-qr-link" :href="url" target="_blank" rel="noreferrer" aria-label="Open the demo">
        <img src="/longsocial-demo-qr.svg" alt="QR code linking to the demo" />
      </a>
      <p class="demo-url">ksagithub1.github.io/longsocialbench-paper-presentation/demo</p>
    </div>
  </div>
</template>

<style scoped>
.demo-layout {
  display: grid;
  grid-template-columns: minmax(0, 1.25fr) minmax(230px, .75fr);
  gap: 22px;
  width: 100%;
  max-width: 900px;
  margin: 16px auto 0;
  align-items: stretch;
}
.demo-left { display: flex; flex-direction: column; gap: 14px; }
.demo-card { padding: 16px 20px; }
.demo-left .demo-card:last-child { flex: 1; }
.demo-step { display: flex; align-items: flex-start; gap: 12px; margin: 0 0 12px !important; color: var(--text); font-size: 14.5px; line-height: 1.4; }
.demo-step:last-child { margin-bottom: 0 !important; }
.demo-step b { font-weight: 680; }
.demo-num {
  flex: 0 0 24px;
  height: 24px;
  display: grid;
  place-items: center;
  margin-top: 1px;
  border-radius: 50%;
  background: var(--teal);
  color: #fff;
  font-size: 13px;
  font-weight: 700;
}
.demo-q { border-color: #ddcfa9; background: #f5efdf; }
.demo-q-label { margin: 0 0 8px !important; color: var(--gold); font-size: 10px; font-weight: 700; letter-spacing: .12em; }
.demo-rounds { display: flex; flex-direction: column; gap: 9px; }
.demo-round { display: grid; grid-template-columns: 18px 14px minmax(0, 1fr); align-items: start; gap: 8px; margin: 0 !important; color: var(--text); font-size: 13.5px; line-height: 1.35; }
.demo-round b { display: block; font-weight: 680; }
.demo-round img { width: 14px; height: 14px; margin-top: 3px; opacity: .55; }
.demo-round-num {
  flex: 0 0 18px;
  height: 18px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #fff;
  color: var(--gold);
  font-size: 11px;
  font-weight: 700;
}
.demo-right {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 20px;
}
.demo-qr-link {
  display: block;
  width: 250px;
  height: 250px;
  padding: 10px;
  border: 1px solid var(--line-soft);
  border-radius: 12px;
  background: #fff;
}
.demo-qr-link img { display: block; width: 100%; height: 100%; }
.demo-url { margin: 0 !important; color: var(--muted); font-size: 11.5px; text-align: center; word-break: break-word; }
</style>
