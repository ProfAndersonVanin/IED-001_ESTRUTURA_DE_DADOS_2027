# 📋 Plano de Ensino – Estruturas de Dados

> Pasta `00_apresentacao` · Leia este documento antes da primeira aula.

---

## 1. Identificação

| Item | Descrição |
| --- | --- |
| **Disciplina** | Estruturas de Dados |
| **Professor** | Prof. Anderson Silva Vanin |
| **Instituição / Curso** | _a preencher_ |
| **Semestre letivo** | _a preencher_ |
| **Carga horária** | _a preencher_ (20 semanas) |
| **Linguagem** | Python 3.12 ou superior |
| **Ambientes** | Google Colab (principal) e VS Code com notebooks (laboratório) |
| **Pré-requisito** | Lógica de programação / Algoritmos |

---

## 2. Objetivo geral

Selecionar as estruturas de dados e as respectivas representações que sejam mais adequadas a uma dada aplicação, implementando-as com uso dos recursos de linguagem de programação.

## 3. Objetivos específicos

Ao final da disciplina, o aluno deverá ser capaz de:

1. Explicar o conceito de Tipo Abstrato de Dados e aplicar encapsulamento em classes Python.
2. Analisar o custo de operações e algoritmos usando a notação Big-O.
3. Implementar arrays, listas ligadas (simples, duplas e circulares), pilhas, filas, tabelas hash e árvores sem depender das estruturas prontas da linguagem.
4. Resolver problemas usando recursividade, reconhecendo quando ela é vantajosa.
5. Implementar e comparar métodos de ordenação e busca.
6. Justificar a escolha de uma estrutura de dados para uma aplicação real.

---

## 4. Ementa

Estruturas abstratas de dados e encapsulamento. Arrays. Listas ligadas: listas simples, duplas e circulares. Pilhas, filas, alocação dinâmica, recursividade, listas encadeadas, tabelas de espalhamento e árvores. Pilhas e filas. Métodos de ordenação e busca.

---

## 5. Conteúdo programático

| Unidade | Tema | Semanas | Pasta |
| :---: | --- | :---: | --- |
| 1 | Fundamentos: revisão de Python, TAD, encapsulamento, Big-O | 1–2 | `01_fundamentos` |
| 2 | Arrays e recursividade | 3–4 | `02_arrays_recursividade` |
| 3 | Listas ligadas e alocação dinâmica | 5–7 | `03_listas_ligadas` |
| 4 | Pilhas e filas | 9–11 | `04_pilhas_filas` |
| 5 | Tabelas de espalhamento (hash) | 12–13 | `05_hash` |
| 6 | Árvores: binária, BST, AVL, heap | 14–16 | `06_arvores` |
| 7 | Métodos de ordenação e busca | 17–18 | `07_ordenacao_busca` |

O detalhamento de cada unidade está no [README principal](../README.md#-conteúdo-por-unidade).

---

## 6. Metodologia

- **Aulas expositivas curtas** seguidas de demonstração de código ao vivo.
- **Prática em notebooks**: cada aula tem um notebook com teoria, exemplos e células para exercícios.
- **Visualização**: uso do Python Tutor e do VisuAlgo para enxergar o que acontece na memória antes de implementar.
- **Implementação do zero**: as estruturas são construídas pelos alunos e depois comparadas com as prontas do Python.
- **Aprendizagem baseada em projeto**: projeto final em grupo aplicando as estruturas estudadas.

---

## 7. Recursos

Todos gratuitos.

| Recurso | Uso |
| --- | --- |
| [Google Colab](https://colab.research.google.com) | Notebooks das aulas e entregas |
| VS Code + extensões Python e Jupyter | Ambiente local no laboratório |
| IDLE | Programas com `input()` no laboratório |
| [Python Tutor](https://pythontutor.com) | Visualização de memória e execução passo a passo |
| [VisuAlgo](https://visualgo.net) | Animações de estruturas e algoritmos |
| Este repositório no GitHub | Material das aulas e código de referência |

> 💡 **No laboratório** o Prompt de Comando é bloqueado. Use notebooks `.ipynb`, a tecla `F5` para arquivos `.py` e o IDLE para programas com `input()`.

---

## 8. Avaliação

| Instrumento | Conteúdo | Quando | Peso |
| --- | --- | --- | :---: |
| Listas de exercícios | Uma por unidade | Ao longo do semestre | _a definir_ |
| Avaliação 1 (prova prática) | Unidades 1 a 3 | Semana 8 | _a definir_ |
| Avaliação 2 / Projeto final | Unidades 4 a 7 | Semana 19 | _a definir_ |

**Recuperação:** semana 20, com atividade prática no Colab.

### Critérios de correção dos códigos

- Executa do início ao fim sem erros
- Atende ao enunciado (inclusive restrições, como "sem usar `sort()`")
- Organização: nomes claros, funções e classes bem definidas
- Tratamento de casos-limite (lista vazia, elemento inexistente etc.)
- Capacidade de explicar o próprio código

---

## 9. Cronograma resumido

| Semana | Tema |
| :---: | --- |
| 1 | Apresentação da disciplina; revisão de Python |
| 2 | Classes, TAD, encapsulamento, Big-O |
| 3 | Arrays e matrizes |
| 4 | Recursividade |
| 5 | Lista simplesmente encadeada |
| 6 | Lista duplamente encadeada |
| 7 | Lista circular; revisão |
| 8 | 📝 **Avaliação 1** |
| 9 | Pilhas |
| 10 | Aplicações de pilha; filas |
| 11 | Fila circular, deque, fila de prioridade |
| 12 | Hash: encadeamento |
| 13 | Hash: endereçamento aberto; `dict` e `set` |
| 14 | Árvores e percursos |
| 15 | Árvore Binária de Busca |
| 16 | AVL e heap |
| 17 | Busca; ordenação simples |
| 18 | Ordenação eficiente; comparação de desempenho |
| 19 | 🎯 **Avaliação 2 / Projeto final** |
| 20 | Recuperação e encerramento |

---

## 10. Combinados da turma

- **Entregas:** notebook nomeado `semanaXX_NomeSobrenome.ipynb`, por link do Colab (permissão de visualização) ou arquivo `.ipynb`.
- **Prazos:** entregas fora do prazo seguem a regra definida pelo professor no início do semestre.
- **Implementação própria:** quando o enunciado pedir, não usar as estruturas prontas do Python (`sort()`, `max()`, `dict` etc.).
- **IA generativa:** permitida para tirar dúvidas e revisar conceitos. O código entregue deve ser compreendido e explicado pelo aluno.
- **Plágio:** trabalhos idênticos recebem nota zero para todos os envolvidos.
- **Comunicação:** _canal da turma a preencher_.

---

## 11. Primeiros passos (antes da Semana 1)

- [ ] Ter uma conta Google ativa
- [ ] Acessar o [Google Colab](https://colab.research.google.com) e criar um notebook de teste
- [ ] Abrir o [Python Tutor](https://pythontutor.com) e executar `print("Olá")`
- [ ] Ler este plano de ensino e anotar dúvidas para a primeira aula
- [ ] (Opcional) Criar uma conta no [GitHub](https://github.com)

---

## 12. Bibliografia

### Básica

- CORMEN, T. H.; LEISERSON, C. E.; RIVEST, R. L.; STEIN, C. *Algoritmos: teoria e prática*. Rio de Janeiro: Elsevier.
- GOODRICH, M. T.; TAMASSIA, R.; GOLDWASSER, M. H. *Data Structures and Algorithms in Python*. Hoboken: Wiley.
- MILLER, B.; RANUM, D. *Problem Solving with Algorithms and Data Structures using Python*. Disponível gratuitamente em [runestone.academy](https://runestone.academy).

### Complementar

- Documentação oficial do Python em português: [docs.python.org/pt-br](https://docs.python.org/pt-br/3/)
- BHARGAVA, A. Y. *Entendendo Algoritmos*. São Paulo: Novatec.

---

⬅️ [Voltar ao README principal](../README.md) · ➡️ [Ir para a Unidade 1](../01_fundamentos/)
