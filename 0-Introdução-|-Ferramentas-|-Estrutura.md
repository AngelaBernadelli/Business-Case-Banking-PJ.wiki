#  Business Case – Banking PJ | Documentação Técnica (SQL Pipeline)

## Introdução

Este repositório documenta a construção da **pipeline de dados SQL** para o **Business Case – Banking PJ**.
Todas as etapas foram desenvolvidas no **MySQL Workbench**, seguindo as orientações do desafio técnico.

> **Trecho original do case:**
> “Esperamos que você faça todos os cálculos e manipulações usando uma ferramenta de dados baseada em SQL.”

O projeto foi estruturado com base em um **modelo de arquitetura em camadas** — **Bronze → Silver → Gold** — com o objetivo de garantir **qualidade, rastreabilidade e governança dos dados**, além de permitir reprocessamentos e auditorias futuras.

---

## Ferramentas Utilizadas

| Ferramenta          | Finalidade                                                                        |
| ------------------- | --------------------------------------------------------------------------------- |
| **MySQL Workbench** | Criação e manipulação das tabelas SQL, execução das queries e modelagem do banco. |
| **Linguagem SQL**   | Implementação da pipeline (DDL, DML, CTEs e funções de janela).                   |
| **Excel**           | Validação e comparação dos resultados obtidos em cada fase.                       |
| **GitHub**          | Versionamento e documentação do projeto.                                          |

---

## Arquitetura da Pipeline

| Camada     | Função Principal          | Características                                                  |
| ---------- | ------------------------- | ---------------------------------------------------------------- |
| **Bronze** | Armazenar os dados brutos | Dados originais do `.csv`, sem transformação.                    |
| **Silver** | Normalização e tipagem    | Aplicação de limpeza, formatação e criação de colunas derivadas. |
| **Gold**   | Agregações e métricas     | Cálculo de indicadores analíticos e visão consolidada.           |

---
