# Correção - Posicionamento da Declaração de Variável

## Data: Janeiro 2025
**Arquivo**: `pine-scripts/WM Market Matrix.pine`

## Problema Identificado
A declaração da variável `summary_table` estava posicionada incorretamente no final do código, após seu uso no bloco `if showTable`.

## Localização Incorreta (Antes)
```pine
// ... código da tabela ...
table.cell(summary_table, 2, 5, momentum_status, ...)

// Declaração da variável summary_table  ❌ INCORRETO
var table summary_table = na
```

## Correção Implementada
Movida a declaração para antes do uso da variável:

```pine
// Declaração da variável summary_table  ✅ CORRETO
var table summary_table = na

// Tabela de resumo
showTable = input.bool(true, "Mostrar Tabela de Resumo de Indicadores")
```

## Regra do Pine Script
No Pine Script, as variáveis devem ser declaradas **antes** de serem utilizadas. A palavra-chave `var` indica que a variável mantém seu valor entre as execuções do script.

### Sintaxe Correta
```pine
var tipo_variavel nome_variavel = valor_inicial
```

## Importância da Correção

### 1. **Funcionamento Correto**
- Evita erros de compilação
- Garante que a tabela seja criada adequadamente
- Mantém compatibilidade com Pine Script v6

### 2. **Boas Práticas**
- Declarações no topo melhoram legibilidade
- Facilita manutenção do código
- Segue convenções da linguagem

### 3. **Performance**
- Variável `var` é inicializada apenas uma vez
- Reduz overhead de recriação desnecessária
- Otimiza uso de memória

## Estrutura Final Correta

```pine
// === INPUTS ===
// ... inputs ...

// === CÁLCULOS ===
// ... cálculos dos indicadores ...

// === DECLARAÇÃO DE VARIÁVEIS ===
var table summary_table = na

// === TABELA DE RESUMO ===
showTable = input.bool(true, "Mostrar Tabela...")
// ... lógica da tabela ...
```

## Conclusão
A correção garante que o código funcione corretamente seguindo as regras de escopo do Pine Script. Todas as variáveis `var` devem ser declaradas no início, antes de qualquer uso posterior no código. 