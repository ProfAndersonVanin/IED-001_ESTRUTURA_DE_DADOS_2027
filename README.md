# IED-001 - Estruturas de Dados

![Fatec Mauá](https://img.shields.io/badge/Fatec-Mauá-B20000)
![Semestre](https://img.shields.io/badge/semestre-1º%2F2027-0F766E)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-notebooks-F9AB00?logo=googlecolab&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-Jupyter-007ACC?logo=visualstudiocode&logoColor=white)

Repositório da disciplina **IED-001 - Estruturas de Dados** da Fatec Mauá, com notebooks das aulas, slides, listas de exercícios, implementações de referência e orientações para o projeto final.

> **Objetivo:** selecionar as estruturas de dados e as respectivas representações que sejam mais adequadas a uma dada aplicação, implementando-as com uso dos recursos de linguagem de programação.

---

## Sumário

- [Informações gerais](#informações-gerais)
- [Datas importantes](#datas-importantes)
- [Cronograma](#cronograma)
- [Ementa](#ementa)
- [Conteúdo por unidade](#conteúdo-por-unidade)
- [Avaliação](#avaliação)
- [Uso de IA na disciplina](#uso-de-ia-na-disciplina)
- [Projeto final](#projeto-final)
- [Regras de entrega](#regras-de-entrega)
- [Ferramentas](#ferramentas)
- [Como usar este repositório](#como-usar-este-repositório)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Referências](#referências)
- [Professor](#professor)

---

## Informações gerais

| Item | Descrição |
| --- | --- |
| **Disciplina** | IED-001 - Estruturas de Dados |
| **Instituição** | Fatec Mauá |
| **Semestre** | 1º semestre de 2027 (aulas de 17/02 a 23/06) |
| **Horário** | Quartas-feiras à noite, 4 aulas por encontro |
| **Carga horária** | 80 aulas · 20 encontros (18 quartas-feiras + 2 reposições) |
| **Linguagem** | Python 3.12 ou superior |
| **Ambientes** | Google Colab (principal) e VS Code com notebooks (laboratório) |
| **Pré-requisito** | Lógica de programação |

---

## Datas importantes

Conforme o Calendário Acadêmico 2027 da Fatec Mauá.

| Data | Evento |
| --- | --- |
| 17/02 | Primeira aula |
| *a definir* | Reposição 1 (antes da A1) |
| 07/04 | **Avaliação 1** |
| 17/04 | Prazo para a nota da A1 no SIGA |
| 21/04 | Sem aula: feriado de Tiradentes |
| 03 a 05/05 | 25º Workshop Tecnológico e 1ª Mostra Tecnológica |
| *a definir* | Reposição 2 (antes da A2) |
| 02/06 | **Avaliação 2** com apresentação do projeto final (período da A2: 02 a 08/06) |
| 09/06 | **Trabalho prático** |
| 16/06 | Prazo de entrega das médias finais |
| 17 a 19/06 | Período para solicitar revisão da média final |
| 23/06 | Último encontro e encerramento do semestre |
| 29/06 a 05/07 | Exames finais |

---

## Cronograma

São 20 encontros (80 aulas): 18 quartas-feiras letivas e 2 reposições com datas a definir, uma antes da A1 e outra antes da A2.

| Nº | Data | Conteúdo | Prática |
| :---: | :---: | --- | --- |
| 1 | 17/02 | Apresentação da disciplina; o que são estruturas de dados; revisão de Python | Primeiro notebook; exercícios de revisão |
| 2 | 24/02 | Classes e objetos; TAD e encapsulamento; Big-O | Classe `Agenda` encapsulada; medições com `timeit` |
| 3 | 03/03 | Arrays e matrizes; operações e custos | TAD `Vetor` com capacidade fixa |
| 4 | 10/03 | Recursividade | Pilha de chamadas no Python Tutor; Fibonacci recursivo × iterativo |
| 5 | 17/03 | Alocação dinâmica; classe `Node`; lista simplesmente encadeada | Implementar `ListaSimples` |
| 6 | 24/03 | Lista duplamente encadeada | Implementar `ListaDupla` |
| 7 | 31/03 | Lista circular; array × lista ligada | Playlist em loop; rodízio de jogadores |
| 8 | Reposição 1 · *a definir* | Revisão integradora das unidades 1 a 3 | Lista de exercícios preparatória para a A1 |
| 9 | 07/04 | 📝 **Avaliação 1** (unidades 1 a 3) | Prova prática |
| 10 | 14/04 | Pilhas: conceito, implementações e aplicações | Parênteses balanceados; calculadora pós-fixa |
| — | 21/04 | *Sem aula: feriado de Tiradentes* | — |
| 11 | 28/04 | Filas: fila circular, deque e fila de prioridade · lançamento do projeto final | Simulação de atendimento; formação dos grupos |
| 12 | 05/05 | Tabelas hash: funções, colisões, encadeamento, endereçamento aberto; `dict` e `set` | `TabelaHash`; agenda com hash |
| 13 | 12/05 | Árvores: conceitos, árvore binária e percursos; Árvore Binária de Busca | Percursos; classe `BST` |
| 14 | 19/05 | AVL e heap; busca sequencial e binária | Degeneração da BST; `heapq`; busca binária |
| 15 | 26/05 | Ordenação simples e eficiente; comparação de desempenho | Gráficos com `matplotlib` |
| 16 | Reposição 2 · *a definir* | Revisão integradora das unidades 4 a 7 | Laboratório do projeto final; preparação para a A2 |
| 17 | 02/06 | 🎯 **Avaliação 2** (unidades 4 a 7) com apresentação do projeto final | Prova prática e apresentação dos grupos |
| 18 | 09/06 | **Trabalho prático** | Atividade prática no Colab |
| 19 | 16/06 | Devolutiva das notas e revisão geral | — |
| 20 | 23/06 | Encerramento do semestre | Orientação para os exames finais |

---

## Ementa

Estruturas abstratas de dados e encapsulamento. Arrays. Listas ligadas: listas simples, duplas e circulares. Pilhas, filas, alocação dinâmica, recursividade, listas encadeadas, tabelas de espalhamento e árvores. Pilhas e filas. Métodos de ordenação e busca.

---

## Conteúdo por unidade

<details>
<summary><b>Unidade 1 – Fundamentos</b> · 17/02 e 24/02</summary>

- O que é uma estrutura de dados; do dado ao Tipo Abstrato de Dados
- Como os dados ficam na memória: alocação contígua × encadeada
- Classificação: estruturas lineares, não lineares e associativas
- Revisão de Python: variáveis, tipos, operadores, condicionais, laços, funções e listas
- Variáveis como referências a objetos
- Classes e objetos: atributos, métodos, `__init__`, `__str__`
- Tipos Abstratos de Dados (TAD): interface × implementação
- Encapsulamento: `_`, `__`, métodos de acesso, `@property`
- Complexidade de algoritmos: notação Big-O
- Medição de tempo com `time` e `timeit`

</details>

<details>
<summary><b>Unidade 2 – Arrays e Recursividade</b> · 03/03 e 10/03</summary>

- Arrays estáticos × dinâmicos; `list`, módulo `array` e NumPy
- Custos de acesso, inserção, remoção e busca
- Matrizes (listas de listas)
- TAD `Vetor` com capacidade fixa
- Recursividade: caso base, caso recursivo, pilha de chamadas
- Fatorial, Fibonacci, potência, palíndromo
- Recursão × iteração e `RecursionError`

</details>

<details>
<summary><b>Unidade 3 – Listas Ligadas e Alocação Dinâmica</b> · 17/03 a 31/03</summary>

- Alocação estática × dinâmica; referências como ponteiros
- Classe `Node`
- Lista simplesmente encadeada: inserir, remover, buscar, percorrer
- Lista duplamente encadeada
- Lista circular simples e dupla
- Array × lista ligada

</details>

<details>
<summary><b>Unidade 4 – Pilhas e Filas</b> · 14/04 e 28/04</summary>

- Pilha (LIFO) com `list` e com nós encadeados
- Aplicações: parênteses balanceados, desfazer/refazer, notação pós-fixa
- Fila (FIFO) com nós encadeados
- Fila circular, `collections.deque` e fila de prioridade
- Simulação de atendimento

</details>

<details>
<summary><b>Unidade 5 – Tabelas de Espalhamento (Hash)</b> · 05/05</summary>

- Funções hash e colisões
- Encadeamento (chaining) e endereçamento aberto
- Fator de carga e rehashing
- Implementação de `TabelaHash`
- Funcionamento interno de `dict` e `set`

</details>

<details>
<summary><b>Unidade 6 – Árvores</b> · 12/05 e 19/05</summary>

- Terminologia: raiz, folha, altura, profundidade, grau
- Árvore binária e percursos (pré, em, pós-ordem e por nível)
- Árvore Binária de Busca: inserção, busca, mínimo/máximo, remoção
- Balanceamento: árvore AVL e rotações
- Heap binário e `heapq`

</details>

<details>
<summary><b>Unidade 7 – Ordenação e Busca</b> · 19/05 e 26/05</summary>

- Busca sequencial e busca binária
- Bubble, Selection e Insertion Sort
- Merge, Quick e Heap Sort
- Estabilidade e ordenação in-place
- Comparação experimental com `matplotlib`
- `sorted()`, `list.sort()` e Timsort

</details>

---

## Avaliação

### Avaliações formais

| Instrumento | Conteúdo | Data |
| --- | --- | --- |
| Listas de exercícios | Uma por unidade | Ao longo do semestre |
| Avaliação 1 | Prova prática, unidades 1 a 3 | 07/04/2027 |
| Avaliação 2 / Projeto final | Unidades 4 a 7, com projeto em grupo | 02/06/2027 |
| Trabalho prático | Atividade prática no Colab | 09/06/2027 |

### Avaliação contínua

Observada em todas as aulas:

| Critério | O que se espera |
| --- | --- |
| **Assiduidade** | Presença e pontualidade; mínimo de 75% de frequência para aprovação |
| **Participação** | Perguntar, responder, testar o código ao vivo e ajudar os colegas |
| **Entregas em dia** | Notebooks e listas entregues no prazo, executando do início ao fim |
| **Qualidade do código** | Nomes claros, organização e tratamento de casos-limite |
| **Domínio do código** | Saber explicar o que entregou, linha por linha, se solicitado |
| **Colaboração** | Contribuição real de cada integrante no projeto em grupo |

> Os pesos de cada instrumento seguem o plano de ensino.

---

## Uso de IA na disciplina

> **A IA é sua tutora, não quem resolve por você.**

O uso de IA generativa é permitido, desde que de maneira consciente, para **aprender o conteúdo** e não para copiar e colar respostas.

**Prompts recomendados**

- *"Não me dê o código. Me dê uma dica para eu começar."*
- *"Meu código dá este erro: [erro]. Explique a causa sem corrigir."*
- *"Explique linha por linha o que este código faz."*
- *"Faça 3 perguntas para verificar se entendi pilhas."*
- *"Crie um exercício parecido com este para eu treinar."*

**Regras**

1. **Tente primeiro sozinho.** Abra a IA só depois de 15 a 20 minutos de tentativa.
2. **Declare o uso.** Toda entrega tem uma célula **"Uso de IA"**, informando para que usou, qual pedido fez e o que aprendeu ou alterou. Declarar não tira nota; esconder tira.
3. **Domine o que entrega.** Você pode ser chamado a explicar qualquer linha do seu código.

❌ **Evite:** colar o enunciado e entregar a resposta sem entender.

---

## Projeto final

Projeto em grupo, lançado em **28/04** e apresentado na **Avaliação 2 (02/06)**. Deve usar **pelo menos duas estruturas** estudadas, com justificativa da escolha de cada uma. Sugestões:

- **Pronto-atendimento:** fila de prioridade para triagem + hash para cadastro de pacientes
- **Editor de texto:** pilhas para desfazer/refazer + lista ligada para as linhas
- **Catálogo de produtos:** BST × hash, com relatório comparativo de desempenho
- **Analisador de ordenação:** todos os algoritmos comparados com gráficos

---

## Regras de entrega

- Notebooks nomeados como `semanaXX_NomeSobrenome.ipynb`
- Entrega por link do Colab (permissão de visualização) ou arquivo `.ipynb`
- O código deve executar do início ao fim sem erros (**Ambiente de execução > Executar tudo**)
- Não usar estruturas prontas do Python quando o enunciado pedir implementação própria
- Incluir a célula **"Uso de IA"** em toda entrega

---

## Ferramentas

Todas gratuitas.

| Ferramenta | Para que serve |
| --- | --- |
| [Google Colab](https://colab.research.google.com) | Ambiente principal: notebooks no navegador, sem instalação |
| [VS Code](https://code.visualstudio.com) + extensões Python e Jupyter | Ambiente local no laboratório e projeto final |
| IDLE (vem com o Python) | Programas com `input()` no laboratório |
| [Python Tutor](https://pythontutor.com) | Visualizar referências, nós, recursão e árvores passo a passo |
| [VisuAlgo](https://visualgo.net) | Animações de ordenação, hash, árvores e heaps |

---

## Como usar este repositório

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

## Estrutura de pastas

```
ied-001-estruturas-de-dados/
├── README.md
├── requirements.txt
├── 00_apresentacao/
│   └── plano_de_ensino.md
├── 01_fundamentos/
│   ├── aula01_estruturas_de_dados.pptx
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

## Referências

- CORMEN, T. H. et al. *Algoritmos: teoria e prática*. Rio de Janeiro: Elsevier.
- GOODRICH, M. T.; TAMASSIA, R.; GOLDWASSER, M. H. *Data Structures and Algorithms in Python*. Wiley.
- MILLER, B.; RANUM, D. *Problem Solving with Algorithms and Data Structures using Python*. Disponível gratuitamente em [runestone.academy](https://runestone.academy).
- BHARGAVA, A. Y. *Entendendo Algoritmos*. São Paulo: Novatec.
- Documentação oficial do Python: [docs.python.org/pt-br](https://docs.python.org/pt-br/3/)

---

## Professor

**Prof. Me. Anderson Silva Vanin**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-anderson--vanin-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anderson-vanin)

---

<sub>Material didático de uso educacional. Sugestões e correções são bem-vindas via *issues* ou *pull requests*.</sub>
