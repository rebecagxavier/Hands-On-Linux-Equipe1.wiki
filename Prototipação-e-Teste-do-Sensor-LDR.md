# Divisor de Tensão
* O LDR precisa de um resistor adicional em um circuito divisor de tensão porque o pino ADC de um microcontrolador (como o ESP32) lê tensões, não resistência. O LDR, por si só, varia sua resistência em resposta à luz, mas o ADC não pode medir essa variação de resistência diretamente.

# Prints das telas de teste
## Pouca Luz
<img width="1024" height="768" alt="Screenshot_20250930_200941" src="https://github.com/user-attachments/assets/486e45d5-07ac-4126-910a-93247cfbcec4" />

## Muita Luz
<img width="1024" height="768" alt="Screenshot_20250930_201013" src="https://github.com/user-attachments/assets/ab3404a7-ef6a-46b8-8add-816a2213462b" />

## Foto do circuito:
<img width="1231" height="721" alt="image" src="https://github.com/user-attachments/assets/bf9e0d24-aa33-4827-8b36-22c2eee7aca1" />


# Dificuldades encontradas
* Encontrar o resistor com o valor correto.
* Configuração e habilitação da porta USB  do ESP32 no sistema Linux.

# Contribuições
1. Ayrton realizou a montagem do circuito LDR na protoboard.
2. Vicente realizou o desenvolvimento do código para teste do LDR.


