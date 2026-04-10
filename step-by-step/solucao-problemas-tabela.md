# Solução de Problemas - Tabela de Indicadores WM Market Matrix

## Problema: Tabela Sumiu

### Possíveis Causas e Soluções

#### 1. Configuração Desabilitada
**Verificar:**
- Nas configurações do indicador, procure por "Mostrar Tabela de Resumo de Indicadores"
- Certifique-se de que está marcado como `true` (ativado)

**Solução:**
- Vá em Configurações do indicador
- Marque a opção "Mostrar Tabela de Resumo de Indicadores"

#### 2. Posição da Tabela
**Problema:** A tabela pode estar posicionada fora da área visível do gráfico

**Solução:**
- Nas configurações, use a nova opção "Posição da Tabela"
- Teste diferentes posições:
  - `top_left` - Superior esquerda
  - `top_center` - Superior centro
  - `top_right` - Superior direita
  - `middle_left` - Meio esquerda (padrão)
  - `middle_center` - Meio centro
  - `middle_right` - Meio direita
  - `bottom_left` - Inferior esquerda
  - `bottom_center` - Inferior centro
  - `bottom_right` - Inferior direita

#### 3. Limite de Elementos no Gráfico
**Problema:** Pine Script tem limite de 500 elementos visuais por script

**Solução:**
- Desative alguns padrões de candle se não estiver usando
- Desative algumas EMAs se não precisar de todas
- Desative Bollinger Bands se não estiver usando

#### 4. Refresh do Indicador
**Solução:**
- Remova o indicador do gráfico
- Adicione novamente
- Ou atualize o script

#### 5. Verificações Técnicas

##### Condição `barstate.islast`
A tabela só aparece na última barra (candle mais recente). Isso é normal.

##### Tamanho da Tela
- Verifique se o zoom do gráfico não está escondendo a tabela
- Ajuste o zoom ou mude a posição da tabela

### Melhorias Implementadas

#### Nova Funcionalidade: Posição Configurável
```pine
tablePosition = input.string("middle_left", "Posição da Tabela", options=[...])
```

#### Melhor Visibilidade
```pine
var table summary_table = table.new(pos, 3, 7, bgcolor=color.new(color.white, 20), border_width=2, border_color=color.gray)
```

- Background com leve transparência
- Borda mais espessa e visível
- Cor da borda em cinza para destaque

### Como Verificar se a Tabela Está Funcionando

1. **Vá para a última barra do gráfico** (mais à direita)
2. **Verifique se "Mostrar Tabela" está ativado**
3. **Teste diferentes posições** até encontrar a tabela
4. **Ajuste o zoom** se necessário

### Configurações Recomendadas para Melhor Visibilidade

#### Para Gráficos Escuros:
- Posição: `top_right` ou `bottom_right`
- A tabela tem fundo branco, fica bem visível

#### Para Gráficos Claros:
- Posição: `middle_left` ou `bottom_left`
- Borda cinza ajuda a delimitar a tabela

#### Para Análise Detalhada:
- Posição: `bottom_center`
- Fica próxima dos dados de preço

### Dicas Adicionais

1. **Timeframes Baixos:** A tabela se atualiza em tempo real
2. **Dados Históricos:** A tabela só aparece na barra atual
3. **Mobile:** Use posições `top_*` para melhor visualização
4. **Desktop:** Qualquer posição funciona bem

### Se o Problema Persistir

1. Copie e cole o código novamente
2. Reinicie o TradingView
3. Verifique se há algum erro no console do Pine Script
4. Teste em um gráfico limpo (sem outros indicadores)

### Valores da Tabela

A tabela mostra:
- **RSI**: Índice de Força Relativa
- **Estocástico**: Oscilador Estocástico %K
- **Williams %R**: Williams Percent Range
- **CCI**: Commodity Channel Index
- **Momentum**: Momentum de preço

Cada indicador mostra:
- **Valor atual**
- **Status**: Sobrecomprado/Sobrevendido/Neutro 