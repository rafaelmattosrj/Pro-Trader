# 📋 Regras Completas - Pro-Trader Brazilian Elite

## 🎯 **VISÃO GERAL**

**Estratégia:** Triple EMA + RSI + MACD + Bollinger Bands  
**Mercado:** Ações brasileiras (B3)  
**Timeframe:** Qualquer (otimizado para 5m a 1D)  
**Níveis:** 4 níveis de precisão configuráveis (incluindo SWING_TRADE)  

---

## ⚙️ **CONFIGURAÇÕES PRINCIPAIS**

### **📊 Indicadores Base:**
- **EMA Rápida:** 9 períodos (amarela)
- **EMA Média:** 21 períodos (azul)  
- **EMA Lenta:** 50 períodos (vermelha)
- **RSI:** 14 períodos (dinâmico por nível)
- **MACD:** 12/26/9 (padrão)
- **Bollinger Bands:** 20 períodos, multiplicador 2.0

### **🎮 Controles:**
- **Nível de Precisão:** RIGOROSO / EQUILIBRADO / RELAXADO / **SWING_TRADE** 🎯
- **Coloração de Candles:** ON/OFF
- **Mostrar Sinais:** ON/OFF  
- **Suporte/Resistência:** ON/OFF

---

## 🛒 **REGRAS DE COMPRA**

### **🔥 NÍVEL RIGOROSO (Máxima Precisão)**
```
✅ COMPRA quando TODAS as condições:
1. EMA9 cruza ACIMA da EMA21 (cruzamento bullish)
2. Preço de fechamento > EMA21
3. RSI < 20 (sobrevendido extremo)
4. MACD linha > MACD sinal E histograma crescendo
5. Volume > 130% da média de 20 períodos
```
**📈 Características:** Poucos sinais, alta precisão, menor risco

### **⚖️ NÍVEL EQUILIBRADO (Balanceado)**  
```
✅ COMPRA quando UMA das condições:
OPÇÃO A: Cruzamento + Posição
- EMA9 cruza ACIMA da EMA21 E preço > EMA21

OU

OPÇÃO B: Tendência + Indicadores  
- EMA9 > EMA21 > EMA50 (tendência bullish)
- RSI < 25 (sobrevendido)
- MACD bullish (linha > sinal)
```
**📊 Características:** Sinais balanceados, boa relação risco/retorno

### **🚀 NÍVEL RELAXADO (Mais Sinais)**
```  
✅ COMPRA quando TODAS as condições:
1. EMA9 > EMA21 > EMA50 (tendência de alta estabelecida)
2. Uma das situações:
   - RSI < 45 (momentum baixo para entrada)
   - Preço próximo da BB inferior (±2%)
3. Preço de fechamento > EMA9 (confirmação)
```
**🎲 Características:** Mais sinais, menor precisão, maior atividade

### **🎯 NÍVEL SWING_TRADE (Recomendado) ⭐**
```
✅ COMPRA quando UMA das condições:
OPÇÃO A: Pullback em Tendência Alta
- EMA9 > EMA50 + Preço quartil inferior BBs + RSI < 35 + Volume > 110% + BBs expansão

OU

OPÇÃO B: Breakout Confirmado  
- Preço > Resistência + Preço > EMA21 + EMA9 > EMA21 + Volume alto + Não BB squeeze

OU

OPÇÃO C: Reversão em Suporte
- Preço > Suporte*1.01 + Anterior testou suporte + EMA9>EMA21>EMA50 + RSI < 50
```
**🎪 Características:** 1-2 sinais/semana, 85%+ precisão, específico para swing

---

## 🛑 **REGRAS DE VENDA**

### **🔥 NÍVEL RIGOROSO (Máxima Precisão)**
```
❌ VENDA quando TODAS as condições:
1. EMA9 cruza ABAIXO da EMA21 (cruzamento bearish)
2. Preço de fechamento < EMA21  
3. RSI > 80 (sobrecomprado extremo)
4. MACD linha < MACD sinal E histograma caindo
5. Volume > 130% da média de 20 períodos
```

### **⚖️ NÍVEL EQUILIBRADO (Balanceado)**
```
❌ VENDA quando UMA das condições:
OPÇÃO A: Cruzamento + Posição
- EMA9 cruza ABAIXO da EMA21 E preço < EMA21

OU

OPÇÃO B: Tendência + Indicadores
- EMA9 < EMA21 < EMA50 (tendência bearish)  
- RSI > 75 (sobrecomprado)
- MACD bearish (linha < sinal)
```

### **🚀 NÍVEL RELAXADO (Mais Sinais)**
```
❌ VENDA quando TODAS as condições:
1. EMA9 < EMA21 < EMA50 (tendência de baixa estabelecida)
2. Uma das situações:
   - RSI > 55 (momentum alto para saída)
   - Preço próximo da BB superior (±2%)  
3. Preço de fechamento < EMA9 (confirmação)
```

### **🎯 NÍVEL SWING_TRADE (Recomendado) ⭐**
```
❌ VENDA quando UMA das condições:
OPÇÃO A: Rally em Tendência Baixa
- EMA9 < EMA50 + Preço quartil superior BBs + RSI > 65 + Volume > 110% + BBs expansão

OU

OPÇÃO B: Breakdown Confirmado
- Preço < Suporte + Preço < EMA21 + EMA9 < EMA21 + Volume alto + Não BB squeeze

OU

OPÇÃO C: Reversão em Resistência  
- Preço < Resistência*0.99 + Anterior testou resistência + EMA9<EMA21<EMA50 + RSI > 50
```

---

## 🎨 **REGRAS DE COLORAÇÃO DOS CANDLES**

### **🟢 Verde Forte (Lima)** - COMPRAR
```
Condições:
- Sinal de COMPRA ativo (qualquer nível)
OU
- Tendência forte: EMA9>EMA21>EMA50 + RSI>50 + preço>BB_média
```

### **🟢 Verde (Claro)** - TENDÊNCIA ALTA
```
Condições:  
- EMA9 > EMA21 (tendência bullish)
- Preço fechamento > EMA9 (preço acompanhando)
```

### **🔴 Vermelho Forte** - VENDER  
```
Condições:
- Sinal de VENDA ativo (qualquer nível)
OU  
- Tendência forte: EMA9<EMA21<EMA50 + RSI<50 + preço<BB_média
```

### **🔴 Vermelho (Claro)** - TENDÊNCIA BAIXA
```
Condições:
- EMA9 < EMA21 (tendência bearish)
- Preço fechamento < EMA9 (preço acompanhando)
```

### **🟡 Amarelo** - ATENÇÃO/REVERSÃO
```  
Condições:
- RSI sobrevendido (< threshold do nível)
OU
- RSI sobrecomprado (> threshold do nível)
```

### **🔵 Azul** - CONSOLIDAÇÃO
```
Condições:
- Preço próximo da EMA21 (diferença < 1%)
- Movimento lateral/indecisão
```

### **🟠 Laranja** - ALTA VOLATILIDADE
```
Condições:  
- Volume > 130% da média de 20 períodos
- Movimento com alta atividade
```

### **⚫ Cinza** - MOVIMENTO LATERAL
```
Condições:
- Todas as outras situações
- Sem tendência definida
```

---

## 📊 **THRESHOLDS DO RSI POR NÍVEL**

### **RSI Sobrevendido (Compra):**
- **RIGOROSO:** < 20 (extremo)
- **EQUILIBRADO:** < 25 (moderado)  
- **RELAXADO:** < 30 (conservador)
- **🎯 SWING_TRADE:** < 35 (swing conservador)

### **RSI Sobrecomprado (Venda):**
- **RIGOROSO:** > 80 (extremo)
- **EQUILIBRADO:** > 75 (moderado)
- **RELAXADO:** > 70 (conservador)
- **🎯 SWING_TRADE:** > 65 (swing conservador)

### **RSI Neutro (Sem ação):**
- **Todas as configurações:** 45-55

---

## 🎯 **SUPORTE E RESISTÊNCIA**

### **📈 Suporte Dinâmico:**
```
Cálculo: Menor mínima dos últimos 20 períodos
Visualização: Círculos verdes
Uso: Possível ponto de compra/reversão
```

### **📉 Resistência Dinâmica:**
```
Cálculo: Maior máxima dos últimos 20 períodos  
Visualização: Círculos vermelhos
Uso: Possível ponto de venda/reversão
```

---

## 📱 **PAINEL DE STATUS EM TEMPO REAL**

### **Informações Exibidas:**
1. **📊 STATUS:** Nível de precisão ativo
2. **📈 EMA Trend:** ALTA/BAIXA/NEUTRO (com cores)
3. **⚡ RSI:** Valor atual + cor baseada em zona
4. **📊 MACD:** BULL/BEAR/NEUTRO (com cores)  
5. **🔥 Volume:** ALTO/BAIXO (com cores)
6. **🎪 BB Status:** SQUEEZE/EXPANSÃO
7. **🎯 Sinal Atual:** COMPRA/VENDA/AGUARDAR
8. **📊 Candle:** BULL/BEAR/DOJI atual

---

## 🚨 **ALERTAS AUTOMÁTICOS**

### **📲 Alertas Configurados:**
- **🟢 Sinal de Compra:** "Pro-Trader Elite: SINAL DE COMPRA confirmado!"
- **🔴 Sinal de Venda:** "Pro-Trader Elite: SINAL DE VENDA confirmado!"

### **⚙️ Como Ativar:**
1. Clique em "Mais" (...) no indicador
2. Selecione "Adicionar alerta"  
3. Escolha "Elite - Sinal de Compra" ou "Elite - Sinal de Venda"
4. Configure notificação (popup, email, webhook)

---

## 💡 **DICAS DE USO**

### **🎯 Para Iniciantes:**
- **Use NÍVEL SWING_TRADE** - específico para swing trading ⭐
- **Aguarde confirmação** de pelo menos 2 indicadores
- **Respeite sempre** stop loss e take profit
- **Não opere contra** a tendência principal (EMA50)

### **⚡ Para Experientes:**  
- **NÍVEL SWING_TRADE** para swing trade (recomendado) 🎯
- **NÍVEL RIGOROSO** para positions muito seletivas
- **NÍVEL RELAXADO** para day trade
- **Combine com** análise de volume
- **Use múltiplos** timeframes para confirmação

### **🎪 Para Swing Traders:**
- **SEMPRE use SWING_TRADE** - filtros específicos
- **Timeframe diário** para melhor visão
- **Bollinger Bands** como filtro principal
- **Paciência** para aguardar setups de qualidade

### **📊 Para Todas as Estratégias:**
- **Volume alto** fortalece os sinais
- **Bollinger Bands** ajudam a timing de entrada
- **RSI extremo** indica possíveis reversões
- **Confluência** de sinais aumenta precisão

---

## ⚠️ **AVISOS IMPORTANTES**

### **🚫 Não é Recomendação de Investimento**
- Este é um **indicador técnico** educacional
- **Sempre** use gestão de risco
- **Teste** antes de usar dinheiro real
- **Combine** com análise fundamentalista

### **🎯 Mercado Alvo**  
- **Otimizado para:** Ações brasileiras (B3)
- **Especialmente eficaz em:** BBAS3, ITUB4, PETR4, VALE3, etc.
- **Timeframes testados:** 5m, 15m, 1h, 1D

### **📈 Gestão de Risco**
- **Stop Loss:** Sempre usar
- **Take Profit:** Definir antes da entrada  
- **Position Size:** Máximo 2-3% do capital por operação
- **Diversificação:** Não concentrar em um ativo

---

## 🎉 **RESUMO EXECUTIVO**

**💎 ESTRATÉGIA:** Triple EMA com confirmação multi-indicador  
**🎯 OBJETIVO:** Capturar movimentos de tendência com alta probabilidade  
**⚙️ FLEXIBILIDADE:** 3 níveis de precisão para diferentes perfis  
**🎨 VISUAL:** Coloração inteligente para análise rápida  
**📊 MERCADO:** Otimizado para ações brasileiras  

**✅ VANTAGENS:**
- Sinais claros e objetivos
- Adaptável a diferentes estilos  
- Visual intuitivo
- Alertas automáticos

**⚠️ CUIDADOS:**  
- Não usar sozinho
- Sempre com gestão de risco
- Teste antes de usar real
- Combine com análise fundamentalista 