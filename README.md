# Emissão de CO² 

Este projeto busca estimar as emissões de CO₂ de veículos no Canadá. A análise explora como as emissões evoluíram ao longo do tempo e avalia a capacidade do modelo de prever a emissão de cada tipo de veículo. 

## Objetivos 

* Realizar a regressão com pré-processamento dos dados.
* Apresentar uma estrutura de projeto de Ciência de Dados, com a utilização de notebooks, scripts, relatórios e repósitorio no GitHub.
* Apresentar boas práticas de programação Python, utilizando Pandas, Matplotlib, Seaborn, Plotly, Streamlit.
* Mostrar boas práticas de uso do SciKit-Learn, com a utilização de pipelines.

Este estudo demonstra a aplicação de técnicas de análise exploratória de dados (EDA) e interpretação de dados de negócio, simulando um cenário real.

O dataset utilizado neste projeto não é versionado no repositório. Ele pode ser obtido em: [Base de Dados](https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64).

Detalhes sobre as terminologias estão disponíveis: [Aqui](https://natural-resources.canada.ca/energy-efficiency/transportation-alternative-fuels/personal-vehicles/choosing-right-vehicle/buying-electric-vehicle/understanding-the-tables/21383) e resumidos a seguir.

## Estrutura do repositório

O repositório está estruturado da seguinte forma:

```
├── dados
├── modelos
├── notebooks
 ├── src
├── referencias
├── relatorios
```

* Na pasta `dados` estão os dados utilizados no projeto. 
* Na pasta `modelos` estão os modelos gerados durante o projeto.
* Na pasta `notebooks` estão os notebooks com o desenvolvimento do projeto.
* Na pasta `referencias` esta o dicionário com todas as informações da base de dados. 
  
     -  [Describe](notebooks/01-gm-bases.ipynb) - Descrição da base, verificando as informações das colunas, valores nulos e entre outros procedimentos. 
     -  [EDA](notebooks/02-gm-bases.ipynb) - Análise exploratória dos dados.
     -  [Modelos](notebooks/03-gm-modelos_parte_01.ipynb) - Modelo utilizando no estudo. 
     -  [Referências](referencias/01_dicionario_de_dados.md) - Dicionário de dados.

## Detalhes do dataset utilizado e resumo dos resultados

Os conjuntos de dados fornecem classificações de consumo de combustível específicas do modelo e emissões estimadas de dióxido de carbono para novos veículos leves para venda no varejo no Canadá.

| Nome da coluna         | Descrição                                                                                  | Tipo de dado |
|------------------------|--------------------------------------------------------------------------------------------|--------------|
| `Model year`           | Ano do modelo                                                                              | Numérico     |
| `Make`                 | Fabricante                                                                                 | Categórico   |
| `Model`                | Modelo (ver abaixo)                                                                        | Categórico   |
| `Vehicle class`        | Classe do veículo (ver abaixo)                                                             | Categórico   |
| `Engine size (L)`      | Tamanho do motor em litros                                                                 | Numérico     |
| `Cylinders`            | Número de cilindros                                                                        | Numérico     |
| `Transmission`         | Tipo de transmissão (ver abaixo)                                                           | Categórico   |
| `Fuel type`            | Tipo de combustível (ver abaixo)                                                           | Categórico   |
| `City (L/100km)`       | Consumo de combustível em L/100 km em perímetro urbano                                     | Numérico     |
| `Highway (L/100km)`    | Consumo de combustível em L/100 km em estradas                                             | Numérico     |
| `Combined (L/100km)`   | Consumo de combustível em L/100 km considerando 55% em perímetro urbano e 45 % em estradas | Numérico     |
| `Combined (mpg)`       | Consumo combinado em milhas por galão                                                      | Numérico     |
| `CO2 emissions (g/km)` | Emissão de CO2 em g/km de percurso combinado                                               | Numérico     |
| `CO2 rating`           | Escala de emissão de CO2                                                                   | Categórico   |
| `Smog rating`          | Escala de emissão de poluentes smog                                                        | Categórico   |

A análise histórica e as previsões de emissões de CO₂ estão disponíveis em uma visualização interativa desenvolvido com Streamlit.

[Acessar a visualização](https://previsao-co2-veiculos.streamlit.app/)

![Pairplot](relatorios/imagens/regressao.png)

![Boxplot](relatorios/imagens/grafico1.png)

## Como reproduzir o projeto

O projeto foi desenvolvido utilizando o Python 3.13.5 Para reproduzir o projeto, crie um ambiente virtual com o Conda, ou ferramenta similar, com o Python 3.13.5 e instale as bibliotecas abaixo:

| Biblioteca   | Versão |
| ------------ | ------ |
| Matplotlib   | 3.10.0  |
| NumPy        | 2.1.3 |
| Pandas       | 2.2.3  |
| Scikit-Learn | 1.6.1  |
| Seaborn      | 0.13.2 |

<p align="center">
  <a href="https://www.linkedin.com/in/gregory-moliner-a65baa13a" target="_blank">
    <img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white">
  </a>
</p>
