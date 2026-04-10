# Modificações nos Sinais de Atenção GRM - WM Market Matrix

## Resumo das Alterações Implementadas

Foram implementadas modificações nos sinais de atenção do WM Market Matrix para adicionar novos níveis de prioridade e sinais combinados, conforme solicitado.

## 1. Novos Sinais Adicionados

### 1.1 Atenção GRM Level 1 (Prioridade Máxima - Vermelho)
```pine
plotshape(high > level1, title="Atenção GRM1", location=location.abovebar, color=color.red, style=shape.circle, size=size.tiny, text="GRM1", textcolor=color.white)
```
- **Condição**: `high > level1`
- **Cor**: Vermelho
- **Prioridade**: Máxima (sobrepõe GRM Level 2)
- **Significado**: Resistência máxima crítica

### 1.2 Atenção GRM Level 7 (Prioridade Máxima - Verde)
```pine
plotshape(close < level7, title="Atenção GRM7", location=location.belowbar, color=color.green, style=shape.circle, size=size.tiny, text="GRM7", textcolor=color.white)
```
- **Condição**: `close < level7`
- **Cor**: Verde
- **Prioridade**: Máxima (sobrepõe GRM Level 6 e EMA 200)
- **Significado**: Suporte máximo crítico

### 1.3 Atenção Combinada GRM6 + EMA200 (Laranja)
```pine
plotshape(close < level6 and btc_below_ema200, title="Atenção GRM6+EMA200", location=location.belowbar, color=color.orange, style=shape.circle, size=size.tiny, text="GRM6+EMA200", textcolor=color.white)
```
- **Condição**: `close < level6 and btc_below_ema200`
- **Cor**: Laranja (color.orange)
- **Prioridade**: Especial (quando ambas condições são atendidas)
- **Significado**: Suporte crítico combinado

## 2. Sinais Modificados

### 2.1 Atenção GRM Level 2 (Modificado)
```pine
plotshape(high > level2 and high <= level1, title="Atenção GRM2", location=location.abovebar, color=color.yellow, style=shape.circle, size=size.tiny, text="GRM2", textcolor=color.black)
```
- **Condição Anterior**: `high > level2`
- **Condição Nova**: `high > level2 and high <= level1`
- **Mudança**: Agora só aparece quando não está no GRM Level 1

### 2.2 Atenção GRM Level 6 (Modificado)
```pine
plotshape(close < level6 and close >= level7, title="Atenção GRM6", location=location.belowbar, color=color.yellow, style=shape.circle, size=size.tiny, text="GRM6", textcolor=color.black)
```
- **Condição Anterior**: `close < level6`
- **Condição Nova**: `close < level6 and close >= level7`
- **Mudança**: Agora só aparece quando não está no GRM Level 7

### 2.3 Atenção EMA 200 (Modificado)
```pine
plotshape(btc_below_ema200 and close >= level6, title="Atenção EMA200", location=location.belowbar, color=color.yellow, style=shape.circle, size=size.tiny, text="EMA200", textcolor=color.black)
```
- **Condição Anterior**: `btc_below_ema200`
- **Condição Nova**: `btc_below_ema200 and close >= level6`
- **Mudança**: Agora só aparece quando não está no GRM Level 6 ou 7

## 3. Hierarquia de Prioridades

### 3.1 Sinais de Resistência (Acima da Barra)
1. **GRM Level 1** (Vermelho) - Prioridade Máxima
2. **GRM Level 2** (Amarelo) - Prioridade Média

### 3.2 Sinais de Suporte (Abaixo da Barra)
1. **GRM Level 7** (Verde) - Prioridade Máxima
2. **GRM Level 6** (Amarelo) - Prioridade Média
3. **EMA 200** (Amarelo) - Prioridade Baixa
4. **GRM6 + EMA200** (Laranja) - Prioridade Especial

## 4. Lógica de Implementação

### 4.1 Sistema de Prioridades
- Os sinais de prioridade máxima (GRM1 e GRM7) sempre aparecem quando suas condições são atendidas
- Os sinais de prioridade média só aparecem quando não há sinais de prioridade máxima ativos
- O sinal combinado (GRM6+EMA200) aparece independentemente, mas com cor diferenciada

### 4.2 Condições de Exclusão
- GRM2 só aparece se `high <= level1`
- GRM6 só aparece se `close >= level7`
- EMA200 só aparece se `close >= level6`

## 5. Benefícios das Modificações

### 5.1 Clareza Visual
- Sinais vermelhos e verdes destacam áreas críticas
- Laranja indica suporte combinado importante
- Hierarquia clara de prioridades

### 5.2 Precisão dos Sinais
- Evita sobreposição de sinais similares
- Foca atenção nas áreas mais críticas
- Identifica suportes/resistências múltiplos

### 5.3 Tomada de Decisão
- Sinais vermelhos = máxima cautela (resistência)
- Sinais verdes = máxima atenção (suporte)
- Sinais laranja = suporte crítico confirmado

## 6. Como Usar os Novos Sinais

### 6.1 Sinais Vermelhos (GRM1)
- Máxima atenção quando aparecer
- Possível reversão ou correção
- Considerar reduzir posições longas
- Aguardar confirmação antes de vender

### 6.2 Sinais Verdes (GRM7)
- Máxima atenção quando aparecer
- Possível reversão ou suporte forte
- Considerar aumentar posições longas
- Aguardar confirmação antes de comprar

### 6.3 Sinais Laranja (GRM6+EMA200)
- Suporte crítico confirmado
- Alta probabilidade de reversão
- Bom ponto de entrada para compras
- Stop loss próximo ao nível

## 7. Configurações Recomendadas

### 7.1 Para Day Trading
- Focar nos sinais vermelhos e verdes
- Usar sinais laranja como confirmação
- Ignorar sinais amarelos em mercados voláteis

### 7.2 Para Swing Trading
- Observar todos os sinais
- Dar mais peso aos sinais combinados
- Usar sinais como filtros de entrada

### 7.3 Para Análise Geral
- Monitorar frequência dos sinais
- Identificar padrões de comportamento
- Usar para timing de mercado 