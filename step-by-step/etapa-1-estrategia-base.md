# Etapa 1: Implementação da Estratégia Base

## Data: Janeiro 2025
## Status: ✅ Concluída

## Objetivo
Criar a estratégia principal de swing trading com os seguintes componentes:

### 1. Lógica de Entrada (Compra)
- **Condições Múltiplas:**
  - RSI < 30 (sobrevendido)
  - MACD cruzando para cima
  - Preço próximo ao suporte
  - Volume acima da média
  - Tendência de longo prazo favorável

### 2. Lógica de Saída (Venda)
- **Take Profit:**
  - 2:1 risk/reward ratio mínimo
  - Resistência próxima
  - RSI > 70 (sobrecomprado)
  
- **Stop Loss:**
  - Abaixo do suporte mais recente
  - 2-3% do preço de entrada
  - Baseado na volatilidade (ATR)

### 3. Filtros de Mercado
- Evitar operações em mercados laterais
- Confirmar tendência com múltiplos timeframes
- Verificar volume mínimo

## Arquivos Criados
- `pine-scripts/swing-strategy.pine` - Estratégia principal
- `pine-scripts/indicators.pine` - Indicadores customizados

## Próximos Passos
- ✅ Implementar backtest
- ✅ Otimizar parâmetros
- ✅ Adicionar alertas
- 🔄 Testar em diferentes mercados
- 🔄 Otimizar baseado em resultados 