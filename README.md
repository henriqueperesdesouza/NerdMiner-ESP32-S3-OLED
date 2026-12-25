# NerdMiner v2 — ESP32-S3 N16R8 + OLED 0.96" SSD1306

Um **mini minerador solo de Bitcoin** feito com uma placa **ESP32-S3-WROOM-1 N16R8** e uma tela **OLED 0.96" I2C (SSD1306)** — silencioso, barato, gasta **~1 W** (como um carregador de celular) e mostra em tempo real seu *hashrate* (`KH/s`), *shares* e estatísticas direto na mesa.

> **Sendo honesto sobre o que esperar:** ele não foi feito para ficar rico nem para competir com galpões industriais de ASICs. É um projeto DIY simples e educativo para **ver a rede Bitcoin funcionando na prática** e participar de uma loteria solo por hobby.

Este repositório é uma adaptação em português do projeto open-source [BitMaker-hub/NerdMiner_v2](https://github.com/BitMaker-hub/NerdMiner_v2) com **firmware pronto para gravar**, uma **página interativa que explica tudo para leigos (e traz trilha técnica para quem quiser se aprofundar)** e um **planejador 3D de caixa de papelão** criado para quem não tem impressora 3D.

---

## Acesso rápido — é só clicar

| O que você procura | Link direto | Resumo |
| :--- | :--- | :--- |
| **Página "Bitcoin para Leigos"** | **[Abrir página interativa →](https://henriqueperesdesouza.github.io/NerdMiner-ESP32-S3-OLED/)** | Explica Bitcoin, Blockchain e mineração sem jargão, com simuladores ao vivo, tutorial, quiz e trilha técnica. Só clicar — roda direto no navegador. |
| **Planejador 3D de Caixa de Papelão** | **[Abrir planejador 3D →](https://sites.google.com/view/nerdminer-caixa-de-papelao/full-page-embed)** | Ferramenta feita para este projeto para montar um case improvisado de papelão sob medida, com visualização 3D — sem precisar de impressora 3D. |
| **Firmware compilado (`.bin`)** | **[Baixar binários →](bin/ESP32-S3-N16R8-OLED/)** | Arquivos prontos para gravar pelo navegador em poucos minutos, sem instalar nada no PC. |

---

## Página Interativa: Bitcoin para Leigos (+ Trilha Técnica)

Fiz uma página própria para explicar o projeto de um jeito simples, visual e interativo — útil tanto para quem nunca mexeu com Bitcoin quanto para mostrar para amigos e família o que aquela telinha está fazendo na sua mesa. **Não precisa instalar nada, é só clicar:**

👉 **[Abrir "Bitcoin para Leigos" no navegador →](https://henriqueperesdesouza.github.io/NerdMiner-ESP32-S3-OLED/)**

> **O que tem na página:**
> - **Para leigos:** fotografias reais, diagrama *Banco vs Bitcoin*, escala de Satoshis, **Blockchain editável** para tentar fraudar um bloco ao vivo, **Simulador de Mineração SHA-256**, linha do tempo do *Halving*, comparativo *ASIC vs NerdMiner*, tutorial prático (com prompts prontos para pedir ajuda a uma IA) e quiz rápido.
> - **Para quem quer se aprofundar:** nova seção **"Para se aprofundar"** com os tópicos técnicos (Double SHA-256, árvore de Merkle, UTXO, protocolo Stratum, Bitaxe, Full Node, Dual-Core/FreeRTOS e `SW_I2C` no ESP32-S3) e links gratuitos para estudar cada assunto.
> - **Funciona offline também:** basta abrir [`docs/index.html`](docs/index.html) no navegador.

```mermaid
flowchart LR
  A["Carteira (bc1q...)"] --> B["Transação digital"]
  B --> C["Bloco com Hash (carimbo)"]
  C --> D["Mineração (sorteio do Nonce)"]
  D --> E["Bloco lacrado na Blockchain"]
  E --> F["Recompensa (3,125 BTC + taxas)"]
```

---

## Case Improvisado de Papelão — Planejador 3D DIY

Não tem impressora 3D? Criei um **planejador interativo de caixa de papelão** pensado justamente para montar um case improvisado, limpo e sob medida para o NerdMiner (com **visualização 3D** e cálculo das medidas para corte e dobra):

👉 **[Abrir Planejador 3D de Caixa de Papelão →](https://sites.google.com/view/nerdminer-caixa-de-papelao/full-page-embed)**

> **Dicas rápidas para o case:** deixe pequenas aberturas de ventilação (o ESP32-S3 fica morno rodando 24h por dia) e uma passagem firme para o cabo USB-C.

---

## O que foi adaptado no firmware

- **Ambiente PlatformIO dedicado `[env:ESP32-S3-N16R8-OLED]`:** configurado para 16 MB Flash QIO + 8 MB PSRAM OPI e saída Serial na porta UART/COM (`ARDUINO_USB_CDC_ON_BOOT=0`).
- **Driver OLED `U8g2` em modo `SW_I2C` (I2C por software):** funciona de forma confiável mesmo com módulos OLED 0.96" clone que não respondem o bit de ACK no I2C por hardware do ESP32.
- **Rotação automática de telas (dispensa botão no case e ajuda a evitar *burn-in*):**
  - **Tela 1 (principal — 40s):** Hashrate grande em `KH/s`, `Shares` e `Best diff`.
  - **Tela 2 (`MINING STATS` — 10s):** Hashrate, `Total MH`, `Uptime` e temperatura.
- **Tela girada 180° (`U8G2_R2`):** pronta para montagem de cabeça para baixo dentro do case *(fácil de voltar para 0° trocando uma única linha)*.
- **Arquivos `.bin` prontos para gravação:** disponíveis na pasta [`bin/ESP32-S3-N16R8-OLED/`](bin/ESP32-S3-N16R8-OLED/).

> A documentação original em inglês do NerdMiner_v2 foi preservada em [README_ORIGINAL.md](README_ORIGINAL.md).

---

## Materiais necessários

- 1× **ESP32-S3-WROOM-1 N16R8** (16 MB Flash / 8 MB PSRAM)
- 1× **Tela OLED 0.96" I2C 128×64 — SSD1306** (`3.3V–5V`, endereço `0x3C`)
- 4× fios / jumpers
- 1× **cabo USB-C de dados** (para gravar o firmware)
- 1× carregador USB 5V comum (para alimentação definitiva 24h)

---

## Esquema de ligação (Pinout)

Desconecte o cabo USB antes de fazer as ligações. Conecte os 4 pinos da tela OLED ao ESP32-S3 exatamente assim (corresponde ao arquivo [`src/drivers/devices/esp32S3Oled.h`](src/drivers/devices/esp32S3Oled.h)):

| Pino no OLED | Pino no ESP32-S3 | Observação |
| :--- | :--- | :--- |
| **VCC** (ou VDD) | **3V3** | Use 3.3V para não enviar 5V nos pinos de dados do ESP32-S3 |
| **GND** | **GND** | Terra comum |
| **SDA** | **GPIO 8** | Dados I2C (`SDA_PIN`) |
| **SCL** | **GPIO 15** | Clock I2C (`SCL_PIN`) |

> **Quer usar outros pinos?** Como o driver usa `SW_I2C`, você pode escolher praticamente qualquer GPIO livre (ex.: `4`, `5`, `6`, `7`, `9`, `10`, `11`, `12`, `13`, `14`, `16`, `17`, `18`) e apenas atualizar `SDA_PIN` / `SCL_PIN` em [`src/drivers/devices/esp32S3Oled.h`](src/drivers/devices/esp32S3Oled.h).

### Cuidados importantes de hardware

1. **Evite estes pinos no ESP32-S3 N16R8:**
   - **GPIO 35, 36, 37:** usados internamente pela PSRAM Octal.
   - **GPIO 26–32:** usados pela memória Flash.
   - **GPIO 19, 20:** USB nativa (`USB OTG`).
   - **GPIO 43, 44:** UART0 (comunicação serial com o PC).
   - **GPIO 0, 3, 45, 46:** pinos de *strapping*/boot (`GPIO 0` é o botão `BOOT`).
2. **Qual porta USB-C usar (placas com duas portas):** use a porta **UART / COM** (a que **não** está escrita `USB OTG` atrás da placa) com um **cabo USB-C de dados**. Cabos só de carregamento não são reconhecidos pelo PC.
3. **Solda obrigatória nos pinos usados:** se o seu ESP32-S3 vier sem barra de pinos soldada, **apenas encaixar os pinos na placa sem soldar não garante contato elétrico confiável**. Solde os pinos (ou ao menos os 4 fios diretamente na placa), ou prefira comprar a versão já com pinos soldados.

---

## Passo a passo de instalação

### Opção 1 — Gravação rápida pelo navegador (sem instalar nada)

Ideal se você quer usar os pinos padrão (`SDA = 8`, `SCL = 15`), tela em `180°` e troca automática `40s / 10s`.

1. Conecte o ESP32-S3 na porta **UART/COM** do PC usando um cabo USB-C de dados.
2. Baixe o arquivo [`bin/ESP32-S3-N16R8-OLED/ESP32-S3-N16R8-OLED_factory_0x0000.bin`](bin/ESP32-S3-N16R8-OLED/ESP32-S3-N16R8-OLED_factory_0x0000.bin).
3. Abra o [ESPtool Web](https://espressif.github.io/esptool-js/) no Chrome, Edge ou Brave.
4. Clique em **Connect**, escolha a porta serial do ESP32-S3 (ex.: `COM3` / `CH343`).
5. Em **Flash Address**, digite `0x0000` e selecione o arquivo `ESP32-S3-N16R8-OLED_factory_0x0000.bin`.
6. Clique em **Program** e aguarde finalizar. Ao terminar, reinicie a placa no botão `RST` (ou desligue e ligue o USB).

*(Para apenas atualizar um dispositivo já gravado mantendo as configurações salvas, use `ESP32-S3-N16R8-OLED_firmware_0x10000.bin` no endereço `0x10000`.)*

---

### Opção 2 — Compilar e gravar via PlatformIO (para personalizar)

Use esta opção se quiser mudar os pinos I2C, voltar a tela para `0°` ou alterar o tempo de troca das telas.

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/henriqueperesdesouza/NerdMiner-ESP32-S3-OLED.git
   cd NerdMiner-ESP32-S3-OLED
   ```
2. **Instale o PlatformIO CLI** (recomendado Python 3.11–3.13):
   ```bash
   pip install platformio
   ```
   *(Ou use a extensão **PlatformIO IDE** no VS Code.)*
3. **Compile e grave no ESP32-S3** (conectado na porta UART/COM):
   ```bash
   pio run -e ESP32-S3-N16R8-OLED -t upload
   ```
   *(Se quiser especificar a porta manualmente no Windows: adicione `--upload-port COM3`.)*

#### Personalizações rápidas

| O que mudar | Arquivo | Onde editar |
| :--- | :--- | :--- |
| Pinos `SDA` / `SCL` | [`src/drivers/devices/esp32S3Oled.h`](src/drivers/devices/esp32S3Oled.h) | Altere `#define SDA_PIN 8` e `#define SCL_PIN 15` |
| Rotação da tela (`180°` ↔ `0°`) | [`src/drivers/displays/ssd1306DisplayDriver.cpp`](src/drivers/displays/ssd1306DisplayDriver.cpp) | Troque `U8G2_R2` (180°) por `U8G2_R0` (0°) |
| Tempo de cada tela | [`src/drivers/displays/ssd1306DisplayDriver.cpp`](src/drivers/displays/ssd1306DisplayDriver.cpp) | Altere `SCREEN1_DURATION_MS` (`40000UL`) e `SCREEN2_DURATION_MS` (`10000UL`) |

> Atualizar o firmware pelo PlatformIO **não apaga** o Wi-Fi nem a carteira Bitcoin já salvos na placa.

---

## Configuração inicial (Carteira Bitcoin + Wi-Fi + Pool)

Assim que gravar, a tela OLED exibirá **`NERD MINER`** e depois **`SETUP MODE`**.

### 1. Criar ou copiar seu endereço público Bitcoin

> **Segurança:** **nunca** informe suas 12 ou 24 palavras-semente (*seed phrase*) no NerdMiner ou em qualquer site. Use apenas o **endereço público de recebimento** (`bc1q...`, `1...` ou `3...`).

Se ainda não tiver uma carteira própria:
1. Instale um app de carteira Bitcoin (ex.: **BlueWallet** no Android/iOS).
2. Crie uma nova carteira Bitcoin e anote as **12 palavras** em um papel seguro (sem tirar print).
3. Toque em **Receber** e copie o endereço público que começa com **`bc1q...`**.

### 2. Conectar no Wi-Fi de configuração do NerdMiner

> O ESP32-S3 conecta apenas em redes Wi-Fi **2.4 GHz** (não enxerga 5 GHz).

1. No celular, conecte na rede Wi-Fi:
   - **Rede:** `NerdMinerAP`
   - **Senha:** `MineYourCoins`
2. O portal cativo costuma abrir sozinho. Se não abrir, acesse no navegador: **`http://192.168.4.1`**.
3. Toque em **Configure WiFi** e preencha:

| Campo | Valor recomendado |
| :--- | :--- |
| **SSID** | Nome do seu Wi-Fi **2.4 GHz** |
| **Password** | Senha do seu Wi-Fi |
| **Pool URL** | `pool.nerdminers.org` |
| **Pool Port** | `3333` |
| **Pool Password** | `x` |
| **Your BTC address** | Seu endereço `bc1q...` *(opcional: adicione `.esp32` no final para identificar o aparelho)* |
| **TimeZone from UTC** | `-3` (horário de Brasília) |
| **Save mining statistics** | Marque se quiser manter as estatísticas salvas ao desligar |

4. Clique em **Save**. O ESP32-S3 vai reiniciar, conectar ao Wi-Fi e começar a minerar!

> **Por que `pool.nerdminers.org:3333`?** Pools genéricas como `public-pool.io` costumam rejeitar a dificuldade baixa gerada por placas ESP32. A `pool.nerdminers.org` foi feita especialmente para NerdMiners.

### 3. Uso no dia a dia

- **Acompanhar pela web:** acesse [pool.nerdminers.org](https://pool.nerdminers.org) e busque pelo seu endereço `bc1q...` (sem o sufixo `.esp32`).
- **Botão `BOOT` na placa:**
  - **1 clique curto:** alterna imediatamente entre Tela 1 e Tela 2.
  - **Segurar por 5 segundos:** reseta a configuração e reabre o Wi-Fi `NerdMinerAP`.
- **Alimentação:** depois de configurado, pode ligar o ESP32-S3 em qualquer carregador USB 5V de celular.

---

## Arquivos modificados/adicionados nesta adaptação

- [`platformio.ini`](platformio.ini) — novo ambiente `[env:ESP32-S3-N16R8-OLED]`
- [`src/drivers/devices/device.h`](src/drivers/devices/device.h) — registro da macro `ESP32_S3_OLED`
- [`src/drivers/devices/esp32S3Oled.h`](src/drivers/devices/esp32S3Oled.h) — definição de pinos (`SDA_PIN 8`, `SCL_PIN 15`, `PIN_BUTTON_1 0`) e driver `OLED_SSD1306_128X64_DISPLAY`
- [`src/drivers/displays/ssd1306DisplayDriver.cpp`](src/drivers/displays/ssd1306DisplayDriver.cpp) — driver `SW_I2C`, rotação `180°` (`U8G2_R2`) e alternância automática `40s / 10s`
- [`bin/ESP32-S3-N16R8-OLED/`](bin/ESP32-S3-N16R8-OLED/) — binários compilados prontos (`factory_0x0000.bin` e `firmware_0x10000.bin`)
- [`docs/index.html`](docs/index.html) — página interativa **"Bitcoin para Leigos"** com trilha técnica **"Para se aprofundar"** (pronta para GitHub Pages)
- [`README_ORIGINAL.md`](README_ORIGINAL.md) — README original do repositório base

---

## Créditos

- Baseado em [BitMaker-hub/NerdMiner_v2](https://github.com/BitMaker-hub/NerdMiner_v2) e no projeto original [valerio-vaccaro/HAN](https://github.com/valerio-vaccaro/HAN).
- Adaptação para ESP32-S3 N16R8 + OLED SSD1306, guia em português e [planejador de caixa de papelão](https://sites.google.com/view/nerdminer-caixa-de-papelao/full-page-embed) por [henriqueperesdesouza](https://github.com/henriqueperesdesouza).
