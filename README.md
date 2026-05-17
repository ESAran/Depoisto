# 3. Derivação Numérica

## Ideia

A derivação numérica serve para aproximar a derivada de uma função em um ponto.

Ela pode aparecer de dois jeitos:

1. Com uma tabela de valores.
2. Com uma função e um valor de `h`.

---

## O que preciso saber

- Qual ponto a questão pede.
- Qual é o valor de `h`.
- Se a questão pede:
  - diferença para frente;
  - diferença para trás;
  - diferença central;
  - segunda derivada;
  - erro relativo.
- Se tiver tabela, usar os valores dados.
- Se tiver função, calcular os valores substituindo na função.

---

## Fórmulas principais

### Diferença para frente

Usa o ponto atual e o ponto da frente.

```math
f'(x)=\frac{f(x+h)-f(x)}{h}
```

---

### Diferença para trás

Usa o ponto atual e o ponto de trás.

```math
f'(x)=\frac{f(x)-f(x-h)}{h}
```

---

### Diferença central

Usa o ponto da frente e o ponto de trás.

```math
f'(x)=\frac{f(x+h)-f(x-h)}{2h}
```

A diferença central normalmente é a mais precisa.

---

### Segunda derivada

```math
f''(x)=\frac{f(x+h)-2f(x)+f(x-h)}{h^2}
```

---

### Erro relativo

```math
Erro=\frac{|\text{Valor exato}-\text{Valor aproximado}|}{|\text{Valor exato}|}
```

Em porcentagem:

```math
Erro\%=\frac{|\text{Valor exato}-\text{Valor aproximado}|}{|\text{Valor exato}|}\cdot 100
```

O menor erro indica o método mais preciso.

---

## Passo a passo — Derivação com tabela

### 1. Identificar o ponto pedido

Exemplo:

```math
f'(0,2)
```

Então:

```math
x=0,2
```

---

### 2. Descobrir o valor de `h`

O `h` é a distância entre os valores de `x`.

Exemplo:

```math
h=0,2-0,1=0,1
```

---

### 3. Separar os pontos necessários

```math
x-h
```

```math
x
```

```math
x+h
```

---

### 4. Pegar os valores na tabela

```math
f(x-h)
```

```math
f(x)
```

```math
f(x+h)
```

---

### 5. Aplicar a fórmula pedida

Se pedir frente, usa a fórmula da frente.

Se pedir trás, usa a fórmula de trás.

Se pedir central, usa a fórmula central.

---

## Passo a passo — Derivação com função

### 1. Identificar o ponto pedido

Exemplo:

```math
f'(4)
```

Então:

```math
x=4
```

---

### 2. Usar o valor de `h`

Exemplo:

```math
h=0,01
```

---

### 3. Calcular os pontos necessários

```math
x-h=4-0,01=3,99
```

```math
x=4
```

```math
x+h=4+0,01=4,01
```

---

### 4. Calcular os valores da função

Se a função for:

```math
f(x)=\ln(x)
```

Então calcule:

```math
f(3,99)=\ln(3,99)
```

```math
f(4)=\ln(4)
```

```math
f(4,01)=\ln(4,01)
```

---

### 5. Aplicar a fórmula pedida

Depois de ter `f(x-h)`, `f(x)` e `f(x+h)`, basta substituir na fórmula.

---

## Exemplo — Derivação com tabela

Calcular:

```math
f'(0,2)
```

Tabela:

| x | f(x) |
|---|---|
| 0,1 | 0,099833 |
| 0,2 | 0,198670 |
| 0,3 | 0,295520 |

Como:

```math
h=0,1
```

---

### Diferença para frente

Fórmula:

```math
f'(x)=\frac{f(x+h)-f(x)}{h}
```

Substituindo:

```math
f'(0,2)=\frac{f(0,3)-f(0,2)}{0,1}
```

```math
f'(0,2)=\frac{0,295520-0,198670}{0,1}
```

```math
f'(0,2)=0,96850
```

---

### Diferença para trás

Fórmula:

```math
f'(x)=\frac{f(x)-f(x-h)}{h}
```

Substituindo:

```math
f'(0,2)=\frac{f(0,2)-f(0,1)}{0,1}
```

```math
f'(0,2)=\frac{0,198670-0,099833}{0,1}
```

```math
f'(0,2)=0,98837
```

---

### Diferença central

Fórmula:

```math
f'(x)=\frac{f(x+h)-f(x-h)}{2h}
```

Substituindo:

```math
f'(0,2)=\frac{f(0,3)-f(0,1)}{2\cdot 0,1}
```

```math
f'(0,2)=\frac{0,295520-0,099833}{0,2}
```

```math
f'(0,2)=0,97844
```

---

## Exemplo — Derivação com função

Calcular:

```math
f'(4)
```

Com:

```math
f(x)=\ln(x)
```

E:

```math
h=0,01
```

---

### 1. Calcular os pontos

```math
x-h=4-0,01=3,99
```

```math
x=4
```

```math
x+h=4+0,01=4,01
```

---

### 2. Calcular os valores da função

```math
f(3,99)=\ln(3,99)
```

```math
f(4)=\ln(4)
```

```math
f(4,01)=\ln(4,01)
```

---

### 3. Diferença para frente

Fórmula:

```math
f'(x)=\frac{f(x+h)-f(x)}{h}
```

Substituindo:

```math
f'(4)=\frac{f(4+0,01)-f(4)}{0,01}
```

```math
f'(4)=\frac{f(4,01)-f(4)}{0,01}
```

Como `f(x)=ln(x)`:

```math
f'(4)=\frac{\ln(4,01)-\ln(4)}{0,01}
```

---

### 4. Diferença para trás

Fórmula:

```math
f'(x)=\frac{f(x)-f(x-h)}{h}
```

Substituindo:

```math
f'(4)=\frac{f(4)-f(4-0,01)}{0,01}
```

```math
f'(4)=\frac{f(4)-f(3,99)}{0,01}
```

Como `f(x)=ln(x)`:

```math
f'(4)=\frac{\ln(4)-\ln(3,99)}{0,01}
```

---

### 5. Diferença central

Fórmula:

```math
f'(x)=\frac{f(x+h)-f(x-h)}{2h}
```

Substituindo:

```math
f'(4)=\frac{f(4+0,01)-f(4-0,01)}{2\cdot 0,01}
```

```math
f'(4)=\frac{f(4,01)-f(3,99)}{0,02}
```

Como `f(x)=ln(x)`:

```math
f'(4)=\frac{\ln(4,01)-\ln(3,99)}{0,02}
```

---

## Exemplo — Segunda derivada

Calcular a segunda derivada em:

```math
x=1
```

Com:

```math
h=0,1
```

Fórmula:

```math
f''(x)=\frac{f(x+h)-2f(x)+f(x-h)}{h^2}
```

Substituindo:

```math
f''(1)=\frac{f(1+0,1)-2f(1)+f(1-0,1)}{(0,1)^2}
```

```math
f''(1)=\frac{f(1,1)-2f(1)+f(0,9)}{(0,1)^2}
```

Como:

```math
(0,1)^2=0,01
```

Então:

```math
f''(1)=\frac{f(1,1)-2f(1)+f(0,9)}{0,01}
```

---

## Resumo — Derivação Numérica

### Diferença para frente

```math
f'(x)=\frac{f(x+h)-f(x)}{h}
```

Usa quando quero aproximar a derivada usando o ponto atual e o ponto da frente.

---

### Diferença para trás

```math
f'(x)=\frac{f(x)-f(x-h)}{h}
```

Usa quando quero aproximar a derivada usando o ponto atual e o ponto de trás.

---

### Diferença central

```math
f'(x)=\frac{f(x+h)-f(x-h)}{2h}
```

Usa quando tenho um ponto antes e um ponto depois.

Normalmente é o método mais preciso.

---

### Segunda derivada

```math
f''(x)=\frac{f(x+h)-2f(x)+f(x-h)}{h^2}
```

Usa quando a questão pedir a derivada de segunda ordem.

---

### Erro relativo

```math
Erro=\frac{|\text{Valor exato}-\text{Valor aproximado}|}{|\text{Valor exato}|}
```

Em porcentagem:

```math
Erro\%=\frac{|\text{Valor exato}-\text{Valor aproximado}|}{|\text{Valor exato}|}\cdot 100
```

O método mais preciso é aquele que tiver o menor erro.

---

## O que lembrar na prova

- `h` é a distância entre os valores de `x`.
- Na diferença para frente, usa `x` e `x+h`.
- Na diferença para trás, usa `x` e `x-h`.
- Na diferença central, usa `x-h` e `x+h`.
- Na segunda derivada, o denominador é `h²`.
- Se a questão der tabela, usa os valores da tabela.
- Se a questão der função, calcula os valores substituindo na função.
