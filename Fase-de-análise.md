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
| Determinar Tempo de parada | Quantificação de passageiros na estação  | Implementar |
| |   Determinar tempo de parada | Implementar |

|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Determinar disponibilidade dos vagões| Verificar disponibilidade dos vagões  | Reuso |


|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Localizar Trem|  Localizar trem em tempo real |Implementar  |
| |   Exibir mapa em tempo real | Implementar |

|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Trem| Receber alerta de parada | Implementar |
| |   Verificar disponibilidade dos vagões | Reuso |

|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Estação| Quantificar passageiros na estação | Implementar |

|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Percurso| Seguir para próxima estação  | Reuso |
| |  Realizar parada na próxima estação  | Reuso |

|Serviço candidato | Operação candidata | Cenários de Reuso |
| -------- | -------------- | ------------- |
| Parada|  Realizar Tempo de parada padrão| Reuso |
| |  Determinar tempo de parada  | Implementar  |

