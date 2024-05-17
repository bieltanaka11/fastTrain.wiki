# Fase de Gerenciamento

## Serviço trem

### Métricas para garantir funcionamento do serviço:

Métrica 1 (Desempenho) - Monitorar o tempo médio necessário para processar consultas ao banco de dados relacionadas ao cálculo e atualização das rotas dos trens.

Métrica 2 (Disponibilidade) - Monitorar o tempo total de inatividade do serviço durante um período específico.

Métrica 3 (Segurança) - Registrar e monitorar tentativas de acesso não autorizado ao sistema de determinação de tempo de parada.

### Possíveis incidentes

Métrica 1 (Desempenho)- Se o tempo médio de processamento das consultas exceder um limite predefinido por um período prolongado, pode indicar um problema de desempenho no sistema, resultando em atrasos na atualização das rotas dos trens em tempo real.

Métrica 2 (Disponibilidade)- Se o tempo de inatividade do serviço exceder um limite aceitável, pode indicar falhas no hardware, software ou na infraestrutura subjacente, resultando na interrupção do cálculo e atualização das rotas dos trens.

Métrica 3 (Segurança)- Se forem detectadas múltiplas tentativas de acesso não autorizado ao sistema, isso pode indicar uma potencial violação de segurança, comprometendo a integridade e a confidencialidade dos dados do serviço.

### Possíveis Ações Corretivas

#### Métrica 1 (Desempenho)
- Otimização de Consultas: Revisar e otimizar as consultas ao banco de dados para melhorar o desempenho. Isso pode envolver a criação de índices adicionais, refatoração de consultas ou uso de técnicas de cache.
- Escalabilidade: Avaliar a necessidade de dimensionamento horizontal ou vertical dos recursos do sistema, como aumentar a capacidade de CPU, memória ou armazenamento, para lidar com volumes crescentes de dados e demanda de processamento.
- Monitoramento Proativo: Implementar um sistema de monitoramento proativo para identificar gargalos de desempenho e antecipar problemas antes que afetem significativamente o serviço.

#### Métrica 2 (Disponibilidade)
- Redundância de Hardware: Implementar redundância de hardware para garantir que o serviço permaneça disponível, mesmo em caso de falha de hardware em um servidor ou componente de infraestrutura.
- Failover Automático: Configurar sistemas de failover automático para direcionar o tráfego para servidores ou instâncias de backup em caso de falha do servidor principal.
- Testes de Resiliência: Realizar testes regulares de resiliência para garantir que o sistema seja capaz de lidar com falhas de hardware e software sem interrupção significativa para os usuários.

#### Métrica 3 (Segurança)
- Revisão de Políticas de Segurança: Revisar e fortalecer as políticas de segurança, incluindo políticas de senha, controle de acesso e autenticação multifatorial, conforme necessário.
- Auditoria de Acesso: Realizar auditorias regulares de acesso para identificar e revogar privilégios de usuários não autorizados.
- Atualização de Patches de Segurança: Manter o sistema atualizado com os patches de segurança mais recentes e implementar correções de vulnerabilidades conforme necessário.