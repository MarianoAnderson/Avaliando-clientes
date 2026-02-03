# Avaliação de Clientes - Modelo de Crédito

## Descrição do Projeto

Este projeto tem como objetivo desenvolver um modelo de inteligência artificial para avaliar o score de crédito de clientes. Utilizando dados históricos de clientes, o modelo classifica os clientes em três categorias: **Good** (bom), **Standard** (ok) e **Poor** (ruim). Isso ajuda instituições financeiras a tomar decisões informadas sobre concessão de crédito, reduzindo riscos e otimizando processos de avaliação.

O projeto é implementado em Python utilizando bibliotecas de machine learning como scikit-learn e pandas, e é executado em um ambiente Jupyter Notebook para facilitar a análise e visualização dos dados.

## Funcionalidades

- **Análise de Dados**: Importação e exploração de dados de clientes a partir de arquivos CSV.
- **Pré-processamento**: Transformação de dados categóricos em numéricos usando Label Encoding.
- **Treinamento de Modelos**: Implementação de dois algoritmos de machine learning:
  - Random Forest (Árvore de Decisão)
  - K-Nearest Neighbors (KNN)
- **Avaliação**: Comparação da acurácia dos modelos com dados de teste.
- **Previsão**: Aplicação do modelo treinado para prever o score de novos clientes.

## Estrutura do Projeto

```
Avaliando clientes/
├── clientes.csv              # Base de dados histórica de clientes
├── novos_clientes.csv        # Novos clientes para previsão
├── projeto.ipynb             # Notebook principal com o código do projeto
├── .venv/                    # Ambiente virtual Python
└── README.md                 # Este arquivo
```

## Pré-requisitos

Antes de executar o projeto, certifique-se de ter instalado:

- Python 3.8 ou superior
- Jupyter Notebook ou JupyterLab
- Ambiente virtual (recomendado)

## Instalação

1. **Clone ou baixe o repositório**:
   - Copie os arquivos para uma pasta local.

2. **Configure o ambiente virtual**:
   - Navegue até a pasta do projeto.
   - Crie um ambiente virtual: `python -m venv .venv`
   - Ative o ambiente: `.venv\Scripts\activate` (Windows) ou `source .venv/bin/activate` (Linux/Mac)

3. **Instale as dependências**:
   - Execute: `pip install pandas scikit-learn jupyter`

4. **Abra o notebook**:
   - Execute: `jupyter notebook projeto.ipynb`
   - Ou use VS Code com a extensão Jupyter.

## Como Usar

1. **Execute o notebook passo a passo**:
   - Abra `projeto.ipynb` no Jupyter.
   - Execute as células na ordem para:
     - Importar e visualizar os dados.
     - Pré-processar os dados (encoding).
     - Dividir em treino e teste.
     - Treinar os modelos.
     - Avaliar as performances.
     - Fazer previsões para novos clientes.

2. **Visualize os resultados**:
   - As saídas incluem tabelas de dados, informações sobre as colunas e previsões finais.

## Descrição dos Dados

### Base de Treino (`clientes.csv`)
Contém dados históricos de clientes com as seguintes colunas principais:
- `id_cliente`: Identificador único do cliente.
- `mes`: Mês de referência.
- `idade`: Idade do cliente.
- `profissao`: Profissão (ex: cientista, professor, empresário).
- `salario_anual`: Salário anual.
- `num_contas`: Número de contas bancárias.
- `num_cartoes`: Número de cartões de crédito.
- `juros_emprestimo`: Taxa de juros dos empréstimos.
- `num_emprestimos`: Número de empréstimos.
- `dias_atraso`: Dias de atraso em pagamentos.
- `num_pagamentos_atrasados`: Número de pagamentos atrasados.
- `num_verificacoes_credito`: Número de verificações de crédito.
- `mix_credito`: Mistura de tipos de crédito (Bom, Normal, Ruim).
- `divida_total`: Dívida total.
- `taxa_uso_credito`: Taxa de uso do crédito.
- `idade_historico_credito`: Idade do histórico de crédito.
- `investimento_mensal`: Investimento mensal.
- `comportamento_pagamento`: Comportamento de pagamento (ex: alto_gasto_pagamento_baixos).
- `saldo_final_mes`: Saldo final do mês.
- `score_credito`: Score alvo (Good, Standard, Poor).
- Colunas de empréstimos específicos (carro, casa, pessoal, crédito, estudantil).

### Novos Clientes (`novos_clientes.csv`)
Similar à base de treino, mas sem `id_cliente` e `score_credito`, pois são dados para previsão.

## Modelo de Machine Learning

### Algoritmos Utilizados
- **Random Forest Classifier**: Modelo baseado em árvores de decisão, robusto e eficaz para classificação.
- **K-Nearest Neighbors (KNN)**: Modelo baseado em proximidade, usado para comparação.

### Processo
1. **Pré-processamento**: Conversão de variáveis categóricas (`profissao`, `mix_credito`, `comportamento_pagamento`) em numéricas.
2. **Divisão dos Dados**: 70% para treino, 30% para teste.
3. **Treinamento**: Ajuste dos modelos aos dados de treino.
4. **Avaliação**: Cálculo da acurácia nos dados de teste.
5. **Previsão**: Aplicação aos novos dados.

### Métricas
- Acurácia: Porcentagem de previsões corretas.

## Resultados Esperados

Após a execução, o notebook exibirá:
- Acurácia dos modelos (ex: Random Forest ~85%, KNN ~75%).
- Previsões para os novos clientes (Good, Standard ou Poor).

## Contribuição

Para contribuir:
1. Faça um fork do projeto.
2. Crie uma branch para suas modificações.
3. Envie um pull request.

