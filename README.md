# Pro-Trader

Ferramentas pessoais de análise financeira: ações B3, FIIs, Tesouro Direto, cripto e TradingView.

## Scripts Pine (TradingView)

| Arquivo | Mercado | Indicadores |
|---|---|---|
| `Pro-Trader Brazilian Elite.pine` | Ações B3 | Triple EMA 9/21/50 · RSI · MACD · ADX · Stochastic · BB · Squeeze · S/R |
| `Pro-Trader Crypto Elite.pine` | Cripto (BTC-focused) | EMA 20/50/200 · RSI · MACD · ADX · GRM · Pi Cycle · BMSB · VWAP |

Ambos com score de confluência 0-5, tabela de status e alertas completos.

## Comandos de Análise

```bash
bash run.sh scripts/fetch_stock.py WEGE3.SA   # OHLCV + técnicos + fundamentals
bash run.sh scripts/fetch_macro.py            # Selic, CDI, IPCA, BRL/USD (BCB)
bash run.sh scripts/fetch_news.py WEGE3.SA    # Google News PT-BR
bash run.sh scripts/screen_tickers.py         # Screening B3
```

## Slash Commands (Claude Code)

| Comando | Descrição |
|---|---|
| `/pro-trader` | Analista financeiro sênior — análise livre |
| `/b3:analyze TICKER.SA` | Análise completa (3 agentes) |
| `/b3:swarm TICKER.SA` | Ultra-análise (12 agentes em 3 ondas) |
| `/b3:screen` | Screening ~60 tickers B3 |
| `/b3:portfolio WEGE3,ITUB3 10000` | Montar carteira |
| `/b3:macro` | Snapshot macro BR |

## Setup

```bash
bash setup.sh   # cria .venv e instala dependências (primeira vez)
```

## MCP

**mcp-brasil:** Dados públicos brasileiros — Selic/BCB, IPCA, câmbio, Focus
