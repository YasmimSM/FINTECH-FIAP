# Yuna Tech – Fintech

Projeto da **Fase 4 (View)** – FIAP
**Autora:** Yasmim Santos Matias – RM 576942

## Sobre o projeto
A **Yuna Tech** é uma fintech de controle financeiro pessoal. Na Fase 2 as telas foram desenhadas no Figma (Dashboard, Transações, Metas e Investimentos). Nesta fase, a tela principal foi recriada para a web com **HTML** e **Tailwind CSS**.

A atividade pede apenas **uma tela**. Por isso, o **Dashboard** reúne, como seções da mesma página, o resumo financeiro, as transações, as metas e os investimentos planejados no Figma. Os dados são **fictícios**, só para demonstração.

## O que a tela mostra
- **Menu lateral** com a marca, os links (Dashboard, Transações, Metas, Investimentos) e o usuário com a opção "Sair".
- **Cabeçalho** com boas-vindas, campo de busca, notificações e perfil.
- **Resumo financeiro:** saldo total, entradas, despesas e economia do mês.
- **Gráficos de barras:** receitas x despesas e evolução do saldo (Jan a Mar), com os mesmos valores dos cards.
- **Registrar Nova Transação:** formulário do Figma (descrição, categoria, valor, forma de pagamento e data) com os botões Salvar Transação e Cancelar. Os campos são obrigatórios; o valor aceita só números e a data abre o calendário.
- **Transações recentes** em uma tabela.
- **Minhas metas:** três metas com valor guardado, valor da meta, porcentagem e quanto falta.
- **Meus investimentos:** total investido, rendimento e a divisão da carteira.

> Busca, notificações, "Sair" e o envio do formulário são apenas visuais: o navegador valida os campos, mas nada é gravado, pois a atividade não usa JavaScript.

## Tecnologias
- **HTML5** com tags semânticas (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`) `<table>` para as transações e `<form>` com `label`, `input` e `select` para o registro.
- **Tailwind CSS** (via CLI) para todo o layout e a estilização.
- **Google Fonts** (Poppins), importada no `input.css`.
- Sem JavaScript.

## Estrutura de pastas
```
yuna-tech/
├── src/
│   └── input.css        # entrada do Tailwind: fonte, import e cores (@theme)
├── dist/
│   ├── index.html       # a página
│   └── css/
│       └── styles.css   # CSS gerado pelo Tailwind
├── package.json
└── README.md
```

## Como abrir o projeto
1. Baixe/extraia o projeto (se estiver em ZIP, extraia antes de abrir).
2. Abra o arquivo **`dist/index.html`** no navegador.

O CSS já vem gerado em `dist/css/styles.css`, então não precisa instalar nada. A fonte Poppins vem da internet; sem conexão, o navegador usa uma fonte padrão e a página continua funcionando.

## Como alterar o projeto
```
npm install
npm run build
```
O comando `build` fica observando o `src/input.css` e o `dist/index.html` e atualiza o `dist/css/styles.css` a cada alteração.

## Como o código funciona
**`dist/index.html`**: dividido em blocos. O `<aside>` é o menu; o `<main>` guarda o cabeçalho e as `<section>` de resumo, gráficos, formulário e transações, metas e investimentos. Os links do menu (`href="#metas"`) levam às seções pelo `id`.

**`src/input.css`**: importa a fonte e o Tailwind e usa a diretiva `@theme` para criar a fonte `font-poppins` e as cores da marca (`yuna`, `yuna-escuro`, `yuna-claro`, `entrada`, `despesa`), que viram classes como `bg-yuna` e `text-yuna`.

**Classes do Tailwind usadas:**
- **Layout:** `flex` e `grid` (`grid-cols-*`, `col-span-*`, `gap-*`).
- **Espaçamento e tamanhos:** `p-*`, `m-*`, `w-*`, `h-*`, incluindo valores como `w-[40%]` nas barras de progresso.
- **Visual:** cores, `rounded-*`, `border`, degradê `bg-linear-to-br` e tipografia (`text-*`, `font-*`).
- **Interação:** `hover:` com `duration-300` para mudar a cor ao passar o mouse.
- **Responsividade (Mobile First):** `md:` a partir de 768px e `lg:` a partir de 1024px. No celular tudo fica em uma coluna e o menu vira uma barra no topo; no desktop o menu fica à esquerda e os cards se organizam em colunas.

## Identidade visual
- Roxo `#8643bd` como cor principal, com fundo escuro no menu.
- Verde para entradas e rendimentos; vermelho/rosa para despesas.
- Fonte Poppins; cards brancos com bordas arredondadas.

## Observações
- Todos os valores e nomes de metas são ilustrativos.
- Projeto acadêmico, sem integração com banco de dados ou API.
