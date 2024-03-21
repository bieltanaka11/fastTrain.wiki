# Descrição do projeto

Projeto visa otimizar o uso dos trens, utilizando IA com algoritmos de escalonamento por prioridade adaptados ao problema. Dessa forma, conseguiremos melhorar o transporte metropolitano de SP.



# Produto




*Área de domínio do projeto:* Transporte                                                                                                  
 *Justificativa*: Acreditamos que é uma demanda que afeta milhões de pessoas diariamente e que seria uma solução muito útil.
*Pesquisa de reuso*: Outros sistemas de software utilizados pela prefeitura, que utilizam os mesmos conceitos que abordaremos neste projeto.

O sistema de sinalização ferroviária engloba o gerenciamento de trens, controle de velocidade e garantia da segurança contra colisões. Pode-se compará-lo ao tráfego de veículos e semáforos, onde a velocidade é influenciada pelo sinal, posição e velocidade dos veículos próximos. Esse sistema opera com base no controle clássico, caracterizado por baixa flexibilidade, mas alta segurança. Sua principal premissa é evitar que trens entrem em seções de via já ocupadas por outros trens.

A introdução do sistema de posicionamento global (GPS) eliminou a necessidade de circuitos de via, reduzindo custos de manutenção e tempo de parada, apesar de gerar um alto custo operacional. Esse sistema permite a comunicação entre os trens e um servidor no Centro de Controle Operacional (CCO). Os dados de posição do trem são transmitidos via satélite para esse servidor, que armazena informações sobre trechos e a localização de outros trens. Por meio de um software de gerenciamento, os trens recebem dados sobre as condições da via, limites de velocidade e outros parâmetros relevantes.

Assim sendo, a base do sistema seria praticamente a mesma e apenas faríamos melhorias nesse sistema. Por isso utilizaremos o reuso no nível de componentes, usando como técnica o desenvolvimento baseado em componentes.


# Project Model Canvas                 

![image](https://github.com/bieltanaka11/fastTrain/assets/85264276/3bf5722d-3e28-4fd8-8eda-354aa40cebbf)


# ICS 
#### Modelo de Processo de Negócio Atual (As Is)
- Objetivo: Detalhar o processo como é atualmente executado.
- Autor: Elaborado em conjunto pela equipe.
#### Modelo de Processo de Negócio Futuro (To Be)
- Objetivo: Apresentar a proposta de melhoria do sistema.
- Autor: Desenvolvido coletivamente pela equipe.
#### Diagrama de Casos de Uso
- Objetivo: Representar a interação entre os atores do sistema e suas respectivas funcionalidades.
- Autor: Criado em colaboração pela equipe.
#### Modelo Canvas
- Objetivo: Síntese do projeto em uma visão geral.
- Autor: Criado em colaboração pela equipe.
#### Requisitos Não Funcionais
- Objetivo: Enumerar os requisitos funcionais do sistema.
- Autores: Enzo Benvenuti e Leonardo Guerra.
#### GitHub
- Objetivo: Gestão de versões dos códigos e modelos.
- Autor: Responsabilidade coletiva da equipe.


# Modelagem As Is

![image](https://github.com/bieltanaka11/fastTrain/assets/85264276/e60cfc9e-f206-450f-ba98-831d15a03a09)

# Modelagem To be

![image](https://github.com/bieltanaka11/fastTrain/assets/85264276/261c8fde-5295-4fe7-a0ec-19e25cc2bc58)

# Casos de Uso

![image](https://github.com/bieltanaka11/fastTrain/assets/85264276/86ccd8fc-c5b9-470a-9c0c-6c562656b82f)

# Especificação dos casos de uso

### UC-01

- Atores: Usuário e Sistema

#### Fluxo Principal: 

- Usuário aciona o botão de parada.

- Trem recebe um alerta de parada.

- Trem realiza parada na estação seguinte.

- Usuário desembarca do trem

#### Fluxo Alternativo:

- Botão de parada não é acionado.

- Sistema determina se vai realizar parada.

### UC-02
- Atores: Usuário

#### Fluxo Principal:
- O passageiro acessa o sistema de informações da estação.

- O sistema exibe o mapa da estação de trem.

- O passageiro visualiza e utiliza o mapa para localizar áreas relevantes.


# Requisitos não funcionais

### Desempenho

- O sistema deve ser capaz de processar grandes volumes de dados de forma eficiente para calcular e atualizar as rotas dos trens em tempo real.
- As consultas ao banco de dados devem ser rápidas e eficientes, garantindo tempos de resposta rápidos mesmo durante períodos de pico.

### Escalabilidade

- O sistema deve ser capaz de lidar com um aumento significativo no número de usuários e estações sem comprometer o desempenho.
- Deve ser possível adicionar novos servidores ou recursos de forma transparente para lidar com o crescimento do sistema.

### Disponibilidade

- O sistema deve estar disponível durante todo o funcionamento da linha para garantir que os passageiros possam acessar informações sobre os trens e suas rotas.

- Deve ser implementado um sistema de redundância para garantir alta disponibilidade, minimizando o tempo de inatividade em caso de falha de hardware ou software.

### Segurança

- Todas as comunicações entre os diferentes componentes do sistema devem ser criptografadas para proteger os dados dos usuários.

- Deve ser implementado um controle de acesso rigoroso para garantir que apenas usuários autorizados possam acessar e modificar as informações do sistema.

### Confiabilidade

- O sistema deve ser robusto o suficiente para lidar com falhas de hardware ou software sem comprometer a integridade dos dados ou a funcionalidade do sistema.

- Deve ser implementado um sistema de backup regular para garantir a recuperação rápida em caso de perda de dados.

### Manutenção

- O sistema deve ser projetado de forma modular e bem documentada para facilitar a manutenção e a implementação de futuras atualizações.

- Deve ser implementado um sistema de monitoramento para detectar e corrigir proativamente quaisquer problemas que possam surgir no sistema.


---


*Pesquisa de reuso*: Outros sistemas de software utilizados pela prefeitura, que utilizam os mesmos conceitos que abordaremos neste projeto.

O sistema de sinalização ferroviária engloba o gerenciamento de trens, controle de velocidade e garantia da segurança contra colisões. Pode-se compará-lo ao tráfego de veículos e semáforos, onde a velocidade é influenciada pelo sinal, posição e velocidade dos veículos próximos. Esse sistema opera com base no controle clássico, caracterizado por baixa flexibilidade, mas alta segurança. Sua principal premissa é evitar que trens entrem em seções de via já ocupadas por outros trens.

A introdução do sistema de posicionamento global (GPS) eliminou a necessidade de circuitos de via, reduzindo custos de manutenção e tempo de parada, apesar de gerar um alto custo operacional. Esse sistema permite a comunicação entre os trens e um servidor no Centro de Controle Operacional (CCO). Os dados de posição do trem são transmitidos via satélite para esse servidor, que armazena informações sobre trechos e a localização de outros trens. Por meio de um software de gerenciamento, os trens recebem dados sobre as condições da via, limites de velocidade e outros parâmetros relevantes.

Assim sendo, a base do sistema seria praticamente a mesma e apenas faríamos melhorias nesse sistema. Por isso utilizaremos o reuso no nível de componentes, usando como técnica o desenvolvimento baseado em componentes.



# Referências

Algumas referências que comprovam os problemas relatados nas linhas do transporte metropolitano:
https://www.reclameaqui.com.br/viamobilidade/trem-lento-e-demorando-nas-estacoes_W2Pq0fz7ThFkM1bF/
https://www.mobilize.org.br/noticias/11658/google-mostra-linhas-de-tremmetro-mais-cheias-do-mundo-sp-na-lista.html
https://g1.globo.com/sp/mogi-das-cruzes-suzano/noticia/2023/09/25/trens-lotados-e-estrutura-precaria-entenda-principais-reclamacoes-de-passageiros-que-usam-a-linha-11-coral-da-cptm.ghtml

# Owners:                                                                                                                                               
                                                                                                                                                      
 Enzo Benvenuti                                                                                                                                     
 Gabriel Carvalho                                                                                                                                  
Leonardo Guerra                                                                                                                                     
Thiago Araujo