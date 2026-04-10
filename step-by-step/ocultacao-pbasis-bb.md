# Ocultação da pBasis (Linha Central) das Bandas de Bollinger

## 📋 Descrição da Modificação

Foi implementada uma funcionalidade para permitir ocultar especificamente a linha central (pBasis) das Bandas de Bollinger no indicador WM Market Matrix, mantendo as linhas superior e inferior visíveis quando desejado.

## 🎯 Objetivo

- Permitir controle individual da linha central das Bandas de Bollinger
- Manter flexibilidade para mostrar apenas as bandas superior e inferior
- Facilitar a visualização do gráfico reduzindo poluição visual

## 🔧 Implementação

### 1. **Novo Input de Configuração**

**Arquivo:** `pine-scripts/WM Market Matrix.pine`  
**Linha:** 12 (após `showBB`)

```pine
showBBBasis = input.bool(false, title="Mostrar BB Basis (Linha Central)")
```

**Características:**
- Tipo: `bool` (verdadeiro/falso)
- Valor padrão: `false` (oculto por padrão)
- Título: "Mostrar BB Basis (Linha Central)"

### 2. **Modificação do Plot da pBasis**

**Arquivo:** `pine-scripts/WM Market Matrix.pine`  
**Linha:** 136

**Antes:**
```pine
pBasis = plot(showBB ? basis : na, "BB Basis", color=color.blue)
```

**Depois:**
```pine
pBasis = plot(showBB and showBBBasis ? basis : na, "BB Basis", color=color.blue)
```

**Lógica implementada:**
- A linha central só é mostrada se AMBOS os inputs estiverem habilitados:
  - `showBB`: Controla todas as Bandas de Bollinger
  - `showBBBasis`: Controla especificamente a linha central

## 📊 Comportamento Resultante

| showBB | showBBBasis | Resultado |
|--------|-------------|-----------|
| `true` | `true` | Mostra BB completa (superior + central + inferior) |
| `true` | `false` | Mostra apenas bandas superior e inferior |
| `false` | `true` | Oculta todas as BB (showBB tem prioridade) |
| `false` | `false` | Oculta todas as BB |

## 🎨 Vantagens da Implementação

### **Flexibilidade de Visualização**
- Permite mostrar apenas as bandas que realmente importam para análise
- Reduz poluição visual no gráfico
- Mantém compatibilidade com configurações existentes

### **Controle Granular**
- Separação clara entre controle geral (showBB) e específico (showBBBasis)
- Hierarquia lógica: showBB tem precedência sobre showBBBasis
- Interface intuitiva para o usuário

### **Padrão por Defeito Otimizado**
- `showBBBasis = false` por padrão reduz elementos visuais
- Usuário pode ativar quando necessário
- Mantém foco nas bandas de suporte/resistência

## 🚀 Como Usar

1. **Para ocultar a linha central (configuração atual):**
   - `showBB = true`
   - `showBBBasis = false`
   - Resultado: Apenas bandas superior e inferior visíveis

2. **Para mostrar BB completa:**
   - `showBB = true`
   - `showBBBasis = true`
   - Resultado: Todas as linhas das BB visíveis

3. **Para ocultar todas as BB:**
   - `showBB = false`
   - `showBBBasis = qualquer valor`
   - Resultado: Nenhuma linha das BB visível

## 📈 Impacto na Análise

### **Análise de Suporte/Resistência**
- Foco nas bandas superior e inferior que são mais relevantes
- Identificação mais clara de breakouts e reversões
- Redução de "ruído" visual da linha central

### **Estratégias de Trading**
- Melhor visualização de pontos de entrada/saída
- Concentração nos níveis críticos de BB
- Interface mais limpa para análise técnica

## 🛠️ Escalabilidade e Manutenibilidade

### **Código Modular**
- Separação clara de responsabilidades entre inputs
- Fácil manutenção e futuras modificações
- Padrão consistente com outros controles do indicador

### **Extensibilidade**
- Base sólida para controles individuais de outros elementos
- Possibilidade de adicionar controles similares para outras linhas
- Arquitetura preparada para futuras customizações

## ✅ Testes Recomendados

1. **Teste de Configurações:**
   - Verificar todas as combinações de showBB/showBBBasis
   - Confirmar comportamento esperado em cada cenário

2. **Teste Visual:**
   - Validar que apenas as linhas corretas aparecem
   - Verificar cores e estilos mantidos

3. **Teste de Performance:**
   - Confirmar que não há impacto na performance
   - Validar cálculos mantidos corretamente

## 📝 Conclusão

A implementação permite controle preciso sobre a visualização da linha central das Bandas de Bollinger, oferecendo flexibilidade sem comprometer a funcionalidade existente. A solução é escalável, manutenível e segue as melhores práticas de desenvolvimento Pine Script.

**Status:** ✅ Concluído  
**Data:** Janeiro 2025  
**Versão:** Pine Script v6 