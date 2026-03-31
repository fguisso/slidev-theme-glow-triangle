<script setup lang="ts">
const props = defineProps<{
  id: string          // 'A01' … 'A10'
  year?: string       // default '2021'
  noName?: boolean    // hide the vulnerability name
}>()

interface OWASPItem {
  name: string
  color: 'red' | 'orange' | 'purple' | 'blue'
}

const OWASP: Record<string, OWASPItem> = {
  A01: { name: 'Broken Access Control',                  color: 'red'    },
  A02: { name: 'Cryptographic Failures',                 color: 'orange' },
  A03: { name: 'Injection',                              color: 'red'    },
  A04: { name: 'Insecure Design',                        color: 'orange' },
  A05: { name: 'Security Misconfiguration',              color: 'orange' },
  A06: { name: 'Vulnerable & Outdated Components',       color: 'orange' },
  A07: { name: 'Identification & Auth Failures',         color: 'purple' },
  A08: { name: 'Software & Data Integrity Failures',     color: 'blue'   },
  A09: { name: 'Security Logging & Monitoring Failures', color: 'blue'   },
  A10: { name: 'Server-Side Request Forgery',            color: 'red'    },
}

const colorTokens = {
  red:    { code: '#ff4d6d', name: 'rgba(255,77,109,0.85)',   codeBg: 'rgba(255,77,109,0.18)',  nameBg: 'rgba(255,77,109,0.07)',  border: 'rgba(255,77,109,0.35)'  },
  orange: { code: '#ffb347', name: 'rgba(255,179,71,0.85)',   codeBg: 'rgba(255,179,71,0.18)',  nameBg: 'rgba(255,179,71,0.07)',  border: 'rgba(255,179,71,0.35)'  },
  purple: { code: '#c084fc', name: 'rgba(192,132,252,0.85)',  codeBg: 'rgba(154,26,255,0.18)',  nameBg: 'rgba(154,26,255,0.07)',  border: 'rgba(154,26,255,0.35)'  },
  blue:   { code: '#818cf8', name: 'rgba(129,140,248,0.85)',  codeBg: 'rgba(110,110,255,0.18)', nameBg: 'rgba(110,110,255,0.07)', border: 'rgba(110,110,255,0.35)' },
}

const key = props.id.toUpperCase()
const year = props.year ?? '2021'
const entry = OWASP[key]
const tok = colorTokens[entry?.color ?? 'blue']
</script>

<template>
  <span
    class="owasp-code-chip"
    :style="{ borderColor: tok.border }"
  >
    <!-- Icon + Code share the same background -->
    <span class="owasp-code-chip__left" :style="{ background: tok.codeBg }">
      <span class="owasp-code-chip__icon">
        <svg
          viewBox="0 0 24 24"
          xmlns="http://www.w3.org/2000/svg"
          aria-hidden="true"
          :style="{ fill: tok.code }"
        ><path d="M15.897 20.503c-.384 0-1.782-2.489-1.97-3.198-.393-1.486-.308-2.114-.285-2.314.072-.613.667-.92.703-1.748.01-.256.14-1.535.243-2.534a1.723 1.723 0 0 1-.733-.343c.676.908-.32 1.995-1.767 3.443-1.536 1.536-4.945 2.961-4.945 2.961s1.425-3.41 2.961-4.945c1.13-1.129 2.04-1.983 2.816-1.983.22 0 .427.067.627.216a1.722 1.722 0 0 1-.343-.733c-.999.103-2.278.232-2.534.244-.829.036-1.135.63-1.747.702-.07.008-.194.024-.388.024-.36 0-.963-.054-1.926-.31-.772-.203-3.648-1.84-3.14-2.045.26-.105 1.087-.176 2.175-.176 1.047 0 2.337.066 3.596.23 1.57.205 3.01.463 3.992.656.016-.053.035-.104.058-.154l-1.004-.48s-.8-.92-.715-.984a.02.02 0 0 1 .012-.003c.126 0 .767.733.829.816l.605.202-.284-.249s-.388-1.438-.287-1.472h.004c.106 0 .459 1.25.489 1.34.07.06.303.152.596.32l-.308-.79s.14-1.305.243-1.305h.003c.105.021-.02 1.089-.047 1.221l.51.783a1.31 1.31 0 0 1 .463-.082c.184 0 .374.036.558.107-.236-.502-.218-1.025.095-1.338a.84.84 0 0 1 .353-.209.462.462 0 0 1 .457-.383c.127 0 .254.05.352.148a.497.497 0 0 1 .147.335c.151-.311.329-.73.317-.867-.03-.307-.386-.852-.39-.857a.076.076 0 0 1 .064-.119c.025 0 .05.012.064.035.016.023.381.582.414.927.018.198-.21.696-.333.95a2.227 2.227 0 0 1 .873.874c.245-.12.715-.334.927-.334l.024.001c.345.033.904.399.927.414a.076.076 0 0 1-.084.128c-.005-.004-.55-.36-.857-.39h-.015c-.15 0-.552.171-.852.317.12.004.242.053.335.147a.482.482 0 0 1 .012.681.459.459 0 0 1-.247.128.845.845 0 0 1-.21.354.924.924 0 0 1-.67.255c-.212 0-.441-.055-.667-.16.132.343.142.708.025 1.02l.783.51c.095-.019.666-.088.993-.088.13 0 .222.011.228.04.02.106-1.305.247-1.305.247l-.79-.308c.168.293.26.527.32.596.091.03 1.374.392 1.34.493-.004.012-.026.017-.063.017-.283 0-1.41-.304-1.41-.304l-.248-.284.202.605c.087.065.876.755.813.841-.004.005-.009.007-.016.007-.139 0-.967-.722-.967-.722l-.481-1.004a1.18 1.18 0 0 1-.154.058c.193.982.451 2.422.656 3.992.335 2.569.26 5.261.054 5.77-.016.041-.042.06-.076.06M12 24C5.373 24 0 18.627 0 12S5.373 0 12 0s12 5.373 12 12-5.373 12-12 12m0-22.153C6.393 1.847 1.847 6.393 1.847 12S6.393 22.153 12 22.153 22.153 17.607 22.153 12 17.607 1.847 12 1.847Z"/></svg>
      </span>
      <!-- Code -->
      <span
        class="owasp-code-chip__code"
        :style="{ color: tok.code }"
      >{{ key }}:{{ year }}</span>
    </span>
    <!-- Name -->
    <span
      v-if="!noName && entry"
      class="owasp-code-chip__name"
      :style="{ background: tok.nameBg, color: tok.name }"
    >{{ entry.name }}</span>
  </span>
</template>

<style scoped>
.owasp-code-chip__left {
  display: inline-flex;
  align-items: center;
  border-right: 1px solid rgba(255, 255, 255, 0.08);
}

.owasp-code-chip__icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.2rem 0.25rem 0.2rem 0.4rem;
}

.owasp-code-chip__icon svg {
  width: 1rem;
  height: 1rem;
  display: block;
}
</style>
