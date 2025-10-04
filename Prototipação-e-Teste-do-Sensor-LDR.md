# Divisor de Tensão
* O LDR precisa de um resistor adicional em um circuito divisor de tensão porque o pino ADC de um microcontrolador (como o ESP32) lê tensões, não resistência. O LDR, por si só, varia sua resistência em resposta à luz, mas o ADC não pode medir essa variação de resistência diretamente.

# Prints das telas de teste
## Circuito Utilizado

## Pouca Luz

## Muita Luz

# Dificuldades encontradas
* Encontrar o resistor com o valor correto.
* Configuração e habilitação da porta USB  do ESP32 no sistema Linux.

# Contribuições
1. Ayrton realizou a montagem do circuito LDR na protoboard.
2. Vicente realizou o desenvolvimento do código para teste do LDR.


