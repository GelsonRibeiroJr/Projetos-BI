# 📊 Projetos de BI — Gelson Ribeiro Jr

Portfólio de projetos de **Business Intelligence e Análise de Dados**: tratamento de dados, modelagem e construção de dashboards, do dado bruto até a informação para tomada de decisão.

Sou Analista de Dados e atuo com Power BI, SQL Server e integrações com ERP no dia a dia. Aqui ficam os projetos de estudo que posso compartilhar publicamente.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat&logo=microsoftexcel&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat&logo=oracle&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

---

## 🗂️ Projetos

| Projeto | Contexto | Ferramentas | Status |
|---|---|---|---|
| [🌦️ Análise Climática no RS via sensores IoT](#analise-climatica) | Uniasselvi — Imersão Profissional: Banco de Dados e IoT (2025) | Power BI, Power Query | ✅ Concluído |
| [🏥 Banco de dados relacional — hospital de 600 leitos](https://github.com/GelsonRibeiroJr/Projetos-Banco-de-Dados/tree/main/hospital-maissaudevoce) | Uniasselvi — Experiência Profissional: Banco de Dados Relacional (2026) | PostgreSQL, SQL | ✅ Concluído |
| Projetos Python | Análise exploratória e automação | Python (pandas) | 🔜 Em breve |

---

<a id="analise-climatica"></a>

## 🌦️ Análise Climática no RS via sensores IoT (INMET)

![Dashboard Análise Climática no RS](imagens/dashboard.png)

### Contexto

Em 2024 o Rio Grande do Sul enfrentou as enchentes mais severas da sua história. As estações meteorológicas automáticas do **INMET** — que funcionam como sensores IoT, coletando temperatura, umidade, pressão, vento, chuva e radiação de hora em hora — foram peça-chave no monitoramento e nos alertas à Defesa Civil.

Um ano depois, este projeto usa esses dados para **comparar as condições climáticas do 1º semestre de 2024 e de 2025** em cidades gaúchas e mostrar como a sensorização contínua apoia decisões no agronegócio, na energia solar e na gestão de riscos.

### Dados

- **Fonte:** [INMET — Tabela de Estações Automáticas](https://tempo.inmet.gov.br/TabelaEstacoes/A001)
- **Período:** 1º semestre de 2024 e 1º semestre de 2025
- **Granularidade:** leituras horárias por estação (CSV)

### Tratamento no Power Query

- Combinação de todos os arquivos CSV das estações em **uma única tabela** (data, hora, estação e variáveis meteorológicas)
- Remoção de colunas irrelevantes para a análise
- Correção de tipos de data e número
- Criação de colunas de ano, mês, nome do mês e dia
- Filtro apenas das datas de interesse

### Dashboard

Filtros por **cidade (estação), dia, mês e ano**, com os visuais:

| Visual | O que responde |
|---|---|
| Colunas empilhadas — temperatura × umidade por mês | Padrões sazonais de calor e umidade relativa |
| Dispersão — temperatura máxima × velocidade do vento | Picos de calor coincidem com ventos mais fortes? |
| Treemap — temperatura média por mês | Quais foram os meses mais quentes |
| Pizza — radiação solar (kJ/m²) por mês | Meses mais ensolarados (planejamento fotovoltaico e agrícola) |
| Barras — chuva acumulada × ponto de orvalho | Não só *quanto* choveu, mas quão úmido estava o ar (irrigação e risco de geada) |
| Colunas — rajadas de vento por mês | Meses com ventos mais intensos |

### Decisões e aprendizados

- **Lacunas nos sensores:** algumas estações tiveram falhas de coleta em dias pontuais. Os registros não foram removidos nem interpolados, para evidenciar o impacto real da indisponibilidade de sensores na qualidade das análises.
- **Conhecimento de domínio:** foi preciso estudar conceitos de meteorologia (ponto de orvalho, radiação solar, geada) para interpretar corretamente os dados.
- **IoT na prática:** além dos benefícios, o projeto discute limitações como cobertura desigual de estações e dependência da disponibilidade dos sensores.

### Próximos passos

- [ ] Tratar leituras ausentes como nulas (em vez de zero) para não distorcer médias e somas
- [ ] Alertas automáticos para eventos extremos
- [ ] Ingestão dos dados em tempo real
- [ ] Modelo preditivo de geada

### Arquivos

| Arquivo | Descrição |
|---|---|
| [`Análise Climática no RS via sensores IoT - INMET.pbix`](An%C3%A1lise%20Clim%C3%A1tica%20no%20RS%20via%20sensores%20IoT%20-%20INMET.pbix) | Relatório Power BI |
| [`Resumo Expandido ... .pdf`](Resumo%20Expandido%20An%C3%A1lise%20Clim%C3%A1tica%20no%20RS%20via%20sensores%20IoT%20-%20Imers%C3%A3o%20Profissional%20Banco%20de%20Dados%20e%20IoT%20(TURMA%20FLD209639CET)%20(3).pdf) | Resumo expandido acadêmico (metodologia e reflexões) |
| [`Apresentação Analise Climatica.pdf`](Apresenta%C3%A7%C3%A3o%20Analise%20Climatica.pdf) | Roteiro de apresentação do dashboard |

**Como abrir:** baixe o `.pbix` e abra no [Power BI Desktop](https://www.microsoft.com/pt-br/power-platform/products/power-bi/desktop) (gratuito, Windows).

---

## 📫 Contato

[![GitHub](https://img.shields.io/badge/GitHub-GelsonRibeiroJr-181717?style=flat&logo=github)](https://github.com/GelsonRibeiroJr)

## 📄 Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).
