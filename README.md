# MultiShield - C.S.T. Simulator

Simulador de investimentos com **dinheiro virtual** (renda fixa e variável), dicas com pontos positivos e negativos a cada ação, painel de risco, importação de planilhas e login local por perfil. HTML + CSS + JavaScript puro, sem build.

## Como abrir no VS Code
1. `File > Open Folder...` e escolha esta pasta.
2. Instale a extensão **Live Server** (o VS Code sugere automaticamente).
3. Clique com o botão direito em `index.html` > **Open with Live Server** (http://127.0.0.1:5500).
   - Alternativa com Node.js: `npm start`.
   - Abrir o arquivo direto (file://) também funciona, mas o armazenamento do navegador pode se comportar diferente.

## Estrutura
```
index.html        App principal (login, mercado, carteira, dicas)
acesso.html       Página de acesso (porta de entrada; leva ao index.html)
css/style.css     Estilos do app (temas claro/escuro, cabeçalho preto da marca)
css/acesso.css    Estilos da página de acesso
js/app.js         Toda a lógica do app
assets/logo.svg   Logo (verde e vermelho sobre preto)
data/             Planilhas e CSVs para importar na aba "Importar / Exportar"
```

## O que editar onde (em js/app.js)
- `DEF` e `CAT`: catálogo de ativos e preços simulados de partida.
- `TY` e `TD`: tipos de transação e textos explicativos.
- `PR`: produtos de renda fixa (taxas, IR, liquidez, prós e contras). Valores de referência de nov/2026 (Selic 13,75%); atualize com as taxas reais.
- `tipFor` e `tipRF`: regras das dicas.
- Seção "Login": perfis locais (PIN com hash SHA-256 + sal) e botão de conta Claude.

## Importante
- Preços da renda variável são **simulados**; não são cotações reais.
- O login é **local ao navegador** (localStorage): protege contra uso casual, não é segurança real. Para login de verdade, é preciso um servidor/serviço de autenticação.
- A importação de `.xlsx` usa a biblioteca SheetJS via CDN (precisa de internet); CSV funciona offline.
- O botão "Entrar com conta Claude" só funciona dentro da hospedagem do Claude; localmente ele não aparece.
- Conteúdo educativo. Nenhum investimento garante lucro e nada aqui é recomendação de investimento.
