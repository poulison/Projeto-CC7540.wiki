# Relatório Parcial Sprint 2
## Identificação da Equipe
- Nome da equipe: Grupo E
- Integrantes: Eric Song, Paulo Andre, Rafael Becsei, Victor Merker, Victor Lario
- Projeto: Sistema pessoal de gerenciamento financeiro.
- Data: 25/04/2026

## Status Geral da Sprint
( ) Em dia

(X) Com atraso leve

( ) Em Risco

( ) Atrasado

### Resumo:
A Sprint 2 apresenta um progresso consistente com todo o escopo de 22 pontos já
iniciado, embora registre um atraso leve devido à ausência de entregas finalizadas até o
momento. Atualmente, o fluxo concentra-se na coluna de Testing, evidenciando um
gargalo temporário que, somado à complexidade da tarefa de maior peso ainda em
desenvolvimento, exige foco total na finalização de pendências. Apesar do desvio no
Burndown, o prazo de 09/05 permanece viável, desde que a equipe priorize a vazão dos
testes e a estabilização do incremento nos próximos dias para retomar o ritmo ideal de
entrega.

## Progresso das Histórias de Usuário

|     HU                 |Descrição             |     Status         |Observação          |
|------------------------|----------------------| -----------------|----------------------|
|US06                    |Classificar gastos    | Testando        | Em validação dos filtros de categoria para garantir a precisão dos registros.|                                                                                                                                          
|US07                    |Visualizar gráfico de gastos| Testando  | Ajustes  na renderização visual eresponsividade dos gráficos de consumo mensal.|
|US09                    |Editar perfil do cliente| Em progresso  | Desenvolvimento da lógica de persistência de dados e integração com o banco dedados.|
|US010                   |Visualizar métricas| Em progresso       | Cálculos de somatório e médias financeiras para exibição em tempo real.|
|US011                   |Visualizar histórico de meses passados| Testando| Realização de testes deperformance na busca deregistros de longos períodos.|

## Indicadores Parciais

|     Indicador   |Valor Atual         |     Observação |
|------------------------|----------------------| -----------------|
|WIP |5    | Sendo 3 das 5 já na sessão de testes, prestes a serem finalizados|                                                                                                                                            
|Throughput|0| Nenhuma tarefa foi movida para "Done" ainda. O foco atual deve ser em finalizar o que está em "Testing".  |
|Burndown|22 pontos|O gráfico ainda não começou a descer, pois não houve entregas finalizada | 

## Impedimentos Encontrados

|     Impedimento    |Impacto       |    Ação Tomada |
|------------------------|----------------------| -----------------|
|Cache do Docker corrompido travando o build.|Interrupção no ciclode integração contínua (CI).| Limpeza manual do cache e das camadas do Dockerfile.|                                                                                                                                            
|Dificuldade nas consultas do histórico financeiro.|Lentidão nageração de relatórios para o usuário.|Refatoração das queries de bancode dados |

##  Riscos Atualizados


|     Risco                  |Probabilidade     |    Impacto         | Situação       |
|------------------------|----------------------| -----------------|----------------------|
|Falha nos botões e na comunicação entre telas. |Alta (Vermelho)    | Alto        | Identificado|                                                                                                                                          
|Mudança nos models do banco (perda de dados) |Alta (Vermelho)| Alto| Mitigando|
|Conflito de versões entre bibliotecas Python |Média (Laranja)| Alto  | Identificado|
|Cache do Docker corrompido travando o build|Média (Laranja) | Médio     | Identificado|
|Erro de CORS nos novos endpoints|Média (Laranja)| Médio| Identificado|
|Versionamento entre máquinas  |Média (Laranja)| Alto  | Mitigando|
|Bugs visuais na tela de login|Média (Laranja) | Baixo| Ocorrido|
|Dificuldade nas consultas do histórico|Alta (Vermelho)| Médio| Resolvido|

## Próximos Passos até a Review
- Finalizar codificação e testes das tarefas pendentes.
- Realizar o teste da demo para validar o ambiente de apresentação
- Atualizar a documentação técnica

## Evidências
 
<img width="571" height="225" alt="image" src="https://github.com/user-attachments/assets/1d73442f-539c-4baf-a66d-821aa7b84153" />                                                         

<img width="571" height="327" alt="image" src="https://github.com/user-attachments/assets/12e4da39-cb45-4ea7-a970-ff1d14663b9f" />

Documento:  [Template_Relatorio_Parcial_Sprint2.docx (1) (2).pdf](https://github.com/user-attachments/files/27545277/Template_Relatorio_Parcial_Sprint2.docx.1.2.pdf)
