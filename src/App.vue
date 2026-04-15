<script setup>
import { ref, computed } from 'vue'

const text = ref('')
const mode = ref('gojuon')

const GOJUON = [
  ['あ', 'か', 'さ', 'た', 'な', 'は', 'ま', 'や', 'ら', 'わ'],
  ['い', 'き', 'し', 'ち', 'に', 'ひ', 'み', '', 'り', ''],
  ['う', 'く', 'す', 'つ', 'ぬ', 'ふ', 'む', 'ゆ', 'る', 'を'],
  ['え', 'け', 'せ', 'て', 'ね', 'へ', 'め', '', 'れ', ''],
  ['お', 'こ', 'そ', 'と', 'の', 'ほ', 'も', 'よ', 'ろ', 'ん'],
  ['ー', '、', '。', '？', '！', '', '', '', ''],
]

const DAKUTEN = [
  ['が', 'ぎ', 'ぐ', 'げ', 'ご'],
  ['ざ', 'じ', 'ず', 'ぜ', 'ぞ'],
  ['だ', 'ぢ', 'づ', 'で', 'ど'],
  ['ば', 'び', 'ぶ', 'べ', 'ぼ'],
]

const HANDAKUTEN = [['ぱ', 'ぴ', 'ぷ', 'ぺ', 'ぽ']]

const SMALL = [
  ['ぁ', 'ぃ', 'ぅ', 'ぇ', 'ぉ'],
  ['ゃ', 'ゅ', 'ょ', '', ''],
  ['っ', '', '', '', ''],
]

const phrases = ref([
  'おはようございます',
  'ありがとうございます',
  'すみません',
  'よろしくお願いします',
  'トイレに行きたいです',
  'お水が欲しいです',
])

const activeGrid = computed(() => {
  switch (mode.value) {
    case 'dakuten':
      return DAKUTEN
    case 'handakuten':
      return HANDAKUTEN
    case 'small':
      return SMALL
    default:
      return GOJUON
  }
})

const gridColsClass = computed(() =>
  mode.value === 'gojuon' ? 'kbd-grid--10' : 'kbd-grid--5',
)

function setMode(next) {
  mode.value = mode.value === next ? 'gojuon' : next
}

function addChar(char) {
  if (!char) return
  text.value += char
}

function addPhrase(phrase) {
  text.value += phrase
}

function deleteChar() {
  text.value = text.value.slice(0, -1)
}

function clearText() {
  text.value = ''
}

function speak() {
  if (!text.value.trim()) return
  const synth = window.speechSynthesis
  synth.cancel()
  const uttr = new SpeechSynthesisUtterance(text.value)
  uttr.lang = 'ja-JP'
  uttr.rate = 1
  synth.speak(uttr)
}
</script>

<template>
  <div class="app">
    <header class="app__header">
      <h1 class="app__title">フィンガーボードAAC</h1>
      <p class="app__hint">同じ「濁点／半濁点／小文字」ボタンでもう一度押すと五十音に戻ります</p>
    </header>

    <section class="display" aria-label="入力した文章">
      <output class="display__out" aria-live="polite">{{ text }}</output>
    </section>

    <section class="kbd-section" aria-label="文字盤">
      <div class="kbd-grid" :class="gridColsClass">
        <template v-for="(row, ri) in activeGrid">
          <template v-for="(cell, ci) in row">
            <button
              v-if="cell"
              :key="`k-${ri}-${ci}`"
              type="button"
              class="key"
              @click="addChar(cell)"
            >
              {{ cell }}
            </button>
            <span v-else :key="`s-${ri}-${ci}`" class="key-spacer" aria-hidden="true"></span>
          </template>
        </template>
      </div>
    </section>

    <section class="controls" aria-label="操作">
      <button
        type="button"
        class="ctrl ctrl--mode"
        :aria-pressed="mode === 'dakuten'"
        @click="setMode('dakuten')"
      >
        濁点
      </button>
      <button
        type="button"
        class="ctrl ctrl--mode"
        :aria-pressed="mode === 'handakuten'"
        @click="setMode('handakuten')"
      >
        半濁点
      </button>
      <button
        type="button"
        class="ctrl ctrl--mode"
        :aria-pressed="mode === 'small'"
        @click="setMode('small')"
      >
        小文字
      </button>
      <button type="button" class="ctrl" aria-label="1文字削除" @click="deleteChar">←</button>
      <button type="button" class="ctrl" aria-label="すべて削除" @click="clearText">C</button>
      <button type="button" class="ctrl ctrl--speak" @click="speak">読上</button>
    </section>

    <section class="phrases" aria-label="定型文">
      <h2 class="phrases__label">定型文</h2>
      <div class="phrases__list">
        <button
          v-for="(p, i) in phrases"
          :key="i"
          type="button"
          class="phrase"
          @click="addPhrase(p)"
        >
          {{ p }}
        </button>
      </div>
    </section>
  </div>
</template>
