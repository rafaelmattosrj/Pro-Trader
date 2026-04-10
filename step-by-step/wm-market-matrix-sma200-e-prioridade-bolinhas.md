# Documentação WM Market Matrix – SMA200 Ajustada e Prioridade das Bolinhas

## Função do Indicador
O script WM Market Matrix é um indicador avançado para TradingView, focado em análise de tendência, força e sinais de atenção para ativos financeiros. Ele combina múltiplas médias móveis, bandas de Bollinger, padrões de candle, GRM e lógica de coloração para facilitar a tomada de decisão.

---

## Regras e Lógicas do Indicador

### 1. Coloração dos Candles
- **Azul:** Suporte/resistência (abaixo da EMA200 e na banda inferior da BB, ou acima da EMA50 e na banda superior da BB)
- **Verde:** Cruzamento bullish (EMA20 cruzando EMA50 para cima)
- **Vermelho:** Cruzamento bearish (EMA20 cruzando EMA50 para baixo)
- **Amarelo:** Acima do GRM Level 2 ou abaixo da EMA200
- **Branco:** Nenhuma das condições acima

### 2. Sinais de Compra/Venda
- **Compra:** EMA20 cruzou EMA50 para cima, sem cruzamento recente.
- **Venda:** EMA20 cruzou EMA50 para baixo, sem cruzamento recente.

### 3. Watch Signals (Possível Compra/Venda)
- Aparecem quando o preço está em condições de possível compra/venda, com variações de exclamação conforme a proximidade das EMAs.

### 4. Sinais de Atenção (Bolinhas)
- **GRM1 (vermelho):** Preço acima do GRM Level 1
- **GRM7 (verde):** Preço abaixo do GRM Level 7
- **GRM6+EMA200 (laranja):** Preço abaixo do GRM6 e da EMA200
- **GRM2 (amarelo):** Preço acima do GRM Level 2, mas não do Level 1
- **GRM6 (amarelo):** Preço abaixo do GRM Level 6, mas não do Level 7
- **EMA200 (amarelo):** Preço abaixo da EMA200, mas não dos níveis GRM6/7

#### Prioridade de Exibição das Bolinhas
1. **Primeira Prioridade:** Vermelho (GRM1) e Verde (GRM7)
2. **Segunda Prioridade:** Laranja (GRM6+EMA200)
3. **Terceira Prioridade:** Amarelo (GRM2, GRM6, EMA200)

Se houver mais de uma condição no mesmo candle, mostrar apenas o texto da cor de maior prioridade.

### 5. Médias Móveis
- **EMAs:** 20, 50, 100, 120, 200 (com cores dinâmicas)
- **SMA200:** Média móvel simples de 200 períodos
- **SMA200 Ajustada:** SMA200 multiplicada por um fator configurável (default 70%, ajustável pelo usuário)

### 6. Outros Indicadores
- **Bandas de Bollinger:** Parâmetros customizáveis
- **VWAP:** Opcional
- **GRM e Pi Cycle:** Níveis de atenção e ciclos de preço
- **Padrões de Candle:** Martelo, Engolfo, Doji, etc., com filtro de volume

---

## Utilidade de Cada Arquivo
- **WM Market Matrix.pine:** Script principal do indicador, onde toda a lógica e visualização são implementadas.
- **Este arquivo (step-by-step/wm-market-matrix-sma200-e-prioridade-bolinhas.md):** Documentação detalhada das regras, funções e melhorias, servindo como referência para manutenção e evolução do código.

---

## Melhorias Implementadas nesta Versão
1. **Adição da SMA200 e SMA200 Ajustada:**
   - Inputs para ativar/desativar e ajustar o fator multiplicador (default 70%).
   - Plots visuais distintos para cada linha.
2. **Lógica de Prioridade das Bolinhas:**
   - Exibição única por candle, respeitando a ordem: vermelho/verde > laranja > amarelo.
   - Evita sobreposição de textos e facilita a leitura visual dos sinais mais importantes.

---

## Sugestões de Próximos Passos
- Permitir customização de cores das linhas SMA/EMA.
- Adicionar alertas automáticos para as condições de prioridade das bolinhas.
- Modularizar funções auxiliares para facilitar manutenção e escalabilidade.
- Documentar exemplos de uso e melhores práticas para configuração dos parâmetros.

---

*Atualizado em 2025 por IA – Engenharia de Software Sênior* 