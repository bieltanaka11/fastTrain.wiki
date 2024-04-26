# Operações candidatas do processo ToBe:

- Quantificar passageiros na estação

- Diminuir tempo de parada

- Realizar tempo de parada padrão

- Seguir para a próxima estação

- Localizar trem em tempo real

# Operações candidatas no processo de Casos de Uso:

-  Receber alerta de parada

-  Realizar parada na próxima estação

-  Exibir mapa em tempo real

-  Calcular tempo estimado do percurso
 
-  Disponibilidade dos vagões

-  Quantificação de passageiros na estação
 
-  Determinar tempo de parada

# Serviço de tarefa


| <<Serviço Determinar tempo de parada>> |
| -------- |
| Serviço Tipo: Tarefa   |
| + Obter quantidade de passageiros na estação   |
| + Calcular com base na quantidade de passageiros os tempo de parada   |


# Serviços Candidatos Identificados

| <<Serviço Mapa>> |
| -------- |
| Serviço Tipo: Entidade    |
| + Localizar trem em tempo real  |



| <<Serviço Trem>> |
| -------- |
| Serviço Tipo: Entidade    |
| ||

| <<Serviço Estação>> |
| -------- |
| Serviço Tipo: Entidade    |
| + Quantificar passageiros na estação |


| <<Serviço Vagão>> |
| -------- |
| Serviço Tipo: Entidade    |
| + Seguir para próxima estação |


| <<Serviço Parada>> |
| -------- |
| Serviço Tipo: Entidade    |
| + Realizar tempo de parada padrão |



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


