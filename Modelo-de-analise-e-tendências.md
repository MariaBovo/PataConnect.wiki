# Documento de Arquitetura: Modelo de Gestão de Saúde em Abrigos (Revisão v1.0)

## 1. Visão Geral e Mudança de Escopo
A versão inicial do modelo focava exclusivamente na previsão de zoonoses com desfecho terminal (eutanásia). Após alinhamento com o canil municipal, o escopo foi expandido para englobar **doenças gerais**.

Essa mudança transforma o sistema de um simples "alerta de risco terminal" para um **Motor Abrangente de Gestão de Saúde e Alocação de Recursos**. O objetivo principal agora é a intervenção precoce, minimizando a superlotação na ala médica e prevenindo surtos de doenças tratáveis.

 Conteúdo ainda sujeito a mudanças de acordo com as necessidades do cliente.

---

## 2. Abordagem de Machine Learning
Devido à transição para doenças recorrentes e tratáveis, o modelo estatístico passa de uma Análise de Sobrevivência estrita para uma abordagem híbrida:

*   **Modelo Principal:** Classificador de Gradient Boosting (`XGBoost` ou `LightGBM`) para lidar com variáveis categóricas complexas (raça, tipo) e relações não-lineares (ex: tempo no abrigo + superlotação).
*   **Modelo de Transmissão (Secundário):** Cadeias de Markov (Markov Chains) ou Redes de Grafos para mapear a probabilidade de transmissão vetorial através do fluxo de tratadores e proximidade de canis.

---

## 3. Sistema de Pontuação de Risco Duplo
Em vez de uma única probabilidade, o modelo calculará diariamente dois escores distintos para cada animal no abrigo:

### A. Probabilidade de Doença Geral (0% - 100%)
*   **O que prevê:** Risco do animal desenvolver doenças comuns relacionadas ao estresse e ambiente (ex: infecções respiratórias leves, problemas dermatológicos).
*   **Principais Vetores (Features):**
    *   `dias_no_abrigo`: O risco aumenta progressivamente com o tempo.
    *   `taxa_de_ocupacao`: Estresse ambiental causado pela superlotação.
    *   `vulnerabilidade_de_entrada`: Idade (filhotes/idosos) e condição de chegada.

### B. Probabilidade de Doença Severa / Zoonótica (0% - 100%)
*   **O que prevê:** Risco de contrair doenças altamente contagiosas ou zoonoses graves (ex: Parvovirose, Cinomose).
*   **Principais Vetores (Features):**
    *   `exposicao_por_tratador`: O animal foi manuseado por um funcionário que recentemente interagiu com um animal doente?
    *   `proximidade_de_canil`: O animal está no mesmo bloco que um caso confirmado?