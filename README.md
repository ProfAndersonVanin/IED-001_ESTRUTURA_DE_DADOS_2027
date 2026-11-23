# 🗂️ Estruturas de Dados em Python

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-notebooks-F9AB00?logo=googlecolab&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-Jupyter-007ACC?logo=visualstudiocode&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20andamento-brightgreen)

Repositório oficial da disciplina **Estruturas de Dados**, com notebooks das aulas, listas de exercícios, implementações de referência e orientações para o projeto final.

> **Objetivo:** selecionar as estruturas de dados e as respectivas representações que sejam mais adequadas a uma dada aplicação, implementando-as com uso dos recursos de linguagem de programação.

---

## 📑 Sumário

- [Ementa](#-ementa)
- [Ferramentas](#-ferramentas)
- [Como usar este repositório](#-como-usar-este-repositório)
- [Estrutura de pastas](#-estrutura-de-pastas)
- [Conteúdo por unidade](#-conteúdo-por-unidade)
- [Cronograma semanal](#-cronograma-semanal)
- [Avaliação](#-avaliação)
- [Projeto final](#-projeto-final)
- [Regras de entrega](#-regras-de-entrega)
- [Referências](#-referências)
- [Autor](#-autor)

---

## 📘 Ementa

Estruturas abstratas de dados e encapsulamento. Arrays. Listas ligadas: listas simples, duplas e circulares. Pilhas, filas, alocação dinâmica, recursividade, listas encadeadas, tabelas de espalhamento e árvores. Pilhas e filas. Métodos de ordenação e busca.

---

## 🧰 Ferramentas

Todas gratuitas.

| Ferramenta | Para que serve |
| --- | --- |
| [Google Colab](https://colab.research.google.com) | Ambiente principal: notebooks no navegador, sem instalação |
| [VS Code](https://code.visualstudio.com) + extensões Python e Jupyter | Ambiente local no laboratório e projeto final |
| IDLE (vem com o Python) | Programas com `input()` no laboratório |
| [Python Tutor](https://pythontutor.com) | Visualizar referências, nós, recursão e árvores passo a passo |
| [VisuAlgo](https://visualgo.net) | Animações de ordenação, hash, árvores e heaps |

---

## 🚀 Como usar este repositório

### Opção 1 – Google Colab (recomendada)

1. Abra o notebook desejado pelo botão **Open in Colab** do índice da unidade.
2. Vá em **Arquivo > Salvar uma cópia no Drive**.
3. Trabalhe sempre na **sua cópia**.

Para abrir qualquer notebook deste repositório no Colab, use o endereço:

```
https://colab.research.google.com/github/<usuario>/<repositorio>/blob/main/<caminho/do/notebook>.ipynb
```

### Opção 2 – Ambiente local (VS Code)

```bash
git clone https://github.com/<usuario>/<repositorio>.git
cd <repositorio>
python -m pip install -r requirements.txt
```

Abra a pasta no VS Code, abra um arquivo `.ipynb` e selecione o Python instalado como *kernel*.

> 💡 **No laboratório**, o Prompt de Comando é bloqueado: use notebooks `.ipynb`, `F5` para arquivos `.py` e o IDLE para programas com `input()`.

### Dependências (`requirements.txt`)

```
matplotlib
numpy
ipykernel
notebook
```

---

## 📁 Estrutura de pastas

```
estruturas-de-dados-python/
├── README.md
├── requirements.txt
├── 00_apresentacao/
│   └── plano_de_ensino.md
├── 01_fundamentos/
│   ├── semana01_revisao_python.ipynb
│   ├── semana02_tad_encapsulamento_bigo.ipynb
│   └── exercicios/
├── 02_arrays_recursividade/
├── 03_listas_ligadas/
├── 04_pilhas_filas/
├── 05_hash/
├── 06_arvores/
├── 07_ordenacao_busca/
├── implementacoes/          # código de referência (.py) de cada estrutura
│   ├── lista_simples.py
│   ├── lista_dupla.py
│   ├── pilha.py
│   ├── fila.py
│   ├── tabela_hash.py
│   ├── bst.py
│   └── ordenacao.py
└── projeto_final/
    └── orientacoes.md
```

---

## 📚 Conteúdo por unidade

<details>
<summary><b>Unidade 1 – Fundamentos</b></summary>

- Revisão de Python: variáveis, tipos, operadores, condicionais, laços, funções e listas
- Variáveis como referências a objetos
- Classes e objetos: atributos, métodos, `__init__`, `__str__`
- Tipos Abstratos de Dados (TAD): interface × implementação
- Encapsulamento: `_`, `__`, métodos de acesso, `@property`
- Complexidade de algoritmos: notação Big-O
- Medição de tempo com `time` e `timeit`

</details>

<details>
<summary><b>Unidade 2 – Arrays e Recursividade</b></summary>

- Arrays estáticos × dinâmicos; `list`, módulo `array` e NumPy
- Custos de acesso, inserção, remoção e busca
- Matrizes (listas de listas)
- TAD `Vetor` com capacidade fixa
- Recursividade: caso base, caso recursivo, pilha de chamadas
- Fatorial, Fibonacci, potência, palíndromo
- Recursão × iteração e `RecursionError`

</details>

<details>
<summary><b>Unidade 3 – Listas Ligadas e Alocação Dinâmica</b></summary>

- Alocação estática × dinâmica; referências como ponteiros
- Classe `Node`
- Lista simplesmente encadeada: inserir, remover, buscar, percorrer
- Lista duplamente encadeada
- Lista circular simples e dupla
- Array × lista ligada

</details>

<details>
<summary><b>Unidade 4 – Pilhas e Filas</b></summary>

- Pilha (LIFO) com `list` e com nós encadeados
- Aplicações: parênteses balanceados, desfazer/refazer, notação pós-fixa
- Fila (FIFO) com nós encadeados
- Fila circular, `collections.deque` e fila de prioridade
- Simulação de atendimento

</details>

<details>
<summary><b>Unidade 5 – Tabelas de Espalhamento (Hash)</b></summary>

- Funções hash e colisões
- Encadeamento (chaining) e endereçamento aberto
- Fator de carga e rehashing
- Implementação de `TabelaHash`
- Funcionamento interno de `dict` e `set`

</details>

<details>
<summary><b>Unidade 6 – Árvores</b></summary>

- Terminologia: raiz, folha, altura, profundidade, grau
- Árvore binária e percursos (pré, em, pós-ordem e por nível)
- Árvore Binária de Busca: inserção, busca, mínimo/máximo, remoção
- Balanceamento: árvore AVL e rotações
- Heap binário e `heapq`

</details>

<details>
<summary><b>Unidade 7 – Ordenação e Busca</b></summary>

- Busca sequencial e busca binária
- Bubble, Selection e Insertion Sort
- Merge, Quick e Heap Sort
- Estabilidade e ordenação in-place
- Comparação experimental com `matplotlib`
- `sorted()`, `list.sort()` e Timsort

</details>

---

## 🗓️ Cronograma semanal

| Semana | Conteúdo | Prática |
| :---: | --- | --- |
| 1 | Apresentação; revisão de Python | Primeiro notebook; exercícios de revisão |
| 2 | Classes, TAD, encapsulamento, Big-O | Classe `Agenda`; medições com `timeit` |
| 3 | Arrays e matrizes | TAD `Vetor` |
| 4 | Recursividade | Python Tutor; Fibonacci recursivo × iterativo |
| 5 | Alocação dinâmica; lista simples | `ListaSimples` |
| 6 | Lista simples (cont.); lista dupla | `ListaDupla` |
| 7 | Lista circular; revisão | Playlist em loop |
| 8 | 📝 **Avaliação 1** | Prova prática |
| 9 | Pilhas | Verificador de parênteses |
| 10 | Aplicações de pilha; filas | Calculadora pós-fixa; `Fila` |
| 11 | Fila circular, deque, prioridade | Simulação de atendimento |
| 12 | Hash: encadeamento | `TabelaHash` |
| 13 | Hash: endereçamento aberto; `dict`/`set` | Agenda com hash |
| 14 | Árvores e percursos | Percursos |
| 15 | Árvore Binária de Busca | Classe `BST` |
| 16 | AVL e heap | `heapq` |
| 17 | Busca; ordenação simples | Contagem de comparações |
| 18 | Ordenação eficiente | Gráficos de desempenho |
| 19 | 🎯 **Avaliação 2 / Projeto final** | Apresentações |
| 20 | Recuperação e encerramento | — |

---

## 📊 Avaliação

| Instrumento | Conteúdo | Quando |
| --- | --- | --- |
| Listas de exercícios | Uma por unidade | Ao longo do semestre |
| Avaliação 1 | Unidades 1 a 3 | Semana 8 |
| Avaliação 2 / Projeto final | Unidades 4 a 7 | Semana 19 |

> Os pesos de cada instrumento seguem o plano de ensino da instituição.

---

## 🎯 Projeto final

Projeto em grupo que use **pelo menos duas estruturas** estudadas, com justificativa da escolha de cada uma. Sugestões:

- **Pronto-atendimento:** fila de prioridade para triagem + hash para cadastro de pacientes
- **Editor de texto:** pilhas para desfazer/refazer + lista ligada para as linhas
- **Catálogo de produtos:** BST × hash, com relatório comparativo de desempenho
- **Analisador de ordenação:** todos os algoritmos comparados com gráficos

---

## 📤 Regras de entrega

- Notebooks nomeados como `semanaXX_NomeSobrenome.ipynb`
- Entrega por link do Colab (permissão de visualização) ou arquivo `.ipynb`
- Código deve executar do início ao fim sem erros (**Ambiente de execução > Executar tudo**)
- Não usar estruturas prontas do Python quando o enunciado pedir implementação própria
- Uso de IA generativa é permitido para tirar dúvidas; o código entregue deve ser compreendido e explicado pelo aluno

---

## 📖 Referências

- CORMEN, T. H. et al. *Algoritmos: teoria e prática*. Rio de Janeiro: Elsevier.
- GOODRICH, M. T.; TAMASSIA, R.; GOLDWASSER, M. H. *Data Structures and Algorithms in Python*. Wiley.
- MILLER, B.; RANUM, D. *Problem Solving with Algorithms and Data Structures using Python*. Disponível gratuitamente em [runestone.academy](https://runestone.academy).
- Documentação oficial do Python: [docs.python.org/pt-br](https://docs.python.org/pt-br/3/)

---

## 👨‍🏫 Autor

**Prof. Anderson Silva Vanin**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-anderson--vanin-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anderson-vanin)

---

<sub>Material didático de uso educacional. Sugestões e correções são bem-vindas via *issues* ou *pull requests*.</sub>
