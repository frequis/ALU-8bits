# ALU de 8 Bits — Digital

Implementação de uma **Unidade Lógica e Aritmética (ALU) de 8 bits** desenvolvida no simulador [Digital](https://github.com/hneemann/Digital), construída inteiramente a partir de portas lógicas básicas.

---

## Operações suportadas

| Operação | Descrição |
|---|---|
| **Soma** | A + B (8 bits, carry ripple) |
| **Subtração** | A − B (complemento de 2) |
| **Logical Shift Left (LSL)** | Desloca bits para a esquerda, entra 0 pela direita |
| **Logical Shift Right (LSR)** | Desloca bits para a direita, entra 0 pela esquerda |
| **Multiplicação** | A × B via somadores em cascata |
| **Divisão** | A ÷ B via subtração repetida |

---

## Subcircuitos

### Half Adder
Soma dois bits sem carry de entrada.

| a | b | s | cou |
|---|---|---|-----|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

- `s = a XOR b`
- `cou = a AND b`

---

### Full Adder
Soma dois bits mais carry de entrada. Base de toda a ALU.

- `s = a XOR b XOR cin`
- `co = (a AND b) OR (cin AND (a XOR b))`

Construído a partir de dois Half Adders encadeados.

---

### Somador / Subtrator de 8 bits
Encadeia **8 Full Adders** em cascata (carry ripple).

Para **subtração**, o sinal `sub=1` inverte todos os bits de B via portas XOR e injeta `cin=1` no primeiro Full Adder — completando o complemento de 2 automaticamente, sem circuito adicional.

```
sub=0  →  A + B       (soma)
sub=1  →  A + (~B) + 1  =  A − B  (subtração)
```

A saída `co` (carry out) indica **overflow** na soma ou **borrow** na subtração.

---

### Logical Shift Left (LSL)
Roteamento puro de fios — nenhuma porta lógica utilizada.

```
Q[7] ← S[6]
Q[6] ← S[5]
Q[5] ← S[4]
Q[4] ← S[3]
Q[3] ← S[2]
Q[2] ← S[1]
Q[1] ← S[0]
Q[0] ← GND (entra 0)
S[7] descartado (MSB perdido)
```

Efeito: equivalente a multiplicar por 2 (com possível overflow no MSB).

---

### Logical Shift Right (LSR)
Mesmo princípio, sentido inverso.

```
Q[7] ← GND (entra 0)
Q[6] ← S[7]
Q[5] ← S[6]
Q[4] ← S[5]
Q[3] ← S[4]
Q[2] ← S[3]
Q[1] ← S[2]
Q[0] ← S[1]
S[0] descartado (LSB perdido)
```

Efeito: equivalente a divisão inteira por 2 (arredondamento para baixo).

---

### Multiplicador
Implementado com **8 instâncias do somador de 16 bits** em cascata.

Cada estágio acumula um produto parcial, equivalente à multiplicação manual em coluna, realizada em hardware. A saída de carry de cada somador alimenta o carry-in do próximo estágio.

---

### Divisor
Utiliza um **subtrator de 16 bits**

Funciona por **subtração repetida**:
1. Subtrai o divisor do dividendo
2. Se `co=0` → resultado ainda positivo, quociente incrementa, repete
3. Se `co=1` → resultado ficou negativo, divisão encerrou
4. O último resultado válido é o **resto**

---

## Ferramentas

- **Simulador:** [Digital](https://github.com/hneemann/Digital) — Helmut Neemann
- **Linguagem de descrição:** Circuitos lógicos (`.dig`)

---

## Link do vídeo:

https://www.youtube.com/watch?v=VVipiSubQuk