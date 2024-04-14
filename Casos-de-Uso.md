
![image](https://github.com/bieltanaka11/fastTrain/assets/85264276/6a68da43-2067-4506-adb6-81ed246cbfaf)

# Especificação dos casos de uso

## UC-01: Solicitar parada

- Atores: Usuário e Sistema
### Pré-Condição:
- O Usuário deve estar dentro do trem.
#### Fluxo Principal: 

- Usuário aciona o botão de parada.

- Trem recebe um alerta de parada.

- Trem realiza parada na estação seguinte.

- Usuário desembarca do trem

#### Fluxo Alternativo:

- Botão de parada não é acionado.

- Sistema determina se vai realizar parada.

### Pós-condição:
- O Sistema ira sinalizar ao trem para realizar a parada na próxima estação.

## UC-02: Visualizar mapa em tempo real
- Atores: Usuário, Sistema.
### Pré-Condição:
- O Usuário deve estar na estação.

#### Fluxo Principal:
- O passageiro acessa o sistema de informações da estação.

- O sistema exibe o mapa da estação de trem.

- O passageiro visualiza e utiliza o mapa para localizar áreas relevantes.

### Pós-condição: 
- O Usuário irá visualizar o mapa do trem em tempo real.



## UC-03: Visualizar tempo estimado do percurso 

- Atores: Usuário, Sistema.
### Pré-Condição:
- O Passageiro deve inserir o destino desejado.

#### Fluxo Principal:
- O passageiro informa o destino desejado e o horário de saída.

- O passageiro recebe uma previsão do tempo que gastará para chegar ao seu destino.


### Pós-condição: 
- O passageiro visualiza a previsão.

## UC-04: Visualizar disponibilidade dos vagões 

- Atores: Usuário, Sistema.
### Pré-Condição:
- O Passageiro deve estar na plataforma.

#### Fluxo Principal:
- O passageiro visualiza mapa de calor em uma tela na plataforma.

### Pós-condição: 
- O passageiro analisa o mapa de calor e identifica onde tem mais disponibilidade.

