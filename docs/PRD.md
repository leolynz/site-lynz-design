# PRD — Lynz Design

**Documento:** Product Requirements Document
**Produto:** Site institucional / portfólio da Lynz Design
**Versão:** 0.1 (Fase 1 — Scaffold)
**Última revisão:** 2026-05-25
**Owner:** Leonardo Lins

---

## 1. Visão geral

A **Lynz Design** é um estúdio de branding e design de produto comandado por Leonardo Lins, com foco em founders, startups e empresas que precisam transformar caos visual e estratégico em sistemas de marca claros e escaláveis.

O site público é, ao mesmo tempo:

- **vitrine de portfólio** — mostra trabalhos com profundidade, não apenas thumbnails;
- **canal de captação de leads qualificados** — converte visitantes em conversas agendadas;
- **prova de método** — comunica o jeito Lynz de trabalhar (estratégia antes de pixel).

Este PRD descreve **a Fase 1**: o scaffold do projeto e a interface funcionando localmente, sem backend real. CMS, autenticação, storage e painel administrativo serão tratados em fases posteriores, mas o produto deve ser projetado já com essa evolução em mente.

---

## 2. Objetivos do produto

| # | Objetivo | Como medimos (futuro) |
|---|----------|------------------------|
| O1 | Comunicar posicionamento e método da Lynz em até 30s de leitura | Tempo médio no hero + scroll depth |
| O2 | Apresentar cases com profundidade editorial (estratégia + visual) | Tempo médio em `/work/[slug]` |
| O3 | Converter visitantes em "agendar conversa" | Cliques no CTA principal / sessão |
| O4 | Educar o mercado sobre o que é branding bem feito | Retorno orgânico, compartilhamento |
| O5 | Ser leve, rápido e acessível mesmo com riqueza visual | Lighthouse ≥ 90 em todas as métricas |

---

## 3. Tipos de usuários

### 3.1 Visitante anônimo (foco principal da Fase 1)

| Persona | Contexto | O que precisa do site |
|---------|----------|-----------------------|
| **Founder técnico** (CTO, head de produto) | Empresa B2B em estágio early/growth precisando de marca | Provas de que a Lynz entende SaaS, exemplos com profundidade técnica, transparência sobre processo e tempo |
| **Diretora de marketing** | Empresa estabelecida buscando reposicionamento | Cases de "antes e depois", clareza sobre escopo e entregáveis, depoimentos |
| **Founder de marca autoral** | Restaurante / cosméticos / wellness | Cases do segmento, sensibilidade estética, naming |
| **Par profissional** (designer, agência) | Avaliação técnica / inspiração / parceria | Detalhamento de sistema, design decisions, qualidade da execução |

### 3.2 Cliente atual *(fora do escopo Fase 1)*
Acesso a área restrita com entregáveis, links de Figma, status do projeto.

### 3.3 Administrador *(fora do escopo Fase 1)*
Leo + eventual estagiária. Painel para criar/editar projetos, depoimentos e posts sem tocar em código.

---

## 4. Jornadas principais

### J1 — Descoberta orgânica → conversa agendada
`Instagram/LinkedIn → Home → Cases (scroll) → Case completo (PAS) → CTA → /contato → submissão`

### J2 — Pesquisa direta de case (referral)
`Link direto para /work/[slug] → leitura completa → CTA no fim do case → /contato`

### J3 — Comparação entre estúdios
`Home → Processo + Sistema + Cases secundários (cards compactos) → FAQ → fecha aba`

### J4 — Volta para revisitar conteúdo
`/cartas/[slug]` *(Fase 3)* → home

> **Fase 1 cobre J1, J2 e J3.** J4 é dependência da Fase 3 (blog).

---

## 5. Escopo MVP (Fase 1)

A Fase 1 entrega **uma SPA estática** alimentada por dados mockados em TypeScript, pronta para evoluir para CMS Supabase sem retrabalho de UI.

### 5.1 Páginas

- ✅ **Home (`/`)** — todas as seções do protótipo HTML atual:
  - Hero com headline mascarada
  - Filtros de categoria
  - Processo (5 etapas)
  - Sistema vivo / Live brand preview (case PAS embedado)
  - Trabalhos (grid de 3 + 3 cards compactos)
  - Depoimentos
  - FAQ (acordeon)
  - CTA em vermelho
  - Footer
- ✅ **Case detalhado (`/work/[slug]`)** — formato editorial completo (template = PAS já construído):
  - Hero do case + metadados
  - Visual de capa
  - Contexto (desafio + abordagem + métricas)
  - Estratégia (essência, propósito, promessa, pilares)
  - Manifesto
  - Logo (versões + construção + área de segurança)
  - Paleta (primárias + escalas)
  - Tipografia (specimens)
  - Aplicações (banner, social, produto)
  - Depoimento
  - CTA + Footer

### 5.2 Componentes / blocos reutilizáveis

Devem ser modulares para permitir reuso entre cases:

`Header`, `Footer`, `MasterContainer`, `Hero`, `CategoryFilter`, `ProcessSteps`, `BrandPreviewCard`, `CaseGrid`, `CaseCard`, `CompactCaseCard`, `TestimonialCard`, `FAQAccordion`, `CTABanner`, `CaseHero`, `CaseSection`, `ColorPalette`, `TypeSpecimen`, `LogoShowcase`, `ApplicationGrid`.

### 5.3 Dados mockados

- `projects.ts` — array com 2 projetos completos (PAS + 1 ficcional) e ~5 stubs para grid.
- `testimonials.ts` — 6 depoimentos.
- `faqs.ts` — 6 perguntas frequentes.
- `services.ts` — taxonomia de serviços/tags.

### 5.4 Conteúdo embarcado

- Texto institucional (hero, processo, manifesto Lynz, FAQ).
- Conteúdo completo do case PAS (já extraído do brand book).
- Assets estáticos em `/public` (logo Lynz, favicon, eventuais mocks).

### 5.5 Critérios infraestruturais

- Build local com `npm run dev`.
- Build de produção com `npm run build`.
- Type-checking limpo (`tsc --noEmit`).
- Lint limpo (`eslint`).
- Pronto para deploy em Vercel (`vercel deploy` deve funcionar sem ajustes).
- Variáveis de ambiente preparadas (`.env.example`) mesmo que não usadas ainda.

---

## 6. Funcionalidades futuras (fora desta fase)

| Fase | Feature | Dependência |
|------|---------|-------------|
| 2 | CMS Supabase (`projects`, `testimonials`, `faqs`) | Schema + auth básica |
| 2 | Supabase Storage para imagens/PDFs de case | Bucket configurado |
| 2 | Formulário de contato funcional (`/api/contact` + Resend) | Domínio + DNS |
| 3 | Painel admin custom (CRUD de projetos) | Auth + RLS |
| 3 | Blog "Cartas da Lynz" (`/cartas`, `/cartas/[slug]`) | MDX ou tabela `posts` |
| 3 | Newsletter (Resend Audiences) | Form + double opt-in |
| 3 | Analytics (Plausible ou PostHog) | Conta + script |
| 3 | i18n (PT-BR + EN) | Estrutura de rotas / dicionários |
| 4 | Área do cliente (entregáveis privados) | Auth de cliente + ACL |
| 4 | Schema.org + OG dinâmicos por case | Templates de meta |
| 4 | A/B testing de CTAs | Edge config |

---

## 7. Estrutura de conteúdo (modelo lógico)

> Detalhamento técnico (tipos TS / SQL) está no SPEC. Aqui descrevemos a **forma do conteúdo** sob a ótica do produto.

### 7.1 Projeto (`Project`)

Um caso de cliente. Tem:

- **Identificação:** slug, título, subtítulo opcional, ano, categoria, tags livres.
- **Visual de capa:** cor de fundo, padrão gráfico (faixas, modular, sólido), opcional imagem.
- **Resumo + descrição longa** (Markdown ou rich text).
- **Metadados de cliente:** nome, setor, entregável principal, duração.
- **Serviços executados** (lista, ex: "Brand Strategy", "Design System").
- **Paleta de cores** (lista de `{ name, hex, role }`).
- **Tipografia** (lista de `{ family, role, sample }`).
- **Seções editoriais** do case (lista ordenada de blocos com `type` + `data`, ex: `manifesto`, `pilares`, `logoShowcase`, `applications`).
- **Depoimento associado** (FK opcional para Testimonial).
- **Flags:** `featured`, `published`, `order`.

### 7.2 Depoimento (`Testimonial`)
quote, autor (nome + cargo + empresa), cor de avatar, projeto associado opcional.

### 7.3 FAQ (`FAQ`)
pergunta, resposta (Markdown), ordem.

### 7.4 Serviço (`Service`)
slug, label, descrição curta, ícone.

### 7.5 Conteúdo institucional
Singletons: dados do estúdio (Leo), texto do hero, manifesto Lynz, links sociais. Mantidos em `lib/data/site.ts` na Fase 1.

---

## 8. Requisitos funcionais

| ID | Requisito | Fase |
|----|-----------|------|
| RF-01 | Renderizar home com todas as seções do protótipo HTML | 1 |
| RF-02 | Filtros de categoria visíveis na home (sem filtragem real ainda) | 1 |
| RF-03 | Listar projetos publicados em ordem definida em `order` | 1 |
| RF-04 | Marcar um projeto como `featured` e dar destaque visual | 1 |
| RF-05 | Acessar página de detalhe via `/work/[slug]` | 1 |
| RF-06 | Renderizar seções do case dinamicamente a partir do array `sections` | 1 |
| RF-07 | Exibir depoimento associado ao projeto, se houver | 1 |
| RF-08 | Acordeon FAQ que abre/fecha um item por vez | 1 |
| RF-09 | CTA "Agende já sua conversa" navega para `/contato` (mockado) | 1 |
| RF-10 | Header sticky-friendly com nav central (oculta em mobile) | 1 |
| RF-11 | Filtros funcionarem como filtro de grid de projetos | 2 |
| RF-12 | Formulário de contato envia email | 2 |
| RF-13 | Admin pode criar/editar/despublicar projeto | 3 |
| RF-14 | Lista de posts e detalhe do post | 3 |
| RF-15 | Newsletter signup | 3 |

---

## 9. Requisitos não funcionais

| ID | Categoria | Requisito |
|----|-----------|-----------|
| RNF-01 | Performance | Lighthouse ≥ 90 (Performance, Best Practices, SEO) na home e no case |
| RNF-02 | Performance | LCP < 2.5s em 3G fast |
| RNF-03 | Acessibilidade | WCAG 2.1 AA — contraste, foco visível, navegação por teclado |
| RNF-04 | Acessibilidade | Imagens com `alt` significativo |
| RNF-05 | Responsividade | Funcional e legível em 360px → 1920px |
| RNF-06 | SEO | Meta tags por página (title, description, OG, Twitter Card) |
| RNF-07 | SEO | Sitemap.xml e robots.txt gerados |
| RNF-08 | DX | Tipagem estrita TS; sem `any` implícito |
| RNF-09 | DX | Estrutura de pastas que permita criar um novo case copiando um objeto |
| RNF-10 | Manutenibilidade | Tokens de design (cores, fontes) centralizados em Tailwind config + CSS vars |
| RNF-11 | Privacidade | Sem cookies de tracking na Fase 1 |
| RNF-12 | Compatibilidade | Últimas 2 versões de Chrome, Safari, Firefox, Edge |

---

## 10. Critérios de aceite (Definition of Done — Fase 1)

A Fase 1 está concluída quando:

- [ ] `npm install && npm run dev` sobe o site sem erros.
- [ ] `npm run build` finaliza sem warnings críticos.
- [ ] Home renderiza todas as seções, com paridade visual ao protótipo HTML atual.
- [ ] Página `/work/pas` renderiza o case completo com paridade ao protótipo `pas-case.html`.
- [ ] Pelo menos **2 cases completos** estão em `projects.ts` (PAS + 1).
- [ ] Pelo menos **5 cards compactos** populam a parte secundária do grid.
- [ ] FAQ é interativo (acordeon).
- [ ] Header sticky / sticky-friendly responsivo (nav oculta < md).
- [ ] Lighthouse ≥ 90 nas 4 métricas, em home e em `/work/pas`.
- [ ] `.env.example` e `README.md` documentam variáveis e como rodar.
- [ ] Repositório commitado, branch `main` faz deploy preview em Vercel.
- [ ] SPEC.md e PRD.md atualizados se houver desvio.

---

## 11. Limitações desta primeira fase

São **decisões conscientes**, não dívidas escondidas:

1. **Sem banco de dados.** Conteúdo vive em arquivos TS commitados. Mudar texto requer commit.
2. **Sem autenticação.** Não há área restrita nem login.
3. **Sem CMS.** Quem mexer no conteúdo precisa editar código.
4. **Formulário de contato é um stub** — botão leva para `mailto:` ou exibe modal estático.
5. **Sem upload de imagens.** Assets são commitados em `/public/assets`.
6. **Sem analytics.** Não rastreamos nada.
7. **Sem blog.** A seção "Cartas da Lynz" aparece no footer apenas como link inativo.
8. **Sem newsletter.** Idem.
9. **Sem i18n.** Apenas PT-BR.
10. **Sem testes automatizados.** Validação manual + type-check + lint.
11. **Sem busca interna.** Filtros são placeholder visual.
12. **Imagens otimizadas manualmente.** Quando entrar Supabase Storage + `next/image`, a otimização passa a ser automática.

---

## 12. Riscos e premissas

| Risco | Mitigação |
|-------|-----------|
| Conteúdo cresce e ficar em código vira fricção | Migrar para Supabase na Fase 2 com tipos compartilhados |
| Imagens pesadas degradam Lighthouse | Usar `next/image` desde já, mesmo com assets locais |
| Cases futuros têm estruturas muito diferentes | Modelo de `sections[]` com tipos discriminados (block system) |
| Vercel free tier pode ser limitante com tráfego | Plano hobby cobre Fase 1; migrar para Pro se Edge functions/ISR pressionarem cota |
| Supabase free tier limita storage/db | Avaliar no momento da Fase 2 com base em volume real |

---

## 13. Glossário

- **Case** — página detalhada de um projeto entregue.
- **Master container** — wrapper externo arredondado com sombra que envolve toda a página.
- **Brand preview** — bloco da home que mostra um case "ao vivo" em formato de mini-brandbook.
- **Compact card** — card de projeto secundário (grid de 3 abaixo do destaque).
- **Manifesto** — bloco editorial com texto longo em fundo midnight.
