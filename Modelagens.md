# Modelagem As Is

Atuaremos na tarefa de demanda de passageiros e capacidade de linhas e trens.

![modelagem as is 2 0](https://github.com/bieltanaka11/fastTrain/assets/85264276/38fee809-704e-4a2b-88f1-ad624d4b2dd8)

# Modelagem ToBe

![image](https://github.com/bieltanaka11/fastTrain/assets/85264276/48858eff-67a8-4d35-a698-4179bbd2b7f6)



#### Quantificar passageiros na estação
- Dados de entrada: Câmeras com IA capacitadas para identificar volume de pessoas. 
- Sequência de atividades: Utilizando as câmeras com IA o sistema irá quantificar as pessoas que estão na estação.
- Dados de saída: Quantidade de passageiros na estação.


#### Diminuir tempo de parada
- Dados de entrada: Quantidade de passageiros na estação, horário, clima. 
- Sequência de atividades: O tempo que o trem ficará parado na estação será diminuído.
- Dados de saída: Novo tempo de parada estipulado.

#### Realizar tempo de parada padrão
- Dados de entrada: Quantidade de passageiros na estação, horário, clima. 
- Sequência de atividades: O trem ficará parado na estação por um tempo já determinado.
- Dados de saída: Manter tempo de parada padrão.

#### Seguir para a próxima estação
- Dados de entrada: Solicitação de parada pelo passageiro, horário, quantidade de passageiros.
- Sequência de atividades: O trem seguirá para a próxima estação.
- Dados de saída: Define qual vai ser a próxima estação que vai parar.

### Visualizar mapa
- Dados de entrada: Localização do trem em tempo real.
- Sequência de atividades: O passageiro poderá ver o mapa do trem em tempo real.
- Dados de saída: Mapa em tempo real.

### Localizar trem em tempo real
- Dados de entrada: rastreador no trem.
- Sequência de atividades: O sistema mandará a localização para o mapa.
- Dados de saída: Localização do trem em tempo real.
 