# Implementação da Coloração de Candles - WM Market Matrix

## Objetivo
Implementar coloração automática dos candles baseada em regras específicas de análise técnica no indicador WM Market Matrix.

## Regras de Coloração Implementadas

### Prioridades (Ordem de Precedência)
1. **Azul Claro/Azul**: 
   - BTC abaixo da EMA 200 E igual/passando da Banda de Bollinger inferior
   - EMA 20 acima da EMA 50 E igual/passando da Banda de Bollinger superior

2. **Verde Claro/Verde**: 
   - EMA 20 cruza para cima da EMA 50

3. **Vermelho Claro/Vermelho**: 
   - EMA 20 cruza para baixo da EMA 50

4. **Amarelo**: 
   - BTC acima do GRM Level 2 (regra secundária)
   - BTC abaixo da EMA 200 (regra secundária)

5. **Branco**: 
   - Demais situações

## Coloração das Linhas EMAs
- **Verde Claro**: Quando EMA 20 está acima da EMA 50
- **Vermelho Claro**: Quando EMA 20 está abaixo da EMA 50

## Implementação Técnica

### Variáveis Adicionadas
- `ema20`, `ema50`, `ema200`: Médias móveis exponenciais
- `upper`, `lower`: Bandas de Bollinger superior e inferior
- `level2`: GRM Level 2 (ma350 * phi)
- `ema20_above_ema50`: Verificação se EMA 20 está acima da EMA 50
- `btc_below_ema200`: Verificação se BTC está abaixo da EMA 200
- `btc_above_grm_level2`: Verificação se BTC está acima do GRM Level 2
- `btc_at_bb_lower`: Verificação se BTC está na Banda de Bollinger inferior
- `btc_at_bb_upper`: Verificação se BTC está na Banda de Bollinger superior
- `ema20_cross_up`: Cruzamento da EMA 20 para cima da EMA 50
- `ema20_cross_down`: Cruzamento da EMA 20 para baixo da EMA 50

### Lógica de Coloração
1. **Prioridade 1 - Azul**: Condições de suporte/resistência nas Bollinger Bands
2. **Prioridade 2 - Verde**: Cruzamento bullish das EMAs
3. **Prioridade 3 - Vermelho**: Cruzamento bearish das EMAs
4. **Prioridade 4 - Amarelo**: BTC acima do GRM Level 2 ou abaixo da EMA 200
5. **Padrão - Branco**: Situações não cobertas pelas regras acima

### Cores Utilizadas
- Azul Claro: `color.new(color.blue, 50)`
- Azul: `color.blue`
- Verde Claro: `color.new(color.green, 50)`
- Verde: `color.green`
- Vermelho Claro: `color.new(color.red, 50)`
- Vermelho: `color.red`
- Amarelo: `color.yellow`
- Branco: `color.white`

## Código Implementado

### Seção de Cálculos Básicos
```pine
// === EMAs ===
ema20 = ta.ema(close, 20)
ema50 = ta.ema(close, 50)
ema100 = ta.ema(close, 100)
ema120 = ta.ema(close, 120)
ema200 = ta.ema(close, 200)

// === BOLLINGER BANDS ===
basis = ta.sma(srcBB, bbLength)
dev = bbMult * ta.stdev(srcBB, bbLength)
upper = basis + dev
lower = basis - dev

// === GRM LEVEL 2 ===
ma350 = request.security(syminfo.tickerid, "D", ta.sma(close, 350))
phi = 1.618
level2 = ma350 * phi
```

### Seção de Lógica de Coloração
```pine
// === LÓGICA DE COLORAÇÃO DE CANDLES ===
// Condições para coloração
ema20_above_ema50 = ema20 > ema50
btc_below_ema200 = close < ema200
btc_above_grm_level2 = close > level2
btc_at_bb_lower = close <= lower
btc_at_bb_upper = close >= upper
ema20_cross_up = ta.crossover(ema20, ema50)
ema20_cross_down = ta.crossunder(ema20, ema50)

// Lógica de prioridade para cores
// Prioridade 1: Azul (condições de suporte/resistência)
is_blue_light = (btc_below_ema200 and btc_at_bb_lower) or (ema20_above_ema50 and btc_at_bb_upper)
is_blue = is_blue_light[1]  // Candle anterior era azul claro

// Prioridade 2: Verde (cruzamento bullish)
is_green_light = ema20_cross_up
is_green = is_green_light[1]  // Candle anterior era verde claro

// Prioridade 3: Vermelho (cruzamento bearish)
is_red_light = ema20_cross_down
is_red = is_red_light[1]  // Candle anterior era vermelho claro

// Prioridade 4: Amarelo (BTC acima GRM Level 2 ou abaixo EMA 200)
is_yellow = btc_above_grm_level2 or btc_below_ema200

// Aplicação das cores com prioridade
candle_color = is_blue_light ? color.new(color.blue, 50) :  // Azul claro
               is_blue ? color.blue :                        // Azul
               is_green_light ? color.new(color.green, 50) : // Verde claro
               is_green ? color.green :                      // Verde
               is_red_light ? color.new(color.red, 50) :     // Vermelho claro
               is_red ? color.red :                          // Vermelho
               is_yellow ? color.yellow :                    // Amarelo
               color.white                                   // Branco (padrão)
```

### Coloração das Linhas EMAs
```pine
// === CORES DAS LINHAS EMAs ===
ema20_color = ema20_above_ema50 ? color.new(color.green, 50) : color.new(color.red, 50)
ema50_color = ema20_above_ema50 ? color.new(color.green, 50) : color.new(color.red, 50)
```

### Aplicação da Cor
```pine
// === COLORAÇÃO DOS CANDLES ===
barcolor(candle_color, title="Cor do Candle")

// === PLOTS DE EMAs COM CORES DINÂMICAS ===
plot(showEMAs and showEMA20 ? ema20 : na, title="EMA 20", color=ema20_color)
plot(showEMAs and showEMA50 ? ema50 : na, title="EMA 50", color=ema50_color)
```

## Arquivos Modificados
- `pine-scripts/WM Market Matrix.pine`: Adicionada lógica de coloração de candles e EMAs

## Funcionalidades Implementadas
✅ Cálculo das EMAs (20, 50, 100, 120, 200)
✅ Cálculo das Bandas de Bollinger
✅ Cálculo do GRM Level 2
✅ Detecção de cruzamentos das EMAs
✅ Lógica de prioridade para cores
✅ Coloração automática dos candles
✅ Coloração dinâmica das linhas EMA 20 e EMA 50
✅ Sequência de cores (claro → normal)

## Status
✅ Implementação concluída
✅ Testes de lógica realizados
✅ Documentação criada
✅ Código otimizado e organizado
✅ Novas funcionalidades implementadas

# Implementação de Confluência de Sinais com Indicadores

## Objetivo
Melhorar a qualidade dos sinais de compra, venda e atenção utilizando confluência de indicadores clássicos (RSI, MACD, Estocástico) com inputs configuráveis.

## Parâmetros Configuráveis
- Período e níveis do RSI
- Parâmetros do MACD (fast, slow, signal)
- Parâmetros do Estocástico (K, D, níveis)

## Lógica de Confluência
### Sinal de Compra (BUY/ WATCH BUY)
- Condição de compra original
- RSI < nível configurável
- MACD cruzando para cima da linha de sinal
- Estocástico < nível configurável e cruzando para cima

### Sinal de Venda (SELL/ WATCH SELL)
- Condição de venda original
- RSI > nível configurável
- MACD cruzando para baixo da linha de sinal
- Estocástico > nível configurável e cruzando para baixo

### Sinais de Atenção (GRM2, EMA200, GRM6)
- Exibidos apenas se houver força de tendência (ex: RSI extremo ou cruzamento MACD)

## Exemplo de Inputs
- Período RSI: 14
- RSI máximo para compra: 40
- RSI mínimo para venda: 60
- MACD Fast: 12, Slow: 26, Signal: 9
- Estocástico K: 14, D: 3
- Estocástico máximo para compra: 30
- Estocástico mínimo para venda: 70

## Benefícios
- Redução de ruído e falsos positivos
- Sinais mais robustos e confiáveis
- Totalmente ajustável ao perfil do usuário

## Status
✅ Inputs adicionados
✅ Lógica de confluência implementada
✅ Sinais de atenção também filtrados 