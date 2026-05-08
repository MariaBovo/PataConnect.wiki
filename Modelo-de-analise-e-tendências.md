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

---

## 4. Ciclo de Vida Operacional Diário

O modelo é projetado para rodar em segundo plano e fornecer inteligência acionável para a equipe do abrigo todas as manhãs.

### Passo 1: Processamento em Lote Noturno (2:00 AM)
O pipeline de dados ingere as mudanças do dia anterior:
*   **Novas Entradas:** Avaliação de risco baseada no perfil do animal recém-chegado.
*   **Movimentações:** Atualização de risco baseada na mudança de alas/canis.
*   **Interações:** Mapeamento de quais tratadores/voluntários manusearam quais animais (`pet_checkinout`).
*   **Diagnósticos:** Novos registros médicos inseridos pelos veterinários.

### Passo 2: Geração de Inteligência (7:00 AM)
Quando o gerente do abrigo ou o veterinário chefe faz o login no sistema, o modelo não exibe apenas dados brutos, mas sim **recomendações de ação**:

1.  **Lista de Triagem Prioritária:** Os 5% dos animais cujos escores de risco mais subiram durante a noite. *(Ação: Técnicos veterinários avaliam esses cães antes da ronda geral).*
2.  **Alertas de Quarentena Preventiva:** Identificação de rotas de contágio. *(Exemplo: "O Cão #402 compartilha um vetor de tratador com o Cão #108, diagnosticado com Parvovirose ontem. Risco Severo em 88%. Ação: Isolar o Cão #402 imediatamente").*
3.  **Avisos de Capacidade/Surtos:** Previsões em nível macro. *(Exemplo: "O Bloco B está com 110% de capacidade. O modelo prevê um aumento de 40% em doenças respiratórias neste bloco até sexta-feira").*

---

## 5. Próximos Passos para Desenvolvimento
Para implementar esta versão de forma eficaz, as seguintes definições de negócios precisam ser levantadas junto ao cliente:
1.  **Top 3 Doenças:** Quais são as três doenças mais comuns e custosas tratadas atualmente no abrigo?
2.  **Protocolo Atual de Isolamento:** Qual é a regra empírica que a equipe utiliza hoje para decidir quando um animal vai para a quarentena? (Isso servirá como baseline para treinar e avaliar o modelo).