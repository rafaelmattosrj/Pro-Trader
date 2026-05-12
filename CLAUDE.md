# Pro-Trader — Claude Code

Projeto de análise financeira pessoal. Cobertura: ações B3, FIIs, Tesouro Direto, cripto, TradingView.

## Setup

```bash
bash setup.sh        # cria .venv e instala dependências Python (só na primeira vez)
```

## Executar scripts de dados

```bash
bash run.sh scripts/fetch_stock.py WEGE3.SA          # OHLCV + técnicos + fundamentals
bash run.sh scripts/fetch_macro.py                   # Selic, CDI, IPCA, BRL/USD (BCB)
bash run.sh scripts/fetch_news.py WEGE3.SA 2026-03-24 14  # Google News PT-BR
bash run.sh scripts/screen_tickers.py                # screening full universe B3
```

## Comandos disponíveis

| Comando | Descrição |
|---|---|
| `/pro-trader` | Analista financeiro sênior — análise livre de qualquer ativo |
| `/b3:analyze TICKER.SA` | Análise completa ação (3 agentes) |
| `/b3:swarm TICKER.SA` | Ultra-análise com 12 agentes em 3 ondas |
| `/b3:screen` | Screening ~60 tickers B3 |
| `/b3:portfolio WEGE3,ITUB3 10000` | Montar carteira |
| `/b3:macro` | Snapshot macro BR |
| `/b3:profile quality\|balanced\|budget` | Trocar perfil de modelos |

## MCP integrado

- **mcp-brasil:** Dados públicos brasileiros — Selic/BCB, IPCA, câmbio, fiscal, Focus

## Estrutura

```
.claude/
  commands/b3/     ← comandos B3 (b3analysis)
  commands/        ← /pro-trader skill
  agents/          ← 12 agentes especializados
  hooks/           ← validação de args + detecção de erros
  skills/          ← conhecimento de domínio B3
scripts/           ← fetch_stock.py, fetch_macro.py, fetch_news.py, screen_tickers.py
dataflows/         ← módulos Python: yfinance, BCB, Google News, stockstats
pine-scripts/      ← scripts Pine Script para TradingView
analysis/          ← análises salvas
```

## Agentes disponíveis (b3analysis)

**Tier 1 — Dados (paralelo):** stock-analyst, macro-analyst, news-analyst

**Tier 2 — Análise especializada (paralelo):** business-analyst, financial-analyst, credit-analyst, valuation-analyst, technical-analyst, macro-correlation-analyst, governance-analyst

**Tier 3 — Devil's advocate:** bear-analyst, news-sentiment-analyst, screen-analyst
