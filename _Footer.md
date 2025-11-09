## Navegação do Projeto

| Etapa                                    | Descrição                                                                                                         |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Etapa 0 – Introdução**                 | Apresentação do projeto, ferramentas utilizadas e estrutura da pipeline (Bronze → Silver → Gold).                 |
| **Etapa 1 – Bronze**                     | Criação da camada **Bronze** – ingestão dos dados brutos do arquivo CSV.                                          |
| **Etapa 2 – Gold (Agregações)**          | Construção da camada **Gold**, derivada da Silver, com agregações, totalizações de TPV e flag de clientes ativos. |
| **Etapa 3 – Clientes Ativos**            | Contagem de **clientes ativos em Banking** por mês, utilizando a tabela Gold.                                     |
| **Etapa 4 – Ciclo de Vida dos Clientes** | Análise do **ciclo de vida mensal**: novos, ativados, recorrentes e reativados, com pivot final por mês.          |

---

### Acesse as páginas

* [Etapa 0 – Introdução | Ferramentas | Estrutura](https://github.com/AngelaBernadelli/Business-Case---PicPay/wiki/0-Introdu%C3%A7%C3%A3o-%7C-Ferramentas-%7C-Estrutura)
* [Etapa 1 – Business Case – PicPay](https://github.com/AngelaBernadelli/Business-Case---PicPay/wiki/Etapa-1-%7C-Business-Case-%E2%80%93-PicPay)
* [Etapa 2 – Business Case – PicPay](https://github.com/AngelaBernadelli/Business-Case---PicPay/wiki/Etapa-2-%7C-Business-Case-%E2%80%93-PicPay)
* [Etapa 3 – Business Case – PicPay](https://github.com/AngelaBernadelli/Business-Case---PicPay/wiki/Etapa-3-%7C-Business-Case-%E2%80%93-PicPay)
* [Etapa 4 – Business Case – PicPay](https://github.com/AngelaBernadelli/Business-Case---PicPay/wiki/Etapa-4-%7C-Business-Case-%E2%80%90-PicPay)

---

### Estrutura da Wiki

Cada página do projeto documenta de forma padronizada:

* O **enunciado original** da tarefa;
* A **explicação técnica** da abordagem adotada;
* O **código SQL completo**, com comentários e lógica de negócio;
* A **interpretação dos resultados**;
* E, quando aplicável, as **boas práticas de arquitetura de dados** empregadas.