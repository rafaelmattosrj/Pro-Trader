# B3 Matrix Pro - ProFit Rules Setorial

## 📋 Resumo
Versão setorializada do B3 Matrix Pro que adapta as regras ProFit Clear conforme as características específicas de cada setor do mercado brasileiro.

## 🏢 Setores Suportados

### 🏦 **Bancos** (ITUB4, BBDC4, BBAS3, SANB4, BPAC11)
**Características**: Menos voláteis, movimentos mais lentos, influenciados por variações de juros
- **Stochastic**: Período 9 (mais suave)
- **RSI**: Período 11 (menos sensível)
- **CCI**: Período 16 (menos reativo)
- **Bollinger Bands**: Multiplicador 1.8/1.6 (bandas mais próximas)
- **Níveis**: Stoch 25/75, RSI 35/65 (mais conservadores)
- **EMAs**: Períodos padrão (4/8/20)

### ⚡ **Energia** (TAEE11, TRPL4, CMIG4, ELET3, CPFE3, EGIE3)
**Características**: Volatilidade média, movimentos influenciados por regulação
- **Stochastic**: Período 7 (padrão)
- **RSI**: Período 9 (padrão)
- **CCI**: Período 14 (padrão)
- **Bollinger Bands**: Multiplicador 2.0/2.0 (padrão)
- **Níveis**: Stoch 20/80, RSI 30/70 (padrão)
- **EMAs**: Períodos padrão (4/8/20)

### 🌾 **Commodities** (PETR4, VALE3, GGBR4, SUZB3, JBS3, USIM5)
**Características**: Alta volatilidade, movimentos fortes e rápidos
- **Stochastic**: Período 5 (mais sensível)
- **RSI**: Período 7 (mais rápido)
- **CCI**: Período 10 (mais reativo)
- **Bollinger Bands**: Multiplicador 2.5/2.2 (bandas mais largas)
- **Níveis**: Stoch 15/85, RSI 25/75 (mais agressivos)
- **EMAs**: Períodos reduzidos (3/6/15) para maior sensibilidade

### 💧 **Saneamento** (SAPR4, SBSP3, COPEL4, CAML3)
**Características**: Baixa volatilidade, movimentos defensivos
- **Stochastic**: Período 10 (muito conservador)
- **RSI**: Período 14 (muito suave)
- **CCI**: Período 20 (menos sensível)
- **Bollinger Bands**: Multiplicador 1.5/1.4 (bandas mais próximas)
- **Níveis**: Stoch 30/70, RSI 40/60 (muito conservadores)
- **EMAs**: Períodos aumentados (5/10/25) para maior estabilidade

### 🛡️ **Seguros** (BBSE3, IRBR3, WIZS3, SULA11)
**Características**: Volatilidade média-alta, movimentos específicos do setor
- **Stochastic**: Período 7 (padrão)
- **RSI**: Período 9 (padrão)
- **CCI**: Período 14 (padrão)
- **Bollinger Bands**: Multiplicador 2.0/2.0 (padrão)
- **Níveis**: Stoch 20/80, RSI 30/70 (padrão)
- **EMAs**: Períodos padrão (4/8/20)

## 🎯 Funcionalidades Implementadas

### 🔍 **Detecção Automática de Setor**
- **Baseada no ticker**: Identifica automaticamente o setor do ativo
- **Override manual**: Opção para forçar setor específico
- **Cobertura ampla**: Principais ativos de cada setor

### 📊 **Parâmetros Adaptativos**
- **Indicadores técnicos** ajustados por setor
- **Níveis de sobrecompra/sobrevenda** específicos
- **Bollinger Bands** com multiplicadores otimizados
- **EMAs** com períodos adaptados à volatilidade

### 🎨 **Sistema de Coloração Setorial**
- **Regras ProFit** mantidas, mas com parâmetros adaptativos
- **9 cores específicas** baseadas em condições técnicas
- **Prioridade das cores** respeitada conforme original
- **Sensibilidade ajustada** por setor

### 🎯 **Sinais de Trading Adaptativos**
- **Lógica complexa** verificando múltiplos períodos
- **Número de períodos** adaptado por setor (3-5)
- **Filtros múltiplos** com parâmetros setoriais
- **Precisão otimizada** para cada tipo de ativo

## 🎮 Interface e Controles

### 📋 **Tabela Informativa Setorial**
- **Setor detectado** com cor específica
- **Parâmetros atuais** dos indicadores
- **Níveis setoriais** de OS/OB
- **Status dos sinais** em tempo real
- **Cor do candle** atual

### 🎛️ **Controles Disponíveis**
- **Toggle sinais** de compra/venda
- **Toggle coloração** ProFit
- **Toggle EMAs** e Bollinger Bands
- **Toggle informações** setoriais
- **Seletor manual** de setor

### 🔔 **Alertas Setoriais**
- **Sinais específicos** por setor
- **Mensagens personalizadas** incluindo setor
- **Cores críticas** (Verde Limão, Vermelho)
- **Configuráveis** por tipo de condição

## 📈 Vantagens da Versão Setorial

### ✅ **Maior Precisão**
- **Parâmetros otimizados** para cada tipo de ativo
- **Redução de ruído** em setores menos voláteis
- **Maior sensibilidade** em setores voláteis
- **Sinais mais precisos** e relevantes

### ✅ **Adaptabilidade**
- **Detecção automática** do setor
- **Override manual** quando necessário
- **Cobertura ampla** dos principais ativos B3
- **Fácil expansão** para novos setores

### ✅ **Interface Rica**
- **Informações completas** do setor atual
- **Status visual** dos parâmetros
- **Cores setoriais** na interface
- **Feedback imediato** das condições

## 🚀 Como Usar

### 1. **Aplicação Automática**
- Abra qualquer ativo dos setores suportados
- O indicador detectará automaticamente o setor
- Parâmetros serão ajustados instantaneamente

### 2. **Configuração Manual**
- Use o dropdown "Setor Manual" se necessário
- Selecione o setor específico desejado
- Parâmetros serão aplicados imediatamente

### 3. **Monitoramento**
- Observe a tabela setorial no canto superior esquerdo
- Verifique os parâmetros específicos sendo usados
- Acompanhe os sinais adaptados ao setor

## 📊 Comparação de Parâmetros por Setor

| Setor | Stoch | RSI | CCI | BB Mult | OS/OB Stoch | OS/OB RSI | EMAs |
|-------|-------|-----|-----|---------|-------------|-----------|------|
| **Bancos** | 9 | 11 | 16 | 1.8/1.6 | 25/75 | 35/65 | 4/8/20 |
| **Energia** | 7 | 9 | 14 | 2.0/2.0 | 20/80 | 30/70 | 4/8/20 |
| **Commodities** | 5 | 7 | 10 | 2.5/2.2 | 15/85 | 25/75 | 3/6/15 |
| **Saneamento** | 10 | 14 | 20 | 1.5/1.4 | 30/70 | 40/60 | 5/10/25 |
| **Seguros** | 7 | 9 | 14 | 2.0/2.0 | 20/80 | 30/70 | 4/8/20 |

## 🎯 Resultados Esperados

### 📈 **Para Commodities (Alta Volatilidade)**
- **Sinais mais rápidos** e sensíveis
- **Captação precoce** de movimentos
- **Bandas mais largas** para acomodar volatilidade
- **EMAs mais rápidas** para timing preciso

### 📊 **Para Bancos/Saneamento (Baixa Volatilidade)**
- **Sinais mais estáveis** e confiáveis
- **Redução de falsos** positivos
- **Bandas mais próximas** para melhor precisão
- **EMAs mais lentas** para maior estabilidade

### ⚖️ **Para Energia/Seguros (Volatilidade Média)**
- **Equilíbrio** entre sensibilidade e estabilidade
- **Parâmetros padrão** otimizados
- **Boa relação** entre sinais e ruído
- **Performance consistente** no médio prazo

## 📝 Status Final
- ✅ **Detecção automática** de setor implementada
- ✅ **Parâmetros específicos** por setor definidos
- ✅ **Regras de coloração** adaptadas
- ✅ **Sinais de trading** otimizados
- ✅ **Interface setorial** completa
- ✅ **Alertas personalizados** por setor
- ✅ **Cobertura completa** dos principais ativos B3

A versão setorializada do B3 Matrix Pro - ProFit Rules oferece precisão máxima ao adaptar automaticamente os parâmetros conforme as características específicas de cada setor do mercado brasileiro. 