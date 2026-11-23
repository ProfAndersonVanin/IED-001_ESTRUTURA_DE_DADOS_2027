# Semana 1 – Estruturas de Dados em Python

Nov 23, 2026 · @Anderson Vanin

Apresentação da disciplina e revisão de Python, preparando a base para TAD, recursão e estruturas encadeadas nas próximas semanas.

## Objetivos de aprendizagem

Ao final da semana, o aluno deverá ser capaz de:

1. Explicar o que é uma estrutura de dados e por que a escolha da estrutura afeta o desempenho de um programa.
2. Descrever como a disciplina será conduzida: conteúdos, avaliação, ferramentas e entregas.
3. Criar, executar e compartilhar um notebook no Google Colab (ou no VS Code, no laboratório).
4. Usar corretamente variáveis, tipos primitivos, entrada e saída e operadores em Python.
5. Escrever programas com condicionais (`if/elif/else`) e laços (`for`, `while`).
6. Criar funções com parâmetros e retorno, e manipular listas com as operações básicas.

**Pré-requisito:** lógica de programação (algoritmos, variáveis, decisão e repetição) em qualquer linguagem.

## Roteiro da aula

Roteiro para um encontro de 4 aulas de 50 minutos (200 min). Se a carga semanal for diferente, as Partes 4 e 5 podem ser divididas em dois encontros.

| Tempo | Bloco | Atividade |
| --- | --- | --- |
| 0–30 min | Parte 1 | Apresentação da disciplina e dinâmica de abertura |
| 30–50 min | Parte 2 | Configuração do ambiente: abrir o primeiro notebook |
| 50–85 min | Parte 3 | Variáveis, tipos, entrada e saída, operadores (demonstração + exercícios 1 e 2) |
| 85–95 min | — | Intervalo |
| 95–140 min | Parte 4 | Condicionais e laços (demonstração + exercícios 3 a 5) |
| 140–185 min | Parte 5 | Funções e listas (demonstração + exercícios 6 a 8) |
| 185–200 min | Fechamento | Correção comentada, tarefa para casa e prévia da semana 2 |

**Material do professor:** notebook `semana01_revisao_python.ipynb` com as seções desta página (teoria curta, código de exemplo e células vazias para os exercícios), compartilhado em modo leitura para os alunos salvarem uma cópia.

## Parte 1 – Apresentação da disciplina (30 min)

**Abertura com uma pergunta (5 min).** "Como o Google encontra um resultado entre bilhões de páginas em menos de 1 segundo? Como o botão Desfazer do Word sabe o que você fez por último?" A resposta é: escolhendo a estrutura de dados certa. Usar essa pergunta para definir o termo.

**O que é estrutura de dados.** É a forma de organizar dados na memória para que as operações necessárias (inserir, remover, buscar, ordenar) sejam feitas de modo eficiente. Exemplos do cotidiano:

| Estrutura | Exemplo do dia a dia | Onde aparece na computação |
| --- | --- | --- |
| Pilha | Pilha de pratos | Desfazer/refazer, histórico do navegador |
| Fila | Fila do banco | Fila de impressão, atendimento de requisições |
| Lista ligada | Vagões de um trem | Playlists, alocação de memória |
| Tabela hash | Índice remissivo de um livro | `dict` do Python, cache, banco de dados |
| Árvore | Árvore genealógica, organograma | Pastas do sistema, busca rápida |

**Ementa e objetivo.** Ler o objetivo oficial e destacar a ideia central: *escolher a estrutura mais adequada a cada aplicação e implementá-la*.

**Cronograma.** Mostrar as 7 unidades e as 20 semanas, com as duas avaliações (semanas 8 e 19).

**Avaliação.** Apresentar os critérios (ajustar aos pesos da instituição):

- Listas de exercícios em notebook, uma por unidade
- Avaliação 1 (semana 8) e Avaliação 2 / projeto final (semana 19)
- Projeto final aplicado, em grupo, usando ao menos duas estruturas

**Ferramentas.** Google Colab (principal), Python Tutor e VisuAlgo (visualização), VS Code no laboratório. Todas gratuitas.

**Combinados.** Forma de entrega (link do Colab ou arquivo `.ipynb`), prazos, uso de IA generativa (permitido para tirar dúvidas, não para entregar código pronto sem entender) e canal de comunicação da turma.

## Parte 2 – Ambiente de trabalho (20 min)

**Google Colab (casa e laboratório com internet)**

1. Acessar [colab.research.google.com](https://colab.research.google.com) com a conta Google.
2. Abrir o link do notebook da semana e clicar em **Arquivo > Salvar uma cópia no Drive**.
3. Renomear para `semana01_NomeSobrenome.ipynb`.
4. Conhecer os dois tipos de célula: **texto** (anotações em Markdown) e **código**.
5. Executar uma célula com `Shift+Enter` e observar que as variáveis continuam na memória para as próximas células.
6. Compartilhar: botão **Compartilhar > Qualquer pessoa com o link pode ver**.

**VS Code no laboratório (Prompt de Comando bloqueado)**

- Criar ou abrir um arquivo `.ipynb` e selecionar o Python instalado como *kernel*. Funciona igual ao Colab.
- Arquivos `.py` são executados com `F5` (saída no *Debug Console*). Programas com `input()` devem ser feitos no notebook ou no IDLE.

**Primeira célula da turma:**

```python
nome = "Ana"
print(f"Olá, {nome}! Bem-vinda à disciplina de Estruturas de Dados.")
```

**Erros comuns nesta etapa:** executar uma célula sem ter executado as anteriores (`NameError`); editar o notebook do professor em vez da cópia; sessão do Colab expirada (basta reexecutar com **Ambiente de execução > Executar tudo**).

## Parte 3 – Variáveis, tipos, entrada e saída, operadores (35 min)

**Variáveis e tipos primitivos.** Em Python a variável é um nome que aponta para um objeto; o tipo é do objeto, não da variável (tipagem dinâmica). Esse ponto prepara a ideia de *referência*, essencial para listas ligadas.

| Tipo | Exemplo | Observação |
| --- | --- | --- |
| `int` | `idade = 17` | Inteiros sem limite de tamanho |
| `float` | `preco = 19.90` | Ponto como separador decimal |
| `str` | `nome = "Ana"` | Aspas simples ou duplas; imutável |
| `bool` | `aprovado = True` | `True` ou `False`, com inicial maiúscula |
| `NoneType` | `proximo = None` | "Nenhum valor"; marcará o fim de uma lista ligada |

```python
idade = 17
print(type(idade))        # <class 'int'>
idade = "dezessete"
print(type(idade))        # <class 'str'> — a mesma variável aponta para outro objeto
```

**Entrada e saída.** `input()` sempre devolve texto; converter com `int()` ou `float()`. Usar f-strings para exibir.

```python
nome = input("Seu nome: ")
nota = float(input("Sua nota: "))
print(f"{nome} tirou {nota:.1f}")
```

**Operadores.**

| Categoria | Operadores | Destaque |
| --- | --- | --- |
| Aritméticos | `+ - * / // % **` | `//` divisão inteira e `%` resto serão usados em hash e busca binária |
| Relacionais | `== != > < >= <=` | Retornam `bool` |
| Lógicos | `and or not` | Avaliação em curto-circuito |
| Atribuição | `= += -= *=` | `contador += 1` |
| Pertinência | `in`, `not in` | `"a" in "casa"` → `True` |

```python
print(17 // 5, 17 % 5)   # 3 2
meio = (0 + 9) // 2      # 4 — fórmula do meio na busca binária
```

## Parte 4 – Condicionais e laços (45 min)

**Condicionais.** Indentação de 4 espaços define o bloco; `elif` evita `if` aninhados.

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

**Laço `for`.** Percorre uma sequência ou um intervalo com `range(início, fim, passo)`; o `fim` não é incluído.

```python
for i in range(1, 6):
    print(i, i ** 2)

for letra in "pilha":
    print(letra)
```

**Laço `while`.** Repete enquanto a condição for verdadeira. É o laço usado para percorrer uma lista ligada ("enquanto houver próximo nó").

```python
senha = ""
while senha != "1234":
    senha = input("Senha: ")
print("Acesso liberado")
```

**`break` e `continue`.** `break` encerra o laço (útil em buscas: achou, para); `continue` pula para a próxima volta.

```python
numeros = [4, 8, 15, 16, 23, 42]
for n in numeros:
    if n == 16:
        print("Encontrado!")
        break
```

**Ponte com a disciplina:** contar quantas voltas o laço deu é o primeiro passo para medir o custo de um algoritmo (Big-O, semana 2).

## Parte 5 – Funções e listas (45 min)

**Funções.** Uma função recebe parâmetros, executa um bloco e devolve um valor com `return`. Mostrar a diferença entre `return` (devolve) e `print` (só exibe), um erro muito comum.

```python
def media(n1, n2, peso1=1, peso2=1):
    """Calcula a média ponderada de duas notas."""
    return (n1 * peso1 + n2 * peso2) / (peso1 + peso2)

print(media(6, 8))            # 7.0
print(media(6, 8, peso2=2))   # 7.33...
```

Pontos a destacar: parâmetros com valor padrão, argumentos nomeados, *docstring* e escopo (variável criada dentro da função não existe fora dela).

**Listas.** A `list` é a primeira estrutura de dados da disciplina: uma sequência ordenada, mutável e indexada a partir de 0.

| Operação | Código | Resultado |
| --- | --- | --- |
| Criar | `fila = ["Ana", "Bia"]` | `['Ana', 'Bia']` |
| Acessar | `fila[0]`, `fila[-1]` | `'Ana'`, `'Bia'` |
| Inserir no fim | `fila.append("Caio")` | `['Ana', 'Bia', 'Caio']` |
| Inserir em posição | `fila.insert(0, "Davi")` | `['Davi', 'Ana', 'Bia', 'Caio']` |
| Remover do fim | `fila.pop()` | devolve `'Caio'` |
| Remover por valor | `fila.remove("Ana")` | `['Davi', 'Bia']` |
| Tamanho | `len(fila)` | `2` |
| Fatiar | `fila[0:1]` | `['Davi']` |
| Pertinência | `"Bia" in fila` | `True` |

**Lista como referência (mostrar no Python Tutor).** Duas variáveis podem apontar para a mesma lista:

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)   # [1, 2, 3, 4] — a e b são o mesmo objeto
```

Colar este código em [pythontutor.com](https://pythontutor.com) e mostrar as duas setas apontando para a mesma caixa. É exatamente o mecanismo que será usado para ligar os nós de uma lista ligada na semana 5.

**Pergunta para provocar a semana 2:** `append` e `insert(0, ...)` parecem iguais, mas em uma lista de 1 milhão de itens um é instantâneo e o outro não. Por quê?

## Exercícios em sala

| Nº | Parte | Enunciado |
| --- | --- | --- |
| 1 | 3 | Ler nome, peso (kg) e altura (m) e exibir o IMC com 2 casas decimais. |
| 2 | 3 | Ler um total de segundos e exibir no formato `h:mm:ss`, usando `//` e `%`. |
| 3 | 4 | Ler um número inteiro e informar se é positivo, negativo ou zero, e se é par ou ímpar. |
| 4 | 4 | Ler um número e exibir sua tabuada de 1 a 10. |
| 5 | 4 | Ler números até o usuário digitar 0; ao final, exibir a soma e a quantidade de números lidos. |
| 6 | 5 | Criar a função `eh_primo(n)` que retorna `True` ou `False`. |
| 7 | 5 | Criar a função `maior(lista)` que retorna o maior valor **sem usar `max()`**. |
| 8 | 5 | Criar a função `inverter(lista)` que retorna uma nova lista invertida **sem usar `reverse()` nem `[::-1]`**. |

**Gabarito (para o professor)**

```python
# 1
nome = input("Nome: ")
peso = float(input("Peso (kg): "))
altura = float(input("Altura (m): "))
print(f"{nome}, seu IMC é {peso / altura ** 2:.2f}")

# 2
total = int(input("Segundos: "))
h = total // 3600
m = (total % 3600) // 60
s = total % 60
print(f"{h}:{m:02d}:{s:02d}")

# 3
n = int(input("Número: "))
if n > 0:
    sinal = "positivo"
elif n < 0:
    sinal = "negativo"
else:
    sinal = "zero"
paridade = "par" if n % 2 == 0 else "ímpar"
print(sinal, paridade)

# 4
n = int(input("Número: "))
for i in range(1, 11):
    print(f"{n} x {i} = {n * i}")

# 5
soma = 0
qtd = 0
num = int(input("Número (0 para sair): "))
while num != 0:
    soma += num
    qtd += 1
    num = int(input("Número (0 para sair): "))
print(f"Soma: {soma} | Quantidade: {qtd}")

# 6
def eh_primo(n):
    if n < 2:
        return False
    for d in range(2, int(n ** 0.5) + 1):
        if n % d == 0:
            return False
    return True

# 7
def maior(lista):
    m = lista[0]
    for x in lista:
        if x > m:
            m = x
    return m

# 8
def inverter(lista):
    nova = []
    for i in range(len(lista) - 1, -1, -1):
        nova.append(lista[i])
    return nova

print(eh_primo(17), maior([3, 9, 2]), inverter([1, 2, 3]))  # True 9 [3, 2, 1]
```

**Pontos de atenção na correção:** no 6, discutir por que testar até a raiz quadrada basta (primeiro contato com eficiência); no 7, o que acontece com lista vazia (`IndexError`), gancho para tratamento de casos-limite; no 8, contar quantas operações o laço faz para uma lista de *n* itens.

## Tarefa para casa e conexão com a semana 2

**Tarefa (entrega no notebook, até a próxima aula):**

1. Concluir os exercícios 1 a 8 que não foram terminados em sala.
2. **Mini-agenda:** criar as funções `adicionar(agenda, nome)`, `remover(agenda, nome)`, `buscar(agenda, nome)` e `listar(agenda)`, usando uma lista de nomes. Fazer um menu com `while` que chame essas funções.
3. **Reflexão (2 a 3 linhas, em célula de texto):** se a agenda tivesse 1 milhão de nomes, qual das funções você acha que ficaria mais lenta? Por quê?

**Critérios de correção:** código executa sem erro; uso correto de funções com `return`; menu trata opção inválida; reflexão coerente.

**Conexão com a semana 2.** A mini-agenda já é, sem os alunos perceberem, um Tipo Abstrato de Dados: um conjunto de dados mais as operações que o manipulam. Na semana 2 ela será transformada em uma **classe `Agenda`** com atributos encapsulados, e a pergunta da reflexão abrirá o estudo de complexidade (Big-O), com medições usando `timeit`.
