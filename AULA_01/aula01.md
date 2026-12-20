# Aula 01 – Apresentação da disciplina e revisão de Python

**IED-001 - Estruturas de Dados** · Fatec Mauá · 17/02/2027 · Prof. Me. Anderson Silva Vanin

[⬅️ Voltar ao README principal](../README.md)

---

## Material da aula

| Material | Arquivo |
| --- | --- |
| Slides | [`aula01_estruturas_de_dados.pptx`](aula01_estruturas_de_dados.pptx) |
| Notebook da aula | [`semana01_revisao_python.ipynb`](semana01_revisao_python.ipynb) |
| Abrir o notebook no Colab | `https://colab.research.google.com/github/<usuario>/<repositorio>/blob/main/01_fundamentos/semana01_revisao_python.ipynb` |

> ⚠️ Antes de começar, abra o notebook no Colab, vá em **Arquivo > Salvar uma cópia no Drive** e renomeie para `semana01_NomeSobrenome.ipynb`. Trabalhe sempre na **sua cópia**.

---

## Objetivos

Ao final desta aula você será capaz de:

1. Explicar o que é uma estrutura de dados e por que a escolha da estrutura afeta o desempenho de um programa.
2. Usar o Google Colab ou o notebook do VS Code para escrever e executar código.
3. Trabalhar com variáveis, tipos, entrada e saída e operadores em Python.
4. Escrever programas com condicionais e laços.
5. Criar funções e manipular listas, a primeira estrutura de dados da disciplina.

---

## Roteiro

| Parte | Tema |
| :---: | --- |
| 1 | O que é uma estrutura de dados |
| 2 | Ambiente de trabalho: Colab e VS Code |
| 3 | Variáveis, tipos, entrada e saída, operadores |
| — | *Intervalo* |
| 4 | Condicionais e laços |
| 5 | Funções e listas |
| Fechamento | Desafio, tarefa e próxima aula |

---

## Parte 1 – O que é uma estrutura de dados

> **Estrutura de dados** é a forma de organizar e armazenar dados na memória para que as operações necessárias — inserir, remover, buscar, ordenar — sejam feitas de modo eficiente.
>
> *"Algoritmos + Estruturas de Dados = Programas"* — Niklaus Wirth, 1976

### Do dado ao Tipo Abstrato de Dados

| Nível | Exemplo | Ideia |
| --- | --- | --- |
| Dado | `17`, `"Ana"`, `True` | Um valor isolado |
| Tipo de dado | `int`, `str`, `bool` | Valores possíveis e operações válidas |
| Estrutura de dados | `[17, 21, 19]` | Vários dados e as relações entre eles |
| Tipo Abstrato de Dados (TAD) | Pilha: `empilhar()`, `desempilhar()` | Diz **o que** faz e esconde **como** é feito |

### Como os dados ficam na memória

- **Alocação contígua (array):** os itens ficam lado a lado. O acesso a qualquer posição é imediato, mas inserir no meio exige deslocar os itens seguintes.
- **Alocação encadeada (lista ligada):** cada nó guarda o valor e a referência do próximo. Inserir é só trocar uma referência, mas para chegar a um item é preciso percorrer a cadeia.

### Classificação

| Tipo | Característica | Exemplos |
| --- | --- | --- |
| Lineares | Cada elemento tem um antecessor e um sucessor | Arrays, listas ligadas, pilhas, filas |
| Não lineares | Um elemento se liga a vários outros | Árvores, heaps, grafos |
| Associativas | O acesso é feito por uma chave | Tabelas hash, `dict` e `set` |

Outra classificação: **estáticas** (tamanho fixo) × **dinâmicas** (crescem e encolhem durante a execução).

### Estruturas no dia a dia

| Estrutura | Exemplo do cotidiano | Onde aparece na computação |
| --- | --- | --- |
| Pilha | Pilha de pratos | Desfazer/refazer, histórico do navegador |
| Fila | Fila do banco | Fila de impressão, atendimento de requisições |
| Lista ligada | Vagões de um trem | Playlists, gerência de memória |
| Tabela hash | Índice de um livro | `dict` do Python, caches, bancos de dados |
| Árvore | Organograma | Pastas do computador, buscas rápidas |

### Uma breve história

| Ano | Quem | Marco |
| --- | --- | --- |
| 1945 | John von Neumann | Cria o Merge Sort para o computador EDVAC |
| 1953 | Hans Peter Luhn (IBM) | Memorando interno propõe o hashing com encadeamento |
| 1955–56 | Newell, Shaw e Simon | Primeira implementação de listas ligadas, na linguagem IPL |
| 1957 | Bauer e Samelson | Pedem a patente do princípio da pilha, criado em 1955 |
| 1961 | Tony Hoare | Publica o Quicksort, criado em 1959–60 |
| 1962 | Adelson-Velsky e Landis | Publicam a árvore AVL, a primeira árvore balanceada |
| 1976 | Niklaus Wirth | Publica *Algoritmos + Estruturas de Dados = Programas* |
| 1991 | Guido van Rossum | Lança o Python |

### Como ler a notação Big-O

**O(f(n))** — lê-se "ó de f de n" — descreve como o número de passos de um algoritmo cresce à medida que a quantidade de dados *n* aumenta.

- *n* é o tamanho dos dados
- conta passos, não segundos
- ignora constantes: `3n + 5` passos é O(n)

| Notação | Nome | Exemplo | Passos com n = 1.000 | Passos com n = 1 milhão |
| :---: | --- | --- | ---: | ---: |
| O(1) | Constante | Pegar o item de uma posição: `lista[5]` | 1 | 1 |
| O(log n) | Logarítmica | Busca binária: abrir o dicionário ao meio | ≈ 10 | ≈ 20 |
| O(n) | Linear | Percorrer a lista inteira com um `for` | 1.000 | 1.000.000 |
| O(n log n) | Linearítmica | Ordenar com Merge Sort (ou Quick Sort, em média) | ≈ 10.000 | ≈ 20.000.000 |
| O(n²) | Quadrática | Dois `for` aninhados: comparar todos com todos | 1.000.000 | 1.000.000.000.000 |

### Exemplo: a lista tem itens repetidos?

O mesmo problema resolvido com duas estruturas diferentes:

```python
# Versão 1 · O(n²): compara cada item com todos os seguintes
def tem_repetido(lista):
    for i in range(len(lista)):
        for j in range(i + 1, len(lista)):
            if lista[i] == lista[j]:
                return True
    return False
```

```python
# Versão 2 · O(n): uma única passada, usando um set (tabela hash)
def tem_repetido(lista):
    vistos = set()
    for x in lista:
        if x in vistos:   # O(1)
            return True
        vistos.add(x)
    return False
```

Com uma lista de 20.000 itens sem repetição: **≈ 200 milhões de comparações (6,7 s)** na versão 1 contra **20 mil consultas (2,5 ms)** na versão 2. Os tempos variam conforme o computador; a diferença de escala, não.

### Não existe estrutura perfeita

| Estrutura | Acesso por posição | Busca por valor | Inserção | Remoção |
| --- | :---: | :---: | :---: | :---: |
| Array (`list` do Python) | O(1) | O(n) | O(n) ¹ | O(n) ¹ |
| Lista ligada | O(n) | O(n) | O(1) ² | O(1) ² |
| Pilha e fila | só o topo/frente | O(n) | O(1) | O(1) |
| Tabela hash | não se aplica | O(1) ³ | O(1) ³ | O(1) ³ |
| Árvore de busca balanceada | não se aplica | O(log n) | O(log n) | O(log n) |

¹ no fim da lista é O(1) · ² quando já se tem a referência do nó · ³ no caso médio

### Como escolher a estrutura certa

| Pergunta | Estrutura |
| --- | --- |
| Preciso acessar um item pela posição? | Array |
| O último que entra é o primeiro a sair? | Pilha |
| Atendo na ordem de chegada? | Fila |
| Insiro e removo muito no início ou no meio? | Lista ligada |
| Busco por uma chave, como CPF ou código? | Tabela hash |
| Quero itens sem repetição e testar se existem? | Conjunto (`set`) |
| Preciso dos dados ordenados e de busca rápida? | Árvore de busca |
| Atendo sempre o mais urgente primeiro? | Heap |

---

## Parte 2 – Ambiente de trabalho

| Google Colab (casa e laboratório com internet) | VS Code no laboratório (Prompt de Comando bloqueado) |
| --- | --- |
| Roda no navegador, sem instalar nada | Abra o `.ipynb` e escolha o Python como *kernel* |
| **Arquivo > Salvar uma cópia no Drive** | Arquivos `.py`: tecla `F5` |
| **Compartilhar > Qualquer pessoa com o link** | Programas com `input()`: notebook ou IDLE |

- Execute uma célula com **`Shift + Enter`**.
- As variáveis criadas em uma célula continuam na memória para as próximas.
- Se aparecer `NameError` ou a sessão expirar, use **Ambiente de execução > Executar tudo**.

---

## Parte 3 – Variáveis, tipos, entrada e saída, operadores

Em Python, uma variável é um **nome que aponta para um objeto**. O tipo pertence ao objeto, não à variável.

```python
idade = 17
print(type(idade))        # <class 'int'>
idade = "dezessete"
print(type(idade))        # <class 'str'>
```

| Tipo | Exemplo | Atenção |
| --- | --- | --- |
| `int` | `idade = 17` | Inteiros sem limite de tamanho |
| `float` | `preco = 19.90` | Ponto, não vírgula; `0.1 + 0.2` ≠ `0.3` |
| `str` | `nome = "Ana"` | Imutável |
| `bool` | `aprovado = True` | `True` e `False` com inicial maiúscula |
| `None` | `proximo = None` | Marcará o fim de uma lista ligada |

**`input()` sempre devolve texto:**

```python
a = int(input("Número: "))
b = int(input("Número: "))
print(f"Soma: {a + b}")
```

**Operadores `//` e `%`**, que aparecem o semestre todo:

```python
print(17 // 5, 17 % 5)       # 3 2

inicio, fim = 0, 9
meio = (inicio + fim) // 2   # 4 → busca binária

chave, tamanho = 1234, 10
posicao = chave % tamanho    # 4 → tabela hash
```

---

## Parte 4 – Condicionais e laços

```python
media = 6.5
if media >= 6:
    situacao = "Aprovado"
elif media >= 4:
    situacao = "Recuperação"
else:
    situacao = "Reprovado"
print(situacao)
```

| `range` | Gera |
| --- | --- |
| `range(5)` | 0 1 2 3 4 |
| `range(1, 6)` | 1 2 3 4 5 |
| `range(0, 10, 2)` | 0 2 4 6 8 |
| `range(5, 0, -1)` | 5 4 3 2 1 |

**Busca sequencial com `while` e `break`, contando comparações:**

```python
numeros = [4, 8, 15, 16, 23, 42]
procurado = 16

i = 0
comparacoes = 0
while i < len(numeros):
    comparacoes += 1
    if numeros[i] == procurado:
        print("Achei na posição", i)
        break
    i += 1

print("Comparações:", comparacoes)   # 4
```

Contar passos como esse é o ponto de partida da análise de complexidade.

---

## Parte 5 – Funções e listas

**`return` devolve, `print` só mostra:**

```python
def media(n1, n2, peso1=1, peso2=1):
    """Média ponderada de duas notas."""
    return (n1 * peso1 + n2 * peso2) / (peso1 + peso2)

print(media(6, 8))            # 7.0
print(media(6, 8, peso2=2))   # 7.33...
```

**Operações com listas:**

| Operação | Código |
| --- | --- |
| Acessar | `fila[0]`, `fila[-1]` |
| Inserir no fim | `fila.append(x)` |
| Inserir no início | `fila.insert(0, x)` |
| Remover do fim | `fila.pop()` |
| Remover por valor | `fila.remove(x)` |
| Tamanho | `len(fila)` |
| Pertinência | `x in fila` |

**Listas são referências:**

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)        # [1, 2, 3, 4]
print(a is b)   # True

c = a.copy()    # cópia independente
```

🔍 Cole esse código no [Python Tutor](https://pythontutor.com) e veja as duas variáveis apontando para o mesmo objeto. É assim que ligaremos os nós de uma lista ligada.

---

## Exercícios em sala

| Nº | Enunciado |
| :---: | --- |
| 1 | Leia nome, peso (kg) e altura (m) e exiba o IMC com 2 casas decimais. |
| 2 | Leia um total de segundos e exiba no formato `h:mm:ss` (ex.: `3725` → `1:02:05`). |
| 3 | Leia um inteiro e informe se é positivo, negativo ou zero, e se é par ou ímpar. |
| 4 | Leia um número e exiba sua tabuada de 1 a 10. |
| 5 | Leia números até digitar 0 e exiba a soma e a quantidade de números lidos. |
| 6 | Crie a função `eh_primo(n)`. |
| 7 | Crie a função `maior(lista)` **sem usar `max()`**. |
| 8 | Crie a função `inverter(lista)` **sem usar `reverse()` nem `[::-1]`**. |

---

## Desafio: `append` e `insert(0)` custam o mesmo?

Execute a célula do desafio no notebook e compare os tempos:

| Elementos inseridos | `append` (fim) | `insert(0)` (início) |
| ---: | ---: | ---: |
| 25 mil | 2 ms | 85 ms |
| 50 mil | 4 ms | 341 ms |
| 100 mil | 7 ms | 1.332 ms |
| 200 mil | 16 ms | 4.660 ms |

Com 200 mil elementos, inserir no início foi cerca de **300 vezes mais lento**. Anote sua hipótese no notebook: por que isso acontece?

---

## Tarefa para casa

Entregar no notebook da aula até o próximo encontro (24/02).

1. Concluir os exercícios 1 a 8.
2. **Mini-agenda:** com uma lista de nomes, criar as funções `adicionar`, `remover`, `buscar` e `listar` e um menu com `while` que trate opções inválidas.
3. **Reflexão:** se a agenda tivesse 1 milhão de nomes, qual função ficaria mais lenta? Por quê?
4. Preencher a célula **"Uso de IA"**.

**Critérios:** executa sem erro · usa `return` corretamente · trata opção inválida · reflexão coerente.

---

## Uso de IA

> **A IA é sua tutora, não quem resolve por você.**

Prompts recomendados:

- *"Não me dê o código. Me dê uma dica para eu começar."*
- *"Meu código dá este erro: [erro]. Explique a causa sem corrigir."*
- *"Explique linha por linha o que este código faz."*

Tente primeiro sozinho, declare o uso na célula **"Uso de IA"** e esteja pronto para explicar qualquer linha do que entregar. Declarar não tira nota; esconder tira.

---

## Próxima aula · 24/02

- Classes e objetos em Python
- Tipo Abstrato de Dados e encapsulamento
- A mini-agenda vira a classe `Agenda`
- Big-O: por que o `insert(0)` é tão lento

[⬅️ Voltar ao README principal](../README.md)
