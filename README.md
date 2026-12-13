# 🍕 Veneza.Jr Pizzaria Delivery

Site de delivery para a **Veneza.Jr Pizzaria**: o cliente monta a pizza, confirma o pedido e envia tudo pronto pelo WhatsApp. Também inclui um painel simples para o lojista acompanhar os pedidos.

> ⚠️ **Projeto em fase de teste (Versão 4.6 Beta).** Ainda está em desenvolvimento e pode mudar bastante. Veja a seção [Limitações](#limitações-conhecidas) antes de usar com clientes reais.

**Desenvolvido por [Thulio Ruiz Gonzales](#autor), estudante.**

---

## O que o site faz

**Para o cliente**

- Cardápio com **41 pizzas salgadas**, **7 doces** e **3 bebidas** (garrafas de 2 litros).
- Pizzas salgadas separadas em subseções: Queijos, Carnes, Frango, Peixe, Calabresa e bacon, Presunto e mistas e Vegetarianas.
- Montagem do pedido em poucas etapas: tipo e tamanho (**broto** ou **grande**), sabores e, por fim, borda e observações.
- **Meio a meio**: é cobrado o valor do sabor mais caro.
- **Borda recheada** opcional (Catupiry, Cheddar, Cream cheese ou Chocolate ao leite).
- Carrinho e finalização em 2 etapas (dados do cliente, depois entrega e pagamento).
- Ao confirmar, o **WhatsApp abre com o pedido pronto** para enviar à pizzaria.
- Acompanhamento do pedido dentro do site.
- Seção de **Novidades** com destaque para os sabores novos.

**Para o lojista**

- Painel em formato **Kanban**: Novos pedidos, Em preparo, Em entrega e Concluídos.
- Indicadores do dia (pedidos, faturamento, ticket médio e pedidos em andamento).
- Aviso sonoro de novo pedido, alerta de pedido atrasado e botão para avisar o cliente pelo WhatsApp.
- Envio das fotos da seção Novidades.

**Interface e acessibilidade**

- Tema escuro, pensado primeiro para o celular (menu de três barrinhas, barras de filtro arrastáveis e telas de pedido em formato de gaveta).
- Janelas com foco controlado, rótulos nos botões, respeito à configuração de "reduzir animações" do aparelho e campos de formulário com preenchimento automático.

---

## Tecnologias

- **HTML, CSS e JavaScript puro**, tudo em **um único arquivo** (`veneza-jr-pizzaria.html`).
- Sem framework, sem dependências e sem etapa de build.
- Fontes **Fraunces** e **Inter** carregadas do Google Fonts.
- Dados dos pedidos guardados no `localStorage` do navegador.

---

## Como rodar

1. Baixe ou clone o repositório.
2. Abra o arquivo `veneza-jr-pizzaria.html` no navegador.

Para publicar na internet, qualquer hospedagem de arquivos estáticos serve (GitHub Pages, Netlify, Vercel etc.). Se for usar o GitHub Pages, renomeie o arquivo para `index.html`.

---

## Como configurar

As configurações ficam no início do `<script>`, no bloco **CONFIGURAÇÃO**:

| Variável | Para que serve |
| --- | --- |
| `WHATS` | WhatsApp da pizzaria, com DDI e DDD (ex.: `55` + DDD + número) |
| `HOURS` | Texto do horário de funcionamento |
| `PASS` | Senha de **demonstração** do painel do lojista |
| `LEGAL` | Razão social, CNPJ e endereço da loja (aparece no rodapé quando preenchido) |
| `BORD_PRICE` e `BORD` | Preço e sabores da borda recheada |
| `DRINKS` | Bebidas e preços |
| `NOV_ORDEM` e `NOV_FOTOS` | Ordem e fotos da seção Novidades |

**Cardápio:** as pizzas ficam nas listas `SAL` (salgadas) e `DOC` (doces), uma por linha, no formato:

```
Nome|Ingredientes|Preço broto|Preço grande|TAG (opcional)
```

Para marcar uma pizza como novidade, use `NOVIDADE` no último campo. As subseções das salgadas ficam na lista `GRP`: ao incluir uma pizza nova em `SAL`, coloque o nome dela também em uma das categorias para que apareça na tela.

---

## Limitações conhecidas

Por ser um projeto em teste, ainda existem pontos importantes:

- **Os pedidos ficam só no navegador de quem fez o pedido.** O painel do lojista enxerga apenas os pedidos feitos no mesmo aparelho e navegador. O pedido "de verdade" chega à pizzaria pela mensagem de WhatsApp.
- **A senha do painel está no código** (`PASS`), então qualquer pessoa pode vê-la. Serve só para demonstração.
- **Não há pagamento online.** O pagamento é combinado na entrega (cartão ou dinheiro).
- **A taxa de entrega não é calculada.** O cliente consulta pelo WhatsApp.
- **O site não bloqueia pedidos fora do horário** de funcionamento.
- Ainda faltam dados legais da loja (CNPJ e endereço), que podem ser preenchidos em `LEGAL`.

---

## Próximos passos

- [ ] Banco de dados na nuvem para o painel receber pedidos de qualquer aparelho.
- [ ] Login de verdade para o lojista.
- [ ] Indicador "Aberto agora / Fechado".
- [ ] Cálculo da taxa de entrega por bairro.
- [ ] Mais testes em celulares diferentes.

---

## Autor

**Thulio Ruiz Gonzales**, estudante.

Projeto feito para estudo e prática de desenvolvimento web.

---

## Licença

Ainda não definida.
