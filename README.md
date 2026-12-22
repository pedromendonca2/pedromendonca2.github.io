# Pedro Henrique Mendonça

Site de **Pedro Henrique Mendonça**, desenvolvedor em Vila Velha, ES: serviços, trabalhos e pedido de orçamento.

### [Acessar o site →](https://pedromendonca2.github.io/)

## Como é feito

HTML, CSS e JavaScript, sem dependências nem etapa de build. As fontes (Gabarito e Figtree) vêm do Google Fonts.

- Português, inglês, espanhol e francês. O português fica no próprio `index.html`; as traduções ficam em `script.js`, ligadas pela chave do atributo `data-i18n`.
- O formulário monta o pedido e abre o WhatsApp com a mensagem pronta. Nada é enviado a servidor nem guardado.
- Funciona por teclado e com leitor de tela, e respeita `prefers-reduced-motion`.

Ao mudar um texto em português, atualize a mesma chave em `en`, `es` e `fr`.

## Estrutura

```text
.
├── assets/       # telas dos projetos, favicon e imagem de compartilhamento (og.png)
├── index.html
├── styles.css
└── script.js
```

## Executar localmente

```bash
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000`.
