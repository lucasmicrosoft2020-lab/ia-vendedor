# AgentIA — Pacote pronto para vender motos (Financiamento + Consórcio) — Honda

Este pacote contém tudo que você pediu: um agente IA pronto para vendas de motos (financiamento e consórcio) com a persona do vendedor, widget para website, backend completo (Node.js/Express) com RAG básico, integração opcional com WhatsApp (Twilio/Meta), instruções de LGPD e deploy.

> **Importante:** este é um projeto pronto para você testar e adaptar. Substitua chaves e URLs por suas credenciais antes de rodar.

Conteúdo:
- frontend/agent-widget.html
- backend/server.js
- backend/package.json
- .env.example
- docs/lgpd.txt
- docs/schema.sql
- prompts/system_prompt.txt
- prompts/openings.txt

Como usar:
1. Na pasta `backend`: `npm install`
2. Crie `.env` a partir de `.env.example` com suas chaves
3. `node server.js` ou containerize com Docker
4. Cole `frontend/agent-widget.html` no seu site

