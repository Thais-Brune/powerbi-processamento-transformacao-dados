# powerbi-processamento-transformacao-dados

Este projeto foi desenvolvido com foco no processamento, tratamento e transformação de dados utilizando Power BI.

O objetivo principal é aplicar técnicas de ETL (Extract, Transform and Load) dentro do Power Query, realizando limpeza, modelagem e organização dos dados para posterior criação de relatórios e dashboards analíticos.

Durante o desenvolvimento foram aplicados conceitos fundamentais de transformação de dados, modelagem relacional e construção de relatórios no Power BI.

Objetivos do Projeto
Objetivo Geral

Realizar o processamento e transformação de dados utilizando Power BI e Power Query.

Objetivos Específicos
Importar dados para o Power BI;
Realizar tratamento e limpeza dos dados;
Aplicar transformações utilizando Power Query;
Criar relacionamentos entre tabelas;
Desenvolver modelo de dados;
Criar visuais analíticos;
Aplicar boas práticas em Business Intelligence.
Tecnologias Utilizadas
Power BI Desktop
Power Query
DAX
SQL
GitHub

Etapas Desenvolvidas
1. Importação dos Dados

Os dados foram importados para o Power BI através de arquivos CSV e/ou banco de dados.

Fontes utilizadas
Clientes;
Produtos;
Vendas;
Categorias.

2. Tratamento dos Dados no Power Query

Foram realizadas diversas transformações para melhorar a qualidade dos dados.

Transformações aplicadas
Remoção de colunas desnecessárias;
Alteração de tipos de dados;
Remoção de valores nulos;
Padronização de textos;
Divisão de colunas;
Mesclagem de tabelas;
Criação de colunas condicionais.

3. Limpeza dos Dados

Foram aplicadas técnicas de limpeza para garantir integridade das informações.

Ajustes realizados
Remoção de duplicidades;
Tratamento de erros;
Padronização de datas;
Correção de inconsistências.

4. Modelagem dos Dados

Após o tratamento, foi criado o modelo relacional entre as tabelas.

Relacionamentos criados
Tabela Origem	Tabela Destino	Relacionamento
Vendas	Produtos	Muitos para Um
Vendas	Clientes	Muitos para Um
Produtos	Categorias	Muitos para Um

5. Criação de Medidas DAX

Foram desenvolvidas medidas para análise dos dados.

Total de Vendas
Total Sales = SUM(Vendas[ValorVenda])
Total de Produtos Vendidos
Total Produtos = SUM(Vendas[Quantidade])
Ticket Médio
Ticket Medio = 
DIVIDE(
    SUM(Vendas[ValorVenda]),
    COUNT(Vendas[IDVenda]),
    0
)

6. Desenvolvimento dos Visuais

Foram criados gráficos e indicadores para análise das informações.

Visuais utilizados
Gráfico de barras;
Gráfico de linhas;
Cartões KPI;
Tabelas;
Segmentadores;
Dashboard interativo.

7. Dashboard Final

O dashboard foi desenvolvido para apresentar:

Volume de vendas;
Faturamento;
Produtos mais vendidos;
Clientes com maior volume de compras;
Evolução temporal das vendas.
Recursos Aplicados
Segmentadores

Permitem filtrar os dados dinamicamente.

Segmentadores utilizados
Ano;
Categoria;
Produto;
Cliente.
Tooltips

Foram utilizados tooltips personalizados para melhorar a experiência do usuário.

Navegação

O relatório foi organizado para facilitar navegação e leitura dos dados.

Boas Práticas Aplicadas
Organização do modelo de dados;
Padronização de nomenclaturas;
Uso correto de relacionamentos;
Separação entre medidas e colunas;
Layout limpo e intuitivo;
Uso adequado de cores e indicadores.
Aprendizados Obtidos

Durante o desenvolvimento deste projeto foi possível aprender:

Processamento de dados no Power Query;
Transformação e limpeza de dados;
Criação de modelos relacionais;
Desenvolvimento de medidas DAX;
Construção de dashboards interativos;
Aplicação de conceitos de Business Intelligence.
Capturas de Tela


Conclusão

O projeto permitiu aplicar conceitos fundamentais de ETL e Business Intelligence utilizando Power BI.

Através do Power Query e da modelagem relacional foi possível transformar dados brutos em informações organizadas e úteis para análise, além de desenvolver dashboards interativos e dinâmicos.
