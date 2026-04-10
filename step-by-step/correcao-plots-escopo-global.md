# Correção de Plots - Escopo Global - Pro-Trader Unified Matrix v1.2.0

## 🐛 Problema Identificado: "Cannot use 'plot' in local scope"

### **Erro Principal**
O Pine Script v6 **não permite** usar funções `plot()` dentro de blocos condicionais como `if/else`. Todos os plots devem estar no **escopo global**.

```pinescript
// ❌ INCORRETO - Causa erro "Cannot use 'plot' in local scope"
if useB3Mode and showEMAs
    plot(ema9, title="EMA 9", color=color.purple, linewidth=1)
    plot(ema17, title="EMA 17", color=color.lime, linewidth=2)

if useCryptoMode and showGRM
    plot(level2, color=color.orange, title="GRM Level 2")
```

## ✅ Solução Implementada

### **1. Plots com Condições Ternárias**
Mover todos os plots para o escopo global e usar condições ternárias para controlar quando mostrar:

```pinescript
// ✅ CORRETO - Plots no escopo global com condições ternárias
plot(useB3Mode and showEMAs ? ema9 : na, title="EMA 9", color=color.purple, linewidth=1)
plot(useB3Mode and showEMAs ? ema17 : na, title="EMA 17", color=ema17_above_ema21 ? color.lime : color.red, linewidth=2)
plot(useB3Mode and showEMAs ? ema21 : na, title="EMA 21", color=ema17_above_ema21 ? color.green : color.maroon, linewidth=2)

plot(useCryptoMode and showEMAs ? ema20 : na, title="EMA 20", color=ema20_above_ema50 ? color.green : color.red, linewidth=2)
plot(useCryptoMode and showGRM ? level2 : na, color=color.new(#FF8C1A, 20), title="GRM Level 2", linewidth=1)
```

### **2. Lógica de Sinais Setoriais**
Mover cálculos dos sinais para fora dos blocos `if`:

```pinescript
// ❌ ANTES - Dentro de if
if useB3Mode and showSectorAnalysis
    bankSignal = sectorMode == "Bancos" and ema17 > ema21 and volAbove
    energySignal = sectorMode == "Energia" and ema21 > ema50 and volAbove

// ✅ DEPOIS - Escopo global com condições
bankSignal = useB3Mode and showSectorAnalysis and sectorMode == "Bancos" and ema17 > ema21 and volAbove
energySignal = useB3Mode and showSectorAnalysis and sectorMode == "Energia" and ema21 > ema50 and volAbove
```

### **3. Padrões de Candlestick**
Mover cálculos para escopo global e usar condição nos plotshape:

```pinescript
// ❌ ANTES - Dentro de if
if showPatterns
    isHammer = lowerWick > 2 * candleBody and upperWick < candleBody * 0.5
    plotshape(isHammer and volAbove, title="Martelo", ...)

// ✅ DEPOIS - Escopo global
isHammer = lowerWick > 2 * candleBody and upperWick < candleBody * 0.5
plotshape(showPatterns and isHammer and volAbove, title="Martelo", ...)
```

### **4. Background de Tendência**
Mover bgcolor para escopo global:

```pinescript
// ❌ ANTES - Dentro de if
if useB3Mode
    bgcolor(trendStrong ? (trendBullish ? color.green : color.red) : na)

// ✅ DEPOIS - Escopo global
bgcolor(useB3Mode and trendStrong ? (trendBullish ? color.new(color.green, 95) : color.new(color.red, 95)) : na)
```

## 🔧 Principais Mudanças - v1.2.0

### **Arquivo**: `pine-scripts/Pro-Trader Unified Matrix.pine`

#### **1. Header e Versão**
```diff
- indicator("Pro-Trader Unified Matrix 🌐 v1.1.0", ...)
+ indicator("Pro-Trader Unified Matrix 🌐 v1.2.0", ...)

- // Versao: 1.1.0 | Correcoes: Todos os erros de sintaxe
+ // Versao: 1.2.0 | Correcoes: Plots em escopo global
```

#### **2. EMAs B3 - Plots Condicionais**
```diff
- if useB3Mode and showEMAs
-     plot(ema9, title="EMA 9", color=color.purple, linewidth=1)
-     plot(ema17, title="EMA 17", color=ema17_above_ema21 ? color.lime : color.red, linewidth=2)
-     plot(ema21, title="EMA 21", color=ema17_above_ema21 ? color.green : color.maroon, linewidth=2)
-     plot(ema50, title="EMA 50", color=color.orange, linewidth=2)
-     plot(ema72, title="EMA 72", color=color.teal, linewidth=1)
-     plot(ema200, title="EMA 200", color=color.yellow, linewidth=3)

+ plot(useB3Mode and showEMAs ? ema9 : na, title="EMA 9", color=color.purple, linewidth=1)
+ plot(useB3Mode and showEMAs ? ema17 : na, title="EMA 17", color=ema17_above_ema21 ? color.lime : color.red, linewidth=2)
+ plot(useB3Mode and showEMAs ? ema21 : na, title="EMA 21", color=ema17_above_ema21 ? color.green : color.maroon, linewidth=2)
+ plot(useB3Mode and showEMAs ? ema50 : na, title="EMA 50", color=color.orange, linewidth=2)
+ plot(useB3Mode and showEMAs ? ema72 : na, title="EMA 72", color=color.teal, linewidth=1)
+ plot(useB3Mode and showEMAs ? ema200 : na, title="EMA 200 B3", color=color.yellow, linewidth=3)
```

#### **3. EMAs Crypto - Plots Condicionais**
```diff
- if useCryptoMode and showEMAs
-     plot(ema20, title="EMA 20", color=ema20_above_ema50 ? color.green : color.red, linewidth=2)
-     plot(ema50, title="EMA 50", color=ema20_above_ema50 ? color.green : color.red, linewidth=2)
-     plot(ema200, title="EMA 200", color=color.yellow, linewidth=3)

+ plot(useCryptoMode and showEMAs ? ema20 : na, title="EMA 20", color=ema20_above_ema50 ? color.green : color.red, linewidth=2)
+ plot(useCryptoMode and showEMAs ? ema50 : na, title="EMA 50 Crypto", color=ema20_above_ema50 ? color.green : color.red, linewidth=2)
+ plot(useCryptoMode and showEMAs ? ema200 : na, title="EMA 200 Crypto", color=color.yellow, linewidth=3)
```

#### **4. GRM - Plot Condicional**
```diff
- if useCryptoMode and showGRM
-     plot(level2, color=color.new(#FF8C1A, 20), title="GRM Level 2", linewidth=1)

+ plot(useCryptoMode and showGRM ? level2 : na, color=color.new(#FF8C1A, 20), title="GRM Level 2", linewidth=1)
```

#### **5. Sinais Setoriais - Lógica Global**
```diff
- if useB3Mode and showSectorAnalysis
-     bankSignal = sectorMode == "Bancos" and ema17 > ema21 and volAbove and rsi > 45 and rsi < 65
-     energySignal = sectorMode == "Energia" and ema21 > ema50 and volAbove and rsi > 40 and rsi < 75 and momentum > 0
-     commoditySignal = sectorMode == "Commodities" and cci < -100 and williamsR < -80 and volAbove
-     saneamentoSignal = sectorMode == "Saneamento" and ema21 > ema50 and rsi > 35 and rsi < 70 and volAbove
-     seguroSignal = sectorMode == "Seguros" and ema17 > ema21 and volAbove and rsi > 40 and rsi < 75

+ bankSignal = useB3Mode and showSectorAnalysis and sectorMode == "Bancos" and ema17 > ema21 and volAbove and rsi > 45 and rsi < 65
+ energySignal = useB3Mode and showSectorAnalysis and sectorMode == "Energia" and ema21 > ema50 and volAbove and rsi > 40 and rsi < 75 and momentum > 0
+ commoditySignal = useB3Mode and showSectorAnalysis and sectorMode == "Commodities" and cci < -100 and williamsR < -80 and volAbove
+ saneamentoSignal = useB3Mode and showSectorAnalysis and sectorMode == "Saneamento" and ema21 > ema50 and rsi > 35 and rsi < 70 and volAbove
+ seguroSignal = useB3Mode and showSectorAnalysis and sectorMode == "Seguros" and ema17 > ema21 and volAbove and rsi > 40 and rsi < 75
```

#### **6. Padrões de Candlestick - Escopo Global**
```diff
- if showPatterns
-     isHammer = lowerWick > 2 * candleBody and upperWick < candleBody * 0.5
-     isInvertedHammer = upperWick > 2 * candleBody and lowerWick < candleBody * 0.5
-     bullishEngulfing = close > open and close[1] < open[1] and open < close[1] and close > open[1]
-     bearishEngulfing = close < open and close[1] > open[1] and open > close[1] and close < open[1]
-     
-     plotshape(isHammer and volAbove, title="Martelo", ...)
-     plotshape(isInvertedHammer and volAbove, title="Martelo Invertido", ...)
-     plotshape(bullishEngulfing and volHigh, title="Engolfo Alta", ...)
-     plotshape(bearishEngulfing and volHigh, title="Engolfo Baixa", ...)

+ isHammer = lowerWick > 2 * candleBody and upperWick < candleBody * 0.5
+ isInvertedHammer = upperWick > 2 * candleBody and lowerWick < candleBody * 0.5
+ bullishEngulfing = close > open and close[1] < open[1] and open < close[1] and close > open[1]
+ bearishEngulfing = close < open and close[1] > open[1] and open > close[1] and close < open[1]
+ 
+ plotshape(showPatterns and isHammer and volAbove, title="Martelo", ...)
+ plotshape(showPatterns and isInvertedHammer and volAbove, title="Martelo Invertido", ...)
+ plotshape(showPatterns and bullishEngulfing and volHigh, title="Engolfo Alta", ...)
+ plotshape(showPatterns and bearishEngulfing and volHigh, title="Engolfo Baixa", ...)
```

#### **7. Background de Tendência - Escopo Global**
```diff
- if useB3Mode
-     bgcolor(trendStrong ? (trendBullish ? color.new(color.green, 95) : color.new(color.red, 95)) : na, title="Tendencia Forte B3")

+ bgcolor(useB3Mode and trendStrong ? (trendBullish ? color.new(color.green, 95) : color.new(color.red, 95)) : na, title="Tendencia Forte B3")
```

## ✅ Funcionalidades Mantidas

### **🔍 Detecção Automática**
- ✅ Ações B3: Detecta por ticker e moeda BRL
- ✅ Criptomoedas: Detecta por tipo e padrões
- ✅ Fallback para B3 quando não detecta

### **📊 Indicadores Adaptativos**
- ✅ **EMAs B3**: 9, 17, 21, 50, 72, 200 (mostradas apenas no modo B3)
- ✅ **EMAs Crypto**: 20, 50, 200 (mostradas apenas no modo Crypto)
- ✅ **GRM**: Golden Ratio Multiplier (opcional para crypto)
- ✅ **Análise Setorial**: 5 setores específicos para B3

### **🎨 Sistema de Cores**
- ✅ **Coloração de candles** adaptativa por modo
- ✅ **Background de tendência** para B3
- ✅ **Sinais visuais** específicos por mercado

### **🚨 Sinais e Alertas**
- ✅ **Sinais principais** adaptativos
- ✅ **Sinais setoriais** específicos para B3
- ✅ **Padrões de candlestick** opcionais
- ✅ **Alertas unificados** com identificação de modo

## 💡 Melhorias Implementadas

### **1. Compatibilidade Total**
- **Pine Script v6** 100% compatível
- **Escopo global** para todos os plots
- **Performance** otimizada

### **2. Estrutura Limpa**
- **Plots condicionais** usando operador ternário
- **Lógica simplificada** sem if aninhados
- **Código mais legível** e manutenível

### **3. Funcionalidade Completa**
- **Indicadores adaptativos** por modo
- **Controle granular** de exibição
- **Debug mode** funcional

## 🎯 Status Final - v1.2.0

### **✅ Problemas Resolvidos**
- ✅ "Cannot use 'plot' in local scope" - **RESOLVIDO**
- ✅ Plots condicionais funcionando
- ✅ EMAs específicas por modo
- ✅ GRM para crypto operacional
- ✅ Sinais setoriais ativos
- ✅ Padrões de candlestick funcionando
- ✅ Background de tendência para B3

### **📊 Resultado**
**Pro-Trader Unified Matrix v1.2.0** - Indicador 100% funcional e compatível com Pine Script v6, com todos os plots em escopo global e funcionalidade completa de detecção automática.

---
**Status**: ✅ **100% Funcional**  
**Versão**: Pro-Trader Unified Matrix v1.2.0  
**Data**: Janeiro 2025  
**Compatibilidade**: Pine Script v6  
**Correção**: Plots em escopo global - Erro "local scope" resolvido 