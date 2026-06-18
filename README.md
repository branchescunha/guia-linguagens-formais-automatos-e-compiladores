# Guia de Linguagens Formais, Autômatos e Compiladores

Este repositório reúne um guia acadêmico completo da disciplina de **Linguagens Formais, Autômatos e Compiladores**, abordando os principais conceitos estudados ao longo do semestre.

O objetivo é organizar, de forma clara e progressiva, os fundamentos teóricos e práticos necessários para compreender como linguagens são definidas, representadas, reconhecidas e processadas por compiladores.

Este material foi desenvolvido como uma espécie de apostila pública, reunindo anotações, exemplos, explicações, exercícios e conexões entre os principais temas da disciplina.

---

## Sumário geral

* [1. Introdução à disciplina](#1-introdução-à-disciplina)
* [2. O que é um compilador](#2-o-que-é-um-compilador)
* [3. Processadores de linguagem](#3-processadores-de-linguagem)
* [4. Etapas gerais de um compilador](#4-etapas-gerais-de-um-compilador)
* [5. Alfabeto](#5-alfabeto)
* [6. Palavras](#6-palavras)
* [7. Linguagens](#7-linguagens)
* [8. Relação entre alfabeto, palavra e linguagem](#8-relação-entre-alfabeto-palavra-e-linguagem)
* [9. Linguagens naturais, formais e de programação](#9-linguagens-naturais-formais-e-de-programação)
* [10. Paradigmas de programação](#10-paradigmas-de-programação)
* [11. Resumo da Parte 1](#11-resumo-da-parte-1)

---

# 1. Introdução à disciplina

A disciplina de **Linguagens Formais, Autômatos e Compiladores** estuda os fundamentos matemáticos e computacionais usados para definir, reconhecer e processar linguagens.

Em ciência da computação, uma linguagem não é apenas algo usado por pessoas para se comunicar. Uma linguagem pode ser vista como um conjunto formal de cadeias de símbolos, construídas a partir de um alfabeto e organizadas segundo regras.

Essas regras permitem responder perguntas como:

* O que é uma palavra válida?
* O que torna uma sentença correta?
* Como uma máquina pode reconhecer uma linguagem?
* Como expressões regulares descrevem padrões?
* Como gramáticas geram linguagens?
* Como um compilador analisa um código-fonte?
* Qual é a diferença entre erro léxico, sintático e semântico?

A disciplina pode ser entendida como uma sequência lógica:

```text
Alfabeto
→ Palavra
→ Linguagem
→ Gramática
→ Autômato
→ Expressão Regular
→ Análise Léxica
→ Análise Sintática
→ Análise Semântica
→ Compilador
```

Essa sequência mostra como saímos de símbolos isolados até chegar ao funcionamento de um compilador.

Um compilador, no fundo, precisa compreender formalmente o código que recebe. Para isso, ele não interpreta o programa de maneira subjetiva. Ele segue regras precisas, baseadas em teoria da computação, linguagens formais, autômatos, expressões regulares e gramáticas.

---

# 2. O que é um compilador

Um **compilador** é um programa responsável por traduzir um código-fonte escrito em uma linguagem de alto nível para uma linguagem de destino, normalmente mais próxima da máquina.

Exemplo:

```text
Código em C
→ Compilador
→ Código objeto / executável
```

Um compilador pode gerar:

* código assembly;
* código objeto;
* código executável;
* código intermediário;
* ou até código em outra linguagem.

Além da tradução, o compilador também identifica erros no programa-fonte.

Esses erros podem ocorrer em diferentes níveis:

```text
Erro léxico      → símbolo ou sequência inválida
Erro sintático   → estrutura gramatical inválida
Erro semântico   → significado inválido
```

Exemplo de erro léxico:

```c
int x = 10 @ 2;
```

Se `@` não fizer parte da linguagem, há um erro léxico.

Exemplo de erro sintático:

```c
if (x > 0 {
    x = 1;
}
```

A estrutura está incompleta, pois falta fechar corretamente os parênteses.

Exemplo de erro semântico:

```c
int x = "texto";
```

A estrutura pode estar sintaticamente correta, mas o significado é inválido, pois uma variável inteira recebe uma string.

---

# 3. Processadores de linguagem

Um **processador de linguagem** é qualquer sistema que recebe como entrada uma linguagem formal e produz como saída outro programa, código, representação ou ação.

Os principais processadores de linguagem são:

| Processador     | Função principal                                                                   |
| --------------- | ---------------------------------------------------------------------------------- |
| Compilador      | Traduz código-fonte para código objeto, executável ou representação equivalente    |
| Interpretador   | Executa instruções diretamente, geralmente em tempo de execução                    |
| Montador        | Traduz código assembly para código de máquina ou código objeto                     |
| Ligador         | Junta arquivos objeto e bibliotecas para formar um executável                      |
| Pré-processador | Processa diretivas antes da compilação                                             |
| Transpilador    | Converte código-fonte de uma linguagem para outra em nível semelhante de abstração |

## 3.1 Compilador

O compilador traduz um programa de uma linguagem para outra, geralmente de alto nível para baixo nível.

Exemplo:

```text
C → assembly → código objeto → executável
```

## 3.2 Interpretador

O interpretador executa o programa diretamente, analisando e executando instruções durante a execução.

Exemplo conceitual:

```text
Código-fonte
→ Interpretador
→ Execução
```

A execução interpretada pode gerar overhead, pois parte do processamento ocorre em tempo de execução.

## 3.3 Montador

O montador, ou assembler, traduz código em linguagem de montagem para código de máquina ou código objeto.

Exemplo:

```text
Assembly → Código objeto
```

Ele não traduz assembly para linguagem de alto nível. Essa é uma confusão comum.

## 3.4 Ligador

O ligador, ou linker, junta arquivos objeto e bibliotecas para formar o executável final.

Exemplo:

```text
arquivo1.o + arquivo2.o + bibliotecas
→ executável
```

## 3.5 Pré-processador

O pré-processador atua antes da compilação.

Em C, por exemplo, ele processa diretivas como:

```c
#include <stdio.h>
#define PI 3.14
```

Ele pode:

* incluir arquivos;
* expandir macros;
* remover ou processar diretivas;
* preparar o código para o compilador.

## 3.6 Transpilador

O transpilador converte código-fonte de uma linguagem para outra em nível semelhante de abstração.

Exemplos:

```text
TypeScript → JavaScript
JSX → JavaScript
JavaScript moderno → JavaScript antigo
```

Ele é diferente de um compilador tradicional porque normalmente traduz entre linguagens de alto nível.

---

# 4. Etapas gerais de um compilador

Um compilador moderno pode ser dividido em duas grandes partes:

```text
Front-end  → análise do código-fonte
Back-end   → geração e otimização do código final
```

## 4.1 Front-end

O front-end é responsável por analisar o código-fonte.

As principais etapas são:

```text
Análise léxica
→ Análise sintática
→ Análise semântica
```

## 4.2 Back-end

O back-end é responsável pela geração e otimização do código.

As principais etapas são:

```text
Geração de código intermediário
→ Otimização
→ Geração de código final
```

## 4.3 Fluxo geral

```text
Código-fonte
→ Analisador léxico
→ Tokens
→ Analisador sintático
→ Árvore sintática
→ Analisador semântico
→ Código validado semanticamente
→ Código intermediário
→ Otimização
→ Código final
```

Cada etapa recebe uma representação do programa e produz outra representação mais estruturada.

---

# 5. Alfabeto

Um **alfabeto** é um conjunto finito e não vazio de símbolos.

Normalmente, representamos um alfabeto por:

```text
Σ
```

Exemplos:

```text
Σ = {0, 1}
Σ = {a, b, c}
Σ = {A, B, C, ..., Z}
Σ = {A, T, C, G}
```

## 5.1 Características de um alfabeto

Para ser considerado um alfabeto, o conjunto deve possuir algumas características:

| Característica                     | Explicação                                      |
| ---------------------------------- | ----------------------------------------------- |
| Finitude                           | Deve possuir uma quantidade finita de símbolos  |
| Não vazio                          | Deve conter pelo menos um símbolo               |
| Atomicidade                        | Cada símbolo é tratado como unidade indivisível |
| Unicidade                          | Não há repetição de símbolos no conjunto        |
| Ausência de significado intrínseco | O símbolo não precisa ter significado sozinho   |

## 5.2 Exemplos válidos

```text
Σ = {0, 1}
```

É um alfabeto válido porque possui dois símbolos, é finito e não é vazio.

```text
Σ = {a, b, c}
```

Também é válido.

```text
Σ = {#, @, $}
```

Também é válido. Símbolos especiais podem fazer parte de alfabetos.

## 5.3 Exemplos inválidos

```text
Σ = {}
```

Não é um alfabeto válido, pois é vazio.

```text
Σ = {a, b, a}
```

Como conjunto, a repetição não faz sentido. O correto seria `{a, b}`. Ao escrever símbolos repetidos, há erro na representação.

## 5.4 Alfabeto em computação

Em linguagens de programação, o alfabeto pode incluir:

* letras;
* dígitos;
* operadores;
* delimitadores;
* símbolos especiais;
* caracteres de controle;
* espaços em branco.

Por exemplo, em C, fazem parte do universo léxico:

```text
a b c ... z
A B C ... Z
0 1 2 ... 9
+ - * / = < > ! &
( ) { } [ ] ; , .
```

Esses símbolos são combinados para formar palavras, lexemas, tokens e estruturas mais complexas.

---

# 6. Palavras

Uma **palavra**, também chamada de cadeia ou string, é uma sequência finita de símbolos pertencentes a um alfabeto.

Se:

```text
Σ = {0, 1}
```

então são palavras sobre `Σ`:

```text
0
1
00
01
10
11
101
0011
```

## 6.1 Palavra vazia

A palavra vazia é a palavra que não possui símbolos.

Ela pode ser representada por:

```text
λ
```

ou:

```text
ε
```

Seu comprimento é zero:

```text
|λ| = 0
```

A palavra vazia é muito importante porque aparece em:

* fecho de Kleene;
* gramáticas;
* autômatos;
* linguagens formais;
* derivações;
* produções vazias.

## 6.2 Diferença entre `λ`, `{λ}` e `∅`

Esses três símbolos costumam gerar confusão.

| Símbolo | Significado                          |
| ------- | ------------------------------------ |
| `λ`     | Palavra vazia                        |
| `{λ}`   | Linguagem que contém a palavra vazia |
| `∅`     | Linguagem vazia                      |

Portanto:

```text
λ ≠ {λ}
{λ} ≠ ∅
```

Explicando:

```text
λ
```

é uma palavra.

```text
{λ}
```

é um conjunto com uma palavra.

```text
∅
```

é um conjunto sem palavra alguma.

## 6.3 Comprimento de uma palavra

O comprimento de uma palavra `w` é representado por:

```text
|w|
```

Exemplos:

```text
|abba| = 4
|001| = 3
|λ| = 0
```

## 6.4 Concatenação de palavras

A concatenação junta duas palavras.

Se:

```text
x = 001
y = 101
```

então:

```text
xy = 001101
yx = 101001
```

Em geral:

```text
xy ≠ yx
```

Logo, a concatenação não é comutativa.

## 6.5 Propriedades da concatenação

A concatenação é associativa:

```text
x(yz) = (xy)z
```

A palavra vazia é elemento neutro:

```text
λx = xλ = x
```

## 6.6 Potência de palavras

Podemos repetir uma palavra várias vezes.

Se:

```text
w = ab
```

então:

```text
w⁰ = λ
w¹ = ab
w² = abab
w³ = ababab
```

Por definição:

```text
w⁰ = λ
```

## 6.7 Reverso de uma palavra

O reverso de uma palavra `w` é representado por:

```text
wᴿ
```

Exemplos:

```text
(abc)ᴿ = cba
(001)ᴿ = 100
(λ)ᴿ = λ
```

---

# 7. Linguagens

Uma **linguagem** é um conjunto de palavras formadas sobre um alfabeto.

Se:

```text
Σ = {0, 1}
```

uma linguagem possível é:

```text
L = {0, 01, 10}
```

Outra linguagem possível:

```text
L = {w ∈ {0,1}* | w termina com 1}
```

Essa linguagem contém todas as palavras binárias que terminam com `1`.

Exemplos:

```text
1
01
101
111
0001
```

Não pertencem:

```text
0
10
100
000
```

## 7.1 Linguagem como subconjunto de `Σ*`

O conjunto `Σ*` representa todas as palavras possíveis sobre o alfabeto `Σ`.

Se:

```text
Σ = {0, 1}
```

então:

```text
Σ* = {λ, 0, 1, 00, 01, 10, 11, 000, ...}
```

Uma linguagem `L` sobre `Σ` é qualquer subconjunto de `Σ*`.

```text
L ⊆ Σ*
```

## 7.2 Linguagem finita e infinita

Uma linguagem pode ser finita.

Exemplo:

```text
L = {a, ab, bba}
```

Ou infinita.

Exemplo:

```text
L = {aⁿ | n ≥ 0}
```

Essa linguagem contém:

```text
λ
a
aa
aaa
aaaa
...
```

## 7.3 Linguagem vazia

A linguagem vazia não contém palavras.

```text
L = ∅
```

Ela é diferente de `{λ}`.

```text
∅ ≠ {λ}
```

---

# 8. Relação entre alfabeto, palavra e linguagem

A relação pode ser vista assim:

```text
Alfabeto  → conjunto de símbolos
Palavra   → sequência de símbolos
Linguagem → conjunto de palavras
```

Exemplo completo:

```text
Σ = {0, 1}
```

Símbolos:

```text
0
1
```

Palavras:

```text
0
1
01
10
101
```

Linguagem:

```text
L = {1, 01, 101, 111}
```

Essa linguagem pode representar, por exemplo, algumas cadeias binárias que terminam em `1`.

---

# 9. Linguagens naturais, formais e de programação

## 9.1 Linguagens naturais

São linguagens usadas por seres humanos.

Exemplos:

```text
Português
Inglês
Espanhol
Francês
```

Elas são ambíguas, flexíveis e dependentes de contexto.

Exemplo:

```text
Eu vi o homem com o telescópio.
```

Essa frase pode gerar ambiguidade:

* eu usei o telescópio para ver o homem;
* o homem estava com o telescópio.

## 9.2 Linguagens formais

São linguagens definidas matematicamente por regras precisas.

Exemplos:

```text
Expressões regulares
Gramáticas formais
Linguagens de programação
```

Nas linguagens formais, a estrutura deve ser precisa e sem ambiguidade indesejada.

## 9.3 Linguagens de programação

Linguagens de programação são linguagens formais usadas para escrever instruções executáveis por computadores.

Exemplos:

```text
C
Pascal
Java
Python
JavaScript
Rust
Go
```

Uma linguagem de programação define:

* alfabeto;
* tokens;
* sintaxe;
* semântica;
* regras de escopo;
* tipos;
* comandos válidos;
* expressões válidas.

---

# 10. Paradigmas de programação

Um paradigma de programação é um modelo ou estilo de construção de programas.

Ele define como o programador organiza o raciocínio e estrutura soluções computacionais.

## 10.1 Paradigma imperativo

O programa é visto como uma sequência de instruções que alteram o estado da máquina.

Exemplos:

```text
C
Pascal
```

Exemplo:

```c
int x = 0;
x = x + 1;
```

O foco está em comandos, variáveis e mudanças de estado.

## 10.2 Paradigma declarativo

O programador descreve o que deseja obter, e não necessariamente como executar passo a passo.

Exemplos:

```text
SQL
Prolog
```

Exemplo em SQL:

```sql
SELECT nome FROM alunos WHERE nota >= 7;
```

## 10.3 Paradigma funcional

Baseia-se em funções matemáticas, evitando estado mutável sempre que possível.

Exemplos:

```text
Haskell
Lisp
F#
```

## 10.4 Paradigma orientado a objetos

Organiza o programa em objetos, classes, atributos e métodos.

Exemplos:

```text
Java
C++
Python
Ruby
```

## 10.5 Paradigma lógico

Baseia-se em fatos e regras lógicas.

Exemplo:

```text
Prolog
```

## 10.6 Paradigma concorrente/paralelo

Envolve execução simultânea de tarefas.

Exemplos:

```text
Go
Erlang
Rust
```

---

# 11. Resumo da Parte 1

Esta primeira parte apresentou os fundamentos iniciais da disciplina.

Os conceitos principais são:

```text
Compilador
→ traduz e valida código-fonte

Alfabeto
→ conjunto finito e não vazio de símbolos

Palavra
→ sequência finita de símbolos

Linguagem
→ conjunto de palavras

Linguagem formal
→ linguagem definida por regras matemáticas

Linguagem de programação
→ linguagem formal usada para escrever programas

Processadores de linguagem
→ compiladores, interpretadores, montadores, ligadores, pré-processadores e transpiladores
```

A base teórica pode ser resumida assim:

```text
Símbolos formam palavras.
Palavras formam linguagens.
Linguagens são descritas por regras.
Compiladores processam linguagens formais.
```

Esses conceitos serão usados nas próximas partes para estudar:

* operações com linguagens;
* autômatos finitos;
* expressões regulares;
* gramáticas;
* análise léxica;
* análise sintática;
* análise semântica;
* exercícios e provas comentadas.

---

# 12. Operações com linguagens

Depois de compreender alfabeto, palavra e linguagem, o próximo passo é estudar as operações que podem ser realizadas sobre linguagens.

Como linguagens são conjuntos de palavras, muitas operações seguem a mesma lógica da teoria dos conjuntos.

Seja:

```text
L₁ = {a, ab, bba}
L₂ = {b, ab, aa}
```

As operações mais importantes são:

```text
União
Interseção
Diferença
Concatenação
Potência
Fecho de Kleene
Fecho positivo
Reverso
Complemento
```

Essas operações são fundamentais porque aparecem tanto na teoria formal quanto na construção de analisadores, expressões regulares e autômatos.

---

## 12.1 União de linguagens

A união de duas linguagens reúne todas as palavras que pertencem a pelo menos uma das linguagens.

Representação:

```text
L₁ ∪ L₂
```

Definição:

```text
L₁ ∪ L₂ = {w | w ∈ L₁ ou w ∈ L₂}
```

Exemplo:

```text
L₁ = {a, ab, bba}
L₂ = {b, ab, aa}
```

Então:

```text
L₁ ∪ L₂ = {a, ab, bba, b, aa}
```

O elemento `ab` aparece nas duas linguagens, mas no resultado aparece apenas uma vez, pois conjuntos não possuem repetição.

### Interpretação

A união representa uma linguagem que aceita palavras pertencentes a qualquer uma das linguagens originais.

Se uma palavra está em `L₁`, ela pertence à união.

Se uma palavra está em `L₂`, ela também pertence à união.

Se uma palavra está nas duas, continua pertencendo à união.

---

## 12.2 Interseção de linguagens

A interseção de duas linguagens mantém apenas as palavras que pertencem simultaneamente às duas linguagens.

Representação:

```text
L₁ ∩ L₂
```

Definição:

```text
L₁ ∩ L₂ = {w | w ∈ L₁ e w ∈ L₂}
```

Exemplo:

```text
L₁ = {a, ab, bba}
L₂ = {b, ab, aa}
```

A única palavra comum entre `L₁` e `L₂` é:

```text
ab
```

Logo:

```text
L₁ ∩ L₂ = {ab}
```

### Interpretação

A interseção representa uma linguagem mais restrita, formada apenas pelas palavras aceitas pelas duas linguagens ao mesmo tempo.

---

## 12.3 Diferença de linguagens

A diferença entre linguagens mantém as palavras que pertencem à primeira linguagem, mas não pertencem à segunda.

Representação:

```text
L₁ - L₂
```

Definição:

```text
L₁ - L₂ = {w | w ∈ L₁ e w ∉ L₂}
```

Exemplo:

```text
L₁ = {a, ab, bba}
L₂ = {b, ab, aa}
```

A palavra `ab` aparece nas duas, então deve ser removida.

Logo:

```text
L₁ - L₂ = {a, bba}
```

### Atenção

A diferença não é comutativa.

Em geral:

```text
L₁ - L₂ ≠ L₂ - L₁
```

No exemplo:

```text
L₁ - L₂ = {a, bba}
L₂ - L₁ = {b, aa}
```

---

## 12.4 Cardinalidade de uma linguagem finita

A cardinalidade indica a quantidade de palavras distintas em uma linguagem.

Representação:

```text
|L|
```

Exemplo:

```text
L = {a, ab, bba, b, aa}
```

Então:

```text
|L| = 5
```

Se houver palavras repetidas na escrita, elas devem ser contadas apenas uma vez.

Exemplo:

```text
L = {a, b, a, ab}
```

Como conjunto, isso equivale a:

```text
L = {a, b, ab}
```

Logo:

```text
|L| = 3
```

---

## 12.5 Concatenação de linguagens

A concatenação de duas linguagens é formada pela concatenação de cada palavra da primeira linguagem com cada palavra da segunda.

Representação:

```text
L₁L₂
```

Definição:

```text
L₁L₂ = {xy | x ∈ L₁ e y ∈ L₂}
```

Exemplo:

```text
L₁ = {a, b}
L₂ = {0, 1}
```

Concatenações possíveis:

```text
a · 0 = a0
a · 1 = a1
b · 0 = b0
b · 1 = b1
```

Logo:

```text
L₁L₂ = {a0, a1, b0, b1}
```

### Ordem importa

Em geral:

```text
L₁L₂ ≠ L₂L₁
```

Porque:

```text
L₂L₁ = {0a, 0b, 1a, 1b}
```

enquanto:

```text
L₁L₂ = {a0, a1, b0, b1}
```

---

## 12.6 Potência de linguagens

A potência de uma linguagem representa concatenações repetidas dela mesma.

```text
L² = LL
L³ = LLL
L⁴ = LLLL
```

Por definição:

```text
L⁰ = {λ}
```

A potência zero de qualquer linguagem é a linguagem que contém a palavra vazia.

### Exemplo

Se:

```text
L = {01, 1, 0}
```

então:

```text
L² = LL
```

Devemos concatenar cada palavra de `L` com cada palavra de `L`.

```text
01 · 01 = 0101
01 · 1  = 011
01 · 0  = 010

1 · 01  = 101
1 · 1   = 11
1 · 0   = 10

0 · 01  = 001
0 · 1   = 01
0 · 0   = 00
```

Portanto:

```text
L² = {
  0101,
  011,
  010,
  101,
  11,
  10,
  001,
  01,
  00
}
```

---

## 12.7 Fecho de Kleene

O fecho de Kleene de uma linguagem representa todas as concatenações possíveis de zero ou mais palavras da linguagem.

Representação:

```text
L*
```

Definição:

```text
L* = L⁰ ∪ L¹ ∪ L² ∪ L³ ∪ ...
```

Como:

```text
L⁰ = {λ}
```

então:

```text
λ ∈ L*
```

sempre.

### Exemplo

Se:

```text
L = {a}
```

então:

```text
L* = {λ, a, aa, aaa, aaaa, ...}
```

Se:

```text
L = {ab}
```

então:

```text
L* = {λ, ab, abab, ababab, ...}
```

---

## 12.8 Fecho positivo

O fecho positivo representa uma ou mais concatenações de palavras da linguagem.

Representação:

```text
L+
```

Definição:

```text
L+ = L¹ ∪ L² ∪ L³ ∪ ...
```

A diferença para `L*` é que `L+` não inclui obrigatoriamente `λ`.

```text
L* = zero ou mais repetições
L+ = uma ou mais repetições
```

Exemplo:

```text
L = {a}
```

Então:

```text
L* = {λ, a, aa, aaa, ...}
L+ = {a, aa, aaa, ...}
```

---

## 12.9 Reverso de linguagens

O reverso de uma linguagem é a linguagem formada pelos reversos de todas as palavras da linguagem original.

Representação:

```text
Lᴿ
```

Definição:

```text
Lᴿ = {wᴿ | w ∈ L}
```

Exemplo:

```text
L = {a, ab, bba}
```

Reversos:

```text
aᴿ = a
(ab)ᴿ = ba
(bba)ᴿ = abb
```

Logo:

```text
Lᴿ = {a, ba, abb}
```

---

## 12.10 Complemento de linguagens

O complemento de uma linguagem contém todas as palavras do universo que não pertencem à linguagem.

Representação:

```text
Lᶜ
```

ou:

```text
Σ* - L
```

Definição:

```text
Lᶜ = {w ∈ Σ* | w ∉ L}
```

Exemplo:

```text
Σ = {0, 1}
L = {w ∈ Σ* | w termina com 1}
```

Então o complemento é:

```text
Lᶜ = {w ∈ Σ* | w não termina com 1}
```

Ou seja, palavras binárias que terminam em `0` e, dependendo da definição, também a palavra vazia.

---

# 13. Exercícios fundamentais com linguagens

## 13.1 Exemplo 1 — União, interseção e diferença

Dadas as linguagens:

```text
L₁ = {a, ab, bba}
L₂ = {b, ab, aa}
```

### Interseção

A interseção contém apenas os elementos comuns:

```text
L₁ ∩ L₂ = {ab}
```

### União

A união contém todos os elementos distintos:

```text
L₁ ∪ L₂ = {a, ab, bba, b, aa}
```

### Cardinalidade

```text
|L₁ ∪ L₂| = 5
```

### Diferença

```text
L₁ - L₂ = {a, bba}
```

---

## 13.2 Exemplo 2 — Operações compostas

Sejam:

```text
L₁ = {0, 01, 10}
L₂ = {1, 01, 11}
L₃ = {00, 01, 10}
```

Calcule:

```text
(L₁ ∩ L₂) ∪ L₃
```

Primeiro:

```text
L₁ ∩ L₂ = {01}
```

Agora:

```text
{01} ∪ {00, 01, 10}
```

Resultado:

```text
(L₁ ∩ L₂) ∪ L₃ = {00, 01, 10}
```

Agora calcule:

```text
(L₁ ∪ L₃) - L₂
```

Primeiro:

```text
L₁ ∪ L₃ = {0, 01, 10, 00}
```

Agora retiramos os elementos que também estão em `L₂`.

```text
L₂ = {1, 01, 11}
```

O único elemento comum é:

```text
01
```

Logo:

```text
(L₁ ∪ L₃) - L₂ = {0, 10, 00}
```

A união das três linguagens é:

```text
L₁ ∪ L₂ ∪ L₃ = {0, 01, 10, 1, 11, 00}
```

Portanto:

```text
|L₁ ∪ L₂ ∪ L₃| = 6
```

A palavra que pertence às três linguagens é:

```text
01
```

---

## 13.3 Exemplo 3 — Potência de linguagem

Se:

```text
L = {01, 1, 0}
```

então:

```text
L² = {
  0101,
  011,
  010,
  101,
  11,
  10,
  001,
  01,
  00
}
```

Três palavras que pertencem a `L*`, mas não pertencem a `L²`:

```text
λ
1
0
```

Essas palavras pertencem a `L*` porque:

```text
λ ∈ L⁰
1 ∈ L¹
0 ∈ L¹
```

Mas não estão no conjunto calculado de `L²`.

### Existe palavra em `L³` que também esteja em `L²`?

Sim.

Exemplo:

```text
0101
```

Porque:

```text
0101 = 01 · 01
```

Logo:

```text
0101 ∈ L²
```

Mas também:

```text
0101 = 0 · 1 · 01
```

Logo:

```text
0101 ∈ L³
```

Portanto:

```text
0101 ∈ L² ∩ L³
```

Isso acontece porque as palavras de `L` possuem tamanhos diferentes, permitindo decomposições diferentes da mesma cadeia.

---

# 14. Linguagens definidas recursivamente

Algumas linguagens podem ser definidas por regras recursivas.

Exemplo:

```text
λ ∈ L

Se x, y ∈ L, então xy ∈ L

Se x ∈ L, então (x) ∈ L
```

Essa linguagem representa cadeias de parênteses corretamente balanceados.

---

## 14.1 Parênteses balanceados

A linguagem dos parênteses balanceados contém cadeias como:

```text
λ
()
()()
(())
(()())
((()))
```

E não contém cadeias como:

```text
(
)
)(
(()
())
```

---

## 14.2 Justificativa intuitiva

A regra:

```text
λ ∈ L
```

diz que a cadeia vazia é balanceada.

A regra:

```text
se x, y ∈ L, então xy ∈ L
```

diz que a concatenação de duas cadeias balanceadas também é balanceada.

A regra:

```text
se x ∈ L, então (x) ∈ L
```

diz que, se uma cadeia é balanceada, então colocá-la dentro de um novo par de parênteses também gera uma cadeia balanceada.

---

## 14.3 Exemplo de derivação

A palavra:

```text
(()())
```

pertence à linguagem.

Podemos justificar assim:

```text
λ ∈ L
```

Logo:

```text
() ∈ L
```

Como `()` e `()` pertencem a `L`, então:

```text
()() ∈ L
```

Como `()()` pertence a `L`, então:

```text
(()()) ∈ L
```

Derivação resumida:

```text
λ
→ ()
→ ()()
→ (()())
```

---

# 15. Autômatos finitos

Um autômato finito é uma máquina abstrata usada para reconhecer linguagens.

Ele possui uma quantidade finita de estados e processa uma palavra símbolo por símbolo.

Ao final da leitura, ele aceita ou rejeita a palavra.

---

## 15.1 Definição formal

Um autômato finito é definido por uma quíntupla:

```text
M = (Q, Σ, δ, q₀, F)
```

Onde:

```text
Q  = conjunto finito de estados
Σ  = alfabeto de entrada
δ  = função de transição
q₀ = estado inicial
F  = conjunto de estados finais
```

---

## 15.2 Estados

Estados representam situações possíveis da máquina durante a leitura da entrada.

Exemplo:

Em um autômato que reconhece cadeias binárias terminadas em `1`, podemos ter:

```text
q0 → último símbolo lido não é 1
q1 → último símbolo lido é 1
```

O estado armazena uma informação mínima sobre o passado da leitura.

Autômatos finitos possuem memória limitada. Eles não armazenam toda a palavra lida, apenas o estado atual.

---

## 15.3 Alfabeto

O alfabeto `Σ` representa os símbolos que o autômato pode ler.

Exemplo:

```text
Σ = {0, 1}
```

O autômato só deve receber símbolos pertencentes ao alfabeto.

Se aparecer um símbolo fora do alfabeto, a palavra deve ser rejeitada.

---

## 15.4 Função de transição

A função de transição determina para qual estado o autômato vai ao ler determinado símbolo.

Representação:

```text
δ(q, a) = p
```

Interpretação:

```text
Se o autômato está no estado q e lê o símbolo a, ele vai para o estado p.
```

Exemplo:

```text
δ(q0, 1) = q1
```

Significa:

```text
Estando em q0, ao ler 1, vá para q1.
```

---

## 15.5 Estado inicial

O estado inicial é o estado onde o processamento começa.

Representação:

```text
q₀
```

Em diagramas, o estado inicial é indicado por uma seta que vem de fora do autômato.

---

## 15.6 Estados finais

Estados finais, ou estados de aceitação, são os estados nos quais a palavra é aceita ao final da leitura.

Representação:

```text
F
```

Em diagramas, estados finais são representados por círculo duplo.

---

## 15.7 Processamento de uma palavra

O funcionamento de um autômato pode ser descrito assim:

```text
1. Começa no estado inicial.
2. Lê o primeiro símbolo.
3. Aplica a função de transição.
4. Vai para o próximo estado.
5. Repete o processo até o fim da palavra.
6. Se terminar em estado final, aceita.
7. Caso contrário, rejeita.
```

---

## 15.8 Exemplo completo: cadeias que terminam em 1

Considere o autômato:

```text
Q = {q0, q1}
Σ = {0, 1}
q₀ = q0
F = {q1}
```

Transições:

```text
δ(q0, 0) = q0
δ(q0, 1) = q1
δ(q1, 0) = q0
δ(q1, 1) = q1
```

### Interpretação

O estado `q0` representa que a palavra lida até o momento não termina em `1`.

O estado `q1` representa que a palavra lida até o momento termina em `1`.

Como `q1` é final, a palavra será aceita se terminar com `1`.

### Exemplos aceitos

```text
1
01
101
111
0001
```

### Exemplos rejeitados

```text
0
10
100
000
```

### Linguagem reconhecida

```text
L = {w ∈ {0,1}* | w termina com 1}
```

### Expressão regular equivalente

```text
[01]*1
```

---

# 16. Autômato finito determinístico

Um autômato finito determinístico, ou AFD, é aquele em que cada estado possui, para cada símbolo do alfabeto, no máximo uma transição possível.

Formalmente:

```text
δ: Q × Σ → Q
```

Isso significa que, para cada par:

```text
(estado, símbolo)
```

existe um único próximo estado.

---

## 16.1 Exemplo de determinismo

Se:

```text
δ(q0, 0) = q0
```

então, a partir de `q0`, lendo `0`, o autômato só pode ir para `q0`.

Não pode haver simultaneamente:

```text
δ(q0, 0) = q1
δ(q0, 0) = q2
```

porque isso criaria dúvida sobre qual caminho seguir.

---

## 16.2 Tabela de transição

Autômatos também podem ser representados por tabela.

Exemplo:

| Estado | Entrada 0 | Entrada 1 |
| ------ | --------- | --------- |
| `q0`   | `q0`      | `q1`      |
| `q1`   | `q0`      | `q1`      |

Essa tabela representa o autômato das cadeias que terminam em `1`.

---

# 17. Autômato finito não determinístico

Um autômato finito não determinístico, ou AFND, permite mais de uma possibilidade de transição para o mesmo estado e símbolo.

Formalmente:

```text
δ: Q × Σ → P(Q)
```

Ou seja, a função de transição pode retornar um conjunto de estados.

---

## 17.1 Exemplo de não determinismo

Se um autômato possui:

```text
δ(q0, a) = {q1, q2}
```

então, ao estar em `q0` e ler `a`, ele pode ir para `q1` ou para `q2`.

Em um diagrama, isso aparece como duas setas saindo do mesmo estado com o mesmo símbolo.

```text
q0 --a--> q1
q0 --a--> q2
```

---

## 17.2 Aceitação em AFND

Uma palavra é aceita por um AFND se existir pelo menos um caminho que leve a um estado final.

Mesmo que alguns caminhos rejeitem, basta um caminho aceitar.

---

## 17.3 Diferença entre AFD e AFND

| Característica        | AFD                            | AFND                                  |
| --------------------- | ------------------------------ | ------------------------------------- |
| Transição por símbolo | Única                          | Pode haver várias                     |
| Caminho de execução   | Único                          | Pode haver vários                     |
| Aceitação             | Termina em estado final        | Algum caminho termina em estado final |
| Poder expressivo      | Reconhece linguagens regulares | Também reconhece linguagens regulares |

AFDs e AFNDs reconhecem a mesma classe de linguagens: as linguagens regulares.

---

# 18. Estados especiais

## 18.1 Estado inicial

O estado inicial é onde o autômato começa.

Em Graphviz, pode ser representado por:

```dot
inicio [shape=point];
inicio -> q0;
```

---

## 18.2 Estado final

O estado final representa aceitação.

Em Graphviz:

```dot
q1 [shape=doublecircle];
```

---

## 18.3 Estado morto

O estado morto representa uma situação sem possibilidade de aceitação.

Se o autômato recebe um símbolo inválido ou uma transição inexistente, pode ir para o estado morto.

Exemplo conceitual:

```text
δ(q, símbolo_inválido) = DEAD
```

Uma vez no estado morto, o autômato geralmente permanece nele.

```text
δ(DEAD, a) = DEAD
δ(DEAD, b) = DEAD
```

---

# 19. Implementação de autômatos em C

Autômatos finitos podem ser implementados em C usando estados representados por números ou por `enum`.

## 19.1 Implementação com inteiros

Exemplo: autômato que aceita cadeias binárias terminadas em `1`.

```c
int automato(const char *entrada)
{
    int estado = 0;

    for (int i = 0; entrada[i] != '\0'; i++)
    {
        char c = entrada[i];

        if (c == '0')
            estado = 0;
        else if (c == '1')
            estado = 1;
        else
            return 0;
    }

    return estado == 1;
}
```

Interpretação:

```text
estado 0 → última leitura não termina em 1
estado 1 → última leitura termina em 1
```

Se, no final, `estado == 1`, a palavra é aceita.

---

## 19.2 Implementação com `enum`

Uma forma mais organizada é representar estados usando `enum`.

```c
typedef enum
{
    Q0,
    Q1,
    DEAD
} State;
```

A função de transição pode ser separada:

```c
State transition(State s, char x)
{
    switch (s)
    {
    case Q0:
        if (x == '0')
            return Q0;
        if (x == '1')
            return Q1;
        break;

    case Q1:
        if (x == '0')
            return Q0;
        if (x == '1')
            return Q1;
        break;

    default:
        break;
    }

    return DEAD;
}
```

A função principal verifica se o estado final foi atingido:

```c
int automato(const char *entrada)
{
    State s = Q0;

    for (int i = 0; entrada[i] != '\0'; i++)
    {
        s = transition(s, entrada[i]);

        if (s == DEAD)
            return 0;
    }

    return s == Q1;
}
```

---

## 19.3 Vantagens da função de transição separada

Separar a função de transição deixa o código mais próximo da definição formal do autômato.

A definição formal:

```text
δ(q, a) = p
```

vira no código:

```c
State transition(State s, char x)
```

Isso torna a implementação mais clara, modular e fácil de testar.

---

## 19.4 Autômato para valores numéricos

Um exemplo mais avançado é um autômato para reconhecer valores numéricos, como:

```text
123
-45
2E10
-7
3.14
1.5E-2
```

Esse tipo de autômato possui estados para:

```text
sinal
parte inteira
ponto decimal
parte fracionária
expoente
sinal do expoente
dígitos do expoente
```

Estados finais representam formas completas e válidas de números.

Exemplo de estados:

```text
E0 → início
E1 → sinal inicial
E2 → ponto decimal inicial
E3 → parte inteira
E4 → parte decimal
E5 → expoente
E6 → sinal do expoente
E7 → dígitos do expoente
DEAD → erro
```

Estados finais possíveis:

```text
E3
E4
E7
```

Porque representam, respectivamente:

```text
número inteiro
número decimal
número com expoente
```

---

# 20. Graphviz

Graphviz é uma ferramenta para representar grafos usando a linguagem DOT.

Na disciplina, ele pode ser usado para desenhar autômatos finitos.

---

## 20.1 Estrutura básica de um arquivo DOT

Exemplo:

```dot
digraph automato_abc {
    rankdir = LR;

    node [shape = circle];

    qi [shape = point];
    q0 [label = "q0"];
    q1 [label = "q1"];
    q2 [label = "q2"];
    q3 [label = "q3", shape = doublecircle];

    qi -> q0;
    q0 -> q1 [label = "a"];
    q1 -> q2 [label = "b"];
    q2 -> q3 [label = "c"];
}
```

---

## 20.2 Explicação do código

```dot
digraph automato_abc
```

Cria um grafo direcionado.

```dot
rankdir = LR;
```

Organiza o desenho da esquerda para a direita.

```dot
node [shape = circle];
```

Define o formato padrão dos nós como círculo.

```dot
qi [shape = point];
```

Cria um ponto inicial artificial.

```dot
q3 [shape = doublecircle];
```

Define `q3` como estado final.

```dot
q0 -> q1 [label = "a"];
```

Cria uma transição de `q0` para `q1` lendo `a`.

---

## 20.3 Gerando imagem com Graphviz

Para gerar uma imagem PNG:

```bash
dot -Tpng automato.dot -o automato.png
```

Para gerar JPG:

```bash
dot -Tjpg automato.dot -o automato.jpg
```

Para gerar SVG:

```bash
dot -Tsvg automato.dot -o automato.svg
```

---

## 20.4 Exemplo: autômato para `abc`

Expressão reconhecida:

```text
abc
```

Autômato:

```dot
digraph automato_abc {
    rankdir = LR;
    node [shape = circle, fontsize = 18];

    qi [shape = point];

    q0 [label = "q0"];
    q1 [label = "q1"];
    q2 [label = "q2"];
    q3 [label = "q3", shape = doublecircle];

    qi -> q0;
    q0 -> q1 [label = "a"];
    q1 -> q2 [label = "b"];
    q2 -> q3 [label = "c"];
}
```

Linguagem reconhecida:

```text
L = {abc}
```

---

## 20.5 Exemplo: autômato para `ab*`

Expressão:

```text
ab*
```

Interpretação:

```text
a seguido de zero ou mais b
```

Autômato:

```dot
digraph automato_ab {
    rankdir = LR;
    node [shape = circle, fontsize = 18];

    qi [shape = point];

    q0 [label = "q0"];
    q1 [label = "q1", shape = doublecircle];

    qi -> q0;
    q0 -> q1 [label = "a"];
    q1 -> q1 [label = "b"];
}
```

Aceita:

```text
a
ab
abb
abbb
```

Rejeita:

```text
b
ba
aa
```

---

## 20.6 Exemplo: autômato para `(ab)*`

Expressão:

```text
(ab)*
```

Interpretação:

```text
zero ou mais repetições do bloco ab
```

Autômato:

```dot
digraph automato_ab_estrela {
    rankdir = LR;
    node [shape = circle, fontsize = 18];

    qi [shape = point];

    q0 [label = "q0", shape = doublecircle];
    q1 [label = "q1"];

    qi -> q0;
    q0 -> q1 [label = "a"];
    q1 -> q0 [label = "b"];
}
```

Aceita:

```text
λ
ab
abab
ababab
```

Rejeita:

```text
a
b
aba
abb
```

---

## 20.7 Exemplo: autômato para cadeias terminadas em `1`

Expressão:

```text
[01]*1
```

Autômato:

```dot
digraph termina_com_1 {
    rankdir = LR;
    node [shape = circle, fontsize = 18];

    qi [shape = point];

    q0 [label = "q0"];
    q1 [label = "q1", shape = doublecircle];

    qi -> q0;

    q0 -> q0 [label = "0"];
    q0 -> q1 [label = "1"];

    q1 -> q0 [label = "0"];
    q1 -> q1 [label = "1"];
}
```

---

# 21. Relação entre linguagens, autômatos e implementação

A teoria se conecta diretamente à prática.

```text
Linguagem
→ conjunto de palavras válidas

Autômato
→ reconhece se uma palavra pertence à linguagem

Função em C
→ implementa a função de transição do autômato

Graphviz
→ desenha visualmente o autômato
```

Exemplo:

```text
L = {w ∈ {0,1}* | w termina com 1}
```

Essa linguagem pode ser representada por:

```text
Regex: [01]*1
Autômato: dois estados controlando o último símbolo
Código C: função que atualiza o estado a cada caractere
Graphviz: diagrama visual dos estados e transições
```

Assim, o mesmo problema pode ser descrito de várias formas equivalentes:

```text
linguagem natural
expressão regular
autômato
tabela de transição
código em C
diagrama em Graphviz
```

---

# 22. Resumo da Parte 2

Esta parte aprofundou operações com linguagens e autômatos finitos.

Os principais pontos são:

```text
União
→ junta elementos de duas linguagens

Interseção
→ mantém apenas elementos comuns

Diferença
→ mantém elementos da primeira que não estão na segunda

Concatenação
→ combina palavras de duas linguagens

Potência
→ concatenação repetida

L*
→ zero ou mais concatenações, incluindo λ

L+
→ uma ou mais concatenações

Autômato finito
→ máquina abstrata que reconhece linguagens

AFD
→ para cada estado e símbolo, há uma única transição possível

AFND
→ pode haver múltiplas transições para o mesmo símbolo

Graphviz
→ ferramenta para representar autômatos visualmente

Implementação em C
→ transforma estados e transições em código executável
```

A ideia central é:

```text
Uma linguagem define quais palavras são válidas.
Um autômato reconhece essas palavras.
Uma expressão regular descreve o padrão dessas palavras.
Um programa em C pode implementar esse reconhecimento.
O Graphviz permite visualizar o autômato correspondente.
```

---

# 23. Expressões regulares

As **expressões regulares**, também chamadas de **regex** ou **regular expressions**, são formas compactas e formais de representar padrões de cadeias de caracteres.

Elas descrevem linguagens regulares e são amplamente usadas em:

* compiladores;
* analisadores léxicos;
* validação de entradas;
* busca em textos;
* extração de padrões;
* substituição de trechos;
* processamento de arquivos;
* validação de formulários;
* análise de logs;
* reconhecimento de tokens.

Uma expressão regular permite descrever, de maneira finita, um conjunto possivelmente infinito de palavras.

Exemplo:

```text
[0-9]+
```

Essa expressão descreve qualquer sequência formada por um ou mais dígitos.

Ela aceita:

```text
0
7
42
123
2026
```

E rejeita:

```text
a
12a
abc
```

---

## 23.1 Expressões regulares e linguagens regulares

Toda expressão regular descreve uma linguagem regular.

Exemplo:

```text
a*
```

Descreve a linguagem:

```text
L = {λ, a, aa, aaa, aaaa, ...}
```

Ou seja:

```text
L = {aⁿ | n ≥ 0}
```

Outro exemplo:

```text
(ab)*
```

Descreve:

```text
L = {λ, ab, abab, ababab, ...}
```

Ou seja:

```text
L = {(ab)ⁿ | n ≥ 0}
```

---

## 23.2 Expressão regular como descrição de padrão

Uma regex pode ser entendida como uma regra compacta.

Por exemplo:

```text
[01]*1
```

Significa:

```text
qualquer quantidade de 0 ou 1, terminando obrigatoriamente em 1
```

Logo, representa a linguagem das cadeias binárias que terminam em `1`.

Aceita:

```text
1
01
101
111
0001
```

Rejeita:

```text
0
10
100
000
```

---

# 24. Relação entre expressão regular, linguagem e autômato

Expressões regulares, linguagens regulares e autômatos finitos estão profundamente conectados.

A mesma linguagem pode ser representada por:

```text
1. Descrição em linguagem natural
2. Expressão regular
3. Autômato finito
4. Tabela de transição
5. Implementação em C
6. Gramática regular
```

Exemplo:

```text
Linguagem: cadeias binárias que terminam em 1
```

Expressão regular:

```text
[01]*1
```

Autômato:

```text
q0 --0--> q0
q0 --1--> q1
q1 --0--> q0
q1 --1--> q1
```

Estado final:

```text
q1
```

Interpretação:

```text
q0 → último símbolo lido não é 1
q1 → último símbolo lido é 1
```

Essa linguagem pode ser reconhecida por um autômato finito e descrita por uma expressão regular.

---

## 24.1 Equivalência fundamental

A ideia central é:

```text
Toda expressão regular pode ser convertida em um autômato finito.

Todo autômato finito reconhece uma linguagem que pode ser descrita por uma expressão regular.
```

Portanto:

```text
Expressões regulares ⇔ Autômatos finitos ⇔ Linguagens regulares
```

Essa equivalência é uma das bases da teoria das linguagens formais.

---

# 25. Definição formal de expressão regular

Dado um alfabeto `Σ`, as expressões regulares sobre `Σ` podem ser definidas de forma recursiva.

## 25.1 Casos básicos

Se `a ∈ Σ`, então `a` é uma expressão regular.

Ela representa a linguagem:

```text
L(a) = {a}
```

A palavra vazia também pode ser representada:

```text
ε
```

ou:

```text
λ
```

representando:

```text
L(ε) = {ε}
```

A linguagem vazia pode ser representada por:

```text
∅
```

representando:

```text
L(∅) = ∅
```

---

## 25.2 Operações regulares

Se `r` e `s` são expressões regulares, então também são expressões regulares:

```text
r | s
rs
r*
```

Onde:

```text
r | s → união
rs    → concatenação
r*    → fecho de Kleene
```

As linguagens correspondentes são:

```text
L(r | s) = L(r) ∪ L(s)
L(rs)    = L(r)L(s)
L(r*)    = L(r)*
```

---

# 26. Operadores fundamentais de regex

## 26.1 Literal

Um caractere literal representa ele mesmo.

```text
a
```

Aceita somente:

```text
a
```

A expressão:

```text
abc
```

aceita somente:

```text
abc
```

Ela não aceita:

```text
ab
abcd
aabc
```

---

## 26.2 Concatenação

A concatenação indica sequência.

```text
ab
```

Significa:

```text
a seguido de b
```

Aceita:

```text
ab
```

Rejeita:

```text
a
b
ba
abb
```

---

## 26.3 União

A união representa alternativa.

```text
a|b
```

Significa:

```text
a ou b
```

Aceita:

```text
a
b
```

Rejeita:

```text
ab
ba
c
```

Outro exemplo:

```text
cat|dog
```

Aceita:

```text
cat
dog
```

---

## 26.4 Fecho de Kleene

O operador `*` significa zero ou mais ocorrências.

```text
a*
```

Aceita:

```text
λ
a
aa
aaa
aaaa
```

Rejeita:

```text
b
ab
ba
```

O fecho de Kleene sempre inclui a palavra vazia.

---

## 26.5 Fecho positivo

O operador `+` significa uma ou mais ocorrências.

```text
a+
```

Aceita:

```text
a
aa
aaa
aaaa
```

Rejeita:

```text
λ
b
ab
```

Diferença:

```text
a* aceita λ
a+ não aceita λ
```

---

## 26.6 Opcional

O operador `?` significa zero ou uma ocorrência.

```text
a?
```

Aceita:

```text
λ
a
```

Rejeita:

```text
aa
aaa
b
```

Exemplo prático:

```text
colou?r
```

Aceita:

```text
color
colour
```

Interpretação:

```text
o caractere u é opcional
```

---

## 26.7 Ponto

O ponto `.` representa qualquer caractere, dependendo do contexto da ferramenta, normalmente exceto quebra de linha.

```text
a.c
```

Aceita:

```text
abc
a1c
a-c
a_c
```

Rejeita:

```text
ac
abbc
```

---

## 26.8 Classes de caracteres

Classes de caracteres permitem indicar conjuntos de símbolos possíveis.

```text
[abc]
```

Significa:

```text
a ou b ou c
```

Aceita:

```text
a
b
c
```

Rejeita:

```text
d
ab
```

---

## 26.9 Intervalos

Podemos usar intervalos.

```text
[0-9]
```

Significa:

```text
qualquer dígito de 0 a 9
```

```text
[a-z]
```

Significa:

```text
qualquer letra minúscula de a até z
```

```text
[A-Z]
```

Significa:

```text
qualquer letra maiúscula de A até Z
```

Exemplo:

```text
[A-Za-z]
```

Aceita qualquer letra maiúscula ou minúscula.

---

## 26.10 Negação em classes

Dentro de colchetes, o símbolo `^` no início indica negação.

```text
[^0-9]
```

Significa:

```text
qualquer caractere que não seja dígito
```

Aceita:

```text
a
Z
@
#
_
```

Rejeita:

```text
0
1
9
```

---

## 26.11 Âncora de início

O símbolo `^`, fora de colchetes, representa o início da cadeia.

```text
^abc
```

Significa:

```text
a cadeia deve começar com abc
```

Aceita:

```text
abc
abcd
abc123
```

Rejeita:

```text
xabc
aabc
ab
```

---

## 26.12 Âncora de fim

O símbolo `$` representa o fim da cadeia.

```text
abc$
```

Significa:

```text
a cadeia deve terminar com abc
```

Aceita:

```text
abc
xabc
123abc
```

Rejeita:

```text
abcd
abcx
ab
```

---

## 26.13 Início e fim juntos

Quando usamos `^` e `$` juntos, exigimos que a cadeia inteira siga o padrão.

```text
^abc$
```

Aceita somente:

```text
abc
```

Rejeita:

```text
xabc
abcx
aabc
abcd
```

---

## 26.14 Quantificadores

Quantificadores indicam quantidade de repetições.

```text
a{3}
```

Aceita exatamente três ocorrências de `a`:

```text
aaa
```

```text
a{2,}
```

Aceita duas ou mais ocorrências:

```text
aa
aaa
aaaa
```

```text
a{2,4}
```

Aceita de duas a quatro ocorrências:

```text
aa
aaa
aaaa
```

Rejeita:

```text
a
aaaaa
```

---

## 26.15 Escape

Alguns caracteres possuem significado especial em regex.

Para usá-los literalmente, utilizamos barra invertida.

Exemplo:

```text
.
```

significa qualquer caractere.

Mas:

```text
\.
```

significa ponto literal.

No CPF:

```text
^[0-9]{3}\.[0-9]{3}\.[0-9]{3}-[0-9]{2}$
```

os pontos precisam ser escapados porque queremos o caractere `.` literal, não qualquer caractere.

---

# 27. Precedência dos operadores em regex

Assim como expressões aritméticas possuem precedência, expressões regulares também possuem.

A ordem usual é:

```text
1. Parênteses
2. Quantificadores (*, +, ?, {n})
3. Concatenação
4. União |
```

Exemplo:

```text
ab|cd
```

É interpretado como:

```text
(ab) | (cd)
```

E não como:

```text
a(b|c)d
```

Outro exemplo:

```text
ab*
```

É interpretado como:

```text
a seguido de zero ou mais b
```

e não como:

```text
zero ou mais repetições de ab
```

Para repetir o bloco inteiro, usamos parênteses:

```text
(ab)*
```

---

# 28. Diferença entre `ab*` e `(ab)*`

Essa é uma das diferenças mais importantes.

## 28.1 Expressão `ab*`

```text
ab*
```

Interpretação:

```text
a seguido de zero ou mais b
```

Aceita:

```text
a
ab
abb
abbb
```

Rejeita:

```text
λ
b
ba
aa
abab
```

Linguagem:

```text
L = {abⁿ | n ≥ 0}
```

---

## 28.2 Expressão `(ab)*`

```text
(ab)*
```

Interpretação:

```text
zero ou mais repetições do bloco ab
```

Aceita:

```text
λ
ab
abab
ababab
```

Rejeita:

```text
a
b
aba
abb
```

Linguagem:

```text
L = {(ab)ⁿ | n ≥ 0}
```

---

# 29. Exemplos clássicos de expressões regulares

## 29.1 Sequência fixa

```text
abc
```

Aceita somente:

```text
abc
```

Autômato correspondente:

```text
q0 --a--> q1 --b--> q2 --c--> q3
```

Estado final:

```text
q3
```

---

## 29.2 Um ou mais dígitos

```text
[0-9]+
```

Aceita:

```text
0
7
10
123
2026
```

Rejeita:

```text
λ
a
12a
```

Linguagem:

```text
L = {w ∈ {0,1,2,...,9}* | |w| ≥ 1}
```

---

## 29.3 Exatamente oito dígitos

```text
[0-9]{8}
```

Aceita:

```text
12345678
00000000
```

Rejeita:

```text
123
123456789
1234abcd
```

---

## 29.4 Cadeias sobre `{a,b}` terminadas em `abb`

```text
(a|b)*abb
```

Interpretação:

```text
qualquer sequência de a ou b, terminando obrigatoriamente com abb
```

Aceita:

```text
abb
aabb
babb
aaabb
bbabb
abababb
```

Rejeita:

```text
ab
aba
bbb
abbaa
baab
```

Linguagem:

```text
L = {w ∈ {a,b}* | w termina com abb}
```

---

## 29.5 Cadeias binárias terminadas em `01`

```text
(0|1)*01
```

ou:

```text
[01]*01
```

Aceita:

```text
01
001
101
1101
0001
```

Rejeita:

```text
0
1
10
011
010
```

Linguagem:

```text
L = {w ∈ {0,1}* | w termina com 01}
```

---

## 29.6 Cadeias binárias terminadas em `1`

```text
[01]*1
```

Aceita:

```text
1
01
101
111
0001
```

Rejeita:

```text
0
10
100
000
```

---

## 29.7 Palavra com caractere opcional

```text
colo(u)?r
```

Aceita:

```text
color
colour
```

Rejeita:

```text
colr
colouur
colors
```

Interpretação:

```text
a letra u pode aparecer uma vez ou não aparecer
```

---

## 29.8 Começa com `abc`

```text
^abc.*
```

Interpretação:

```text
cadeias que começam com abc e depois podem ter qualquer coisa
```

Aceita:

```text
abc
abcd
abc123
abc!!!
```

Rejeita:

```text
xabc
aabc
ab
```

---

# 30. Regex para validação de dados

Expressões regulares são muito usadas para validação textual.

---

## 30.1 CPF

Formato:

```text
123.456.789-00
```

Regex:

```text
^[0-9]{3}\.[0-9]{3}\.[0-9]{3}-[0-9]{2}$
```

Interpretação:

```text
^             início
[0-9]{3}      três dígitos
\.            ponto literal
[0-9]{3}      três dígitos
\.            ponto literal
[0-9]{3}      três dígitos
-             hífen
[0-9]{2}      dois dígitos
$             fim
```

Aceita:

```text
123.456.789-00
000.000.000-00
987.654.321-99
```

Rejeita:

```text
12345678900
123.456.789
123.456.789-0
abc.def.ghi-jk
```

### Observação importante

Essa regex valida apenas o formato textual.

Ela não verifica se o CPF é matematicamente válido.

Para validar matematicamente, seria necessário calcular os dígitos verificadores.

---

## 30.2 E-mail simples

Regex:

```text
^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$
```

Interpretação:

```text
^                     início
[A-Za-z0-9._%+-]+     usuário
@                     símbolo obrigatório
[A-Za-z0-9.-]+        domínio
\.                    ponto literal
[A-Za-z]{2,}          extensão com pelo menos duas letras
$                     fim
```

Aceita:

```text
joao@email.com
maria.silva@empresa.com.br
user_123@dominio.org
```

Rejeita:

```text
@email.com
joao@
joao@email
joao@email.c
```

### Observação

Essa regex é adequada para validações simples.

A validação completa de e-mails reais pode ser muito mais complexa, pois o padrão oficial permite várias formas especiais.

---

## 30.3 Senha forte

Uma regex comum para senha forte:

```text
^(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9])(?=.*[^A-Za-z0-9]).{8,}$
```

Interpretação:

```text
^                     início
(?=.*[A-Z])           exige pelo menos uma letra maiúscula
(?=.*[a-z])           exige pelo menos uma letra minúscula
(?=.*[0-9])           exige pelo menos um dígito
(?=.*[^A-Za-z0-9])    exige pelo menos um caractere especial
.{8,}                 exige pelo menos 8 caracteres
$                     fim
```

Aceita:

```text
Senha@123
Abcdef1!
Teste#2026
```

Rejeita:

```text
senha123
SENHA123
Senhaaa
12345678
```

---

# 31. Regex para análise léxica

Expressões regulares são fundamentais na análise léxica.

O analisador léxico reconhece padrões de caracteres e os transforma em tokens.

Exemplos de tokens:

```text
identificadores
números inteiros
números reais
palavras reservadas
operadores
delimitadores
literais string
comentários
```

Cada token pode ser descrito por uma expressão regular.

---

## 31.1 Identificadores

Em muitas linguagens, um identificador começa com letra ou `_`, seguido de letras, dígitos ou `_`.

Regex:

```text
[A-Za-z_][A-Za-z0-9_]*
```

Aceita:

```text
x
contador
_total
valor123
nome_completo
```

Rejeita:

```text
123abc
9valor
nome-completo
```

---

## 31.2 Números inteiros

Regex:

```text
[0-9]+
```

Aceita:

```text
0
10
123
2026
```

Rejeita:

```text
abc
12a
```

---

## 31.3 Números reais simples

Regex:

```text
[0-9]+\.[0-9]+
```

Aceita:

```text
3.14
0.5
10.25
```

Rejeita:

```text
3
.5
10.
```

---

## 31.4 Operadores relacionais

Regex:

```text
==|!=|<=|>=|<|>
```

Aceita:

```text
==
!=
<=
>=
<
>
```

A ordem importa em analisadores léxicos.

Operadores maiores devem ser testados antes de operadores menores.

Exemplo:

```text
>=
```

deve ser reconhecido como um token único, não como:

```text
>
=
```

---

## 31.5 Espaços em branco

Regex:

```text
[ \t\n\r]+
```

Esses caracteres normalmente são ignorados pelo analisador léxico.

Eles separam tokens, mas não costumam ser enviados para o analisador sintático.

---

## 31.6 Comentários simples

Comentário de linha em C-like:

```text
//.*
```

Interpretação:

```text
duas barras seguidas de qualquer sequência de caracteres até o fim da linha
```

---

# 32. Regra do maior encaixe

A regra do maior encaixe, também chamada de **maximal munch**, é uma regra da análise léxica.

Ela diz que, quando mais de um token pode ser reconhecido a partir da posição atual, o analisador deve escolher o maior lexema possível.

---

## 32.1 Exemplo com `>=`

Código:

```text
a >= b
```

Possibilidades incorretas:

```text
>
=
```

Possibilidade correta:

```text
>=
```

Como `>=` é maior e corresponde a um token válido, ele deve ser escolhido.

---

## 32.2 Exemplo com `i+++5`

Código:

```text
i+++5
```

A tokenização correta é:

```text
i
++
+
5
```

E não:

```text
i
+
+
+
5
```

O operador `++` é reconhecido por ter maior comprimento.

---

## 32.3 Exemplo com `ifx`

Código:

```text
ifx
```

Poderia parecer:

```text
if
x
```

Mas pelo maior encaixe, o analisador consome:

```text
ifx
```

como um identificador.

Isso ocorre porque `ifx` é um lexema maior e válido como identificador.

---

## 32.4 Prioridade entre palavra reservada e identificador

O lexema:

```text
if
```

pode casar com:

```text
identificador
palavra reservada
```

Quando há empate de comprimento, a prioridade decide.

Normalmente:

```text
palavras reservadas têm prioridade sobre identificadores
```

Então:

```text
if
```

vira token de palavra reservada.

Mas:

```text
ifx
```

vira identificador.

---

# 33. Conversão intuitiva de regex para autômato

Toda regex pode ser convertida em autômato.

A ideia básica é criar estados para representar o progresso no reconhecimento do padrão.

---

## 33.1 Regex `abc`

Regex:

```text
abc
```

Autômato:

```text
q0 --a--> q1 --b--> q2 --c--> q3
```

Estado final:

```text
q3
```

Aceita somente:

```text
abc
```

---

## 33.2 Regex `ab*`

Regex:

```text
ab*
```

Interpretação:

```text
a seguido de zero ou mais b
```

Autômato:

```text
q0 --a--> q1
q1 --b--> q1
```

Estado final:

```text
q1
```

Aceita:

```text
a
ab
abb
abbb
```

---

## 33.3 Regex `(ab)*`

Regex:

```text
(ab)*
```

Interpretação:

```text
zero ou mais repetições do bloco ab
```

Autômato:

```text
q0 --a--> q1
q1 --b--> q0
```

Estado final:

```text
q0
```

O estado inicial também é final, porque a palavra vazia pertence à linguagem.

Aceita:

```text
λ
ab
abab
ababab
```

---

## 33.4 Regex `colo(u)?r`

Regex:

```text
colo(u)?r
```

Interpretação:

```text
color ou colour
```

Autômato conceitual:

```text
q0 --c--> q1 --o--> q2 --l--> q3 --o--> q4
q4 --r--> q6
q4 --u--> q5 --r--> q6
```

Estado final:

```text
q6
```

---

## 33.5 Regex `[01]*1`

Regex:

```text
[01]*1
```

Interpretação:

```text
cadeias binárias que terminam com 1
```

Autômato:

```text
q0 --0--> q0
q0 --1--> q1
q1 --0--> q0
q1 --1--> q1
```

Estado final:

```text
q1
```

---

# 34. Conversão intuitiva de autômato para regex

Também é possível obter uma regex a partir de um autômato.

Nem sempre é simples, mas em casos básicos podemos observar o padrão reconhecido.

---

## 34.1 Autômato com sequência fixa

```text
q0 --a--> q1 --b--> q2 --c--> q3
```

Regex:

```text
abc
```

---

## 34.2 Autômato com loop

```text
q0 --a--> q1
q1 --b--> q1
```

Estado final:

```text
q1
```

Regex:

```text
ab*
```

---

## 34.3 Estado inicial também final

```text
q0 --a--> q1
q1 --b--> q0
```

Estado final:

```text
q0
```

Regex:

```text
(ab)*
```

Como `q0` é inicial e final, a palavra vazia é aceita.

---

## 34.4 Autômato que controla último símbolo

```text
q0 --0--> q0
q0 --1--> q1
q1 --0--> q0
q1 --1--> q1
```

Estado final:

```text
q1
```

Regex:

```text
[01]*1
```

Interpretação:

```text
todas as cadeias binárias que terminam em 1
```

---

# 35. Linguagens regulares

Uma linguagem é regular quando pode ser descrita por uma expressão regular ou reconhecida por um autômato finito.

Exemplos de linguagens regulares:

```text
L = {w ∈ {0,1}* | w termina com 1}
L = {w ∈ {a,b}* | w termina com abb}
L = {aⁿ | n ≥ 0}
L = {(ab)ⁿ | n ≥ 0}
L = {w ∈ {0,1}* | w contém 101}
```

---

## 35.1 Características das linguagens regulares

Linguagens regulares são aquelas que não exigem memória ilimitada.

Autômatos finitos possuem memória limitada, isto é, só sabem em qual estado estão.

Eles conseguem reconhecer padrões como:

```text
termina com determinado símbolo
contém determinado trecho
possui quantidade par de algum símbolo
começa com determinado prefixo
segue um formato simples
```

Mas não conseguem reconhecer linguagens que exigem contagem ilimitada sincronizada.

---

## 35.2 Limitação das linguagens regulares

A linguagem:

```text
L = {aⁿbⁿ | n ≥ 0}
```

não é regular.

Ela exige que a quantidade de `a` seja igual à quantidade de `b`.

Exemplos:

```text
λ
ab
aabb
aaabbb
aaaabbbb
```

Para reconhecer essa linguagem, seria necessário contar quantos `a` apareceram para depois comparar com a quantidade de `b`.

Um autômato finito não possui memória suficiente para isso.

Essa linguagem é livre de contexto, mas não regular.

---

## 35.3 Outra linguagem não regular

```text
L = {aⁿbⁿcⁿ | n ≥ 1}
```

Exemplos:

```text
abc
aabbcc
aaabbbccc
```

Essa linguagem é ainda mais complexa, pois exige a mesma quantidade de `a`, `b` e `c`.

Ela não é regular e também não é livre de contexto.

Ela pertence ao grupo das linguagens sensíveis ao contexto.

---

# 36. Expressões regulares e gramáticas regulares

Expressões regulares também se relacionam com gramáticas regulares.

Exemplo:

```text
a*b+
```

Pode ser descrita por uma gramática regular:

```text
S → aS | B
B → bB | b
```

Essa gramática gera:

```text
b
ab
aab
aaab
bb
abb
aabb
```

Ou seja:

```text
zero ou mais a, seguidos de um ou mais b
```

Regex equivalente:

```text
a*b+
```

---

## 36.1 Exemplo com `S → aS | A`, `A → bA | b`

Gramática:

```text
S → aS | A
A → bA | b
```

Derivação:

```text
S
⇒ aS
⇒ aaS
⇒ aaaS
⇒ aaaA
⇒ aaabA
⇒ aaabb
```

Palavra gerada:

```text
aaabb
```

Linguagem:

```text
L = {aⁿbᵐ | n ≥ 0 e m ≥ 1}
```

Regex:

```text
a*b+
```

Classificação:

```text
Tipo 3 — Regular
```

---

# 37. Expressões regulares em compiladores

No contexto de compiladores, expressões regulares aparecem principalmente na análise léxica.

O analisador léxico precisa reconhecer padrões como:

```text
palavras reservadas
identificadores
números
operadores
delimitadores
strings
comentários
```

Cada categoria pode ser descrita por uma regex.

Exemplo:

```text
if|else|while|for|return
```

pode representar palavras reservadas.

```text
[A-Za-z_][A-Za-z0-9_]*
```

pode representar identificadores.

```text
[0-9]+
```

pode representar números inteiros.

```text
==|!=|<=|>=|<|>
```

pode representar operadores relacionais.

---

## 37.1 Do regex ao token

O processo pode ser visto assim:

```text
Regex
→ reconhece lexema
→ gera token
```

Exemplo:

Código:

```c
contador = 10;
```

Lexemas:

```text
contador
=
10
;
```

Tokens:

```text
IDENTIFICADOR
ATRIBUICAO
NUMERO
PONTO_E_VIRGULA
```

Padrões:

```text
IDENTIFICADOR      → [A-Za-z_][A-Za-z0-9_]*
ATRIBUICAO         → =
NUMERO             → [0-9]+
PONTO_E_VIRGULA    → ;
```

---

# 38. Exemplos integrados

## 38.1 Linguagem, regex, autômato e código

Linguagem:

```text
L = {w ∈ {0,1}* | w termina com 1}
```

Regex:

```text
[01]*1
```

Autômato:

```text
q0 --0--> q0
q0 --1--> q1
q1 --0--> q0
q1 --1--> q1
```

Implementação em C:

```c
int automato(const char *entrada)
{
    int estado = 0;

    for (int i = 0; entrada[i] != '\0'; i++)
    {
        if (entrada[i] == '0')
            estado = 0;
        else if (entrada[i] == '1')
            estado = 1;
        else
            return 0;
    }

    return estado == 1;
}
```

---

## 38.2 Linguagem terminada em `abb`

Linguagem:

```text
L = {w ∈ {a,b}* | w termina com abb}
```

Regex:

```text
(a|b)*abb
```

Exemplos aceitos:

```text
abb
aabb
babb
abababb
```

Exemplos rejeitados:

```text
ab
aba
bbb
abbaa
```

---

## 38.3 Linguagem com `color` e `colour`

Linguagem:

```text
L = {color, colour}
```

Regex:

```text
colo(u)?r
```

Interpretação:

```text
u é opcional
```

---

# 39. Resumo da Parte 3

Esta parte aprofundou expressões regulares e sua relação com linguagens, autômatos e compiladores.

Os pontos principais são:

```text
Expressões regulares
→ descrevem linguagens regulares

Autômatos finitos
→ reconhecem linguagens regulares

Gramáticas regulares
→ geram linguagens regulares
```

A equivalência central é:

```text
Regex ⇔ Autômato finito ⇔ Gramática regular
```

Principais operadores:

```text
|       alternativa
*       zero ou mais
+       uma ou mais
?       opcional
[]      classe de caracteres
[^]     negação
^       início
$       fim
.       qualquer caractere
```

Exemplos fundamentais:

```text
abc          → exatamente abc
ab*          → a seguido de zero ou mais b
(ab)*        → zero ou mais blocos ab
[01]*1       → binárias que terminam em 1
[01]*01      → binárias que terminam em 01
(a|b)*abb    → cadeias sobre a/b que terminam em abb
colo(u)?r    → color ou colour
```

Na construção de compiladores, expressões regulares aparecem principalmente na análise léxica, permitindo reconhecer tokens como identificadores, números, operadores, palavras reservadas e delimitadores.

A ideia final é:

```text
Regex descreve o padrão.
Autômato reconhece o padrão.
Analisador léxico usa o padrão para gerar tokens.
```

---

# 40. Gramáticas formais

Uma **gramática formal** é um sistema matemático usado para descrever como as palavras de uma linguagem podem ser formadas.

Na ciência da computação, gramáticas são fundamentais porque permitem definir, de maneira precisa, quais estruturas pertencem a uma linguagem.

Elas aparecem em:

* linguagens formais;
* linguagens de programação;
* compiladores;
* análise sintática;
* construção de parsers;
* definição de comandos;
* definição de expressões;
* validação de estruturas aninhadas;
* árvores sintáticas;
* linguística computacional;
* especificação formal de linguagens.

Uma gramática pode ser entendida como:

```text id="zhtfbb"
um sistema gerador de linguagens
um sistema de reescrita
uma forma finita de descrever uma linguagem
um dispositivo formal para especificar uma linguagem
```

A ideia principal é simples:

```text id="qv6llw"
A gramática começa por um símbolo inicial
e aplica regras de produção
até formar uma palavra composta apenas por símbolos terminais.
```

---

## 40.1 Por que gramáticas são importantes?

Expressões regulares e autômatos finitos são suficientes para descrever linguagens regulares.

Porém, muitas estruturas de linguagens de programação exigem mais poder expressivo.

Exemplos:

```text id="t6shmz"
expressões aritméticas
comandos condicionais
blocos aninhados
parênteses balanceados
declarações de funções
listas de argumentos
estruturas recursivas
```

Essas estruturas geralmente não são bem representadas apenas por expressões regulares.

Por isso, entram as gramáticas.

Exemplo:

```text id="7cppjj"
if (x > 0) {
    y = 1;
}
```

Essa estrutura possui:

```text id="5lubt3"
palavra-chave
condição
expressão relacional
bloco
comando interno
delimitadores
```

Uma gramática define como esses elementos podem aparecer juntos de maneira válida.

---

# 41. Definição formal de gramática

Uma gramática formal é definida por uma quádrupla:

```text id="iqbwag"
G = (V, Σ, P, S)
```

Onde:

```text id="4l6905"
V = conjunto finito de variáveis ou símbolos não terminais
Σ = conjunto finito de símbolos terminais
P = conjunto finito de regras de produção
S = símbolo inicial
```

---

## 41.1 Variáveis ou não terminais

Os símbolos não terminais são símbolos auxiliares usados durante a geração das palavras.

Eles representam categorias sintáticas.

Exemplos:

```text id="gp4keg"
S
A
B
Expressão
Termo
Fator
Comando
Declaração
Lista
```

Eles não aparecem na palavra final.

Exemplo:

```text id="06l5eo"
S → aSb
```

Nesse caso, `S` é um símbolo não terminal.

---

## 41.2 Terminais

Os símbolos terminais são os símbolos finais da linguagem.

Eles aparecem nas palavras geradas.

Exemplos:

```text id="a1kdwz"
a
b
0
1
+
*
if
else
true
false
id
num
```

Em uma linguagem de programação, os terminais normalmente correspondem a tokens produzidos pela análise léxica.

Exemplo:

```text id="v05r92"
IF
ABRE_PAR
IDENT
MAIOR
NUM
FECHA_PAR
PONTO_E_VIRGULA
```

---

## 41.3 Produções

Produções são regras de reescrita.

Elas indicam como um símbolo ou sequência pode ser substituído por outro.

Exemplo:

```text id="b58cxs"
S → aSb
S → ab
```

A leitura é:

```text id="dx8psr"
S pode ser substituído por aSb
ou S pode ser substituído por ab
```

O símbolo `|` indica alternativa.

Assim:

```text id="0ryoqe"
S → aSb | ab
```

é equivalente a:

```text id="va2l01"
S → aSb
S → ab
```

---

## 41.4 Símbolo inicial

O símbolo inicial é o ponto de partida de qualquer derivação.

Normalmente é representado por:

```text id="764mjw"
S
```

Toda palavra gerada pela gramática começa a partir dele.

Exemplo:

```text id="2ou6k0"
S ⇒ aSb ⇒ aaSbb ⇒ aaabbb
```

---

# 42. Notações gramaticais

Gramáticas podem ser escritas de diferentes formas.

As notações mais comuns são:

```text id="vku4wh"
→
::=
|
<...>
ε ou λ
```

## 42.1 Seta

A seta indica produção.

```text id="mm96qp"
S → aSb
```

Significa:

```text id="6uofxj"
S produz aSb
```

---

## 42.2 BNF

A notação BNF usa `::=` para indicar definição.

```text id="9r2vr3"
<expressão> ::= <termo> | <expressão> "+" <termo>
```

Significa:

```text id="nq1nd4"
expressão é definida como termo
ou expressão + termo
```

---

## 42.3 Alternativa

O símbolo `|` representa “ou”.

```text id="u9939x"
S → aS | b
```

Significa:

```text id="trcbwa"
S pode gerar aS
ou pode gerar b
```

---

## 42.4 Palavra vazia

A palavra vazia pode ser representada por:

```text id="71sup5"
ε
```

ou:

```text id="25ck6f"
λ
```

Exemplo:

```text id="xlkmxq"
S → aS | ε
```

Essa gramática gera:

```text id="eovxi5"
λ
a
aa
aaa
aaaa
...
```

Ou seja:

```text id="9jv2ws"
L = {aⁿ | n ≥ 0}
```

---

# 43. Linguagem gerada por uma gramática

A linguagem gerada por uma gramática `G` é o conjunto de todas as palavras compostas apenas por símbolos terminais que podem ser derivadas a partir do símbolo inicial.

Representação:

```text id="6iq7sw"
L(G)
```

Definição intuitiva:

```text id="xo30oi"
L(G) = conjunto de todas as palavras que a gramática consegue gerar
```

Exemplo:

```text id="nrosfb"
G:
S → aS | b
```

Derivações possíveis:

```text id="q0oisv"
S ⇒ b
S ⇒ aS ⇒ ab
S ⇒ aS ⇒ aaS ⇒ aab
S ⇒ aS ⇒ aaS ⇒ aaaS ⇒ aaab
```

Logo:

```text id="lt3bur"
L(G) = {aⁿb | n ≥ 0}
```

Ou seja:

```text id="i5gkcj"
b
ab
aab
aaab
aaaab
...
```

---

# 44. Derivação

Derivação é o processo de aplicar regras de produção de uma gramática para gerar uma palavra.

Usamos o símbolo:

```text id="1iqivp"
⇒
```

para indicar um passo de derivação.

Exemplo:

```text id="0qyfzv"
S → aSb | ab
```

Derivando `aaabbb`:

```text id="ec1flb"
S
⇒ aSb
⇒ aaSbb
⇒ aaabbb
```

Cada linha aplica uma regra de produção.

---

## 44.1 Forma sentencial

Uma forma sentencial é uma cadeia intermediária que pode conter terminais e não terminais.

Exemplo:

```text id="d3564k"
aaSbb
```

Ela ainda não é uma palavra final da linguagem porque contém o não terminal `S`.

---

## 44.2 Sentença

Uma sentença é uma cadeia formada apenas por símbolos terminais.

Exemplo:

```text id="q7sjmp"
aaabbb
```

Ela é uma palavra pertencente à linguagem gerada pela gramática.

---

## 44.3 Derivação à esquerda

Na derivação à esquerda, sempre substituímos o não terminal mais à esquerda.

Exemplo:

```text id="r7n0yr"
S → aS | A
A → bA | b
```

Derivando `aaabb`:

```text id="mpytkg"
S
⇒ aS
⇒ aaS
⇒ aaaS
⇒ aaaA
⇒ aaabA
⇒ aaabb
```

Nesse caso, sempre foi expandido o não terminal mais à esquerda.

---

## 44.4 Derivação à direita

Na derivação à direita, sempre substituímos o não terminal mais à direita.

Exemplo:

```text id="mj7kk0"
S → AB
A → a
B → bB | b
```

Derivando `abb` à direita:

```text id="g7zn2v"
S
⇒ AB
⇒ AbB
⇒ Abb
⇒ abb
```

Primeiro expandimos o não terminal mais à direita possível.

---

## 44.5 Derivação e compiladores

Em compiladores, a derivação mostra como uma sequência de tokens pode ser explicada pelas regras gramaticais da linguagem.

Exemplo:

```text id="c23z74"
5 + 4 * 3
```

A análise sintática procura demonstrar que essa expressão pode ser derivada a partir do símbolo inicial da gramática.

Se a derivação for possível, a estrutura sintática é válida.

Se não for possível, há erro sintático.

---

# 45. Exemplo com linguagem natural

Gramáticas não servem apenas para linguagens de programação. Elas também podem modelar frases simples de linguagens naturais.

Considere a gramática:

```text id="3oazqx"
<sentença> ::= <sujeito> <predicado>

<sujeito> ::= <substantivo>
            | <artigo> <substantivo>
            | <artigo> <adjetivo> <substantivo>

<predicado> ::= <verbo> <objeto>

<substantivo> ::= João | Maria | cachorro | livro | pão

<artigo> ::= o | a

<adjetivo> ::= pequeno | bom | bela

<verbo> ::= morde | lê | olha

<objeto> ::= <substantivo>
           | <artigo> <substantivo>
           | <artigo> <adjetivo> <substantivo>
```

Queremos gerar:

```text id="5sjk58"
o bom cachorro olha o livro
```

Derivação:

```text id="s3a6j5"
<sentença>
⇒ <sujeito> <predicado>
⇒ <artigo> <adjetivo> <substantivo> <predicado>
⇒ o <adjetivo> <substantivo> <predicado>
⇒ o bom <substantivo> <predicado>
⇒ o bom cachorro <predicado>
⇒ o bom cachorro <verbo> <objeto>
⇒ o bom cachorro olha <objeto>
⇒ o bom cachorro olha <artigo> <substantivo>
⇒ o bom cachorro olha o <substantivo>
⇒ o bom cachorro olha o livro
```

Essa derivação mostra como uma sentença pode ser construída por sucessivas substituições gramaticais.

---

# 46. Gramáticas e linguagens de programação

Em linguagens de programação, gramáticas definem estruturas como:

```text id="emr2pj"
declarações
atribuições
expressões
comandos condicionais
comandos de repetição
funções
blocos
listas de parâmetros
chamadas de função
```

Exemplo simplificado:

```text id="0uct5t"
<comando> ::= <atribuição> | <condicional> | <repetição>

<atribuição> ::= <id> "=" <expressão> ";"

<condicional> ::= "if" "(" <expressão> ")" <comando>

<expressão> ::= <termo>
              | <expressão> "+" <termo>

<termo> ::= <fator>
          | <termo> "*" <fator>

<fator> ::= <id> | <num> | "(" <expressão> ")"
```

Essa gramática permite construir sentenças como:

```c id="ea7o3d"
x = 5 + 4 * 3;
```

ou:

```c id="rzf4pu"
if (x > 0) y = 1;
```

---

# 47. Árvores sintáticas

Uma árvore sintática é uma estrutura hierárquica usada para representar como uma sentença é formada a partir de uma gramática.

Ela mostra a organização interna da sentença.

Em uma árvore sintática:

```text id="5d0c2k"
raiz       → símbolo inicial
nós internos → símbolos não terminais
folhas     → símbolos terminais
```

A árvore sintática mostra não apenas que a sentença é válida, mas também como ela é estruturada.

---

## 47.1 Exemplo simples

Gramática:

```text id="9o187m"
S → aSb | ab
```

Palavra:

```text id="cb2clo"
aabb
```

Derivação:

```text id="wja0qn"
S
⇒ aSb
⇒ aabb
```

Árvore sintática conceitual:

```text id="ksbd4c"
        S
     /  |  \
    a   S   b
       / \
      a   b
```

As folhas, lidas da esquerda para a direita, formam:

```text id="hurmwm"
aabb
```

---

## 47.2 Árvore sintática e precedência

Considere a expressão:

```text id="3qre7k"
5 + 4 * 3
```

A multiplicação possui precedência maior do que a soma.

Logo, a estrutura correta é:

```text id="xbx96l"
5 + (4 * 3)
```

Não:

```text id="cqyadt"
(5 + 4) * 3
```

Uma gramática que representa essa precedência é:

```text id="r7xg4q"
Expressão → Termo Expressão'
Expressão' → "+" Termo Expressão' | ε

Termo → Fator Termo'
Termo' → "*" Fator Termo' | ε

Fator → NUM
```

A ideia é:

```text id="blp8df"
Expressão controla soma
Termo controla multiplicação
Fator controla elementos básicos
```

Como `Termo` está dentro de `Expressão`, a multiplicação fica estruturalmente mais interna e possui maior prioridade.

---

## 47.3 Derivação de `5 + 4 * 3`

Usando a gramática:

```text id="uhwwsq"
Expressão → Termo Expressão'
Expressão' → "+" Termo Expressão' | ε
Termo → Fator Termo'
Termo' → "*" Fator Termo' | ε
Fator → NUM
```

Derivação:

```text id="qscqia"
Expressão
⇒ Termo Expressão'
⇒ Fator Termo' Expressão'
⇒ NUM(5) Termo' Expressão'
⇒ NUM(5) Expressão'
⇒ NUM(5) + Termo Expressão'
⇒ NUM(5) + Fator Termo' Expressão'
⇒ NUM(5) + NUM(4) Termo' Expressão'
⇒ NUM(5) + NUM(4) * Fator Termo' Expressão'
⇒ NUM(5) + NUM(4) * NUM(3) Termo' Expressão'
⇒ NUM(5) + NUM(4) * NUM(3) Expressão'
⇒ NUM(5) + NUM(4) * NUM(3)
```

Interpretação:

```text id="1x0j0s"
5 + 4 * 3
```

é entendido como:

```text id="0xgpa7"
5 + (4 * 3)
```

---

# 48. Ambiguidade gramatical

Uma gramática é ambígua quando uma mesma sentença pode possuir mais de uma árvore sintática ou mais de uma derivação estruturalmente distinta.

Exemplo clássico:

```text id="entjl0"
E → E + E | E * E | id
```

Para a sentença:

```text id="pcqocf"
id + id * id
```

existem duas interpretações possíveis:

```text id="s7yqup"
id + (id * id)
```

ou:

```text id="n5vel7"
(id + id) * id
```

Isso ocorre porque a gramática não define precedência entre `+` e `*`.

---

## 48.1 Por que ambiguidade é problema?

Em compiladores, ambiguidade é um problema porque o compilador precisa saber exatamente qual estrutura executar.

A expressão:

```text id="88gvo9"
5 + 4 * 3
```

deve ser interpretada como:

```text id="r0qs4j"
5 + (4 * 3)
```

e não como:

```text id="gvqgm8"
(5 + 4) * 3
```

Essas interpretações geram resultados diferentes.

```text id="63pyst"
5 + (4 * 3) = 17
(5 + 4) * 3 = 27
```

Uma linguagem de programação precisa evitar esse tipo de dúvida.

---

## 48.2 Como eliminar ambiguidade

Uma forma de eliminar ambiguidade é separar os níveis da gramática.

Gramática ambígua:

```text id="qext2t"
E → E + E | E * E | id
```

Gramática não ambígua com precedência:

```text id="fc3zpp"
E → E + T | T
T → T * F | F
F → id
```

Interpretação:

```text id="ijolrw"
E controla soma
T controla multiplicação
F controla identificadores, números e parênteses
```

Assim, `*` fica em um nível mais profundo que `+`, garantindo maior precedência.

---

## 48.3 Associatividade

Além da precedência, operadores também possuem associatividade.

Exemplo:

```text id="f67o2k"
a - b - c
```

Se `-` for associativo à esquerda:

```text id="o5g9o0"
(a - b) - c
```

Se fosse associativo à direita:

```text id="8gh06e"
a - (b - c)
```

Em muitas linguagens, operadores como `+`, `-`, `*` e `/` são associativos à esquerda.

A gramática pode ser escrita para refletir isso.

---

# 49. Recursão em gramáticas

Gramáticas podem ser recursivas.

A recursão permite representar linguagens infinitas com um número finito de regras.

---

## 49.1 Recursão à direita

Exemplo:

```text id="hw700h"
S → aS | b
```

Essa gramática gera:

```text id="q4gk2f"
b
ab
aab
aaab
...
```

A recursão aparece à direita do terminal `a`.

---

## 49.2 Recursão à esquerda

Exemplo:

```text id="ev17mf"
E → E + T | T
```

Essa gramática é recursiva à esquerda.

Ela representa expressões como:

```text id="z1tvzj"
id
id + id
id + id + id
```

A recursão à esquerda é útil para representar associatividade à esquerda, mas pode causar problemas em alguns tipos de analisadores sintáticos descendentes.

---

## 49.3 Recursão central

Exemplo:

```text id="aqpet6"
S → aSb | ab
```

Essa gramática gera:

```text id="eitbib"
ab
aabb
aaabbb
aaaabbbb
...
```

A recursão ocorre no centro da produção.

Ela é usada para manter correspondência entre quantidades de símbolos.

---

# 50. Exemplos clássicos de gramáticas

## 50.1 Gramática para `{aⁿbⁿ | n ≥ 1}`

Gramática:

```text id="2r3mx4"
S → aSb | ab
```

Derivações:

```text id="l8dy22"
S ⇒ ab
S ⇒ aSb ⇒ aabb
S ⇒ aSb ⇒ aaSbb ⇒ aaabbb
```

Linguagem:

```text id="3kb2cr"
L = {aⁿbⁿ | n ≥ 1}
```

Classificação:

```text id="mm7mw6"
Tipo 2 — Livre de contexto
```

Por quê?

Porque o lado esquerdo de cada produção possui apenas um não terminal.

---

## 50.2 Gramática para `{aⁿbⁿ | n ≥ 0}`

Gramática:

```text id="aamx3k"
S → aSb | ε
```

Derivações:

```text id="53b7w6"
S ⇒ ε
S ⇒ aSb ⇒ ab
S ⇒ aSb ⇒ aaSbb ⇒ aabb
S ⇒ aSb ⇒ aaSbb ⇒ aaaSbbb ⇒ aaabbb
```

Linguagem:

```text id="pa8kvu"
L = {aⁿbⁿ | n ≥ 0}
```

A diferença para o exemplo anterior é que esta gramática aceita a palavra vazia.

---

## 50.3 Gramática para `a*b+`

Gramática:

```text id="lm4mjr"
S → aS | A
A → bA | b
```

Derivando `aaabb`:

```text id="4e9qnf"
S
⇒ aS
⇒ aaS
⇒ aaaS
⇒ aaaA
⇒ aaabA
⇒ aaabb
```

Linguagem:

```text id="3lc1qu"
L = {aⁿbᵐ | n ≥ 0 e m ≥ 1}
```

Expressão regular equivalente:

```text id="jqzxqt"
a*b+
```

Classificação:

```text id="3bnyzo"
Tipo 3 — Regular
```

Por quê?

Porque as produções são lineares à direita.

---

## 50.4 Gramática de parênteses balanceados

Uma linguagem de parênteses balanceados pode ser definida por:

```text id="gpwzej"
S → SS | (S) | ε
```

Ela gera:

```text id="mh9lu3"
ε
()
()()
(())
(()())
((()))
```

Exemplos que não pertencem:

```text id="lj0dic"
(
)
)(
(()
())
```

Essa linguagem é livre de contexto.

Ela exige memória de pilha, pois é necessário controlar aberturas e fechamentos de parênteses.

---

## 50.5 Gramática de listas

Gramática:

```text id="05foq7"
S → (L) | a
L → L,S | S
```

Essa gramática gera listas com elementos `a` e sublistas.

Exemplos:

```text id="0udbxw"
a
(a)
(a,a)
(a,(a,a))
((a),a)
```

Derivando `(a,a)`:

```text id="gxo0jo"
S
⇒ (L)
⇒ (L,S)
⇒ (S,S)
⇒ (a,S)
⇒ (a,a)
```

Derivando `(a,(a,a))`:

```text id="e3866n"
S
⇒ (L)
⇒ (L,S)
⇒ (S,S)
⇒ (a,S)
⇒ (a,(L))
⇒ (a,(L,S))
⇒ (a,(S,S))
⇒ (a,(a,S))
⇒ (a,(a,a))
```

Essa gramática mostra a capacidade das gramáticas livres de contexto de representar estruturas aninhadas.

---

## 50.6 Gramática booleana com precedência

Gramática:

```text id="qfl345"
expressao → expressao or termo | termo
termo → termo and fator | fator
fator → not fator | (expressao) | true | false
```

Precedência:

```text id="p9ffat"
not > and > or
```

Interpretação:

```text id="gavlqr"
fator controla not, true, false e parênteses
termo controla and
expressao controla or
```

Exemplo:

```text id="zh5y0b"
not true or false
```

é interpretado como:

```text id="81e5hm"
(not true) or false
```

e não como:

```text id="nud4dv"
not (true or false)
```

Para forçar outra ordem, usamos parênteses:

```text id="4ih825"
not (true or false)
```

---

# 51. Hierarquia de Chomsky

A **Hierarquia de Chomsky** classifica gramáticas e linguagens formais em quatro tipos principais.

Ela organiza as linguagens de acordo com o poder expressivo das gramáticas e das máquinas que as reconhecem.

A hierarquia é:

```text id="rhecb4"
Tipo 0 → Irrestrita
Tipo 1 → Sensível ao contexto
Tipo 2 → Livre de contexto
Tipo 3 → Regular
```

A relação de inclusão é:

```text id="sd0lqy"
Tipo 3 ⊂ Tipo 2 ⊂ Tipo 1 ⊂ Tipo 0
```

Ou seja:

```text id="8i1qma"
Toda linguagem regular é livre de contexto.
Toda linguagem livre de contexto é sensível ao contexto.
Toda linguagem sensível ao contexto é irrestrita.
```

Também podemos escrever:

```text id="04i0rr"
Tipo 0 ⊃ Tipo 1 ⊃ Tipo 2 ⊃ Tipo 3
```

Portanto:

```text id="5579hr"
Tipo 0 contém todos.
Tipo 3 é o mais restrito.
```

---

## 51.1 Tabela geral da Hierarquia de Chomsky

| Tipo   | Nome da linguagem         | Gramática            | Máquina associada             |
| ------ | ------------------------- | -------------------- | ----------------------------- |
| Tipo 0 | Recursivamente enumerável | Irrestrita           | Máquina de Turing             |
| Tipo 1 | Sensível ao contexto      | Sensível ao contexto | Autômato linearmente limitado |
| Tipo 2 | Livre de contexto         | Livre de contexto    | Autômato com pilha            |
| Tipo 3 | Regular                   | Regular              | Autômato finito               |

---

# 52. Gramáticas Tipo 3 — Regulares

As gramáticas do Tipo 3 são as mais restritas da Hierarquia de Chomsky.

Elas geram linguagens regulares.

Linguagens regulares também podem ser descritas por:

```text id="0bmdcp"
expressões regulares
autômatos finitos
gramáticas regulares
```

---

## 52.1 Formato das produções regulares

Uma gramática regular costuma ter regras no formato:

```text id="ljtbvi"
A → aB
A → a
A → ε
```

ou, de forma linear à esquerda:

```text id="sndhpj"
A → Ba
A → a
A → ε
```

Importante:

```text id="3o1aad"
A gramática deve manter consistência:
ou é linear à direita,
ou é linear à esquerda.
```

Misturar os dois formatos pode fazer a gramática deixar de ser regular.

---

## 52.2 Exemplo de gramática regular

```text id="8t6tav"
S → aS | B
B → bB | b
```

Essa gramática gera:

```text id="fbp3t2"
b
ab
aab
aaab
bb
abb
aabb
```

Linguagem:

```text id="b6k0qm"
L = {aⁿbᵐ | n ≥ 0 e m ≥ 1}
```

Regex equivalente:

```text id="n22i14"
a*b+
```

---

## 52.3 Máquina associada

A máquina associada às linguagens regulares é o autômato finito.

```text id="zlcs93"
Tipo 3 → Autômato finito
```

Autômatos finitos possuem memória limitada.

Eles são adequados para padrões simples, como:

```text id="4dp68i"
termina com 1
começa com abc
contém determinado símbolo
possui número par de zeros
segue formato de token
```

---

# 53. Gramáticas Tipo 2 — Livres de contexto

As gramáticas do Tipo 2 são chamadas de gramáticas livres de contexto.

Elas possuem produções no formato:

```text id="mbwqcx"
A → α
```

Onde:

```text id="m55wfu"
A é um único símbolo não terminal
α é uma cadeia de terminais e/ou não terminais
```

O lado esquerdo deve conter apenas um não terminal.

---

## 53.1 Exemplo

```text id="wr6f9l"
S → aSb | ab
```

Essa gramática é livre de contexto.

Ela gera:

```text id="di8cn1"
ab
aabb
aaabbb
aaaabbbb
```

Linguagem:

```text id="myvdci"
L = {aⁿbⁿ | n ≥ 1}
```

Essa linguagem não é regular, pois exige contagem equivalente entre `a` e `b`.

Mas é livre de contexto, pois pode ser reconhecida por um autômato com pilha.

---

## 53.2 Máquina associada

A máquina associada às linguagens livres de contexto é o autômato com pilha.

```text id="572hg9"
Tipo 2 → Autômato com pilha
```

A pilha permite armazenar informações temporárias.

Exemplo:

Para reconhecer:

```text id="d4tnyh"
aⁿbⁿ
```

o autômato pode:

```text id="65f24d"
empilhar um símbolo para cada a
desempilhar um símbolo para cada b
aceitar se a pilha esvaziar corretamente
```

---

## 53.3 Aplicações em compiladores

Gramáticas livres de contexto são extremamente importantes em compiladores.

Elas descrevem:

```text id="lj8got"
expressões aritméticas
comandos
blocos
declarações
estruturas aninhadas
listas
parênteses
chamadas de função
```

A análise sintática de linguagens de programação é, em grande parte, baseada em gramáticas livres de contexto.

---

# 54. Gramáticas Tipo 1 — Sensíveis ao contexto

Gramáticas sensíveis ao contexto são mais expressivas que as livres de contexto e menos gerais que as irrestritas.

Elas permitem que uma substituição dependa do contexto em que um símbolo aparece.

Formato geral:

```text id="pqbuqw"
αAβ → αγβ
```

Onde:

```text id="dq1ek6"
A é um não terminal
α e β são contextos
γ é uma cadeia não vazia
```

A ideia é:

```text id="5iimjw"
A só pode ser substituído por γ quando aparece entre α e β.
```

---

## 54.1 Restrição de tamanho

Em gramáticas sensíveis ao contexto, as produções normalmente não diminuem o tamanho da cadeia.

Ou seja:

```text id="qad0mo"
|lado direito| ≥ |lado esquerdo|
```

com exceções controladas para a palavra vazia em algumas definições formais.

---

## 54.2 Exemplo clássico

A linguagem:

```text id="9rpyb0"
L = {aⁿbⁿcⁿ | n ≥ 1}
```

é sensível ao contexto.

Exemplos:

```text id="9bnk18"
abc
aabbcc
aaabbbccc
aaaabbbbcccc
```

Ela exige a mesma quantidade de:

```text id="747cqy"
a
b
c
```

Esse controle triplo não pode ser feito por autômato finito nem por autômato com pilha simples.

---

## 54.3 Máquina associada

A máquina associada às linguagens sensíveis ao contexto é o autômato linearmente limitado.

```text id="tjd3sb"
Tipo 1 → Autômato linearmente limitado
```

Essa máquina é mais poderosa que o autômato com pilha, mas possui memória limitada linearmente ao tamanho da entrada.

---

# 55. Gramáticas Tipo 0 — Irrestritas

As gramáticas do Tipo 0 são as mais gerais.

Elas possuem poucas restrições sobre as produções.

Formato geral:

```text id="fs7p5l"
α → β
```

Onde:

```text id="cgbok8"
α e β são cadeias de terminais e/ou não terminais
α deve conter pelo menos um não terminal
```

Esse tipo de gramática pode representar linguagens recursivamente enumeráveis.

---

## 55.1 Máquina associada

A máquina associada às linguagens Tipo 0 é a Máquina de Turing.

```text id="zfy19q"
Tipo 0 → Máquina de Turing
```

A Máquina de Turing é um dos modelos computacionais mais gerais da teoria da computação.

---

## 55.2 Poder expressivo

As gramáticas irrestritas conseguem representar linguagens muito complexas.

Por serem muito gerais, elas são teoricamente poderosas, mas menos práticas para definir sintaxes de linguagens de programação comuns.

---

# 56. Comparação entre os tipos da Hierarquia de Chomsky

| Tipo | Nome                 | Produções           | Exemplo de linguagem                  | Máquina                       |
| ---- | -------------------- | ------------------- | ------------------------------------- | ----------------------------- |
| 0    | Irrestrita           | `α → β`             | Linguagens recursivamente enumeráveis | Máquina de Turing             |
| 1    | Sensível ao contexto | `αAβ → αγβ`         | `{aⁿbⁿcⁿ}`                            | Autômato linearmente limitado |
| 2    | Livre de contexto    | `A → α`             | `{aⁿbⁿ}`                              | Autômato com pilha            |
| 3    | Regular              | `A → aB` ou `A → a` | `[01]*1`                              | Autômato finito               |

---

## 56.1 Ordem de poder

Do mais poderoso para o mais restrito:

```text id="jma8uu"
Tipo 0 > Tipo 1 > Tipo 2 > Tipo 3
```

Em termos de inclusão:

```text id="dd8il4"
Tipo 0 ⊃ Tipo 1 ⊃ Tipo 2 ⊃ Tipo 3
```

Do mais simples para o mais geral:

```text id="f371vn"
Tipo 3 ⊂ Tipo 2 ⊂ Tipo 1 ⊂ Tipo 0
```

---

## 56.2 Como memorizar

```text id="lra8ky"
0 contém todos.
3 está dentro de todos.
```

Ou:

```text id="iw3ma4"
Regular
⊂ Livre de contexto
⊂ Sensível ao contexto
⊂ Irrestrita
```

---

# 57. Como classificar uma gramática

Para classificar uma gramática, observe as produções.

## 57.1 Passo 1 — Verifique se é regular

Veja se todas as produções seguem um formato linear.

Exemplo regular:

```text id="b16sq1"
S → aS | b
```

Formato:

```text id="iq1tqi"
A → aB
A → a
```

Se sim, a gramática é Tipo 3.

---

## 57.2 Passo 2 — Verifique se é livre de contexto

Se o lado esquerdo de cada produção possui apenas um não terminal, a gramática é livre de contexto.

Exemplo:

```text id="809m78"
S → aSb | ab
```

O lado esquerdo é apenas `S`.

Logo:

```text id="x39h5t"
Tipo 2
```

Mesmo que o lado direito tenha vários símbolos, continua sendo livre de contexto.

---

## 57.3 Passo 3 — Verifique se é sensível ao contexto

Se as produções dependem de símbolos ao redor e não diminuem o tamanho da cadeia, pode ser Tipo 1.

Exemplo:

```text id="65cr0v"
aAb → aXb
```

O símbolo `A` só é substituído quando está no contexto entre `a` e `b`.

---

## 57.4 Passo 4 — Se não se encaixa nas anteriores, pode ser irrestrita

Se a gramática possui regras muito livres, com cadeias arbitrárias no lado esquerdo, ela pode ser Tipo 0.

Exemplo:

```text id="2iksss"
AB → a
BaC → Cb
```

---

## 57.5 Regra prática

```text id="pk6iot"
Se parece regex/autômato finito → Tipo 3.
Se tem um único não terminal à esquerda → Tipo 2.
Se depende de contexto e não contrai → Tipo 1.
Se é totalmente geral → Tipo 0.
```

---

# 58. Linguagens regulares, livres de contexto e sensíveis ao contexto

## 58.1 Linguagem regular

Exemplo:

```text id="x5h1fn"
L = {w ∈ {0,1}* | w termina com 1}
```

Regex:

```text id="nn1a9l"
[01]*1
```

Autômato finito possível.

Classificação:

```text id="r3hm1m"
Tipo 3
```

---

## 58.2 Linguagem livre de contexto

Exemplo:

```text id="911dzv"
L = {aⁿbⁿ | n ≥ 0}
```

Gramática:

```text id="pss1gz"
S → aSb | ε
```

Classificação:

```text id="obljkt"
Tipo 2
```

Não é regular porque exige contagem igual entre `a` e `b`.

---

## 58.3 Linguagem sensível ao contexto

Exemplo:

```text id="gbp14w"
L = {aⁿbⁿcⁿ | n ≥ 1}
```

Classificação:

```text id="pi77gv"
Tipo 1
```

Não é livre de contexto porque exige três contagens sincronizadas.

---

# 59. Gramáticas, expressões regulares e autômatos

Existe uma relação importante entre os modelos formais.

```text id="clb1jr"
Expressão regular
⇔ Gramática regular
⇔ Autômato finito
```

Esses três modelos descrevem linguagens regulares.

Exemplo:

Linguagem:

```text id="r7pyjy"
cadeias binárias que terminam em 1
```

Regex:

```text id="9o28zq"
[01]*1
```

Autômato:

```text id="wt5gw7"
q0 --0--> q0
q0 --1--> q1
q1 --0--> q0
q1 --1--> q1
```

Gramática regular:

```text id="m7du74"
S → 0S | 1A
A → 0S | 1A | ε
```

Estado final:

```text id="7l2bid"
A
```

A gramática, o autômato e a regex representam a mesma linguagem.

---

# 60. Gramáticas e análise sintática

A análise sintática é a etapa do compilador responsável por verificar se a sequência de tokens segue a gramática da linguagem.

A análise léxica transforma caracteres em tokens.

```text id="rpu0zj"
caracteres → tokens
```

A análise sintática transforma tokens em estrutura.

```text id="0so7jh"
tokens → árvore sintática
```

Exemplo:

```c id="2x9ssf"
if (x > 0) y = 1;
```

Tokens:

```text id="qyx0ys"
IF
ABRE_PAR
IDENT
MAIOR
NUM
FECHA_PAR
IDENT
ATRIB
NUM
PONTO_E_VIRGULA
```

A gramática define se essa sequência forma um comando `if` válido.

---

## 60.1 Exemplo de erro sintático

Código:

```c id="30dx18"
if x > 0) y = 1;
```

Esse código possui tokens válidos, mas a estrutura está errada.

O problema não é léxico.

O problema é sintático.

A gramática esperaria algo como:

```text id="3on0af"
if "(" expressão ")" comando
```

Mas recebeu:

```text id="wqjiug"
if expressão ")" comando
```

Falta o parêntese de abertura.

---

# 61. Gramáticas na prática de compiladores

Em um compilador real, a gramática é usada para:

```text id="8fvlk6"
definir a sintaxe da linguagem
construir o parser
detectar erros sintáticos
produzir árvore sintática
organizar precedência de operadores
organizar associatividade
representar comandos e expressões
preparar a análise semântica
```

A árvore sintática gerada será usada posteriormente para:

```text id="vdvu2t"
verificação de tipos
verificação de escopo
geração de código intermediário
otimização
geração de código final
```

---

# 62. Tabela comparativa final

| Conceito         | Função                                      |
| ---------------- | ------------------------------------------- |
| Gramática        | Define regras de formação de sentenças      |
| Produção         | Regra de substituição                       |
| Terminal         | Símbolo final da linguagem                  |
| Não terminal     | Símbolo auxiliar da derivação               |
| Símbolo inicial  | Ponto de partida da derivação               |
| Derivação        | Aplicação sucessiva de produções            |
| Forma sentencial | Etapa intermediária da derivação            |
| Sentença         | Cadeia final formada só por terminais       |
| Árvore sintática | Representação hierárquica da sentença       |
| Ambiguidade      | Mais de uma estrutura para a mesma sentença |
| Chomsky          | Classificação das gramáticas e linguagens   |

---

# 63. Resumo da Parte 4

Esta parte apresentou gramáticas formais, derivações, árvores sintáticas, ambiguidade e Hierarquia de Chomsky.

Os principais pontos são:

```text id="dfseap"
Gramática
→ sistema formal que gera linguagens

G = (V, Σ, P, S)
→ definição formal de uma gramática

V
→ não terminais

Σ
→ terminais

P
→ produções

S
→ símbolo inicial
```

Derivação:

```text id="26wvxl"
aplicação de regras de produção
para gerar uma palavra da linguagem
```

Árvore sintática:

```text id="ebjkzh"
representação hierárquica da estrutura gramatical
```

Ambiguidade:

```text id="fsm8pd"
ocorre quando uma sentença possui mais de uma árvore sintática possível
```

Hierarquia de Chomsky:

```text id="84gm7n"
Tipo 0 → Irrestrita
Tipo 1 → Sensível ao contexto
Tipo 2 → Livre de contexto
Tipo 3 → Regular
```

Relação de inclusão:

```text id="v4b6r9"
Tipo 3 ⊂ Tipo 2 ⊂ Tipo 1 ⊂ Tipo 0
```

Ou:

```text id="q50l0r"
Tipo 0 contém todos.
Tipo 3 é o mais restrito.
```

Exemplos fundamentais:

```text id="1kmr1p"
[01]*1
→ linguagem regular
→ Tipo 3

S → aSb | ab
→ gera aⁿbⁿ
→ Tipo 2

L = {aⁿbⁿcⁿ | n ≥ 1}
→ linguagem sensível ao contexto
→ Tipo 1
```

Ideia central:

```text id="86v8nu"
Gramáticas definem como sentenças válidas são formadas.
Derivações mostram como palavras são geradas.
Árvores sintáticas mostram a estrutura dessas palavras.
A Hierarquia de Chomsky organiza o poder das gramáticas.
```

---

# 64. O front-end de um compilador

O **front-end** de um compilador é a parte responsável por analisar o código-fonte e verificar se ele está correto de acordo com as regras da linguagem.

Ele não se preocupa inicialmente com a geração do código final. Seu objetivo principal é transformar o texto do programa em representações estruturadas e semanticamente válidas.

O fluxo clássico é:

```text
Código-fonte
→ Análise léxica
→ Tokens
→ Análise sintática
→ Árvore sintática / AST
→ Análise semântica
→ Programa validado
```

De maneira geral:

```text
Análise léxica    → verifica palavras
Análise sintática → verifica estrutura
Análise semântica → verifica significado
```

Cada fase trabalha em um nível diferente de abstração.

| Fase              | Entrada                | Saída                       | Pergunta principal                    |
| ----------------- | ---------------------- | --------------------------- | ------------------------------------- |
| Análise léxica    | Caracteres             | Tokens                      | As palavras da linguagem são válidas? |
| Análise sintática | Tokens                 | Árvore sintática / AST      | A estrutura da sentença é válida?     |
| Análise semântica | Árvore sintática / AST | Programa anotado e validado | O significado faz sentido?            |

Exemplo:

```c
int x = "texto";
```

Esse código pode passar pela análise léxica, pois seus símbolos são reconhecíveis.

Também pode passar parcialmente pela análise sintática, pois possui uma estrutura de declaração.

Mas falha na análise semântica, porque uma variável `int` está recebendo uma string.

---

# 65. Análise léxica

A **análise léxica** é a primeira etapa do front-end de um compilador.

Ela recebe o código-fonte como uma sequência de caracteres e produz uma sequência de tokens.

```text
Caracteres → Tokens
```

O componente responsável por essa etapa é chamado de:

```text
analisador léxico
scanner
lexer
tokenizer
```

A função do analisador léxico é separar o código-fonte em unidades significativas.

Exemplo:

```c
x = 10;
```

Sequência de caracteres:

```text
x
=
1
0
;
```

Sequência de tokens:

```text
IDENTIFICADOR(x)
ATRIBUICAO(=)
NUMERO(10)
PONTO_E_VIRGULA(;)
```

---

## 65.1 Objetivos da análise léxica

A análise léxica possui vários objetivos:

```text
1. Ler o código-fonte caractere por caractere.
2. Agrupar caracteres em lexemas.
3. Classificar lexemas em tokens.
4. Ignorar espaços em branco, quebras de linha e comentários quando apropriado.
5. Reconhecer palavras reservadas.
6. Reconhecer identificadores.
7. Reconhecer números, operadores, delimitadores e literais.
8. Detectar erros léxicos.
9. Enviar tokens para o analisador sintático.
```

A análise léxica simplifica o trabalho do parser.

Em vez de o analisador sintático lidar com caracteres individuais, ele recebe unidades já classificadas.

---

## 65.2 Token

Um **token** é uma categoria léxica.

Ele representa o tipo de uma unidade reconhecida no código-fonte.

Exemplos de tokens:

```text
IDENTIFICADOR
NUMERO_INTEIRO
NUMERO_REAL
PALAVRA_RESERVADA
OPERADOR_ARITMETICO
OPERADOR_RELACIONAL
DELIMITADOR
LITERAL_STRING
PONTO_E_VIRGULA
```

Exemplo:

```c
idade = 20;
```

Tokens:

```text
IDENTIFICADOR
ATRIBUICAO
NUMERO_INTEIRO
PONTO_E_VIRGULA
```

---

## 65.3 Lexema

Um **lexema** é o texto real do código-fonte que foi reconhecido.

Exemplo:

```c
contador = 10;
```

Lexemas:

```text
contador
=
10
;
```

Tokens correspondentes:

```text
IDENTIFICADOR
ATRIBUICAO
NUMERO_INTEIRO
PONTO_E_VIRGULA
```

---

## 65.4 Padrão

Um **padrão** é a regra que define quais lexemas pertencem a determinado token.

Normalmente, padrões léxicos podem ser descritos por expressões regulares.

Exemplo:

```text
IDENTIFICADOR → [A-Za-z_][A-Za-z0-9_]*
```

Esse padrão aceita:

```text
x
contador
nome_completo
valor123
```

Rejeita:

```text
123abc
9valor
nome-completo
```

---

## 65.5 Token, lexema e padrão

| Conceito | Explicação          | Exemplo                  |
| -------- | ------------------- | ------------------------ |
| Token    | Categoria           | IDENTIFICADOR            |
| Lexema   | Texto encontrado    | contador                 |
| Padrão   | Regra que reconhece | `[A-Za-z_][A-Za-z0-9_]*` |

Exemplo completo:

```c
int contador = 10;
```

| Lexema     | Token             | Padrão                   |
| ---------- | ----------------- | ------------------------ |
| `int`      | PALAVRA_RESERVADA | `int`                    |
| `contador` | IDENTIFICADOR     | `[A-Za-z_][A-Za-z0-9_]*` |
| `=`        | ATRIBUICAO        | `=`                      |
| `10`       | NUMERO_INTEIRO    | `[0-9]+`                 |
| `;`        | PONTO_E_VIRGULA   | `;`                      |

---

# 66. Categorias comuns de tokens

Em linguagens de programação, os tokens mais comuns são:

```text
palavras reservadas
identificadores
constantes numéricas
literais string
operadores
delimitadores
símbolos de pontuação
comentários
```

---

## 66.1 Palavras reservadas

Palavras reservadas são palavras com significado fixo na linguagem.

Exemplos em linguagens estilo C:

```text
if
else
while
for
return
int
float
char
void
struct
```

Elas não podem ser usadas livremente como identificadores.

Exemplo:

```c
int if = 10;
```

Esse código é inválido porque `if` é uma palavra reservada.

---

## 66.2 Identificadores

Identificadores são nomes definidos pelo programador.

Podem representar:

```text
variáveis
funções
constantes
tipos
parâmetros
classes
métodos
```

Exemplos:

```text
x
idade
contador
soma
calcularMedia
nome_usuario
```

Regex comum para identificadores:

```text
[A-Za-z_][A-Za-z0-9_]*
```

---

## 66.3 Constantes numéricas

Constantes numéricas representam valores literais.

Exemplos:

```text
10
0
123
3.14
2.5
1E10
```

Padrão simples para inteiro:

```text
[0-9]+
```

Padrão simples para real:

```text
[0-9]+\.[0-9]+
```

Padrão mais amplo para números com expoente:

```text
[+-]?([0-9]+(\.[0-9]+)?|\.[0-9]+)([Ee][+-]?[0-9]+)?
```

Esse padrão aceita:

```text
10
-10
3.14
.5
1E10
2.5E-3
```

---

## 66.4 Literais string

Literais string são sequências de caracteres entre aspas.

Exemplo:

```c
"Olá, mundo!"
```

Regex simplificada:

```text
"[^"]*"
```

Essa regex aceita uma sequência entre aspas sem aspas internas.

Uma versão mais realista precisa considerar caracteres escapados:

```text
"([^"\\]|\\.)*"
```

Aceita:

```text
"texto"
"linha\n"
"aspas: \""
```

---

## 66.5 Operadores

Operadores representam operações.

Exemplos:

```text
+
-
*
/
%
=
==
!=
<
>
<=
>=
&&
||
!
++
--
```

Um analisador léxico precisa reconhecer operadores compostos antes dos operadores simples.

Exemplo:

```text
>=
```

deve ser reconhecido como um único token, e não como:

```text
>
=
```

---

## 66.6 Delimitadores e pontuação

Delimitadores organizam a estrutura do código.

Exemplos:

```text
(
)
{
}
[
]
;
,
.
:
```

No código:

```c
printf("%d", x);
```

temos delimitadores como:

```text
(
,
)
;
```

---

## 66.7 Comentários

Comentários geralmente são ignorados pelo analisador léxico, pois não alteram a estrutura sintática do programa.

Comentário de linha:

```c
// isto é um comentário
```

Comentário de bloco:

```c
/*
 isto é um comentário
*/
```

O analisador léxico pode reconhecer comentários apenas para descartá-los.

---

## 66.8 Espaços em branco

Espaços, tabs e quebras de linha normalmente são ignorados.

Padrão comum:

```text
[ \t\n\r]+
```

Entretanto, algumas linguagens usam indentação como parte da sintaxe, como Python.

Nesse caso, espaços e quebras de linha podem gerar tokens especiais, como:

```text
INDENT
DEDENT
NEWLINE
```

---

# 67. Exemplo completo de tokenização

Considere o código:

```c
for(i = 0; i < 20; i++) printf("%d", i);
```

Tokens:

| Nº | Lexema   | Token               |
| -- | -------- | ------------------- |
| 1  | `for`    | PALAVRA_RESERVADA   |
| 2  | `(`      | ABRE_PAR            |
| 3  | `i`      | IDENTIFICADOR       |
| 4  | `=`      | ATRIBUICAO          |
| 5  | `0`      | NUMERO_INTEIRO      |
| 6  | `;`      | PONTO_E_VIRGULA     |
| 7  | `i`      | IDENTIFICADOR       |
| 8  | `<`      | OPERADOR_RELACIONAL |
| 9  | `20`     | NUMERO_INTEIRO      |
| 10 | `;`      | PONTO_E_VIRGULA     |
| 11 | `i`      | IDENTIFICADOR       |
| 12 | `++`     | OPERADOR_INCREMENTO |
| 13 | `)`      | FECHA_PAR           |
| 14 | `printf` | IDENTIFICADOR       |
| 15 | `(`      | ABRE_PAR            |
| 16 | `"%d"`   | LITERAL_STRING      |
| 17 | `,`      | VIRGULA             |
| 18 | `i`      | IDENTIFICADOR       |
| 19 | `)`      | FECHA_PAR           |
| 20 | `;`      | PONTO_E_VIRGULA     |

A análise léxica não decide se o `for` está estruturalmente correto.

Ela apenas identifica as unidades léxicas.

Quem verifica a estrutura do comando `for` é a análise sintática.

---

# 68. Regra do maior encaixe

A **regra do maior encaixe**, também chamada de **maximal munch**, determina que o analisador léxico deve escolher o maior lexema possível a partir da posição atual.

Exemplo:

```c
a >= b
```

Ao encontrar `>`, o analisador percebe que pode formar:

```text
>
>=
```

Como `>=` é o maior lexema válido, ele escolhe:

```text
OPERADOR_MAIOR_IGUAL
```

e não:

```text
OPERADOR_MAIOR
ATRIBUICAO
```

---

## 68.1 Exemplo com `i+++5`

Código:

```c
i+++5
```

A tokenização correta é:

```text
IDENTIFICADOR(i)
OPERADOR_INCREMENTO(++)
OPERADOR_SOMA(+)
NUMERO_INTEIRO(5)
```

Ou seja:

```text
i ++ + 5
```

Não é:

```text
i + + + 5
```

porque `++` é um lexema maior e válido.

---

## 68.2 Exemplo com `ifx`

Código:

```c
ifx
```

Pode parecer que deveria ser:

```text
if
x
```

Mas pelo maior encaixe, o analisador consome o maior lexema válido:

```text
ifx
```

Como `ifx` é um identificador válido, o token é:

```text
IDENTIFICADOR(ifx)
```

Já o lexema:

```text
if
```

sozinho é reconhecido como palavra reservada.

---

## 68.3 Empate entre regras

Quando dois padrões reconhecem lexemas com o mesmo tamanho, usa-se prioridade.

Exemplo:

```text
if
```

Pode casar com:

```text
PALAVRA_RESERVADA
IDENTIFICADOR
```

Como o tamanho é o mesmo, a prioridade normalmente define que palavras reservadas vêm antes de identificadores.

Resultado:

```text
PALAVRA_RESERVADA(if)
```

---

# 69. Erros léxicos

Um erro léxico ocorre quando o analisador encontra uma sequência de caracteres que não corresponde a nenhum token válido da linguagem.

Exemplo:

```c
int x = 10 @ 2;
```

Se `@` não pertence à linguagem, há erro léxico.

Outros exemplos:

```c
int número = 10;
```

Pode ser erro léxico em uma linguagem que não permite acentos em identificadores.

```c
char c = 'ab';
```

Pode gerar erro léxico ou sintático, dependendo das regras da linguagem.

```c
string s = "texto;
```

Pode gerar erro léxico por literal string não fechado.

---

## 69.1 Tipos comuns de erro léxico

```text
símbolo inválido
string não fechada
comentário não fechado
número mal formado
caractere fora do alfabeto
lexema não reconhecido
```

Exemplos:

| Código          | Possível erro          |
| --------------- | ---------------------- |
| `x = 10 @ 2;`   | símbolo inválido       |
| `"abc`          | string não fechada     |
| `12.3.4`        | número mal formado     |
| `/* comentário` | comentário não fechado |

---

# 70. Implementação conceitual de um analisador léxico

Um analisador léxico pode ser implementado usando autômatos finitos.

A ideia é:

```text
regex dos tokens
→ autômatos finitos
→ scanner
→ sequência de tokens
```

Exemplo de função simples para reconhecer identificadores:

```c
#include <ctype.h>

int isIdentifier(const char *s)
{
    if (!(isalpha(s[0]) || s[0] == '_'))
        return 0;

    for (int i = 1; s[i] != '\0'; i++)
    {
        if (!(isalnum(s[i]) || s[i] == '_'))
            return 0;
    }

    return 1;
}
```

Essa função implementa a lógica da regex:

```text
[A-Za-z_][A-Za-z0-9_]*
```

---

# 71. Análise sintática

A **análise sintática** é a etapa que verifica se a sequência de tokens obedece à gramática da linguagem.

Ela ocorre depois da análise léxica.

```text
Tokens → Estrutura sintática
```

O componente responsável por essa etapa é chamado de:

```text
analisador sintático
parser
```

A análise léxica responde:

```text
Essas palavras existem na linguagem?
```

A análise sintática responde:

```text
Essas palavras estão organizadas corretamente?
```

---

## 71.1 Exemplo intuitivo

Código correto:

```c
if (x > 0) y = 1;
```

Tokens:

```text
IF
ABRE_PAR
IDENTIFICADOR
OPERADOR_MAIOR
NUMERO
FECHA_PAR
IDENTIFICADOR
ATRIBUICAO
NUMERO
PONTO_E_VIRGULA
```

A análise sintática verifica que isso segue uma estrutura como:

```text
if "(" expressão ")" comando
```

Código incorreto:

```c
if x > 0) y = 1;
```

Os tokens são reconhecíveis, mas a estrutura está errada.

Falta o `(` após `if`.

Portanto, o erro é sintático.

---

## 71.2 Entrada e saída do parser

Entrada:

```text
sequência de tokens
```

Saída:

```text
árvore sintática
derivação
AST
mensagem de erro sintático
```

Exemplo de entrada:

```text
IF
ABRE_PAR
IDENT(x)
MAIOR
NUM(0)
FECHA_PAR
IDENT(y)
ATRIB
NUM(1)
PONTO_E_VIRGULA
```

Saída conceitual:

```text
ComandoIf
├── Condição
│   ├── x
│   ├── >
│   └── 0
└── Comando
    ├── y
    ├── =
    └── 1
```

---

# 72. Gramática e análise sintática

A análise sintática depende de uma gramática.

Exemplo:

```text
<comando> ::= <atribuicao> | <condicional>

<atribuicao> ::= IDENT "=" <expressao> ";"

<condicional> ::= "if" "(" <expressao> ")" <comando>

<expressao> ::= IDENT | NUM | <expressao> ">" <expressao>
```

Essa gramática define comandos válidos.

A sequência:

```c
if (x > 0) y = 1;
```

pode ser derivada pela gramática.

A sequência:

```c
if x > 0) y = 1;
```

não pode, porque a gramática exige `(` depois de `if`.

---

# 73. Árvore sintática

A árvore sintática representa a estrutura de uma sentença de acordo com a gramática.

Em uma árvore sintática:

```text
raiz        → símbolo inicial
nós internos → não terminais
folhas      → terminais
```

Exemplo:

```text
<atribuicao> ::= IDENT "=" <expressao> ";"
<expressao> ::= NUM
```

Código:

```c
x = 10;
```

Árvore sintática:

```text
        <atribuicao>
        /    |    \     \
     IDENT   =  <expr>   ;
       |          |
       x         NUM
                 |
                 10
```

As folhas da árvore, lidas da esquerda para a direita, formam a sentença original.

---

# 74. AST — Árvore Sintática Abstrata

A **AST**, ou **Abstract Syntax Tree**, é uma versão mais enxuta da árvore sintática.

A árvore sintática concreta mostra detalhes da gramática.

A AST mantém apenas as informações essenciais para as próximas etapas do compilador.

Exemplo:

Código:

```c
x = 10 + 20;
```

Árvore sintática concreta pode incluir:

```text
<cmd>
<atribuicao>
<expressao>
<termo>
<fator>
;
=
+
```

AST simplificada:

```text
Atribuicao
├── Identificador: x
└── Soma
    ├── Numero: 10
    └── Numero: 20
```

A AST é mais útil para análise semântica e geração de código.

---

## 74.1 Árvore sintática concreta x AST

| Conceito                  | Característica                          |
| ------------------------- | --------------------------------------- |
| Árvore sintática concreta | Representa toda a derivação gramatical  |
| AST                       | Representa apenas a estrutura essencial |
| Árvore concreta           | Mais próxima da gramática               |
| AST                       | Mais próxima do significado do programa |

Exemplo:

```c
x = (10);
```

Árvore concreta pode representar os parênteses.

AST pode representar apenas:

```text
Atribuicao
├── x
└── 10
```

porque os parênteses não alteram o significado nesse caso.

---

# 75. Derivações na análise sintática

Uma derivação mostra como uma sentença pode ser gerada a partir do símbolo inicial da gramática.

Exemplo de gramática:

```text
E  → T E'
E' → + T E' | ε
T  → F T'
T' → * F T' | ε
F  → id
```

Sentença:

```text
id + id * id
```

Derivação:

```text
E
⇒ T E'
⇒ F T' E'
⇒ id T' E'
⇒ id E'
⇒ id + T E'
⇒ id + F T' E'
⇒ id + id T' E'
⇒ id + id * F T' E'
⇒ id + id * id T' E'
⇒ id + id * id E'
⇒ id + id * id
```

Essa gramática dá precedência maior para `*` do que para `+`.

Portanto:

```text
id + id * id
```

é interpretado como:

```text
id + (id * id)
```

---

# 76. Precedência e associatividade

A análise sintática precisa respeitar regras de precedência e associatividade.

## 76.1 Precedência

Precedência define qual operador deve ser agrupado primeiro.

Exemplo:

```c
5 + 4 * 3
```

A multiplicação possui maior precedência.

Logo:

```text
5 + (4 * 3)
```

Resultado:

```text
17
```

Se fosse agrupado como:

```text
(5 + 4) * 3
```

resultado seria:

```text
27
```

Por isso, a gramática precisa eliminar ambiguidades.

---

## 76.2 Associatividade

Associatividade define como operadores de mesma precedência são agrupados.

Exemplo:

```c
a - b - c
```

Se `-` é associativo à esquerda:

```text
(a - b) - c
```

Se fosse associativo à direita:

```text
a - (b - c)
```

Em muitas linguagens, operadores aritméticos como `+`, `-`, `*` e `/` são associativos à esquerda.

---

# 77. Ambiguidade sintática

Uma gramática é ambígua quando uma sentença pode possuir mais de uma árvore sintática válida.

Exemplo de gramática ambígua:

```text
E → E + E | E * E | id
```

Sentença:

```text
id + id * id
```

Interpretação 1:

```text
id + (id * id)
```

Interpretação 2:

```text
(id + id) * id
```

Isso é um problema porque o compilador precisa escolher apenas uma interpretação.

Uma gramática não ambígua pode separar níveis:

```text
E → E + T | T
T → T * F | F
F → id
```

Assim:

```text
E → soma
T → multiplicação
F → identificadores, números ou parênteses
```

---

# 78. Tipos de analisadores sintáticos

Existem diferentes estratégias de parsing.

As principais são:

```text
descendente
ascendente
```

---

## 78.1 Parser descendente

O parser descendente começa pelo símbolo inicial da gramática e tenta derivar a entrada.

Fluxo:

```text
Símbolo inicial → tokens da entrada
```

Ele trabalha de cima para baixo.

Também é chamado de:

```text
top-down parser
```

Exemplo:

```text
E → T E'
```

O parser começa por `E` e tenta expandir até chegar aos tokens.

---

## 78.2 Parser ascendente

O parser ascendente começa pelos tokens da entrada e tenta reduzi-los até o símbolo inicial.

Fluxo:

```text
tokens da entrada → símbolo inicial
```

Também é chamado de:

```text
bottom-up parser
```

Ele tenta reconhecer partes da entrada e reduzi-las a não terminais.

Exemplo:

```text
id + id
```

Pode ser reduzido progressivamente para:

```text
E
```

---

## 78.3 Comparação

| Tipo        | Direção                           | Ideia                |
| ----------- | --------------------------------- | -------------------- |
| Descendente | Do símbolo inicial para a entrada | Expande produções    |
| Ascendente  | Da entrada para o símbolo inicial | Reduz sentenças      |
| Top-down    | Raiz para folhas                  | Gera derivação       |
| Bottom-up   | Folhas para raiz                  | Reconstrói derivação |

---

# 79. Erros sintáticos

Um erro sintático ocorre quando a sequência de tokens não segue a gramática da linguagem.

Exemplos:

```c
if (x > 0 {
    y = 1;
}
```

Erro:

```text
falta fechar parêntese
```

Outro exemplo:

```c
x = 10
y = 20;
```

Erro possível:

```text
falta ponto e vírgula após x = 10
```

Outro exemplo:

```c
while x < 10) {
    x++;
}
```

Erro:

```text
falta abrir parêntese após while
```

---

## 79.1 Diferença entre erro léxico e sintático

Código:

```c
x = 10 @ 2;
```

Se `@` não existe na linguagem, é erro léxico.

Código:

```c
if (x > 0 {
```

Todos os símbolos podem existir, mas a estrutura está incorreta.

Logo, é erro sintático.

---

# 80. Análise semântica

A **análise semântica** verifica se as construções sintaticamente corretas possuem significado válido.

Ela normalmente ocorre depois da análise sintática.

```text
Árvore sintática / AST → AST anotada e semanticamente validada
```

A análise sintática responde:

```text
A estrutura está correta?
```

A análise semântica responde:

```text
Essa estrutura faz sentido?
```

Exemplo:

```c
int x = "texto";
```

A estrutura está correta:

```text
tipo identificador = expressão ;
```

Mas o significado é inválido:

```text
int não deve receber string
```

Portanto, é erro semântico.

---

# 81. Objetivos da análise semântica

A análise semântica verifica:

```text
tipos
declarações
escopos
atribuições
conversões
retornos
parâmetros
chamadas de função
redeclarações
uso de identificadores
compatibilidade de operadores
```

Essa etapa garante que o programa não apenas esteja bem escrito estruturalmente, mas também coerente de acordo com as regras da linguagem.

---

# 82. Tabela de símbolos

A **tabela de símbolos** é uma estrutura de dados usada pelo compilador para armazenar informações sobre identificadores.

Ela pode armazenar:

```text
nome
tipo
categoria
escopo
endereço
linha de declaração
parâmetros
tipo de retorno
modificadores
```

Exemplo:

```c
int x;
float media;
int soma(int a, int b);
```

Tabela conceitual:

| Nome    | Categoria | Tipo          | Escopo       |
| ------- | --------- | ------------- | ------------ |
| `x`     | variável  | int           | global/local |
| `media` | variável  | float         | global/local |
| `soma`  | função    | int(int, int) | global       |
| `a`     | parâmetro | int           | função soma  |
| `b`     | parâmetro | int           | função soma  |

---

## 82.1 Inserção na tabela de símbolos

Quando o parser encontra uma declaração, o compilador insere o identificador na tabela.

Exemplo:

```c
int idade;
```

A tabela recebe:

```text
nome: idade
tipo: int
categoria: variável
escopo: atual
```

---

## 82.2 Busca na tabela de símbolos

Quando o compilador encontra o uso de um identificador, ele busca esse nome na tabela.

Exemplo:

```c
idade = 20;
```

O compilador procura:

```text
idade
```

Se encontrar, verifica o tipo e o escopo.

Se não encontrar, gera erro semântico.

---

# 83. Verificação de declarações

A verificação de declarações garante que todo identificador usado foi previamente declarado.

Exemplo inválido:

```c
int main() {
    x = 10;
    return 0;
}
```

Erro:

```text
x não foi declarado
```

Correção:

```c
int main() {
    int x;
    x = 10;
    return 0;
}
```

---

## 83.1 Uso antes da declaração

Em linguagens como C, usar uma variável antes da declaração gera erro.

Exemplo:

```c
int main() {
    x = 10;
    int x;
    return 0;
}
```

Erro:

```text
x ainda não é conhecido pelo compilador no ponto em que foi usado
```

---

## 83.2 Declaração duplicada

Declarar o mesmo nome duas vezes no mesmo escopo geralmente é erro.

Exemplo:

```c
int main() {
    int a = 5;
    float a = 3.2;
    return 0;
}
```

Erro:

```text
a já foi declarado no escopo atual
```

---

# 84. Verificação de tipos

A verificação de tipos, ou **type checking**, garante que operações sejam feitas entre valores compatíveis.

Exemplo válido:

```c
int x = 10;
int y = 20;
int z = x + y;
```

Exemplo inválido:

```c
int x = "texto";
```

Erro:

```text
incompatibilidade entre int e string
```

---

## 84.1 Operadores e operandos

O compilador precisa verificar se os operandos fazem sentido para o operador.

Exemplo inválido:

```c
bool b = 5 + true;
```

Erro:

```text
operador aritmético aplicado a tipos incompatíveis
```

Outro exemplo:

```c
if ("abc" < 10) {
}
```

Erro:

```text
string não é comparável diretamente com número
```

---

## 84.2 Atribuições compatíveis

Em uma atribuição:

```c
x = expressão;
```

o compilador verifica se o tipo da expressão é compatível com o tipo de `x`.

Exemplo:

```c
int x;
x = 5.2;
```

Dependendo da linguagem, isso pode ser:

```text
erro
warning
conversão implícita
```

Em C, pode ocorrer conversão de `float` para `int`, com perda da parte decimal.

Resultado:

```text
x recebe 5
```

---

## 84.3 Conversão implícita

Conversão implícita, ou coerção, ocorre quando o compilador converte automaticamente um tipo em outro.

Exemplo:

```c
int a = 3;
float b = 2.5;
float c = a + b;
```

O valor `a` pode ser convertido implicitamente para `float`.

A operação ocorre como:

```text
(float) a + b
```

---

## 84.4 Conversão explícita

Conversão explícita, ou casting, ocorre quando o programador força a conversão.

Exemplo:

```c
int x;
x = (int) 5.2;
```

Resultado:

```text
x recebe 5
```

Outro exemplo:

```c
int a = 3;
float b = 2.5;
float c = a / (float) b;
```

Nesse caso, `b` é explicitamente tratado como `float`.

---

# 85. Tipagem estática e tipagem dinâmica

## 85.1 Tipagem estática

Na tipagem estática, os tipos são verificados em tempo de compilação.

Exemplos:

```text
C
Java
Pascal
TypeScript
```

Vantagens:

```text
mais segurança antes da execução
melhor previsibilidade
possibilidade de otimização
detecção antecipada de erros
```

Exemplo:

```c
int x = "texto";
```

O erro pode ser detectado antes de o programa executar.

---

## 85.2 Tipagem dinâmica

Na tipagem dinâmica, os tipos são verificados em tempo de execução.

Exemplos:

```text
Python
JavaScript
Ruby
```

Vantagens:

```text
maior flexibilidade
menos declarações explícitas
desenvolvimento mais rápido em alguns contextos
```

Desvantagens:

```text
alguns erros aparecem apenas durante a execução
menor previsibilidade
maior necessidade de testes
```

Exemplo em Python:

```python
x = 10
x = "texto"
```

Isso é permitido, pois o tipo está associado ao valor em tempo de execução, não rigidamente à variável.

---

# 86. Escopo

Escopo é a região do programa onde um identificador é visível e pode ser usado.

Exemplo:

```c
int x = 10;

void f() {
    printf("%d", x);
}
```

A variável `x` é global.

Logo, pode ser acessada dentro da função `f`.

---

## 86.1 Escopo global

Um identificador global é declarado fora das funções ou blocos principais.

Exemplo:

```c
int x = 5;

int main() {
    printf("%d", x);
}
```

`x` pode ser acessado dentro de `main`.

---

## 86.2 Escopo local

Um identificador local é declarado dentro de uma função ou bloco.

Exemplo:

```c
int main() {
    int y = 10;
    printf("%d", y);
}
```

`y` só existe dentro de `main`.

---

## 86.3 Escopo de bloco

Em C, blocos delimitados por `{}` criam escopos.

Exemplo:

```c
int main() {
    if (1) {
        int y = 5;
        printf("%d", y);
    }

    printf("%d", y);
}
```

Erro:

```text
y foi declarado dentro do bloco do if e não existe fora dele
```

---

## 86.4 Busca de identificadores

A busca por um identificador normalmente ocorre de dentro para fora.

```text
escopo atual
→ escopo externo
→ escopo global
```

Exemplo:

```c
int x = 1;

int main() {
    int y = 2;

    {
        int x = 3;
        printf("%d", x);
    }

    printf("%d", x);
}
```

Saída:

```text
3
1
```

No bloco interno, `x = 3` oculta o `x` global.

Fora do bloco, o `x` interno deixa de existir, então o `x` global volta a ser usado.

---

# 87. Sombreamento

Sombreamento, ou **shadowing**, ocorre quando um identificador declarado em um escopo interno possui o mesmo nome de outro identificador em escopo externo.

Exemplo:

```c
int x = 5;

void f() {
    int x = 10;
    printf("%d", x);
}

int main() {
    f();
    printf("%d", x);
}
```

Saída:

```text
10
5
```

Dentro de `f`, o `x` local sombreia o `x` global.

No `main`, o `x` global continua valendo `5`.

---

## 87.1 Sombreamento x redeclaração

Sombreamento:

```c
int x = 1;

void f() {
    int x = 2;
}
```

Pode ser permitido porque os `x` estão em escopos diferentes.

Redecclaração no mesmo escopo:

```c
int main() {
    int x = 1;
    float x = 2.0;
}
```

Geralmente é erro porque o mesmo nome foi declarado duas vezes no mesmo escopo.

---

# 88. Funções e análise semântica

A análise semântica também verifica funções.

Ela pode verificar:

```text
se a função foi declarada
se a quantidade de argumentos está correta
se os tipos dos argumentos são compatíveis
se o retorno corresponde ao tipo declarado
se há redeclaração incompatível da função
```

Exemplo:

```c
int soma(int a, int b);

int main() {
    float x = soma(2.5, 1);
}
```

O compilador precisa verificar se `2.5` pode ser usado onde se espera `int`.

Dependendo da linguagem, pode ocorrer:

```text
erro
warning
coerção implícita
```

---

## 88.1 Retorno incompatível

Exemplo inválido:

```c
int f() {
    return "abc";
}
```

Erro:

```text
a função deveria retornar int, mas retorna string
```

---

## 88.2 Parâmetros incompatíveis

Exemplo:

```c
int soma(int a, int b);

int main() {
    soma(10, "x");
}
```

Erro:

```text
o segundo argumento deveria ser int, mas recebeu string
```

---

## 88.3 Quantidade errada de argumentos

Exemplo:

```c
int soma(int a, int b);

int main() {
    soma(10);
}
```

Erro:

```text
a função soma espera dois argumentos, mas recebeu um
```

---

# 89. AST anotada semanticamente

Durante a análise semântica, a AST pode receber anotações.

Exemplo:

```c
int x;
x = 10 + 20;
```

AST inicial:

```text
Atribuicao
├── Identificador: x
└── Soma
    ├── Numero: 10
    └── Numero: 20
```

AST anotada:

```text
Atribuicao: tipo int
├── Identificador: x : int
└── Soma: int
    ├── Numero: 10 : int
    └── Numero: 20 : int
```

Essa informação ajuda nas próximas etapas, como geração de código intermediário.

---

# 90. Erros semânticos

Erros semânticos ocorrem quando o programa possui estrutura correta, mas significado inválido.

Exemplos:

```text
uso de variável não declarada
uso fora do escopo
redeclaração no mesmo escopo
incompatibilidade de tipos
operador inválido para os operandos
retorno incompatível
parâmetros incorretos
conversão ilegal
atribuição incompatível
```

---

## 90.1 Variável não declarada

Código:

```c
int main() {
    x = 10;
    printf("%d", x);
    return 0;
}
```

Erro:

```text
x undeclared
```

O compilador procura `x` na tabela de símbolos e não encontra declaração anterior.

---

## 90.2 Uso fora do escopo

Código:

```c
int main() {
    if (1) {
        int y = 5;
    }

    printf("%d", y);
}
```

Erro:

```text
y foi declarado dentro do bloco do if e não existe fora dele
```

---

## 90.3 Declaração duplicada

Código:

```c
int main() {
    int a = 5;
    float a = 3.2;
    return 0;
}
```

Erro:

```text
a já existe no escopo atual
```

---

## 90.4 Incompatibilidade de tipos

Código:

```c
int x = "abc";
```

Erro:

```text
int não é compatível com string
```

---

## 90.5 Operador inválido

Código:

```c
bool b = 5 + true;
```

Erro:

```text
operação aritmética com tipos incompatíveis
```

---

## 90.6 Conversão ilegal

Código:

```c
char c = 300;
```

Dependendo da linguagem e do compilador, isso pode gerar erro ou warning.

Problema:

```text
300 pode estar fora do intervalo representável por char
```

---

# 91. Comparação entre erros léxicos, sintáticos e semânticos

| Tipo de erro | O que verifica       | Exemplo          |
| ------------ | -------------------- | ---------------- |
| Léxico       | Símbolos e lexemas   | `x = 10 @ 2;`    |
| Sintático    | Estrutura gramatical | `if (x > 0 {`    |
| Semântico    | Significado          | `int x = "abc";` |

---

## 91.1 Exemplo comparativo

### Erro léxico

```c
x = 10 @ 2;
```

O problema é o símbolo `@`, caso ele não exista na linguagem.

---

### Erro sintático

```c
if (x > 0 {
    x = 1;
}
```

O problema é a estrutura incompleta.

---

### Erro semântico

```c
int x = "abc";
```

A estrutura está correta, mas o significado é inválido.

---

# 92. Exemplo completo passando pelas três análises

Considere:

```c
int x = 10;
if (x > 0) {
    x = x + 1;
}
```

## 92.1 Análise léxica

Tokens:

```text
INT
IDENT(x)
ATRIB
NUM(10)
PONTO_E_VIRGULA
IF
ABRE_PAR
IDENT(x)
MAIOR
NUM(0)
FECHA_PAR
ABRE_CHAVE
IDENT(x)
ATRIB
IDENT(x)
MAIS
NUM(1)
PONTO_E_VIRGULA
FECHA_CHAVE
```

## 92.2 Análise sintática

Estrutura reconhecida:

```text
Declaração de variável
Comando if
Bloco
Atribuição
Expressão aritmética
```

Árvore conceitual:

```text
Programa
├── Declaracao
│   ├── Tipo: int
│   ├── Nome: x
│   └── Valor: 10
└── If
    ├── Condicao
    │   ├── x
    │   ├── >
    │   └── 0
    └── Bloco
        └── Atribuicao
            ├── x
            └── Soma
                ├── x
                └── 1
```

## 92.3 Análise semântica

Verificações:

```text
x foi declarado antes do uso? sim
x é int? sim
10 é compatível com int? sim
x > 0 é expressão válida? sim
x + 1 é operação válida? sim
resultado de x + 1 pode ser atribuído a x? sim
```

Resultado:

```text
programa semanticamente válido
```

---

# 93. Exemplo completo com erro semântico

Código:

```c
int x = 10;

if (x > 0) {
    int y = 5;
}

printf("%d", y);
```

## 93.1 Léxico

Todos os tokens podem ser reconhecidos.

Não há erro léxico.

## 93.2 Sintático

A estrutura também pode estar correta.

Há declaração, comando `if`, bloco e chamada de função.

Não há necessariamente erro sintático.

## 93.3 Semântico

O problema está no escopo.

```text
y foi declarado dentro do bloco do if
y só existe dentro desse bloco
printf tenta usar y fora do bloco
```

Erro:

```text
identificador y fora de escopo
```

---

# 94. Exemplo completo com erro sintático

Código:

```c
if x > 0) y = 1;
```

## 94.1 Léxico

Tokens reconhecidos:

```text
IF
IDENT(x)
MAIOR
NUM(0)
FECHA_PAR
IDENT(y)
ATRIB
NUM(1)
PONTO_E_VIRGULA
```

## 94.2 Sintático

A gramática esperava:

```text
IF ABRE_PAR expressão FECHA_PAR comando
```

Mas recebeu:

```text
IF IDENT MAIOR NUM FECHA_PAR comando
```

Erro:

```text
faltou ABRE_PAR depois do IF
```

---

# 95. Exemplo completo com erro léxico

Código:

```c
x = 10 @ 2;
```

## 95.1 Léxico

O analisador encontra:

```text
IDENT(x)
ATRIB
NUM(10)
@
NUM(2)
PONTO_E_VIRGULA
```

Se `@` não pertence ao alfabeto léxico da linguagem, o erro ocorre imediatamente.

Erro:

```text
símbolo inválido
```

O parser nem precisa continuar, porque a sequência de tokens não pode ser formada corretamente.

---

# 96. Relação com expressões regulares, autômatos e gramáticas

As três fases do front-end usam os conceitos estudados anteriormente.

## 96.1 Análise léxica

Usa principalmente:

```text
expressões regulares
autômatos finitos
tokens
lexemas
padrões
```

Exemplo:

```text
IDENTIFICADOR → [A-Za-z_][A-Za-z0-9_]*
NUMERO        → [0-9]+
OPERADOR      → ==|!=|<=|>=|<|>
```

---

## 96.2 Análise sintática

Usa principalmente:

```text
gramáticas livres de contexto
derivações
árvores sintáticas
parsers
```

Exemplo:

```text
<comando> ::= <atribuicao> | <if>
<atribuicao> ::= IDENT "=" <expressao> ";"
```

---

## 96.3 Análise semântica

Usa principalmente:

```text
árvore sintática / AST
tabela de símbolos
regras de tipo
regras de escopo
regras de declaração
```

Exemplo:

```text
IDENT(x) precisa existir na tabela de símbolos
tipo da expressão precisa ser compatível com o tipo da variável
```

---

# 97. Pipeline acadêmico completo

O pipeline do front-end pode ser visto assim:

```text
Código-fonte:
int x = 10;

Caracteres:
i n t   x   =   1 0 ;

Tokens:
INT IDENT ATRIB NUM PONTO_E_VIRGULA

Estrutura sintática:
Declaração(tipo, identificador, expressão)

AST:
Declaracao
├── tipo: int
├── nome: x
└── valor: 10

Tabela de símbolos:
x → int

Validação semântica:
10 é compatível com int
x foi declarado corretamente
não há redeclaração no escopo atual
```

---

# 98. Exemplo com tabela de símbolos e escopo

Código:

```c
int a = 10;

void f() {
    int b = 20;
    printf("%d", a);
    printf("%d", b);
}

int main() {
    int b = 40;
    printf("%d", a);
    printf("%d", b);
}
```

Tabela conceitual:

| Nome   | Tipo        | Escopo        |
| ------ | ----------- | ------------- |
| `a`    | int         | global        |
| `f`    | função void | global        |
| `b`    | int         | função `f`    |
| `main` | função int  | global        |
| `b`    | int         | função `main` |

Na função `f`:

```text
a → encontrado no escopo global
b → encontrado no escopo local de f
```

No `main`:

```text
a → encontrado no escopo global
b → encontrado no escopo local de main
```

O `b` de `f` e o `b` de `main` não são a mesma variável.

Eles possuem o mesmo nome, mas pertencem a escopos diferentes.

---

# 99. Exemplo com sombreamento

Código:

```c
#include <stdio.h>

int x = 1;

int main() {
    int y = 2;

    {
        int x = 3;
        printf("%d", x);
    }

    printf("%d", x);

    return 0;
}
```

Análise:

```text
x global = 1
y local de main = 2
x interno do bloco = 3
```

Primeiro `printf`:

```text
procura x no bloco interno
encontra x = 3
```

Segundo `printf`:

```text
bloco interno acabou
x interno foi descartado
procura x no escopo de main
não encontra
procura x no global
encontra x = 1
```

Saída:

```text
3
1
```

---

# 100. Exemplo integrado: do regex ao erro semântico

Considere a linguagem com os seguintes padrões léxicos:

```text
INT        → int
IDENT      → [A-Za-z_][A-Za-z0-9_]*
NUM        → [0-9]+
ATRIB      → =
PONTO_VIRG → ;
```

Código:

```c
int x = 10;
x = y;
```

## 100.1 Análise léxica

Tokens:

```text
INT
IDENT(x)
ATRIB
NUM(10)
PONTO_VIRG
IDENT(x)
ATRIB
IDENT(y)
PONTO_VIRG
```

Sem erro léxico.

## 100.2 Análise sintática

Estruturas:

```text
declaração
atribuição
```

Sem erro sintático.

## 100.3 Análise semântica

Tabela de símbolos após a primeira linha:

```text
x → int
```

Na segunda linha:

```text
x = y;
```

Busca:

```text
x → encontrado
y → não encontrado
```

Erro:

```text
y não foi declarado
```

Esse é um erro semântico.

---

# 101. Diferença final entre as três fases

A diferença mais importante é:

```text
Léxico:
olha para caracteres e forma tokens.

Sintático:
olha para tokens e forma estrutura.

Semântico:
olha para estrutura e verifica significado.
```

Exemplo:

```c
int x = 10;
```

Léxico:

```text
INT IDENT ATRIB NUM PONTO_E_VIRGULA
```

Sintático:

```text
declaração válida
```

Semântico:

```text
x pode ser declarado como int
10 é compatível com int
```

---

# 102. Resumo da Parte 5

Esta parte apresentou as três etapas centrais do front-end de um compilador.

```text
Análise léxica
→ caracteres para tokens

Análise sintática
→ tokens para estrutura

Análise semântica
→ estrutura para significado
```

Principais conceitos da análise léxica:

```text
token
lexema
padrão
palavra reservada
identificador
operador
literal
maior encaixe
erro léxico
```

Principais conceitos da análise sintática:

```text
parser
gramática
derivação
árvore sintática
AST
precedência
associatividade
ambiguidade
erro sintático
```

Principais conceitos da análise semântica:

```text
tabela de símbolos
declarações
tipos
escopo
sombreamento
conversões
funções
parâmetros
retorno
erro semântico
```

A relação geral é:

```text
Regex e autômatos ajudam a construir o analisador léxico.

Gramáticas livres de contexto ajudam a construir o analisador sintático.

Tabela de símbolos, tipos e escopos ajudam a construir o analisador semântico.
```

Ideia final:

```text
O compilador não entende código como texto comum.

Ele transforma caracteres em tokens,
tokens em estruturas,
estruturas em significados,
e significados válidos em código executável.
```

---

# 103. Exercícios resolvidos e comentados

Esta seção reúne exercícios fundamentais da disciplina, com foco em raciocínio, resolução e interpretação.

O objetivo não é apenas apresentar respostas, mas mostrar como pensar cada problema.

Os exercícios envolvem:

* operações com linguagens;
* linguagem de parênteses balanceados;
* potência de linguagens;
* autômatos finitos;
* expressões regulares;
* gramáticas;
* derivações;
* análise léxica;
* análise sintática;
* análise semântica;
* escopo;
* tokens;
* classificação pela Hierarquia de Chomsky.

---

# 104. Exercício 1 — Operações básicas com linguagens

Considere:

```text
L1 = {a, ab, bba}
L2 = {b, ab, aa}
```

## 104.1 Interseção

A interseção contém apenas os elementos comuns às duas linguagens.

```text
L1 ∩ L2 = {ab}
```

Explicação:

```text
a   pertence a L1, mas não a L2
ab  pertence a L1 e L2
bba pertence a L1, mas não a L2
b   pertence a L2, mas não a L1
aa  pertence a L2, mas não a L1
```

Logo:

```text
L1 ∩ L2 = {ab}
```

---

## 104.2 União

A união contém todos os elementos distintos das duas linguagens.

```text
L1 ∪ L2 = {a, ab, bba, b, aa}
```

A palavra `ab` aparece nas duas linguagens, mas é escrita apenas uma vez no conjunto.

Cardinalidade:

```text
|L1 ∪ L2| = 5
```

---

## 104.3 Diferença

A diferença `L1 - L2` contém os elementos que estão em `L1`, mas não estão em `L2`.

```text
L1 - L2 = {a, bba}
```

A palavra `ab` é retirada porque também aparece em `L2`.

---

# 105. Exercício 2 — Linguagem de parênteses balanceados

Considere a linguagem `L` definida por:

```text
λ ∈ L

Se x, y ∈ L, então xy ∈ L

Se x ∈ L, então (x) ∈ L
```

Essa definição descreve a linguagem dos parênteses corretamente balanceados.

---

## 105.1 Cadeias pertencentes à linguagem

Exemplos:

```text
λ
()
()()
(())
(()())
((()))
```

---

## 105.2 Cadeias que não pertencem

Exemplos:

```text
(
)
)(
(()
())
```

Essas cadeias não pertencem à linguagem porque possuem parênteses abertos ou fechados de maneira incorreta.

---

## 105.3 Prova de que `(()())` pertence à linguagem

Sabemos que:

```text
λ ∈ L
```

Logo:

```text
() ∈ L
```

Como `()` e `()` pertencem a `L`, pela regra da concatenação:

```text
()() ∈ L
```

Como `()()` pertence a `L`, pela regra do envolvimento:

```text
(()()) ∈ L
```

Derivação resumida:

```text
λ
→ ()
→ ()()
→ (()())
```

Portanto:

```text
(()()) ∈ L
```

---

# 106. Exercício 3 — Operações compostas com linguagens

Considere:

```text
L1 = {0, 01, 10}
L2 = {1, 01, 11}
L3 = {00, 01, 10}
```

---

## 106.1 Calcule `(L1 ∩ L2) ∪ L3`

Primeiro, calculamos a interseção:

```text
L1 ∩ L2 = {01}
```

Agora fazemos a união com `L3`:

```text
{01} ∪ {00, 01, 10}
```

Resultado:

```text
(L1 ∩ L2) ∪ L3 = {00, 01, 10}
```

---

## 106.2 Calcule `(L1 ∪ L3) - L2`

Primeiro:

```text
L1 ∪ L3 = {0, 01, 10, 00}
```

Agora retiramos os elementos que pertencem a `L2`.

```text
L2 = {1, 01, 11}
```

O único elemento comum é:

```text
01
```

Logo:

```text
(L1 ∪ L3) - L2 = {0, 10, 00}
```

---

## 106.3 Calcule `|L1 ∪ L2 ∪ L3|`

A união completa é:

```text
L1 ∪ L2 ∪ L3 = {0, 01, 10, 1, 11, 00}
```

Logo:

```text
|L1 ∪ L2 ∪ L3| = 6
```

---

## 106.4 Palavra comum às três linguagens

A palavra que aparece em `L1`, `L2` e `L3` é:

```text
01
```

Logo:

```text
L1 ∩ L2 ∩ L3 = {01}
```

---

# 107. Exercício 4 — Potência de linguagem

Considere:

```text
L = {01, 1, 0}
```

A potência `L²` é a concatenação de `L` com ela mesma.

```text
L² = LL
```

---

## 107.1 Cálculo de `L²`

Devemos concatenar cada palavra da linguagem com cada palavra da própria linguagem.

```text
01 · 01 = 0101
01 · 1  = 011
01 · 0  = 010

1 · 01  = 101
1 · 1   = 11
1 · 0   = 10

0 · 01  = 001
0 · 1   = 01
0 · 0   = 00
```

Logo:

```text
L² = {
  0101,
  011,
  010,
  101,
  11,
  10,
  001,
  01,
  00
}
```

---

## 107.2 Palavras em `L*`, mas não em `L²`

Como:

```text
L* = L0 ∪ L1 ∪ L2 ∪ L3 ∪ ...
```

e:

```text
L0 = {λ}
```

então `λ` pertence a `L*`.

Exemplos de palavras em `L*`, mas não em `L²`:

```text
λ
1
0
```

Explicação:

```text
λ ∈ L0
1 ∈ L1
0 ∈ L1
```

Mas nenhuma delas aparece no conjunto calculado de `L²`.

---

## 107.3 Palavra que pertence a `L²` e `L³`

A palavra:

```text
0101
```

pertence a `L²`, pois:

```text
0101 = 01 · 01
```

Também pertence a `L³`, pois:

```text
0101 = 0 · 1 · 01
```

Logo:

```text
0101 ∈ L² ∩ L³
```

Isso ocorre porque as palavras da linguagem possuem tamanhos diferentes, permitindo mais de uma decomposição para a mesma cadeia.

---

# 108. Exercício 5 — Autômato para cadeias binárias que terminam em 1

Queremos um autômato que reconheça:

```text
L = {w ∈ {0,1}* | w termina com 1}
```

---

## 108.1 Definição formal

```text
M = (Q, Σ, δ, q0, F)
```

Onde:

```text
Q = {q0, q1}
Σ = {0, 1}
q0 = q0
F = {q1}
```

Função de transição:

```text
δ(q0, 0) = q0
δ(q0, 1) = q1
δ(q1, 0) = q0
δ(q1, 1) = q1
```

---

## 108.2 Interpretação dos estados

```text
q0 → a cadeia lida até o momento não termina em 1
q1 → a cadeia lida até o momento termina em 1
```

Como `q1` é estado final, a palavra será aceita quando terminar em `1`.

---

## 108.3 Tabela de transição

| Estado | Entrada `0` | Entrada `1` |
| ------ | ----------- | ----------- |
| `q0`   | `q0`        | `q1`        |
| `q1`   | `q0`        | `q1`        |

---

## 108.4 Exemplos aceitos

```text
1
01
101
111
0001
```

---

## 108.5 Exemplos rejeitados

```text
0
10
100
000
λ
```

A palavra vazia é rejeitada porque o autômato começa em `q0`, e `q0` não é final.

---

## 108.6 Expressão regular equivalente

```text
[01]*1
```

Essa regex significa:

```text
qualquer sequência de 0 ou 1, terminando obrigatoriamente em 1
```

---

# 109. Exercício 6 — Implementação do autômato em C

O autômato para cadeias binárias terminadas em `1` pode ser implementado em C.

```c
int automato(const char *entrada)
{
    int estado = 0;

    for (int i = 0; entrada[i] != '\0'; i++)
    {
        if (entrada[i] == '0')
        {
            estado = 0;
        }
        else if (entrada[i] == '1')
        {
            estado = 1;
        }
        else
        {
            return 0;
        }
    }

    return estado == 1;
}
```

---

## 109.1 Explicação

Estados:

```text
estado 0 → q0
estado 1 → q1
```

Transições:

```text
se lê 0, vai para q0
se lê 1, vai para q1
se lê símbolo inválido, rejeita
```

Ao final:

```text
return estado == 1;
```

Ou seja, aceita apenas se terminou no estado final.

---

# 110. Exercício 7 — Expressão regular `(a|b)*abb`

Considere a expressão:

```text
(a|b)*abb
```

---

## 110.1 Interpretação

A parte:

```text
(a|b)*
```

significa:

```text
qualquer sequência, inclusive vazia, formada por a e b
```

A parte final:

```text
abb
```

obriga a cadeia a terminar com `abb`.

Logo, a linguagem é:

```text
L = {w ∈ {a,b}* | w termina com abb}
```

---

## 110.2 Exemplos aceitos

```text
abb
aabb
babb
aaabb
bbabb
abababb
```

---

## 110.3 Exemplos rejeitados

```text
ab
aba
bbb
abba
baab
```

---

# 111. Exercício 8 — Gramática `S → aSb | ab`

Considere a gramática:

```text
S → aSb | ab
```

---

## 111.1 Palavras geradas

Derivação de `ab`:

```text
S
⇒ ab
```

Derivação de `aabb`:

```text
S
⇒ aSb
⇒ aabb
```

Derivação de `aaabbb`:

```text
S
⇒ aSb
⇒ aaSbb
⇒ aaabbb
```

Logo, a linguagem é:

```text
L = {aⁿbⁿ | n ≥ 1}
```

---

## 111.2 A palavra `aaabb` pertence?

Não.

```text
aaabb
```

possui:

```text
3 letras a
2 letras b
```

A gramática exige a mesma quantidade de `a` e `b`.

Logo:

```text
aaabb ∉ L
```

---

## 111.3 Classificação

Essa gramática é:

```text
Tipo 2 — Livre de contexto
```

Motivo:

```text
todas as produções possuem apenas um não terminal no lado esquerdo
```

---

# 112. Exercício 9 — Gramática `S → aS | A`, `A → bA | b`

Considere:

```text
S → aS | A
A → bA | b
```

---

## 112.1 Derivação de `aaabb`

```text
S
⇒ aS
⇒ aaS
⇒ aaaS
⇒ aaaA
⇒ aaabA
⇒ aaabb
```

---

## 112.2 Linguagem gerada

A gramática gera zero ou mais `a`, seguidos de um ou mais `b`.

Logo:

```text
L = {aⁿbᵐ | n ≥ 0 e m ≥ 1}
```

Expressão regular equivalente:

```text
a*b+
```

---

## 112.3 Classificação

Essa gramática é:

```text
Tipo 3 — Regular
```

Motivo:

```text
as produções são lineares à direita
```

---

# 113. Exercício 10 — Tokenização de `j = i+++5;`

Considere:

```c
j = i+++5;
```

Pela regra do maior encaixe, a tokenização correta é:

```text
IDENTIFICADOR(j)
ATRIBUICAO(=)
IDENTIFICADOR(i)
OPERADOR_INCREMENTO(++)
OPERADOR_SOMA(+)
NUMERO_INTEIRO(5)
PONTO_E_VIRGULA(;)
```

Ou, de forma compacta:

```text
j = i ++ + 5 ;
```

---

## 113.1 Por que não é `i + + + 5`?

Porque o analisador léxico escolhe o maior lexema possível.

Como `++` é um operador válido e tem tamanho maior que `+`, ele deve ser escolhido.

Essa é a regra do:

```text
maior encaixe
```

---

# 114. Exercício 11 — Tokens de um comando `for`

Considere:

```c
for(i = 0; i < 20; i++) printf("%d", i);
```

Tokens:

| Nº | Lexema   | Token               |
| -- | -------- | ------------------- |
| 1  | `for`    | PALAVRA_RESERVADA   |
| 2  | `(`      | ABRE_PAR            |
| 3  | `i`      | IDENTIFICADOR       |
| 4  | `=`      | ATRIBUICAO          |
| 5  | `0`      | NUMERO_INTEIRO      |
| 6  | `;`      | PONTO_E_VIRGULA     |
| 7  | `i`      | IDENTIFICADOR       |
| 8  | `<`      | OPERADOR_RELACIONAL |
| 9  | `20`     | NUMERO_INTEIRO      |
| 10 | `;`      | PONTO_E_VIRGULA     |
| 11 | `i`      | IDENTIFICADOR       |
| 12 | `++`     | OPERADOR_INCREMENTO |
| 13 | `)`      | FECHA_PAR           |
| 14 | `printf` | IDENTIFICADOR       |
| 15 | `(`      | ABRE_PAR            |
| 16 | `"%d"`   | LITERAL_STRING      |
| 17 | `,`      | VIRGULA             |
| 18 | `i`      | IDENTIFICADOR       |
| 19 | `)`      | FECHA_PAR           |
| 20 | `;`      | PONTO_E_VIRGULA     |

---

# 115. Exercício 12 — Gramática de listas

Considere a gramática:

```text
S → (L) | a
L → L,S | S
```

Essa gramática gera listas compostas por `a` e por sublistas.

---

## 115.1 Derivação de `(a,a)`

```text
S
⇒ (L)
⇒ (L,S)
⇒ (S,S)
⇒ (a,S)
⇒ (a,a)
```

---

## 115.2 Derivação de `(a,(a,a))`

```text
S
⇒ (L)
⇒ (L,S)
⇒ (S,S)
⇒ (a,S)
⇒ (a,(L))
⇒ (a,(L,S))
⇒ (a,(S,S))
⇒ (a,(a,S))
⇒ (a,(a,a))
```

---

## 115.3 Interpretação

A gramática permite estruturas aninhadas.

Exemplos:

```text
a
(a)
(a,a)
(a,(a,a))
((a),a)
```

Esse tipo de estrutura é comum em linguagens de programação, por exemplo em listas, chamadas de função, expressões aninhadas e estruturas recursivas.

---

# 116. Exercício 13 — Gramática booleana

Considere:

```text
expressao → expressao or termo | termo
termo → termo and fator | fator
fator → not fator | (expressao) | true | false
```

---

## 116.1 Precedência

A gramática define a seguinte ordem de precedência:

```text
not > and > or
```

Ou seja:

```text
not possui maior prioridade
and possui prioridade intermediária
or possui menor prioridade
```

---

## 116.2 Exemplo

Expressão:

```text
not true or false
```

Interpretação correta:

```text
(not true) or false
```

E não:

```text
not (true or false)
```

Para forçar a segunda interpretação, seria necessário escrever:

```text
not (true or false)
```

---

## 116.3 Por que essa gramática evita ambiguidade?

Porque separa níveis:

```text
expressao → controla or
termo     → controla and
fator     → controla not, parênteses e valores
```

Assim, a precedência é determinada pela própria estrutura gramatical.

---

# 117. Exercício 14 — Escopo e variáveis

Considere:

```c
int a = 10;

void f() {
    int b = 20;
    printf("%d", a);
    printf("%d", b);
}

int main() {
    int b = 40;
    printf("%d", a);
    printf("%d", b);
}
```

---

## 117.1 Análise dos escopos

A variável:

```text
a
```

é global.

Logo, pode ser acessada dentro de `f` e dentro de `main`.

A variável:

```text
b
```

de `f` é local da função `f`.

A variável:

```text
b
```

de `main` é local da função `main`.

Elas possuem o mesmo nome, mas são variáveis diferentes, pois pertencem a escopos diferentes.

---

## 117.2 Valores acessados

Dentro de `f`:

```text
a = 10
b = 20
```

Dentro de `main`:

```text
a = 10
b = 40
```

---

# 118. Exercício 15 — Variável fora de escopo

Considere:

```c
if (...) {
    int y = 5;
}

printf("%d", y);
```

---

## 118.1 Problema

A variável `y` foi declarada dentro do bloco do `if`.

Logo, ela só existe dentro desse bloco.

Depois que o bloco termina, `y` deixa de estar acessível.

---

## 118.2 Tipo de erro

O erro é:

```text
semântico
```

Motivo:

```text
a estrutura pode estar sintaticamente correta,
mas o identificador y está fora de escopo
```

---

# 119. Questões comentadas de prova e revisão

Esta seção reúne comentários sobre temas comuns em avaliações da disciplina.

O objetivo é reforçar os conceitos mais cobrados e as principais pegadinhas.

---

# 120. Transpilador

Um transpilador converte código-fonte de uma linguagem para código-fonte de outra linguagem em nível semelhante de abstração.

Exemplos:

```text
TypeScript → JavaScript
JSX → JavaScript
JavaScript moderno → JavaScript compatível com navegadores antigos
```

Diferença importante:

```text
Compilador tradicional:
alto nível → baixo nível / código objeto / executável

Transpilador:
alto nível → alto nível
```

Resposta conceitual esperada:

```text
Transpilador traduz código-fonte de uma linguagem para outra linguagem de nível semelhante.
```

---

# 121. Interpretador

Um interpretador executa o programa diretamente, geralmente analisando e executando instruções em tempo de execução.

Característica importante:

```text
pode gerar overhead durante a execução
```

Isso ocorre porque o programa não necessariamente foi completamente traduzido antes de executar.

Comparação:

| Compilador                             | Interpretador                                    |
| -------------------------------------- | ------------------------------------------------ |
| Traduz antes da execução               | Executa durante a interpretação                  |
| Pode gerar executável                  | Pode não gerar executável                        |
| Erros podem aparecer antes da execução | Alguns erros podem aparecer em tempo de execução |
| Execução tende a ser mais rápida       | Pode ter overhead                                |

---

# 122. Montador

O montador, ou assembler, traduz linguagem assembly para código de máquina ou código objeto.

```text
Assembly → Código objeto / máquina
```

Pegadinha comum:

```text
Montador não traduz assembly para linguagem de alto nível.
```

Ele trabalha em nível baixo, próximo da arquitetura da máquina.

---

# 123. Linguagem `aⁿbⁿcⁿ`

A linguagem:

```text
L = {aⁿbⁿcⁿ | n ≥ 1}
```

contém palavras como:

```text
abc
aabbcc
aaabbbccc
aaaabbbbcccc
```

Ela exige a mesma quantidade de:

```text
a
b
c
```

Classificação:

```text
Tipo 1 — Sensível ao contexto
```

Motivo:

```text
não é regular
não é livre de contexto
exige três contagens sincronizadas
```

---

# 124. Linguagem `aⁿbⁿ`

A linguagem:

```text
L = {aⁿbⁿ | n ≥ 0}
```

contém:

```text
λ
ab
aabb
aaabbb
aaaabbbb
```

Classificação:

```text
Tipo 2 — Livre de contexto
```

Gramática possível:

```text
S → aSb | λ
```

Se a linguagem exige `n ≥ 1`, usamos:

```text
S → aSb | ab
```

---

# 125. Linguagem regular terminada em 1

A linguagem:

```text
L = {w ∈ {0,1}* | w termina com 1}
```

é regular.

Pode ser descrita por:

```text
[01]*1
```

Pode ser reconhecida por autômato finito com dois estados:

```text
q0 → última leitura não termina em 1
q1 → última leitura termina em 1
```

Classificação:

```text
Tipo 3 — Regular
```

---

# 126. Questão sobre gramática e regex `a*b+`

Gramática:

```text
S → aS | A
A → bA | b
```

Linguagem:

```text
L = {aⁿbᵐ | n ≥ 0 e m ≥ 1}
```

Regex:

```text
a*b+
```

Classificação:

```text
Tipo 3 — Regular
```

Derivação de `aaabb`:

```text
S
⇒ aS
⇒ aaS
⇒ aaaS
⇒ aaaA
⇒ aaabA
⇒ aaabb
```

---

# 127. Questão sobre gramática `S → 1S | S00 | 1`

Considere:

```text
S → 1S | S00 | 1
```

Essa gramática gera palavras formadas por:

```text
uma ou mais ocorrências de 1
seguidas de zero ou mais pares de 0
```

Linguagem:

```text
1+(00)*
```

Exemplos gerados:

```text
1
11
111
100
1100
11100
10000
110000
```

Interpretação:

```text
começa com pelo menos um 1
e pode terminar com quantidade par de zeros
```

---

# 128. Questão sobre escopo

Regra principal:

```text
A busca por identificadores ocorre do escopo mais interno para o mais externo.
```

Ou seja:

```text
escopo atual
→ escopo externo
→ escopo global
```

Se uma variável é declarada em um bloco interno, ela pode sombrear uma variável externa com o mesmo nome.

Exemplo:

```c
int x = 1;

int main() {
    int x = 2;
    printf("%d", x);
}
```

Saída:

```text
2
```

O `x` local de `main` sombreia o `x` global.

---

# 129. Questão sobre análise sintática

A análise sintática verifica a estrutura da sequência de tokens.

Exemplo correto:

```c
if (x > 0) y = 1;
```

Exemplo com erro sintático:

```c
if x > 0) y = 1;
```

Motivo:

```text
faltou o parêntese de abertura após if
```

A análise léxica reconheceria os tokens, mas a análise sintática rejeitaria a estrutura.

---

# 130. Questão sobre análise semântica

A análise semântica verifica se o código faz sentido.

Exemplo:

```c
int x = "abc";
```

Tipo de erro:

```text
semântico
```

Motivo:

```text
int não é compatível com string
```

Outro exemplo:

```c
if (...) {
    int y = 5;
}

printf("%d", y);
```

Erro:

```text
y está fora de escopo
```

---

# 131. Questão sobre token, lexema e padrão

Exemplo:

```c
int contador = 10;
```

Tabela:

| Lexema     | Token             | Padrão                   |
| ---------- | ----------------- | ------------------------ |
| `int`      | PALAVRA_RESERVADA | `int`                    |
| `contador` | IDENTIFICADOR     | `[A-Za-z_][A-Za-z0-9_]*` |
| `=`        | ATRIBUICAO        | `=`                      |
| `10`       | NUMERO_INTEIRO    | `[0-9]+`                 |
| `;`        | PONTO_E_VIRGULA   | `;`                      |

Resumo:

```text
Token  → categoria
Lexema → texto encontrado
Padrão → regra que reconhece o lexema
```

---

# 132. Questão sobre maior encaixe

Código:

```c
i+++5
```

Tokenização correta:

```text
i ++ + 5
```

Tokens:

```text
IDENTIFICADOR
OPERADOR_INCREMENTO
OPERADOR_SOMA
NUMERO_INTEIRO
```

Motivo:

```text
o analisador léxico escolhe o maior lexema possível
```

---

# 133. Questão sobre parser e derivação

Considere a gramática:

```text
E  → T E'
E' → + T E' | ε
T  → F T'
T' → * F T' | ε
F  → id
```

Para a expressão:

```text
id + id * id
```

Derivação:

```text
E
⇒ T E'
⇒ F T' E'
⇒ id T' E'
⇒ id E'
⇒ id + T E'
⇒ id + F T' E'
⇒ id + id T' E'
⇒ id + id * F T' E'
⇒ id + id * id T' E'
⇒ id + id * id E'
⇒ id + id * id
```

Interpretação:

```text
id + (id * id)
```

A gramática dá maior precedência para `*` do que para `+`.

---

# 134. Questão sobre Hierarquia de Chomsky

A ordem correta é:

```text
Tipo 0 ⊃ Tipo 1 ⊃ Tipo 2 ⊃ Tipo 3
```

Ou:

```text
Tipo 3 ⊂ Tipo 2 ⊂ Tipo 1 ⊂ Tipo 0
```

Tabela:

| Tipo | Nome                 | Exemplo                               | Máquina                       |
| ---- | -------------------- | ------------------------------------- | ----------------------------- |
| 0    | Irrestrita           | Linguagens recursivamente enumeráveis | Máquina de Turing             |
| 1    | Sensível ao contexto | `{aⁿbⁿcⁿ}`                            | Autômato linearmente limitado |
| 2    | Livre de contexto    | `{aⁿbⁿ}`                              | Autômato com pilha            |
| 3    | Regular              | `[01]*1`                              | Autômato finito               |

Resumo:

```text
Tipo 0 contém todos.
Tipo 3 é o mais restrito.
```

---

# 135. Mapa mental geral da disciplina

A disciplina pode ser conectada da seguinte forma:

```text
Símbolos
↓
Alfabeto
↓
Palavras
↓
Linguagens
↓
Operações com linguagens
↓
Expressões regulares
↓
Autômatos finitos
↓
Gramáticas formais
↓
Hierarquia de Chomsky
↓
Análise léxica
↓
Análise sintática
↓
Análise semântica
↓
Compiladores
```

Outra visão:

```text
Regex e autômatos
→ base da análise léxica

Gramáticas livres de contexto
→ base da análise sintática

Tabela de símbolos, tipos e escopos
→ base da análise semântica
```

---

# 136. Revisão final de conceitos

## 136.1 Alfabeto

```text
Conjunto finito e não vazio de símbolos.
```

Exemplo:

```text
Σ = {0, 1}
```

---

## 136.2 Palavra

```text
Sequência finita de símbolos de um alfabeto.
```

Exemplo:

```text
101
```

---

## 136.3 Palavra vazia

```text
λ ou ε
```

Comprimento:

```text
|λ| = 0
```

---

## 136.4 Linguagem

```text
Conjunto de palavras.
```

Exemplo:

```text
L = {0, 01, 10}
```

---

## 136.5 Linguagem vazia

```text
∅
```

Não contém nenhuma palavra.

---

## 136.6 Linguagem com palavra vazia

```text
{λ}
```

Contém uma palavra: a palavra vazia.

Importante:

```text
∅ ≠ {λ}
```

---

## 136.7 União

```text
L1 ∪ L2
```

Junta os elementos das duas linguagens.

---

## 136.8 Interseção

```text
L1 ∩ L2
```

Mantém apenas os elementos comuns.

---

## 136.9 Diferença

```text
L1 - L2
```

Mantém o que está em `L1`, mas não está em `L2`.

---

## 136.10 Concatenação

```text
L1L2 = {xy | x ∈ L1 e y ∈ L2}
```

---

## 136.11 Potência

```text
L² = LL
L³ = LLL
L0 = {λ}
```

---

## 136.12 Fecho de Kleene

```text
L* = L0 ∪ L1 ∪ L2 ∪ ...
```

Sempre contém `λ`.

---

## 136.13 Fecho positivo

```text
L+ = L1 ∪ L2 ∪ L3 ∪ ...
```

Representa uma ou mais repetições.

---

# 137. Revisão final de autômatos

Um autômato finito é:

```text
M = (Q, Σ, δ, q0, F)
```

Onde:

```text
Q  = estados
Σ  = alfabeto
δ  = função de transição
q0 = estado inicial
F  = estados finais
```

Aceita uma palavra se:

```text
após ler toda a entrada, termina em estado final
```

Representação gráfica:

```text
seta do nada  → estado inicial
círculo duplo → estado final
seta rotulada → transição
```

---

# 138. Revisão final de regex

Operadores principais:

| Operador | Significado        |    |
| -------- | ------------------ | -- |
| `        | `                  | ou |
| `*`      | zero ou mais       |    |
| `+`      | uma ou mais        |    |
| `?`      | opcional           |    |
| `.`      | qualquer caractere |    |
| `^`      | início             |    |
| `$`      | fim                |    |
| `[0-9]`  | dígito             |    |
| `[^0-9]` | não dígito         |    |

Exemplos:

```text
ab*       → a seguido de zero ou mais b
(ab)*     → zero ou mais blocos ab
[01]*1    → binárias terminadas em 1
[01]*01   → binárias terminadas em 01
(a|b)*abb → cadeias sobre a/b terminadas em abb
```

---

# 139. Revisão final de gramáticas

Gramática formal:

```text
G = (V, Σ, P, S)
```

Onde:

```text
V = não terminais
Σ = terminais
P = produções
S = símbolo inicial
```

Exemplo:

```text
S → aSb | ab
```

Gera:

```text
ab
aabb
aaabbb
```

Linguagem:

```text
L = {aⁿbⁿ | n ≥ 1}
```

---

# 140. Revisão final da Hierarquia de Chomsky

```text
Tipo 0 → Irrestrita
Tipo 1 → Sensível ao contexto
Tipo 2 → Livre de contexto
Tipo 3 → Regular
```

Relação:

```text
Tipo 0 ⊃ Tipo 1 ⊃ Tipo 2 ⊃ Tipo 3
```

Ou:

```text
Tipo 3 ⊂ Tipo 2 ⊂ Tipo 1 ⊂ Tipo 0
```

Exemplos:

```text
Tipo 3 → [01]*1
Tipo 2 → {aⁿbⁿ}
Tipo 1 → {aⁿbⁿcⁿ}
Tipo 0 → linguagens irrestritas
```

---

# 141. Revisão final de análise léxica

A análise léxica transforma:

```text
caracteres → tokens
```

Conceitos:

```text
token  → categoria
lexema → texto encontrado
padrão → regra que reconhece
```

Exemplo:

```c
int contador = 10;
```

Tokens:

```text
INT
IDENTIFICADOR
ATRIBUICAO
NUMERO
PONTO_E_VIRGULA
```

Erro léxico:

```text
símbolo inválido
string não fechada
comentário não fechado
número mal formado
```

---

# 142. Revisão final de análise sintática

A análise sintática transforma:

```text
tokens → estrutura
```

Ela verifica se os tokens obedecem à gramática.

Exemplo válido:

```c
if (x > 0) y = 1;
```

Exemplo inválido:

```c
if x > 0) y = 1;
```

Erro:

```text
faltou o parêntese de abertura
```

Conceitos importantes:

```text
parser
gramática
derivação
árvore sintática
AST
precedência
associatividade
ambiguidade
```

---

# 143. Revisão final de análise semântica

A análise semântica verifica:

```text
significado
tipos
escopos
declarações
compatibilidade
funções
retornos
parâmetros
```

Exemplo:

```c
int x = "abc";
```

Erro:

```text
incompatibilidade de tipos
```

Outro exemplo:

```c
if (...) {
    int y = 5;
}

printf("%d", y);
```

Erro:

```text
y fora de escopo
```

---

# 144. Diferença definitiva entre os tipos de erro

| Tipo de erro | Nível              | Exemplo          |
| ------------ | ------------------ | ---------------- |
| Léxico       | caractere / lexema | `x = 10 @ 2;`    |
| Sintático    | estrutura          | `if (x > 0 {`    |
| Semântico    | significado        | `int x = "abc";` |

Resumo:

```text
Léxico:
o símbolo existe?

Sintático:
a estrutura está correta?

Semântico:
o significado faz sentido?
```

---

# 145. Principais pegadinhas da disciplina

## 145.1 `λ`, `{λ}` e `∅`

```text
λ   → palavra vazia
{λ} → linguagem com a palavra vazia
∅   → linguagem vazia
```

Nunca confundir:

```text
{λ} ≠ ∅
```

---

## 145.2 `L*` sempre contém `λ`

Mesmo que `L` não contenha `λ`, o fecho de Kleene contém.

```text
L* = L0 ∪ L1 ∪ L2 ∪ ...
L0 = {λ}
```

Logo:

```text
λ ∈ L*
```

---

## 145.3 `ab*` é diferente de `(ab)*`

```text
ab* = a, ab, abb, abbb, ...
```

```text
(ab)* = λ, ab, abab, ababab, ...
```

---

## 145.4 Tipo 0 contém todos

A ordem é:

```text
Tipo 0 ⊃ Tipo 1 ⊃ Tipo 2 ⊃ Tipo 3
```

Tipo 0 é o mais geral.

Tipo 3 é o mais restrito.

---

## 145.5 `aⁿbⁿ` não é regular

```text
{aⁿbⁿ | n ≥ 0}
```

não é regular porque exige contagem igual de `a` e `b`.

É livre de contexto.

---

## 145.6 `aⁿbⁿcⁿ` não é livre de contexto

```text
{aⁿbⁿcⁿ | n ≥ 1}
```

exige três contagens sincronizadas.

É sensível ao contexto.

---

## 145.7 Maior encaixe

```text
i+++5
```

vira:

```text
i ++ + 5
```

---

## 145.8 Busca de escopo

A busca ocorre:

```text
de dentro para fora
```

Ou seja:

```text
escopo atual → externo → global
```

---

# 146. Tabela geral de equivalências

| Conceito                       | Modelo relacionado                   |
| ------------------------------ | ------------------------------------ |
| Regex                          | Linguagens regulares                 |
| Autômato finito                | Linguagens regulares                 |
| Gramática regular              | Linguagens regulares                 |
| Gramática livre de contexto    | Linguagens livres de contexto        |
| Autômato com pilha             | Linguagens livres de contexto        |
| Gramática sensível ao contexto | Linguagens sensíveis ao contexto     |
| Máquina de Turing              | Linguagens irrestritas               |
| Análise léxica                 | Regex + autômatos                    |
| Análise sintática              | Gramáticas + parser                  |
| Análise semântica              | Tipos + escopos + tabela de símbolos |

---

# 147. Tabela de exemplos por classificação

| Linguagem                             | Exemplo    | Classificação |        |        |
| ------------------------------------- | ---------- | ------------- | ------ | ------ |
| Cadeias binárias terminadas em 1      | `[01]*1`   | Tipo 3        |        |        |
| Cadeias sobre a/b terminadas em abb   | `(a        | b)*abb`       | Tipo 3 |        |
| Zero ou mais `a`, um ou mais `b`      | `a*b+`     | Tipo 3        |        |        |
| Mesma quantidade de `a` e `b`         | `{aⁿbⁿ}`   | Tipo 2        |        |        |
| Parênteses balanceados                | `S → SS    | (S)           | λ`     | Tipo 2 |
| Mesma quantidade de `a`, `b` e `c`    | `{aⁿbⁿcⁿ}` | Tipo 1        |        |        |
| Linguagens recursivamente enumeráveis | geral      | Tipo 0        |        |        |

---

# 148. Como resolver questões da disciplina

## 148.1 Se a questão fala de conjunto de palavras

Pense em:

```text
linguagem
união
interseção
diferença
concatenação
L*
L+
```

---

## 148.2 Se a questão fala de reconhecer padrão

Pense em:

```text
regex
autômato finito
linguagem regular
Tipo 3
```

---

## 148.3 Se a questão fala de gerar palavras

Pense em:

```text
gramática
derivação
produção
símbolo inicial
terminais
não terminais
```

---

## 148.4 Se a questão fala de tokens

Pense em:

```text
análise léxica
token
lexema
padrão
maior encaixe
```

---

## 148.5 Se a questão fala de árvore ou estrutura

Pense em:

```text
análise sintática
parser
gramática
derivação
AST
```

---

## 148.6 Se a questão fala de tipo, variável ou escopo

Pense em:

```text
análise semântica
tabela de símbolos
declaração
tipo
escopo
sombreamento
```

---

# 149. Resumo ultra final

```text
Alfabeto
→ símbolos

Palavra
→ sequência de símbolos

Linguagem
→ conjunto de palavras

Operações
→ união, interseção, diferença, concatenação, L*, L+

Autômato
→ reconhece palavras

Regex
→ descreve padrões

Gramática
→ gera palavras

Chomsky
→ classifica linguagens

Léxico
→ caracteres para tokens

Sintático
→ tokens para estrutura

Semântico
→ estrutura para significado

Compilador
→ processa código-fonte formalmente
```

---

# 150. Conclusão

O estudo de Linguagens Formais, Autômatos e Compiladores mostra como a computação trata linguagens de maneira rigorosa, matemática e estruturada.

A partir de conceitos aparentemente simples, como símbolos, palavras e conjuntos, é possível construir toda a base teórica que sustenta linguagens de programação, expressões regulares, analisadores léxicos, parsers e compiladores.

A disciplina mostra que um programa não é apenas texto.

Um programa é uma construção formal composta por:

```text
símbolos
lexemas
tokens
expressões
comandos
escopos
tipos
regras sintáticas
regras semânticas
```

O compilador percorre essas camadas progressivamente.

Primeiro, ele reconhece unidades léxicas.

Depois, verifica se essas unidades formam estruturas válidas.

Em seguida, analisa se essas estruturas possuem significado correto.

Por fim, prepara o programa para execução ou tradução.

A conexão entre teoria e prática é o ponto central da disciplina.

```text
Expressões regulares
→ descrevem tokens

Autômatos finitos
→ reconhecem padrões

Gramáticas
→ definem estruturas

Árvores sintáticas
→ representam organização

Tabela de símbolos
→ registra significados

Análise semântica
→ valida coerência

Compiladores
→ transformam linguagens formais em execução
```

Compreender essa sequência é compreender uma das bases mais importantes da ciência da computação.

---

# 151. Autor

André Vinícius Branches Cunha
