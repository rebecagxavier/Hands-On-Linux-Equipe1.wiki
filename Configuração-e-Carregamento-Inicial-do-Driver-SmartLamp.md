### **Identificação do VendorID e ProductID do Dispositivo SmartLamp**

Para identificar o VendorID e o ProductID do dispositivo SmartLamp, foi utilizado o comando abaixo no terminal Linux, com o dispositivo conectado via USB:

**lsusb**

Esse comando lista todos os dispositivos USB reconhecidos pelo sistema, exibindo informações como o barramento, número do dispositivo e o identificador do fabricante/produto.

**A saída relevante obtida foi:**

Bus 001 Device 005: ID 10c4:ea60 Silicon Labs CP2102 USB to UART Bridge Controller

**A partir desses dados, temos:**

VendorID: 0x10C4

ProductID: 0xEA60

Esses valores foram então inseridos no código-fonte do driver, substituindo os placeholders definidos no arquivo probe_2025.c conforme abaixo:

**#define VENDOR_ID  0x10C4**

**#define PRODUCT_ID 0xEA60**

Assim, o driver foi configurado para reconhecer corretamente o dispositivo SmartLamp com base nesses identificadores únicos do hardware.

### **Necessidade do Blacklist no Projeto**

O blacklist foi utilizado para impedir que o driver padrão do Linux (cp210x) fosse carregado automaticamente ao conectar o SmartLamp.
Sem essa configuração, o sistema usaria o driver genérico do dispositivo USB, bloqueando o carregamento do nosso driver personalizado (probe_2025.ko).

Em resumo, o blacklist garante que apenas o driver desenvolvido pelo grupo seja responsável pela comunicação com o dispositivo durante os testes e validações.

### Log de carregamento do driver (dmesg)

A imagem abaixo mostra o carregamento bem-sucedido do módulo SmartLamp no kernel:

![Carregamento do Driver SmartLamp](https://raw.githubusercontent.com/rebecagxavier/Hands-On-Linux-Equipe1/main/dmesg_sucesso.jpeg)

### **Referência Rápida — Comandos do Driver SmartLamp**

**Comando para compilar o driver:**
_bash_

**Comando para carregar o módulo no kernel:**
_sudo insmod ./probe_2025.ko_

**Comando para verificar se o módulo está carregado:**
_lsmod | grep -i probe_2025_

**Comando para visualizar os logs do kernel:**
_dmesg | tail -n 100_
(ou em tempo real)
_dmesg -w_

**Comando para descarregar o módulo:**
_sudo rmmod probe_2025_

### **Dificuldades Encontradas e Soluções Aplicadas (Resumo)**

Durante o desenvolvimento do driver SmartLamp, foram enfrentados alguns desafios técnicos:

**Erro na compilação: O make falhava por ausência do Makefile ou diretório incorreto** — resolvido ajustando o caminho e criando o Makefile correto.

**Headers ausentes: O kernel não possuía os headers necessários** — solucionado com sudo apt install linux-headers-$(uname -r).

**Conflito com driver padrão (cp210x): Impedia o uso do driver personalizado** — corrigido adicionando o módulo à blacklist.

**Erro ao carregar (insmod):** Corrigido após recompilação e verificação de dependências.

**Falta de feedback no carregamento:** Resolvido com uso do comando dmesg | tail para confirmar o sucesso do processo.

### **Contribuições de Cada Integrante**

**Roger Mateus França da Silva:** Configuração do ambiente Linux, compilação do módulo probe_2025.c, correção do Makefile, execução dos testes de carregamento e registro dos logs com dmesg.

**Paulo Freitas:** Auxílio na identificação dos valores de VendorID e ProductID do dispositivo SmartLamp durante a execução do comando lsusb.







