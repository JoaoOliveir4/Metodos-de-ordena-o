# Métodos de Ordenação em Python

Notebook de estudo com a implementação de algoritmos de ordenação clássicos, desenvolvido no Google Colab durante o curso de Ciência de Dados na Fatec Santana de Parnaíba.

## Algoritmos implementados

| Algoritmo | Ideia central |
|---|---|
| Bubble Sort | Compara e troca elementos adjacentes repetidamente |
| Selection Sort | Seleciona o menor elemento e o coloca na posição correta (in-place) |
| Insertion Sort | Insere cada elemento na posição certa da parte já ordenada |
| Merge Sort | Divide para conquistar: divide, ordena e intercala |
| Heap Sort | Usa uma heap binária para extrair os elementos em ordem |
| Quick Sort | Particiona em torno de um pivô e ordena recursivamente |
| Bogo Sort | Embaralha até ordenar — apenas didático, para comparação |

Cada seção traz uma explicação do método, o código em Python (com NumPy) e a medição de tempo de execução.

## Como executar

Abra o notebook `metodo-ordenacao.ipynb` no [Google Colab](https://colab.research.google.com/) ou localmente com Jupyter:

```bash
pip install numpy jupyter
jupyter notebook metodo-ordenacao.ipynb
```

## Autor

João Pedro Fonseca — estudante de Ciência de Dados (Fatec Santana de Parnaíba) e estagiário na Natura.
