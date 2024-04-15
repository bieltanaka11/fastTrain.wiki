# Análise dos Pontos UC

### UC01: Solicitar parada
 
- Tipo de Interação: Sistema do botão interagindo com a rede do trem
- Regra de Negócio: O passageiro deve apertar o botão
- Entidades: Parada
- Tipos de manipulação: Atualizar

### UC02: Visualizar mapa em tempo real 
 
- Tipo de Interação: O Passageiro vai interagir com o mapa em tempo real
- Regra de Negócio: O passageiro deve estar acessando o aplicativo
- Entidades: Mapa 
- Tipos de manipulação: Atualizar

### UC03: Visualizar tempo estimado do percurso
 
- Tipo de Interação: O Passageiro vai interagir um visor que mostrará o tempo estimado
- Regra de Negócio: O passageiro deve estar acessando o aplicativo
- Entidades: Percurso
- Tipos de manipulação: Atualizar

### UC04: Visualizar disponibilidade dos vagões
 
- Tipo de Interação: O Passageiro vai interagir um visor que mostrará a quantidade de pessoas em cada vagão
- Regra de Negócio: O passageiro deve estar acessando o aplicativo
- Entidades: Vagão
- Tipos de manipulação: Atualizar

### UC05: Quantificar os passageiros na estação
 
- Tipo de Interação: Sistema irá quantificar os passageiros dentro da estação
- Regra de Negócio: Fazer contagem apenas dos passageiros esperando o trem
- Entidades:  Estação
- Tipos de manipulação: Criar e Atualizar


# Estimativa baseada em Pontos de UC

| Nome | Tipo de interação | Regra de negócio| Entidades | Tipos de manipulação | Total PNAs |
| -------- | ----- | ----------- | ----------- | ------------- | ---------- |
| UC01: Solicitar parada      | 2 | 1 | 1 | 3 | 7 |
| UC02: Visualizar mapa em tempo real | 3 | 1 | 1 | 3 |8 |
| UC03: Visualizar tempo estimado do percurso  | 3| 1| 1 | 3 | 8 |
| UC04: Visualizar disponibilidade dos vagões  | 3 | 1 | 1 | 3 | 8 |
| UC05: Quantificar os passageiros na estação | 2 | 1 | 1 | 5 | 9 |
|  |  |          |    |  |  40 |

# Estimativa baseada em Pontos em PUC:

| Nome | Tipo de interação | Regra de negócio| Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA | DA | PUC |
| -------- | ----- | ----------- | ----------- | ------------- | ---------- |  ------- | ---------| -------- | --- |
| UC01: Solicitar parada      | 2 | 1 | 1 | 3 | 7 | 1 | 7 | 23 | 4.48 |
| UC02: Visualizar mapa em tempo real | 3 | 1 | 1 | 3 | 8 | 1 | 8 | 23 | 5.1 |
| UC03: Visualizar tempo estimado do percurso | 3 | 1 | 1 | 3 | 8 | 1 | 8 | 23 | 5.1 |
| UC04: Visualizar disponibilidade dos vagões  | 3 | 1 | 1 | 3 | 8 | 1 | 8 | 23 | 5.1 |
| UC05: Quantificar os passageiros na estação  | 2 | 1 | 1 | 5 | 9 | 1 | 9 | 23 | 5.75 |
|  |  |          |    |  |   |  |  |  |25.53|

# Cálculo do esforço, prazo e custo do projeto
- Tamanho da equipe: 3
- Jornada: 8 horas
- Valor da Hora: R$ 70,00
- Produtividade: 20 horas/PUC
- Total PUC: 25.53
- **Esforço = 511**
- **Prazo = 22 Dias**
- **Custo = R$35,770.00**
 