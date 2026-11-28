# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é este repositório

Exercícios de estudo de periféricos do STM32 com a HAL da ST, comentados em pt-BR. São cinco projetos independentes do STM32CubeIDE, um por pasta, todos para a placa **NUCLEO-F401RE** (STM32F401RET6, Cortex-M4F, 512 KB de flash e 96 KB de RAM). Não há build compartilhado, testes nem linter.

O [README.md](README.md) foi escrito como material de portfólio. Ele descreve cada projeto, cita números calculados a partir do `.ioc` e do código (intervalo do TIM3, frequência do PWM, baud rate real da USART1, tabela de clocks) e traz uma parte teórica sobre Cortex-M4 e STM32F4. Ao mudar clocks, PSC/ARR, baud rate ou o comportamento de um projeto, atualize os números e as linhas `Fonte:` do README. As seções "Limitações conhecidas" do README e "Armadilhas" deste arquivo também precisam continuar coerentes.

| Projeto | O que faz | Clock do sistema | Periféricos usados |
| --- | --- | --- | --- |
| [blink_led/](blink_led/) | Alterna o LED LD2 a cada aperto do botão B1, lendo o botão por polling | HSI, 16 MHz | B1 (PC13) como entrada, LD2 (PA5) como saída |
| [interrup_externa/](interrup_externa/) | Alterna o LD2 na interrupção externa do B1 | HSI, 16 MHz | B1 na EXTI13, borda de subida. O botão é ativo em nível baixo, então a interrupção dispara ao soltá-lo |
| [Timer/](Timer/) | Alterna o LD2 na interrupção de update do TIM3 | HSI → PLL a 64 MHz, HCLK a 32 MHz (AHB/2) | TIM3 com PSC 32000−1 e ARR 1000−1: contador em milissegundos e 1 s entre interrupções |
| [pwm/](pwm/) | Rampa de duty cycle de 0 a 99 %, repetida a cada 2 s | HSE, 8 MHz | TIM4_CH1 em PB6, PWM de 10 kHz. Com PSC 8−1 e ARR 100−1, o valor de `CCR1` é o duty em % |
| [Uart/](Uart/) | Envia `Valor: 325614` pela serial, cerca de uma vez por segundo | HSE, 8 MHz | USART1 a 9600 bps em PA9 (TX) e PA10 (RX) |

O `blink_led`, o `Timer` e o `pwm` também inicializam a USART2, e o `pwm` inicializa o TIM2, mas nenhum deles usa esses periféricos.

Não renomeie as pastas dos projetos, nem para corrigir o erro de digitação em `interrup_externa`. O nome da pasta precisa bater com o `<name>` do `.project`, com o `ProjectName` do `.ioc` e com o nome do arquivo `.launch`.

## Compilar e gravar

Nenhuma toolchain está instalada nesta máquina: não há STM32CubeIDE, `arm-none-eabi-gcc`, `make` nem `STM32_Programmer_CLI` (conferido em 2026-11-26). Não dá para compilar nem gravar aqui. Diga isso ao entregar qualquer mudança de código.

Os projetos foram gerados com o STM32CubeMX 6.11.0 e o pacote STM32Cube FW_F4 V1.28.0, e compilados no STM32CubeIDE (o caminho do workspace indica a versão 1.15.0) com o GNU Tools for STM32 12.3.rel1. Cada projeto tem as configurações Debug e Release, mas só a Debug foi compilada.

- **Na IDE:** *File > Import > General > Existing Projects into Workspace*, escolha a pasta do projeto, compile a configuração Debug e grave ou depure pelo `<projeto> Debug.launch` versionado (ST-LINK GDB server, SWD, *connect under reset*).
- **Sem abrir a IDE** (build headless do Eclipse CDT, com o STM32CubeIDE instalado):
  `stm32cubeidec.exe --launcher.suppressErrors -nosplash -application org.eclipse.cdt.managedbuilder.core.headlessbuild -data <workspace temporário> -import <pasta do projeto> -build <projeto>/Debug`
- **Gravar o `.elf`:** `STM32_Programmer_CLI -c port=SWD -w <projeto>/Debug/<projeto>.elf -v -rst`

Não rode `make` direto nas pastas `Debug/`. Os makefiles gerados apontam para o linker script por um caminho absoluto da máquina onde os projetos foram criados (`C:\Users\marcos.santana\STM32CubeIDE\workspace_1.15.0\<projeto>\...`). A IDE regenera esses arquivos ao compilar, então a primeira compilação em outra máquina altera arquivos versionados em `Debug/`.

## Arquitetura: código gerado pelo CubeMX

- **O `.ioc` é a fonte da configuração.** Pinos, clocks, timers, UART e NVIC são definidos nele, e o CubeMX gera o código a partir dele:
  - em `Core/Src/main.c`, a `SystemClock_Config()` e as funções `MX_*_Init()`;
  - em `Core/Src/stm32f4xx_hal_msp.c`, a inicialização de baixo nível (clock do periférico, função alternativa dos pinos);
  - em `Core/Src/stm32f4xx_it.c`, os handlers de interrupção;
  - em `Core/Inc/main.h`, os `#define` dos rótulos dos pinos (`B1_Pin`, `Ld2_GPIO_Port` etc.).

  Para mudar um periférico ou o rótulo de um pino, altere o `.ioc` e regenere o código, em vez de editar o código gerado.
- **Só sobrevive à regeneração o que está entre `/* USER CODE BEGIN x */` e `/* USER CODE END x */`** (`KeepUserCode=true` e `DeletePrevious=true` no `.ioc`). Escreva código novo sempre dentro desses blocos. Os callbacks ficam no bloco `USER CODE BEGIN 4` do `main.c`.
- **Caminho de uma interrupção:** vetor em `Core/Startup/startup_stm32f401retx.s` → `XXX_IRQHandler()` em `stm32f4xx_it.c` → `HAL_XXX_IRQHandler()` da HAL → callback `__weak` da HAL, redefinido no `main.c`. O `interrup_externa` usa `EXTI15_10_IRQHandler()` → `HAL_GPIO_EXTI_Callback()`; o `Timer` usa `TIM3_IRQHandler()` → `HAL_TIM_PeriodElapsedCallback()`. A base de tempo da HAL (`HAL_Delay`, `HAL_GetTick`) é o SysTick, e não um timer.
- **Cada projeto é autocontido.** Tem a própria cópia da HAL e do CMSIS em `Drivers/` (só os módulos que usa), o startup e os linker scripts (`STM32F401RETX_FLASH.ld` e `STM32F401RETX_RAM.ld`). Mudar um projeto não afeta os outros. `Drivers/` é código da ST: não o edite.
- **Frequência de um timer:** f = f_TIM / ((PSC + 1) × (ARR + 1)). No F401, f_TIM é igual ao PCLK do barramento quando o divisor do APB é 1, e o dobro dele quando o divisor é maior. O TIM2, o TIM3 e o TIM4 ficam no APB1. As frequências calculadas pelo CubeMX estão no `.ioc` (`RCC.APB1TimFreq_Value` e semelhantes).

## Armadilhas

- **Há código fora dos blocos `USER CODE`, e o CubeMX o apaga ao regenerar.** Em [blink_led/Core/Src/main.c](blink_led/Core/Src/main.c), o corpo do loop está entre `USER CODE END WHILE` e `USER CODE BEGIN 3`. Antes de regenerar esse projeto, mova esse código para dentro do bloco `USER CODE BEGIN 3`.
- **O [Uart/](Uart/) foi corrigido em 2026-11-27 sem ser compilado nem testado na placa**, porque não há toolchain aqui. A correção acrescentou o `stdio.h`, trocou o `sprintf` sem argumento por `snprintf` com o `valor`, aumentou o buffer, pôs um `HAL_Delay(1000)` no loop e moveu o código para dentro dos blocos `USER CODE`. O `Uart.elf` em `Uart/Debug/` é anterior à correção.
- **O [Timer/](Timer/) passou a disparar a cada 1 s em 2026-11-28, também sem compilar nem testar.** Antes, PSC 5120−1 e ARR 34286−1 davam 5,49 s; o autor queria 1 s. A mudança foi feita no `.ioc` e no `MX_TIM3_Init()` do `main.c` com os mesmos valores, como o CubeMX geraria. O `Timer.elf` em `Timer/Debug/` é anterior a ela.
- **A USART1 do `Uart` (PA9 e PA10, pinos D8 e D2 do conector Arduino) não está ligada à porta COM virtual do ST-LINK**, que usa a USART2 em PA2 e PA3. Para ver a saída, use um conversor USB-serial a 9600 bps. O `MX_GPIO_Init()` desse projeto ainda configura PA2 e PA3 como USART2, uma sobra dos pinos padrão da placa, mas a USART2 não é inicializada.
- **Não chame `HAL_Delay()` dentro de um callback de interrupção.** Todos os projetos usam `NVIC_PRIORITYGROUP_0` e prioridade 0 em todas as interrupções, inclusive no SysTick, então nenhuma interrupção interrompe outra. Dentro do callback, o tick não avança e o `HAL_Delay()` nunca retorna. O debounce comentado (`//HAL_Delay(500)`) no `HAL_GPIO_EXTI_Callback()` do `interrup_externa` travaria a placa.
- **HSE em modo cristal no `pwm` e no `Uart`.** Na Nucleo, o HSE de 8 MHz vem do MCO do ST-LINK, e não de um cristal. Por isso o padrão da placa no CubeMX é o HSE em bypass (`HSE-External-Clock-Source`, como no [blink_led.ioc](blink_led/blink_led.ioc)). O `pwm` e o `Uart` usam `HSE-External-Oscillator` (`RCC_HSE_ON`). Se `HAL_RCC_OscConfig()` cair no `Error_Handler()` nesses projetos, troque o HSE para bypass no `.ioc`.
- **Os rótulos de pinos variam entre projetos.** O LED é `Ld2_Pin` no `blink_led`, no `interrup_externa` e no `Timer`, mas `LD2_Pin` (o rótulo padrão da placa) no `Uart`. O `pwm` não configura o LED. Confira o `main.h` do projeto antes de usar um rótulo.
- **Comentários copiados entre projetos às vezes estão errados.** No `Timer`, "interrupção externa" se refere à interrupção de update do TIM3. Confie no código e no `.ioc`.
- **Saídas de build estão versionadas, e não existe `.gitignore`.** As pastas `Debug/` têm `.elf`, `.map`, `.list`, objetos e os makefiles gerados. Elas mudam a cada compilação: não as edite nem as trate como código-fonte.

## Convenções

Siga o estilo didático do repositório: comentários em pt-BR no fim da linha explicando cada chamada da HAL. Os fontes estão em UTF-8 com CRLF; preserve isso ao editar. Um projeto novo segue o padrão dos existentes: uma pasta por periférico, com um projeto do STM32CubeIDE criado a partir da placa NUCLEO-F401RE e com o `.ioc` e o `.launch` versionados.
