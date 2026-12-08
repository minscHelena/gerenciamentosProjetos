# REGISTRO DE LIÇÕES APRENDIDAS

**Nome do Projeto:** Utilização de Visão Computacional para Estimativa da Massa Corporal de Suínos  
**Gerente do Projeto:** Helena Mingareli Schiavon  
**Período:** 05/02/2026 a 07/12/2026

## 1. INTRODUÇÃO

O desenvolvimento do projeto proporcionou experiências relacionadas ao planejamento, à execução e ao controle de atividades de pesquisa e desenvolvimento. Durante sua realização, foram identificadas situações que exigiram adaptações metodológicas, decisões técnicas e reavaliações do planejamento inicial.

O registro destas lições tem como objetivo documentar os principais aprendizados obtidos durante o projeto, identificando os acontecimentos, seus impactos e as medidas que podem ser adotadas em projetos futuros para evitar dificuldades semelhantes ou aprimorar os resultados.

## 2. LIÇÕES APRENDIDAS

| Nº | Área | O que aconteceu | Impacto no projeto | O que fazer no próximo projeto |
|---|---|---|---|---|
| 1 | Escopo | Inicialmente, a abordagem metodológica ainda não estava completamente definida, principalmente em relação às ferramentas e aos modelos que seriam utilizados para realizar a segmentação das imagens. | Foi necessário dedicar parte do desenvolvimento à investigação e à comparação de alternativas, exigindo ajustes na organização das atividades inicialmente previstas. | Realizar uma etapa de investigação técnica e uma prova de conceito antes de estabelecer definitivamente o escopo e as tecnologias do projeto. |
| 2 | Tempo | Algumas atividades apresentaram maior complexidade do que a inicialmente prevista, especialmente o processamento das máscaras, a extração de características e a experimentação com diferentes algoritmos de regressão. | Houve necessidade de redistribuir o tempo disponível entre as atividades, conciliando a implementação, os experimentos e a elaboração do artigo científico. | Estimar as atividades considerando não apenas sua implementação, mas também os períodos de testes, correções, validação e documentação. |
| 3 | Riscos | A ausência de uma GPU local representava uma limitação para o treinamento dos modelos de segmentação. | Foi necessário adaptar o ambiente de desenvolvimento, utilizando o Google Colab para executar os treinamentos e experimentos. | Identificar antecipadamente as necessidades de infraestrutura e verificar a disponibilidade dos recursos computacionais antes de iniciar os experimentos. |
| 4 | Qualidade | Durante o processamento das máscaras, verificou-se que diferentes operações morfológicas poderiam modificar significativamente o formato das regiões segmentadas. | Foi necessário realizar testes e comparações para identificar configurações que reduzissem ruídos sem remover partes relevantes da região dorsal dos animais. | Definir critérios de qualidade para o processamento das imagens e validar visualmente os resultados de cada transformação antes de aplicá-la ao conjunto completo de dados. |
| 5 | Escopo / Qualidade | A utilização de diferentes conjuntos de dados apresentou limitações relacionadas às informações disponíveis, como ausência de metadados sobre condições de aquisição das imagens. | Essas limitações precisaram ser consideradas na definição dos experimentos e na interpretação dos resultados, restringindo algumas possibilidades de comparação. | Avaliar previamente a documentação, a qualidade e a disponibilidade de informações dos conjuntos de dados antes de selecioná-los para o projeto. |
| 6 | Mudanças | A abordagem inicialmente considerada foi adaptada ao longo do desenvolvimento, principalmente em relação às ferramentas de segmentação e à estratégia de implementação dos modelos. | As alterações permitiram adequar o desenvolvimento às ferramentas disponíveis e às necessidades identificadas durante os experimentos, mas exigiram revisões no planejamento. | Registrar formalmente as mudanças, suas justificativas e seus impactos sobre escopo, prazo, custo e riscos, mantendo a rastreabilidade das decisões. |
| 7 | Qualidade | A comparação de diferentes algoritmos de regressão demonstrou a importância de avaliar os modelos por mais de uma métrica, em vez de considerar apenas um indicador de desempenho. | A avaliação conjunta de R², MAE e RMSE possibilitou uma análise mais abrangente dos resultados e uma comparação mais consistente entre os algoritmos. | Definir previamente os critérios de avaliação e utilizar métricas complementares para fundamentar as decisões técnicas do projeto. |
| 8 | Comunicação | O desenvolvimento de um trabalho acadêmico com diferentes etapas técnicas exigiu acompanhamento frequente das decisões metodológicas e dos resultados obtidos. | O registro das decisões e a discussão dos resultados contribuíram para identificar necessidades de ajustes e manter a coerência entre os objetivos, a metodologia e as entregas. | Manter registros periódicos das orientações, decisões e dificuldades encontradas, facilitando o acompanhamento do projeto e evitando retrabalho. |

## 3. PRINCIPAIS APRENDIZADOS


Um dos principais aprendizados foi a importância de investigar previamente as tecnologias e os recursos necessários para a execução das atividades. A escolha de ferramentas de segmentação, a disponibilidade de infraestrutura computacional e as características dos conjuntos de dados influenciaram diretamente as decisões metodológicas e o andamento do trabalho.

Também foi possível compreender a importância da validação contínua dos resultados. No processamento das imagens, por exemplo, alterações aparentemente simples nas operações morfológicas poderiam comprometer as máscaras utilizadas na extração das características. Dessa forma, a realização de testes intermediários mostrou-se essencial para preservar a qualidade dos dados.

## 4. CONSIDERAÇÕES FINAIS

As lições aprendidas durante o desenvolvimento deste projeto contribuíram tanto para a evolução da pesquisa quanto para o amadurecimento das práticas de gerenciamento de projetos. A experiência demonstrou que imprevistos, limitações técnicas e mudanças de abordagem fazem parte do desenvolvimento de projetos, sendo importante identificá-los, avaliar seus impactos e tomar decisões fundamentadas.

Para projetos futuros, pretende-se aplicar esses aprendizados desde as etapas iniciais, especialmente por meio de estimativas mais realistas, investigação prévia das tecnologias, identificação antecipada de riscos e acompanhamento contínuo das entregas.

Dessa forma, o encerramento deste projeto não representa apenas a conclusão de suas atividades, mas também a consolidação de conhecimentos que poderão ser aplicados em novas experiências acadêmicas e profissionais.