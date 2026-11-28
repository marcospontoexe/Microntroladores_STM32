# Microcontroladores STM32: periféricos na NUCLEO-F401RE

Cinco projetos em C que exploram os periféricos básicos de um microcontrolador ARM Cortex-M4: GPIO, interrupção externa, timer, PWM e UART. Todos rodam na placa NUCLEO-F401RE e usam a biblioteca HAL da STMicroelectronics no STM32CubeIDE. Este README apresenta cada projeto, mostra como compilá-lo e gravá-lo na placa e traz uma parte teórica sobre o Cortex-M4 e o STM32F4 que explica as configurações usadas no código.

## Índice

- [Visão geral](#visão-geral)
- [Os projetos](#os-projetos)
  - [blink_led: GPIO por polling](#blink_led-gpio-por-polling)
  - [interrup_externa: interrupção externa](#interrup_externa-interrupção-externa)
  - [Timer: interrupção periódica do TIM3](#timer-interrupção-periódica-do-tim3)
  - [pwm: sinal PWM no TIM4](#pwm-sinal-pwm-no-tim4)
  - [Uart: texto pela serial](#uart-texto-pela-serial)
- [Como o código é organizado](#como-o-código-é-organizado)
- [Como compilar e gravar](#como-compilar-e-gravar)
  - [Pré-requisitos](#pré-requisitos)
  - [Passo a passo](#passo-a-passo)
  - [Como verificar se deu certo](#como-verificar-se-deu-certo)
  - [Erros comuns](#erros-comuns)
- [Teoria: ARM Cortex-M4 e STM32F4](#teoria-arm-cortex-m4-e-stm32f4)
  - [O núcleo Cortex-M4F](#o-núcleo-cortex-m4f)
  - [Mapa de memória e sequência de boot](#mapa-de-memória-e-sequência-de-boot)
  - [Árvore de clocks](#árvore-de-clocks)
  - [Interrupções: NVIC e EXTI](#interrupções-nvic-e-exti)
  - [Timers e PWM](#timers-e-pwm)
  - [UART e baud rate](#uart-e-baud-rate)
  - [GPIO](#gpio)
  - [HAL, LL e registradores](#hal-ll-e-registradores)
- [Limitações conhecidas](#limitações-conhecidas)
- [Referências](#referências)

## Visão geral

O repositório reúne exercícios feitos para aprender a programar microcontroladores STM32. Cada pasta é um projeto completo e independente do STM32CubeIDE, com o próprio código, a própria cópia das bibliotecas da ST e a configuração de pinos e clocks.

O hardware é a placa de desenvolvimento **NUCLEO-F401RE**, da ST. Ela traz:

- o microcontrolador STM32F401RET6, com núcleo Cortex-M4 e FPU, até 84 MHz, 512 KB de flash e 96 KB de RAM;
- um ST-LINK/V2-1 embutido, que grava e depura o microcontrolador pela USB e cria uma porta serial virtual no computador;
- o LED verde LD2, no pino PA5, e o botão azul B1, no pino PC13.

O software usado foi o STM32CubeIDE (o caminho do workspace indica a versão 1.15.0), com o STM32CubeMX 6.11.0 embutido, o pacote STM32Cube FW_F4 V1.28.0 e o compilador GNU Tools for STM32 12.3. O código é C (padrão `gnu11`).

Os projetos cobrem o que se espera de quem começa a trabalhar com firmware: configurar a árvore de clocks e o PLL, ler e escrever pinos, tratar interrupções pelo NVIC, calcular prescaler e período de timers, gerar PWM e transmitir dados pela UART. A seção [Teoria](#teoria-arm-cortex-m4-e-stm32f4) explica o que está por trás de cada configuração.

## Os projetos

| Projeto | Conceito | O que acontece na placa |
| --- | --- | --- |
| [blink_led](blink_led/) | Leitura de pino por polling | O LD2 troca de estado cada vez que o B1 é apertado e solto |
| [interrup_externa](interrup_externa/) | Interrupção externa (EXTI) | O mesmo comportamento, mas tratado por interrupção |
| [Timer](Timer/) | Interrupção periódica de timer | O LD2 troca de estado a cada 1 s, sem nenhum código no loop principal |
| [pwm](pwm/) | Geração de PWM por hardware | O pino PB6 gera um PWM de 10 kHz cujo duty cycle sobe de 0 a 99 % em cerca de 2 s e recomeça |
| [Uart](Uart/) | Comunicação serial assíncrona | A placa envia `Valor: 325614` pela USART1 a cada segundo, mais ou menos |

Os valores de tempo e frequência da tabela são calculados nas seções de cada projeto, logo abaixo.

### blink_led: GPIO por polling

O programa fica num loop infinito perguntando ao pino PC13 se o botão foi apertado. Isso se chama polling: a CPU passa o tempo todo lendo o pino, mesmo quando nada acontece. O botão B1 da Nucleo é ativo em nível baixo, ou seja, o pino lê 0 com o botão apertado. Por isso o teste usa `!HAL_GPIO_ReadPin(...)`.

```c
if(!HAL_GPIO_ReadPin(GPIOC, B1_Pin)){
    while(!HAL_GPIO_ReadPin(GPIOC, B1_Pin)){}
    HAL_GPIO_TogglePin(GPIOA, Ld2_Pin);  //muda o estado do pino PA5 (Ld2)
}
```

O `while` vazio espera o botão ser solto, e só então o LED muda de estado. Sem essa espera, o LED trocaria milhares de vezes enquanto o dedo estivesse no botão. O clock é o oscilador interno HSI, de 16 MHz. Código em [blink_led/Core/Src/main.c](blink_led/Core/Src/main.c).

### interrup_externa: interrupção externa

O comportamento é o mesmo do `blink_led`, mas quem avisa que o botão mudou é o hardware. O pino PC13 está ligado à linha 13 do controlador de interrupções externas (EXTI), configurada para disparar na borda de subida. Como o botão é ativo em nível baixo, a borda de subida acontece quando ele é solto. A interrupção chega ao processador como `EXTI15_10_IRQn`, e a HAL acaba chamando esta função:

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)  // função chamada pela interrupção externa
{
    //HAL_Delay(500);  // proteção de debaunce
    HAL_GPIO_TogglePin(GPIOA, Ld2_Pin);
}
```

O loop principal fica vazio: a CPU não gasta nada esperando o botão. O `HAL_Delay(500)` comentado travaria a placa se fosse ativado, e a seção [Interrupções: NVIC e EXTI](#interrupções-nvic-e-exti) explica por quê e mostra um debounce que funciona. Clock: HSI de 16 MHz. Código em [interrup_externa/Core/Src/main.c](interrup_externa/Core/Src/main.c).

### Timer: interrupção periódica do TIM3

Aqui o LED pisca sozinho, comandado pelo timer TIM3. O `main()` só liga o timer com a interrupção de update habilitada:

```c
HAL_TIM_Base_Start_IT(&htim3);
```

A cada estouro do contador, a HAL chama `HAL_TIM_PeriodElapsedCallback()`, que inverte o LD2.

O clock é o mais elaborado dos cinco projetos. O HSI de 16 MHz passa pelo PLL e chega a 64 MHz; o barramento AHB divide por 2 e o TIM3 recebe 32 MHz. A conta completa está em [Árvore de clocks](#árvore-de-clocks). Os valores do timer foram escolhidos para dar 1 s:

- o prescaler divide os 32 MHz por 32 000, então o contador avança a 32 000 000 ÷ 32 000 = 1000 Hz, um passo por milissegundo;
- o contador vai de 0 a 999 e volta a 0, então o evento de update acontece a cada 1000 passos, ou seja, a cada 1000 ms;
- pela fórmula completa, f = 32 000 000 Hz ÷ ((31999 + 1) × (999 + 1)) = 32 000 000 ÷ 32 000 000 = 1 Hz.

O LED troca de estado a cada 1 s, então um ciclo completo (aceso e apagado) leva 2 s. A precisão desse segundo depende do HSI, que a ST calibra em fábrica para ±1 % a 25 °C. Para um tempo mais exato, o clock teria de vir do HSE.

Fonte: [Timer/Timer.ioc](Timer/Timer.ioc) — clock do timer em `RCC.APB1TimFreq_Value` (32 MHz), `TIM3.Prescaler` (32000−1) e `TIM3.Period` (1000−1), aplicados na fórmula da seção [Timers e PWM](#timers-e-pwm).

Até novembro de 2026, o projeto usava PSC 5120−1 e ARR 34286−1, que davam uma interrupção a cada 5,49 s. Os valores mudaram para chegar ao intervalo de 1 s pretendido. **Essa mudança ainda não foi compilada nem testada na placa.**

### pwm: sinal PWM no TIM4

O canal 1 do TIM4 gera um sinal PWM (modulação por largura de pulso) no pino PB6, que é o pino D10 do conector Arduino da Nucleo. O loop muda o duty cycle (a fração do período em que o sinal fica em nível alto) de 1 em 1 ponto percentual, a cada 20 ms:

```c
HAL_TIM_PWM_Start(&htim4, TIM_CHANNEL_1);  //inicializa o timer
int dutyCicle = 0;

while (1)
{
    HAL_Delay(20);
    htim4.Instance->CCR1 = dutyCicle++;  // recebe o valor do duty cicle em porcentagem

    if(dutyCicle == 100){
        dutyCicle = 0;
    }
}
```

O clock do sistema é o HSE de 8 MHz, sem PLL, e o TIM4 recebe esses mesmos 8 MHz. Os números do sinal saem assim:

- frequência do PWM = 8 000 000 Hz ÷ ((7 + 1) × (99 + 1)) = 10 000 Hz, ou seja, um período de 100 µs;
- cada passo do contador dura 8 ÷ 8 MHz = 1 µs, então `CCR1 = 37` deixa a saída em nível alto por 37 µs de cada 100 µs. É por isso que o valor escrito em `CCR1` é o duty cycle em porcentagem;
- a rampa tem 100 passos (`CCR1` de 0 a 99). A `HAL_Delay()` soma 1 ms ao valor pedido, para garantir a espera mínima mesmo quando o milissegundo corrente já está no fim. Por isso cada `HAL_Delay(20)` dura entre 20 e 21 ms, e a rampa completa leva entre 2,0 e 2,1 s (100 × 20 ms a 100 × 21 ms).

Fonte: [pwm/pwm.ioc](pwm/pwm.ioc) — clock do timer em `RCC.APB1TimFreq_Value` (8 MHz), `TIM4.Prescaler` (8−1) e `TIM4.Period` (100−1); o passo de 20 ms vem do `HAL_Delay(20)` em [pwm/Core/Src/main.c](pwm/Core/Src/main.c), e o milissegundo extra, da implementação da `HAL_Delay()` em `pwm/Drivers/STM32F4xx_HAL_Driver/Src/stm32f4xx_hal.c`.

Para ver o efeito, ligue um LED com um resistor de 330 Ω entre o D10 e o GND (o brilho sobe e recomeça) ou ponha um osciloscópio no D10. O projeto também inicializa o TIM2 e a USART2, mas não os usa.

### Uart: texto pela serial

A placa envia o texto `Valor: 325614` pela USART1, a 9600 bps, no formato 8N1 (8 bits de dados, sem paridade, 1 bit de parada). O TX está no pino PA9 (D8 do conector Arduino) e o RX no PA10 (D2).

```c
int tamanho = snprintf(buffer, sizeof(buffer), "%04ld", (long)valor);  // converte o inteiro em texto e devolve quantos caracteres escreveu

HAL_UART_Transmit(&huart1, (uint8_t *)"Valor: ", 7, 200);  // envia "Valor: " pela UART, com timeout de 200 ms
HAL_UART_Transmit(&huart1, (uint8_t *)buffer, (uint16_t)tamanho, 200);  // envia o número
HAL_UART_Transmit(&huart1, (uint8_t *)"\r\n", 2, 200);  // pula uma linha
HAL_Delay(1000);  // espera cerca de 1 s antes de enviar de novo
```

A USART1 não passa pelo ST-LINK. A porta serial virtual que aparece no computador quando a Nucleo é ligada usa a USART2, nos pinos PA2 e PA3. Para ler a saída deste projeto, é preciso um conversor USB-serial de 3,3 V ligado ao D8 e ao GND.

Cada linha tem 15 bytes: 7 do texto `Valor:` com o espaço que vem depois, 6 do número e 2 do `\r\n`. No formato 8N1, cada byte ocupa 10 bits na linha, então uma linha leva 150 bits ÷ 9600 bps ≈ 15,6 ms para sair. Somado ao `HAL_Delay(1000)`, a placa envia uma linha a cada 1,02 s, aproximadamente.

Em novembro de 2026, o código deste projeto foi corrigido: o `sprintf` original não recebia o número a converter, o buffer de 6 bytes não comportava os 6 dígitos mais o terminador `\0`, faltava o `#include <stdio.h>` e parte do código estava fora dos blocos que o CubeMX preserva. **Essa correção ainda não foi compilada nem testada na placa.**

Fonte: [Uart/Uart.ioc](Uart/Uart.ioc) — `USART1.BaudRate` (9600) e pinos PA9/PA10; o tamanho da linha e o intervalo vêm do código em [Uart/Core/Src/main.c](Uart/Core/Src/main.c).

## Como o código é organizado

Boa parte do código de cada projeto é gerada por ferramenta. A configuração de cada um (pinos, clocks, timers, UART, prioridades de interrupção) fica num arquivo `.ioc`, editado na interface gráfica do STM32CubeMX, que vem embutido no STM32CubeIDE. A partir dele, o CubeMX gera o código de inicialização em C, e o programador escreve só a lógica da aplicação.

```mermaid
flowchart LR
    A["Arquivo .ioc"] --> B[STM32CubeMX]
    B --> C["Código gerado: main.c, msp.c, it.c, main.h"]
    D["Código do usuário (blocos USER CODE)"] --> C
    C --> E["Compilador arm-none-eabi-gcc"]
    F["HAL e CMSIS (pasta Drivers)"] --> E
    G["Startup e linker script"] --> E
    E --> H["Firmware .elf"]
    H --> I["ST-LINK (USB)"]
    I --> J[NUCLEO-F401RE]
```

Leia o diagrama da esquerda para a direita. O CubeMX transforma o `.ioc` em código C, e o código do usuário vive dentro desses mesmos arquivos. O compilador junta tudo com as bibliotecas da ST, o código de partida e o mapa de memória, e gera o firmware `.elf`, que o ST-LINK grava na placa.

Dentro de cada projeto, os arquivos ficam assim:

| Caminho | Conteúdo |
| --- | --- |
| `<projeto>.ioc` | Configuração do CubeMX: pinos, clocks, periféricos e interrupções |
| `Core/Src/main.c` | `main()`, `SystemClock_Config()`, as funções `MX_*_Init()` e os callbacks do usuário |
| `Core/Src/stm32f4xx_hal_msp.c` | Inicialização de baixo nível: liga o clock de cada periférico e configura a função alternativa dos pinos |
| `Core/Src/stm32f4xx_it.c` | Funções de tratamento de interrupção (`XXX_IRQHandler`) |
| `Core/Inc/main.h` | Nomes dos pinos definidos no `.ioc` (`B1_Pin`, `Ld2_Pin`...) |
| `Core/Startup/startup_stm32f401retx.s` | Tabela de vetores e código que roda antes do `main()` |
| `Drivers/` | Cópia da HAL e do CMSIS fornecida pela ST |
| `STM32F401RETX_FLASH.ld` | Linker script: onde cada parte do programa fica na memória |
| `<projeto> Debug.launch` | Configuração de gravação e depuração pelo ST-LINK |
| `Debug/` | Saída da última compilação (`.elf`, `.map`, `.list`, objetos) |

O CubeMX pode gerar o código de novo a qualquer momento, por exemplo depois de mudar um pino no `.ioc`. Nessa hora, ele apaga tudo o que estiver fora dos blocos marcados por comentários:

```c
/* USER CODE BEGIN 4 */
// código daqui é preservado
/* USER CODE END 4 */
```

Por isso a lógica de cada projeto fica dentro desses blocos, e os callbacks de interrupção ficam no bloco `USER CODE BEGIN 4` do `main.c`.

## Como compilar e gravar

Estes passos seguem a configuração que está versionada nos projetos. Eles não foram refeitos na revisão deste README, porque não havia STM32CubeIDE nem placa disponíveis.

### Pré-requisitos

- **STM32CubeIDE 1.15.0 ou mais novo**, para Windows, Linux ou macOS, baixado no site da ST. O instalador traz o compilador, o CubeMX e o driver do ST-LINK. Numa versão mais nova, ao abrir um `.ioc` o CubeMX pode oferecer a migração do projeto. Recuse se quiser manter os arquivos como estão no repositório.
- **Placa NUCLEO-F401RE** e um **cabo USB Mini-B** que transmita dados (alguns cabos só carregam).
- **Git**, para clonar o repositório (ou baixe o ZIP pelo GitHub).
- Para o `pwm`: um LED e um resistor de 330 Ω, ou um osciloscópio.
- Para o `Uart`: um conversor USB-serial de 3,3 V (com chip CP2102, CH340 ou FT232, por exemplo) e um programa de terminal serial, como o PuTTY.

### Passo a passo

1. Clone o repositório:

   ```bash
   git clone https://github.com/marcospontoexe/Microntroladores_STM32.git
   ```

2. Abra o STM32CubeIDE. Ele pede uma pasta de workspace, onde guarda as próprias configurações. Escolha uma pasta vazia fora do repositório, por exemplo `C:\stm32-workspace`.
3. Importe os projetos. Vá em *File > Import... > General > Existing Projects into Workspace* e clique em *Next*. Em *Select root directory*, aponte para a pasta do repositório clonado. A lista deve mostrar os cinco projetos: `blink_led`, `interrup_externa`, `pwm`, `Timer` e `Uart`. Deixe *Copy projects into workspace* desmarcado, para compilar os arquivos do próprio repositório, e clique em *Finish*.
4. Compile um projeto. Selecione-o no *Project Explorer* e use *Project > Build Project*. No console deve aparecer a linha `arm-none-eabi-size <projeto>.elf` seguida de uma tabela com as colunas `text`, `data` e `bss` (o tamanho do programa), e a compilação termina sem erros. A IDE regenera os makefiles da pasta `Debug/`, que está versionada, então o Git vai mostrar esses arquivos como alterados. Isso é esperado.
5. Ligue a placa ao computador pelo cabo USB. O computador deve reconhecer o ST-LINK e mostrar uma unidade de disco chamada `NODE_F401RE`.
6. Grave e rode o programa. Clique com o botão direito no projeto e escolha *Run As > STM32 C/C++ Application*. Se a IDE abrir a janela de configuração, confirme com *OK*: ela usa o arquivo `<projeto> Debug.launch` versionado (ST-LINK GDB server, interface SWD, conexão sob reset). Se pedir para atualizar o firmware do ST-LINK, aceite. No console deve aparecer `Download verified successfully`, e o programa começa a rodar na placa.

Para depurar em vez de só gravar, use *Debug As > STM32 C/C++ Application*. A execução para no início do `main()`, e o botão *Resume* (F8) continua.

### Como verificar se deu certo

| Projeto | O que fazer | O que deve acontecer |
| --- | --- | --- |
| `blink_led` | Apertar e soltar o botão azul B1 | O LED verde LD2 troca de estado ao soltar o botão |
| `interrup_externa` | Apertar e soltar o B1 | O LD2 troca de estado ao soltar o botão |
| `Timer` | Só observar | O LD2 troca de estado a cada 1 s: fica 1 s aceso e 1 s apagado |
| `pwm` | Ligar o LED com resistor entre D10 e GND | O brilho sobe do apagado ao máximo em cerca de 2 s e recomeça; no osciloscópio, 10 kHz com largura de pulso crescente |
| `Uart` | Ligar o RX do conversor no D8 e o GND no GND, e abrir o terminal a 9600 bps, 8N1 | O terminal mostra `Valor: 325614` cerca de uma vez por segundo |

### Erros comuns

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| No `pwm` ou no `Uart`, nada acontece; na depuração, a execução está presa em `Error_Handler()` | O HSE está em modo cristal, mas na Nucleo o clock de 8 MHz vem do ST-LINK como sinal pronto (veja [Árvore de clocks](#árvore-de-clocks)) | No `.ioc`, em *RCC > High Speed Clock (HSE)*, escolha *BYPASS Clock Source* e gere o código de novo (*Project > Generate Code*) |
| O LED troca de estado duas vezes, ou às vezes não troca | Repique (bounce) do botão: o contato mecânico abre e fecha várias vezes em poucos milissegundos | Normal nestes projetos, que não filtram o repique; a seção [Interrupções: NVIC e EXTI](#interrupções-nvic-e-exti) mostra como filtrar |
| O terminal do `Uart` não mostra nada | O terminal está na porta do ST-LINK (USART2), ou o TX da placa não está ligado ao RX do conversor | Abra a porta do conversor USB-serial e ligue D8 (TX da placa) ao RX do conversor, com GND em comum |
| O terminal do `Uart` mostra caracteres estranhos | Velocidade errada no terminal | Configure 9600 bps, 8 bits, sem paridade, 1 bit de parada |
| A IDE diz que não encontrou o ST-LINK | Cabo só de carga, ou driver do ST-LINK não instalado | Troque o cabo; reinstale o driver que vem com o STM32CubeIDE |

## Teoria: ARM Cortex-M4 e STM32F4

Cada tópico abaixo aponta onde aparece no código do repositório. Os números e limites citados vêm do manual de referência RM0368 e da biblioteca HAL incluída nos projetos, salvo indicação.

### O núcleo Cortex-M4F

A ARM projeta o núcleo Cortex-M4 e licencia o projeto a fabricantes como a ST, que acrescentam memória e periféricos em volta. Essa divisão importa na prática. Tudo o que é do núcleo (interrupções, SysTick, modos de execução, pilha) funciona igual em qualquer Cortex-M4, seja de que fabricante for. Já os periféricos (GPIO, timers, USART) são da ST e mudam de um fabricante para outro.

As características do núcleo que afetam o código:

- **Conjunto de instruções.** É a arquitetura ARMv7E-M, que só executa Thumb-2: instruções de 16 e 32 bits misturadas, para o código ficar compacto. O pipeline tem 3 estágios.
- **Matemática inteira.** Há divisão em hardware (de 2 a 12 ciclos) e multiplicação com acumulação (MAC) de 32 bits em um ciclo. As instruções DSP processam dois valores de 16 bits, ou quatro de 8 bits, por instrução, úteis em filtros digitais.
- **Ponto flutuante.** A FPU é de precisão simples (FPv4-SP-D16, com 32 registradores de 32 bits). Os projetos compilam com `-mfpu=fpv4-sp-d16 -mfloat-abi=hard`, então variáveis `float` vão direto para os registradores da FPU. O tipo `double` não tem hardware e vira uma rotina de software bem mais lenta. Em firmware, prefira `float` e literais com sufixo `f` (`0.5f` em vez de `0.5`). A FPU começa desligada após o reset: quem a liga é a `SystemInit()`, em [system_stm32f4xx.c](Timer/Core/Src/system_stm32f4xx.c), escrevendo no registrador `CPACR` antes do `main()`.
- **Registradores e pilhas.** São 13 registradores de uso geral (R0 a R12), o ponteiro de pilha SP (R13), o link register LR (R14), o contador de programa PC (R15) e o registrador de estado xPSR. Existem dois ponteiros de pilha: o MSP, usado depois do reset e sempre durante interrupções, e o PSP, que sistemas operacionais de tempo real dão a cada tarefa. Os projetos daqui não têm sistema operacional (são bare-metal) e usam só o MSP.
- **Modos de execução.** O modo Thread roda o código normal, a partir do `main()`. O modo Handler roda o tratamento de exceções e interrupções.

### Mapa de memória e sequência de boot

O Cortex-M enxerga 4 GB de endereços, e a ARM define para que serve cada faixa. A ST encaixa as memórias e os periféricos do chip nessas faixas:

| Endereço inicial | O que há ali no STM32F401RE |
| --- | --- |
| `0x0000 0000` | Espelho da memória escolhida pelo pino BOOT0. Na Nucleo, com BOOT0 em 0, é a flash |
| `0x0800 0000` | Flash de 512 KB: código, constantes e os valores iniciais das variáveis |
| `0x2000 0000` | SRAM de 96 KB: variáveis, heap e pilha |
| `0x4000 0000` | Registradores dos periféricos da ST (barramentos APB1, APB2, AHB1...) |
| `0xE000 0000` | Periféricos internos do núcleo: NVIC, SysTick e o bloco de controle do sistema (SCB) |

Fonte: tamanhos e endereços da flash e da RAM em `MEMORY` do [STM32F401RETX_FLASH.ld](Timer/STM32F401RETX_FLASH.ld); demais faixas no mapa de memória do RM0368.

Os periféricos são mapeados em memória: configurar um periférico é ler e escrever em endereços fixos. Quando o código faz `GPIOA->ODR`, o compilador gera um acesso ao registrador ODR do GPIOA, cujo bloco começa em `0x4002 0000`. As structs com o layout de cada periférico estão no cabeçalho `stm32f401xe.h`, do CMSIS.

O que acontece entre ligar a placa e chegar ao `main()`:

1. O núcleo lê a palavra no endereço `0x0000 0000` e a usa como valor inicial do SP. Depois lê a palavra em `0x0000 0004` e salta para ela. Essas duas palavras são o começo da tabela de vetores, que o linker script põe no início da flash (seção `.isr_vector`). A segunda é o endereço do `Reset_Handler`.
2. O `Reset_Handler`, em [startup_stm32f401retx.s](Timer/Core/Startup/startup_stm32f401retx.s), aponta o SP para `_estack` (o topo da RAM) e chama a `SystemInit()`, que liga a FPU.
3. Ele copia a seção `.data` da flash para a RAM. São as variáveis globais com valor inicial: o valor fica gravado na flash, mas a variável precisa estar na RAM para poder mudar.
4. Ele zera a seção `.bss`, que guarda as globais sem valor inicial. A linguagem C garante que elas começam em zero, e é este passo que cumpre a garantia.
5. Ele chama `__libc_init_array` (inicialização da biblioteca C) e, por fim, o `main()`.

Até o `main()` chamar a `SystemClock_Config()`, o chip roda com o HSI de 16 MHz, que é o clock padrão após o reset.

O linker script reserva pelo menos 0x200 bytes (512 B) de heap e 0x400 bytes (1 KB) de pilha (`_Min_Heap_Size` e `_Min_Stack_Size`, valores definidos no `.ioc`). Isso é só uma verificação feita no link: se a RAM não tiver esse espaço livre, o link falha. Em execução, nada impede a pilha de crescer além de 1 KB e sobrescrever variáveis sem nenhum aviso. Cada projeto tem também um `STM32F401RETX_RAM.ld`, que roda o programa inteiro da RAM. Os projetos usam o de flash.

### Árvore de clocks

Um STM32 tem várias fontes de clock, e o programa escolhe qual alimenta a CPU e os barramentos:

- **HSI**: oscilador RC interno de 16 MHz. Não precisa de componente externo, mas varia com a temperatura (a ST calibra em fábrica para ±1 % a 25 °C).
- **HSE**: clock externo, de 4 a 26 MHz no F401, mais preciso que o HSI.
- **PLL**: multiplica o HSI ou o HSE para chegar a frequências altas.
- **LSI** (32 kHz, interno) e **LSE** (32,768 kHz, cristal externo): usados pelo relógio de tempo real e pelo watchdog.

O PLL funciona em três etapas. Primeiro divide a entrada por M, depois multiplica por N num oscilador controlado por tensão (VCO) e por fim divide por P para gerar o clock do sistema:

- f_VCO = f_entrada × N ÷ M;
- SYSCLK = f_VCO ÷ P, com P igual a 2, 4, 6 ou 8.

Uma quarta saída, f_VCO ÷ Q, alimenta a USB e o SDIO. A HAL aceita M de 2 a 63 e N de 50 a 432 (macros `IS_RCC_PLLM_VALUE` e `IS_RCC_PLLN_VALUE` em `stm32f4xx_hal_rcc.h` e `stm32f4xx_hal_rcc_ex.h`). O RM0368 recomenda que a entrada do VCO (f_entrada ÷ M) seja de 2 MHz, para reduzir o jitter. O projeto `Timer` segue essa recomendação:

- entrada do VCO = 16 MHz (HSI) ÷ 8 (M) = 2 MHz;
- f_VCO = 2 MHz × 64 (N) = 128 MHz;
- SYSCLK = 128 MHz ÷ 2 (P) = 64 MHz;
- HCLK = 64 MHz ÷ 2 (divisor do AHB) = 32 MHz.

Do clock do sistema derivam os barramentos. No F401, o AHB (HCLK) e o APB2 vão até 84 MHz, e o APB1 até 42 MHz. Os timers têm uma regra própria: quando o divisor do seu barramento APB é 1, o timer recebe o mesmo clock do barramento; quando o divisor é maior que 1, o timer recebe o dobro. O `blink_led` mostra a regra em ação: o APB1 está dividido por 2 e fica em 8 MHz, mas os timers do APB1 recebem 16 MHz.

A flash é mais lenta que a CPU. Acima de certa frequência, a CPU precisa esperar ciclos extras (wait states) a cada leitura. Com alimentação entre 2,7 e 3,6 V, como na Nucleo, o RM0368 pede 0 wait state até 30 MHz, 1 até 60 MHz e 2 até 84 MHz. A `HAL_RCC_ClockConfig()` recebe esse valor (`FLASH_LATENCY_x`) e ajusta a latência na ordem certa: antes de subir a frequência, ou depois de baixá-la.

Esta tabela resume o clock de cada projeto:

| Projeto | Fonte | SYSCLK | HCLK | APB1 | Clock dos timers do APB1 | Latência da flash |
| --- | --- | --- | --- | --- | --- | --- |
| `blink_led` | HSI | 16 MHz | 16 MHz | 8 MHz | 16 MHz | 0 |
| `interrup_externa` | HSI | 16 MHz | 16 MHz | 8 MHz | 16 MHz | 0 |
| `Timer` | HSI + PLL | 64 MHz | 32 MHz | 32 MHz | 32 MHz | 1 |
| `pwm` | HSE | 8 MHz | 8 MHz | 8 MHz | 8 MHz | 0 |
| `Uart` | HSE | 8 MHz | 8 MHz | 8 MHz | 8 MHz | 0 |

Fonte: `.ioc` de cada projeto (`RCC.SYSCLKFreq_VALUE`, `RCC.HCLKFreq_Value`, `RCC.APB1Freq_Value` e `RCC.APB1TimFreq_Value`) e o argumento `FLASH_LATENCY_x` da `SystemClock_Config()` em cada `main.c`.

Na Nucleo, o HSE não vem de um cristal. O ST-LINK gera um sinal de 8 MHz pronto (pela saída MCO do seu próprio microcontrolador) e o entrega ao pino PH0. Para um sinal pronto, o HSE deve ficar em modo bypass, que desliga o amplificador do oscilador. É o padrão da placa no CubeMX (`HSE-External-Clock-Source` no `blink_led.ioc`). O `pwm` e o `Uart` usam o modo cristal (`RCC_HSE_ON`). Se a `HAL_RCC_OscConfig()` falhar nesses projetos, essa é a primeira coisa a verificar.

### Interrupções: NVIC e EXTI

Uma interrupção faz a CPU parar o que está fazendo, executar uma função de tratamento (a ISR, *interrupt service routine*) e voltar ao ponto onde parou. No Cortex-M, quem decide qual interrupção atender e em que ordem é o NVIC (*Nested Vectored Interrupt Controller*), que faz parte do núcleo.

O diagrama mostra o caminho de uma interrupção no projeto `interrup_externa`:

```mermaid
sequenceDiagram
    participant B as Botão B1 (PC13)
    participant X as EXTI
    participant N as NVIC
    participant C as CPU
    participant H as HAL
    participant U as Callback no main.c
    B->>X: borda de subida (botão solto)
    X->>N: pede a interrupção EXTI15_10
    N->>C: interrompe o loop principal
    C->>C: empilha R0-R3, R12, LR, PC e xPSR
    C->>H: EXTI15_10_IRQHandler() chama HAL_GPIO_EXTI_IRQHandler(B1_Pin)
    H->>H: limpa o bit pendente da linha 13
    H->>U: HAL_GPIO_EXTI_Callback(B1_Pin)
    U->>U: inverte o LD2
    U-->>C: retorna
    C->>C: desempilha e volta ao loop
```

Leia de cima para baixo: cada seta é um passo no tempo. O hardware (EXTI, NVIC e CPU) faz tudo até a primeira função em C. A partir daí, a HAL limpa o pedido e chama o callback do usuário.

**Tabela de vetores e handlers fracos.** A tabela de vetores é um vetor de endereços de função, um por interrupção, definido no arquivo de startup. Cada handler (`EXTI15_10_IRQHandler`, `TIM3_IRQHandler`...) é declarado como símbolo fraco (*weak*) apontando para o `Default_Handler`, que é um loop infinito. Se o código define uma função com o mesmo nome, o linker usa essa função no lugar. Isso tem uma armadilha: um handler com o nome digitado errado compila sem erro, mas a interrupção cai no `Default_Handler` e o programa congela.

**Entrada e saída em hardware.** Ao aceitar uma interrupção, o próprio núcleo empilha 8 registradores (R0 a R3, R12, LR, PC e xPSR). São justamente os registradores que, pela convenção de chamada da ARM (AAPCS), uma função C pode alterar livremente. Por isso uma ISR no Cortex-M é uma função C comum, sem nenhuma palavra-chave especial. A entrada leva 12 ciclos, com memória sem wait states. Quando uma interrupção termina e outra está pendente, o núcleo emenda as duas sem desempilhar e empilhar de novo (*tail-chaining*, 6 ciclos). Os registradores da FPU só são salvos se a ISR usar a FPU (*lazy stacking*).

**Prioridades.** O STM32F4 implementa 4 bits de prioridade por interrupção (`__NVIC_PRIO_BITS = 4` em `stm32f401xe.h`): são 16 níveis, e número menor significa prioridade maior. O agrupamento divide esses 4 bits em duas partes. A prioridade de preempção decide se uma interrupção pode interromper outra que já está rodando. A subprioridade só desempata pedidos simultâneos. Com `NVIC_PRIORITYGROUP_4`, os 4 bits são de preempção e as interrupções podem se aninhar. Com `NVIC_PRIORITYGROUP_0`, os 4 bits são de subprioridade e nenhuma interrupção interrompe outra.

Os cinco projetos usam `NVIC_PRIORITYGROUP_0` (definido na `HAL_MspInit()`, em `stm32f4xx_hal_msp.c`) e prioridade 0 em tudo, inclusive no SysTick (`TICK_INT_PRIORITY = 0` em `stm32f4xx_hal_conf.h`). O SysTick é a interrupção de 1 ms que incrementa o contador de tempo da HAL. Enquanto o callback do botão roda, o SysTick não consegue interromper, e o contador para. Por isso o `HAL_Delay(500)` comentado no `interrup_externa` travaria a placa: ele espera o contador avançar 501 ms, e o contador nunca avança. A regra geral é nunca esperar dentro de uma ISR.

**Debounce sem esperar.** O jeito correto de filtrar o repique do botão é anotar o instante da última borda aceita e ignorar as bordas que chegam logo depois. O exemplo abaixo não está no repositório e não foi testado na placa:

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
  static uint32_t ultima_borda = 0;  // instante da última borda aceita, em ms
  uint32_t agora = HAL_GetTick();  // só lê o contador do SysTick, não espera

  if (GPIO_Pin == B1_Pin && (agora - ultima_borda) > 50)  // ignora bordas a menos de 50 ms da anterior
  {
    ultima_borda = agora;
    HAL_GPIO_TogglePin(Ld2_GPIO_Port, Ld2_Pin);
  }
}
```

A subtração `agora - ultima_borda` com `uint32_t` continua correta mesmo quando o contador dá a volta, depois de cerca de 49 dias.

**EXTI.** O controlador de interrupções externas tem 16 linhas para os pinos de GPIO. A linha *n* atende o pino *n* de uma única porta, escolhida no registrador `SYSCFG_EXTICR`. Por isso PA13 e PC13 não podem gerar interrupção ao mesmo tempo. As linhas 0 a 4 têm vetores próprios. As linhas 5 a 9 dividem o vetor `EXTI9_5_IRQn`, e as linhas 10 a 15 dividem o `EXTI15_10_IRQn`, usado pelo B1. Como várias linhas chegam ao mesmo handler, o callback recebe o número do pino (`GPIO_Pin`) para saber qual delas disparou. A `HAL_GPIO_EXTI_IRQHandler()` limpa o bit pendente da linha antes de chamar o callback. Sem essa limpeza, a interrupção dispararia de novo assim que a ISR terminasse, para sempre.

Mais duas regras valem para qualquer ISR. Variáveis compartilhadas entre uma ISR e o loop principal devem ser `volatile`, para o compilador não guardar uma cópia em registrador e deixar de ver a mudança. E a ISR deve ser curta: marcar um evento e deixar o trabalho pesado para o loop principal.

### Timers e PWM

O STM32F401 tem três tipos de timer:

- o TIM1, avançado, de 16 bits, no APB2, com saídas complementares e tempo morto para controle de motores;
- o TIM2 e o TIM5, de uso geral, de 32 bits, no APB1;
- o TIM3 e o TIM4, de uso geral, de 16 bits, no APB1, e o TIM9, o TIM10 e o TIM11, de 16 bits, no APB2.

O `pwm` deixa ver a diferença de largura: o TIM2 está configurado com período 4294967295, que é 2³² − 1.

**Base de tempo.** O prescaler (PSC) divide o clock do timer. O contador (CNT) conta de 0 até o valor de auto-reload (ARR) e volta a 0. Na volta, o timer gera um evento de update, liga o flag UIF e, se a interrupção de update estiver habilitada, chama a ISR. É esse evento que o projeto `Timer` usa. A frequência dos eventos é:

f_update = f_timer ÷ ((PSC + 1) × (ARR + 1))

Os registradores guardam o valor menos 1, porque o contador começa em 0. Por isso o CubeMX mostra os campos como `32000-1` e `1000-1`. Há muitas combinações de PSC e ARR para o mesmo intervalo, e num timer de 16 bits cada um vai até 65535. No projeto `Timer`, para ter 1 s com o timer a 32 MHz, é preciso (PSC + 1) × (ARR + 1) = 32 000 000. A solução usada é PSC = 31999 e ARR = 999, porque 32 000 000 ÷ (32000 × 1000) = 1 Hz. PSC = 3199 e ARR = 9999 dariam o mesmo 1 s, com o contador avançando a cada 0,1 ms. A escolha do projeto deixa o contador em milissegundos, o que facilita ler o `CNT` na depuração.

**Registradores sombra.** O ARR e os registradores de comparação têm uma cópia sombra. Com o preload ligado, um novo valor escrito pelo programa só vale a partir do próximo evento de update, e assim nenhum período sai pela metade. O `Timer` liga o preload do ARR (`AutoReloadPreload = ENABLE` no `.ioc`). No `pwm`, a `HAL_TIM_PWM_ConfigChannel()` liga o preload do canal (bit `OC1PE`), então cada nova escrita em `CCR1` só vale no período seguinte e o sinal nunca tem um pulso cortado.

**PWM.** No modo PWM 1, contando para cima, a saída fica em nível alto enquanto CNT < CCR e em nível baixo no resto do período. Então:

- duty cycle = CCR ÷ (ARR + 1);
- resolução = ARR + 1 passos.

Frequência e resolução disputam o mesmo clock, porque f_PWM × passos = f_timer ÷ (PSC + 1). Com os 8 MHz do `pwm`, a escolha foi 10 kHz com 100 passos (PSC = 7). Com PSC = 0, daria para ter 80 kHz com os mesmos 100 passos (8 000 000 ÷ 100) ou 10 kHz com 800 passos (8 000 000 ÷ 800). Além de controlar o brilho de LEDs, o PWM comanda motores por ponte H e servos (50 Hz, pulso de 1 a 2 ms), e vira uma tensão analógica quando passa por um filtro RC.

### UART e baud rate

A UART envia bytes sem um fio de clock. Por isso transmissor e receptor combinam a velocidade antes (o baud rate). A linha fica em nível alto quando está parada. Cada byte começa com um bit de início (nível baixo), segue com os 8 bits de dados, do menos significativo para o mais significativo, e termina com o bit de parada (nível alto). No formato 8N1, cada byte custa 10 bits: a 9600 bps, são 960 bytes por segundo.

**Sobreamostragem.** Com sobreamostragem de 16 (`UART_OVERSAMPLING_16`, usada nos projetos), o receptor amostra cada bit 16 vezes e decide o valor pela maioria das amostras 8, 9 e 10, do meio do bit. Isso dá tolerância a ruído e a pequenas diferenças de clock entre os dois lados.

**Gerador de baud rate.** O baud rate sai do clock do barramento: a USART1 fica no APB2, e a USART2 no APB1. O divisor é:

USARTDIV = f_PCLK ÷ (16 × baud rate)

O registrador `BRR` guarda a parte inteira do divisor (mantissa) e a parte fracionária em dezesseis avos. No `Uart`, com PCLK2 de 8 MHz:

- USARTDIV ideal = 8 000 000 ÷ (16 × 9600) = 52,083;
- a HAL arredonda a fração para dezesseis avos (macro `UART_BRR_SAMPLING16` em `stm32f4xx_hal_uart.h`): 0,083 × 16 = 1,33, que vira 1, e o divisor fica 52 + 1/16 = 52,0625;
- baud rate real = 8 000 000 ÷ (16 × 52,0625) ≈ 9603,8 bps;
- erro = (9603,8 − 9600) ÷ 9600 ≈ 0,04 %, bem dentro do que o receptor tolera (as tabelas de tolerância estão no RM0368).

Fonte: [Uart/Uart.ioc](Uart/Uart.ioc) — `RCC.APB2Freq_Value` (8 MHz) e `USART1.BaudRate` (9600); o arredondamento segue a macro `UART_BRR_SAMPLING16` da HAL.

**Formas de transmitir.** O `HAL_UART_Transmit()` usado no projeto é bloqueante: a CPU fica parada até o último byte sair, cerca de 15,6 ms por linha. A HAL tem mais duas formas. Com interrupção (`HAL_UART_Transmit_IT()`), a USART interrompe a CPU a cada byte, a HAL entrega o próximo, e o callback `HAL_UART_TxCpltCallback()` é chamado quando tudo saiu. Com DMA (`HAL_UART_Transmit_DMA()`), o controlador de DMA copia os bytes sozinho e a CPU só é avisada no fim. Nas duas, o buffer precisa continuar válido até a transmissão terminar, então não pode ser uma variável local de uma função que já retornou.

**printf e float.** Os projetos ligam com a newlib-nano (`--specs=nano.specs`), uma versão reduzida da biblioteca C. Nela, `printf`, `sprintf` e `snprintf` não formatam `float` por padrão. Para isso, é preciso acrescentar a opção `-u _printf_float` ao linker, ao custo de alguns KB de flash.

### GPIO

Cada pino é configurado por um conjunto de registradores da sua porta:

- `MODER`: entrada, saída, função alternativa ou analógico;
- `OTYPER`: saída push-pull (força nível alto e baixo) ou open-drain (só força o nível baixo);
- `OSPEEDR`: velocidade da borda. Bordas mais lentas geram menos interferência, por isso o LED usa `GPIO_SPEED_FREQ_LOW`;
- `PUPDR`: resistor de pull-up ou pull-down interno;
- `IDR` e `ODR`: valor lido e valor escrito;
- `AFR`: qual periférico assume o pino no modo de função alternativa (AF0 a AF15). Nos projetos, as USARTs usam a AF7 e o TIM4 usa a AF2, como se vê nas chamadas `HAL_GPIO_Init()` dos arquivos `stm32f4xx_hal_msp.c`.

Antes de configurar uma porta, o clock dela precisa estar ligado (`__HAL_RCC_GPIOA_CLK_ENABLE()` no início da `MX_GPIO_Init()`). Sem clock, as escritas nos registradores da porta não têm efeito.

O registrador `BSRR` muda pinos de forma atômica. Escrever 1 num dos bits 0 a 15 liga o pino correspondente, e escrever 1 num dos bits 16 a 31 desliga. Os bits em 0 não mudam nada, então não há a sequência ler-modificar-escrever, que uma interrupção poderia atravessar no meio. A `HAL_GPIO_WritePin()` usa o `BSRR`. A `HAL_GPIO_TogglePin()` lê o `ODR` e depois escreve no `BSRR` só os bits dos pinos pedidos. Assim ela nunca altera outros pinos da porta, como poderia acontecer com `GPIOA->ODR ^= pino`.

O botão B1 tem um resistor de pull-up na própria placa, por isso o PC13 está configurado sem pull interno (`GPIO_NOPULL`).

### HAL, LL e registradores

A ST oferece três níveis para programar os periféricos:

- **HAL** (*Hardware Abstraction Layer*): funções de alto nível, portáveis entre famílias STM32, com estruturas de controle (*handles*, como `htim4` e `huart1`), timeouts e callbacks. É o nível usado nos projetos.
- **LL** (*Low Layer*): funções `inline` finas, quase uma por registrador. Geram menos código e rodam mais rápido, mas exigem conhecer o periférico.
- **Registradores direto**, pelas structs do CMSIS.

O `pwm` mistura os níveis. Ele liga o timer pela HAL, mas muda o duty cycle escrevendo direto no registrador: `htim4.Instance->CCR1 = dutyCicle++`. O equivalente na HAL seria a macro `__HAL_TIM_SET_COMPARE(&htim4, TIM_CHANNEL_1, valor)`.

Os callbacks da HAL usam o mesmo mecanismo de símbolos fracos da tabela de vetores. A HAL define `HAL_GPIO_EXTI_Callback()` e `HAL_TIM_PeriodElapsedCallback()` como `__weak`, sem fazer nada. Quando o `main.c` define uma função com o mesmo nome, o linker fica com a do usuário.

Os timeouts da HAL, como o argumento `200` do `HAL_UART_Transmit()`, também contam com o SysTick. Uma função da HAL com timeout, chamada dentro de uma ISR de prioridade igual ou maior que a do SysTick, nunca vê o tempo passar e só termina se a operação terminar.

## Limitações conhecidas

- O `blink_led` e o `interrup_externa` não filtram o repique do botão, então um aperto pode trocar o LED mais de uma vez.
- No `pwm` e no `Uart`, o HSE está configurado como cristal, mas na Nucleo o clock chega pronto do ST-LINK e o modo indicado é o bypass.
- No `blink_led`, a lógica do loop está fora dos blocos `USER CODE` e seria apagada se o CubeMX gerasse o código de novo.
- A correção do `Uart` e a mudança do `Timer` para 1 s não foram compiladas nem testadas na placa. Os arquivos `Uart.elf` e `Timer.elf`, nas pastas `Debug/`, são anteriores a elas.
- Três projetos inicializam periféricos que não usam: o `blink_led`, o `Timer` e o `pwm` ligam a USART2, e o `pwm` também liga o TIM2.
- As pastas `Debug/` estão versionadas, sem `.gitignore`. Os makefiles delas têm caminhos absolutos da máquina onde os projetos foram criados e mudam a cada compilação.

## Referências

Documentos da STMicroelectronics, disponíveis no site da ST pelo código:

- **RM0368**: manual de referência do STM32F401xB/C e STM32F401xD/E (registradores, clocks, timers, USART, EXTI).
- **DS10086**: datasheet do STM32F401xD/xE (limites elétricos e de frequência).
- **UM1724**: manual das placas STM32 Nucleo-64 (pinagem, ST-LINK, configuração do clock da placa).
- **UM1725**: descrição dos drivers HAL e LL do STM32F4.
- **PM0214**: manual de programação dos Cortex-M4 da ST (núcleo, instruções, NVIC, SysTick).
- **UM2609**: manual do usuário do STM32CubeIDE.

Livro: Joseph Yiu, *The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors*, 3ª edição, Newnes, 2014.
