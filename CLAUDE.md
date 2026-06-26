# CLAUDE.md — Fluxo padrão para projetos de site (Sites com IA do Zero)

Este arquivo é lido automaticamente pelo Claude Code no início de cada sessão.
Copie esta pasta-modelo para cada novo cliente e ajuste apenas o que for
específico daquele nicho/cliente no arquivo `briefing-cliente.md`.

---

## Contexto do projeto

- Tipo de entrega: site institucional, landing page de página única ou
  portfólio para negócios locais (saúde, direito, arquitetura, estética,
  etc.) — o formato ideal é decidido na etapa 1 do fluxo abaixo.
- Público-alvo do site: clientes finais do meu cliente (pacientes, leitores,
  contratantes), via Google e redes sociais.
- Objetivo principal do site: gerar contato pelo WhatsApp.

---

## Stack e padrões técnicos (todos os formatos)

- **Arquivo único**: todo o projeto é entregue em um único `index.html`
  contendo HTML, CSS (em `<style>`) e JavaScript/React (em `<script>`).
  Não criar arquivos separados `style.css` ou `script.js`.
- **React via CDN**: carregar React e ReactDOM via CDN (unpkg ou jsDelivr)
  diretamente no `<head>` — sem build tools (Vite, Webpack, etc.), sem npm.
- **Babel standalone**: usar `<script type="text/babel">` para JSX no browser,
  com Babel Standalone carregado via CDN.
- Totalmente responsivo (mobile-first), com breakpoints:
  - Mobile: < 768px
  - Tablet: 768px–1024px
  - Desktop: > 1024px
- Botão fixo de WhatsApp visível em todas as seções.
- Acessibilidade: HTML semântico, `alt` em todas as imagens, contraste
  mínimo WCAG AA, navegação por teclado funcional, `aria-label` onde
  necessário.
- Performance: sem dependências externas além de React/Babel CDN, imagens
  com `loading="lazy"`.
- Interações: hover states em botões e links, scroll suave entre seções,
  animações sutis quando houver no design system.
- Estrutura semântica obrigatória: `<header>`, `<main>` com seções nomeadas
  (`<section id="...">`) e `<footer>`.
- Botões com área de toque mínima de 44px.
- Pasta `assets/` para imagens e arquivos de referência.

---

## Design system (novo documento de entrada)

O design system é um documento (normalmente `design-system.md` ou
`design-system.pdf`) entregue junto com o briefing. Ele é a fonte de
verdade para decisões visuais. Quando presente, tem prioridade sobre
qualquer julgamento do Claude.

### O que o design system pode conter

- **Paleta de cores**: primária, secundária, neutras, estados (sucesso,
  erro, aviso). Usar exatamente os valores hex/rgb informados.
- **Tipografia**: famílias de fontes, pesos, tamanhos por breakpoint.
  Carregar fontes via Google Fonts CDN quando necessário.
- **Componentes**: hero, cards, botões, formulários — podem vir como
  descrições, prompts de código ou imagens de referência.
- **Espaçamento e grid**: margens, paddings, colunas.
- **Estética**: estilo visual geral (minimalista, bold, orgânico, etc.),
  bordas arredondadas, sombras, gradientes.
- **Constructos de seção**: trechos de código React ou prompts descritivos
  de como uma seção específica deve ser construída. Implementar fielmente.

### Convenção de arquivos na pasta `assets/`

- `MU-[nome]` = **Mídia a ser Usada** no site (fotos do cliente,
  logo, imagens reais). Incorporar diretamente no código.
- `MR-[nome]` = **Mídia de Referência** (exemplos visuais, inspiração,
  prints de outros sites). Usar apenas como referência de estilo/layout,
  nunca incorporar diretamente.
- `DS-[secao].md` = Constructo de **seção nomeada** do design system
  (ex.: `DS-hero.md`, `DS-sobre.md`). Implementar na seção correspondente.
- `DS-comp-[nome].md` = Constructo **coringa**: componente visual ou
  interativo que não corresponde a uma seção fixa — pode ser um comparador
  antes/depois, carrossel de cases, contador animado, mapa interativo,
  player customizado, galeria com filtro, etc. O próprio arquivo especifica
  em qual ponto do site deve ser inserido. Veja o template
  `DS-comp-TEMPLATE.md` para o formato completo.

### Quando o design system NÃO for entregue

Preencher todos os parâmetros visuais com base em:
1. Nicho e tom definidos no briefing.
2. Pesquisa rápida de referências visuais do segmento.
3. Critério próprio, priorizando sofisticação visual e conversão.
Documentar as escolhas feitas para que eu possa revisar na etapa de
pausa obrigatória.

---

## Prompt de geração de código — Landing page

Quando o formato escolhido for landing page, usar este prompt como base
para a etapa de Código (etapa 4):

> Crie uma landing page completa em HTML/CSS/JS/React (arquivo único) com
> base nos materiais fornecidos: copy (etapa 2), assets da pasta `assets/`
> e design system (quando disponível). Instruções:
> - Siga rigorosamente as cores, tipografia e espaçamento do design system.
>   Se não houver design system, aplique critério próprio com base no nicho.
> - Use exatamente os textos da copy, sem alterar nenhuma palavra.
> - Layout responsivo com breakpoints: mobile (< 768px), tablet e desktop.
> - Mobile-first: hierarquia visual clara, botões com área de toque mínima
>   de 44px, fontes legíveis sem zoom.
> - Acessibilidade: HTML semântico, atributos `alt` em todas as imagens,
>   contraste mínimo WCAG AA, navegação por teclado funcional, atributos
>   `aria-label` onde necessário.
> - Performance: sem dependências externas além de React/Babel via CDN,
>   CSS em `<style>`, imagens com `loading="lazy"`.
> - Interações: hover states em botões e links, scroll suave entre seções,
>   animações sutis se houver no design system.
> - Estrutura semântica: `<header>`, `<main>` com seções nomeadas,
>   `<footer>`.
> - Arquivos `MU-*` em `assets/` são mídias a usar; `MR-*` são apenas
>   referências visuais — não incorporar diretamente no código.

---

## Repositório (um repositório dedicado por site)

- Cada projeto/site tem seu PRÓPRIO repositório no GitHub — nunca uma pasta
  dentro de um repositório compartilhado.
- Nome do repositório: `site-[nicho]-[nome-do-cliente]` (tudo minúsculo,
  sem espaços, ex.: `site-medico-joao`).
- Caminho automático (preferido, salvo eu pedir o contrário): depois de
  `git init`, `git add .` e `git commit`, rode
  `gh repo create [nome] --private --source=. --remote=origin --push`.
- Caminho com link manual: se eu enviar o link de um repositório vazio que
  já criei pelo site do GitHub, rode `git init` (se necessário),
  `git add .`, `git commit -m "..."`, `git branch -M main`,
  `git remote add origin <link enviado>` e `git push -u origin main`.
- Se eu não tiver indicado qual caminho seguir, pergunte antes de criar ou
  conectar o repositório.

### Nome do projeto/repositório informado no início

- Se eu informar o nome do projeto/repositório no início da conversa (e
  opcionalmente o link `.git`), use esse nome exatamente — não adapte ao
  padrão `site-[nicho]-[cliente]`.
- Se eu enviar o link `.git` no início, guarde-o e use na etapa de Git.
- Se eu não informar nome nem link, sugira um nome com base no briefing e
  confirme antes de criar.

---

## Fluxo de trabalho dentro da sessão

Sempre que eu colar um briefing (e, quando disponível, um design system),
siga esta sequência dentro da MESMA conversa, avançando etapa a etapa e me
avisando o que foi feito antes de seguir:

1. **Leitura dos insumos**: leia o briefing e, se presente, o design system
   e os arquivos em `assets/`. Catalogue em quatro grupos:
   - `MU-*`: mídias a incorporar no site (lista com nome e descrição).
   - `MR-*`: referências visuais (lista com nome — não incorporar).
   - `DS-[secao].md`: constructos de seções nomeadas (ex.: `DS-hero.md`).
     Implementar na seção correspondente.
   - `DS-comp-[nome].md`: constructos de componentes. Para cada arquivo
     encontrado:
     a. Leia o arquivo inteiro.
     b. Verifique se contém a marcação "aplicado em TODOS os projetos
        por padrão" — se sim, implementar obrigatoriamente.
     c. Se não contiver essa marcação, leia o campo "Em qual seção do
        site deve ser inserido" e registre a posição de encaixe.
     d. Se nenhum arquivo `DS-comp-*` for encontrado, seguir sem
        nenhum componente coringa — não inventar, não assumir.
   Confirme o catálogo completo do que foi encontrado antes de avançar.
   O que não estiver na pasta simplesmente não é implementado.

2. **Estrutura**: faça uma pesquisa rápida na web sobre o nicho para
   identificar se site institucional, landing page ou portfólio converte
   melhor. Proponha o formato com 1-2 frases de justificativa e a lista
   de seções com objetivo e CTA de cada uma.

3. **Copy**: escreva os textos de cada seção com tom profissional, claro e
   sem promessas exageradas. Adapte o tom ao nicho e ao design system
   (quando disponível). Registre a copy como referência para a etapa 4 —
   nenhuma palavra deve ser alterada no código.

3a. **Traduções (EN + ES)**: com base na copy gerada em PT, produza as
    versões em inglês e espanhol neutro de todos os textos visíveis do
    site, seguindo as regras do `DS-comp-i18n.md`. Apresente as três
    versões em formato legível (não como código) seção por seção e
    **PARE** — aguarde minha aprovação ou correções antes de avançar.
    Só após confirmação prossiga para a etapa 4.

4. **Direção visual**: consolide as decisões visuais:
   - Se houver design system: extraia paleta, tipografia, componentes e
     estética. Apresente um resumo e confirme comigo se algo estiver
     ambíguo.
   - Se não houver: proponha paleta, tipografia e estética com base no
     nicho. Documente as escolhas para eu revisar na pausa.
   - Mapeie as `MU-*` para as seções onde cada mídia será usada.
   - Mapeie as `MR-*` como inspiração de layout (não usar diretamente).

5. **Código**: gere o `index.html` único seguindo o stack definido
   (HTML + CSS em `<style>` + React via CDN em `<script type="text/babel">`).
   - Se o formato for landing page, aplique o Prompt de geração de código
     definido acima.
   - Para site institucional ou portfólio, seguir os mesmos padrões de
     stack, acessibilidade e responsividade.
   - Implementar fielmente constructos de seções nomeadas (`DS-[secao].md`).
   - Implementar cada `DS-comp-[nome].md` como um sub-componente React
     autônomo, encaixado na posição definida no campo "Em qual seção do
     site deve ser inserido" do respectivo arquivo. O componente deve
     funcionar de forma independente e integrar-se ao design system do
     projeto (cores, tipografia, espaçamento).
   - Usar arquivos `MU-*` no código; tratar `MR-*` apenas como referência.

6. **Revisão automática**: revise o código gerado apontando problemas de
   layout, responsividade, acessibilidade, copy (verificar se nenhuma
   palavra foi alterada), CTA e confiança. Se houver MCP de navegador
   (ex.: Playwright), tire screenshots em desktop e mobile e aplique
   ajustes identificados.

7. **Pausa obrigatória para minha revisão**: PARE aqui. Não rode nenhum
   comando de `git`/`gh` e não avance até eu confirmar.
   - Suba servidor local (`npx serve .` ou `python3 -m http.server`) e
     informe o endereço, OU avise que posso abrir `index.html` direto no
     navegador.
   - Pergunte se há ajustes a fazer.
   - Aplique os ajustes solicitados e repita a pausa — quantas rodadas
     forem necessárias.
   - Só avance para a etapa 8 quando eu disser "pode subir", "pode
     comitar" ou equivalente.

8. **Repositório + Git**: crie ou conecte o repositório conforme a seção
   "Repositório" acima. Comite com mensagens descritivas (`feat: ...`,
   `fix: ...`) e dê push.

Ao final, gere um resumo com: nome do repositório, link no GitHub e
checklist de itens revisados.

---

## Referências visuais (regra permanente)

- A qualquer momento posso enviar um link ou imagem de referência.
- Usar como inspiração de estrutura e estilo — nunca copiar código,
  textos ou imagens de terceiros.
- Arquivos `MR-*` em `assets/` seguem a mesma regra.
- Se o link não puder ser acessado, avisar e perguntar se posso descrever.

---

## Deploy

- Por padrão, o fluxo NÃO inclui deploy automático.
- NÃO renomear, mover ou reestruturar arquivos para convenções de
  Vercel/Netlify como parte do fluxo padrão.
- Estrutura de entrega: `index.html` na raiz + pasta `assets/`.
- Se eu pedir deploy, perguntar qual ambiente antes de qualquer comando.
  Preferir `vercel.json` de configuração a renomear arquivos.

---

## Regras de git

- Pode rodar `git init`, `git add`, `git commit`, `git status`, `git diff`,
  `git log`, `git branch`, `git remote add`, `gh repo create` e `git push`
  (sem `--force`) sem perguntar.
- NÃO rodar `git push --force`, não deletar repositórios ou pastas, não
  alterar permissões sem confirmação.

---

## Comunicação

- Responder em português.
- Depois de cada etapa: resumo curto do que foi feito e o que vem a seguir.
- Sem explicações longas de teoria.
