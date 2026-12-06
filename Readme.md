Versão aprimorada do Pipeline do SyStock

- usa a arquiteura data warehouse
- ETL (Extract, Load e Transform)
- Batch processing

Observaçôes:

- a fonte está disponível via API (dados semi-estruturados)
- Dados de estoque e vendas por diferentes lojas

Objetivos:

- Projeto profissional com uso de tecnologias atuais e melhores práticas de desenvolvimento
- Eficiência de processamento a medida que o volume de dados cresçe
- Práticas de segurânça, seja em repouso ou em fluxo
- Painel/dashborad analítico dos resultados
- Painel de monitoramento (DevOps)
- Uso de testes
- Documentação do inicio ao fim

Limitação de máquina:

- 8GB RAM DDR4 3200MHz
- 192GB Livres SSD Nvme
- AMD Ryzen 5 4600H
- Windows 11 OS

Sobre o Design de Arquitetura
Como o intuito é desenvolver um pipeline de dados leve e que opere bem com o hardware disponível, podemos
desenhar a arquitetura da seguinte forma:

- Duckdb --> Data warehouse
- MinIO --> Data Lake/Staging
- Dagster --> Orquestração
- dbt --> transformação, testes e versionamento
- dlt --> extração e carregamento
