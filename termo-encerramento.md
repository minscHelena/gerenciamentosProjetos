# TERMO DE ENCERRAMENTO DO PROJETO

**Nome do Projeto:** Utilização de Visão Computacional para Estimativa da Massa Corporal de Suínos  
**Gerente do Projeto:** Helena Mingareli Schiavon  
**Data de início real:** [05/02/2026]  
**Data de término real:** [07/12/2026]

### 1. OBJETIVO DO PROJETO

O projeto teve como objetivo desenvolver e avaliar uma abordagem baseada em visão computacional e técnicas de aprendizado de máquina para estimar a massa corporal de suínos a partir de imagens digitais. A proposta consistiu em utilizar modelos de segmentação para identificar a região dorsal dos animais, extrair características geométricas das máscaras resultantes e aplicar algoritmos de regressão para estimar o peso corporal. 

A iniciativa buscou investigar uma alternativa acessível e não invasiva aos métodos tradicionais de pesagem, considerando especialmente o contexto da suinocultura e as necessidades de pequenos e médios produtores.

### 2. ENTREGAS REALIZADAS

Ao longo do desenvolvimento, foram produzidas as seguintes entregas:

| Entrega | Descrição | Localização |
|---|---|---|
| Fundamentação teórica | Levantamento bibliográfico sobre visão computacional, segmentação de imagens, aprendizado de máquina e estimativa de peso de suínos. | Artigo do TCC |
| Seleção e preparação dos dados | Seleção dos conjuntos de imagens utilizados no treinamento e na avaliação dos modelos. | Repositório do projeto |
| Modelo de segmentação | Treinamento e avaliação de um modelo YOLO11 para segmentação da região dorsal dos suínos. | Repositório do projeto |
| Processamento das máscaras | Aplicação de técnicas de processamento de imagens para tratamento das máscaras de segmentação. | Código-fonte |
| Extração de características | Implementação da extração de características geométricas e morfológicas a partir das máscaras. | Código-fonte |
| Modelos de regressão | Implementação e avaliação dos modelos Random Forest, XGBoost, AdaBoost, CatBoost e MLP. | Código-fonte e resultados experimentais |
| Avaliação dos resultados | Comparação dos modelos por meio de métricas de desempenho, incluindo R², MAE e RMSE. | Artigo do TCC |
| Artigo científico | Elaboração do artigo científico com apresentação da metodologia, experimentos e resultados obtidos. | Documento final do TCC |

### 3. ENTREGAS NÃO REALIZADAS OU ALTERADAS

Durante a execução, algumas decisões metodológicas e técnicas foram ajustadas em relação à concepção inicial do projeto.

- **Alteração da abordagem de implementação:** a estratégia inicialmente considerada foi adaptada para utilização do framework Ultralytics e da arquitetura YOLO para segmentação, permitindo trabalhar com modelos pré-treinados e realizar o ajuste fino com os dados disponíveis.
- **Adequação do ambiente computacional:** devido à ausência de uma GPU local, os treinamentos foram realizados utilizando o Google Colab, permitindo utilizar recursos computacionais em nuvem.
- **Ajustes no processamento das imagens:** foram realizados experimentos com operações morfológicas e diferentes estratégias de processamento das máscaras, buscando reduzir ruídos sem comprometer o formato da região dorsal.
- **Ampliação da extração de características:** a abordagem passou a considerar um conjunto mais amplo de características geométricas e morfológicas, permitindo avaliar diferentes informações extraídas das máscaras.

As alterações devem ser relacionadas ao documento `08-log-mudancas.md`, com suas respectivas justificativas e evidências.

**Entregas não realizadas:** [Informar eventuais entregas previstas no TAP que não foram concluídas ou que tiveram seu escopo reduzido. Caso todas tenham sido concluídas, registrar essa condição.]

### 4. CRITÉRIOS DE SUCESSO DO TAP

| Critério | Situação | Justificativa |
|---|---|---|
| Desenvolvimento de uma abordagem baseada em visão computacional | [Atendido/Parcialmente atendido/Não atendido] | Foi desenvolvido um fluxo de segmentação e processamento de imagens. |
| Extração de características das imagens | [Atendido/Parcialmente atendido/Não atendido] | Foram implementadas características geométricas e morfológicas a partir das máscaras. |
| Aplicação de algoritmos de aprendizado de máquina | [Atendido/Parcialmente atendido/Não atendido] | Foram avaliados cinco algoritmos de regressão. |
| Avaliação da precisão das estimativas | [Atendido/Parcialmente atendido/Não atendido] | Foram utilizadas métricas estatísticas para comparar os resultados. |
| Elaboração do artigo científico | [Atendido/Parcialmente atendido/Não atendido] | Foi produzido o artigo final do trabalho. |

### 5. INDICADORES FINAIS

Os indicadores abaixo devem ser preenchidos com base na linha de base e nos registros reais de execução do projeto.

| Indicador | Resultado |
|---|---|
| Percentual de escopo entregue | [XX%] |
| Desvio de prazo | [XX dias] |
| ONT (orçamento no término) | R$ [valor] |
| VP (valor planejado) | R$ [valor] |
| VA (valor agregado) | R$ [valor] |
| CR (custo real) | R$ [valor] |
| IDC (índice de desempenho de custos) | [valor] |
| IDP (índice de desempenho de prazos) | [valor] |

**Observação:** o percentual de escopo deverá considerar a quantidade de entregáveis concluídos em relação à linha de base. Os indicadores IDC e IDP deverão ser calculados conforme os dados de valor agregado do projeto.

### 6. PENDÊNCIAS E RECOMENDAÇÕES

Apesar dos resultados obtidos, algumas possibilidades de evolução permanecem para trabalhos futuros:

- Avaliar o comportamento da abordagem em imagens contendo múltiplos animais.
- Investigar a utilização de vídeos para automatizar a captura e o processamento das imagens.
- Ampliar a diversidade dos dados utilizados, considerando diferentes condições de iluminação, ângulos e ambientes de aquisição.
- Investigar a utilização de informações adicionais para aprimorar a precisão das estimativas.
- Avaliar a aplicação prática da abordagem em propriedades rurais, considerando as condições reais de utilização pelos produtores.
- Investigar alternativas para tornar a solução mais acessível e facilitar sua utilização por pequenos e médios produtores.

### 7. ACEITE DO PROJETO

Por meio deste termo, registra-se a conclusão das atividades previstas para o projeto, considerando as entregas realizadas, as alterações efetuadas e as pendências identificadas.

**Situação do aceite:**

(X) Aceito sem ressalvas

(  ) Aceito com ressalvas

(  ) Não aceito

**Ressalvas:** [Descrever, caso existam.]

