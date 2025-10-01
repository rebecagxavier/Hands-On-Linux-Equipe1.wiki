### foto nítida do circuito montado na protoboard.

![-5109446954395044671_121](https://github.com/user-attachments/assets/74f1b656-5357-468b-8907-9f70cc2c8129)


### Código-fonte final do sketch de teste.


// Defina os pinos de LED e LDR
// Defina uma variável com valor máximo do LDR (4000)
// Defina uma variável para guardar o valor atual do LED (10)
int ledPin = 22;
int ledValue;
int cont = 0;
int ldrPin;
// Faça testes no sensor ldr para encontrar o valor maximo e atribua a variável ldrMax
int ldrMax;

void setup() {
    Serial.begin(9600);
    
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);
    
    Serial.printf("SmartLamp Initialized.\n");


}

// Função loop será executada infinitamente pelo ESP32
void loop() {

    if (cont < 5){
        digitalWrite(ledPin, HIGH);
        delay(500);
        digitalWrite(ledPin, LOW);
        delay(500);
        cont ++;
    }
    //Obtenha os comandos enviados pela serial 
    //e processe-os com a função processCommand
    //Serial.printf("SmartLamp Initialized.\n");

}


void processCommand(String command) {
    // compare o comando com os comandos possíveis e execute a ação correspondente      
}

// Função para atualizar o valor do LED
void ledUpdate() {
    // Valor deve convertar o valor recebido pelo comando SET_LED para 0 e 255
    // Normalize o valor do LED antes de enviar para a porta correspondente
}

// Função para ler o valor do LDR
int ldrGetValue() {
    // Leia o sensor LDR e retorne o valor normalizado entre 0 e 100
    // faça testes para encontrar o valor maximo do ldr (exemplo: aponte a lanterna do celular para o sensor)       
    // Atribua o valor para a variável ldrMax e utilize esse valor para a normalização
}

Listar as dificuldades encontradas e as soluções aplicadas.

Identificar os pinos. Solução encontrada acessar o datasheet da placa em 
https://www.espboards.dev/esp32/nodemcu-32s/#pinout

- Rebeca Xavier
 Montou o circuito e escreu o código. 
- Paulo Freitas
Auxiliou em tudos