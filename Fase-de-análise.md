# Operações candidatas do processo ToBe:

- Quantificar passageiros na estação

- Realizar tempo de parada padrão

- Seguir para a próxima estação

- Localizar trem em tempo real

# Operações candidatas no processo de Casos de Uso:

-  Receber alerta de parada

-  Realizar parada na próxima estação

-  Exibir mapa em tempo real

-  Calcular tempo estimado do percurso
 
-  Verificar disponibilidade dos vagões

-  Quantificação de passageiros na estação
 
-  Determinar tempo de parada

# Serviço de tarefa


| <<Serviço Determinar tempo de parada>> |
| -------- |
| Serviço Tipo: Tarefa   |
| + Quantificação de passageiros na estação   |
| + Determinar tempo de parada   |

| <<Serviço Determinar disponibilidade dos vagões>> |
| -------- |
| Serviço Tipo: Tarefa   |
| + Verificar disponibilidade dos vagões   |



# Serviços Candidatos Identificados

| <<Serviço Localizar Trem>> |
| -------- |
| Serviço Tipo: Utilitário    |
| + Localizar trem em tempo real  |
| + Exibir mapa em tempo real |



| <<Serviço Trem>> |
| -------- |
| Serviço Tipo: Entidade    |
| + Receber alerta de parada|
| + Verificar disponibilidade dos vagões |


| <<Serviço Estação>> |
| -------- |
| Serviço Tipo: Entidade    |
| + Quantificar passageiros na estação |


| <<Serviço Percurso>> |
| -------- |
| Serviço Tipo: Entidade    |
| + Seguir para próxima estação |
| + Realizar parada na próxima estação |


| <<Serviço Parada>> |
| -------- |
| Serviço Tipo: Entidade    |
| + Realizar tempo de parada padrão |
| + Determinar tempo de parada |



# Análise de Gap

|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Trem|  Obter Solicitação de parada |  Implementar  |
| |   Seguir para próxima parada |  Reuso  |
| |  Obter tempo de parada padrão |  Reuso |
| |  Obter tempo estimado de percurso | Implementar |
| |  Obter disponibilidade dos vagões | Implementar |

|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Estação | Obter quantidade de passageiros na estação |  Implementar  |
| |  Calcular tempo de parada |  Implementar  |

|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Mapa | Obter localização em tempo real |  Reuso  |


