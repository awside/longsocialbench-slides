<script setup>
import { ref } from 'vue'

const items = [
  {
    question: 'Why is a conversation tree more useful than a flat list of comments?',
    key: 'Reply relationships.',
    answer: 'A tree shows who replied to whom and how different branches of the conversation develop.',
  },
  {
    question: 'Why isn’t keyword search enough to understand a conversation?',
    key: 'Context matters.',
    answer: 'Relevant replies may use different words, and their meaning often depends on the comments they respond to.',
  },
  {
    question: 'Why do models struggle even when given the right comments?',
    key: 'Evidence interpretation.',
    answer: 'Finding the right comments does not guarantee understanding their meaning, intent, or role in the discussion.',
  },
]

const open = ref(items.map(() => false))
// Independent toggles: an answer stays up once opened, so all three can be on
// screen together by the end. Slide 13 is top-aligned and the rows are tight
// enough for that; the layout shifts if the answers get longer.
const toggle = i => { open.value = open.value.map((v, j) => (j === i ? !v : v)) }
</script>

<template>
  <div class="last-card card-panel qa">
    <div v-for="(it, i) in items" :key="i" class="qa-row" :class="{ open: open[i] }">
      <button
        class="qa-q"
        type="button"
        :aria-expanded="open[i]"
        :aria-controls="`qa-answer-${i}`"
        @click.stop="toggle(i)"
      >
        <span class="last-num">{{ i + 1 }}</span>
        <span class="qa-text">{{ it.question }}</span>
        <svg class="qa-chevron" viewBox="0 0 16 16" aria-hidden="true">
          <path d="M4 6.5 8 10.5l4-4" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
      </button>
      <Transition name="qa-fade">
        <p v-if="open[i]" :id="`qa-answer-${i}`" class="qa-a">
          <b>{{ it.key }}</b> {{ it.answer }}
        </p>
      </Transition>
    </div>
  </div>
</template>

<style scoped>
.qa { padding: 2px 28px; }
.qa-row { padding: 12px 0; border-bottom: 1px solid var(--line-soft); }
.qa-row:last-child { border-bottom: 0; padding-bottom: 8px; }
.qa-q {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  width: 100%;
  padding: 0;
  border: 0;
  background: none;
  text-align: left;
  cursor: pointer;
  font: inherit;
  color: inherit;
}
.qa-q:focus-visible { outline: 2px solid var(--teal); outline-offset: 6px; border-radius: 4px; }
.qa-text { flex: 1; color: var(--text); font-size: 15.5px; font-weight: 600; line-height: 1.42; }
.qa-chevron {
  flex: 0 0 14px;
  width: 14px;
  height: 14px;
  margin-top: 6px;
  color: var(--teal);
  opacity: .45;
  transition: transform .25s ease, opacity .25s ease;
}
.qa-q:hover .qa-chevron { opacity: 1; }
.qa-row.open .qa-chevron { transform: rotate(180deg); opacity: 1; }
.qa-a {
  margin: 7px 0 2px 44px !important;
  padding: 8px 14px;
  border: 1px solid rgba(47, 116, 110, .28);
  border-radius: 10px;
  background: linear-gradient(180deg, #ecf6f3 0%, #e0efe9 100%);
  box-shadow:
    0 0 0 1px rgba(255, 255, 255, .8) inset,
    0 0 0 4px rgba(47, 116, 110, .05),
    0 5px 16px rgba(47, 116, 110, .14),
    0 0 30px rgba(47, 116, 110, .26);
  color: var(--text);
  font-size: 13.5px;
  line-height: 1.4;
}
.qa-a b { color: var(--teal); font-weight: 680; }

.qa-fade-enter-active { transition: opacity .28s ease, transform .28s ease; }
.qa-fade-enter-from { opacity: 0; transform: translateY(-5px); }
.qa-fade-leave-active { transition: opacity .18s ease; }
.qa-fade-leave-to { opacity: 0; }

@media (prefers-reduced-motion: reduce) {
  .qa-a, .qa-chevron { transition: none !important; }
  .qa-fade-enter-from { transform: none; }
}
</style>
