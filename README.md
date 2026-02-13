# 🚀 Projeto WebCom -- Estratégia e Automação de Testes (QA)

Bem-vindo ao repositório do **Projeto WebCom**, uma aplicação de
comércio eletrônico utilizada para demonstrar um **ciclo completo de
Garantia de Qualidade (QA)**.

Este projeto evidencia minha atuação em **testes manuais, automação (E2E
e API) e testes de performance**, cobrindo desde o planejamento até a
execução e análise de resultados.

------------------------------------------------------------------------

## 👨‍💻 Sobre o Autor

**Igor Pinheiro de Brito**\
Analista e Desenvolvedor de Sistemas com foco em **Quality Assurance
(QA)**, especialista em identificar falhas críticas, validar requisitos
e otimizar a experiência do usuário por meio de testes bem estruturados
e automatizados.

------------------------------------------------------------------------

## 🎯 Escopo do Projeto

O objetivo principal foi garantir a qualidade das funcionalidades
críticas do e-commerce em um **ciclo de testes de 1 semana**,
contemplando:

-   **Registro de Usuário**
    -   Criação de conta
    -   Validações de campos obrigatórios
    -   Regras de segurança de senha
-   **Pesquisa de Produtos**
    -   Validação da barra de busca
    -   Exibição correta dos resultados
-   **Carrinho de Compras**
    -   Adição e remoção de itens
    -   Persistência dos produtos no carrinho
-   **Checkout**
    -   Fluxo completo de finalização de compra
    -   Simulação de pagamento

------------------------------------------------------------------------

## 🛠️ Tecnologias e Ferramentas

-   **Cypress**\
    Automação de testes End-to-End (E2E) e testes de API

-   **JMeter**\
    Execução de testes de performance com carga de **1000 requisições**

-   **GitHub Actions**\
    Integração Contínua (CI/CD) para execução automática da pipeline de
    testes

-   **JavaScript**\
    Linguagem base para os scripts de automação

------------------------------------------------------------------------

## 🧪 Estratégia de Testes

Foi adotada uma **abordagem híbrida**, combinando testes manuais e
automatizados:

### 🔹 Testes Manuais

-   **16 Casos de Teste**
-   Foco em:
    -   Cenários de borda
    -   Validações visuais
    -   Análise exploratória

### 🔹 Testes Automatizados

-   **8 Testes E2E**
-   **2 Testes de API**
-   Garantia de regressão para fluxos críticos

### 🔹 Testes de Performance

-   Validação da estabilidade e resiliência do servidor sob carga

------------------------------------------------------------------------

## 📊 Resumo de Execução

-   **Total de Casos Manuais:** 16\
-   **Status Final:**
    -   ✅ 14 Aprovados\
    -   ❌ 2 Reprovados\
    -   **Taxa de Sucesso:** 87,5%
-   **Bugs Críticos Identificados:** 3
    -   Incluindo **falha de segurança relacionada à senha fraca**

------------------------------------------------------------------------

## 🚀 Como Executar os Testes Automatizados

### Pré-requisitos

-   Node.js (v14 ou superior)
-   npm ou yarn

### Instalação

No terminal, na pasta do projeto:

``` powershell
npm install
```

ou

``` powershell
yarn install
```

### Executando os Testes (Cypress)

**Interface interativa:**

``` powershell
npx cypress open
```

**Modo headless (terminal):**

``` powershell
npx cypress run
```

------------------------------------------------------------------------

## 📈 Teste de Performance (Diferencial)

Utilizando o **JMeter**, foi realizado um teste de carga com **1000
amostras** para avaliar a estabilidade do sistema.

-   **Vazão:** 16,9 requisições por segundo\
-   **Taxa de Erro:** 0,00% (Excelente estabilidade)

**Parecer:**\
Aprovado com ressalva, devido à alta variação no desvio padrão,
indicando respostas ocasionalmente lentas.

------------------------------------------------------------------------

## 📑 Documentação Completa

O **Plano de Teste completo** está disponível na pasta [docs/](./docs/Documentação.docx) deste repositório.

Este documento detalha o ciclo de vida do projeto:
* **Estratégia e Escopo**: Planejamento detalhado iniciado em 09/02/2026.
* **Matriz de Ambiente e Riscos**: Ferramentas utilizadas e mapeamento de possíveis gargalos.
* **Casos de Teste**: Detalhamento técnico dos 16 TCs manuais elaborados.
* **Relatório de Execução**: Status das validações e detalhes dos 3 bugs críticos encontrados.
* **Parecer de Performance**: Análise técnica com JMeter (vazão de 16.9/sec e 0.00% de erro).
* **Parecer Final**: Decisão fundamentada pela **Reprovação da Release** devido a vulnerabilidades de segurança (BUG-A-01).

------------------------------------------------------------------------

## 📬 Contato

Para dúvidas, sugestões ou feedbacks, fique à vontade para abrir uma
**issue** ou entrar em contato pelo GitHub.