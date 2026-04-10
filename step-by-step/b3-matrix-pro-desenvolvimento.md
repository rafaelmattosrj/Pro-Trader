# B3 Matrix Pro - Setores Estratégicos 🇧🇷

## 📋 Descrição do Projeto

O **B3 Matrix Pro - Setores Estratégicos** é um indicador Pine Script especializado para análise técnica de ações brasileiras, focado especificamente nos setores de **Bancos**, **Energia**, **Commodities**, **Saneamento** e **Seguros**. Baseado no WM Market Matrix, foi completamente adaptado para as características únicas do mercado brasileiro (B3).

## 🎯 Objetivo Estratégico

- **Otimização para B3:** Indicadores e parâmetros ajustados para o mercado brasileiro
- **Análise Setorial:** Configurações específicas para cada setor estratégico
- **Volume Brasileiro:** Multiplicadores adaptados à liquidez típica da B3
- **EMAs Otimizadas:** Períodos ajustados para timeframes brasileiros
- **Sinais Setoriais:** Alertas específicos para características de cada setor

## 🏗️ Arquitetura e Diferenças do WM Market Matrix

### ❌ **Removido (Específico para Cripto):**
- Golden Ratio Multiplier (GRM) e Pi Cycle 
- Bull Market Support Band semanal
- Alguns padrões de candlestick muito específicos
- Referências a BTC e terminologia cripto

### ✅ **Mantido e Adaptado:**
- EMAs (com períodos brasileiros: 9, 17, 21, 50, 72, 200)
- Bollinger Bands (com multiplicadores setoriais)
- Volume analysis (com thresholds brasileiros)
- Padrões de candlestick essenciais
- VWAP
- RSI

### 🆕 **Adicionado para B3:**
- **ADX:** Força da tendência
- **Rate of Change:** Importante para commodities/energia
- **CCI:** Commodity Channel Index para commodities
- **Williams %R:** Para setores cíclicos
- **Force Index:** Análise de momentum com volume
- **Volume Weighted Price:** Análise setorial específica
- **Análise Setorial:** Parâmetros dinâmicos por setor

## 🎭 Configurações por Setor

### 🏦 **Bancos** (ITUB4, BBDC4, BBAS3, SANB4)
```pine
Volume Multiplicador: 1.3x
BB Multiplicador: 2.0
EMAs Prioritárias: 17 e 50
RSI Range: 45-65
Características: Breakouts com volume, sensibilidade a juros
```

### ⚡ **Energia** (TAEE11, TRPL4, CMIG4, ELET3, CPFE3, EGIE3, NEOE3)
```pine
Volume Multiplicador: 1.3x
BB Multiplicador: 2.0
EMAs Prioritárias: 21 e 50
Indicador Especial: Momentum moderado + EMAs
Características: Estabilidade regulamentada, correlação com tarifas
```

### 🌾 **Commodities** (PETR4, VALE3, GGBR4, SUZB3, JBS3, USIM5)
```pine
Volume Multiplicador: 1.5x (maior liquidez)
BB Multiplicador: 2.5 (maior volatilidade)
EMAs Prioritárias: 9 e 21 (mais reativo)
Indicadores Especiais: CCI e Williams %R
Características: Movimentos rápidos, alta volatilidade, correlação internacional
```

### 💧 **Saneamento** (SAPR4, SBSP3, COPEL4)
```pine
Volume Multiplicador: 1.2x (menor liquidez)
BB Multiplicador: 1.8 (menor volatilidade)
EMAs Prioritárias: 21 e 50
RSI Range: 35-70 (mais conservador)
Características: Estabilidade, dividend yield focus
```

### 🛡️ **Seguros** (BBSE3, IRBR3, WIZS3)
```pine
Volume Multiplicador: 1.3x
BB Multiplicador: 2.0
EMAs Prioritárias: 17 e 50
RSI Range: 40-75 (conservador)
Indicador Especial: Momentum
Características: Similar a bancos, mais conservador
```

## 🔧 Indicadores Técnicos Implementados

### **EMAs Brasileiras**
- **EMA 9:** Reatividade para commodities
- **EMA 17:** Principal para bancos/seguros
- **EMA 21:** Padrão brasileiro, foco energia/saneamento
- **EMA 50:** Tendência de médio prazo
- **EMA 72:** Ciclo trimestral brasileiro
- **EMA 200:** Tendência de longo prazo

### **Bollinger Bands Setoriais**
- Multiplicadores ajustados por setor
- BB Superior/Inferior com cores diferenciadas
- Preenchimento com transparência
- Linha central opcional (BB Basis)

### **Indicadores de Momentum**
- **ADX:** Força da tendência (threshold: 25)
- **RSI:** Sobrecompra/sobrevenda
- **Rate of Change:** Velocidade de mudança (10 períodos)
- **Force Index:** Momentum com volume
- **Momentum Indicator:** Diferença de preços

### **Indicadores Setoriais Específicos**
- **CCI (Commodity Channel Index):** Para commodities
- **Williams %R:** Para setores cíclicos  
- **Volume Weighted Price:** Análise setorial
- **VWAP:** Volume Weighted Average Price

## 🎨 Sistema de Coloração de Candles

### **Prioridade de Cores:**
1. **🔵 Azul:** Suporte/resistência com volume (máxima prioridade)
2. **🟢 Verde:** Cruzamento bullish EMA17/21 + tendência forte
3. **🔴 Vermelho:** Cruzamento bearish EMA17/21 + tendência forte
4. **🟠 Laranja:** Volume alto sem tendência definida
5. **🟡 Amarelo:** Abaixo EMA 200 ou RSI extremo
6. **⚪ Prata:** Neutro

### **Lógica de Coloração:**
```pine
is_blue = (stock_below_ema200 and stock_at_bb_lower and volAbove) or 
          (ema17_above_ema21 and stock_at_bb_upper and volAbove)

is_green = ema17_cross_up and trendBullish
is_red = ema17_cross_down and trendBearish
is_orange = volHigh and not trendStrong
is_yellow = stock_below_ema200 or rsiOverboughtCondition or rsiOversoldCondition
```

## 📊 Sinais de Trading

### **Sinais Principais**
- **🚀 COMPRA:** EMA17 cruza EMA21 para cima + ADX forte + volume + RSI < 60
- **📉 VENDA:** EMA17 cruza EMA21 para baixo + ADX forte + volume + RSI > 40

### **Watch Signals**
- **👀 WATCH BUY:** Banda inferior + EMA200 below + volume + preço subindo
- **👀 WATCH SELL:** Banda superior + EMA17>EMA21 + volume + preço caindo
- **⚠️ EMAs Aproximando:** Sinais com exclamação quando EMAs convergem

### **Sinais Setoriais Específicos**
- **🏦 BANCO:** EMA17>EMA21 + volume + RSI 45-65
- **⚡ ENERGIA:** EMA21>EMA50 + volume + RSI 40-75 + momentum positivo
- **🌾 COMMOD:** CCI oversold + Williams %R oversold + volume
- **💧 SANEA:** EMA21>EMA50 + RSI 35-70 + volume consistente
- **🛡️ SEGURO:** EMA17>EMA21 + volume + RSI 40-75

## 🔔 Sistema de Alertas

### **Alertas Principais**
```
🚀 Sinal de Compra B3
📉 Sinal de Venda B3
👀 Watch Buy B3
👀 Watch Sell B3
```

### **Alertas Setoriais**
```
🏦 Sinal Setor Bancos
⚡ Sinal Setor Energia
🌾 Sinal Setor Commodities
💧 Sinal Setor Saneamento
🛡️ Sinal Setor Seguros
```

### **Alertas de Indicadores**
```
📉 CCI Oversold Commodities
💪 Tendência Forte Bullish (ADX)
⚠️ Tendência Forte Bearish (ADX)
📊 Volume Alto sem Tendência
```

## 🎛️ Interface e Controles

### **Grupos Organizados:**
- **📊 Análise Técnica:** Padrões de candlestick, volume
- **🎯 Médias Móveis B3:** Controles individuais de EMAs
- **🎭 Bandas & Volatilidade:** Bollinger Bands e configurações
- **🔧 Indicadores B3:** ADX, RSI, Force Index, VWAP
- **🎯 Setores B3:** Análise setorial e modo setorial

### **Controles Principais:**
```pine
showPatterns: Ativar/desativar padrões de candlestick
sectorMode: Dropdown com setores (Geral, Bancos, Energia, etc.)
showSectorAnalysis: Ativar parâmetros otimizados por setor
volMaLen: Período da média de volume (padrão: 21)
adxThreshold: Limiar para tendência forte (padrão: 25)
```

## 📈 Análise de Performance

### **Vantagens do B3 Matrix Pro:**

#### **Especialização Setorial**
- Parâmetros otimizados para cada setor da B3
- Indicadores específicos para características setoriais
- Volume thresholds adaptados à liquidez brasileira

#### **Indicadores Avançados**
- ADX para força da tendência (essencial no mercado brasileiro)
- CCI e Williams %R para commodities
- Rate of Change para energia
- Force Index para análise de momentum com volume

#### **Sistema de Alertas Inteligente**
- Alertas específicos por setor
- Mensagens contextualizadas
- Múltiplos níveis de alertas (principal, setorial, indicadores)

#### **Interface Brasileira**
- Emojis e nomenclatura em português
- Agrupamento lógico de controles
- Tickers brasileiros nos exemplos e comentários

## 🚀 Como Usar

### **1. Configuração Inicial**
1. Adicione o indicador ao gráfico da ação
2. Selecione o setor correto no dropdown "Modo Setorial"
3. Ative "Análise Setorial" para parâmetros otimizados
4. Configure alertas para o setor escolhido

### **2. Timeframes Recomendados**
- **Intraday:** 15min, 30min, 1h
- **Swing Trading:** 4h, 1D
- **Position Trading:** 1D, 1W

### **3. Interpretação de Sinais**
- **Sinais Principais:** COMPRA/VENDA em tamanho normal
- **Sinais Setoriais:** Labels coloridos por setor
- **Watch Signals:** Triângulos azuis pequenos
- **Indicadores Extremos:** Diamonds, círculos, quadrados pequenos

### **4. Estratégias por Setor**

#### **Bancos:**
- Aguarde breakouts com volume acima de 1.3x
- RSI entre 45-65 é ideal
- Observe cruzamentos EMA17/EMA21
- Atenção ao cenário de juros

#### **Energia:**
- EMA21 acima EMA50 indica tendência estabelecida
- Volume 1.3x é threshold adequado para setor regulamentado
- Volatilidade moderada (BB 2.0)
- Correlação com tarifas elétricas e regulamentação

#### **Commodities:**
- CCI oversold + Williams %R oversold = setup ideal
- EMA 9 tem prioridade (movimentos rápidos)
- Volume 1.5x indica movimento significativo
- Maior volatilidade do mercado

#### **Saneamento:**
- Foco em estabilidade e consistency
- RSI 35-70 para sinais conservadores
- Volume 1.2x é suficiente
- Dividend yield considerations

#### **Seguros:**
- Similar a bancos, mais conservador
- RSI 40-75 range ampliado
- Momentum indicator importante
- Correlação com taxa de juros

## 🛠️ Escalabilidade e Manutenibilidade

### **Arquitetura Modular**
- Indicadores setoriais independentes
- Parâmetros configuráveis por setor
- Sistema de alertas extensível
- Interface organizada em grupos

### **Facilidade de Manutenção**
- Código bem comentado e documentado
- Variáveis com nomes descritivos
- Separação clara entre lógica e apresentação
- Guia de uso integrado no código

### **Extensibilidade Futura**
- Base preparada para novos setores
- Sistema de parâmetros escalável
- Estrutura de alertas expansível
- Integração facilitada com novos indicadores

## 🎯 Próximos Passos Sugeridos

### **Melhorias Potenciais:**
1. **Análise Fundamental:** Integração com P/L, ROE quando disponível
2. **Correlação com IBOV:** Força relativa setorial
3. **Indicadores Macroeconômicos:** Taxa SELIC, IPCA
4. **Machine Learning:** Padrões de volume e preço
5. **Backtesting:** Framework de teste histórico

### **Novos Setores:**
- Varejo (MGLU3, AMER3, LREN3)
- Telecomunicações (VIVT4, TIMS3)
- Construção Civil (CYRE3, EZTC3)
- Tecnologia (TOTS3, POSI3)

## 📝 Conclusão

O **B3 Matrix Pro - Setores Estratégicos** representa uma evolução significativa do WM Market Matrix, especificamente adaptado para o mercado brasileiro. Com indicadores setoriais específicos, parâmetros otimizados para a B3 e um sistema robusto de alertas, oferece uma ferramenta poderosa para traders focados nos setores estratégicos da economia brasileira.

A arquitetura modular e a documentação abrangente garantem facilidade de uso, manutenção e futuras expansões, estabelecendo uma base sólida para análise técnica profissional no mercado de ações brasileiro.

**Status:** ✅ Concluído  
**Versão:** 1.1.1 (Classificação setorial + cores corrigidas)  
**Data:** Janeiro 2025  
**Mercado:** B3 (Brasil)  
**Pine Script:** v6 