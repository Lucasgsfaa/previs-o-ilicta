Elliptic — Bitcoin Financial Analysis with Deep Learning

Sobre o projeto

Este projeto investiga a aplicação de Deep Learning na classificação de transações de Bitcoin, utilizando o Elliptic Bitcoin Dataset.

A proposta é desenvolver redes neurais capazes de identificar padrões associados a transações classificadas como lícitas ou ilícitas, a partir de suas características numéricas.

O estudo tem como referência o artigo científico Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks for Financial Forensics (Weber et al., 2019), que investiga a aplicação de redes neurais em grafos para análise de transações financeiras.

Tecnologias e bibliotecas

Linguagem e ambiente

- Python — desenvolvimento e processamento dos dados.
- Google Colab — ambiente de execução dos notebooks.

Bibliotecas utilizadas

- PyTorch: construção, treinamento e avaliação da rede neural.
- NumPy: operações numéricas e manipulação de vetores.
- Pandas: leitura, organização e manipulação dos dados.
- Scikit-learn: divisão dos dados, padronização e métricas de avaliação.
- Matplotlib: geração de gráficos e visualização da matriz de confusão.
- OS: gerenciamento de diretórios e arquivos.

Módulos do PyTorch utilizados

- "torch.nn": construção das camadas da rede neural e funções de ativação.
- "torch.optim": otimização dos parâmetros com Adam.
- "DataLoader" e "TensorDataset": organização dos dados em lotes para treinamento.

Arquitetura da rede neural

A implementação atual utiliza uma MLP (Multilayer Perceptron), uma arquitetura de rede neural totalmente conectada.

Sua estrutura é composta por:

1. Camada de entrada com dimensão definida pelo número de características.
2. Camada oculta com 128 neurônios e ativação ReLU.
3. Dropout de 30% para auxiliar na prevenção de overfitting.
4. Segunda camada oculta com 64 neurônios e ativação ReLU.
5. Outro Dropout de 30%.
6. Camada de saída com um neurônio para classificação binária.

Configurações de treinamento:

- Otimizador: Adam.
- Taxa de aprendizado: 0.001.
- Função de perda: BCEWithLogitsLoss.
- Número de épocas: 20.
- Tamanho dos lotes: 256 amostras.
- Ponderação de classe: peso positivo de 9.0.

Etapas de execução

O projeto segue um fluxo de processamento dividido em etapas:

1. Importação das bibliotecas e preparação do ambiente.
2. Download dos arquivos CSV do Elliptic Dataset.
3. Leitura, exploração e integração das características com os rótulos.
4. Remoção das transações sem classificação conhecida.
5. Separação dos dados em treino (80%) e teste (20%), com estratificação.
6. Padronização das variáveis numéricas com StandardScaler.
7. Conversão dos dados em tensores PyTorch.
8. Construção e treinamento da rede neural.
9. Avaliação por meio de relatório de classificação e matriz de confusão.

Conjunto de dados

O Elliptic Bitcoin Dataset apresenta uma estrutura de transações financeiras representadas por características numéricas e relações entre transações.

- 203.769 transações.
- 234.355 relações entre transações.
- 49 períodos temporais.
- Classes identificadas como lícitas, ilícitas e desconhecidas.

Fonte: "Elliptic Bitcoin Dataset — Hugging Face" (https://huggingface.co/datasets/edisonlin2002/elliptic-bitcoin-dataset)

Próximas etapas

- Aprimorar a arquitetura de Deep Learning.
- Investigar arquiteturas GNN e GCN para aproveitar as relações entre transações.
- Explorar a estrutura temporal dos dados.
- Comparar métricas e avaliar a capacidade de generalização dos modelos.

Referência científica

Weber et al. (2019). Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks for Financial Forensics.

- "Artigo científico — arXiv" (https://arxiv.org/abs/1908.02591)
- "PDF do artigo" (https://jiechenjiechen.github.io/pub/aml_gcn.pdf)

---

Projeto acadêmico e experimental. As classificações produzidas pelo modelo não representam comprovação de atividade criminosa.