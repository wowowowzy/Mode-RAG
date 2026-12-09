<script setup lang="ts">
import { computed, ref } from 'vue'
import MarkdownBlock from './MarkdownBlock.vue'

/**
 * 把 debate_v1 输出渲染成结构化视图：两方 stance 卡片 + verdict。
 * 认得 stances 数组就渲染；否则退化为缩进 JSON 或原文。
 */
const props = defineProps<{ text: string | null }>()

interface Stance {
  label: string
  thesis: string
  evidence: string
  objections: string
  concessions: string
}

const showRaw = ref(false)

function unwrapJson(raw: string): string {
  const trimmed = raw.trim()
  const fenced = trimmed.match(/```(?:json)?\s*([\s\S]*?)```/i)
  const body = fenced ? fenced[1].trim() : trimmed
  const start = body.indexOf('{')
  const end = body.lastIndexOf('}')
  return start >= 0 && end > start ? body.slice(start, end + 1) : body
}

/** 从可能带 preamble / 围栏的文本里取出 debate JSON 对象。 */
const debate = computed<{ stances: Stance[]; verdict: Record<string, unknown> } | null>(() => {
  const raw = props.text?.trim()
  if (!raw) return null
  try {
    const parsed = JSON.parse(unwrapJson(raw)) as { stances?: unknown; verdict?: unknown }
    if (!Array.isArray(parsed.stances) || parsed.stances.length === 0) return null
    const stances: Stance[] = parsed.stances.map((item: Record<string, unknown>) => ({
      label: String(item.label ?? '—'),
      thesis: String(item.thesis ?? ''),
      evidence: String(item.evidence ?? ''),
      objections: String(item.objections ?? ''),
      concessions: String(item.concessions ?? '')
    }))
    const verdict = parsed.verdict && typeof parsed.verdict === 'object'
      ? parsed.verdict as Record<string, unknown>
      : {}
    return { stances, verdict }
  } catch {
    return null
  }
})

/** JSON 之前的推理说明，单独收起。 */
const preamble = computed(() => {
  const raw = props.text?.trim()
  if (!raw || !debate.value) return ''
  const fence = raw.match(/```(?:json)?\s*[\s\S]*?```/i)
  const before = fence ? raw.slice(0, fence.index) : raw.slice(0, raw.indexOf('{'))
  return before.trim()
})

/** 非 debate 但确实是 JSON 时缩进显示。 */
const otherJson = computed(() => {
  const raw = props.text?.trim()
  if (!raw) return null
  try {
    return JSON.stringify(JSON.parse(unwrapJson(raw)), null, 2)
  } catch {
    return null
  }
})

const verdictText = computed(() => {
  const v = debate.value?.verdict
  if (!v) return []
  const out: { key: string; label: string; value: string }[] = []
  const labels: Record<string, string> = {
    decision: '决定', summary: '结论摘要', error_cost: '错误代价',
    evidence_strength: '证据强度', option_value: '等待价值', next_evidence: '下一步证据'
  }
  for (const [key, label] of Object.entries(labels)) {
    if (v[key] !== undefined && v[key] !== null && typeof v[key] !== 'object') {
      out.push({ key, label, value: String(v[key]) })
    }
  }
  return out
})

const verdictLists = computed(() => {
  const v = debate.value?.verdict
  if (!v) return []
  const out: { key: string; label: string; items: string[] }[] = []
  const labels: Record<string, string> = { threshold: '上线门槛', fallback: '兜底措施' }
  for (const [key, label] of Object.entries(labels)) {
    const val = v[key]
    if (Array.isArray(val) && val.length) {
      out.push({ key, label, items: val.map((x) => String(x)) })
    }
  }
  return out
})
</script>

<template>
  <div class="px-4 py-4">
    <template v-if="debate && !showRaw">
      <details v-if="preamble" class="mb-3 rounded-lg border border-white/8 bg-[#3a3a3c] px-3 py-2">
        <summary class="cursor-pointer text-xs text-white/50">模型的推理说明</summary>
        <div class="mt-2"><MarkdownBlock :text="preamble" /></div>
      </details>

      <p class="mb-3 text-xs text-white/50">{{ debate.stances.length }} 方立场</p>

      <div class="space-y-3">
        <article
          v-for="(stance, i) in debate.stances"
          :key="i"
          class="rounded-lg border border-white/8 bg-[#3a3a3c] p-3"
        >
          <h3 class="font-serif text-sm font-semibold text-white/95">{{ stance.label }}</h3>
          <dl class="mt-2 space-y-2 text-xs leading-relaxed">
            <div v-if="stance.thesis">
              <dt class="text-white/40">主张</dt>
              <dd class="mt-0.5 text-white/80">{{ stance.thesis }}</dd>
            </div>
            <div v-if="stance.evidence">
              <dt class="text-white/40">证据</dt>
              <dd class="mt-0.5 text-white/80">{{ stance.evidence }}</dd>
            </div>
            <div v-if="stance.objections">
              <dt class="text-white/40">对对方最强论点的回应</dt>
              <dd class="mt-0.5 text-white/80">{{ stance.objections }}</dd>
            </div>
            <div v-if="stance.concessions">
              <dt class="text-white/40">让步</dt>
              <dd class="mt-0.5 text-white/80">{{ stance.concessions }}</dd>
            </div>
          </dl>
        </article>
      </div>

      <div v-if="verdictText.length || verdictLists.length" class="mt-5 border-t border-white/8 pt-4">
        <h3 class="font-serif text-sm font-semibold text-white/95">裁决</h3>
        <dl class="mt-2 space-y-2 text-xs leading-relaxed">
          <div v-for="row in verdictText" :key="row.key">
            <dt class="text-white/40">{{ row.label }}</dt>
            <dd class="mt-0.5 text-white/80">{{ row.value }}</dd>
          </div>
        </dl>
        <div v-for="row in verdictLists" :key="row.key" class="mt-3">
          <p class="text-white/40">{{ row.label }}</p>
          <ul class="mt-1 space-y-1">
            <li v-for="(item, i) in row.items" :key="i" class="flex gap-2 text-white/80">
              <span class="text-white/30">{{ i + 1 }}.</span><span>{{ item }}</span>
            </li>
          </ul>
        </div>
      </div>
    </template>

    <pre
      v-else-if="otherJson"
      class="max-h-[52vh] overflow-y-auto whitespace-pre-wrap break-words font-mono text-xs leading-relaxed text-white/80"
    >{{ otherJson }}</pre>
    <MarkdownBlock v-else-if="text?.trim()" :text="text" />
    <p v-else class="text-xs text-white/40">（无输出）</p>

    <button
      v-if="debate"
      type="button"
      class="mt-4 rounded-md border border-white/12 px-2.5 py-1 text-[11px] text-white/50 transition-colors duration-200 ease-out hover:bg-white/5"
      @click="showRaw = !showRaw"
    >
      {{ showRaw ? '看结构化视图' : '看原始 JSON' }}
    </button>
  </div>
</template>
