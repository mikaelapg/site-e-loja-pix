# Site + Loja com Pix e WhatsApp (sem servidor)

Site institucional e loja virtual para uma tornearia/oficina, feitos só com HTML, CSS e JavaScript. Não tem servidor, banco de dados, mensalidade de plataforma nem taxa por venda.

O cliente monta o carrinho, paga no **Pix com o valor exato** (QR Code gerado no próprio navegador) e o pedido sai pronto no **WhatsApp** da loja. Preços e estoque ficam numa **planilha do Google**.

> Os dados deste repositório são fictícios: "Tornearia Modelo", telefones, endereço, chave Pix e produtos de exemplo.

Desenvolvido por **Mikaela Perez**.

## O que tem aqui

**Site institucional (`index.html`)**
- Serviços com botões de WhatsApp que já abrem com a mensagem certa para cada serviço
- Formulário de orçamento que chega por e-mail (FormSubmit), com o WhatsApp como alternativa se o envio falhar
- Aviso "Aberto agora" calculado pelo horário de funcionamento
- Galeria com fallback ilustrado enquanto não houver fotos
- Torno animado em `<canvas>` na abertura, respeitando `prefers-reduced-motion`
- SEO local com dados estruturados (`LocalBusiness`), sitemap e Open Graph

**Loja virtual (`loja.html`)**
- Catálogo com busca por código, filtros por categoria e marca e página de produto
- Carrinho salvo no navegador (`localStorage`), em etapas: itens › dados › Pix › enviado
- **Pix "copia e cola" e QR Code com o valor do pedido**, no padrão BR Code do Banco Central (EMV, CRC16-CCITT), sem gateway de pagamento
- **Gerador de QR Code próprio** (`qr.js`), sem biblioteca externa
- Código do pedido que vai junto no Pix como identificador, para a loja conferir o pagamento
- Pedido formatado enviado ao WhatsApp da loja
- Produtos lidos de uma planilha do Google publicada como CSV, com cópia local se a planilha falhar
- Política de segurança (CSP) que bloqueia scripts de terceiros

## Estrutura

```
.
├── index.html            # site institucional
├── loja.html             # loja virtual
├── 404.html
├── assets/
│   ├── css/styles.css    # visual do site (cores em :root)
│   ├── css/loja.css      # visual da loja
│   ├── js/main.js        # horário, WhatsApp, formulário, galeria, animações
│   ├── js/lathe.js       # torno animado (canvas)
│   ├── js/loja.js        # loja: filtros, carrinho, etapas (configuração no topo)
│   ├── js/pix.js         # monta o BR Code do Pix com valor
│   ├── js/qr.js          # gerador de QR Code
│   ├── data/produtos.js  # catálogo de exemplo / cópia local
│   └── img/
├── modelos/planilha-produtos-modelo.xlsx  # modelo da planilha de produtos
└── .github/workflows/    # valida o HTML a cada push
```

## Como adaptar para outra empresa

1. **Contatos do site:** `data-whatsapp` e `data-email` na tag `<body>` de `index.html`. Horário: objeto `HORARIO` em `assets/js/main.js`.
2. **Loja:** objeto `LOJA` no topo de `assets/js/loja.js`:

| Campo | O que colocar |
|---|---|
| `whatsapp` | WhatsApp que recebe os pedidos (55 + DDD + número) |
| `cnpj` | CNPJ do rodapé |
| `pix.chave` | Chave Pix da empresa |
| `pix.recebedor` / `pix.cidade` | Nome (até 25 letras) e cidade (até 15) como no banco |
| `pix.exemplo` | `false` para tirar o aviso de demonstração |
| `planilhaCsv` | Link CSV da planilha (opcional) |

3. **Produtos pela planilha:** crie uma planilha com as colunas `codigo, nome, categoria, marca, preco, estoque, medidas, desenho, feito_aqui, descricao` (o modelo está em `modelos/`), publique em Arquivo › Compartilhar › Publicar na Web › CSV e cole o link em `planilhaCsv`.
4. **Formulário:** no primeiro envio, a FormSubmit manda um e-mail de ativação para o endereço configurado.

## Segurança

- O site não recebe nem guarda pagamentos: o Pix vai da conta do cliente direto para a conta da empresa.
- A loja só deve separar um pedido depois de ver o Pix na conta. Comprovante por imagem não confirma pagamento.
- O site não guarda dados de clientes. Nome, telefone e endereço vão só na mensagem do WhatsApp.
- Contas de hospedagem, e-mail e planilha com verificação em duas etapas: quem invade uma delas poderia trocar a chave Pix.

## Hospedagem

Como não há nada rodando no servidor, funciona em qualquer hospedagem de arquivos estáticos, inclusive gratuitas como Cloudflare Pages.

## Rodar localmente

Abra o `index.html` no navegador, ou, com Node instalado:

```bash
npm run dev     # servidor local
npm run check   # valida o HTML
```
