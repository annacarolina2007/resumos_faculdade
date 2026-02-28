```md
# MATEMÁTICA DISCRETA  
## Lógica Proposicional

Uma **proposição** é uma sentença que assume valor lógico **verdadeiro (V)** ou **falso (F)**. Ela é formada por variáveis proposicionais e conectivos lógicos. As variáveis proposicionais são representadas por letras maiúsculas (A, B, C, etc.).

### Exemplos de proposições:
- Cinco é maior que dois. → **Verdadeiro**
- Rio de Janeiro é a capital do Brasil. → **Falso**

---

## Princípios da Lógica Proposicional

- **Princípio da Identidade:**  
  Uma proposição verdadeira é verdadeira, e uma proposição falsa é falsa.

- **Princípio do Terceiro Excluído:**  
  Uma proposição ou é verdadeira ou é falsa, não existindo terceira possibilidade.

- **Princípio da Não Contradição:**  
  Uma proposição não pode ser verdadeira e falsa ao mesmo tempo.

---

## Combinação de Proposições

É possível combinar proposições simples formando proposições compostas.

Exemplo:  
“Os dinossauros foram extintos” e “Bolas de futebol são redondas” →  
“Os dinossauros foram extintos e bolas de futebol são redondas”.

---

# Conectivos Lógicos

## 1) Conjunção (e) — /\

A conjunção entre duas proposições A e B é representada por:

A /\ B  
Lê-se: “A e B”.

A conjunção é **verdadeira somente quando ambas as proposições são verdadeiras**. Em qualquer outro caso, é falsa.

### Sentido lógico:
Se A e B forem verdadeiras, então A /\ B é verdadeira.

### Exemplos:
- O vestido é azul e curto.
- Hoje fez sol e fez frio.

### Tabela-verdade:

A | B | A/\B  
V | V | V  
V | F | F  
F | V | F  
F | F | F  

---

## 2) Disjunção (ou) — \/

A disjunção entre duas proposições A e B é representada por:

A \/ B  
Lê-se: “A ou B”.

A disjunção é **verdadeira quando pelo menos uma das proposições é verdadeira**.  
Ela é falsa apenas quando ambas são falsas.

### Sentido lógico:
Se A ou B forem verdadeiras (inclusive as duas), então A \/ B é verdadeira.

### Exemplos:
- A blusa é azul ou rosa.
- Eu vou de ônibus ou de van.

### Tabela-verdade:

A | B | A\/B  
V | V | V  
V | F | V  
F | V | V  
F | F | F  

---

## 3) Negação (~)

A negação de uma proposição A é representada por:

~A  
Lê-se: “não A”.

A negação inverte o valor lógico da proposição.

### Sentido lógico:
- Se A for verdadeira, então ~A é falsa.
- Se A for falsa, então ~A é verdadeira.

### Tabela-verdade:

A | ~A  
V | F  
F | V  

---

## 4) Condicional (→)

A proposição condicional entre A e B é representada por:

A → B  
Lê-se: “Se A, então B”.

O condicional é **falso apenas quando A é verdadeiro e B é falso**.  
Nos demais casos, é verdadeiro.

- A é chamado de **antecedente**.
- B é chamado de **consequente**.

### Exemplo:
“Se eu passar no teste, então irei ao cinema sexta.”

- Se passar e for ao cinema → Verdadeiro.
- Se passar e não for ao cinema → Falso.
- Se não passar → a proposição é considerada verdadeira, independentemente de ir ou não ao cinema.

### Tabela-verdade:

A | B | A→B  
V | V | V  
V | F | F  
F | V | V  
F | F | V  

---

## 5) Bicondicional (↔)

A proposição bicondicional entre A e B é representada por:

A ↔ B  
Lê-se: “A se, e somente se, B”.

O bicondicional é **verdadeiro quando A e B possuem o mesmo valor lógico** (ambas verdadeiras ou ambas falsas).  
É falso quando os valores são diferentes.

Ele é equivalente a:  
(A → B) /\ (B → A)

### Tabela-verdade:

A | B | A↔B  
V | V | V  
V | F | F  
F | V | F  
F | F | V  

---

## Tabela-verdade

A tabela-verdade é uma ferramenta que mostra todos os possíveis valores lógicos (V ou F) de uma proposição composta, com base nas proposições simples que a formam.
```
