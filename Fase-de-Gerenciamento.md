# Fase de Gerenciamento

## Serviço Determinar tempo de parada

### Métricas para garantir funcionamento do serviço:

#### Métrica 1 (Desempenho) - Monitorar o tempo médio necessário para processar consultas ao banco de dados relacionadas ao cálculo e atualização das rotas dos trens.
- Tipo de Alerta para a Equipe de DevOps: Alerta de Desempenho

#### Métrica 2 (Disponibilidade) - Monitorar o tempo total de inatividade do serviço durante um período específico.
- Tipo de Alerta para a Equipe de DevOps: Alerta de Disponibilidade

#### Métrica 3 (Segurança) - Registrar e monitorar tentativas de acesso não autorizado ao sistema de determinação de tempo de parada.
- Tipo de Alerta para a Equipe de DevOps: Alerta de Segurança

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


### Métricas de negócio

#### Métrica 1
- Esta métrica avalia a precisão das previsões feitas pelo serviço em relação aos horários reais de parada. Quanto mais precisa for a previsão, maior será a confiabilidade do serviço em fornecer informações precisas sobre os horários de parada, garantindo uma experiência confiável para os usuários.

#### Métrica 2
- Essa métrica, o tempo médio de resposta, calcula quanto tempo leva para o serviço responder a uma solicitação de um usuário. Uma resposta rápida e oportuna é fundamental para assegurar a eficiência e a agilidade do serviço em fornecer informações sobre os horários de parada. Isso não só atende às expectativas dos usuários, mas também garante uma experiência satisfatória, permitindo que eles planejem suas viagens de forma eficaz e sem contratempos.

#### Métrica 3
- Esta métrica mede com que frequência o serviço é atualizado com novos dados em tempo real. Manter os usuários informados sobre eventuais alterações ou atrasos nos horários de parada é crucial para garantir que eles tenham acesso às informações mais recentes e possam planejar suas viagens de forma adequada, aumentando a confiabilidade e a utilidade do serviço.

#### Métrica 4
- Essa métrica, a taxa de satisfação do usuário, avalia a satisfação geral dos usuários com o serviço de determinação do tempo de parada. Identificar o nível de satisfação dos usuários é crucial para garantir uma experiência positiva e atender às suas necessidades. Feedbacks positivos indicam um serviço eficaz e confiável, enquanto feedbacks negativos podem apontar áreas de melhoria necessárias para garantir a satisfação contínua dos usuários.
