# Fase de Gerenciamento

## Serviço trem

### Métricas para garantir funcionamento do serviço:

Métrica 1 - Flag para registrar se foi recebida algum valor em stop_re. Se receber algum valor marcamos como 1, se não marcamos como 0 e acionamos a equipe de DevOps.

Métrica 2 - Flag para verificar se estamos calculando a hora de chegada corretamente. Se o horário de chegada estiver vazio ou no formato errado, flagamos como 0 e acionamos o time de DevOps.

Métrica 3 - Se a quantidade de vagões calculada estiver 50% diferente da média pro horário, vamos acionar a equipe de DevOps.

### Possíveis incidentes

Métrica 1 - 
