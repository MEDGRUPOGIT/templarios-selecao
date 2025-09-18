# Documentação Técnica — Templários (Seleção Front-end)

Este repositório contém o enunciado e os artefatos base (imagem de fluxos e JSON de dados) para um teste técnico de desenvolvimento Front-end UI/UX do Medgrupo. Não há aplicação implementada aqui; este documento descreve o propósito, regras de negócio, dados, arquitetura recomendada, tecnologias e boas práticas para desenvolvimento e manutenção de uma solução que atenda ao desafio.

- Artefatos existentes no repositório:
  - `README.md`: enunciado do teste, links para Figma e orientações por senioridade.
  - `home.json`: dados estáticos a serem consumidos pela aplicação.
  - `fluxos.png`: diagrama dos fluxos obrigatórios de interação.

## Objetivo e Escopo

Entregar uma interface responsiva, acessível e performática que replique o layout proposto no Figma, consumindo os dados de `home.json`, implementando navegação lateral retrátil, modais de Produtos e Configurações (tema), e persistindo a escolha de tema do usuário localmente.

- Escopo mínimo (comum a todos):
  - HTML semântico, responsividade e acessibilidade.
  - Estados de UI: navegação retrátil/expandida, modais.
  - Troca e persistência de tema conforme paleta do Figma.
  - Organização de estilos por componentes (sem framework CSS).
- Por senioridade (conforme `README.md`):
  - Estágio: HTML/CSS/JS puro; foco em semântica e responsividade.
  - Júnior: Angular consumindo `home.json`, SCSS/Styled Components, BEM, animações.
  - Pleno: Stencil/Angular/React/Vue/Ionic/React Native, documentação em Storybook, animações avançadas.

## Regras de Negócio e Fluxos

Fluxos obrigatórios (vide `fluxos.png`):

1. Path Verde — ícone da tela “home”: abre modal “Produtos”.
2. Path Laranja — avatar na “home”: abre modal “Configurações” com troca de tema.
3. Path Azul — botão na “home”: retrai e expande a navegação.

Regras de tema:
- O usuário pode alternar o tema por cores definidas na Paleta do Figma.
- A escolha deve ser persistida (ex.: `localStorage`) e aplicada no carregamento seguinte.

Regras de navegação:
- Estado “retraído” mantém apenas ícones visíveis e tooltips acessíveis.
- Estado “expandido” exibe rótulos e realce do item ativo.
- O foco e a navegação por teclado precisam funcionar em ambos os estados.

Acessibilidade:
- Modais com foco aprisionado (focus trap), rótulos (`aria-labelledby`), descrições (`aria-describedby`) e fechamento por `Esc`.
- Ordem de tabulação lógica; componentes interativos com `role`/`aria-*` adequados e contraste suficiente.

## Dados de Entrada (`home.json`)

Estrutura dos dados (tipos sugeridos):

```ts
type NavItem = { icon: string; title: string };

type Conteudo = {
  icon: string;          // ex.: "clinica" (sprite/asset)
  header: string;        // título do conteúdo
  short: string;         // sigla ex.: "CLM"
  affix: Array<Record<"aulas"|"apostila"|"questoes", string>>; // percentuais
};

type Parcial = {
  acertos: string;       // "90%"
  questoes: number;      // 32
  weeks: number[];       // série temporal semanal (0–100)
};

type Tarefa = {
  title: string;
  category: string;
  schedule: string;      // intervalo textual
  icon: string;          // chave de ícone
};

type HomeData = {
  user: { avatar: string; notifications: boolean };
  navigation: NavItem[];
  conteudos: Conteudo[];
  parcial: Parcial[];
  tarefas: Tarefa[];
};
```

Observações:
- `icon` em navegação e tarefas referencia classes/nomes de sprite (ex.: `icon-home`).
- `parcial.weeks` é uma série para gráfico (ex.: sparkline/mini area chart).
- O arquivo é estático; em produções futuras, substituir por API.

## Arquitetura Recomendada

Este repositório não impõe uma stack única. Abaixo, uma proposta por nível e uma base comum de organização para manutenção futura.

Base comum (independe da stack):
- Componentização por domínio de UI: `Nav`, `Topbar`, `ConteudosList`, `ParcialChart`, `TarefasList`, `ModalProdutos`, `ModalConfiguracoes`, `ThemeSwitcher`.
- Design Tokens e CSS Custom Properties para temas: `:root { --color-primary: ... }`.
- BEM para nomear classes (e.g., `nav`, `nav__item`, `nav__item--active`).
- Separação de responsabilidades:
  - Camada de apresentação (componentes puros, estilos).
  - Camada de estado (ex.: Context/Store/Service para tema e layout).
  - Camada de dados (adapter para `home.json`/API).

Sugerido — Estágio (HTML/CSS/JS):
- Estrutura de pastas
  - `index.html` (semântica + landmarks ARIA)
  - `assets/` (ícones, fontes, imagens)
  - `styles/` (`base.css`, `tokens.css`, `components/*.css` via `@import`)
  - `scripts/` (`main.js`, `theme.js`, `modal.js`, `nav.js`, `data.js`)
- Build opcional com Vite apenas para servir/organizar (não obrigatório).

Sugerido — Júnior (Angular):
- `src/app/`
  - `core/` (services: `data.service.ts`, `theme.service.ts`, `layout.service.ts`)
  - `shared/` (componentes puros e utilitários)
  - `features/home/` (página e componentes da home)
  - `styles/` (`_tokens.scss`, `_mixins.scss`, `styles.scss`)
- Consumo de `home.json` via `HttpClient` (assets) e tipagem com interfaces.
- Testes com `Jasmine/Karma` (ou Jest) e Storybook para componentes.

Sugerido — Pleno (SPA moderna: React/Vue/Stencil):
- React: Vite + TypeScript; Context/Reducer para `theme/layout`; Testing Library + Jest; Storybook.
- Vue 3: Pinia para estado; Vite; Vitest; Storybook.
- Stencil: componentes web com `@Prop/@State`; estilos com SCSS; Storybook/Docs integrado.

## Estado e Comportamentos

- Navegação retrátil (`layout.isCollapsed`):
  - Alterna classe na raiz (`.layout--collapsed`).
  - Persiste preferência em `localStorage` (ex.: `layout.collapsed=true`).
  - Tooltips para itens quando colapsado; foco por teclado mantém acesso.
- Modal de Produtos (`ModalProdutos`):
  - Abre no clique do ícone “home”.
  - Fecha por backdrop, botão fechar e tecla `Esc`.
  - `aria-modal="true"`, foco no primeiro elemento interativo; retorno do foco ao trigger ao fechar.
- Modal de Configurações (`ModalConfiguracoes`):
  - Abre no clique do avatar.
  - Exibe `ThemeSwitcher` com opções de paleta; persiste seleção.
- Tema (`theme.current`):
  - Implementado via CSS Variables; trocar tema altera tokens.
  - Persistência: `localStorage.setItem('theme', key)`; leitura ao iniciar.

## Estilos, Temas e Tokens

- Definir tokens raiz:
  - Cores: `--color-primary`, `--color-bg`, `--color-surface`, `--color-text`, `--color-accent`, `--color-border`.
  - Tipografia: `--font-family: 'Open Sans', system-ui, ...`;
  - Espaçamentos: `--space-1..n`; Radius: `--radius-1..n`.
- Temas como namespaces:
  - `[data-theme="light"]:root { ... }`
  - `[data-theme="dark"]:root { ... }`
  - Outras variações conforme paleta do Figma.
- Sem framework CSS; usar BEM + SCSS/arquitetura modular se disponível.

## Acessibilidade (A11y)

- HTML semântico com landmarks: `header`, `nav`, `main`, `aside`, `footer`.
- Contraste mínimo WCAG AA; checar estados focados/ativos.
- Modais: focus trap, `aria-*`, fechamento por `Esc` e clique no overlay.
- Teclado: todos os componentes operáveis por `Tab`, `Enter`/`Space`, `Esc`.
- Leitores de tela: `aria-current` para item ativo da navegação; rotular ícones com `aria-label` ou `aria-hidden` quando decorativos.

## Responsividade

- Mobile-first; breakpoints a partir do layout do Figma.
- Layout fluido com CSS Grid/Flexbox; evitar dimensões fixas.
- Imagens responsivas (`srcset/sizes` quando aplicável) e ícones por fonte/sprite SVG.

## Tecnologias e Ferramentas

- Linguagens: HTML, CSS/SCSS, TypeScript/JavaScript.
- Fonte: Open Sans (link no Figma/Google Fonts).
- Bundler/Dev Server (quando aplicável): Vite.
- Qualidade de código:
  - ESLint (TS/JS), Stylelint (CSS/SCSS), Prettier.
  - Husky + lint-staged para validação pré-commit (opcional).
- Documentação de UI: Storybook (Júnior/Pleno).
- Testes: Jest/Vitest + Testing Library; E2E com Cypress/Playwright.

## Persistência e Banco de Dados

- Não há backend ou banco de dados neste repositório.
- Persistência local para preferências do usuário (tema, navegação): `localStorage`.
- Evolução futura (opcional):
  - API REST/GraphQL para conteúdos, tarefas e perfil do usuário.
  - Endpoints sugeridos: `GET /home`, `GET /conteudos`, `GET /tarefas`, `GET /usuario`.
  - Modelagem alinhada aos tipos de `home.json`.

## Integrações e Assets

- Ícones: chaves como `icon-home`, `icon-play` indicam biblioteca/sprite de ícones; mapear para classes CSS ou sprite SVG.
- Avatar: URL em `user.avatar`.
- Gráficos: `parcial.weeks` pode ser renderizado como sparkline simples (CSS/Canvas/SVG) ou com micro-lib sem dependência pesada.

## Estrutura de Pastas (sugestão)

Exemplo React/Vite:

```
src/
  assets/           # imagens, ícones, fontes
  components/       # componentes reutilizáveis (Modal, Button, Card, Icon)
  features/
    home/           # página e subcomponentes da Home
  services/         # adapters/dados (carrega home.json)
  state/            # theme/layout stores
  styles/
    tokens.css      # design tokens (CSS vars)
    base.css        # resets, helpers
    components/     # estilos BEM por componente
  App.tsx
  main.tsx
```

## Estratégia de Testes

- Unitários: lógica de `theme`, `layout`, parsing de `home.json`.
- Componentes: render e a11y (Testing Library) de `Nav`, `Modal`, `ThemeSwitcher`.
- E2E: fluxos dos três caminhos (verde/laranja/azul) e persistência do tema.

## Convenções e Manutenção

- BEM para classes CSS.
- TypeScript para tipagem (quando aplicável) com interfaces de `home.json`.
- Commits atômicos e mensagens convencionais (Conventional Commits).
- CI simples: lint + testes em PR; pré-visualização (Vercel/Netlify) quando aplicável.

## Riscos e Decisões

- Sem framework CSS: atenção a consistência visual; use tokens e utilitários leves.
- Acessibilidade: modais e navegação retrátil são pontos críticos.
- Performance: evitar bibliotecas pesadas apenas para gráficos ou animações.

## Como Rodar (exemplo Vite + React)

1. `npm create vite@latest templarios -- --template react-ts`
2. Copiar `home.json` para `public/` ou `src/assets/` e consumir via `fetch`/import.
3. Implementar estrutura/padrões descritos acima.
4. Scripts: `npm run dev`, `npm run build`, `npm run preview`.

## Referências

- `README.md` (neste repositório) — enunciado, prazos, links para Figma.
- `fluxos.png` — fluxos funcionais obrigatórios.
- `home.json` — dados de exemplo para a Home.

---

Nota: Esta documentação reflete o estado atual do repositório (artefatos de teste). Atualize este documento conforme a implementação evoluir (decisões arquiteturais, libs escolhidas, detalhes de build, endpoints reais, etc.).
