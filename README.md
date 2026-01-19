# Bot de emprestimo/renegociacao (MVP)

Este MVP tem duas formas de uso:
- Terminal: fluxo simples no console.
- Web: interface com chat no navegador.

## Como executar (web)

1) Instale o Node.js (>= 16).
2) Instale dependencias:

```bash
npm install
```

3) Rode:

```bash
npm start
```

Acesse `http://localhost:3000`.

## Como executar (terminal)

```bash
node bot.js
```

## Armazenamento

As conversas ficam em `data/conversations.json`.

## Proximos passos

- Integrar com OpenRouter (LLM) para respostas mais flexiveis.
- Conectar um provedor de WhatsApp quando for definido.
- Migrar o armazenamento para banco se precisar.
