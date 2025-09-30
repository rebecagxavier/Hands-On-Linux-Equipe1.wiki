## Validação do Ambiente e Conexão da PlacaValidação do Ambiente e Conexão da Placa

### Placa utilizada:

Node32s

### Dificuldades encontradas 
- Driver da placa não estava habilitado, foi necessário utilizar os comandos abaixo. Além disso, foi necessário instalar o Arduino IDE


### Comando para habilitar o driver
sudo modprobe cp210x

### Comando para remover:
sudo rmmod cp210x

Paulo Vicor instalou ArduinoIDE, habilitou o driver e liderou o teste e Rebeca Xavier auxiliou