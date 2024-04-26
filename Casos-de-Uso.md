
![image](https://github.com/bieltanaka11/fastTrain/assets/85264276/6a68da43-2067-4506-adb6-81ed246cbfaf)

# Especificação dos casos de uso

## UC-01: Solicitar parada

- Atores: Passageiro e Sistema
### Pré-Condição:
- O Passageiro deve estar dentro do trem.
#### Fluxo Principal: 

- Passageiro aciona o botão de parada.

- Trem recebe um alerta de parada.

- Trem realiza parada na estação seguinte.

- Passageiro desembarca do trem

#### Fluxo Alternativo:

- Botão de parada não é acionado.

- Sistema determina se vai realizar parada.

### Pós-condição:
- O Sistema ira sinalizar ao trem para realizar a parada na próxima estação.

## UC-02: Visualizar mapa em tempo real
- Atores: Passageiro, Sistema.
### Pré-Condição:
- O Passageiro deve estar na estação.

#### Fluxo Principal:
- O passageiro acessa o sistema de informações da estação.

- O sistema exibe o mapa da estação de trem.

- O passageiro visualiza e utiliza o mapa para localizar áreas relevantes.

### Pós-condição: 
- O Usuário irá visualizar o mapa do trem em tempo real.



## UC-03: Visualizar tempo estimado do percurso 

- Atores: Passageiro, Sistema.
### Pré-Condição:
- O Passageiro deve inserir o destino desejado.

#### Fluxo Principal:
- O passageiro informa o destino desejado e o horário de saída.

- Sistema deve calcular tempo estimado do percurso.

- O passageiro recebe uma previsão do tempo que gastará para chegar ao seu destino.


### Pós-condição: 
- O passageiro visualiza a previsão.

## UC-04: Visualizar disponibilidade dos vagões 

- Atores: Passageiro, Sistema.
### Pré-Condição:
- O Passageiro deve estar na plataforma.

#### Fluxo Principal:
- Sistema utiliza das câmeras de calor para verificar disponibilidade do vagão.

- O passageiro visualiza mapa de calor em uma tela na plataforma.

### Pós-condição: 
- O passageiro analisa o mapa de calor e identifica onde tem mais disponibilidade.

## UC-05: Quantificar passageiros na estação

- Atores: Passageiro, Sistema, Câmera .
### Pré-Condição:
- As câmeras devem estar posicionadas na plataforma.

#### Fluxo Principal:
- As câmeras quantificam a quantidade de pessoas presentes na plataforma.

- Sistema utiliza essa informação  para servir de base para determinar sua rota, tempo de parada e paradas.

### Pós-condição: 
- Sistema recebe informações da câmera e determina sua rota, tempo de parada e paradas.
