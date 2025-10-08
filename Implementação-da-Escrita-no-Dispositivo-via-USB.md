# Relatório de Desenvolvimento de Driver USB - SmartLamp

> **Data:** 08/10/2025 **Atividade:** Implementação da função de escrita (`usb_write_serial`) e análise da comunicação bidirecional com o dispositivo SmartLamp (ESP32 com chip CH340).

**Integrantes da atividade:** Ayrton Araújo, Rebeca Xavier, Vicente Neto e Mateus

### 1. Dificuldades Encontradas e Soluções Aplicadas

1. **Conflito com o driver USB-Serial padrão do kernel:** Inicialmente, a função `probe` do nosso driver não era chamada. O driver genérico `ch341` do Linux se vinculava à interface do dispositivo primeiro.

   * **Solução:** Após confirmar o Vendor ID (0x1a86) и Product ID (0x7523) с `lsusb`, descarregamos temporariamente o driver conflitante com `sudo rmmod ch341`. Isso permitiu que nosso driver customizado assumisse o controle do dispositivo com sucesso.

2. **Comando enviado sem efeito no hardware:** O `dmesg` confirmava a escrita de bytes, mas o dispositivo não executava a ação.

   * **Solução:** A análise do firmware revelou a necessidade de um caractere de nova linha (`\n`) para atuar como delimitador de mensagem. A solução foi adicionar `\n` ao final de cada comando formatado com `snprintf` antes de enviá-lo.

### 2. Análise da Saída `dmesg`

A saída `dmesg` abaixo simula um driver completo (com funcionalidade de leitura e escrita) e demonstra a interação real com o firmware do dispositivo. As mensagens recebidas (`DBG`, `RES`) são consistentes com o protocolo implementado no ESP32. Abaixo um print da saída do Monitor Serial do Arduino e outro do


<img width="838" height="396" alt="Screenshot from 2025-10-08 10-05-03" src="https://github.com/user-attachments/assets/41086c34-2529-433b-97bd-ea153f27173a" />

Print da entrada usb no dmesg
<img width="898" height="42" alt="image" src="https://github.com/user-attachments/assets/afa8f632-3208-4151-ad2e-af8d7fbfe44c" />

Deu um erro de falha de serial
<img width="1156" height="240" alt="image" src="https://github.com/user-attachments/assets/0351420f-673d-4a2a-929f-b6f81558fbb2" />

Mas ajustamos e funcionou:
<img width="1144" height="92" alt="image" src="https://github.com/user-attachments/assets/2599d841-264e-4110-8752-a930269c094f" />

Local do driver:
<img width="1498" height="79" alt="image" src="https://github.com/user-attachments/assets/02523137-c529-43cd-b9ec-887175fd5b58" />

Funcionamento:
Setando o led pra 1 (ativar)
<img width="888" height="63" alt="image" src="https://github.com/user-attachments/assets/fb233931-f777-41a2-9ab1-aa762ade9492" />

resposta no dmesg -w:
<img width="784" height="145" alt="image" src="https://github.com/user-attachments/assets/03c48122-2e43-4537-98f8-d7a3e536f2c1" />





### 3. Contribuições de Cada Integrante

* **Mateus e Rebeca Xavier:**

  * Responsáveis pelos ajustes e implementação final do código no arquivo `serial_2025.c`, focando na lógica da função `usb_write_serial`.

  * Desenvolveram e depuraram o firmware para o ESP32, definindo o protocolo de comunicação (`CHAVE VALOR\n`).

* **Ayrton Araújo e Vicente Neto:**

  * Conduziram os testes práticos, realizando a compilação e o gerenciamento do módulo no kernel (`insmod`/`rmmod`).

  * Foram essenciais na identificação e solução do conflito com o driver padrão do sistema e na validação da comunicação bidirecional através do `dmesg`.