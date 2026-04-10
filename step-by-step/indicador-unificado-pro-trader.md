# Indicador Unificado Pro-Trader Matrix 🌐

## 🎯 Objetivo
Criar um indicador único que combina **B3 Matrix Pro** (ações brasileiras) e **WM Market Matrix** (criptomoedas) com **detecção automática** do tipo de ativo e **controle manual**.

## 🚀 Funcionalidades Principais

### **1. Detecção Automática Inteligente**
```pinescript
// Detecta ações brasileiras
isBrazilianStock = str.contains(syminfo.ticker, "3") or str.contains(syminfo.ticker, "4") or 
                   str.contains(syminfo.ticker, "11") or str.contains(str.lower(syminfo.ticker), "sa") or 
                   syminfo.currency == "BRL" or str.contains(str.lower(syminfo.ticker), "on")

// Detecta criptomoedas  
isCrypto = syminfo.type == "crypto" or str.contains(str.lower(syminfo.ticker), "btc") or 
           str.contains(str.lower(syminfo.ticker), "eth") or str.contains(str.lower(syminfo.ticker), "usdt")
```

**Critérios de Detecção:**
- **Ações B3**: Tickers terminados em 3, 4, 11, SA, ON, PN ou moeda BRL
- **Crypto**: Tipo "crypto", tickers com BTC/ETH/USDT/BNB ou USD (não stock)

### **2. Controles Flexíveis**
- **🤖 Auto-Detectar**: Liga/desliga detecção automática
- **🎯 Modo Manual**: "Auto", "B3 Ações", "Criptomoedas"  
- **🐛 Debug Info**: Tabela com informações de detecção

### **3. Indicadores Adaptativos**

#### **🇧🇷 Modo B3 (Ações Brasileiras)**
- **EMAs**: 9, 17, 21, 50, 72, 200 (períodos otimizados para B3)
- **Análise Setorial**: 5 setores com configurações específicas
- **ADX**: Força da tendência
- **Indicadores Especiais**: CCI, Williams %R, Momentum, ROC
- **Coloração**: Sistema de 5 cores baseado em tendência e força

#### **🪙 Modo Crypto**  
- **EMAs**: 20, 50, 200 (padrão crypto)
- **GRM**: Golden Ratio Multiplier (opcional)
- **BMSB**: Bull Market Support Band (opcional)
- **Coloração**: Sistema simplificado para swing trading

## 🎛️ Configurações por Setor (Modo B3)

### **🏦 Bancos**
- Volume: 1.3x multiplicador
- BB: 2.0 desvio padrão
- EMAs: 17/21 como principais
- RSI: Faixa 45-65
- Sinal: EMA17 > EMA21 + volume + RSI balanceado

### **⚡ Energia**  
- Volume: 1.3x multiplicador
- BB: 2.0 desvio padrão
- EMAs: 21/50 como principais
- Condição: EMA21 > EMA50 + momentum positivo
- RSI: Faixa 40-75

### **🌾 Commodities**
- Volume: 1.5x multiplicador (setor mais volátil)
- BB: 2.5 desvio padrão  
- EMAs: 9/21 para movimentos rápidos
- Indicadores: CCI < -100 + Williams %R < -80
- Específico para: PETR4, VALE3, GGBR4, USIM5

### **💧 Saneamento**
- Volume: 1.2x multiplicador (setor estável)
- BB: 1.8 desvio padrão
- EMAs: 21/50 como principais
- RSI: Faixa ampla 35-70

### **🛡️ Seguros**
- Volume: 1.3x multiplicador
- BB: 2.0 desvio padrão
- EMAs: 17/21 como principais  
- RSI: Faixa 40-75

## 🔄 Lógica de Funcionamento

### **Seleção de Modo**
```pinescript
// Lógica principal
useB3Mode = autoDetect ? isBrazilianStock : manualMode == "B3 Ações"
useCryptoMode = autoDetect ? isCrypto : manualMode == "Criptomoedas"

// Fallback para B3 se não detectar nada
if autoDetect and not isBrazilianStock and not isCrypto
    useB3Mode := true
```

### **Sinais Unificados**
```pinescript
// Sinais adaptativos baseados no modo
buySignal = useB3Mode ? buySignal_B3 : useCryptoMode ? buySignal_Crypto : false
sellSignal = useB3Mode ? sellSignal_B3 : useCryptoMode ? sellSignal_Crypto : false
```

### **Coloração Inteligente**
- **B3**: 5 cores (azul, verde, vermelho, laranja, amarelo) baseadas em tendência + força
- **Crypto**: 4 cores (azul, verde, vermelho, amarelo) focadas em swing trading

## 🎨 Sistema de Cores

### **🇧🇷 Modo B3**
- **🔵 Azul**: Oportunidade (abaixo EMA200 + BB inferior) OU (tendência forte + BB superior)
- **🟢 Verde**: Compra confirmada (EMA17 cruza EMA21 para cima + tendência alta)
- **🔴 Vermelho**: Venda confirmada (EMA17 cruza EMA21 para baixo + tendência baixa)  
- **🟠 Laranja**: Volume alto sem tendência definida
- **🟡 Amarelo**: Atenção (abaixo EMA200 OU RSI extremo >70/<30)

### **🪙 Modo Crypto**
- **🔵 Azul**: Oportunidades de swing (zonas de suporte/resistência)
- **🟢 Verde**: EMA20 cruza EMA50 para cima
- **🔴 Vermelho**: EMA20 cruza EMA50 para baixo  
- **🟡 Amarelo**: Acima GRM Level 2 OU abaixo EMA200

## 📊 Interface e Controles

### **Grupos de Configuração**
1. **🎛️ Controle Principal**: Auto-detect, modo manual, debug
2. **🇧🇷 Configurações B3**: Padrões, setor, análise setorial
3. **🪙 Configurações Crypto**: Padrões, GRM, BMSB
4. **🔧 Indicadores Comuns**: Volume, EMAs, BB, VWAP, RSI

### **Tabela Debug** (Opcional)
Mostra em tempo real:
- Modo ativo atual
- Ticker e tipo do ativo
- Moeda base
- Status de detecção (ação BR? / crypto?)
- Configuração de auto-detect
- Modo manual selecionado

## 🚨 Alertas Unificados
```pinescript
alertcondition(buySignal, title="🚀 Sinal de Compra Unificado", 
               message="{{ticker}}: Sinal de COMPRA detectado! Modo: " + 
                       (useB3Mode ? "B3 Ações" : "Crypto"))

alertcondition(sellSignal, title="📉 Sinal de Venda Unificado", 
               message="{{ticker}}: Sinal de VENDA detectado! Modo: " + 
                       (useB3Mode ? "B3 Ações" : "Crypto"))
```

## 💡 Vantagens da Solução

### **✅ Conveniência**
- **Um único indicador** para ações e crypto
- **Troca automática** baseada no ativo visualizado
- **Zero configuração** manual necessária

### **✅ Flexibilidade**
- **Override manual** quando necessário
- **Controles independentes** por tipo de ativo
- **Debug mode** para troubleshooting

### **✅ Otimização**
- **Indicadores específicos** para cada mercado
- **Parâmetros ajustados** por setor/tipo
- **Performance otimizada** (carrega apenas o necessário)

### **✅ Experiência do Usuário**
- **Interface intuitiva** com emojis e grupos
- **Feedback visual** do modo ativo
- **Sinais claramente identificados** (COMPRA B3 vs COMPRA)

## 🔄 Casos de Uso

### **Cenário 1: Trader Brasileiro**
1. Abre PETR4 → **Auto-detecta B3** → Mostra EMAs brasileiras + setores
2. Abre BTCUSD → **Auto-detecta Crypto** → Mostra EMAs crypto + GRM
3. **Zero configuração manual**

### **Cenário 2: Análise Comparativa**
1. Quer comparar ação vs crypto
2. **Manual Override**: Força mesmo modo para ambos
3. Análise consistente com mesmos parâmetros

### **Cenário 3: Debug/Validação**
1. Ativa **Debug Info**
2. Vê tabela com detecção em tempo real
3. Valida se auto-detect está funcionando

## 📈 Exemplos de Detecção

### **Ações B3 (Detectadas Automaticamente)**
- ✅ PETR4, VALE3, ITUB4, BBDC4, ABEV3
- ✅ TAEE11, TRPL4, CMIG4 (terminados em 11)
- ✅ PETR4.SA, VALE3.SA (sufixo SA)
- ✅ Qualquer ativo com currency="BRL"

### **Criptomoedas (Detectadas Automaticamente)**
- ✅ BTCUSD, ETHUSD, ADAUSD
- ✅ BTC/USDT, ETH/BTC
- ✅ Qualquer syminfo.type=="crypto"

### **Casos Especiais**
- ❓ Ativo não detectado → **Fallback para B3**
- 🎯 Override manual → **Força modo específico**
- 🐛 Debug ativo → **Mostra lógica de detecção**

## 🎯 Resultado Final
**"Pro-Trader Unified Matrix 🌐"** - Um indicador inteligente que **adapta automaticamente** sua análise ao tipo de ativo, combinando o melhor dos dois mundos (B3 + Crypto) em uma interface única e intuitiva.

---
**Versão**: 1.0  
**Data**: Janeiro 2025  
**Compatibilidade**: Pine Script v6  
**Unifica**: B3 Matrix Pro v1.1.1 + WM Market Matrix 