# Sinais de Atenção - WM Market Matrix

## Resumo dos Sinais de Atenção Implementados

O WM Market Matrix possui diversos sinais de atenção que ajudam a identificar momentos importantes no mercado. Estes sinais são categorizados por prioridade e tipo de alerta.

## 1. Sinais de Atenção Principais (Com Prioridade)

### 1.1 Atenção GRM Level 1 (Prioridade Máxima - Vermelho)
- **Condição**: `high > level1`
- **Localização**: Acima da barra
- **Cor**: Vermelho
- **Texto**: "GRM1"
- **Significado**: Quando o preço toca ou ultrapassa o GRM Level 1 (350 SMA × 1.618 × √1.618), indica resistência máxima e área crítica

### 1.2 Atenção GRM Level 2 (Amarelo)
- **Condição**: `high > level2 and high <= level1`
- **Localização**: Acima da barra
- **Cor**: Amarelo
- **Texto**: "GRM2"
- **Significado**: Quando o preço toca ou ultrapassa o GRM Level 2 (350 SMA × 1.618), indica possível resistência ou área de interesse

### 1.3 Atenção GRM Level 7 (Prioridade Máxima - Verde)
- **Condição**: `close < level7`
- **Localização**: Abaixo da barra
- **Cor**: Verde
- **Texto**: "GRM7"
- **Significado**: Quando o preço está abaixo do GRM Level 7 (350 SMA ÷ (1.618 × √1.618)), indica suporte máximo e área crítica

### 1.4 Atenção GRM Level 6 (Amarelo)
- **Condição**: `close < level6 and close >= level7`
- **Localização**: Abaixo da barra
- **Cor**: Amarelo
- **Texto**: "GRM6"
- **Significado**: Quando o preço está abaixo do GRM Level 6 (350 SMA ÷ 1.618), indica possível suporte ou área de interesse

### 1.5 Atenção EMA 200 (Amarelo)
- **Condição**: `btc_below_ema200 and close >= level6`
- **Localização**: Abaixo da barra
- **Cor**: Amarelo
- **Texto**: "EMA200"
- **Significado**: Quando o preço está abaixo da EMA 200, indica tendência de baixa de longo prazo

### 1.6 Atenção Combinada GRM6 + EMA200 (Laranja)
- **Condição**: `close < level6 and btc_below_ema200`
- **Localização**: Abaixo da barra
- **Cor**: Laranja (color.orange)
- **Texto**: "GRM6+EMA200"
- **Significado**: Quando o preço está simultaneamente abaixo do GRM Level 6 e da EMA 200, indica área de suporte crítico

## 2. Sinais de Possível Compra/Venda (Azuis)

### 2.1 Possível Compra (Banda Inferior)
- **Condição**: `btc_below_ema200 and btc_at_bb_lower and close > close[1]`
- **Localização**: Abaixo da barra
- **Cor**: Azul
- **Texto**: "WATCH BUY"
- **Significado**: Preço abaixo da EMA 200, tocando a banda inferior de Bollinger e fechamento superior ao anterior

### 2.2 Possível Venda (Banda Superior)
- **Condição**: `ema20_above_ema50 and btc_at_bb_upper and close < close[1]`
- **Localização**: Acima da barra
- **Cor**: Azul
- **Texto**: "WATCH SELL"
- **Significado**: EMA 20 acima da EMA 50, preço tocando a banda superior de Bollinger e fechamento inferior ao anterior

## 3. Sinais de Compra/Venda Diretos

### 3.1 Sinal de Compra
- **Condição**: `ema20_cross_up` (EMA 20 cruza para cima da EMA 50)
- **Localização**: Abaixo da barra
- **Cor**: Verde
- **Texto**: "BUY"
- **Significado**: Cruzamento bullish das EMAs 20 e 50

### 3.2 Sinal de Venda
- **Condição**: `ema20_cross_down` (EMA 20 cruza para baixo da EMA 50)
- **Localização**: Acima da barra
- **Cor**: Vermelho
- **Texto**: "SELL"
- **Significado**: Cruzamento bearish das EMAs 20 e 50

## 4. Padrões de Reversão (Com Volume)

### 4.1 Padrões Bullish
- **Martelo**: `isHammer and volAbove and showPatterns`
- **Engolfo de Alta**: `bullishEngulfing and volAbove and showPatterns`
- **Piercing Line**: `isPiercingLine and volAbove and showPatterns`

### 4.2 Padrões Bearish
- **Martelo Invertido**: `isInvertedHammer and volAbove and showPatterns`
- **Engolfo de Baixa**: `bearishEngulfing and volAbove and showPatterns`
- **Estrela Cadente**: `isShootingStar and volAbove and showPatterns`
- **Dark Cloud Cover**: `isDarkCloud and volAbove and showPatterns`

### 4.3 Padrões Neutros
- **Doji**: `isDoji and volAbove and showPatterns`
- **Marubozu**: `marubozu` (candle grande com volume acima da média)

## 5. Coloração de Candles por Prioridade

### 5.1 Prioridade 1 - Azul (Suporte/Resistência)
- **Condição**: `(btc_below_ema200 and btc_at_bb_lower) or (ema20_above_ema50 and btc_at_bb_upper)`
- **Significado**: Áreas de suporte ou resistência importantes

### 5.2 Prioridade 2 - Verde (Bullish)
- **Condição**: `ema20_cross_up`
- **Significado**: Cruzamento bullish das EMAs

### 5.3 Prioridade 3 - Vermelho (Bearish)
- **Condição**: `ema20_cross_down`
- **Significado**: Cruzamento bearish das EMAs

### 5.4 Prioridade 4 - Amarelo (Atenção)
- **Condição**: `btc_above_grm_level2 or btc_below_ema200`
- **Significado**: Preço acima do GRM Level 2 ou abaixo da EMA 200

## 6. Tabela de Resumo de Indicadores

A tabela mostra o status dos seguintes indicadores:
- **RSI**: Sobrevendido (<30), Sobrecomprado (>70), Neutro
- **Estocástico**: Sobrevendido (<20), Sobrecomprado (>80), Neutro
- **Williams %R**: Sobrevendido (<-80), Sobrecomprado (>-20), Neutro
- **CCI**: Sobrevendido (<-100), Sobrecomprado (>100), Neutro
- **Momentum**: Positivo ou Negativo

## 7. Níveis GRM (Golden Ratio Multiplier)

### 7.1 Níveis Principais
- **Level 1**: 350 SMA × 1.618 × √1.618 (Resistência máxima)
- **Level 2**: 350 SMA × 1.618 (Resistência importante)
- **Level 3**: 350 SMA × √1.618 (Resistência moderada)
- **Level 4**: 350 SMA (Base)
- **Level 5**: 350 SMA ÷ √1.618 (Suporte moderado)
- **Level 6**: 350 SMA ÷ 1.618 (Suporte importante)
- **Level 7**: 350 SMA ÷ (1.618 × √1.618) (Suporte máximo)

## 8. Como Usar os Sinais

### 8.1 Sinais de Alta Prioridade
1. **Sinais Vermelhos (GRM1)**: Máxima atenção - resistência crítica
2. **Sinais Verdes (GRM7)**: Máxima atenção - suporte crítico
3. **Sinais Laranja (GRM6+EMA200)**: Atenção especial - suporte crítico combinado
4. **Sinais Azuis**: Observar para possíveis entradas em suporte/resistência
5. **Sinais Verdes/Vermelhos**: Sinais diretos de compra/venda
6. **Sinais Amarelos**: Atenção para mudanças de tendência

### 8.2 Confirmação
- Usar múltiplos sinais para confirmar
- Observar volume nos padrões
- Considerar o contexto das EMAs e Bollinger Bands
- Verificar a tabela de indicadores para confirmação adicional

### 8.3 Gerenciamento de Risco
- Sempre usar stop loss
- Considerar o tamanho da posição baseado na força do sinal
- Observar divergências entre indicadores
- Não ignorar o contexto de mercado geral

## 9. Configurações Recomendadas

### 9.1 Para Day Trading
- Ativar todos os padrões de candle
- Mostrar EMAs 20/50/100/200
- Mostrar Bandas de Bollinger
- Mostrar VWAP

### 9.2 Para Swing Trading
- Mostrar GRM Levels
- Mostrar Bull Market Support Band
- Focar nos sinais de maior timeframe

### 9.3 Para Análise Geral
- Manter tabela de resumo ativa
- Observar coloração de candles
- Monitorar sinais de atenção amarelos 