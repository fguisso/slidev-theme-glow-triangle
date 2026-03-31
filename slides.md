---
theme: ./
title: "glow-triangle"
info: |
  Theme showcase — glow-triangle para Slidev.
  Todos os layouts, componentes e animações.
transition: fade
colorSchema: dark
highlighter: shiki
fonts:
  sans: Inter
  serif: Space Grotesk
  mono: JetBrains Mono
---

---
layout: cover
---

# <span class="gradient-text">glow-triangle</span>

Tema Slidev com triângulos animados e style guide guisso.dev

<TalkAvatarBadge avatar="/img/avatar.jpg" photo="/img/photo.png" class="mt-6" />

---
layout: default
---

# Agenda

<div class="eyebrow">O que vamos ver</div>

<v-clicks>

- **01 Layouts** → cover, default, two-cols, center, section
- **02 Tipografia** → fontes, eyebrow, gradient text, pills
- **03 Componentes** → GlowBox, Callout, Chip, Breakdown
- **04 Projetos** → FeatureCardProject, TalkAvatarBadge
- **05 Segurança** → OWASPChip
- **06 Código** → syntax highlight, line focus, magic move
- **07 Diagramas** → Mermaid sequence e graph LR
- **08 Animações** → v-click, frontmatter triangles

</v-clicks>

---
layout: section
triangleOpacity: 0.8
triangleSeed: layouts
---

<div class="eyebrow">Parte 01</div>

# Layouts

cover · default · two-cols · center · section

---
layout: default
---

# Layout: `default`

<div class="eyebrow">O layout base</div>

Este é o layout padrão. Título no topo, conteúdo livre abaixo.

```md
---
layout: default
---

# Título do Slide

Conteúdo aqui — listas, código, componentes...
```

<Callout type="tip" title="Frontmatter do slide">

Cada slide pode ter seu próprio `layout`, `triangleSeed`, `triangleHue` e `triangleOpacity`.

</Callout>

---
layout: two-cols
---

# Layout: `two-cols`

<div class="eyebrow">Duas colunas</div>

Coluna esquerda para conteúdo principal.

```md
---
layout: two-cols
---

# Título

Conteúdo esquerdo...

::right::

Conteúdo direito...
```

::right::

# Coluna Direita

Use `::right::` no markdown para separar.

<GlowBox color="purple" class="mt-4">

Ideal para comparações, antes/depois, ou código + explicação.

</GlowBox>

---
layout: center
---

<div class="display-special text-6xl font-bold gradient-text">42</div>

## Layout: `center`

Centraliza o conteúdo. Ótimo para estatísticas e citações de impacto.

---
layout: section
triangleOpacity: 0.7
triangleSeed: typo
---

<div class="eyebrow">Parte 02</div>

# Tipografia

Fontes, eyebrow, gradientes e pills

---
layout: default
---

# Eyebrow — Rótulos de Contexto

<div class="eyebrow">Utilitários de texto</div>

A classe `.eyebrow` cria um rótulo acima do título, indicando seção ou contexto.

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

**Uso básico:**

```html
<div class="eyebrow">Seção 01</div>

# Título Principal
```

<div class="mt-4">
  <div class="eyebrow">Segurança</div>
  <h3 class="m-0">Supply Chain Attacks</h3>
</div>

<div class="mt-4">
  <div class="eyebrow" style="color: var(--secondary)">Autorização</div>
  <h3 class="m-0">RBAC no Kubernetes</h3>
</div>

<div class="mt-4">
  <div class="eyebrow" style="color: var(--highlight)">Infraestrutura</div>
  <h3 class="m-0">Cluster Hardening</h3>
</div>

</div>
<div>

**Variações de cor:**

```html
<!-- Verde (padrão) -->
<div class="eyebrow">Segurança</div>

<!-- Roxo — autorização, acesso -->
<div class="eyebrow"
  style="color: var(--secondary)">
  Autorização
</div>

<!-- Azul — infra, k8s, rede -->
<div class="eyebrow"
  style="color: var(--highlight)">
  Infraestrutura
</div>
```

</div>
</div>

---
layout: default
---

# Tipografia — Fontes do Tema

<div class="eyebrow">Sistema tipográfico</div>

<div class="flex flex-col gap-3 mt-3">

<TextSample label="Space Grotesk — títulos e display">
  <span style="font-family: 'Space Grotesk', sans-serif; font-size: 1.6rem; font-weight: 700; color: #f5f5ff; letter-spacing: -0.02em">The quick brown fox jumps</span>
</TextSample>

<TextSample label="Inter — corpo de texto e UI">
  <span style="font-family: 'Inter', sans-serif; font-size: 1rem; color: #a8a9bb; line-height: 1.6">The quick brown fox jumps over the lazy dog. Texto de parágrafo.</span>
</TextSample>

<TextSample label="JetBrains Mono — código">
  <span style="font-family: 'JetBrains Mono', monospace; font-size: 0.9rem; color: #00ff7f">kubectl get pods -n production --watch</span>
</TextSample>

<TextSample label="Oferta do Dia — display especial">
  <span style="font-family: 'Oferta do Dia', sans-serif; font-size: 1.8rem; font-weight: 700; background: linear-gradient(90deg,#00ff7f,#9a1aff,#6e6eff); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text">glow-triangle</span>
</TextSample>

</div>

---
layout: two-cols
---

# Componente: `TextSample`

<div class="eyebrow">Textos e frases em destaque</div>

Painel com rótulo opcional para exibir qualquer texto estilizado — fonte, frase, citação, dado.

```html
<TextSample label="rótulo">
  conteúdo livre aqui
</TextSample>
```

Aceita qualquer markup no slot: classes utilitárias, inline styles, gradient text, componentes.

::right::

<div class="flex flex-col gap-3 mt-8">

<TextSample label="citação de impacto">
  <span class="gradient-text display-special" style="font-size: 1.5rem; font-weight: 700">"Segurança não é feature, é fundação."</span>
</TextSample>

<TextSample label="dado / estatística">
  <span style="font-family: 'Space Grotesk'; font-size: 2rem; font-weight: 700; color: #00ff7f">94%</span>
  <span style="font-size: 0.8rem; color: #a8a9bb; margin-left: 0.5rem">dos ataques exploram configuração errada</span>
</TextSample>

<TextSample label="comando de referência">
  <span style="font-family: 'JetBrains Mono'; font-size: 0.85rem; color: #6e6eff">trivy image --severity HIGH,CRITICAL nginx:latest</span>
</TextSample>

<TextSample>
  <span style="font-family: 'Space Grotesk'; font-size: 1rem; color: #a8a9bb; font-style: italic">"Shift left não é sobre ferramentas. É sobre cultura."</span>
</TextSample>

</div>

---
layout: default
---

# Pills — Badges Inline

<div class="eyebrow">Tipografia utilitária</div>

Use `.pill` com modificadores de cor para tags e badges inline.

```html
<span class="pill pill-green">Go</span>
<span class="pill pill-red">Critical</span>
```

<div class="mt-4 flex gap-3 flex-wrap">
  <span class="pill">default</span>
  <span class="pill pill-green">Go</span>
  <span class="pill pill-purple">Security</span>
  <span class="pill pill-blue">K8s</span>
  <span class="pill pill-red">Critical</span>
  <span class="pill pill-orange">Warning</span>
</div>

<div class="mt-5">

**Pills inline em texto:**

<p class="text-muted mt-2">Detectamos uma vulnerabilidade <span class="pill pill-red">CVE-2024-1234</span> na dependência <code>jwt-go</code> <span class="pill pill-orange">v3.2.0</span> — recomendamos atualizar para <span class="pill pill-green">v4.5.1</span>.</p>

</div>

<Callout type="info" class="mt-4">

Para badges maiores e isolados, use `<Chip>`. Pills são para uso inline no fluxo do texto.

</Callout>

---
layout: section
triangleOpacity: 0
triangleSeed: components
triangleHue: -20
---

<div class="eyebrow">Parte 03</div>

# Componentes

GlowBox · Callout · Chip · Breakdown

---
layout: default
---

# Componente: `GlowBox`

<div class="eyebrow">Painéis com destaque</div>

Painel com glow interno, borda colorida e triângulo decorativo.

```html
<GlowBox title="Título opcional" color="green">
  Conteúdo — aceita markdown e outros componentes.
</GlowBox>
```

<div class="grid grid-cols-3 gap-3 mt-4">

<GlowBox title="green" color="green">

Autenticação, sucesso, validações positivas.

</GlowBox>

<GlowBox title="purple" color="purple">

Autorização, permissões, controle de acesso.

</GlowBox>

<GlowBox title="blue" color="blue">

Infraestrutura, rede, configuração de transporte.

</GlowBox>

</div>

---
layout: two-cols
---

# Componente: `Callout`

<div class="eyebrow">Blocos de atenção</div>

Bloco de destaque semântico. Prop `type`: `info`, `tip`, `warn`, `danger`.

```html
<Callout type="info">mensagem</Callout>
<Callout type="tip" title="Boas Práticas">
  mensagem
</Callout>
<Callout type="warn" title="Atenção">
  mensagem
</Callout>
<Callout type="danger" title="Crítico">
  mensagem
</Callout>
```

::right::

<div class="mt-8">

<Callout type="info">Contexto ou referência neutra.</Callout>
<Callout type="tip" title="Boas Práticas">Use TTL curto em tokens.</Callout>
<Callout type="warn" title="Atenção">Não use `root token` do Vault em produção.</Callout>
<Callout type="danger" title="Vulnerabilidade">Credenciais hardcoded são detectáveis via `git log`.</Callout>

</div>

---
layout: default
---

# Componente: `Chip`

<div class="eyebrow">Badges de tecnologia</div>

Badge circular maior, ideal para tech stack e status. Props: `color` — `green`, `purple`, `blue`, `orange`, `red`.

```html
<Chip color="green">Go</Chip>   <Chip color="purple">Security</Chip>
```

<div class="flex gap-3 flex-wrap mt-4">
  <Chip>Default</Chip>
  <Chip color="green">Go</Chip>
  <Chip color="purple">Security</Chip>
  <Chip color="blue">Kubernetes</Chip>
  <Chip color="orange">Warning</Chip>
  <Chip color="red">Critical</Chip>
</div>

<div class="mt-5">

**Chips tech stack da talk:**

<div class="flex gap-3 flex-wrap mt-2">
  <Chip color="green">Go 1.23</Chip>
  <Chip color="blue">K8s 1.31</Chip>
  <Chip color="purple">AppSec</Chip>
  <Chip color="orange">SBOM</Chip>
  <Chip>Open Source</Chip>
</div>

</div>

---
layout: default
---

# Componente: `Breakdown`

<div class="eyebrow">Decomposição visual</div>

Decompõe comando, URL ou string em partes anotadas. Cada segmento tem fundo colorido, linha e label.

```html
<Breakdown :parts="[
  { text: 'https://', label: 'protocol', color: '#9a1aff' },
  { text: 'api.example.com', label: 'host', sub: 'domínio', color: '#00ff7f' },
  { text: '/v1/users', label: 'path', color: '#6e6eff' },
  { text: '?limit=10', label: 'query', color: '#ffb347' },
]" />
```

<div class="mt-6">
<Breakdown :parts="[
  { text: 'https://', label: 'protocol', color: '#9a1aff' },
  { text: 'api.example.com', label: 'host', sub: 'domínio', color: '#00ff7f' },
  { text: '/v1/users', label: 'path', color: '#6e6eff' },
  { text: '?limit=10', label: 'query', color: '#ffb347' },
]" />
</div>

---
layout: default
---

# `Breakdown` — Anatomia de um Comando

<div class="eyebrow">Decomposição visual</div>

<div class="mt-8">
<Breakdown :parts="[
  { text: 'kubectl',   label: 'CLI',       color: '#00ff7f' },
  { text: ' get ',     label: 'verb',      color: '#6e6eff' },
  { text: 'pods',      label: 'resource',  color: '#9a1aff' },
  { text: ' -n ',      label: 'flag',      color: '#a8a9bb' },
  { text: 'prod',      label: 'namespace', color: '#ffb347' },
  { text: ' --watch',  label: 'watch',     color: '#ff4d6d' },
]" />
</div>

---
layout: section
triangleOpacity: 0
triangleSeed: projects
triangleHue: 30
---

<div class="eyebrow">Parte 04</div>

# Projetos & Speaker

FeatureCardProject · TalkAvatarBadge

---
layout: default
---

# Componente: `FeatureCardProject`

<div class="eyebrow">Apresentando projetos</div>

Card para destacar projetos pessoais, ferramentas open source ou iniciativas.

```html
<FeatureCardProject
  name="glow-triangle" icon="△"
  tagline="Slidev theme com triângulos animados"
  :tags="['Slidev', 'Vue']" status="active"
  color="green" url="github.com/fguisso/glow-triangle"
/>
```

<div class="grid grid-cols-2 gap-4 mt-4">

<FeatureCardProject
  name="glow-triangle"
  icon="△"
  tagline="Slidev theme com triângulos animados"
  description="Style guide guisso.dev integrado, dark mode first, componentes de segurança."
  :tags="['Slidev', 'Vue', 'CSS']"
  status="active"
  color="green"
  url="github.com/fguisso/glow-triangle"
/>

<FeatureCardProject
  name="kubescape-action"
  icon="⎈"
  tagline="GitHub Action para scan de segurança"
  description="Integra Kubescape ao CI/CD para detectar misconfigurations em workloads K8s."
  :tags="['K8s', 'Security', 'CI/CD']"
  status="v2.0"
  color="purple"
  url="github.com/fguisso/kubescape-action"
/>

</div>

---
layout: default
---

# Componente: `TalkAvatarBadge`

<div class="eyebrow">Identificação do speaker</div>

Dois círculos sobrepostos — avatar (cartoon) na frente, foto real atrás. Direto do style guide guisso.dev.

```html
<TalkAvatarBadge
  avatar="/img/avatar.jpg"
  photo="/img/photo.png"
/>
```

<div class="mt-6 flex gap-10 items-center">

<TalkAvatarBadge avatar="/img/avatar.jpg" photo="/img/photo.png" />

<div class="text-muted text-sm">
Coloque na capa com sua foto e avatar.<br/>
Adicione ao slide de encerramento também.
</div>

</div>

<Callout type="tip" class="mt-4">

Coloque suas imagens em `public/img/` — ex: `public/img/avatar.jpg` e `public/img/photo.png`.

</Callout>

---
layout: section
triangleOpacity: 0
triangleSeed: security
triangleHue: -30
---

<div class="eyebrow">Parte 05</div>

# Segurança

OWASPChip · OWASP Top 10

---
layout: default
---

# Componente: `OWASPChip`

<div class="eyebrow">Referências OWASP</div>

Chip com categoria OWASP Top 10 2021. Cor semântica automática por severidade.

```html
<OWASPChip id="A01" />
<OWASPChip id="A03" />
<OWASPChip id="A01" noName />
```

<div class="flex flex-col gap-2 mt-4">
  <OWASPChip id="A01" />
  <OWASPChip id="A02" />
  <OWASPChip id="A03" />
  <OWASPChip id="A07" />
  <OWASPChip id="A08" />
</div>

---
layout: default
---

# `OWASPChip` — Uso em Contexto

<div class="eyebrow">Segurança aplicada</div>

<div class="mt-3">

<GlowBox title="Vulnerabilidade encontrada" color="red">

<OWASPChip id="A03" class="mb-2" /> foi detectada no endpoint `/api/query`.

A query SQL é construída com concatenação de string diretamente do input do usuário.

</GlowBox>

</div>

<div class="mt-3">

<GlowBox title="Checklist de mitigação" color="purple">

- <OWASPChip id="A01" noName /> Use RBAC com princípio do menor privilégio
- <OWASPChip id="A02" noName /> Garanta TLS 1.3 em todas as conexões
- <OWASPChip id="A07" noName /> Implemente MFA para todas as contas admin

</GlowBox>

</div>

---
layout: section
triangleOpacity: 0
triangleSeed: code
triangleHue: 40
---

<div class="eyebrow">Parte 06</div>

# Código

Syntax highlight · Line focus · Magic Move

---
layout: default
---

# Syntax Highlight — Line Focus

<div class="eyebrow">Código em slides</div>

Use `{linhas}` após a linguagem para focar linhas. Inativas ficam com opacidade reduzida.

```go {all|1-4|6-12|all}
package main

import (
    "fmt"
    "net/http"
)

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "ok")
    })
    http.ListenAndServe(":8080", mux)
}
```

---
layout: default
---

# Magic Move — Evolução do Código

<div class="eyebrow">Animação entre versões</div>

````md magic-move
```go
// v1 — credencial hardcoded 😱
func connectDB() *sql.DB {
    dsn := "postgres://admin:s3cr3t@db:5432/app"
    db, _ := sql.Open("postgres", dsn)
    return db
}
```

```go
// v2 — variável de ambiente
func connectDB() *sql.DB {
    dsn := fmt.Sprintf(
        "postgres://%s:%s@db:5432/app",
        os.Getenv("DB_USER"), os.Getenv("DB_PASS"),
    )
    db, _ := sql.Open("postgres", dsn)
    return db
}
```

```go
// v3 — credenciais dinâmicas via Vault ✅
func connectDB(vc *vault.Client) (*sql.DB, error) {
    s, _ := vc.Logical().Read("database/creds/app-role")
    dsn := fmt.Sprintf(
        "postgres://%s:%s@db:5432/app",
        s.Data["username"], s.Data["password"],
    )
    return sql.Open("postgres", dsn)
}
```
````

---
layout: section
triangleOpacity: 0
triangleSeed: diagrams
triangleHue: 60
---

<div class="eyebrow">Parte 07</div>

# Diagramas

Mermaid sequence · graph LR

---
layout: center
---

```mermaid
sequenceDiagram
  participant C as Client
  participant G as Gateway
  participant A as Auth
  participant S as Service

  C->>G: POST /data + Bearer token
  G->>A: Validate JWT (JWKS)
  A-->>G: {sub, roles, exp}
  G->>S: X-User-ID header
  S-->>G: 200 OK
  G-->>C: Response
```

---
layout: center
---

```mermaid
graph LR
  A[Client] -->|HTTPS| B[API Gateway]
  B -->|JWT verify| C[Auth Service]
  B -->|mTLS| D[Data Service]
  D -->|dynamic creds| E[(Vault)]
  D -->|query| F[(PostgreSQL)]

  style A fill:#131318,stroke:#00ff7f,color:#f5f5ff
  style B fill:#131318,stroke:#6e6eff,color:#f5f5ff
  style C fill:#131318,stroke:#9a1aff,color:#f5f5ff
  style D fill:#131318,stroke:#6e6eff,color:#f5f5ff
  style E fill:#131318,stroke:#ffb347,color:#f5f5ff
  style F fill:#131318,stroke:#6e6eff,color:#f5f5ff
```

---
layout: section
triangleOpacity: 0
triangleSeed: anim
triangleHue: -40
---

<div class="eyebrow">Parte 08</div>

# Animações

v-click · frontmatter triangles

---
layout: default
---

# v-clicks — Reveal Progressivo

<div class="eyebrow">Animações de slide</div>

Use `<v-clicks>` para revelar itens um a um ao avançar.

```html
<v-clicks>

- Primeiro item aparece no clique 1
- Segundo no clique 2

</v-clicks>
```

<v-clicks>

<GlowBox color="green" class="mt-3">**Verify Explicitly** — Autentique em toda requisição</GlowBox>

<GlowBox color="purple" class="mt-2">**Least Privilege** — Acesso mínimo necessário</GlowBox>

<GlowBox color="blue" class="mt-2">**Assume Breach** — Monitore, encripte, minimize blast radius</GlowBox>

</v-clicks>

---
layout: default
triangleOpacity: 0.15
triangleSeed: quiet
---

# Frontmatter: Controle dos Triângulos

<div class="eyebrow">Customização por slide</div>

| Opção | Tipo | Padrão | Descrição |
|---|---|---|---|
| `triangleOpacity` | `number` | `0.6` | Opacidade dos glow triangles |
| `triangleHue` | `number` | `0` | Rotação de matiz em graus |
| `triangleSeed` | `string` | `'glow-triangle'` | Seed para posição aleatória |
| `triangles` | `false` | — | Desativa o fundo completamente |

<Callout type="info" class="mt-3">

Este slide usa `triangleOpacity: 0.15` — fundo mais discreto para tabelas e conteúdo denso.

</Callout>

---
layout: center
triangleOpacity: 0.7
triangleSeed: thanks
---

<div class="display-special text-5xl font-bold gradient-text mb-2">Obrigado!</div>

<div class="text-muted text-sm mt-1">Dúvidas? Bate um papo comigo.</div>

<div class="mt-6">
<TalkAvatarBadge avatar="/img/avatar.jpg" photo="/img/photo.png" />
</div>

<div class="mt-5 flex gap-3 justify-center flex-wrap">
  <Chip color="green">Go</Chip>
  <Chip color="purple">Security</Chip>
  <Chip color="blue">Kubernetes</Chip>
  <Chip>Open Source</Chip>
</div>

---
layout: default
triangles: false
---

# Referências & Links

<div class="eyebrow">Recursos</div>

<div class="grid grid-cols-2 gap-4 mt-3">
<div>

<GlowBox title="Tema" color="green">

```
github.com/fguisso/glow-triangle
npm: slidev-theme-glow-triangle
```

</GlowBox>

<GlowBox title="Style Guide" color="purple" class="mt-3">

```
guisso.dev
github.com/fguisso/fguisso.github.io
```

</GlowBox>

</div>
<div>

<GlowBox title="Dependências" color="blue">

- [Slidev](https://sli.dev) — presentation framework
- [Shiki](https://shiki.style) — syntax highlighting
- [Mermaid](https://mermaid.js.org) — diagrams
- [UnoCSS](https://unocss.dev) — utility CSS

</GlowBox>

</div>
</div>
