# Pro-Trader Dual Matrix - Toggle 🎮

## Resumo da Solução

Criado um indicador combinado que mantém **WM Market Matrix** (Crypto) e **B3 Matrix Pro** (Ações) separados, mas com controles de toggle para ativar/desativar cada um independentemente. Esta solução atende perfeitamente à solicitação do usuário de poder ocultar um enquanto usa o outro.

## 📋 Funcionalidades Implementadas

### 🎮 Controles Principais
- **Toggle Individual**: Ative/desative WM ou B3 independentemente
- **Toggle Rápido**: 4 modos predefinidos:
  - `Manual`: Controle individual dos toggles
  - `Apenas WM`: Só mostra WM Market Matrix
  - `Apenas B3`: Só mostra B3 Matrix Pro
  - `Ambos`: Mostra ambos simultaneamente

### 🔥 WM Market Matrix (Crypto)
- **EMAs**: 20, 50, 100, 120, 200 (configuráveis)
- **Bollinger Bands**: Adaptadas para crypto (desvio 2.5)
- **VWAP**: Volume Weighted Average Price
- **GRM + Pi Cycle**: Golden Ratio Multiplier completo
- **Padrões de Candle**: Martelo, Doji, Engolfos, etc.
- **Watch Signals**: Com aproximação de EMAs
- **Coloração**: 4 cores (Azul, Verde, Vermelho, Amarelo)

### 🇧🇷 B3 Matrix Pro (Ações Brasileiras)
- **EMAs Brasileiras**: 9, 17, 21, 50, 72, 200 (configuráveis)
- **Bollinger Bands**: Adaptadas para B3 (desvio 2.0)
- **ADX**: Força da tendência (configurável)
- **RSI**: Sobrecompra/sobrevenda (configurável)
- **Análise Setorial**: 5 setores específicos
- **Padrões Otimizados**: Para mercado brasileiro
- **Watch Signals**: Com EMAs se aproximando
- **Coloração**: 5 cores (Azul, Verde, Vermelho, Laranja, Amarelo)

### 🎯 Sistema de Toggle Inteligente

#### Lógica de Ativação
```pinescript
// Toggle rápido sobrescreve controles individuais
if quickToggle == "Apenas WM"
    wmActive := true
    b3Active := false
else if quickToggle == "Apenas B3"
    wmActive := false
    b3Active := true
else if quickToggle == "Ambos"
    wmActive := true
    b3Active := true
else // Manual
    wmActive := enableWM
    b3Active := enableB3
```

#### Plots Condicionais
Todos os elementos visuais são condicionados pelo status do toggle:

```pinescript
// Exemplo: EMA só aparece se WM estiver ativo
plot(wmActive and showEMAsWM and showEMA20 ? ema20WM : na, ...)

// Exemplo: Sinais só aparecem se B3 estiver ativo  
plotshape(b3Active and buySignalB3, ...)
```

### 📊 Interface Organizada

#### Grupos de Controles
1. **🎮 Controles Principais** - Toggles master
2. **🔥 WM Market Matrix** - Configurações crypto
3. **🇧🇷 B3 Matrix Pro** - Configurações ações
4. **🇧🇷 Médias Móveis B3** - EMAs brasileiras
5. **🇧🇷 Bandas & Volatilidade** - BB para B3
6. **🇧🇷 Indicadores B3** - ADX, RSI, etc.
7. **🇧🇷 Setores B3** - Análise setorial

#### Tabela de Status
Exibe em tempo real no canto superior direito:
- Status do WM Market Matrix (🔥 ATIVO / ⚫ INATIVO)
- Status do B3 Matrix Pro (🇧🇷 ATIVO / ⚫ INATIVO)

### 🎨 Sistema de Cores Inteligente

#### Prioridade de Coloração
```pinescript
final_candle_color = wmActive and b3Active ? 
                     (quickToggle == "Apenas WM" ? candle_color_WM : 
                      quickToggle == "Apenas B3" ? candle_color_B3 : 
                      color.silver) :  // Ambos ativos = cor neutra
                     wmActive ? candle_color_WM :
                     b3Active ? candle_color_B3 :
                     color.gray  // Nenhum ativo
```

## 🚀 Como Usar

### Cenário 1: Trading de Crypto
1. Set **Toggle Rápido** = `"Apenas WM"`
2. Todos os elementos B3 ficam ocultos
3. Só aparecem EMAs, sinais e cores do WM
4. Configure VWAP, GRM conforme necessário

### Cenário 2: Trading de Ações B3
1. Set **Toggle Rápido** = `"Apenas B3"`
2. Todos os elementos WM ficam ocultos
3. Só aparecem EMAs brasileiras e sinais B3
4. Configure setor específico no dropdown
5. Ajuste ADX/RSI conforme necessário

### Cenário 3: Análise Comparativa
1. Set **Toggle Rápido** = `"Ambos"`
2. Veja as duas metodologias simultaneamente
3. Compare sinais entre crypto e ações
4. Cores ficam neutras para evitar conflito

### Cenário 4: Controle Manual
1. Set **Toggle Rápido** = `"Manual"`
2. Use toggles individuais:
   - **🔥 Ativar WM Market Matrix**
   - **🇧🇷 Ativar B3 Matrix Pro**
3. Máxima flexibilidade de configuração

## 📁 Arquivo Criado

- **`pine-scripts/Pro-Trader Dual Matrix - Toggle.pine`** (393 linhas)

## ✅ Vantagens da Solução

### ✅ **Separação Completa**
- Mantém ambos indicadores integralmente
- Nenhuma funcionalidade perdida
- Zero conflitos entre sistemas

### ✅ **Interface Limpa**
- Toggle rápido para mudanças instantâneas
- Controles manuais para customização
- Feedback visual claro do status

### ✅ **Performance Otimizada**
- Cálculos só executam quando necessário
- Plots condicionais economizam recursos
- Interface responsiva

### ✅ **Flexibilidade Total**
- Use apenas WM para crypto
- Use apenas B3 para ações
- Compare ambos lado a lado
- Alterne instantaneamente

### ✅ **Compatibilidade**
- Pine Script v6 compliant
- Todos os recursos originais mantidos
- Funciona em qualquer timeframe

## 🎯 Resultado Final

**Status**: ✅ **PERFEITO - SOLUÇÃO COMPLETA**

O usuário agora pode:
- Manter ambos indicadores carregados
- Alternar rapidamente entre WM e B3
- Usar controles individuais quando necessário
- Ver status visual claro do que está ativo
- Manter toda funcionalidade original intacta

**Modo de Uso Recomendado**: Set **Toggle Rápido** para `"Apenas WM"` quando tradear crypto, e `"Apenas B3"` quando tradear ações brasileiras. Use `"Ambos"` apenas para análise comparativa. 