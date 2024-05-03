# Serviço Parada


| << Mensagem >> | 
| -------- |
| tmp_parada_default: float |
| new_tmp_parada: float |
| qtd_station: int |
| hour: date | 

| << Interface Serviço>> | 
| -------- |
| + Realizar tempo de parada padrão |
| → Input: tempo padrão : tmp_parada_default |
| + Determinar tempo de parada |
| → Input: quantidade pessoas na estação : qtd_station |
| → Input: hora na estação : hour |
| → Output: tempo calculado: new_tmp_parada |

# Serviço Percurso


| << Mensagem >> | 
| -------- |
| now_station: string |
| next_station: string |
| last_station: string |
| current_hour: date | 
| arriving_hour: date |
| stop_req: boolean |


| << Interface Serviço>> | 
| -------- |
| + Seguir para próxima estação |
| → Input: estação atual : now_station |
| → Input: próxima estação: next_station |
| → Input: parada solicitada: stop_req |
| + Realizar parada na próxima estação |
| → Input: última estação : last_station|
| → Input: horário atual: current_hour |
| → Output: horário de chegada: arriving_hour |


# Serviço Estação


| << Mensagem >> | 
| -------- |
| qtd_station: int |
| arriving_hour: date |
| last_station: string |
| current_hour: date | 
| tmp_parada_default: float |
| new_tmp_parada: float |


| << Interface Serviço>> | 
| -------- |
| + Quantificar passageiros na estação |
| → Input: tempo padrão : tmp_parada_default |
| → Input: tempo calculado: new_tmp_parada |
| → Input: horário atual: current_hour |
| → Input: horário de chegada: arriving_hour |
| → Output: quantidade pessoas na estação : qtd_station |


# Serviço Trem


| << Mensagem >> | 
| -------- |
| now_station: string |
| next_station: string |
| last_station: string |
| current_hour: date | 
| arriving_hour: date |
| stop_req: boolean |
| stop: boolean |
| pp_vagao: int|


| << Interface Serviço>> | 
| -------- |
| + Receber alerta de parada |
| → Input: parada solicitada: stop_req |
| → Input: tempo calculado: new_tmp_parada |
| → Input: horário atual: current_hour |
| → Input: horário de chegada: arriving_hour |
| → Output: sinal de parar na próxima estação : stop|
| + Verificar disponibilidade de vagões |
| → Input: quantidade de pessoas por vagão: pp_vagao|
| → Output: quantidade pessoas nos vagões: qtd_station |

# Serviço Localizar Trem


| << Mensagem >> | 
| -------- |
| now_station: string |
| next_station: string |
| last_station: string |
| current_hour: date | 
| arriving_hour: date |
| current_location: string|


| << Interface Serviço>> | 
| -------- |
| + Localizar trem em tempo real |
| → Input: última estação: last_station|
| → Input: tempo calculado: new_tmp_parada |
| → Input: horário atual: current_hour |
| → Input: horário de chegada: arriving_hour |
| → Output: sinal de parar na próxima estação : stop|
| + Verificar disponibilidade de vagões |
| → Input: quantidade de pessoas por vagão: pp_vagao|
| → Output: quantidade pessoas nos vagões: qtd_station |