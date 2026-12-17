# Metas gerais · ZR3

Painel das Metas Gerais da ZR3 (painel de metas, bonificação por resultados e "Como funciona"), na identidade visual do Cheki.

Página: https://projetoszr3.github.io/zr3-dashboard-metas/

## Como funciona

- `index.html` — a mesma página do painel no Claude, em modo somente leitura (sem a página Configurações).
- `data.json` — cópia dos dados públicos: metas, atividades, regras e níveis da bonificação. **Não contém valores em R$.**

O cadastro continua no painel do Claude (Configurações). Para atualizar esta página:

1. No painel do Claude, abra **Configurações → Regras → Página no GitHub → Baixar data.json**.
2. Aqui no repositório: **Add file → Upload files**, envie o `data.json` (substitui o atual) e clique em **Commit changes**.
3. O GitHub Pages atualiza em 1 a 2 minutos. A data dos dados aparece ao lado do seletor de ano ("Dados de dd/mm/aaaa hh:mm").

> Repositório e página públicos: qualquer pessoa com o link vê as metas, pontos e níveis da bonificação. Não divulgue o link fora da empresa.
