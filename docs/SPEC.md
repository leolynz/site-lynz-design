# SPEC — Lynz Design

**Documento:** Especificação técnica
**Produto:** Site institucional / portfólio da Lynz Design
**Versão:** 0.1 (Fase 1 — Scaffold)
**Última revisão:** 2026-05-25
**Owner técnico:** Leonardo Lins

> Lê este doc em conjunto com `PRD.md`. O PRD diz **o quê** e **por quê**; este doc diz **como**.

---

## 1. Arquitetura inicial

Aplicação **monolítica em Next.js (App Router)**, renderizada estaticamente quando possível, com hidratação seletiva para animações e interações.

```
┌─────────────────────────────────────────────┐
│  Cliente (browser)                          │
│  - React Server Components (HTML pronto)    │
│  - Pequenas ilhas client p/ interações      │
│    (FAQ accordion, GSAP, filtros)           │
└─────────────────────────────────────────────┘
                  ▲
                  │ HTTP / CDN
                  │
┌─────────────────────────────────────────────┐
│  Vercel Edge / CDN                          │
│  - Páginas estáticas (SSG) com revalidate   │
│  - Edge functions (futuro: /api/contact)    │
└─────────────────────────────────────────────┘
                  ▲
                  │ build-time
                  │
┌─────────────────────────────────────────────┐
│  Build Next.js                              │
│  - Lê mocks de lib/data/*.ts                │
│  - (futuro) Lê de Supabase via JS client    │
└─────────────────────────────────────────────┘
```

**Princípios:**

1. **Static-first.** A maioria das páginas é estática (`generateStaticParams` + ISR). Dados dinâmicos entram só onde necessário.
2. **Server Components por padrão.** `"use client"` apenas em componentes que precisam de estado, efeito ou GSAP.
3. **Shape do dado é contrato.** Os tipos TS em `lib/types.ts` são a fronteira entre apresentação e fonte de dados. Trocar mock por Supabase não deve mudar a UI.
4. **Tokens de design centralizados.** Cores, fontes e espaçamentos vivem em `tailwind.config.ts` + CSS variables; protótipo HTML é a referência.

---

## 2. Stack recomendada

### 2.1 Core

| Camada | Tecnologia | Versão alvo | Justificativa |
|--------|-----------|-------------|---------------|
| Framework | **Next.js** | 14.2+ | App Router maduro, RSC, ótima integração com Vercel/Supabase |
| Linguagem | **TypeScript** | 5.4+ | Tipagem estrita, contrato entre camadas |
| Estilo | **Tailwind CSS** | 3.4+ | Já em uso no protótipo HTML, transição sem reescrita |
| Runtime fonts | **next/font (Google Fonts)** | — | Self-hosted automático, sem CLS |
| Ícones | **iconify-icon (web component)** | 1.x | Mesmo sistema do protótipo |
| Animação | **GSAP 3 + ScrollTrigger** | 3.12+ | Já em uso, suporte a SSR via `useGSAP` |

### 2.2 Backend / infra (preparação, ativação futura)

| Camada | Tecnologia | Quando ativa |
|--------|-----------|--------------|
| BaaS | **Supabase** (Postgres + Auth + Storage) | Fase 2 |
| Email transacional | **Resend** | Fase 2 |
| Deploy | **Vercel** | Fase 1 (preview já configurado) |
| Validação | **Zod** | Fase 2 (forms + parsing de dados) |

### 2.3 Dev tooling

- **ESLint** (next/core-web-vitals + tailwindcss/recommended)
- **Prettier** (com `prettier-plugin-tailwindcss`)
- **TypeScript strict mode**
- (opcional) **Vitest** para testes unitários de helpers — não obrigatório na Fase 1

### 2.4 Sem dependências de:

- State management externo (Zustand, Redux) — não há estado global na Fase 1.
- UI kit (shadcn, MUI) — design system é próprio; criamos os componentes.
- CSS-in-JS — Tailwind cobre.

---

## 3. Estrutura de pastas

```
site-lynz-design/
├── app/
│   ├── layout.tsx                  # Master container + fonts + metadata base
│   ├── page.tsx                    # Home
│   ├── globals.css                 # Reset + utilities + CSS vars
│   ├── opengraph-image.tsx         # OG default
│   ├── icon.tsx                    # Favicon
│   ├── work/
│   │   └── [slug]/
│   │       ├── page.tsx            # Case detail
│   │       └── opengraph-image.tsx # OG dinâmico (Fase 1.5)
│   ├── contato/
│   │   └── page.tsx                # Stub na Fase 1
│   └── api/
│       └── contact/route.ts        # Fase 2 (placeholder vazio na Fase 1)
│
├── components/
│   ├── layout/
│   │   ├── MasterContainer.tsx
│   │   ├── Header.tsx
│   │   └── Footer.tsx
│   ├── home/
│   │   ├── Hero.tsx
│   │   ├── CategoryFilter.tsx
│   │   ├── ProcessSteps.tsx
│   │   ├── BrandPreviewCard.tsx
│   │   ├── CaseGrid.tsx
│   │   ├── CaseCard.tsx
│   │   ├── CompactCaseCard.tsx
│   │   ├── TestimonialGrid.tsx
│   │   ├── TestimonialCard.tsx
│   │   ├── FAQAccordion.tsx
│   │   └── CTABanner.tsx
│   ├── case/
│   │   ├── CaseHero.tsx
│   │   ├── CaseMeta.tsx
│   │   ├── CaseVisualHero.tsx
│   │   ├── ColorPalette.tsx
│   │   ├── ColorScale.tsx
│   │   ├── TypeSpecimen.tsx
│   │   ├── LogoShowcase.tsx
│   │   ├── ApplicationGrid.tsx
│   │   ├── PillarsRow.tsx
│   │   ├── Manifesto.tsx
│   │   ├── SectionRenderer.tsx     # discriminated union renderer
│   │   └── CaseTestimonial.tsx
│   ├── ui/
│   │   ├── Pill.tsx
│   │   ├── Tag.tsx
│   │   ├── Button.tsx
│   │   ├── SectionHeader.tsx
│   │   └── Iconify.tsx             # wrapper SSR-safe
│   └── icons/
│       └── LynzWordmark.tsx
│
├── lib/
│   ├── types.ts                    # Project, Testimonial, FAQ, CaseSection...
│   ├── data/
│   │   ├── projects.ts             # array de Project (mocks)
│   │   ├── testimonials.ts
│   │   ├── faqs.ts
│   │   ├── services.ts
│   │   └── site.ts                 # singletons (hero text, footer links)
│   ├── content/                    # textos longos extraídos (manifesto, etc.)
│   │   ├── pas/
│   │   │   ├── manifesto.md
│   │   │   └── strategy.md
│   │   └── lynz/
│   │       └── about.md
│   ├── repositories/
│   │   ├── projects.ts             # API interna: getAllProjects, getBySlug
│   │   ├── testimonials.ts
│   │   └── faqs.ts
│   ├── supabase/                   # stubs prontos para Fase 2
│   │   ├── client.ts
│   │   ├── server.ts
│   │   └── types.generated.ts      # vazio agora; gerado depois
│   └── utils/
│       ├── cn.ts                   # clsx + twMerge
│       └── seo.ts                  # buildMetadata()
│
├── public/
│   └── assets/
│       ├── logo-lynz-design.svg
│       ├── logo-lynz-design-white.svg
│       ├── fav-icon-dark.svg
│       └── projects/
│           └── pas/                # imagens estáticas por case
│
├── supabase/                       # Fase 2 (criar pasta vazia + .gitkeep)
│   ├── migrations/
│   └── seed.sql
│
├── docs/
│   ├── PRD.md
│   └── SPEC.md
│
├── .env.example
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── prettier.config.mjs
├── README.md
├── tailwind.config.ts
├── tsconfig.json
└── vercel.json                     # opcional, defaults da Vercel cobrem
```

---

## 4. Rotas

### 4.1 Fase 1

| Rota | Tipo | Origem dos dados | Notas |
|------|------|------------------|-------|
| `/` | SSG | `lib/repositories/*` | Home completa |
| `/work/[slug]` | SSG + `generateStaticParams` | `projects.ts` | Pre-render de todos os projetos publicados |
| `/contato` | SSG (placeholder) | — | Stub com email e modal mock |
| `/404` | Built-in Next | — | Layout coerente com o site |

### 4.2 Fase 2+

| Rota | Tipo |
|------|------|
| `/work` (listagem completa) | SSG/ISR |
| `/cartas` e `/cartas/[slug]` | ISR |
| `/admin/*` | dinâmico, auth required |
| `/api/contact` | Edge / Node route handler |
| `/api/newsletter` | Edge route handler |

---

## 5. Componentes principais

### 5.1 Layout

- **`<MasterContainer>`** — wrapper externo arredondado (`rounded-[32px]`, sombra escalonada). Inclui borda gradiente, inner frame decorativo e clipping. Acolhe todo o conteúdo.
- **`<Header>`** — logo à esquerda, nav pill central (oculta `< md`), CTA à direita.
- **`<Footer>`** — grid de 4 colunas + linha inferior, fundo midnight.

### 5.2 Home

| Componente | Props principais |
|------------|------------------|
| `Hero` | `headline`, `intro`, `signalText` |
| `CategoryFilter` | `categories: Service[]`, `selected` (visual-only Fase 1) |
| `ProcessSteps` | `steps: { label, title, body }[]` |
| `BrandPreviewCard` | `project: Project` (renderiza um case em mini-card) |
| `CaseGrid` | `featured: Project[]`, `compact: Project[]` |
| `CaseCard` / `CompactCaseCard` | `project: Project` |
| `TestimonialGrid` | `items: Testimonial[]` |
| `FAQAccordion` | `items: FAQ[]` ← componente **client** |
| `CTABanner` | `headline`, `cta` |

### 5.3 Case

`CaseHero` (header editorial), `CaseMeta` (sidebar com cliente/setor/entrega), `CaseVisualHero` (hero visual com fundo escuro), `SectionRenderer` (recebe `section: CaseSection` e despacha para o componente certo via discriminated union):

```
type CaseSection =
  | { kind: 'context';     desafio: string; abordagem: string; metrics: Metric[] }
  | { kind: 'strategy';    essencia: string; proposito: string; promessa: string; pilares: Pilar[] }
  | { kind: 'manifesto';   body: string /* markdown */ }
  | { kind: 'logo';        versions: LogoVersion[]; construction?: ConstructionGuide }
  | { kind: 'palette';     primary: Color[]; scales?: ColorScale[] }
  | { kind: 'typography';  faces: Typeface[] }
  | { kind: 'application'; items: ApplicationItem[] }
  | { kind: 'testimonial'; ref: string /* testimonial id */ };
```

Cada `kind` mapeia para um componente em `components/case/`.

### 5.4 UI

`Pill`, `Tag`, `Button` (variants: `primary`, `ghost`, `dark`), `SectionHeader` (label numerado + título + intro), `Iconify` (wrapper para o web component sem warnings de SSR).

---

## 6. Modelo inicial de conteúdo (tipos TS)

`lib/types.ts` (resumo — versão completa é o arquivo fonte):

```ts
export type Category = 'saas' | 'restaurant' | 'beauty' | 'startup' | 'wellness' | 'fintech' | 'other';

export type Color = {
  name: string;       // "Purple"
  hex: string;        // "#7835F8"
  role?: string;      // "Primary · 02"
  rgb?: [number, number, number];
};

export type ColorScale = {
  family: string;     // "Purple"
  steps: { weight: number; hex: string }[]; // 100..900
};

export type Typeface = {
  family: string;     // "Inter"
  category: 'sans' | 'serif' | 'mono' | 'display';
  role: string;       // "Primary · Interface"
  weights: number[];
  sampleText?: string;
};

export type Pilar = { number: string; title: string; body: string };

export type Metric = { value: string; label: string };

export type LogoVersion = {
  label: string;
  background: 'light' | 'dark' | 'color';
  variant: 'primary' | 'negative' | 'symbol-only' | 'monochrome';
};

export type ApplicationItem = {
  kind: 'banner' | 'social' | 'ui' | 'print' | 'favicon';
  title: string;
  // visual descrito por dados, não imagem — permite render no React
  data: Record<string, unknown>;
};

export type CaseSection =
  | { kind: 'context';     desafio: string; abordagem: string; metrics: Metric[] }
  | { kind: 'strategy';    essencia: string; proposito: string; promessa: string; pilares: Pilar[] }
  | { kind: 'manifesto';   body: string }
  | { kind: 'logo';        versions: LogoVersion[] }
  | { kind: 'palette';     primary: Color[]; scales?: ColorScale[] }
  | { kind: 'typography';  faces: Typeface[] }
  | { kind: 'application'; items: ApplicationItem[] }
  | { kind: 'testimonial'; ref: string };

export type Project = {
  slug: string;
  title: string;
  subtitle?: string;
  year: number;
  category: Category;
  tags: string[];
  client: string;
  sector: string;
  deliverable: string;
  durationWeeks?: number;
  cover: { color: string; pattern?: 'stripes' | 'modular' | 'solid' };
  shortDescription: string;
  longDescription: string;
  services: string[];
  sections: CaseSection[];
  testimonialId?: string;
  featured?: boolean;
  published: boolean;
  order: number;
};

export type Testimonial = {
  id: string;
  quote: string;
  author: { name: string; role: string; company?: string };
  avatarColor: string;
  projectSlug?: string;
};

export type FAQ = { id: string; question: string; answer: string; order: number };

export type Service = { slug: string; label: string; description: string; icon?: string };
```

> Cada um destes tipos corresponderá 1:1 a uma tabela em Supabase na Fase 2, com pequenas adaptações (timestamps, FK).

---

## 7. Abordagem para CMS (Fase 2+)

### 7.1 Princípio

**A UI nunca importa diretamente de mock ou de Supabase.** Tudo passa pelos repositórios em `lib/repositories/*`. Hoje eles leem de `lib/data/*.ts`; amanhã, leem do Supabase. **A assinatura não muda.**

```ts
// hoje
export async function getAllProjects(): Promise<Project[]> {
  return (await import('@/lib/data/projects')).projects
    .filter(p => p.published)
    .sort((a, b) => a.order - b.order);
}

// fase 2
export async function getAllProjects(): Promise<Project[]> {
  const supabase = createServerClient();
  const { data } = await supabase
    .from('projects')
    .select('*, sections, testimonial:testimonials(*)')
    .eq('published', true)
    .order('order');
  return data as Project[];
}
```

### 7.2 Estratégia evolutiva de CMS

| Etapa | Como Leo edita conteúdo |
|-------|--------------------------|
| **Fase 1** | Edita TS, commit, deploy |
| **Fase 2a** | Edita direto no **Supabase Studio** (tabelas), tipos gerados via CLI, ISR revalida |
| **Fase 2b** | Adiciona **webhooks** Supabase → Vercel para revalidate automático |
| **Fase 3** | Painel `/admin` custom em Next, RLS-protegido, com editor de seções estruturadas |

### 7.3 Alternativas avaliadas (não adotadas)

| Opção | Por que não agora |
|-------|--------------------|
| Sanity | Excelente UX editorial, mas adiciona um vendor além do Supabase já planejado |
| Payload CMS self-hosted | Bom mas pesado para projeto solo |
| Markdown commitado (MDX) | OK para blog, mas insuficiente para cases ricos com seções estruturadas |

> Markdown + frontmatter pode coexistir para **textos longos** (manifestos, "Cartas da Lynz"). Estrutura (paleta, tipografia, seções) fica em tabela.

---

## 8. Preparação Supabase

Mesmo sem ativar agora, deixamos o terreno pronto:

### 8.1 Arquivos stub

- `lib/supabase/client.ts` — `createBrowserClient` (client components).
- `lib/supabase/server.ts` — `createServerClient` com cookies.
- `lib/supabase/types.generated.ts` — vazio com comentário "gerar via `supabase gen types`".

### 8.2 Variáveis de ambiente (`.env.example`)

```
# Supabase (Fase 2)
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Resend (Fase 2)
RESEND_API_KEY=
CONTACT_FROM_EMAIL=
CONTACT_TO_EMAIL=

# Vercel
VERCEL_URL=
```

### 8.3 Schema previsto (esqueleto, a aplicar na Fase 2)

```sql
-- supabase/migrations/0001_init.sql (a criar na Fase 2)
create table projects (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null,
  title text not null,
  subtitle text,
  year int not null,
  category text not null,
  tags text[] not null default '{}',
  client text not null,
  sector text not null,
  deliverable text not null,
  duration_weeks int,
  cover jsonb not null,
  short_description text not null,
  long_description text not null,
  services text[] not null default '{}',
  sections jsonb not null default '[]'::jsonb,
  testimonial_id uuid references testimonials(id),
  featured boolean not null default false,
  published boolean not null default false,
  "order" int not null default 0,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table testimonials (...);
create table faqs (...);
create table services (...);

-- RLS: leitura pública dos publicados, escrita só para service_role
alter table projects enable row level security;
create policy "public read published"
  on projects for select
  using (published = true);
```

### 8.4 Storage (Fase 2)

- Bucket `assets` público, pasta por projeto (`projects/pas/...`).
- Upload via admin custom; URLs salvas em `cover.image_url`, `sections[*].data.image_url`.

---

## 9. Preparação Vercel

### 9.1 Configuração

- Conectar repo Git → Vercel cria automaticamente.
- Framework preset: **Next.js** (auto-detectado).
- Build command: `next build` (default).
- Output: `.next` (default).
- Node version: 20.x.

### 9.2 Domínios

- Preview: `lynz-design-<branch>.vercel.app`
- Produção: `lynz.com.br` (apontar quando pronto)

### 9.3 Otimizações habilitadas desde Fase 1

- **`next/image`** para qualquer foto (Vercel otimiza on-demand).
- **`next/font`** para Inter, Anek Bangla, Instrument Serif, Source Serif 4 — variáveis CSS expostas.
- **ISR** (`export const revalidate = 3600`) por página, mesmo lendo de mock — facilita troca para Supabase.
- **OG dinâmicos** via `opengraph-image.tsx` por rota.
- **`metadata`** completo em cada `page.tsx`.

### 9.4 Variáveis no Vercel

Apenas as necessárias por ambiente (Preview, Development, Production). Na Fase 1 nenhuma é obrigatória; na Fase 2 entram as do Supabase/Resend.

### 9.5 Vercel-specific (opcional)

- `vercel.json` apenas se for necessário forçar regiões / cache headers. Default é OK.

---

## 10. Padrões de UI

### 10.1 Design tokens (Tailwind config)

```ts
// tailwind.config.ts (resumo)
export default {
  content: ['./app/**/*.{ts,tsx}', './components/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        brand: {
          red: '#F25042',
          'red-hover': '#D93C2E',
          dark: '#040416',
          midnight: '#03040C',
          bg: '#FAFAFA',
          'bg-soft': '#F5F5F5',
        },
        ink: {
          900: '#171717',
          700: '#3D3D3D',
          500: '#707070',
          400: '#838383',
        },
        line: {
          DEFAULT: '#E8E5DF',
          subtle: '#DDDDDD',
        },
        accent: {
          purple: '#7835F8',
          lime: '#ABFC43',
          coral: '#FE304C',
          yellow: '#FDE24F',
          teal: '#00EBC7',
          'light-teal': '#BAE0E0',
          blue: '#3DA9FC',
          'light-blue': '#9AC3ED',
        },
      },
      fontFamily: {
        sans: ['var(--font-inter)', 'system-ui', 'sans-serif'],
        anek: ['var(--font-anek)', 'sans-serif'],
        serif: ['var(--font-instrument-serif)', 'serif'],
        source: ['var(--font-source-serif)', 'serif'],
      },
      borderRadius: {
        master: '32px',
        'master-inner': '31px',
        card: '24px',
        'card-inner': '23px',
      },
      backgroundImage: {
        'gradient-divider': 'linear-gradient(90deg, transparent, #E8E5DF, transparent)',
      },
    },
  },
};
```

### 10.2 CSS variables (em `globals.css`)

Espelham os mesmos tokens do protótipo HTML — utilizadas em SVG inline e onde Tailwind não chega facilmente.

### 10.3 Convenções

- **Texto secundário institucional:** `font-anek text-xs uppercase tracking-widest`.
- **Realce editorial:** `font-serif italic text-brand-red`.
- **Bordas suaves de card:** `p-[1px] bg-gradient-to-br from-white via-line to-transparent rounded-card` + inner `bg-white rounded-card-inner`.
- **Layout principal:** `MasterContainer` aplica `rounded-master` + sombra escalonada + body `bg-brand-bg p-4 md:p-8`.
- **Mobile-first:** classes sem prefixo são mobile; `md:` em 768px; `lg:` em 1024px.

### 10.4 Acessibilidade

- Botões reais (`<button>`, `<a>`) — sem `div onClick`.
- `aria-expanded` no acordeon.
- `aria-label` nos links de ícone.
- `prefers-reduced-motion` desabilita GSAP.

---

## 11. Organização dos dados mockados

### 11.1 Localização

```
lib/data/
├── projects.ts        # array de Project, fonte da verdade
├── testimonials.ts
├── faqs.ts
├── services.ts
└── site.ts            # singletons (hero, footer, contato)
```

### 11.2 Formato

Cada arquivo exporta um **array tipado** + helpers `byId` / `bySlug` opcionais:

```ts
// lib/data/projects.ts
import { Project } from '@/lib/types';
import { pasSections } from '@/lib/data/projects/pas.sections';

export const projects: Project[] = [
  {
    slug: 'pas',
    title: 'PAS',
    subtitle: 'Plataforma para Arquitetura de Soluções Digitais',
    year: 2025,
    category: 'saas',
    tags: ['Estratégia', 'Identidade', 'Design System'],
    client: 'PAS',
    sector: 'SaaS B2B',
    deliverable: 'Brand book · 56 pgs',
    durationWeeks: 12,
    cover: { color: '#03040C', pattern: 'modular' },
    shortDescription: 'Brand strategy e identidade visual...',
    longDescription: '...',
    services: ['Brand Strategy', 'Naming & Verbal', 'Identidade Visual', 'Design System'],
    sections: pasSections,
    testimonialId: 'rafael-barreto-pas',
    featured: true,
    published: true,
    order: 1,
  },
  // ... outros
];
```

### 11.3 Conteúdo longo

Textos editoriais (manifesto, contexto) ficam em `lib/content/*/...md` e são importados como string crua (`import manifesto from '@/lib/content/pas/manifesto.md?raw'`) ou processados via `next-mdx-remote` quando precisarem de formatação rica. Isso evita strings gigantes dentro de objetos TS.

### 11.4 Imagens

- `public/assets/projects/<slug>/...` para imagens estáticas.
- Cada referência usa caminho absoluto a partir de `/`.
- Sem hotlinking.

### 11.5 Repositórios (camada de acesso)

```ts
// lib/repositories/projects.ts
import { projects } from '@/lib/data/projects';
import type { Project } from '@/lib/types';

export async function getAllProjects(): Promise<Project[]> {
  return projects
    .filter(p => p.published)
    .sort((a, b) => a.order - b.order);
}

export async function getProjectBySlug(slug: string): Promise<Project | null> {
  return projects.find(p => p.slug === slug && p.published) ?? null;
}

export async function getFeaturedProjects(): Promise<Project[]> {
  return (await getAllProjects()).filter(p => p.featured);
}
```

**Toda página importa daqui. Nunca de `lib/data` diretamente.**

---

## 12. Estratégia de evolução

### Fase 1 — Scaffold + interface (atual)

- [x] Protótipo HTML/Tailwind validado
- [ ] Setup Next.js 14 + TS + Tailwind + ESLint/Prettier
- [ ] Migrar HTML para componentes React
- [ ] Mocks tipados (Project, Testimonial, FAQ)
- [ ] Home + 1 case (`/work/pas`) com paridade visual
- [ ] Lighthouse 90+ verificado
- [ ] Deploy preview em Vercel
- [ ] PRD + SPEC + README

### Fase 2 — CMS leve + comunicação

- [ ] Provisionar projeto Supabase
- [ ] Aplicar migrations (`projects`, `testimonials`, `faqs`, `services`)
- [ ] Gerar tipos TS via Supabase CLI
- [ ] Trocar implementação de `repositories/*` para Supabase
- [ ] Seed inicial com conteúdo dos mocks
- [ ] Bucket Storage `assets`
- [ ] Endpoint `/api/contact` + integração Resend
- [ ] Form de contato real com Zod + Server Actions
- [ ] Webhook Supabase → Vercel revalidate

### Fase 3 — Admin custom + conteúdo recorrente

- [ ] Login admin via Supabase Auth (apenas Leo)
- [ ] Layout `/admin` protegido
- [ ] CRUD de projetos com editor de seções
- [ ] Upload de imagens com preview
- [ ] Blog "Cartas da Lynz" (`/cartas`)
- [ ] Newsletter (Resend Audiences)
- [ ] Analytics (Plausible)

### Fase 4 — Otimização e escala

- [ ] i18n PT/EN
- [ ] Schema.org JSON-LD nos cases
- [ ] OG dinâmicos via `@vercel/og`
- [ ] A/B test de CTAs (Vercel Edge Config)
- [ ] Área de cliente com entregáveis privados
- [ ] Caching agressivo + CDN tuning

---

## 13. Convenções de código

- **Imports absolutos** via `@/` (configurado no `tsconfig.json`).
- **Componentes:** PascalCase. Um componente = um arquivo.
- **Hooks:** prefixo `use`.
- **Variáveis de cor:** sempre via Tailwind tokens (`bg-brand-red`), não hex inline (exceto SVG ou exceções documentadas).
- **`"use client"`** apenas quando estritamente necessário; comente o porquê acima.
- **Sem JSX em `lib/`.** Lib é dados e helpers, não apresentação.
- **Sem dependências circulares.** Repositórios não importam de componentes.
- **Texto literal em PT-BR** vive em `lib/data/site.ts` quando reutilizável; em componentes quando único.

---

## 14. Estado atual do repositório (ponto de partida)

Hoje o repo contém:

```
Lynz Design - Branding Portfolio.html   # protótipo home (referência)
index.html                              # cópia servida no preview local
pas-case.html                           # protótipo do case PAS (referência)
assets/                                 # logos SVG
.claude/launch.json                     # config do servidor de preview
docs/
  PRD.md
  SPEC.md
```

A **Fase 1 começa migrando esses HTMLs para Next.js**, sem mudar o design — pixel-paridade é objetivo, não opcional. Os HTMLs originais ficam preservados (renomeados para `*.reference.html`) como fonte da verdade visual durante a migração.

---

## 15. Riscos técnicos

| Risco | Mitigação |
|-------|-----------|
| GSAP + RSC: hidratação dupla | Usar `useGSAP` em componentes `"use client"`; respeitar `prefers-reduced-motion` |
| Bundle de iconify cresce | Usar web component `iconify-icon` (carrega ícones on-demand via CDN), não `@iconify/react` |
| Tailwind CDN do protótipo → JIT no build | Migrar utilitários inline para classes de config + verificar safelist se necessário |
| Mocks crescem e poluem repo | Migrar para Supabase assim que houver 5+ cases ou Leo precisar editar texto sem PR |
| `next/image` reclama de domínios em produção | Lista de domínios em `next.config.ts` (Supabase Storage quando entrar) |

---

## 16. README mínimo (a criar junto)

Conteúdo obrigatório:

1. O que é o projeto (1 parágrafo).
2. Stack.
3. Como rodar local (`pnpm install`, `pnpm dev`).
4. Variáveis de ambiente (link para `.env.example`).
5. Estrutura de pastas (resumo + link para este SPEC).
6. Como adicionar um novo case (passo-a-passo enquanto não há CMS).
7. Como fazer deploy (push para `main` → Vercel).
8. Link para PRD e SPEC.
