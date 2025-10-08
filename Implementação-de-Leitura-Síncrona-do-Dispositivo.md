## 1. Necessidade de um Buffer de Acumulação (recv_line)

A comunicação USB, especialmente em modo bulk, é baseada em pacotes. Isso significa que não há garantia de que uma mensagem completa enviada pelo dispositivo (ex: "RES GET_LDR 450\n") será recebida em uma única chamada de leitura usb_bulk_msg. Esse fenômeno é conhecido como fragmentação de mensagem.

Por que não processar cada leitura individualmente?
Se processássemos cada fragmento de forma isolada, a lógica falharia. Por exemplo:

    Primeira leitura usb_bulk_msg recebe: "RES GET_LD"

    Segunda leitura usb_bulk_msg recebe: "R 450\n"

Nenhum desses fragmentos, sozinho, é um comando válido. Tentar interpretá-los individualmente resultaria em erro.

A Solução:
O buffer recv_line atua como uma área de montagem. O driver acumula os fragmentos recebidos nele, um após o outro, até que uma mensagem completa e lógica seja formada. Apenas quando a mensagem completa é identificada dentro do buffer é que o processamento é iniciado.

## 2. Detecção do Final da Mensagem (O Papel do \n)

Em um fluxo contínuo de bytes, o driver precisa de um sinal claro para saber onde uma mensagem termina e a próxima começa. Este sinal é um delimitador, e, por convenção entre o nosso firmware e o driver, escolhemos o caractere de nova linha (\n, newline).

Como funciona a detecção:

    Após cada leitura bem-sucedida, os novos dados são anexados ao buffer recv_line.

    Imediatamente depois, o driver varre o buffer recv_line em busca do caractere \n.

    Se \n for encontrado, o driver sabe que possui pelo menos uma mensagem completa. A mensagem é processada, e o buffer é limpo ou ajustado para remover a mensagem já tratada, preparando-o para a próxima.

    Se \n não for encontrado, o driver conclui que a mensagem ainda está incompleta e aguarda mais dados do dispositivo.

Sem um delimitador como o \n, seria impossível para o driver separar as mensagens de forma confiável.

## 3. Código Completo da Função usb_read_serial

A implementação abaixo reflete a lógica de acumulação e detecção de delimitador. Ela lê dados do dispositivo em um loop até encontrar uma linha completa (\n) ou encontrar um erro irrecuperável.

`/*`
 `* usb_read_serial - Lê dados do dispositivo até encontrar uma linha completa ('\n').`
 `* @dev: Ponteiro para a estrutura do nosso dispositivo.`
 `* @recv_line: Buffer fornecido para armazenar a linha completa.`
 `* @recv_max_len: Tamanho máximo do buffer recv_line para evitar overflows.`
 `*`
 `* Retorna: O número de bytes na linha (excluindo '\n') ou um código de erro negativo.`
 `*/`
`static int usb_read_serial(struct smartlamp_device *dev, char *recv_line, int recv_max_len)`
`{`
    `int ret, bytes_read;`
    `int total_bytes = 0;`
    `char *newline_ptr = NULL;`

    `// Loop para ler até uma linha completa ser formada ou ocorrer um erro`
    `while (total_bytes < recv_max_len - 1) {`
        `ret = usb_bulk_msg(dev->udev,`
                           `usb_rcvbulkpipe(dev->udev, dev->usb_in_addr),`
                           `dev->usb_in_buffer,      // Buffer temporário para cada leitura`
                           `dev->usb_max_size,`
                           `&bytes_read,`
                           `2000); // Timeout de 2 segundos`

        `if (ret == -ETIMEDOUT) { // Timeout é esperado, apenas tenta de novo.`
            `continue;`
        `} else if (ret < 0) { // Erro real na comunicação USB.`
            `printk(KERN_ERR "SmartLamp: Erro irrecuperável na leitura bulk (código %d)\n", ret);`
            `return ret;`
        `}`

        `if (bytes_read > 0) {`
            `// Anexa os dados lidos ao nosso buffer de linha`
            `memcpy(recv_line + total_bytes, dev->usb_in_buffer, bytes_read);`
            `total_bytes += bytes_read;`
            `recv_line[total_bytes] = '\0'; // Garante que é sempre uma string válida`

            `// Procura pelo delimitador '\n'`
            `newline_ptr = strchr(recv_line, '\n');`
            `if (newline_ptr) {`
                `*newline_ptr = '\0'; // Substitui '\n' por '\0' para finalizar a string`
                `return strlen(recv_line); // Sucesso! Retorna o tamanho da linha.`
            `}`
        `}`
    `}`

    `// Se saiu do loop, o buffer ficou cheio antes de encontrar '\n'`
    `printk(KERN_ERR "SmartLamp: Buffer de recepção cheio, mas nenhuma linha completa encontrada.\n");`
    `return -ENOMEM;`
`}`

## 4. Extração do Valor Numérico da Resposta

Uma vez que a função usb_read_serial retorna uma linha completa como "RES GET_LDR 450", precisamos extrair o valor numérico 450. A maneira mais segura e eficiente de fazer isso no kernel é usando a função sscanf.

sscanf funciona como printf, mas ao contrário: ela lê de uma string de acordo com um formato.

Exemplo de implementação:

char response_buffer[MAX_RECV_LINE];
long ldr_value;
int ret_scan;

// Supondo que usb_read_serial preencheu o response_buffer
// com "RES GET_LDR 450"

// Tenta "casar" o formato "RES GET_LDR %ld" com a string no buffer.
// Se casar, o valor numérico é colocado na variável ldr_value.
ret_scan = sscanf(response_buffer, "RES GET_LDR %ld", &ldr_value);

// sscanf retorna o número de itens que conseguiu extrair.
// Para sucesso, esperamos que ele retorne 1.
if (ret_scan == 1) {
    printk(KERN_INFO "SmartLamp: Valor do LDR extraído com sucesso: %ld\n", ldr_value);
} else {
    printk(KERN_WARNING "SmartLamp: Formato da resposta do LDR não reconhecido.\n");
}


Fazendo um get_led no terminal:

Luz ambiente:
<img width="937" height="83" alt="image" src="https://github.com/user-attachments/assets/adf51dbe-af08-450f-bca8-75472f81aab2" />
<img width="759" height="138" alt="image" src="https://github.com/user-attachments/assets/4433f7b2-b257-4d05-b31f-ab2c62981229" />


Lanterna do celular em cima:

<img width="759" height="89" alt="image" src="https://github.com/user-attachments/assets/f72acf89-586b-41f4-92ce-6293783ca90c" />
<img width="583" height="135" alt="image" src="https://github.com/user-attachments/assets/e3e84dd3-2ea2-4860-a16c-b8f50b5c04fa" />

Mão fazendo sombra:

<img width="720" height="80" alt="image" src="https://github.com/user-attachments/assets/d630f530-ad4f-4b18-bceb-68cde2eaa2ba"/>
<img width="656" height="134" alt="image" src="https://github.com/user-attachments/assets/de1023bb-2828-438e-aa88-4343c0f49c44" />
 
GET no led:
<img width="718" height="86" alt="image" src="https://github.com/user-attachments/assets/9afdc0fe-2eaf-478d-8bf8-6f61123a68c6" />
<img width="757" height="155" alt="image" src="https://github.com/user-attachments/assets/6ea6af08-5eb7-413d-b72d-ee039b1ac3ed" />
