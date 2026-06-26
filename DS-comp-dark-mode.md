# DS-comp — Alternância Modo Claro / Modo Escuro (Dark Mode Toggle)

Este é um constructo coringa aplicado em TODOS os projetos por padrão.
Não precisa ser mencionado no briefing — o Claude Code lê este arquivo
e implementa automaticamente.

---

## Identificação

- Nome do componente: Dark Mode Toggle
- Apelido curto: dark-mode
- Em qual seção do site deve ser inserido:
  Botão de toggle fixo no canto superior direito do `<header>`,
  sempre visível independente do scroll. Em mobile, integrado ao
  menu ou posicionado no canto superior direito da navbar.
- Contexto de uso: presente em todos os projetos. Permite ao visitante
  alternar entre modo claro e escuro com persistência da preferência
  via localStorage. Respeita automaticamente a preferência do sistema
  operacional do usuário (prefers-color-scheme) como estado inicial.

---

## Comportamento e interação

- Interação principal: clique/toque no botão toggle no header.
- Estado inicial: detectar `prefers-color-scheme` do sistema. Se o
  sistema preferir escuro, iniciar em modo escuro. Caso contrário,
  iniciar em modo claro. Se o usuário já tiver alternado antes,
  respeitar a preferência salva em localStorage.
- Persistência: salvar escolha em localStorage com chave `theme`.
  Ao carregar a página, aplicar o tema salvo antes do primeiro
  render para evitar flash de tema errado (FOUC).
- Transição: todas as propriedades de cor com `transition: color 0.3s
  ease, background-color 0.3s ease` — transição suave ao alternar.
- Ícone do botão:
  - Modo claro ativo: ícone de lua (🌙 ou SVG de lua) indicando que
    clicar ativa o escuro.
  - Modo escuro ativo: ícone de sol (☀️ ou SVG de sol) indicando que
    clicar ativa o claro.
  - Área de toque mínima: 44×44px.
  - aria-label dinâmico: "Ativar modo escuro" / "Ativar modo claro".
- Acessibilidade: botão focável por teclado, aria-label atualizado
  conforme estado, role="button", sem depender apenas de cor para
  comunicar estado.

---

## Sistema de cores — regras de inferência

O tema é implementado via variáveis CSS (custom properties) na raiz
(`--cor-fundo`, `--cor-texto`, `--cor-primaria`, etc.), aplicadas
em `[data-theme="light"]` e `[data-theme="dark"]` no elemento `<html>`.

### Quando o design system tiver paleta completa para ambos os modos
Usar exatamente os valores informados. Não inventar variantes.

### Quando o design system tiver paleta só para um modo (ou nenhum)
O Claude Code deve inferir e documentar as variantes faltantes seguindo
estas regras de inferência, aplicadas por papel semântico:

**Fundo principal**
- Claro → branco ou off-white levemente quente (ex.: #FAFAF8, #F8F6F2)
- Escuro → tom muito escuro derivado da cor primária da paleta,
  desaturado (ex.: se primária for azul-petróleo #1B4F72, o fundo
  escuro será #0D1F2D). Nunca preto puro (#000) — use no mínimo #0F0F0F.

**Fundo secundário** (cards, seções alternadas)
- Claro → 5–8% mais escuro que o fundo principal
- Escuro → 5–8% mais claro que o fundo principal escuro

**Texto principal**
- Claro → quase-preto quente (ex.: #1A1A1A, #1C1C1E)
- Escuro → quase-branco quente (ex.: #F0EDE8, #EDEBE6). Nunca
  branco puro (#FFF) sobre fundo escuro.

**Texto secundário** (legendas, subtítulos)
- Claro → cinza médio com leve tom da paleta (ex.: #6B6B6B)
- Escuro → cinza claro com leve tom da paleta (ex.: #A0A0A0)

**Cor primária** (botões CTA, destaques, links)
- Modo claro → valor original do design system
- Modo escuro → versão 10–15% mais clara da primária para manter
  contraste WCAG AA sobre fundo escuro. Se já for clara, manter.

**Cor primária — hover**
- Claro → 10% mais escura que a primária
- Escuro → 10% mais clara que a primária do modo escuro

**Bordas e divisores**
- Claro → rgba(0,0,0,0.10) — sutil sobre fundo claro
- Escuro → rgba(255,255,255,0.10) — sutil sobre fundo escuro

**Sombras**
- Claro → box-shadow com rgba(0,0,0,0.08–0.15)
- Escuro → box-shadow com rgba(0,0,0,0.30–0.50) — mais pronunciada,
  pois o contraste de sombra é menor em fundos escuros

**Botão WhatsApp fixo**
- Manter verde WhatsApp (#25D366) em ambos os modos — é uma cor de
  marca que não deve variar.

### Verificação de contraste obrigatória
Após inferir as cores, verificar mentalmente que texto principal sobre
fundo principal atinge contraste mínimo WCAG AA (4.5:1 para texto
normal, 3:1 para texto grande). Se não atingir, ajustar luminosidade
até atingir — documentar o ajuste.

---

## Implementação técnica (React + CSS variables)

### Estrutura de variáveis CSS

```css
/* Aplicar em <style> no index.html */

[data-theme="light"] {
  --cor-fundo:          /* inferir conforme regras acima */;
  --cor-fundo-sec:      /* inferir */;
  --cor-texto:          /* inferir */;
  --cor-texto-sec:      /* inferir */;
  --cor-primaria:       /* do design system ou inferir */;
  --cor-primaria-hover: /* inferir */;
  --cor-borda:          rgba(0,0,0,0.10);
  --cor-sombra:         rgba(0,0,0,0.08);
}

[data-theme="dark"] {
  --cor-fundo:          /* inferir */;
  --cor-fundo-sec:      /* inferir */;
  --cor-texto:          /* inferir */;
  --cor-texto-sec:      /* inferir */;
  --cor-primaria:       /* inferir variante clara */;
  --cor-primaria-hover: /* inferir */;
  --cor-borda:          rgba(255,255,255,0.10);
  --cor-sombra:         rgba(0,0,0,0.35);
}

/* Transição suave global */
*, *::before, *::after {
  transition: color 0.3s ease, background-color 0.3s ease,
              border-color 0.3s ease, box-shadow 0.3s ease;
}
```

### Componente React do toggle

```jsx
// Aplicar antes do primeiro render para evitar FOUC
// Colocar em <script> síncrono no <head>, antes do Babel:
// const saved = localStorage.getItem('theme');
// const sys = window.matchMedia('(prefers-color-scheme: dark)').matches
//   ? 'dark' : 'light';
// document.documentElement.setAttribute('data-theme', saved || sys);

function DarkModeToggle() {
  const [theme, setTheme] = React.useState(() => {
    return document.documentElement.getAttribute('data-theme') || 'light';
  });

  const toggle = () => {
    const next = theme === 'light' ? 'dark' : 'light';
    setTheme(next);
    document.documentElement.setAttribute('data-theme', next);
    localStorage.setItem('theme', next);
  };

  return (
    <button
      onClick={toggle}
      aria-label={theme === 'light' ? 'Ativar modo escuro' : 'Ativar modo claro'}
      style={{
        background: 'none',
        border: 'none',
        cursor: 'pointer',
        fontSize: '1.4rem',
        lineHeight: 1,
        padding: '8px',
        minWidth: '44px',
        minHeight: '44px',
        display: 'flex',
        alignItems: 'center',
        justifyContent: 'center',
        borderRadius: '50%',
        color: 'var(--cor-texto)',
      }}
    >
      {theme === 'light' ? '🌙' : '☀️'}
    </button>
  );
}
```

### Uso no restante do site

Todos os componentes do site devem usar as variáveis CSS em vez de
valores de cor fixos. Exemplos:

```css
body          { background: var(--cor-fundo); color: var(--cor-texto); }
.card         { background: var(--cor-fundo-sec); border: 1px solid var(--cor-borda); }
.btn-cta      { background: var(--cor-primaria); color: #fff; }
.btn-cta:hover{ background: var(--cor-primaria-hover); }
h1, h2, h3   { color: var(--cor-texto); }
p.secundario  { color: var(--cor-texto-sec); }
```

---

## Documentação obrigatória ao implementar

Ao implementar este constructo, o Claude Code deve gerar um comentário
no topo do bloco `<style>` do `index.html` documentando todas as cores
inferidas, no formato:

```css
/*
  PALETA DO PROJETO — [Nome do projeto]
  Gerada em: [data]

  MODO CLARO
  --cor-fundo:          #VALOR  (origem: briefing / inferida)
  --cor-fundo-sec:      #VALOR  (origem: inferida — 6% mais escura que fundo)
  --cor-texto:          #VALOR  (origem: inferida — quase-preto quente)
  ...

  MODO ESCURO
  --cor-fundo:          #VALOR  (origem: inferida — derivada da primária #XXXX)
  ...

  CONTRASTE VERIFICADO: texto/fundo claro X.X:1 ✓ / texto/fundo escuro X.X:1 ✓
*/
```

Isso permite revisar e ajustar as cores na pausa obrigatória (etapa 7
do fluxo) sem precisar caçar valores espalhados pelo código.

---

## Referências visuais

Nenhuma referência obrigatória — o comportamento é universal.
Se houver arquivos `MR-darkmode-*.jpg` em assets/, usar como
inspiração para o estilo visual do toggle (ícone, posição, animação).

---

## Notas adicionais

- Este constructo é aplicado em TODOS os projetos, mesmo que o briefing
  não mencione dark mode.
- O toggle deve ser o primeiro elemento focável após o logo no header
  para facilitar acesso por teclado.
- Em sites com vídeo de fundo no hero: no modo escuro, adicionar
  overlay rgba(0,0,0,0.45) sobre o vídeo para manter legibilidade.
- Imagens com fundo branco embutidas (fotos de produto, logos de
  terceiros): considerar adicionar border-radius e leve borda
  `var(--cor-borda)` no modo escuro para não "flutuar" sobre o fundo.
