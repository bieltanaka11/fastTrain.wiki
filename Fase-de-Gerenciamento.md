# Fase de Gerenciamento

## Serviço trem

### Métricas para garantir funcionamento do serviço:

Métrica 1 - Flag para registrar se foi recebida algum valor em stop_re. Se receber algum valor marcamos como 1, se não marcamos como 0 e acionamos a equipe de DevOps.

Métrica 2 - Flag para verificar se estamos calculando a hora de chegada corretamente. Se o horário de chegada estiver vazio ou no formato errado, flagamos como 0 e acionamos o time de DevOps.

Métrica 3 - Se a quantidade de vagões calculada estiver 50% diferente da média pro horário, vamos acionar a equipe de DevOps.

### Possíveis incidentes

Métrica 1 - Se a flag indicando a recepção de valores em stop_re permanecer em 0 por um período prolongado, pode indicar que o serviço não está recebendo dados corretamente. Isso pode resultar em interrupções no serviço de trem, como falhas na atualização de horários, falta de informações para os usuários, entre outros.

Métrica 2 - Se a flag indicando problemas no cálculo do horário de chegada permanecer em 0, pode significar que os dados de horário não estão sendo processados corretamente. Isso pode resultar em horários de chegada incorretos exibidos para os usuários, levando a atrasos ou confusão nas viagens de trem.

Métrica 3 - Se a quantidade de vagões calculada estiver divergindo significativamente da média esperada para o horário, isso pode indicar problemas no sistema de monitoramento de vagões ou até mesmo falhas na contagem dos vagões. Isso pode levar a desequilíbrios na operação do trem, causando sobrecarga em alguns vagões e subutilização de outros, resultando em desconforto para os passageiros ou até mesmo riscos de segurança.
