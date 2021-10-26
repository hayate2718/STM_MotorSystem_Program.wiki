# STM32F303K8T6のCubeMXの設定
PINアサインは[STM_MotorSystem](https://github.com/hayate2718/STM_MotorSystem)のReadMeを参照<br>
未実装機能ペリフェラルあり
## GPIO

|Pin Name|Signal on Pin|GPIO output level|GPIO mode|GPIO Pull-up/Pull-down|Maximum output speed|Fast Mode|User Label|Modified|
|----|----|----|----|----|----|----|----|----|
|PA2|n/a|n/a|Input mode|Pull up|n/a|n/a|None|check|
|PA3|n/a|n/a|Input mode|Pull up|n/a|n/a|None|check|
|PA7|n/a|Low|Output mode|No Pull up|Low|n/a|None||
|PA8|n/a|n/a|Input mode|Pull up|n/a|n/a|None|check|
|PA9|n/a|n/a|Input mode|Pull up|n/a|n/a|None|check|
|PA10|n/a|n/a|Input mode|Pull up|n/a|n/a|None|check|
|PB1|n/a|n/a|Input mode|Pull up|n/a|n/a|None|check|
|PB4|n/a|Low|Output mode|No Pull up|Low|n/a|None||
|PB5|n/a|Low|Output mode|No Pull up|Low|n/a|None||

## NVIC
defaultでないもののみ書く

|NVIC Interrrupt Table|Enabled|Preemption Priority|Sub Priority|
|----|----|----|----|
|CAN RX0 interrupt|check|2|0|
|CAN RX1 interrupt|check|3|0|
|TIM1 update and TIM16 interrupts|check|4|0|

## RCC
HSE : Crystal/Ceramic Resonator

## SYS
Debug : JTAG(4pin) <br>
System Wake-up : none <br>
Timbase Source : SysTick <br>

## ADC2
1. mode

|INn(n=1,2,3,...)|mode|
|----|----|
|IN1|Disable|
|IN2|IN2 Single-ended|
|IN3|Disable|

以下default

2. Configuration

|ADCs_Common_Settings||
|----|----|
|Mode|Independent mode|
|||
|ADC_Settings||
|Clock Prescaler|ADC Asynchronous clock mode|
|Resolution|ADC 12-bit resolution|
|Data Alignment|Right alignment|
|Scan Conversion Mode|Disabled|
|Continuous Conversion Mode|Enabled|
|Discontinuous Conversion Mode|Disabled|
|DMA Continuous Requests|Disabled|
|End Of Conversion Selection|End of single conversion|
|Overrun behaviour|Overrun data overwritten|
|Low Power Auto Wait|Disabled|
|||
|ADC_Regular_ConversionMode||
|Enable Reguler Conversions|Enable|
|Number Of Conversions|1|
|External Trigger Conversion Source|Regular Conversion launched by software|
|External Trigger Conversion Edge|None|
|SequencerNbRanks|1|
|Rank|1|
|||
|ADC_Injected_ConversionMode||
|Enable Injected Conversions|Disable|
|||
|Analog Watchdog n(n=1,2,3,...)|ALL None|

## TIM1
制御周期用タイマ

1. Mode
Clock Source : Internal Clock <br>
その他default

2. Configuration

|Counter Settings||
|----|----|
|Prescaler|2|
|Counter Mode|Up|
|Counter Period|3600|
|Internal Clock Division|No Division|
|Repentition Counter|0|
|auto-reload preload|Enable|
|||
|Trigger Output Parameter|ALL default|

## TIM2
エンコーダ用タイマ

1. Mode
Combined Channels : Encoder Mode <br>
その他default

2. Configuration

|Counter Settings||
|----|----|
|Prescaler|0|
|Counter Mode|Up|
|Counter Period|4294967295|
|Internal Clock Division|No Division|
|auto-reload preload|Enable|
|||
|Trigger Output|ALL default|
|||
|Encoder||
|Encoder Mode|Encoder Mode TI1 and TI2|
|Parameters for Channel1||
|Polarity|Rising Edge|
|IC Selection|Direct|
|Prescaler Division Ratio|No division|
|Input Filter|2|
|||
|Parameters for Channel2||
|Polarity|Rising Edge|
|IC Selection|Direct|
|Prescaler Division Ratio|No division|
|Input Filter|2|

## TIM3
PWM用タイマ

1. Mode

|Item||
|----|----|
|Clock Source|Internal Clock|
|Channel3|PWM Generation CH3|

その他default

2. Configuration

|Couter Settings||
|----|----|
|Prescaler|0|
|Counter Mode|Up|
|Counter Period|719|
|Internal Clock Division|No Division|
|auto-reload preload|Enable|
|||
|Trigger Output|ALL default|
|||
|Clear Input||
|Clear Input Source|Disable|
|||
|PWM Generation Channel3||
|Mode|PWM mode 1|
|Pulse|0|
|Output Compare Preload|Disable|
|Fast Mode|Disable|
|CH Polarity|High|

## CAN
1. Mode
Activated : check

2. Configuration

|Bit Timings Parameters||
|----|----|
|Prescaler|3|
|Time Quanta in Bit Segment 1|6 Times|
|Time Quanta in Bit Segment 2|5 Times|
|ReSynchronization Jump Width|1 Times|
|Baud Rate|1000000 bit/s [変更不可]|
|||
|Basic Parameters||
|Time Triggered Communication Mode|Disable|
|Automatic Bus-Off Management|Enable|
|Automatic Wake-Up Mode|Enable|
|Automatic Retransmission|Enable|
|Receive Fifo Locked Mode|Disable|
|Transmit Fifo Priority|Disable|
|||
|Advanced Parameters||
|Operating Mode|Normal|