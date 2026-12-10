## **STM32H723VE STM32H723VG STM32H723ZE STM32H723ZG** Arm ~~[®]~~ Cortex ~~[®]~~ -M7 32-bit 550 MHz MCU, up to 1 MB flash, 564 KB RAM, Ethernet, USB, 3x FD-CAN, Graphics, 2x 16-bit ADCs 

**Datasheet** - **production data** 

## **Features** 

## **Includes ST state-of-the-art patented technology** 

## **Core** 

- 32-bit Arm[®] Cortex[®] -M7 CPU with DP-FPU, L1 cache: 32-Kbyte data cache and 32-Kbyte instruction cache allowing 0-wait state execution from embedded flash memory and external memories, frequency up to 550 MHz, MPU, 1177 DMIPS/2.14 DMIPS/MHz (Dhrystone 2.1), and DSP instructions 

## **Memories** 

- Up to 1 Mbyte of embedded flash memory with ECC 

- SRAM: total 564 Kbytes all with ECC, including 128 Kbytes of data TCM RAM for critical realtime data + 432 Kbytes of system RAM (up to 256 Kbytes can remap on instruction TCM RAM for critical real time instructions) + 4 Kbytes of backup SRAM (available in the lowest-power modes) 

- Flexible external memory controller with up to 16-bit data bus: SRAM, PSRAM, SDRAM/LPSDR SDRAM, NOR/NAND memories 

**==> picture [33 x 32] intentionally omitted <==**

**==> picture [149 x 85] intentionally omitted <==**

**----- Start of picture text -----**<br>
LQFP100 LQFP144<br>(14x14 mm) (20x20 mm)<br>FBGA FBGA<br>TFBGA100 UFBGA144<br>(8x8 mm) (7x7 mm)<br>**----- End of picture text -----**<br>


## **Clock, reset and supply management** 

- 1.62 V to 3.6 V application supply and I/O 

- POR, PDR, PVD and BOR 

- Dedicated USB power 

- Embedded LDO regulator 

- Internal oscillators: 64 MHz HSI, 48 MHz HSI48, 4 MHz CSI, 32 kHz LSI 

- External oscillators: 4-50 MHz HSE, 32.768 kHz LSE 

## **Low power** 

   - Sleep, Stop and Standby modes 

   - VBAT supply for RTC, 32×32-bit backup registers 

- 2 x Octo-SPI interface with XiP 

- 2 x SD/SDIO/MMC interface 

- Bootloader 

## **Graphics** 

- Chrom-ART Accelerator graphical hardware accelerator enabling enhanced graphical user interface to reduce CPU load 

- LCD-TFT controller supporting up to XGA resolution 

## **Analog** 

- 2×16-bit ADC, up to 3.6 MSPS in 16-bit: up to 18 channels and 7.2 MSPS in doubleinterleaved mode 

- 1 x 12-bit ADC, up to 5 MSPS in 12-bit, up to 12 channels 

- 2 x comparators 

- 2 x operational amplifier GBW = 8 MHz 

- 2× 12-bit D/A converters 

DS13313 Rev 4 

1/257 

November 2023 

_www.st.com_ 

**STM32H723xE/G** 

## **Digital filters for sigma delta modulator (DFSDM)** 

   - SWPMI single-wire protocol master I/F 

   - MDIO slave interface 

- 8 channels/4 filters 

## **Mathematical acceleration** 

## **4 DMA controllers to offload the CPU** 

- 1 × MDMA with linked list support 

- 2 × dual-port DMAs with FIFO 

- 1 × basic DMA with request router capabilities 

## **24 timers** 

- Seventeen 16-bit (including 5 x low power 16-bit timer available in stop mode) and four 32-bit timers, each with up to 4 IC/OC/PWM or pulse counter and quadrature (incremental) encoder input 

- 2x watchdogs, 1x SysTick timer 

## **Debug mode** 

- SWD and JTAG interfaces 

- 2-Kbyte embedded trace buffer 

- CORDIC for trigonometric functions acceleration 

- FMAC: Filter mathematical accelerator 

## **Digital temperature sensor** 

**True random number generator** 

**CRC calculation unit** 

**RTC with subsecond accuracy and hardware calendar** 

**ROP, PC-ROP, tamper detection** 

## **96-bit unique ID** 

**All packages are ECOPACK2 compliant** 

## **Up to 114 I/O ports with interrupt capability** 

## **Up to 35 communication interfaces** 

- Up to 5 × I2C FM+ interfaces (SMBus/PMBus™) 

- Up to 5 USARTs/5 UARTs (ISO7816 interface, LIN, IrDA, modem control) and 1 x LPUART 

- Up to 6 SPIs with 4 with muxed duplex I2S for audio class accuracy via internal audio PLL or external clock and up to 5 x SPI (from 5 x USART when configured in synchronous mode) 

- 2x SAI (serial audio interface) 

- 1× FD/TT-CAN and 2x FD-CAN 

- 8- to 14-bit camera interface 

- 16-bit parallel slave synchronous interface 

- SPDIF-IN interface 

- HDMI-CEC 

- Ethernet MAC interface with DMA controller 

- USB 2.0 high-speed/full-speed device/host/OTG controller with dedicated DMA, on-chip FS PHY and ULPI for external HS PHY 

2/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Contents** 

## **Contents** 

|**1**|**Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13**|**Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13**|
|---|---|---|
|**2**|**Description . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14**||
|**3**|**Functional overview  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 20**||
||3.1|Arm®Cortex®-M7 with FPU . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 20|
||3.2|Memory protection unit (MPU) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 20|
||3.3|Memories  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21|
|||3.3.1<br>Embedded flash memory . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21|
|||3.3.2<br>Embedded SRAM  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21|
|||Error code correction (ECC) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .22|
||3.4|Boot modes  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23|
||3.5|CORDIC coprocessor (CORDIC) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23|
|||CORDIC features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .23|
||3.6|Filter mathematical accelerator (FMAC) . . . . . . . . . . . . . . . . . . . . . . . . . . 24|
|||FMAC features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .24|
||3.7|Power supply management  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24|
|||3.7.1<br>Power supply scheme  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24|
|||3.7.2<br>Power supply supervisor  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 25|
|||3.7.3<br>Voltage regulator  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26|
||3.8|Low-power strategy  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26|
||3.9|Reset and clock controller (RCC) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27|
|||3.9.1<br>Clock management  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27|
|||3.9.2<br>System reset sources  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 28|
||3.10|General-purpose input/outputs (GPIOs) . . . . . . . . . . . . . . . . . . . . . . . . . . 28|
||3.11|Bus-interconnect matrix  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 28|
||3.12|DMA controllers  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30|
||3.13|Chrom-ART Accelerator (DMA2D) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30|
||3.14|Nested vectored interrupt controller (NVIC) . . . . . . . . . . . . . . . . . . . . . . . 31|
||3.15|Extended interrupt and event controller (EXTI)  . . . . . . . . . . . . . . . . . . . . 31|
||3.16|Cyclic redundancy check calculation unit (CRC)  . . . . . . . . . . . . . . . . . . . 31|
||3.17|Flexible memory controller (FMC)  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 32|
||3.18|Octo-SPI memory interface (OCTOSPI)  . . . . . . . . . . . . . . . . . . . . . . . . . 32|



DS13313 Rev 4 

3/257 

**Contents** 

**STM32H723xE/G** 

|3.19|Analog-to-digital converters (ADCs) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 33|
|---|---|
|3.20|Temperature sensor . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 33|
|3.21|Digital temperature sensor (DTS) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 33|
|3.22|VBAToperation  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 34|
|3.23|Digital-to-analog converters (DAC)  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 34|
|3.24|Ultra-low-power comparators (COMP) . . . . . . . . . . . . . . . . . . . . . . . . . . . 35|
|3.25|Operational amplifiers (OPAMP)  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 35|
|3.26|Digital filter for sigma-delta modulators (DFSDM)  . . . . . . . . . . . . . . . . . . 36|
|3.27|Digital camera interface (DCMI) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 38|
|3.28|PSSI . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 38|
|3.29|LCD-TFT controller . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 38|
|3.30|True random number generator (RNG)  . . . . . . . . . . . . . . . . . . . . . . . . . . 39|
|3.31|Timers and watchdogs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 40|
||3.31.1<br>Advanced-control timers (TIM1, TIM8)  . . . . . . . . . . . . . . . . . . . . . . . . . 42|
||3.31.2<br>General-purpose timers (TIMx)  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 42|
||3.31.3<br>Basic timers TIM6 and TIM7  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 43|
||3.31.4<br>Low-power timers (LPTIM1, LPTIM2, LPTIM3, LPTIM4, LPTIM5)  . . . . 43|
||3.31.5<br>Independent watchdog  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 43|
||3.31.6<br>Window watchdog  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 43|
||3.31.7<br>SysTick timer . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 43|
|3.32|Real-time clock (RTC), backup SRAM and backup registers . . . . . . . . . . 44|
|3.33|Inter-integrated circuit interface (I2C) . . . . . . . . . . . . . . . . . . . . . . . . . . . . 45|
|3.34|Universal synchronous/asynchronous receiver transmitter (USART)  . . . 45|
|3.35|Low-power universal asynchronous receiver transmitter (LPUART)  . . . . 46|
|3.36|Serial peripheral interface (SPI)/inter- integrated sound interfaces (I2S) . 47|
|3.37|Serial audio interfaces (SAI) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 47|
|3.38|SPDIFRX Receiver Interface (SPDIFRX) . . . . . . . . . . . . . . . . . . . . . . . . . 48|
|3.39|Single wire protocol master interface (SWPMI)  . . . . . . . . . . . . . . . . . . . . 48|
|3.40|Management data input/output (MDIO) slaves . . . . . . . . . . . . . . . . . . . . . 49|
|3.41|SD/SDIO/MMC card host interfaces (SDMMC)  . . . . . . . . . . . . . . . . . . . . 49|
|3.42|Controller area network (FDCAN1, FDCAN2, FDCAN3) . . . . . . . . . . . . . 49|
|3.43|Universal serial bus on-the-go high-speed (OTG_HS) . . . . . . . . . . . . . . . 50|
|3.44|Ethernet MAC interface with dedicated DMA controller (ETH) . . . . . . . . . 50|



4/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Contents** 

||3.45|High-definition multimedia interface (HDMI)|High-definition multimedia interface (HDMI)|
|---|---|---|---|
|||- consumer electronics control (CEC)  . . . . . . . . . . . . . . . . . . . . . . . . . . . 51||
||3.46|Debug|infrastructure . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 51|
|**4**|**Memory mapping . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 52**|||
|**5**|**Pinouts, pin**||**descriptions and alternate functions . . . . . . . . . . . . . . . . 53**|
|**6**|**Electrical characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109**|||
||6.1|Parameter conditions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109||
|||6.1.1|Minimum and maximum values . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109|
|||6.1.2|Typical values  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109|
|||6.1.3|Typical curves  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109|
|||6.1.4|Loading capacitor  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109|
|||6.1.5|Pin input voltage  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109|
|||6.1.6|Power supply scheme  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 110|
|||6.1.7|Current consumption measurement  . . . . . . . . . . . . . . . . . . . . . . . . . . 111|
||6.2|Absolute maximum ratings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .111||
||6.3|Operating conditions  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .113||
|||6.3.1|General operating conditions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 113|
|||6.3.2|VCAP external capacitor  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 115|
|||6.3.3|Operating conditions at power-up / power-down . . . . . . . . . . . . . . . . . 116|
|||6.3.4|Embedded reset and power control block characteristics . . . . . . . . . . 117|
|||6.3.5|Embedded reference voltage characteristics . . . . . . . . . . . . . . . . . . . . 118|
|||6.3.6|Embedded USB regulator characteristics  . . . . . . . . . . . . . . . . . . . . . . 119|
|||6.3.7|Supply current characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 119|
||||Typical and maximum current consumption . . . . . . . . . . . . . . . . . . . . . . . . . . . .120|
||||I/O system current consumption. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .125|
||||On-chip peripheral current consumption  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .127|
|||6.3.8|Wake-up time from low-power modes . . . . . . . . . . . . . . . . . . . . . . . . . 133|
|||6.3.9|External clock source characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . 134|
||||High-speed external user clock generated from an external source  . . . . . . . . .134|
||||Low-speed external user clock generated from an external source . . . . . . . . . .135|
||||High-speed external clock generated from a crystal/ceramic resonator. . . . . . .136|
||||Low-speed external clock generated from a crystal/ceramic resonator . . . . . . .137|
|||6.3.10|Internal clock source characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . 138|
||||48 MHz high-speed internal RC oscillator (HSI48). . . . . . . . . . . . . . . . . . . . . . .138|
||||64 MHz high-speed internal RC oscillator (HSI). . . . . . . . . . . . . . . . . . . . . . . . .139|



DS13313 Rev 4 

5/257 

**Contents** 

**STM32H723xE/G** 

||4 MHz low-power internal RC oscillator (CSI)  . . . . . . . . . . . . . . . . . . . . . . . . . .140|
|---|---|
||Low-speed internal (LSI) RC oscillator . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .140|
|6.3.11|PLL characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 141|
|6.3.12|Memory characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 145|
||Flash memory. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .145|
|6.3.13|EMC characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 146|
||Functional EMS (electromagnetic susceptibility)  . . . . . . . . . . . . . . . . . . . . . . . .146|
||Designing hardened software to avoid noise problems . . . . . . . . . . . . . . . . . . .146|
||Electromagnetic Interference (EMI) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .147|
|6.3.14|Absolute maximum ratings (electrical sensitivity)  . . . . . . . . . . . . . . . . 147|
||Electrostatic discharge (ESD). . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .147|
||Static latchup  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .148|
|6.3.15|I/O current injection characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . 148|
||Functional susceptibility to I/O current injection . . . . . . . . . . . . . . . . . . . . . . . . .148|
|6.3.16|I/O port characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 149|
||General input/output characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .149|
||Output driving current . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .151|
||Output voltage levels  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .152|
||Output buffer timing characteristics (HSLV option disabled)  . . . . . . . . . . . . . . .154|
||Output buffer timing characteristics (HSLV option enabled). . . . . . . . . . . . . . . .156|
||Analog switch between ports Pxy_C and Pxy  . . . . . . . . . . . . . . . . . . . . . . . . . .157|
|6.3.17|NRST pin characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 157|
|6.3.18|FMC characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 158|
||Asynchronous waveforms and timings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .158|
||Synchronous waveforms and timings. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .166|
||NAND controller waveforms and timings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .174|
||SDRAM waveforms and timings. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .176|
|6.3.19|Octo-SPI interface characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . 179|
|6.3.20|Delay block (DLYB) characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . 184|
|6.3.21|16-bit ADC characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 184|
||General PCB design guidelines . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .192|
|6.3.22|12-bit ADC characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 193|
|6.3.23|DAC characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 199|
|6.3.24|Voltage reference buffer characteristics  . . . . . . . . . . . . . . . . . . . . . . . 203|
|6.3.25|Analog temperature sensor characteristics . . . . . . . . . . . . . . . . . . . . . 204|
|6.3.26|Digital temperature sensor characteristics . . . . . . . . . . . . . . . . . . . . . . 205|
|6.3.27|Temperature and VBATmonitoring . . . . . . . . . . . . . . . . . . . . . . . . . . . . 205|
|6.3.28|Voltage booster for analog switch  . . . . . . . . . . . . . . . . . . . . . . . . . . . . 206|
|6.3.29|Comparator characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 206|



6/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Contents** 

|||6.3.30|Operational amplifier characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . 207|
|---|---|---|---|
|||6.3.31|Digital filter for Sigma-Delta Modulators (DFSDM) characteristics  . . . 210|
|||6.3.32|Camera interface (DCMI) timing specifications . . . . . . . . . . . . . . . . . . 212|
|||6.3.33|Parallel synchronous slave interface (PSSI) characteristics  . . . . . . . . 213|
|||6.3.34|LCD-TFT controller (LTDC) characteristics  . . . . . . . . . . . . . . . . . . . . . 214|
|||6.3.35|Timer characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 216|
|||6.3.36|Low-power timer characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 216|
|||6.3.37|Communication interfaces . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 217|
||||I2C interface characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .217|
||||USART interface characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .218|
||||SPI interface characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .220|
||||I2S Interface characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .223|
||||SAI characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .225|
||||MDIO characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .227|
||||SD/SDIO MMC card host interface (SDMMC) characteristics . . . . . . . . . . . . . .228|
||||USB OTG_FS characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .230|
||||USB OTG_HS characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .231|
||||Ethernet interface characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .232|
||||JTAG/SWD interface characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .234|
|**7**|**Package information . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 237**|||
||7.1|Device marking . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 237||
||7.2|LQFP100 package information (1L) . . . . . . . . . . . . . . . . . . . . . . . . . . . . 237||
||||Notes: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .240|
||7.3|TFBGA100 package information (A08Q) . . . . . . . . . . . . . . . . . . . . . . . . 241||
||||Notes: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .242|
||7.4|LQFP144 package information (1A) . . . . . . . . . . . . . . . . . . . . . . . . . . . . 244||
||||Notes: . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .246|
||7.5|UFBGA144 package information  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 248||
||7.6|Thermal characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 250||
|||7.6.1|Reference documents  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 251|
|**8**|**Ordering information  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 252**|||
|**9**|**Important security notice . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 253**|||
|**10**|**Revision history  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 254**|||



DS13313 Rev 4 

7/257 

**List of tables** 

**STM32H723xE/G** 

## **List of tables** 

|Table|1.|STM32H723xE/G features and peripheral counts  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 17|
|---|---|---|
|Table|2.|System versus domain low-power mode  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 27|
|Table|3.|DFSDM implementation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 37|
|Table|4.|Timer feature comparison. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 40|
|Table|5.|USART features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46|
|Table|6.|Legend/abbreviations used in the pinout table . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 56|
|Table|7.|STM32H723 pin and ball descriptions  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 57|
|Table|8.|STM32H723 pin alternate functions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 72|
|Table|9.|Voltage characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 111|
|Table|10.|Current characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 112|
|Table|11.|Thermal characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 112|
|Table|12.|General operating conditions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 113|
|Table|13.|Supply voltage and maximum temperature configuration. . . . . . . . . . . . . . . . . . . . . . . . . 115|
|Table|14.|VCAP operating conditions. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 115|
|Table|15.|Operating conditions at power-up/power-down  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 116|
|Table|16.|Reset and power control block characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 117|
|Table|17.|Embedded reference voltage . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 118|
|Table|18.|Internal reference voltage calibration values  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 119|
|Table|19.|USB regulator characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 119|
|Table|20.|Typical and maximum current consumption in Run mode,|
|||code with data processing running from ITCM  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 121|
|Table|21.|Typical and maximum current consumption in Run mode, code with data processing|
|||running from flash memory, cache ON  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 122|
|Table|22.|Typical and maximum current consumption in Run mode,|
|||code with data processing running from flash memory, cache OFF . . . . . . . . . . . . . . . . 123|
|Table|23.|Typical consumption in Run mode and corresponding performance|
|||versus code position . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 124|
|Table|24.|Typical current consumption in Autonomous mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 124|
|Table|25.|Typical and maximum current consumption in Sleep mode . . . . . . . . . . . . . . . . . . . . . . . 124|
|Table|26.|Typical and maximum current consumption in Stop mode . . . . . . . . . . . . . . . . . . . . . . . . 125|
|Table|27.|Typical and maximum current consumption in Standby mode . . . . . . . . . . . . . . . . . . . . . 125|
|Table|28.|Typical and maximum current consumption in VBAT mode . . . . . . . . . . . . . . . . . . . . . . . 125|
|Table|29.|Peripheral current consumption in Run mode  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 127|
|Table|30.|Low-power mode wakeup timings  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 133|
|Table|31.|High-speed external user clock characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 134|
|Table|32.|Low-speed external user clock characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 135|
|Table|33.|4-50 MHz HSE oscillator characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 136|
|Table|34.|Low-speed external user clock characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 137|
|Table|35.|HSI48 oscillator characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 138|
|Table|36.|HSI oscillator characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 139|
|Table|37.|CSI oscillator characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140|
|Table|38.|LSI oscillator characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140|
|Table|39.|PLL1 characteristics (wide VCO frequency range). . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 141|
|Table|40.|PLL1 characteristics (medium VCO frequency range) . . . . . . . . . . . . . . . . . . . . . . . . . . . 142|
|Table|41.|PLL2 and PLL3 characteristics (wide VCO frequency range) . . . . . . . . . . . . . . . . . . . . . 143|
|Table|42.|PLL2 and PLL3 characteristics (medium VCO frequency range) . . . . . . . . . . . . . . . . . . . 144|
|Table|43.|Flash memory characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 145|
|Table|44.|Flash memory programming. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 145|



8/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**List of tables** 

|Table|45.|Flash memory endurance and data retention . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 145|
|---|---|---|
|Table|46.|EMS characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 146|
|Table|47.|EMI characteristics for fHSE =  8 MHz and fCPU = 550 MHz  . . . . . . . . . . . . . . . . . . . . . 147|
|Table|48.|ESD absolute maximum ratings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 147|
|Table|49.|Electrical sensitivities . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 148|
|Table|50.|I/O current injection susceptibility . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 148|
|Table|51.|I/O static characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 149|
|Table|52.|Output voltage characteristics for all I/Os except PC13, PC14 and PC15 . . . . . . . . . . . . 152|
|Table|53.|Output voltage characteristics for PC13, PC14 and PC15 . . . . . . . . . . . . . . . . . . . . . . . . 153|
|Table|54.|Output timing characteristics (HSLV OFF) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 154|
|Table|55.|Output timing characteristics (HSLV ON) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 156|
|Table|56.|Pxy_C and Pxy analog switch characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 157|
|Table|57.|NRST pin characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 157|
|Table|58.|Asynchronous non-multiplexed SRAM/PSRAM/NOR read timings . . . . . . . . . . . . . . . . . 159|
|Table|59.|Asynchronous non-multiplexed SRAM/PSRAM/NOR read-NWAIT timings . . . . . . . . . . . 159|
|Table|60.|Asynchronous non-multiplexed SRAM/PSRAM/NOR write timings . . . . . . . . . . . . . . . . . 161|
|Table|61.|Asynchronous non-multiplexed SRAM/PSRAM/NOR write-NWAIT timings. . . . . . . . . . . 161|
|Table|62.|Asynchronous multiplexed PSRAM/NOR read timings. . . . . . . . . . . . . . . . . . . . . . . . . . . 163|
|Table|63.|Asynchronous multiplexed PSRAM/NOR read-NWAIT timings . . . . . . . . . . . . . . . . . . . . 163|
|Table|64.|Asynchronous multiplexed PSRAM/NOR write timings  . . . . . . . . . . . . . . . . . . . . . . . . . . 165|
|Table|65.|Asynchronous multiplexed PSRAM/NOR write-NWAIT timings . . . . . . . . . . . . . . . . . . . . 165|
|Table|66.|Synchronous non-multiplexed NOR/PSRAM read timings . . . . . . . . . . . . . . . . . . . . . . . . 166|
|Table|67.|Synchronous non-multiplexed PSRAM write timings . . . . . . . . . . . . . . . . . . . . . . . . . . . . 168|
|Table|68.|Synchronous multiplexed NOR/PSRAM read timings  . . . . . . . . . . . . . . . . . . . . . . . . . . . 170|
|Table|69.|Synchronous multiplexed PSRAM write timings. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 172|
|Table|70.|Switching characteristics for NAND flash read cycles  . . . . . . . . . . . . . . . . . . . . . . . . . . . 174|
|Table|71.|Switching characteristics for NAND flash write cycles . . . . . . . . . . . . . . . . . . . . . . . . . . . 175|
|Table|72.|SDRAM read timings  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 176|
|Table|73.|LPSDR SDRAM read timings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 177|
|Table|74.|SDRAM Write timings . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 178|
|Table|75.|LPSDR SDRAM Write timings  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 178|
|Table|76.|OCTOSPI characteristics in SDR mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 180|
|Table|77.|OCTOSPI characteristics in DTR mode (no DQS) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 181|
|Table|78.|OCTOSPI characteristics in DTR mode (with DQS)/Octal and Hyperbus  . . . . . . . . . . . . 182|
|Table|79.|Delay Block characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 184|
|Table|80.|16-bit ADC characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 184|
|Table|81.|Minimum sampling time vs RAIN (16-bit ADC). . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 188|
|Table|82.|16-bit ADC accuracy. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 190|
|Table|83.|12-bit ADC characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 193|
|Table|84.|Minimum sampling time vs RAIN (12-bit ADC). . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 196|
|Table|85.|12-bit ADC accuracy. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 198|
|Table|86.|DAC characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 199|
|Table|87.|DAC accuracy. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 201|
|Table|88.|VREFBUF characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 203|
|Table|89.|Temperature sensor characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 204|
|Table|90.|Temperature sensor calibration values. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 204|
|Table|91.|Digital temperature sensor characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 205|
|Table|92.|VBATmonitoring characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 205|
|Table|93.|VBATcharging characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 205|
|Table|94.|Temperature monitoring characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 206|
|Table|95.|Voltage booster for analog switch characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 206|
|Table|96.|COMP characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 206|



DS13313 Rev 4 

9/257 

**List of tables** 

**STM32H723xE/G** 

|Table|97.|Operational amplifier characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 207|
|---|---|---|
|Table|98.|DFSDM measured timing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 210|
|Table|99.|DCMI characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 212|
|Table|100.|PSSI transmit characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 213|
|Table|101.|PSSI receive characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 213|
|Table|102.|LTDC characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 214|
|Table|103.|TIMx characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 216|
|Table|104.|LPTIMx characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 216|
|Table|105.|Minimum i2c_ker_ck frequency in all I2C modes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 217|
|Table|106.|I2C analog filter characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 217|
|Table|107.|USART characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 218|
|Table|108.|SPI characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 220|
|Table|109.|I2S dynamic characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 223|
|Table|110.|SAI characteristics  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 225|
|Table|111.|MDIO slave timing parameters . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 227|
|Table|112.|Dynamics characteristics: SD / MMC characteristics, VDD = 2.7 to 3.6 V . . . . . . . . . . . . 228|
|Table|113.|Dynamics characteristics: eMMC characteristics VDD = 1.71V to 1.9V. . . . . . . . . . . . . . 229|
|Table|114.|USB OTG_FS electrical characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 231|
|Table|115.|Dynamics characteristics: USB ULPI . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 231|
|Table|116.|Dynamics characteristics: Ethernet MAC signals for SMI  . . . . . . . . . . . . . . . . . . . . . . . . 232|
|Table|117.|Dynamics characteristics: Ethernet MAC signals for RMII . . . . . . . . . . . . . . . . . . . . . . . . 233|
|Table|118.|Dynamics characteristics: Ethernet MAC signals for MII . . . . . . . . . . . . . . . . . . . . . . . . . 234|
|Table|119.|Dynamics JTAG characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 235|
|Table|120.|Dynamics SWD characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 235|
|Table|121.|LQFP100 - Mechanical data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 238|
|Table|122.|TFBGA100 - Mechanical data  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 242|
|Table|123.|TFBGA100 - Example of PCB design rules (0.8 mm pitch BGA) . . . . . . . . . . . . . . . . . . . 243|
|Table|124.|LQFP144 - Mechanical data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 245|
|Table|125.|UFBGA - 144 balls, 7 x 7 mm, 0.50 mm pitch, ultra fine pitch ball grid array|
|||package mechanical data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 248|
|Table|126.|UFBGA144 recommended PCB design rules (0.50 mm pitch BGA)  . . . . . . . . . . . . . . . . 249|
|Table|127.|Thermal characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 250|
|Table|128.|Document revision history  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 254|



10/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**List of figures** 

## **List of figures** 

|Figure 1.|STM32H723xE/G block diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16|
|---|---|
|Figure 2.|Power-up/power-down sequence . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 25|
|Figure 3.|STM32H723xE/G bus matrix   . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 29|
|Figure 4.|TFBGA100 pinout  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 53|
|Figure 5.|LQFP100 pinout . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 54|
|Figure 6.|LQFP144 pinout . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 55|
|Figure 7.|UFBGA144 ballout . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 56|
|Figure 8.|Pin loading conditions. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109|
|Figure 9.|Pin input voltage . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 109|
|Figure 10.|Power supply scheme  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 110|
|Figure 11.|Current consumption measurement scheme . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 111|
|Figure 12.|External capacitor CEXT. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 115|
|Figure 13.|High-speed external clock source AC timing diagram  . . . . . . . . . . . . . . . . . . . . . . . . . . . 134|
|Figure 14.|Low-speed external clock source AC timing diagram. . . . . . . . . . . . . . . . . . . . . . . . . . . . 135|
|Figure 15.|Typical application with an 8 MHz crystal . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 137|
|Figure 16.|Typical application with a 32.768 kHz crystal . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 138|
|Figure 17.|VIL/VIH for all I/Os except BOOT0 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 150|
|Figure 18.|Recommended NRST pin protection . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 158|
|Figure 19.|Asynchronous non-multiplexed SRAM/PSRAM/NOR read waveforms . . . . . . . . . . . . . . 160|
|Figure 20.|Asynchronous non-multiplexed SRAM/PSRAM/NOR write waveforms . . . . . . . . . . . . . . 162|
|Figure 21.|Asynchronous multiplexed PSRAM/NOR read waveforms. . . . . . . . . . . . . . . . . . . . . . . . 164|
|Figure 22.|Synchronous non-multiplexed NOR/PSRAM read timings . . . . . . . . . . . . . . . . . . . . . . . . 167|
|Figure 23.|Synchronous non-multiplexed PSRAM write timings . . . . . . . . . . . . . . . . . . . . . . . . . . . . 169|
|Figure 24.|Synchronous multiplexed NOR/PSRAM read timings  . . . . . . . . . . . . . . . . . . . . . . . . . . . 171|
|Figure 25.|Synchronous multiplexed PSRAM write timings. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 173|
|Figure 26.|NAND controller waveforms for read access . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 175|
|Figure 27.|NAND controller waveforms for write access . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 176|
|Figure 28.|SDRAM read access waveforms (CL = 1) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 177|
|Figure 29.|SDRAM write access waveforms . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 179|
|Figure 30.|OCTOSPI SDR read/write timing diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 180|
|Figure 31.|OCTOSPI DTR mode timing diagram. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 181|
|Figure 32.|OCTOSPI Hyperbus clock timing diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 183|
|Figure 33.|OCTOSPI Hyperbus read timing diagram  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 183|
|Figure 34.|OCTOSPI Hyperbus write timing diagram  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 184|
|Figure 35.|ADC accuracy characteristics. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 191|
|Figure 36.|Typical connection diagram when using the ADC with FT/TT pins|
|featuring analog switch function191||
|Figure 37.|Power supply and reference decoupling (VREF+not connected to VDDA). . . . . . . . . . . . . 192|
|Figure 38.|Power supply and reference decoupling (VREF+connected to VDDA). . . . . . . . . . . . . . . . 192|
|Figure 39.|12-bit buffered /non-buffered DAC . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 202|
|Figure 40.|Channel transceiver timing diagrams . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 211|
|Figure 41.|DCMI timing diagram  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 212|
|Figure 42.|LCD-TFT horizontal timing diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 215|
|Figure 43.|LCD-TFT vertical timing diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 215|
|Figure 44.|USART timing diagram in master mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 219|
|Figure 45.|USART timing diagram in slave mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 219|
|Figure 46.|SPI timing diagram - slave mode and CPHA = 0 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 221|
|Figure 47.|SPI timing diagram - slave mode and CPHA = 1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 222|



DS13313 Rev 4 

11/257 

**List of figures** 

**STM32H723xE/G** 

|Figure|48.|SPI timing diagram - master mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 222|
|---|---|---|
|Figure|49.|I2S slave timing diagram (Philips protocol)(1). . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 224|
|Figure|50.|I2S master timing diagram (Philips protocol)(1). . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 224|
|Figure|51.|SAI master timing waveforms . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 226|
|Figure|52.|SAI slave timing waveforms . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 227|
|Figure|53.|MDIO slave timing diagram  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 228|
|Figure|54.|SD high-speed mode  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 230|
|Figure|55.|SD default mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 230|
|Figure|56.|SDMMC DDR mode . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 230|
|Figure|57.|ULPI timing diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 232|
|Figure|58.|Ethernet SMI timing diagram  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 233|
|Figure|59.|Ethernet RMII timing diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 233|
|Figure|60.|Ethernet MII timing diagram . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 234|
|Figure|61.|JTAG timing diagram  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 235|
|Figure|62.|SWD timing diagram. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 236|
|Figure|63.|LQFP100 - Outline(15). . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 238|
|Figure|64.|LQFP100 - Footprint example  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 240|
|Figure|65.|TFBGA100 - Outline(13) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 241|
|Figure|66.|TFBGA100 - Footprint example . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 243|
|Figure|67.|LQFP144 - Outline(15). . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 244|
|Figure|68.|LQFP144 - Footprint example  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 247|
|Figure|69.|UFBGA - 144 balls, 7 x 7 mm, 0.50 mm pitch, ultra fine pitch ball grid array|
|||package outline. . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 248|
|Figure|70.|UFBGA - 144 balls, 7 x 7 mm, 0.50 mm pitch, ultra fine pitch ball grid array|
|||package recommended footprint  . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 249|



12/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Introduction** 

## **1 Introduction** 

This document provides information on STM32H723xE/G microcontrollers, such as description, functional overview, pin assignment and definition, packaging, and ordering information. 

This document should be read in conjunction with the STM32H723xE/G reference manual (RM0468), available from the STMicroelectronics website _www.st.com_ . 

For information on the device errata with respect to the datasheet and reference manual, refer to the STM32H723 errata sheet (ES0491) available on the STMicroelectronics website _www.st.com_ . 

For information on the Arm[®(a)] Cortex[®] -M7 core, refer to the Cortex[®] -M7 Technical Reference Manual, available from the http://www.arm.com website. 

- a. Arm is a registered trademark of Arm Limited (or its subsidiaries) in the US and/or elsewhere. 

DS13313 Rev 4 

13/257 

**STM32H723xE/G** 

**Description** 

## **2 Description** 

STM32H723xE/G devices are based on the high-performance Arm[®] Cortex[®] -M7 32-bit RISC core operating at up to 550 MHz. The Cortex® -M7 core features a floating-point unit (FPU) which supports Arm[®] double-precision (IEEE 754 compliant) and single-precision data-processing instructions and data types. The Cortex -M7 core includes 32 Kbytes of instruction cache and 32 Kbytes of data cache. STM32H723xE/G devices support a full set of DSP instructions and a memory protection unit (MPU) to enhance application security. 

STM32H723xE/G devices incorporate high-speed embedded memories with up to 1 Mbyte of flash memory, up to 564 Kbytes of RAM (including 192 Kbytes that can be shared between ITCM and AXI, plus 64 Kbytes exclusively ITCM, plus 128 Kbytes exclusively AXI, 128 Kbyte DTCM, 48 Kbytes AHB and 4 Kbytes of backup RAM), as well as an extensive range of enhanced I/Os and peripherals connected to APB buses, AHB buses, 2x32-bit multi-AHB bus matrix and a multilayer AXI interconnect supporting internal and external memory access. To improve application robustness, all memories feature error code correction (one error correction, two error detections). 

The devices embed peripherals allowing mathematical/arithmetic function acceleration (CORDIC coprocessor for trigonometric functions and FMAC unit for filter functions). All the devices offer three ADCs, two DACs, two operational amplifiers, two ultra-low-power comparators, a low-power RTC, four general-purpose 32-bit timers, 12 general-purpose 16bit timers including two PWM timers for motor control, five low-power timers, a true random number generator (RNG). The devices support four digital filters for external sigma-delta modulators (DFSDM). They also feature standard and advanced communication interfaces. 

- Standard peripherals 

   - Five I[2] Cs 

   - Five USARTs, five UARTs, and one LPUART 

   - Six SPIs, four I[2] Ss. To achieve audio class accuracy, the I[2] S peripherals can be clocked by a dedicated internal audio PLL or by an external clock to allow synchronization (note that the five USARTs also provide SPI slave capability). 

   - Two SAI serial audio interfaces 

   - One SPDIFRX interface with four inputs 

   - One SWPMI (Single Wire Protocol Master Interface) 

   - Management Data Input/Output (MDIO) slaves 

   - Two SDMMC interfaces 

   - A USB OTG high-speed interface with full-speed capability (with the ULPI) 

   - Two FDCANs plus one TT-FDCAN interface 

   - An Ethernet interface 

   - Chrom-ART Accelerator 

   - HDMI-CEC 

14/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Description** 

- Advanced peripherals including 

   - A flexible memory control (FMC) interface 

   - Two Octo-SPI memory interfaces 

   - A camera interface for CMOS sensors 

   - An LCD-TFT display controller 

Refer to _Table 1: STM32H723xE/G features and peripheral counts_ for the list of peripherals available on each part number. 

STM32H723xE/G devices operate in the –40 to +85 °C ambient temperature range from a 1.62 to 3.6 V power supply. The supply voltage can drop down to 1.62 V by using an external power supervisor (see _Section 3.7.2: Power supply supervisor)_ and connecting the PDR_ON pin to VSS. Otherwise, the supply voltage must stay above 1.71 V with the embedded power voltage detector enabled. 

Dedicated supply inputs for USB are available to allow a greater power supply choice. 

A comprehensive set of power-saving modes allows the design of low-power applications. 

STM32H723xE/G devices are offered in several packages ranging from 100 to 144 pins/balls. The set of included peripherals changes with the device chosen. 

These features make STM32H723xE/G microcontrollers suitable for a wide range of applications: 

- Motor drive and application control 

- Medical equipment 

- Industrial applications: PLC, inverters, circuit breakers 

- Printers, and scanners 

- Alarm systems, video intercom, and HVAC 

- Home audio appliances 

- Mobile applications, Internet of Things 

- Wearable devices: smart watches. 

- _Figure 1_ shows the device block diagram. 

DS13313 Rev 4 

15/257 

**STM32H723xE/G** 

**Description** 

## **Figure 1. STM32H723xE/G block diagram** 

**==> picture [461 x 621] intentionally omitted <==**

**----- Start of picture text -----**<br>
peripheralsTo APB1-2  MII / RMII MDIO as AF CMD, CKas AFD123DIR, D0DIR, D[7:0], DP, DM, STP, NXT,ULPI:CK, D[7:0], DIR, ID, VBUS<br>AHB1       (275MHz)<br>D-TCM D-TCM<br>64KB 64K B I-TCM 64KBShared AXI DMA1 DMA2 ETHERMAC SDMMC2 OTG_HSPHY<br>NJTRST, JTDI, Arm  CPUAHB P 128 KB AXI I-TCM 192KBSRAM 8 StreamFIFOs 8 StreamFIFOs DMA/FIFO FIFO DMA/FIFO<br>JTCK/SWCLK JTAG/SW Cortex-M7 AXI/AHB12 (275MHz)<br>JTDO/SWDIO, JTDO 550 MHz AXIM 1 MB FLASH<br>TRACECLK ETM 32-bit AHB BUS-MATRIX<br>TRACED[3:0] I-Cache D-Cache FMC<br>MDMA32KB 32KB16 StreamsFIFOAHBS OCTOSPI1 signalsFMC_signals Mux1DMARNG SRAM116 KB SRAM216 KBADC1 Up to 20 analog inputs Most<br>CHROM-ART CORDIC ADC2 are common to ADC1 & 2<br>FIFO<br>(DMA2D) FMAC AHB/APB<br>LCD_VSYNC, LCD_DE, LCD_CLKLCD_B[7:0], LCD_HSYNC, LCD_R[7:0], LCD_G[7:0],  LCD-TFT FIFO OCTOSPI2 signals 32b16b TIM2TIM3 CH[4;1], ETR as AFCH[4;1], ETR as AF<br>WWDG 16b TIM4 CH[4;1], ETR as AF<br>AHB/APB DLYBOS1-2 32b TIM5 CH[4;1], ETR as AF<br>DLYBSD1 TIM6 16b 32b TIM23 CH[4;1], ETR as AF<br>D[7:0], D123DIR, D0DIR, CMD, CKas AF SDMMC1 FIFO AXI/AHB34 (275MHz) TIM7 16b 16b32b TIM24TIM12 CH[4;1], ETR as AFCH[2;1] as AF<br>DLYBSD2 AHB2 (275MHz) SWPMI 16b TIM13 CH1 as AF<br>HSYNC, VSYNC, PIXCLK, D[13:0] DCMI 16b TIM14 CH1 as AF<br>PDCK, DE, RDY, D[15:0] PSSI USART2<br>RX, TX, CK, CTS, RTS, DE as AF<br>USART3 RX, TX, CK, CTS, RTS, DE as AF<br>UART4 RX, TX, CTS, RTS, DE as AF<br>CKOUT, DATIN[7:0], CKIN[7:0] DFSDM UART5 RX, TX, CTS, RTS, DE as AF<br>SD_[A;B], SCK_[A;B], FS_[A;B],  SAI1 UART7 RX, TX, CTS, RTS, DE as AF<br>MCLK_[A;B],  D[3:1], CK[2:1] as AF<br>MOSI, MISO, SCK, NSS as AF SPI5 UART8 RX, TX, CTS, RTS, DE as AF<br>1 compl. chan.(TIM17_CH1N), TIM17 SPI2/I2S2 MOSI, MISO, SCK, NSS /SDO, SDI, CK, WS, MCK, as AF<br>1 chan. (TIM17_CH1, BKIN as AF SPI3/I2S3 MOSI, MISO, SCK, NSS /<br>1 chan. (TIM16_CH1, BKIN as AF1 compl. chan.(TIM16_CH1N), TIM16 I2C1/SMBUS SDO, SDI, CK, WS, MCK, as AFSCL, SDA, SMBA as AF<br>2 compl. chan.(TIM15_CH1[1:2]N), TIM15<br>2 chan. (TIM_CH15[1:2], BKIN as AF I2C2/SMBUS SCL, SDA, SMBA as AF<br>MOSI, MISO, SCK, NSS as AF SPI4<br>SDO, SDI, CK, WS, MCK, as AFMOSI, MISO, SCK, NSS / SPI1/I2S1 DMA I2C3/SMBUS SCL, SDA, SMBA as AF<br>Mux2 I2C5/SMBUS SCL, SDA, SMBA as AF<br>RX, TX, CTS, RTS, DE as AF UART9 AHB4 BDMA DAP USBCR<br>RX, TX, CK, CTS, RTS, DE as AF USART10<br>MDIOS MDC, MDIO as AF<br>RX, TX, CK, CTS, RTS, DE as AF USART6 32-bit AHB BUS-MATRIX RAM  TT-FDCAN1 TX, RX, RXFD_MODE,<br>RX, TX, CK, CTS, RTS, DE as AF USART1 I/F FDCAN2 TXFD_MODE as AFTX, RX, RXFD_MODE,<br>TXFD_MODE as AF<br>CH[1:4]N, CH[1:4], ETR, BKIN, BKIN2as AF TIM1/PWM 16b HSEM FDCAN3 TX, RX, RXFD_MODE, TXFD_MODE as AF<br>CH[1:4]N, CH[1:4], ETR, BKIN, BKIN2as AF TIM8/PWM 16b CRC 16 KB SRAM 4 KB BKP RAM SPDIFRX1 IN[1:4] as AF<br>Some common to ADC1 and 2    Up to 17 analog inputs  ADC3 HDMI-CEC CEC as AF<br>DAC OUT1, OUT2 as AF<br>PA..H[15:0] GPIO PORTA.. H<br>16b LPTIM1 IN1, IN2, ETR, OUT as AF<br>PJ,PK[11:0] GPIO PORTJ,K RCC  OPAMP1 VINM, VINP, VOUT as AF<br>Reset &<br>control OPAMP2 VINM, VINP, VOUT as AF<br>@VDD<br>MCLK_[A;B],  D[3:1], CK[2:1] as AFSD_[A;B], SCK_[A;B], FS_[A;B], COMPx_INP, COMPx_INM,  COMP1&2SAI4 VCORE BBgen + POWER MNGTVoltage  VDDVSS<br>COMPx_OUT as AF regulator VCAP, VDDLDO<br>OUT as AF LPTIM5 16b VREF AHB/APB 3.3 to 1.2V<br>OUT as AF LPTIM4 16b SYSCFG @VSW VBAT<br>OUT as AF LPTIM3 16b EXTI WKUP XTAL 32 kHz OSC32_INOSC32_OUT<br>SCL, SDA, SMBA as AF I2C4 RTC<br>SDO, SDI, CK, WS, MCK, as AFMOSI, MISO, SCK, NSS / SPI6/I2S6 Temperature IWDG HSI @VDDHSI RC AWUBackup registers TS, TAMP1, TAMP3, OUT, REFIN<br>RX, TX, CK, CTS, RTS as AF LPUART1 sensor HSI48 HSI48 RC<br>IN1, IN2, ETR, OUT as AF LPTIM2 16b CSILSI CSI RCLSI RC @VDD<br>XTAL OSC OSC_IN<br>PLL1+PLL2+PLL3 4- 48 MHz OSC_OUT<br>@VDD<br>resetPOR      SUPPLY SUPERVISIONPOR/PDR/BOR VDDA, VSSANRESET<br>Int PVD WKUP[1;2;4;6]<br>MSv52561V5<br>OCTOSPI1 AHB2 (275MHz) AHB1 (275<br>OCTOSPIM<br>z) H<br>OCTOSPI2<br> (138M 3 APB 64-bit AXI BUS-MATRIX<br>AHB3<br>AHB4<br>AHB/APB<br>FIFO<br>30 MHz<br>A P B 1<br>Digital filter<br>APB2   138 MHz (max)<br>AHB4<br>AHB4 AHB4_MEMD3 (275MHz)<br>10 KB SRAM APB1   138MHz (max)<br>AHB4<br>FIFO<br>AHB4 (275MHz)<br>AHB4<br>FIFO<br>AHB4 (275MHz)<br>PWRCTRL<br>LS<br>LS<br>APB4   138 MHz (max)<br>APB4   138MHz (max)<br>APB4   138 MHz (max)<br>**----- End of picture text -----**<br>


16/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Description** 

**Table 1. STM32H723xE/G features and peripheral counts** 

|**Peripherals**|**Peripherals**|**STM32H723**<br>**VGH/VEH**|**STM32H723**<br>**VGT/VET**|**STM32H723**<br>**ZGT/ZET**|**STM32H723**<br>**ZGI/ZEI**|
|---|---|---|---|---|---|
|Flash memory (Kbytes)(1)||1024 / 512|1024 / 512|1024 / 512|1024 / 512|
|SRAM (Kbytes)|SRAM mapped onto AXI bus|128||||
||SRAM1 (D2 domain)|16||||
||SRAM2 (D2 domain)|16||||
||SRAM4 (D3 domain)|16||||
|RAM shared between ITCM and AXI (Kbytes)||192||||
|TCM RAM (Kbytes)|ITCM RAM (instruction)|64||||
||DTCM RAM (data)|128||||
|Backup SRAM (Kbytes)||4||||
|FMC|Interface|1||||
||NOR flash<br>memory/RAM<br>controller|-|-|yes|yes|
||Multiplexed I/O<br>NOR flash<br>memory|yes|yes|yes|yes|
||16-bit NAND flash memory|yes|yes|yes|yes|
||16-bit SDRAM controller|-|-|yes|yes|
|GPIO||80|80|112|114|
|Octo-SPI interface||1|1|2|2|
|OTFDEC||no||||
|CORDIC||yes||||
|FMAC||yes||||
|Timers|General purpose 32 bits|4|4|4|4|
||General purpose 16 bits|10|10|10|10|
||Advanced control<br>(PWM)|2|2|2|2|
||Basic|2|2|2|2|
||Low-power|5|5|5|5|
||RTC|1|1|1|1|
||Window watchdog /<br>independent watchdog|2|2|2|2|
|Wakeup pins||4|4|4|4|
|Tamper pins||2|2|2|2|
|Random number generator||yes||||



DS13313 Rev 4 

17/257 

**STM32H723xE/G** 

**Description** 

**Table 1. STM32H723xE/G features and peripheral counts (continued)** 

|**Peripherals**|**Peripherals**|**STM32H723**<br>**VGH/VEH**|**STM32H723**<br>**VGT/VET**|**STM32H723**<br>**ZGT/ZET**|**STM32H723**<br>**ZGI/ZEI**|
|---|---|---|---|---|---|
|Cryptographic accelerator||no||||
|Communication<br>interfaces|SPI / I2S|5/4|5/4|6/4|6/4|
||I2C|5|5|5|5|
||USART/UART/<br>LPUART|5/5/1|5/5/1|5/5/1|5/5/1|
||SAI/PDM|2/2(2)|2/2(2)|2/2|2/2|
||SPDIFRX|1||||
||HDMI-CEC|1||||
||SWPMI|1||||
||MDIO|/1||||
||SDMMC|2||||
||FDCAN/TT-FDCAN|2/1|2/1|2/1|2/1|
||USB [OTG_HS(ULPI)/FS(PHY)]|1 [1/1]|1 [1/1]|1 [1/1]|1 [1/1]|
||Ethernet [MII/RMII]|1 [0/1]|1 [0/1]|1 [0/1]|1 [1/1]|
|Camera interface/PSSI||yes||||
|LCD-TFT||yes|yes|yes|yes|
|Chrom-ART Accelerator (DMA2D)||yes||||
|16-bit ADCs|Number of ADCs|2||||
||Number of direct<br>channelsADC1/ADC2|2/2|0|0|2/2|
||Number of fast channels<br>ADC1/ADC2|3/2|3/2|4/3|4/3|
||Number of slow channels<br>ADC1/ADC2|9/8|11/10|12/11|12/11|
|12-bit ADCs|Number of ADCs|1||||
||Number of direct channels|2|2|2|2|
||Number of fast channels|6|2|6|6|
||Number of slow channels|9|0|4|9|
|12-bit DAC|Present in IC|yes||||
||Number of channels|2||||
||Comparators|2||||
||Operational amplifiers|2||||
|DFSDM|Present in IC|yes||||
|Maximum CPU frequency||550 MHz||||
|USB separate supply pad||yes|-|yes|yes|



18/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Description** 

**Table 1. STM32H723xE/G features and peripheral counts (continued)** 

|**Peripherals**|**Peripherals**|**STM32H723**<br>**VGH/VEH**|**STM32H723**<br>**VGT/VET**|**STM32H723**<br>**ZGT/ZET**|**STM32H723**<br>**ZGI/ZEI**|
|---|---|---|---|---|---|
|USB internal regulator||-|-|-|-|
|LDO||yes||||
|SMPS step-down converter||-|-|-|-|
|Operating voltage||1.62 to<br>3.6 V|1.71 to<br>3.6 V|1.62 to 3.6 V||
|Operating<br>temperatures|Ambient temperature|-40°C to +85°C||||
||Junction temperature|-40°C to +125°C||||
|Package||TFBGA100|LQFP100|LQFP144|UFBGA144|



1. STM32H723xGy products have 1024 Kbytes of flash memory, whereas STM32H723xEy products have 512 Kbytes 

2. For limitations on peripheral features depending on packages, check the available pins/balls in _Table 7: STM32H723 pin and ball descriptions_ . 

DS13313 Rev 4 

19/257 

**STM32H723xE/G** 

**Functional overview** 

## **3 Functional overview** 

## **3.1 Arm[®] Cortex[®] -M7 with FPU** 

The Arm[®] Cortex[®] -M7 with double-precision FPU processor is the latest generation of Arm processors for embedded systems. It was developed to provide a low-cost platform that meets the needs of MCU implementation, with a reduced pin count and optimized power consumption, while delivering outstanding computational performance and low interrupt latency. 

The Cortex[®] -M7 processor is a highly efficient high-performance featuring: 

- Six-stage dual-issue pipeline 

- Dynamic branch prediction 

- Harvard architecture with L1 caches (32 Kbytes of I-cache and 32 Kbytes of D-cache) 

- 64-bit AXI interface 

- 64-bit ITCM interface 

- 2x32-bit DTCM interfaces 

The following memory interfaces are supported: 

- Separate Instruction and Data buses (Harvard Architecture) to optimize CPU latency 

- Tightly Coupled Memory (TCM) interface designed for fast and deterministic SRAM accesses 

- AXI Bus interface to optimize Burst transfers 

- Dedicated low-latency AHB-Lite peripheral bus (AHBP) to connect to peripherals. 

The processor supports a set of DSP instructions, which allow efficient signal processing and complex algorithm execution. 

It also supports single and double precision FPU (floating-point unit) speeds up software development by using metalanguage development tools, while avoiding saturation. 

_Figure 1_ shows the general block diagram of the STM32H723xE/G family. 

## **3.2 Memory protection unit (MPU)** 

The memory protection unit (MPU) manages the CPU access rights and the attributes of the system resources. It has to be programmed and enabled before use. Its main purposes are to prevent an untrusted user program to accidentally corrupt data used by the OS and/or by a privileged task, but also to protect data processes or read-protect memory regions. The MPU defines access rules for privileged accesses and user program accesses. It allows defining up to 16 protected regions that can in turn be divided into up to eight independent subregions, where region address, size, and attributes can be configured. The protection area ranges from 32 bytes to 4 Gbytes of addressable memory. When an unauthorized access is performed, a memory management exception is generated. 

20/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.3 Memories** 

## **3.3.1 Embedded flash memory** 

The STM32H723xE/G devices embed up to 1 Mbyte of flash memory that can be used for storing programs and data. 

The flash memory is organized as 266-bit flash words memory that can be used for storing both code and data constants. Each word consists of: 

- one flash word (eight words, 32 bytes, or 256 bits) 

- 10 ECC bits (single-error correction and double-error detection). 

- The flash memory is organized as follows: 

- up to 1 Mbyte of user flash memory block containing eight user sectors of 128 Kbytes (4 K flash memory words) 

- 128 Kbytes of system flash memory from which the device can boot 

- 2 Kbytes (64 flash words) of user option bytes for user configuration 

## **3.3.2** 

## **Embedded SRAM** 

All devices feature: 

- from 128 to 320 Kbytes of AXI-SRAM mapped onto the AXI bus on D1 domain 

- SRAM1 mapped on D2 domain: 16 Kbytes 

- SRAM2 mapped on D2 domain: 16 Kbytes 

- SRAM4 mapped on D3 domain: 16 Kbytes 

- 4 Kbytes of backup SRAM 

The content of this area is protected against possible unwanted write accesses, and can be retained in Standby or VBAT mode. 

- RAM mapped to TCM interface (ITCM and DTCM): 

Both ITCM and DTCM RAMs are zero wait state memories. They can be accessed either from the CPU or the MDMA (even in Sleep mode) through a specific AHB slave of the Cortex®-M7CPU(AHBSAHBP): 

- 

   - 64 to 256 Kbytes of ITCM-RAM (instruction RAM) 

   - This RAM is connected to an ITCM 64-bit interface designed for execution of critical real-time routines by the CPU. 

- 128 Kbytes of DTCM-RAM (2x 64-Kbyte DTCM-RAMs on 2x32-bit DTCM ports) The DTCM-RAM could be used for critical real-time data, such as interrupt service routines or stack/heap memory. Both DTCM-RAMs can be used in parallel (for load/store operations) thanks to the Cortex®-M7 dual issue capability. 

The MDMA can be used to load code or data in ITCM or DTCM RAMs. As reflected above, 192 Kbyte of RAM can be used either for AXI SRAM or ITCM, with a 64Kbyte granularity. 

DS13313 Rev 4 

21/257 

**STM32H723xE/G** 

**Functional overview** 

## **Error code correction (ECC)** 

Over the product lifetime, and/or due to external events such as radiations, invalid bits in memories may occur. They can be detected and corrected by ECC. This is an expected behavior that has to be managed at final-application software level in order to ensure data integrity through ECC algorithms implementation. 

SRAM data are protected by ECC: 

- 7 ECC bits are added per 32-bit word. 

- 8 ECC bits are added per 64-bit word for AXI-SRAM and ITCM-RAM. 

The ECC mechanism is based on the SECDED algorithm. It supports single-error correction and double-error detection. 

22/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.4 Boot modes** 

At startup, the boot memory space is selected by the BOOT pin and BOOT_ADDx option bytes, allowing to program any boot memory address from 0x0000 0000 to 0x3FFF FFFF, which includes: 

- All flash address space 

- All RAM address space: ITCM, DTCM RAMs and SRAMs 

- The system memory bootloader 

The bootloader is located in nonuser system memory. It is used to reprogram the flash memory through a serial interface (USART, I2C, SPI, FDCAN, USB-DFU). Refer to application note AN2606 “ _STM32 microcontroller system memory Boot mode”_ for details. 

## **3.5 CORDIC coprocessor (CORDIC)** 

The CORDIC coprocessor provides hardware acceleration of certain mathematical functions, notably trigonometric, commonly used in motor control, metering, signal processing and many other applications. 

It speeds up the calculation of these functions compared to a software implementation, allowing a lower operating frequency, or freeing up processor cycles in order to perform other tasks. 

The filter mathematical accelerator unit performs arithmetic operations on vectors. It comprises a multiplier/accumulator (MAC) unit, together with address generation logic, which allows it to index vector elements held in local memory. 

The unit includes support for circular buffers on input and output, which allows digital filters to be implemented. Both finite and infinite impulse response filters can be realized. 

The unit allows frequent or lengthy filtering operations to be offloaded from the CPU, freeing up the processor for other tasks. In many cases it can accelerate such calculations compared to a software implementation, resulting in a speed-up of time critical tasks. 

## **CORDIC features** 

- 24-bit CORDIC rotation engine 

- Circular and Hyperbolic modes 

- Rotation and Vectoring modes 

- Functions: Sine, Cosine, Sinh, Cosh, Atan, Atan2, Atanh, Modulus, Square root, Natural logarithm 

- Programmable precision up to 20-bit 

- Fast convergence: 4 bits per clock cycle 

- Supports 16-bit and 32-bit fixed point input and output formats 

- Low latency AHB slave interface 

- Results can be read as soon as ready without polling or interrupt 

- DMA read and write channels 

DS13313 Rev 4 

23/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.6 Filter mathematical accelerator (FMAC)** 

The filter mathematical accelerator unit performs arithmetic operations on vectors. It comprises a multiplier/accumulator (MAC) unit, together with address generation logic, which allows it to index vector elements held in local memory. 

The unit includes support for circular buffers on input and output, which allows digital filters to be implemented. Both finite and infinite impulse response filters can be realized. 

The unit allows frequent or lengthy filtering operations to be offloaded from the CPU, freeing up the processor for other tasks. In many cases it can accelerate such calculations compared to a software implementation, resulting in a speed-up of time critical tasks. 

## **FMAC features** 

- 16 x 16-bit multiplier 

- 24+2-bit accumulator with addition and subtraction 

- 16-bit input and output data 

- 256 x 16-bit local memory 

- Up to three areas can be defined in memory for data buffers (two inputs, one output), defined by programmable base address pointers and associated size registers 

- Input and output sample buffers can be circular 

- Buffer “watermark” feature reduces overhead in interrupt mode 

- Filter functions: FIR, IIR (direct form 1) 

- AHB slave interface 

- DMA read and write data channels 

## **3.7 Power supply management** 

## **3.7.1** 

## **Power supply scheme** 

STM32H723xE/G power supply voltages are the following: 

- VDD = 1.62 to 3.6 V: external power supply for I/Os, provided externally through VDD pins. 

- VDDLDO = 1.62 to 3.6 V: supply voltage for the internal regulator supplying VCORE 

- VDDA = 1.62 to 3.6 V: external analog power supplies for ADC, DAC, COMP and OPAMP. 

- VDD33USB: allows the support of a VDD supply different from 3.3 V while powering the USB transceiver with 3.3V on VDD33USB. 

- VBAT = 1.2 to 3.6 V: power supply for the VSW domain when VDD is not present. 

- VCAP: VCORE supply voltage, which values depend on voltage scaling (1.0 V, 1.1 V, 1.2 V or 1.35 V). They are configured through VOS bits in PWR_D3CR register. The VCORE domain is split into the following power domains that can be independently switch off. 

   - D1 domain containing some peripherals and the Cortex[®] -M7 core 

   - D2 domain containing a large part of the peripherals 

   - D3 domain containing some peripherals and the system control 

24/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

During power-up and power-down phases, the following power sequence requirements must be respected (see _Figure 2_ ): 

- When VDD is below VDDmin, other power supplies (VDDA, VDD33USB) must remain below VDD + 300 mV. 

- When VDD is above VDDmin, all power supplies are independent. 

During the power-down phase, VDD can temporarily become lower than other supplies only if the energy provided to the microcontroller remains below 1 mJ. This allows external decoupling capacitors to be discharged with different time constants during the power-down transient phase. 

## **Figure 2. Power-up/power-down sequence** 

**==> picture [405 x 226] intentionally omitted <==**

**----- Start of picture text -----**<br>
V<br>3.6<br>VDDX(1)<br>VDD<br>VBOR0<br>1<br>0.3<br>Power-on Operating mode Power-down time<br>Invalid supply area VDDX < VDD + 300 mV VDDX independent from VDD<br>MSv47490V1<br>**----- End of picture text -----**<br>


1. VDDx refers to any power supply among VDDA, VDD33USB. 

## **3.7.2 Power supply supervisor** 

The devices have an integrated power-on reset (POR)/ power-down reset (PDR) circuitry coupled with a brownout reset (BOR) circuitry: 

- Power-on reset (POR) 

   - The POR supervisor monitors VDD power supply and compares it to a fixed threshold. The devices remain in reset mode when VDD is below this threshold, 

- Power-down reset (PDR) 

   - The PDR supervisor monitors VDD power supply. A reset is generated when VDD drops below a fixed threshold. 

The PDR supervisor can be enabled/disabled through PDR_ON pin. 

- Brownout reset (BOR) 

   - The BOR supervisor monitors VDD power supply. Three BOR thresholds (from 2.1 to 2.7 V) can be configured through option bytes. A reset is generated when VDD drops below this threshold. 

DS13313 Rev 4 

25/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.7.3 Voltage regulator** 

The same voltage regulator supplies the three power domains (D1, D2, and D3). D1 and D2 can be independently switched off. 

Voltage regulator output can be adjusted according to application needs through six power supply levels: 

- Run mode (VOS0 to VOS3) 

   - 

      - Scale 0: boosted performance 

   - Scale 1: high performance 

   - Scale 2: medium performance and consumption 

   - Scale 3: optimized performance and low-power consumption 

- Stop mode (SVOS3 to SVOS5) 

   - Scale 3: peripheral with wake-up from Stop mode capabilities (UART, SPI, I2C, LPTIM) are operational 

   - Scale 4 and 5 where the peripheral with wake-up from Stop mode is disabled. The peripheral functionality is disabled but wake-up from Stop mode is possible through GPIO or asynchronous interrupt. 

## **3.8 Low-power strategy** 

There are several ways to reduce power consumption on STM32H723xE/G: 

- Decrease the dynamic power consumption by slowing down the system clocks even in Run mode and by individually clock gating the peripherals that are not used. 

- Save power when the CPU is idle, by selecting among the available low-power modes according to the user application needs. This allows the best compromise between short startup time and low power consumption to be achieved, according to the available wake-up sources. 

The devices feature several low-power modes: 

- CSleep (CPU clock stopped) 

- CStop (CPU subsystem clock stopped) 

- DStop (Domain bus matrix clock stopped) 

- Stop (system clock stopped) 

- DStandby (Domain powered down) 

- Standby (system powered down) 

CSleep and CStop low-power modes are entered by the MCU when executing the WFI (Wait for Interrupt) or WFE (Wait for Event) instructions, or when the SLEEPONEXIT bit of the Cortex[®] -Mx core is set after returning from an interrupt service routine. 

A domain can enter low-power mode (DStop or DStandby) when the processor, its subsystem, and the peripherals allocated in the domain enter low-power mode. 

If part of the domain is not in low-power mode, the domain remains in the current mode. 

Finally, the system can enter Stop or Standby when all EXTI wake-up sources are cleared and the power domains are in DStop or DStandby mode. 

26/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

**Table 2. System versus domain low-power mode** 

|**System power mode**|**D1 domain power mode**|**D2 domain power mode**|**D3 domain power mode**|
|---|---|---|---|
|Run|DRun/DStop/DStandby|DRun/DStop/DStandby|DRun|
|Stop|DStop/DStandby|DStop/DStandby|DStop|
|Standby|DStandby|DStandby|DStandby|



## **3.9 Reset and clock controller (RCC)** 

The clock and reset controller is located in D3 domain. The RCC manages the generation of all the clocks, as well as the clock gating and the control of the system and peripheral resets. It provides a high flexibility in the choice of clock sources and allows clock ratios to be applied to improve the power consumption. In addition, on some communication peripherals that are capable to work with two different clock domains (either a bus interface clock or a kernel peripheral clock), thus the system frequency can be changed without modifying the baud rate. 

## **3.9.1 Clock management** 

The devices embed four internal oscillators, two oscillators with external crystal or resonator, two internal oscillators with fast startup time and three PLLs. 

The RCC receives the following clock source inputs: 

- Internal oscillators: 

   - 64 MHz HSI clock 

   - 48 MHz RC oscillator 

   - 4 MHz CSI clock 

   - 32 kHz LSI clock 

- External oscillators: 

   - HSE clock: 4-50 MHz (generated from an external source) or 4-48 MHz(generated from a crystal/ceramic resonator) 

   - LSE clock: 32.768 kHz 

The RCC provides three PLLs: one for system clock, two for kernel clocks. 

The system starts on the HSI clock. The user application can then select the clock configuration. 

DS13313 Rev 4 

27/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.9.2 System reset sources** 

Power-on reset initializes all registers while system reset reinitializes the system except for the debug, part of the RCC and power controller status registers, as well as the backup power domain. 

A system reset is generated in the following cases: 

- Power-on reset (pwr_por_rst) 

- Brownout reset 

- Low level on NRST pin (external reset) 

- Window watchdog 

- Independent watchdog 

- Software reset 

- Low-power mode security reset 

- Exit from Standby 

## **3.10 General-purpose input/outputs (GPIOs)** 

Each of the GPIO pins can be configured by software as output (push-pull or open-drain, with or without pull-up or pull-down), as input (floating, with or without pull-up or pull-down) or as peripheral alternate function. Most of the GPIO pins are shared with digital or analog alternate functions. All GPIOs are high-current-capable and have speed selection to better manage internal noise, power consumption and electromagnetic emission. 

After reset, all GPIOs (except debug pins) are in Analog mode to reduce power consumption (refer to GPIOs register reset values in the device reference manual). 

The I/O configuration can be locked if needed by following a specific sequence in order to avoid spurious writing to the I/Os registers. 

## **3.11 Bus-interconnect matrix** 

The devices feature an AXI bus matrix, two AHB bus matrices and bus bridges that allow the interconnection of bus masters with bus slaves (see _Figure 3_ ). 

28/257 

DS13313 Rev 4 

## **Figure 3. STM32H723xE/G bus matrix** 

**==> picture [659 x 449] intentionally omitted <==**

**----- Start of picture text -----**<br>
AHBS<br>CPU ITCM<br>64 Kbyte<br>Cortex-M7<br>ITCM OR<br>32KBI$ 32KBD$ 192 KbyteDTCM DMA1 DMA2 EthernetMAC SDMMC2 USBHS1<br>128 Kbyte<br>SDMMC1 MDMA DMA2D LTDC<br>D1-to-D2 AHB<br>AXI SRAM<br>192K byte SRAM1 16<br>Kbyte<br>SRAM2 16<br>Kbyte<br>Flash A<br>Up to 1 Mbyte<br>AHB1<br>AXI SRAM<br>128 Kbyte<br>AHB2<br>OCTOSPI1<br>OCTOSPI2 APB1<br>FMC APB2<br>AHB3 APB3<br>64-bit AXI bus matrix 32-bit AHB bus matrix<br>D1 domain D2 domain<br>D2-to-D1 AHB<br>D2-to-D3 AHB<br>D1-to-D3 AHB 32-bit AHB bus matrix<br>BDMA<br>D3 domain<br>Legend<br>AHB4 APB4<br>TCM AHB<br>32-bit bus AXI APB SRAM4<br>64-bit bus Master interface 16 Kbyte<br>Bus multiplexer Slave interface Backup<br>SRAM<br>4 Kbyte<br>MSv65313V1<br>AXIM AHBP<br>MEM MEM<br>_ PERIPH _ PERIPH<br>DMA1 _ DMA2 _<br>DMA1 DMA2<br>DS13313 Rev 4<br>29/257<br>**----- End of picture text -----**<br>


**STM32H723xE/G** 

**Functional overview** 

## **3.12 DMA controllers** 

The devices feature four DMA instances and a DMA request router to unload CPU activity: 

- A master direct memory access (MDMA) 

   - The MDMA is a high-speed DMA controller, which is in charge of all types of memory transfers (peripheral to memory, memory to memory, memory to peripheral), without any CPU action. It features a master AXI interface and a dedicated AHB interface to access Cortex[®] -M7 TCM memories. 

The MDMA is located in D1 domain. It is able to interface with the other DMA controllers located in D2 domain to extend the standard DMA capabilities, or can manage peripheral DMA requests directly. 

Each of the 16 channels can perform single block transfers, repeated block transfers and linked list transfers. 

- Two dual-port DMAs (DMA1, DMA2) located in D2 domain, with FIFO and request router capabilities. 

- One basic DMA (BDMA) located in D3 domain, with request router capabilities. 

- A DMA request multiplexer (DMAMUX) 

   - The DMA request router could be considered as an extension of the DMA controller. It routes the DMA peripheral requests to the DMA controller itself. This allowing managing the DMA requests with a high flexibility, maximizing the number of DMA requests that run concurrently, as well as generating DMA requests from peripheral output trigger or DMA event. 

## **3.13 Chrom-ART Accelerator (DMA2D)** 

The Chrom-ART Accelerator (DMA2D) is a specialized DMA dedicated to image manipulation. It can perform the following operations: 

- Filling a part or the whole of a destination image with a specific color 

- Copying a part or the whole of a source image into a part or the whole of a destination image 

- Copying a part or the whole of a source image into a part or the whole of a destination image with a pixel format conversion 

- Blending a part and/or two complete source images with different pixel format and copy the result into a part or the whole of a destination image with a different color format. 

- All the classical color coding schemes are supported from 4-bit up to 32-bit per pixel with indexed or direct color mode, including block based YCbCr to handle JPEG decoder output. 

- The DMA2D has its own dedicated memories for CLUTs (color look-up tables). 

An interrupt can be generated when an operation is complete or at a programmed watermark. 

All the operations are fully automated and are running independently from the CPU or the DMAs. 

30/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.14 Nested vectored interrupt controller (NVIC)** 

The devices embed a nested vectored interrupt controller, which is able to manage 16 priority levels, and handle up to 140 maskable interrupt channels plus the 16 interrupt lines of the Cortex[®] -M7 with FPU core. 

- Closely coupled NVIC gives low-latency interrupt processing 

- Interrupt entry vector table address passed directly to the core 

- Allows early processing of interrupts 

- Processing of late arriving, higher-priority interrupts 

- Support tail chaining 

- Processor context automatically saved on interrupt entry, and restored on interrupt exit with no instruction overhead 

This hardware block provides flexible interrupt management features with minimum interrupt latency. 

## **3.15 Extended interrupt and event controller (EXTI)** 

The EXTI controller performs interrupt and event management. In addition, it can wake up the processor, power domains and/or D3 domain from Stop mode. 

The EXTI handles up to 80 independent event/interrupt lines split as 26 configurable events and 54 direct events. 

Configurable events have dedicated pending flags, active edge selection, and software trigger capable. 

Direct events provide interrupts or events from peripherals having a status flag. 

## **3.16** 

## **Cyclic redundancy check calculation unit (CRC)** 

The CRC (cyclic redundancy check) calculation unit is used to get a CRC code using a programmable polynomial. 

Among other applications, CRC-based techniques are used to verify data transmission or storage integrity. In the scope of the EN/IEC 60335-1 standard, they offer a means of verifying the flash memory integrity. The CRC calculation unit helps compute a signature of the software during runtime, to be compared with a reference signature generated at linktime and stored at a given memory location. 

DS13313 Rev 4 

31/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.17 Flexible memory controller (FMC)** 

The FMC controller main features are the following: 

- Interface with static-memory mapped devices including: 

   - Static random access memory (SRAM) 

   - NOR flash memory/OneNAND flash memory 

   - PSRAM (four memory banks) 

   - NAND flash memory with ECC hardware to check up to 8 Kbytes of data 

- Interface with synchronous DRAM (SDRAM/Mobile LPSDR SDRAM) memories 

- 8-,16-bit data bus width 

- Independent Chip Select control for each memory bank 

- Independent configuration for each memory bank 

- Write FIFO 

- Read FIFO for SDRAM controller 

- The maximum FMC_CLK/FMC_SDCLK frequency for synchronous accesses is the FMC kernel clock divided by 2. 

## **3.18 Octo-SPI memory interface (OCTOSPI)** 

The OCTOSPI is a specialized communication interface targeting single, dual, quad, or octal SPI memories. The STM32H723xE/G embeds two separate Octo-SPI interfaces. 

Each OCTOSPI instance supports single/dual/quad/octal SPI formats. multiplexing of single/dual/quad/octal SPI over the same bus can be achieved using the integrated OctoSPI I/O manager (OCTOSPIM). 

The OCTOSPI can operate in any of the three following modes: 

- Indirect mode: all the operations are performed using the OCTOSPI registers 

- Status-polling mode: the external memory status register is periodically read and an interrupt can be generated in case of flag setting 

- Memory-mapped mode: the external memory is memory mapped and it is seen by the system as if it was an internal memory supporting both read and write operations. 

The OCTOSPI supports two frame formats supported by most external serial memories such as serial PSRAMs, serial NAND and serial NOR flash memories, Hyper RAMs and Hyper flash memories. 

Multichip package (MCP) combining any of the above mentioned memory types can also be supported. 

- The classical frame format with the command, address, alternate byte, dummy cycles, and data phase 

- The HyperBus™ frame format. 

32/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.19 Analog-to-digital converters (ADCs)** 

STM32H723xE/G devices embed three analog-to-digital converters, two of 16-bit resolution, and the third of 12-bit resolution. The 16-bit resolution ADCs can be configured as 16, 14, 12, 10 or 8 bits. The 12-bit resolution ADC can be configured to 12, 10 or 8 bits. 

Each ADC shares up to 20 external channels, performing conversions in Single-shot or Scan mode. In Scan mode, automatic conversion is performed on a selected group of analog inputs. 

Additional logic functions embedded in the ADC interface allow: 

- simultaneous sample and hold 

- Interleaved sample and hold 

The ADC can be served by the DMA controller, thus allowing automatic transfer of ADC converted values to a destination location without any software action. 

In addition, an analog watchdog feature can accurately monitor the converted voltage of one, some, or all selected channels. An interrupt is generated when the converted voltage is outside the programmed thresholds. 

To synchronize A/D conversion and timers, the ADCs can be triggered by any of the TIM1, TIM2, TIM3, TIM4, TIM6, TIM8, TIM15, TIM23, TIM24, and LPTIM1 timers. 

## **3.20 Temperature sensor** 

STM32H723xE/G devices embed a temperature sensor that generates a voltage (VTS) that varies linearly with the temperature. This temperature sensor is internally connected to ADC3_IN17. The conversion range is between 1.7 V and 3.6 V. It can measure the device − junction temperature ranging from 40 to +125°C. 

The temperature sensor have a good linearity, but it has to be calibrated to obtain a good overall accuracy of the temperature measurement. As the temperature sensor offset varies from chip to chip due to process variation, the uncalibrated internal temperature sensor is suitable for applications that detect temperature changes only. To improve the accuracy of the temperature sensor measurement, each device is individually factory-calibrated by ST. The temperature sensor factory calibration data are stored by ST in the system memory area, which is accessible in read-only mode. 

## **3.21** 

## **Digital temperature sensor (DTS)** 

STM32H723xE/G devices embed a sensor that converts the temperature into a square wave the frequency of which is proportional to the temperature. The PCLK or the LSE clock can be used as the reference clock for the measurements. A formula given in the product reference manual allows calculation of the temperature according to the measured frequency stored in the DTS_DR register. 

DS13313 Rev 4 

33/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.22 VBAT operation** 

The VBAT power domain contains the RTC, the backup registers, and the backup SRAM. 

To optimize battery duration, this power domain is supplied by VDD when available or by the voltage applied on VBAT pin (when VDD supply is not present). VBAT power is switched when the PDR detects that VDD dropped below the PDR level. 

The voltage on the VBAT pin could be provided by an external battery, a supercapacitor or directly by VDD, in which case, the VBAT mode is not functional. 

VBAT operation is activated when VDD is not present. 

The VBAT pin supplies the RTC, the backup registers, and the backup SRAM. 

_Note: When the microcontroller is supplied from VBAT, external interrupts and RTC alarm/events do not exit it from VBAT operation._ 

_When PDR_ON pin is connected to VSS (Internal Reset OFF), the VBAT functionality is no more available and VBAT pin should be connected to VDD._ 

## **3.23 Digital-to-analog converters (DAC)** 

The two 12-bit buffered DAC channels can be used to convert two digital signals into two analog voltage signal outputs. 

This dual digital interface supports the following features: 

- two DAC converters: one for each output channel 

- 8-bit or 12-bit monotonic output 

- left or right data alignment in 12-bit mode 

- synchronized update capability 

- noise-wave generation 

- triangular-wave generation 

- dual DAC channel independent or simultaneous conversions 

- DMA capability for each channel including DMA underrun error detection 

- external triggers for conversion 

- input voltage reference VREF+ or internal VREFBUF reference. 

The DAC channels are triggered through the timer update outputs that are also connected to different DMA streams. 

34/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.24 Ultra-low-power comparators (COMP)** 

STM32H723xE/G devices embed two rail-to-rail comparators (COMP1 and COMP2). They feature programmable reference voltage (internal or external), hysteresis, and speed (low speed for low-power) as well as selectable output polarity. 

The reference voltage can be one of the following: 

- An external I/O 

- A DAC output channel 

- An internal reference voltage or submultiple (1/4, 1/2, 3/4). 

All comparators can wake up from Stop mode, generate interrupts and breaks for the timers, and be combined into a window comparator. 

## **3.25 Operational amplifiers (OPAMP)** 

STM32H723xE/G devices embed two rail-to-rail operational amplifiers (OPAMP1 and OPAMP2) with external or internal follower routing and PGA capability. 

The operational amplifier main features are: 

- PGA with a noninverting gain ranging of 2, 4, 8 or 16 or inverting gain ranging of -1, -3, -7 or -15 

- One positive input connected to DAC 

- Output connected to internal ADC 

- Low input bias current down to 1 nA 

- Low input offset voltage down to 1.5 mV 

- Gain bandwidth up to 7.3 MHz 

The devices embed two operational amplifiers (OPAMP1 and OPAMP2) with two inputs and one output each. These three I/Os can be connected to the external pins, thus enabling any type of external interconnections. The operational amplifiers can be configured internally as a follower, as an amplifier with a noninverting gain ranging from 2 to 16 or with inverting gain ranging from -1 to -15. 

DS13313 Rev 4 

35/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.26 Digital filter for sigma-delta modulators (DFSDM)** 

The devices embed one DFSDM with four digital filters modules and eight external input serial channels (transceivers) or alternately eight internal parallel inputs support. 

The DFSDM peripheral is dedicated to interface the external Σ∆ modulators to microcontroller and then to perform digital filtering of the received data streams (which represent analog value on Σ∆ modulators inputs). DFSDM can also interface PDM (Pulse Density Modulation) microphones and perform PDM to PCM conversion and filtering in hardware. DFSDM features optional parallel data stream inputs from internal ADC peripherals or microcontroller memory (through DMA/CPU transfers into DFSDM). 

DFSDM transceivers support several serial interface formats (to support various Σ∆ modulators). DFSDM digital filter modules perform digital processing according to userselected filter parameters with up to 24-bit final ADC resolution. 

The DFSDM peripheral supports: 

- 8 multiplexed input digital serial channels: 

   - configurable SPI interface to connect various SD modulators 

   - configurable Manchester coded 1 wire interface support 

   - PDM (Pulse Density Modulation) microphone input support 

   - maximum input clock frequency up to 20 MHz (10 MHz for Manchester coding) 

   - 

      - clock output for SD modulators: 0..20 MHz 

- alternative inputs from eight internal digital parallel channels (up to 16-bit input resolution): 

   - 

      - internal sources: ADC data or memory data streams (DMA) 

- 4 digital filter modules with adjustable digital signal processing: 

   - Sinc[x] filter: filter order/type (1..5), oversampling ratio (up to 1..1024) 

   - integrator: oversampling ratio (1..256) 

- up to 24-bit output data resolution, signed output data format 

- automatic data offset correction (offset stored in register by user) 

- continuous or single conversion 

- start-of-conversion triggered by: 

   - software trigger 

   - 

   - 

      - internal timers 

      - external events 

   - start-of-conversion synchronously with first digital filter module (DFSDM0) 

- analog watchdog feature: 

   - low value and high value data threshold registers 

   - dedicated configurable Sincx digital filter (order = 1..3, oversampling ratio = 1..32) 

   - input from final output data or from selected input digital serial channels 

   - continuous monitoring independently from standard conversion 

- short circuit detector to detect saturated analog input values (bottom and top range): 

   - up to 8-bit counter to detect 1..256 consecutive 0’s or 1’s on serial data stream 

   - monitoring continuously each input serial channel 

- break signal generation on analog watchdog event or on short circuit detector event 

36/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

- extremes detector: 

   - storage of minimum and maximum values of final conversion data 

   - refreshed by software 

- DMA capability to read the final conversion data 

- interrupts: end of conversion, overrun, analog watchdog, short circuit, input serial channel clock absence 

- “regular” or “injected” conversions: 

   - “regular” conversions can be requested at any time or even in Continuous mode without having any impact on the timing of “injected” conversions 

   - “injected” conversions for precise timing and with high conversion priority 

- Pulse skipper feature to support beamforming applications (delay-line like behavior). 

**Table 3. DFSDM implementation** 

|**DFSDM features**|**DFSDM1**|
|---|---|
|Number of filters|4|
|Number of input<br>transceivers/channels|8|
|Internal ADC parallel input|X|
|Number of external triggers|16|
|Regular channel information in<br>identification register|X|



DS13313 Rev 4 

37/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.27 Digital camera interface (DCMI)** 

The devices embed a camera interface that can connect with camera modules and CMOS sensors through an 8-bit to 14-bit parallel interface, to receive video data. The camera interface can achieve a data transfer rate up to 140 Mbyte/s using an 80 MHz pixel clock. It features: 

- Programmable polarity for the input pixel clock and synchronization signals 

- Parallel data communication can be 8-, 10-, 12-, or 14-bit 

- Supports 8-bit progressive video monochrome or raw bayer format, YCbCr 4:2:2 progressive video, RGB 565 progressive video or compressed data (like JPEG) 

- Supports Continuous mode or Snapshot (a single frame) mode 

- Capability to automatically crop the image 

## **3.28 PSSI** 

The PSSI is a generic synchronous 8-/16-bit parallel data input/output slave interface. It allows the transmitter to send a data valid signal to indicate when the data is valid, and the receiver to output a flow control signal to indicate when it is ready to sample the data. 

The main PSSI features are: 

- Slave mode operation 

- 8- or 16-bit parallel data input or output 

- 8-word (32-byte) FIFO 

- Data enable (DE) alternate function input and Ready (RDY) alternate function output. 

When enabled, these signals can either allow the transmitter to indicate when the data is valid or the receiver to indicate when it is ready to sample the data, or both. 

The PSSI shares most of its circuitry with the digital camera interface (DCMI). It therefore cannot be used simultaneously with the DCMI. 

## **3.29** 

## **LCD-TFT controller** 

The LCD-TFT display controller provides a 24-bit parallel digital RGB (Red, Green, Blue) and delivers all signals to interface directly to a broad range of LCD and TFT panels up to XGA (1024 x 768) resolution with the following features: 

- 2 display layers with dedicated FIFO (64x64-bit) 

- Color look-up table (CLUT) up to 256 colors (256x24-bit) per layer 

- Up to eight input color formats selectable per layer 

- Flexible blending between two layers using alpha value (per pixel or constant) 

- Flexible programmable parameters for each layer 

- Color keying (transparency color) 

- Up to four programmable interrupt events 

- AXI master interface with burst of 16 words 

38/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.30 True random number generator (RNG)** 

The RNG is a true random number generator that provides full entropy outputs to the application as 32-bit samples. It is composed of a live entropy source (analog) and an internal conditioning component. 

The RNG can be used to construct a nondeterministic random bit generator (NDRBG), as a NIST SP 800-90B compliant entropy source. 

The RNG true random number generator has been tested using German BSI statistical tests of AIS-31 (T0 to T8), and NIST SP800-90B statistical test suite. 

DS13313 Rev 4 

39/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.31 Timers and watchdogs** 

The devices include two advanced-control timers, twelve general-purpose timers, two basic timers, five low-power timers, two watchdogs and a SysTick timer. 

All timer counters can be frozen in Debug mode. 

_Table 4_ compares the features of the advanced-control, general-purpose and basic timers. 

**Table 4. Timer feature comparison** 

|**Timer**<br>**type**|**Timer**|**Counter**<br>**resolution**|**Counter**<br>**type**|**Prescaler**<br>**factor**|**DMA**<br>**request**<br>**generation**|**Capture/**<br>**compare**<br>**channels**|**Comple-**<br>**mentary**<br>**output**|**Max**<br>**interface**<br>**clock**<br>**(MHz)**|**Max**<br>**timer**<br>**clock**<br>**(MHz)**<br>**(1)**|
|---|---|---|---|---|---|---|---|---|---|
|Advanced<br>-control|TIM1,<br>TIM8|16-bit|Up,<br>Down,<br>Up/down|Any<br>integer<br>between 1<br>and<br>65536|Yes|4|Yes|137.5|275|
|General<br>purpose|TIM2,<br>TIM5,<br>TIM23,<br>TIM24|32-bit|Up,<br>Down,<br>Up/down|Any<br>integer<br>between 1<br>and<br>65536|Yes|4|No|137.5|275|
||TIM3,<br>TIM4|16-bit|Up,<br>Down,<br>Up/down|Any<br>integer<br>between 1<br>and<br>65536|Yes|4|No|137.5|275|
||TIM12|16-bit|Up|Any<br>integer<br>between 1<br>and<br>65536|No|2|No|137.5|275|
||TIM13,<br>TIM14|16-bit|Up|Any<br>integer<br>between 1<br>and<br>65536|No|1|No|137.5|275|
||TIM15|16-bit|Up|Any<br>integer<br>between 1<br>and<br>65536|Yes|2|1|137.5|275|
||TIM16,<br>TIM17|16-bit|Up|Any<br>integer<br>between 1<br>and<br>65536|Yes|1|1|137.5|275|



40/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

**Table 4. Timer feature comparison (continued)** 

|**Timer**<br>**type**|**Timer**|**Counter**<br>**resolution**|**Counter**<br>**type**|**Prescaler**<br>**factor**|**DMA**<br>**request**<br>**generation**|**Capture/**<br>**compare**<br>**channels**|**Comple-**<br>**mentary**<br>**output**|**Max**<br>**interface**<br>**clock**<br>**(MHz)**|**Max**<br>**timer**<br>**clock**<br>**(MHz)**<br>**(1)**|
|---|---|---|---|---|---|---|---|---|---|
|Basic|TIM6,<br>TIM7|16-bit|Up|Any<br>integer<br>between 1<br>and<br>65536|Yes|0|No|137.5|275|
|Low-<br>power<br>timer|LPTIM1,<br>LPTIM2,<br>LPTIM3,<br>LPTIM4,<br>LPTIM5|16-bit|Up|1, 2, 4, 8,<br>16, 32,<br>64, 128|No|0|No|137.5|275|



1. The maximum timer clock is up to 550 MHz depending on theTIMPRE bit in the RCC_CFGR register and D2PRE1/2 bits in RCC_D2CFGR register. 

DS13313 Rev 4 

41/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.31.1 Advanced-control timers (TIM1, TIM8)** 

The advanced-control timers (TIM1, TIM8) can be seen as three-phase PWM generators multiplexed on six channels. They have complementary PWM outputs with programmable inserted dead times. They can also be considered as complete general-purpose timers. Their four independent channels can be used for: 

- Input capture 

- Output compare 

- PWM generation (Edge- or center-aligned modes) 

- One-pulse mode output 

If configured as standard 16-bit timers, they have the same features as the general-purpose TIMx timers. If configured as 16-bit PWM generators, they have full modulation capability (0100%). 

The advanced-control timer can work together with the TIMx timers via the Timer Link feature for synchronization or event chaining. 

TIM1 and TIM8 support independent DMA request generation. 

## **3.31.2** 

## **General-purpose timers (TIMx)** 

There are 10 synchronizable general-purpose timers embedded in the STM32H723xE/G devices (see _Table 4: Timer feature comparison_ for differences). 

- **TIM2, TIM3, TIM4, TIM5, TIM23, TIM24** 

   - The devices include four full-featured general-purpose timers: TIM2, TIM3, TIM4, TIM5, TIM23 and TIM24. TIM2, TIM5, TIM23 and TIM24 are based on a 32-bit autoreload up/downcounter and a 16-bit prescaler while TIM3 and TIM4 are based on a 16-bit autoreload up/downcounter and a 16-bit prescaler. All timers feature 4 independent channels for input capture/output compare, PWM or One-pulse mode output. This gives up to 24 input capture/output compare/PWMs on the largest packages. 

TIM2, TIM3, TIM4, TIM5, TIM23 and TIM24 general-purpose timers can work together, or with the other general-purpose timers and the advanced-control timers TIM1 and TIM8 via the Timer Link feature for synchronization or event chaining. 

Any of these general-purpose timers can be used to generate PWM outputs. TIM2, TIM3, TIM4, TIM5, TIM23, and TIM24 all have independent DMA request generation. They are capable of handling quadrature (incremental) encoder signals and the digital outputs from one to four hall-effect sensors. 

- **TIM12, TIM13, TIM14, TIM15, TIM16, TIM17** 

These timers are based on a 16-bit autoreload upcounter and a 16-bit prescaler. TIM13, TIM14, TIM16 and TIM17 feature one independent channel, whereas TIM12 and TIM15 have two independent channels for input capture/output compare, PWM or One-pulse mode output. They can be synchronized with the TIM2, TIM3, TIM4, TIM5, TIM23, and TIM24 full-featured general-purpose timers or used as simple time bases. 

42/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.31.3 Basic timers TIM6 and TIM7** 

These timers are mainly used for DAC trigger and waveform generation. They can also be used as a generic 16-bit time base. 

TIM6 and TIM7 support independent DMA request generation. 

## **3.31.4** 

## **Low-power timers (LPTIM1, LPTIM2, LPTIM3, LPTIM4, LPTIM5)** 

The low-power timers have an independent clock and is running also in Stop mode if it is clocked by LSE, LSI or an external clock. It is able to wake up the devices from Stop mode. 

This low-power timer supports the following features: 

- 16-bit up counter with 16-bit autoreload register 

- 16-bit compare register 

- Configurable output: pulse, PWM 

- Continuous / One-shot mode 

- Selectable software / hardware input trigger 

- Selectable clock source: 

- Internal clock source: LSE, LSI, HSI or APB clock 

- External clock source over LPTIM input (working even with no internal clock source running, used by the Pulse Counter Application) 

- Programmable digital glitch filter 

- Encoder mode 

## **3.31.5 Independent watchdog** 

The independent watchdog is based on a 12-bit downcounter and 8-bit prescaler. It is clocked from an independent 32 kHz internal RC and as it operates independently from the main clock, it can operate in Stop and Standby modes. It can be used either as a watchdog to reset the device when a problem occurs, or as a free-running timer for application timeout management. It is hardware- or software-configurable through the option bytes. 

A window option allows the device to be reset when a reload operation is made too early after the previous reload. 

## **3.31.6** 

## **Window watchdog** 

The window watchdog is based on a 7-bit downcounter that can be set as free-running. It can be used as a watchdog to reset the device when a problem occurs. It is clocked from the main clock. It has an early warning interrupt capability and the counter can be frozen in Debug mode. 

## **3.31.7** 

## **SysTick timer** 

This timer is dedicated to real-time operating systems, but could also be used as a standard down counter. It features: 

- A 24-bit down counter 

- Autoreload capability 

- Maskable system interrupt generation when the counter reaches 0 

- Programmable clock source. 

DS13313 Rev 4 

43/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.32 Real-time clock (RTC), backup SRAM and backup registers** 

The RTC is an independent BCD timer/counter. It supports the following features: 

- Calendar with subsecond, seconds, minutes, hours (12 or 24 format), week day, date, month, year, in BCD (binary-coded decimal) format. 

- Automatic correction for 28, 29 (leap year), 30, and 31 days of the month. 

- Two programmable alarms. 

- On-the-fly correction from 1 to 32767 RTC clock pulses. This can be used to synchronize it with a master clock. 

- Reference clock detection: a more precise second source clock (50 or 60 Hz) can be used to enhance the calendar precision. 

- Digital calibration circuit with 0.95 ppm resolution, to compensate for quartz crystal inaccuracy. 

- Three anti-tamper detection pins with programmable filter. 

- Timestamp feature which can be used to save the calendar content. This function can be triggered by an event on the timestamp pin, or by a tamper event, or by a switch to VBAT mode. 

- 17-bit autoreload wake-up timer (WUT) for periodic events with programmable resolution and period. 

The RTC and the 32 backup registers are supplied through a switch that takes power either from the VDD supply when present or from the VBAT pin. 

The backup registers are 32-bit registers used to store 128 bytes of user application data when VDD power is not present. They are not reset by a system or power reset, or when the device wakes up from Standby mode. 

The RTC clock sources can be: 

- A 32.768 kHz external crystal (LSE) 

- An external resonator or oscillator (LSE) 

- The internal low-power RC oscillator (LSI, with typical frequency of 32 kHz) 

- The high-speed external clock (HSE) divided by 32. 

The RTC is functional in VBAT mode and in all low-power modes when it is clocked by the LSE. When clocked by the LSI, the RTC is not functional in VBAT mode, but is functional in all low-power modes. 

All RTC events (Alarm, wake-up timer, timestamp or tamper) can generate an interrupt and wake up the device from the low-power modes. 

44/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.33 Inter-integrated circuit interface (I2C)** 

STM32H723xE/G devices embed five I[2] C interfaces. 

The I[2] C bus interface handles communications between the microcontroller and the serial I[2] C bus. It controls all I[2] C bus-specific sequencing, protocol, arbitration and timing. 

The I2C peripheral supports: 

- I[2] C-bus specification and user manual rev. 5 compatibility: 

   - Slave and master modes, multimaster capability 

   - Standard-mode (Sm), with a bitrate up to 100 kbit/s 

   - Fast-mode (Fm), with a bitrate up to 400 kbit/s 

   - Fast-mode Plus (Fm+), with a bitrate up to 1 Mbit/s and 20 mA output drive I/Os 

   - 7-bit and 10-bit addressing mode, multiple 7-bit slave addresses 

   - Programmable setup and hold times 

   - 

      - Optional clock stretching 

- System Management Bus (SMBus) specification rev 2.0 compatibility: 

   - Hardware PEC (Packet Error Checking) generation and verification with ACK control 

   - Address resolution protocol (ARP) support 

   - SMBus alert 

- Power system management protocol (PMBus[TM] ) specification rev 1.1 compatibility 

- Independent clock: a choice of independent clock sources allowing the I2C communication speed to be independent from the PCLK reprogramming. 

- Wake up from Stop mode on address match 

- Programmable analog and digital noise filters 

- 1-byte buffer with DMA capability 

## **3.34 Universal synchronous/asynchronous receiver transmitter (USART)** 

STM32H723xE/G devices have five embedded universal synchronous receiver transmitters (USART1, USART2, USART3, USART6, and USART10) and five universal asynchronous receiver transmitters (UART4, UART5, UART7, UART8, and UART9). Refer to _Table 5: USART features_ for a summary of USARTx and UARTx features. 

These interfaces provide asynchronous communication, IrDA SIR ENDEC support, multiprocessor communication mode, single-wire half-duplex communication mode and have LIN master/slave capability. They provide hardware management of the CTS and RTS signals, and RS485 Driver Enable. They are able to communicate at speeds of up to 17 Mbit/s. 

USART1, USART2, USART3, USART6, and USART10 also provide Smartcard mode (ISO 7816 compliant) and SPI-like communication capability. 

The USARTs embed a Transmit FIFO (TXFIFO) and a Receive FIFO (RXFIFO). FIFO mode is enabled by software and is disabled by default. 

DS13313 Rev 4 

45/257 

**STM32H723xE/G** 

**Functional overview** 

All USART have a clock domain independent from the CPU clock, allowing the USARTx to wake up the MCU from Stop mode. The wake-up from Stop mode is programmable and can be done on: 

- Start bit detection 

- Any received data frame 

- A specific programmed data frame 

- Specific TXFIFO/RXFIFO status when FIFO mode is enabled. 

All USART interfaces can be served by the DMA controller. 

**Table 5. USART features** 

|**USART modes/features(1)**|**USART1/2/3/6/10**|**UART4/5/7/8/9**|
|---|---|---|
|Hardware flow control for modem|X|X|
|Continuous communication using DMA|X|X|
|Multiprocessor communication|X|X|
|Synchronous mode (master/slave)|X|-|
|Smartcard mode|X|-|
|Single-wire half-duplex communication|X|X|
|IrDA SIR ENDEC block|X|X|
|LIN mode|X|X|
|Dual clock domain and wake-up from low power mode|X|X|
|Receiver timeout interrupt|X|X|
|Modbus communication|X|X|
|Auto baud rate detection|X|X|
|Driver Enable|X|X|
|USART data length|7, 8 and 9 bits||
|Tx/Rx FIFO|X|X|
|Tx/Rx FIFO size|16||



1. X = supported. 

## **3.35 Low-power universal asynchronous receiver transmitter (LPUART)** 

The device embeds one Low-Power UART (LPUART1). The LPUART supports asynchronous serial communication with minimum power consumption. It supports half duplex single wire communication and modem operations (CTS/RTS). It allows multiprocessor communication. 

The LPUARTs embed a Transmit FIFO (TXFIFO) and a Receive FIFO (RXFIFO). FIFO mode is enabled by software and is disabled by default. 

46/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

The LPUART has a clock domain independent from the CPU clock, and can wake up the system from Stop mode. The wake-up from Stop mode are programmable and can be done on: 

- Start bit detection 

- Any received data frame 

- A specific programmed data frame 

- Specific TXFIFO/RXFIFO status when FIFO mode is enabled. 

Only a 32.768 kHz clock (LSE) is needed to allow LPUART communication up to 9600 baud. Therefore, even in Stop mode, the LPUART can wait for an incoming frame while having an extremely low energy consumption. Higher speed clock can be used to reach higher baud rates. 

LPUART interface can be served by the DMA controller. 

## **3.36 Serial peripheral interface (SPI)/inter- integrated sound interfaces (I2S)** 

The devices feature up to six SPIs (SPI2S1, SPI2S2, SPI2S3, SPI4, SPI5 and SPI2S6) that allow communicating up to 150 Mbits/s in master and slave modes, in half-duplex, fullduplex and simplex modes. The 3-bit prescaler gives eight master mode frequencies and the frame is configurable from 4 to 32 bits for SPI1/I2S1, SPI2/I2S2, SPI3/I2S3, and from 4 to 16 bits for the other peripherals. 

All SPI interfaces support NSS pulse mode, TI mode, Hardware CRC calculation, and 16x 8-bit embedded Rx and Tx FIFOs (SPI1/I2S1, SPI2/I2S2, SPI3/I2S3), and 8x 8-bit embedded Rx and Tx FIFOs (SPI4, SPI5, SPI6/I2S6), all with DMA capability. 

Four standard I[2] S interfaces (multiplexed with SPI1, SPI2, SPI3 and SPI6) are available. They can be operated in master or slave mode, in half-, full-duplex or simplex communication mode, and can be configured to operate as a 16-/32-bit resolution input or output channel (except SPI2S6 which is limited to 16 bits). Audio sampling frequencies from 8 kHz up to 192 kHz are supported. When either or both of the I[2] S interfaces is/are configured in master mode, the master clock can be output to the external DAC/CODEC at 256 times the sampling frequency. All I[2] S interfaces support 16x 8-bit embedded Rx and Tx FIFOs with DMA capability. 

## **3.37 Serial audio interfaces (SAI)** 

The devices embed two SAIs (SAI1, and SAI4) that allow designing many stereo or mono audio protocols such as I2S, LSB or MSB-justified, PCM/DSP, TDM or AC’97. An SPDIF output is available when the audio block is configured as a transmitter. To bring this level of flexibility and reconfigurability, the SAI contains two independent audio subblocks. Each block has it own clock generator and I/O line controller. Audio sampling frequencies up to 192 kHz are supported. 

In addition, up to six microphones per SAI instance can be supported thanks to an embedded PDM interface, with a maximum of 10 microphones due to pinout constraints. The SAI can work in master or slave configuration. The audio subblocks can be either receiver or transmitter and can work synchronously or asynchronously (with respect to the other one). The SAI can be connected with other SAIs to work synchronously. 

DS13313 Rev 4 

47/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.38 SPDIFRX Receiver Interface (SPDIFRX)** 

The SPDIFRX peripheral is designed to receive an S/PDIF flow compliant with IEC-60958 and IEC-61937. These standards support simple stereo streams up to high sample rate, and compressed multichannel surround sound, such as those defined by Dolby or DTS (up to 5.1). 

The main SPDIFRX features are the following: 

- Up to four inputs available 

- Automatic symbol rate detection 

- Maximum symbol rate: 12.288 MHz 

- Stereo stream from 32 to 192 kHz supported 

- Supports Audio IEC-60958 and IEC-61937, consumer applications 

- Parity bit management 

- Communication using DMA for audio samples 

- Communication using DMA for control and user channel information 

- Interrupt capabilities 

The SPDIFRX receiver provides all the necessary features to detect the symbol rate, and decode the incoming data stream. The user can select the wanted SPDIF input, and when a valid signal is available, the SPDIFRX resamples the incoming signal, decode the Manchester stream, recognize frames, subframes and blocks elements. It delivers to the CPU decoded data, and associated status flags. 

The SPDIFRX also offers a signal named spdif_frame_sync, which toggles at the S/PDIF subframe rate that is used to compute the exact sample rate for clock drift algorithms. 

## **3.39 Single wire protocol master interface (SWPMI)** 

The Single wire protocol master interface (SWPMI) is the master interface corresponding to the Contactless Frontend (CLF) defined in the ETSI TS 102 613 technical specification. The main features are: 

- full-duplex communication mode 

- automatic SWP bus state management (active, suspend, resume) 

- configurable bitrate up to 2 Mbit/s 

- automatic SOF, EOF and CRC handling 

SWPMI can be served by the DMA controller. 

48/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

## **3.40 Management data input/output (MDIO) slaves** 

The devices embed an MDIO slave interface it includes the following features: 

- 32 MDIO Registers addresses, each of which is managed using separate input and output data registers: 

   - 32 x 16-bit firmware read/write, MDIO read-only output data registers 

   - 32 x 16-bit firmware read-only, MDIO write-only input data registers 

- Configurable slave (port) address 

- Independently maskable interrupts/events: 

   - MDIO Register write 

   - MDIO Register read 

   - MDIO protocol error 

- Able to operate in and wake up from Stop mode 

## **3.41 SD/SDIO/MMC card host interfaces (SDMMC)** 

Two SDMMC host interfaces are available. They support _MultiMediaCard System Specification Version 4.51_ in three different databus modes: 1 bit (default), 4 bits and 8 bits. 

Both interfaces support the _SD memory card specifications version 4.1._ and the _SDIO card specification version 4.0._ in two different databus modes: 1 bit (default) and 4 bits. 

Each SDMMC host interface supports only one SD/SDIO/MMC card at any one time and a stack of MMC Version 4.51 or previous. 

The SDMMC host interface embeds a dedicated DMA controller allowing high-speed transfers between the interface and the SRAM. 

## **3.42 Controller area network (FDCAN1, FDCAN2, FDCAN3)** 

The controller area network (CAN) subsystem consists of two CAN modules, a shared message RAM memory and a clock calibration unit. 

All CAN modules (FDCAN1, FDCAN2, and FDCAN3) are compliant with ISO 11898-1 (CAN protocol specification version 2.0 part A, B) and CAN FD protocol specification version 1.0. 

FDCAN1 supports time triggered CAN (TT-FDCAN) specified in ISO 11898-4, including event synchronized time-triggered communication, global system time, and clock drift compensation. The FDCAN1 contains additional registers, specific to the time triggered feature. The CAN FD option can be used together with event-triggered and time-triggered CAN communication. 

A 10-Kbyte message RAM memory implements filters, receive FIFOs, receive buffers, transmit event FIFOs, transmit buffers (and triggers for TT-FDCAN). This message RAM is shared between the three modules - FDCAN1 FDCAN2 and FDCAN3. 

The common clock calibration unit is optional. It can be used to generate a calibrated clock for FDCAN1, FDCAN2 and FDCAN3 from the HSI internal RC oscillator and the PLL, by evaluating CAN messages received by the FDCAN1. 

DS13313 Rev 4 

49/257 

**STM32H723xE/G** 

**Functional overview** 

## **3.43 Universal serial bus on-the-go high-speed (OTG_HS)** 

The devices embed a USB OTG high-speed (up to 480 Mbit/s) device/host/OTG peripheral that supports both full-speed and high-speed operations. It integrates the transceivers for full-speed operation (12 Mbit/s) and a UTMI low-pin interface (ULPI) for high-speed operation (480 Mbit/s). When using the USB OTG_HS interface in HS mode, an external PHY device connected to the ULPI is required. 

The USB OTG_HS peripheral is compliant with the USB 2.0 specification and with the OTG 2.0 specification. It features software-configurable endpoint setting and supports suspend/resume. The USB OTG_HS controller requires a dedicated 48 MHz clock that is generated by a PLL connected to the HSE oscillator. 

The main features are: 

- Combined Rx and Tx FIFO size of 4 Kbytes with dynamic FIFO sizing 

- Supports the session request protocol (SRP) and host negotiation protocol (HNP) 

- 8 bidirectional endpoints 

- 16 host channels with periodic OUT support 

- Software configurable to OTG1.3 and OTG2.0 modes of operation 

- USB 2.0 LPM (Link Power Management) support 

- Battery Charging Specification Revision 1.2 support 

- Internal FS OTG PHY support 

- External HS or HS OTG operation supporting ULPI in SDR mode The OTG PHY is connected to the microcontroller ULPI port through 12 signals. It can be clocked using the 60 MHz output. 

- Internal USB DMA 

- HNP/SNP/IP inside (no need for any external resistor) 

- For OTG/Host modes, a power switch is needed in case bus-powered devices are connected 

## **3.44 Ethernet MAC interface with dedicated DMA controller (ETH)** 

The devices provide an IEEE-802.3-2002-compliant media access controller (MAC) for ethernet LAN communications through an industry-standard medium-independent interface (MII) or a reduced medium-independent interface (RMII). The microcontroller requires an external physical interface device (PHY) to connect to the physical LAN bus (twisted-pair, fiber, etc.). The PHY is connected to the device MII port using 17 signals for MII or 9 signals for RMII, and can be clocked using the 25 MHz (MII) from the microcontroller. 

50/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Functional overview** 

The devices include the following features: 

- Supports 10 and 100 Mbit/s rates 

- Dedicated DMA controller allowing high-speed transfers between the dedicated SRAM and the descriptors 

- Tagged MAC frame support (VLAN support) 

- Half-duplex (CSMA/CD) and full-duplex operation 

- MAC control sublayer (control frames) support 

- 32-bit CRC generation and removal 

- Several address filtering modes for physical and multicast address (multicast and group addresses) 

- 32-bit status code for each transmitted or received frame 

- Internal FIFOs to buffer transmit and receive frames. The transmit FIFO and the receive FIFO are both 2 Kbytes. 

- Supports hardware PTP (precision time protocol) in accordance with IEEE 1588 2008 (PTP V2) with the time stamp comparator connected to the TIM2 input 

- Triggers interrupt when system time becomes greater than target time 

## **3.45 High-definition multimedia interface (HDMI) - consumer electronics control (CEC)** 

The devices embed a HDMI-CEC controller that provides hardware support for the Consumer Electronics Control (CEC) protocol (Supplement 1 to the HDMI standard). 

This protocol provides high-level control functions between all audiovisual products in an environment. It is specified to operate at low speeds with minimum processing and memory overhead. It has a clock domain independent from the CPU clock, allowing the HDMI-CEC controller to wake up the MCU from Stop mode on data reception. 

## **3.46 Debug infrastructure** 

The devices offer a comprehensive set of debug and trace features to support software development and system integration. 

- Breakpoint debugging 

- Code execution tracing 

- Software instrumentation 

- JTAG debug port 

- Serial-wire debug port 

- Trigger input and output 

- Serial-wire trace port 

- Trace port 

- Arm[®] CoreSight™ debug and trace components 

The debug can be controlled via a JTAG/Serial-wire debug access port, using industrystandard debugging tools. The trace port performs data capture for logging and analysis. 

DS13313 Rev 4 

51/257 

**STM32H723xE/G** 

**Memory mapping** 

## **4 Memory mapping** 

Refer to the product line reference manual for details on the memory mapping as well as the boundary addresses for all peripherals. 

52/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

## **5 Pinouts, pin descriptions and alternate functions** 

## **Figure 4. TFBGA100 pinout** 

|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|**Figure 4. TFBGA100pinout**|
|---|---|---|---|---|---|---|---|---|---|---|
|**PC14-**<br>**OSC32_IN**<br>**PC13**<br>**PE2**<br>**PB9**<br>**PB7**<br>**PB4**<br>**PB3**<br>**PA15**<br>**PA14**<br>**PA13**<br>**1**<br>**2**<br>**3**<br>**4**<br>**5**<br>**6**<br>**7**<br>**8**<br>**9**<br>**10**<br>**A**<br>**B**<br>**C**<br>**D**<br>**E**<br>**F**<br>**G**<br>**H**<br>**J**<br>**K**<br>**PC15-**<br>**OSC32_OUT**<br>**VBAT**<br>**PE3**<br>**PB8**<br>**PB6**<br>**PD5**<br>**PD2**<br>**PC11**<br>**PC10**<br>**PA12**<br>**PH0-OSC_IN**<br>**VSS**<br>**PE4**<br>**PE1**<br>**PB5**<br>**PC12**<br>**PA9**<br>**PA11**<br>**PH1-**<br>**OSC_OUT**<br>**VDD**<br>**PE5**<br>**PA10**<br>**NRST**<br>**PC2_C**<br>**PE6**<br>**PC7**<br>**PC0**<br>**PC1**<br>**VSSA**<br>**PA0**<br>**VDDA**<br>**PA1**<br>**PA5**<br>**PB14**<br>**VSS**<br>**PA2**<br>**PA6**<br>**PD13**<br>**VDD**<br>**PA3**<br>**PA7**<br>**PB1**<br>**PE9**<br>**PB12**<br>**PD8**<br>**PD12**<br>**PE0**<br>**BOOT0**<br>**PD7**<br>**PD4**<br>**PD6**<br>**PD3**<br>**PD0**<br>**PA8**<br>**VSS**<br>**VSS**<br>**VSS**<br>**VCAP**<br>**PD1**<br>**PC9**<br>**PC3_C**<br>**VDD**<br>**VDD**<br>**VDD33USB**<br>**PDR_ON**<br>**VCAP**<br>**PC8**<br>**PA4**<br>**PC4**<br>**PB2**<br>**PE10**<br>**PE14**<br>**PD15**<br>**PD11**<br>**PC6**<br>**PB15**<br>**PC5**<br>**PE7**<br>**PE11**<br>**PE15**<br>**PD14**<br>**PD10**<br>**PB0**<br>**PE8**<br>**PE12**<br>**PB10**<br>**PB13**<br>**PD9**<br>**PE13**<br>**PB11**|||||||||||
||**PC14-**<br>**OSC32_IN**|**PC13**|**PE2**|**PB9**|**PB7**|**PB4**|**PB3**|**PA15**|**PA14**|**PA13**|
||**PC15-**<br>**OSC32_OUT**|**VBAT**|**PE3**|**PB8**|**PB6**|**PD5**|**PD2**|**PC11**|**PC10**|**PA12**|
||**PH0-OSC_IN**|**VSS**|**PE4**|**PE1**|**PB5**|**PD6**|**PD3**|**PC12**|**PA9**|**PA11**|
||**PH1-**<br>**OSC_OUT**|**VDD**|**PE5**|**PE0**|**BOOT0**|**PD7**|**PD4**|**PD0**|**PA8**|**PA10**|
||**NRST**|**PC2_C**|**PE6**|**VSS**|**VSS**|**VSS**|**VCAP**|**PD1**|**PC9**|**PC7**|
||**PC0**|**PC1**|**PC3_C**|**VDD**|**VDD**|**VDD33USB**|**PDR_ON**|**VCAP**|**PC8**|**PC6**|
||**VSSA**|**PA0**|**PA4**|**PC4**|**PB2**|**PE10**|**PE14**|**PD15**|**PD11**|**PB15**|
||**VDDA**|**PA1**|**PA5**|**PC5**|**PE7**|**PE11**|**PE15**|**PD14**|**PD10**|**PB14**|
||**VSS**|**PA2**|**PA6**|**PB0**|**PE8**|**PE12**|**PB10**|**PB13**|**PD9**|**PD13**|
||**VDD**|**PA3**|**PA7**|**PB1**|**PE9**|**PE13**|**PB11**|**PB12**|**PD8**|**PD12**|



**==> picture [39 x 6] intentionally omitted <==**

**----- Start of picture text -----**<br>
MSv52520V1.<br>**----- End of picture text -----**<br>


1. The above figure shows the package top view. 

DS13313 Rev 4 

53/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

## **Figure 5. LQFP100 pinout** 

**==> picture [405 x 366] intentionally omitted <==**

**----- Start of picture text -----**<br>
PE2 1 75 VDD<br>PE3 2 74 VSS<br>PE4 3 73 VCAP<br>PE5 4 72 PA13<br>PE6 5 71 PA12<br>VBAT 6 70 PA11<br>PC13 7 69 PA10<br>PC14-OSC32_IN 8 68 PA9<br>PC15-OSC32_OUT 9 67 PA8<br>VSS 10 66 PC9<br>VDD 11 65 PC8<br>PH0-OSC_IN 12 64 PC7<br>PH1-OSC_OUT 13 LQFP100 63 PC6<br>NRST 14 62 PD15<br>PC0 15 61 PD14<br>PC1 16 60 PD13<br>PC2_C 17 59 PD12<br>PC3_C 18 58 PD11<br>VSSA 19 57 PD10<br>VREF+ 20 56 PD9<br>VDDA 21 55 PD8<br>PA0 22 54 PB15<br>PA1 23 53 PB14<br>PA2 24 52 PB13<br>PA3 25 51 PB12<br>MSv52521V1.<br>VDD VSS PE1 PE0 PB9 PB8 BOOT0 PB7 PB6 PB5 PB4 PB3 PD7 PD6 PD5 PD4 PD3 PD2 PD1 PD0 PC12 PC11 PC10 PA15 PA14<br>100 99 98 97 96 95 94 93 92 91 90 89 88 87 86 85 84 83 82 81 80 79 78 77 76<br>26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50<br>VSS VDD PA4 PA5 PA6 PA7 PC4 PC5 PB0 PB1 PB2 PE7 PE8 PE9 PE10 PE11 PE12 PE13 PE14 PE15 PB10 PB11 VCAP VSS VDD<br>**----- End of picture text -----**<br>


1. The above figure shows the package top view. 

54/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

## **Figure 6. LQFP144 pinout** 

|**Figure 6. LQFP144pinout**<br>MSv52522V1.<br>LQFP144<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>20<br>22<br>15<br>17<br>19<br>13<br>14<br>16<br>18<br>88<br>86<br>85<br>84<br>83<br>82<br>81<br>80<br>79<br>78<br>77<br>76<br>75<br>74<br>73<br>89<br>87<br>94<br>92<br>90<br>97<br>96<br>95<br>93<br>91<br>135<br>133<br>132<br>131<br>130<br>129<br>128<br>127<br>126<br>125<br>124<br>123<br>122<br>121<br>136<br>134<br>141<br>139<br>137<br>144<br>143<br>142<br>140<br>138<br>47<br>49<br>50<br>51<br>52<br>53<br>54<br>55<br>56<br>57<br>58<br>59<br>60<br>61<br>72<br>46<br>48<br>41<br>43<br>45<br>38<br>39<br>40<br>42<br>44<br>120<br>119<br>118<br>117<br>116<br>115<br>114<br>113<br>112<br>111<br>110<br>109<br>108<br>VDD<br>104<br>107<br>106<br>105<br>103<br>99<br>98<br>101<br>100<br>102<br>68<br>69<br>70<br>71<br>64<br>65<br>66<br>67<br>62<br>63<br>37<br>12<br>11<br>6<br>8<br>10<br>4<br>5<br>7<br>9<br>3<br>2<br>1<br>PE2<br>21<br>PC13<br>PC15-OSC32_OUT<br>PF1<br>PF3<br>PF5<br>VDD<br>PF7<br>PF9<br>PH0-OSC_IN<br>NRST<br>PC1<br>PC3_C<br>VSSA<br>VDDA<br>PA1<br>PE3<br>PE5<br>PC14-OSC32_IN<br>PF0<br>PF2<br>PF4<br>VSS<br>PF6<br>PF8<br>PF10<br>PH1-OSC_OUT<br>PC0<br>PC2_C<br>VDD<br>VREF+<br>PA0<br>PA2<br>PE4<br>VBAT<br>PE6<br>PA10<br>PA8<br>PC8<br>PC6<br>VSS<br>PG7<br>PG5<br>PG3<br>PD15<br>VDD<br>PD13<br>PD11<br>PD9<br>PB15<br>PB13<br>VSS<br>PA13<br>PA9<br>PC9<br>PC7<br>VDD33USB<br>PG8<br>PG6<br>PG4<br>PG2<br>PD14<br>VSS<br>PD12<br>PD10<br>PD8<br>PB14<br>PB12<br>VCAP<br>PA11<br>PA12<br>VDD<br>BOOT0<br>PB6<br>PB4<br>PG15<br>VSS<br>PG13<br>PG11<br>PG9<br>PD6<br>VSS<br>PD4<br>PD2<br>PD0<br>PC11<br>PA15<br>PDR_ON<br>PE0<br>PB7<br>PB5<br>PB3<br>VDD<br>PG14<br>PG12<br>PG10<br>PD7<br>VDD<br>PD5<br>PD3<br>PD1<br>PC12<br>PC10<br>PA14<br>PE1<br>PB8<br>PB9<br>PA3<br>PA7<br>PC5<br>PB1<br>PF11<br>VSS<br>PF13<br>PF15<br>PG1<br>PE8<br>VSS<br>PE10<br>PE12<br>PE14<br>PB10<br>VCAP<br>VSS<br>PA4<br>PC4<br>PB0<br>PB2<br>PF12<br>VDD<br>PF14<br>PG0<br>PE7<br>PE9<br>VDD<br>PE11<br>PE13<br>PE15<br>PB11<br>VDD<br>VDD<br>PA6<br>PA5|**Figure 6. LQFP144pinout**<br>MSv52522V1.<br>LQFP144<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>20<br>22<br>15<br>17<br>19<br>13<br>14<br>16<br>18<br>88<br>86<br>85<br>84<br>83<br>82<br>81<br>80<br>79<br>78<br>77<br>76<br>75<br>74<br>73<br>89<br>87<br>94<br>92<br>90<br>97<br>96<br>95<br>93<br>91<br>135<br>133<br>132<br>131<br>130<br>129<br>128<br>127<br>126<br>125<br>124<br>123<br>122<br>121<br>136<br>134<br>141<br>139<br>137<br>144<br>143<br>142<br>140<br>138<br>47<br>49<br>50<br>51<br>52<br>53<br>54<br>55<br>56<br>57<br>58<br>59<br>60<br>61<br>72<br>46<br>48<br>41<br>43<br>45<br>38<br>39<br>40<br>42<br>44<br>120<br>119<br>118<br>117<br>116<br>115<br>114<br>113<br>112<br>111<br>110<br>109<br>108<br>VDD<br>104<br>107<br>106<br>105<br>103<br>99<br>98<br>101<br>100<br>102<br>68<br>69<br>70<br>71<br>64<br>65<br>66<br>67<br>62<br>63<br>37<br>12<br>11<br>6<br>8<br>10<br>4<br>5<br>7<br>9<br>3<br>2<br>1<br>PE2<br>21<br>PC13<br>PC15-OSC32_OUT<br>PF1<br>PF3<br>PF5<br>VDD<br>PF7<br>PF9<br>PH0-OSC_IN<br>NRST<br>PC1<br>PC3_C<br>VSSA<br>VDDA<br>PA1<br>PE3<br>PE5<br>PC14-OSC32_IN<br>PF0<br>PF2<br>PF4<br>VSS<br>PF6<br>PF8<br>PF10<br>PH1-OSC_OUT<br>PC0<br>PC2_C<br>VDD<br>VREF+<br>PA0<br>PA2<br>PE4<br>VBAT<br>PE6<br>PA10<br>PA8<br>PC8<br>PC6<br>VSS<br>PG7<br>PG5<br>PG3<br>PD15<br>VDD<br>PD13<br>PD11<br>PD9<br>PB15<br>PB13<br>VSS<br>PA13<br>PA9<br>PC9<br>PC7<br>VDD33USB<br>PG8<br>PG6<br>PG4<br>PG2<br>PD14<br>VSS<br>PD12<br>PD10<br>PD8<br>PB14<br>PB12<br>VCAP<br>PA11<br>PA12<br>VDD<br>BOOT0<br>PB6<br>PB4<br>PG15<br>VSS<br>PG13<br>PG11<br>PG9<br>PD6<br>VSS<br>PD4<br>PD2<br>PD0<br>PC11<br>PA15<br>PDR_ON<br>PE0<br>PB7<br>PB5<br>PB3<br>VDD<br>PG14<br>PG12<br>PG10<br>PD7<br>VDD<br>PD5<br>PD3<br>PD1<br>PC12<br>PC10<br>PA14<br>PE1<br>PB8<br>PB9<br>PA3<br>PA7<br>PC5<br>PB1<br>PF11<br>VSS<br>PF13<br>PF15<br>PG1<br>PE8<br>VSS<br>PE10<br>PE12<br>PE14<br>PB10<br>VCAP<br>VSS<br>PA4<br>PC4<br>PB0<br>PB2<br>PF12<br>VDD<br>PF14<br>PG0<br>PE7<br>PE9<br>VDD<br>PE11<br>PE13<br>PE15<br>PB11<br>VDD<br>VDD<br>PA6<br>PA5||
|---|---|---|
||MSv52522V1.<br>LQFP144<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>20<br>22<br>15<br>17<br>19<br>13<br>14<br>16<br>18<br>88<br>86<br>85<br>84<br>83<br>82<br>81<br>80<br>79<br>78<br>77<br>76<br>75<br>74<br>73<br>89<br>87<br>94<br>92<br>90<br>97<br>96<br>95<br>93<br>91<br>135<br>133<br>132<br>131<br>130<br>129<br>128<br>127<br>126<br>125<br>124<br>123<br>122<br>121<br>136<br>134<br>141<br>139<br>137<br>144<br>143<br>142<br>140<br>138<br>47<br>49<br>50<br>51<br>52<br>53<br>54<br>55<br>56<br>57<br>58<br>59<br>60<br>61<br>72<br>46<br>48<br>41<br>43<br>45<br>38<br>39<br>40<br>42<br>44<br>120<br>119<br>118<br>117<br>116<br>115<br>114<br>113<br>112<br>111<br>110<br>109<br>108<br>VDD<br>104<br>107<br>106<br>105<br>103<br>99<br>98<br>101<br>100<br>102<br>68<br>69<br>70<br>71<br>64<br>65<br>66<br>67<br>62<br>63<br>37<br>12<br>11<br>6<br>8<br>10<br>4<br>5<br>7<br>9<br>3<br>2<br>1<br>PE2<br>21<br>PC13<br>PC15-OSC32_OUT<br>PF1<br>PF3<br>PF5<br>VDD<br>PF7<br>PF9<br>PH0-OSC_IN<br>NRST<br>PC1<br>PC3_C<br>VSSA<br>VDDA<br>PA1<br>PE3<br>PE5<br>PC14-OSC32_IN<br>PF0<br>PF2<br>PF4<br>VSS<br>PF6<br>PF8<br>PF10<br>PH1-OSC_OUT<br>PC0<br>PC2_C<br>VDD<br>VREF+<br>PA0<br>PA2<br>PE4<br>VBAT<br>PE6<br>PA10<br>PA8<br>PC8<br>PC6<br>VSS<br>PG7<br>PG5<br>PG3<br>PD15<br>VDD<br>PD13<br>PD11<br>PD9<br>PB15<br>PB13<br>VSS<br>PA13<br>PA9<br>PC9<br>PC7<br>VDD33USB<br>PG8<br>PG6<br>PG4<br>PG2<br>PD14<br>VSS<br>PD12<br>PD10<br>PD8<br>PB14<br>PB12<br>VCAP<br>PA11<br>PA12<br>VDD<br>BOOT0<br>PB6<br>PB4<br>PG15<br>VSS<br>PG13<br>PG11<br>PG9<br>PD6<br>VSS<br>PD4<br>PD2<br>PD0<br>PC11<br>PA15<br>PDR_ON<br>PE0<br>PB7<br>PB5<br>PB3<br>VDD<br>PG14<br>PG12<br>PG10<br>PD7<br>VDD<br>PD5<br>PD3<br>PD1<br>PC12<br>PC10<br>PA14<br>PE1<br>PB8<br>PB9<br>PA3<br>PA7<br>PC5<br>PB1<br>PF11<br>VSS<br>PF13<br>PF15<br>PG1<br>PE8<br>VSS<br>PE10<br>PE12<br>PE14<br>PB10<br>VCAP<br>VSS<br>PA4<br>PC4<br>PB0<br>PB2<br>PF12<br>VDD<br>PF14<br>PG0<br>PE7<br>PE9<br>VDD<br>PE11<br>PE13<br>PE15<br>PB11<br>VDD<br>VDD<br>PA6<br>PA5||
||||



1. The above figure shows the package top view. 

DS13313 Rev 4 

55/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

||**Figure 7. UFBGA144 ballout**|
|---|---|
||MSv52523V1.<br>**PC13**<br>**PE3**<br>**PE2**<br>**PE1**<br>**PE0**<br>**PB4**<br>**PB3**<br>**PD6**<br>**PD7**<br>**PA15**<br>**PA14**<br>**PA13**<br>**1**<br>**2**<br>**3**<br>**4**<br>**5**<br>**6**<br>**7**<br>**8**<br>**9**<br>**10**<br>**11**<br>**12**<br>**A**<br>**B**<br>**C**<br>**D**<br>**E**<br>**F**<br>**G**<br>**H**<br>**J**<br>**K**<br>**L**<br>**M**<br>**PC14-**<br>**OSC32_IN**<br>**PE4**<br>**PE5**<br>**PE6**<br>**PB9**<br>**PB5**<br>**PG15**<br>**PG12**<br>**PD5**<br>**PC11**<br>**PC10**<br>**PA12**<br>**PC15-**<br>**OSC32_OUT**<br>**VBAT**<br>**PF0**<br>**PF1**<br>**PB8**<br>**PG11**<br>**PD4**<br>**PC12**<br>**VDD33USB**<br>**PA11**<br>**PH0-OSC_IN**<br>**VSS**<br>**VDD**<br>**PD1**<br>**PA10**<br>**PA9**<br>**PH1-**<br>**OSC_OUT**<br>**PF3**<br>**PF4**<br>**PD0**<br>**PC9**<br>**PA8**<br>**NRST**<br>**PF7**<br>**PC8**<br>**PC7**<br>**PF10**<br>**PF9**<br>**PG8**<br>**PC6**<br>**PC0**<br>**PC1**<br>**PC2**<br>**PG7**<br>**PG6**<br>**PG5**<br>**VSSA**<br>**PA0**<br>**PA4**<br>**PG4**<br>**PG3**<br>**PG2**<br>**VREF-**<br>**PA1**<br>**PC5**<br>**PF13**<br>**PE13**<br>**PD9**<br>**PD13**<br>**PD14**<br>**PD15**<br>**VREF+**<br>**PA2**<br>**PA6**<br>**PB0**<br>**PF12**<br>**PF15**<br>**PE8**<br>**PE14**<br>**PD8**<br>**PD12**<br>**PB14**<br>**PB15**<br>**VDDA**<br>**PA3**<br>**PA7**<br>**PB1**<br>**PF11**<br>**PF14**<br>**PE7**<br>**PE15**<br>**PB10**<br>**PB11**<br>**PB12**<br>**PB13**<br>**PF2**<br>**BOOT0**<br>**PB7**<br>**PG13**<br>**PB6**<br>**PG14**<br>**PG10**<br>**PD3**<br>**PG9**<br>**PD2**<br>**VSS**<br>**VSS**<br>**PF5**<br>**PDR_ON**<br>**PF6**<br>**VDD**<br>**VDD**<br>**VDD**<br>**VDD**<br>**VDD**<br>**VDD**<br>**VDD**<br>**PF8**<br>**VSS**<br>**VSS**<br>**VCAP**<br>**VDD**<br>**VDD**<br>**VSS**<br>**VDD**<br>**PE11**<br>**PD11**<br>**VSS**<br>**VCAP**<br>**PC3**<br>**PE12**<br>**PD10**<br>**PG1**<br>**PE10**<br>**PC4**<br>**PB2**<br>**PG0**<br>**PE9**<br>**VSS**<br>**PA5**|
|||



1. The above figure shows the package top view. 

**Table 6. Legend/abbreviations used in the pinout table** 

|**Name**|**Abbreviation**|**Definition**|
|---|---|---|
|Pin name|Unless otherwise specified in brackets below the pin name, the pin function during<br>and after reset is the same as the actual pin name||
|Pin type|S<br>I<br>I/O<br>ANA|Supply pin|
|||Input only pin|
|||Input / output pin|
|||Analog-only Input|
|I/O structure|FT<br>5 V tolerant I/O<br>TT<br>3.3 V tolerant I/O<br>B<br>Dedicated BOOT0 pin<br>RST<br>Bidirectional reset pin with embedded weak pull-up resistor<br>**Option for TT and FT I/Os**<br>_f<br>I2C FM+ option<br>_a<br>analog option (supplied by VDDA)<br>_u<br>USB option (supplied by VDD33USB)<br>_h<br>High-speed low-voltage I/O|5 V tolerant I/O|
|||3.3 V tolerant I/O|
|||Dedicated BOOT0 pin|
|||Bidirectional reset pin with embedded weak pull-up resistor|
|||I2C FM+ option|
|||analog option (supplied by VDDA)|
|||USB option (supplied by VDD33USB)|
|||High-speed low-voltage I/O|
|Notes|Unless otherwise specified by a note, all I/Os are set as floating inputs during and<br>after reset.||



56/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

**Table 6. Legend/abbreviations used in the pinout table (continued)** 

|Pin functions<br>Alternate<br>functions<br>Functions selected through GPIOx_AFR registers<br>Additional<br>functions<br>Functions directly selected/enabled through peripheral registers<br>**Name**<br>**Abbreviation**<br>**Definition**<br>**Table 7. STM32H723pin and ball descriptions**|Pin functions<br>Alternate<br>functions<br>Functions selected through GPIOx_AFR registers<br>Additional<br>functions<br>Functions directly selected/enabled through peripheral registers<br>**Name**<br>**Abbreviation**<br>**Definition**<br>**Table 7. STM32H723pin and ball descriptions**|Pin functions<br>Alternate<br>functions<br>Functions selected through GPIOx_AFR registers<br>Additional<br>functions<br>Functions directly selected/enabled through peripheral registers<br>**Name**<br>**Abbreviation**<br>**Definition**<br>**Table 7. STM32H723pin and ball descriptions**|Pin functions<br>Alternate<br>functions<br>Functions selected through GPIOx_AFR registers<br>Additional<br>functions<br>Functions directly selected/enabled through peripheral registers<br>**Name**<br>**Abbreviation**<br>**Definition**<br>**Table 7. STM32H723pin and ball descriptions**|Pin functions<br>Alternate<br>functions<br>Functions selected through GPIOx_AFR registers<br>Additional<br>functions<br>Functions directly selected/enabled through peripheral registers<br>**Name**<br>**Abbreviation**<br>**Definition**<br>**Table 7. STM32H723pin and ball descriptions**|Pin functions<br>Alternate<br>functions<br>Functions selected through GPIOx_AFR registers<br>Additional<br>functions<br>Functions directly selected/enabled through peripheral registers<br>**Name**<br>**Abbreviation**<br>**Definition**<br>**Table 7. STM32H723pin and ball descriptions**|**Abbreviation**|**Abbreviation**|**Abbreviation**|**Definition**|**Definition**|**Definition**|**Definition**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
||||Alternate<br>functions|||Functions selected through GPIOx_AFR registers|||||||
||||Additional<br>functions|||Functions directly selected/enabled through peripheral registers|||||||
||||**Table 7. STM32H723pin and ball descriptions**||||||||||
|**Pin number**|||||**Pin name (function**<br>**after reset)**||**Pin type**|**I/O structure**||**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|**TFBGA100**|**LQFP100**|**LQFP144**||**UFBGA144**|||||||||
|A3|1|1||A3|PE2||I/O|FT_h||-|TRACECLK, SAI1_CK1,<br>USART10_RX, SPI4_SCK,<br>SAI1_MCLK_A, SAI4_MCLK_A,<br>OCTOSPIM_P1_IO2, SAI4_CK1,<br>ETH_MII_TXD3, FMC_A23,<br>EVENTOUT|-|
|B3|2|2||A2|PE3||I/O|FT_h||-|TRACED0, TIM15_BKIN, SAI1_SD_B,<br>SAI4_SD_B, USART10_TX, FMC_A19,<br>EVENTOUT|-|
|C3|3|3||B2|PE4||I/O|FT_h||-|TRACED1, SAI1_D2,<br>DFSDM1_DATIN3, TIM15_CH1N,<br>SPI4_NSS, SAI1_FS_A, SAI4_FS_A,<br>SAI4_D2, FMC_A20,<br>DCMI_D4/PSSI_D4, LCD_B0,<br>EVENTOUT|-|
|D3|4|4||B3|PE5||I/O|FT_h||-|TRACED2, SAI1_CK2,<br>DFSDM1_CKIN3, TIM15_CH1,<br>SPI4_MISO, SAI1_SCK_A,<br>SAI4_SCK_A, SAI4_CK2, FMC_A21,<br>DCMI_D6/PSSI_D6, LCD_G0,<br>EVENTOUT|-|
|E3|5|5||B4|PE6||I/O|FT_h||-|TRACED3, TIM1_BKIN2, SAI1_D1,<br>TIM15_CH2, SPI4_MOSI, SAI1_SD_A,<br>SAI4_SD_A, SAI4_D1, SAI4_MCLK_B,<br>TIM1_BKIN2_COMP12, FMC_A22,<br>DCMI_D7/PSSI_D7, LCD_G1,<br>EVENTOUT|-|
|B2|6|6||C2|VBAT||S|-||-|-|-|
|A2|7|7||A1|PC13||I/O|FT||-|EVENTOUT|RTC_TAMP1/<br>RTC_TS,<br>WKUP4|
|A1|8|8||B1|PC14-OSC32_IN||I/O|FT||-|EVENTOUT|OSC32_IN|
|B1|9|9||C1|PC15-OSC32_OUT||I/O|FT||-|EVENTOUT|OSC32_OUT|



DS13313 Rev 4 

57/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|-|-|10|C3|PF0|I/O|FT_fh|-|I2C2_SDA(boot), I2C5_SDA,<br>OCTOSPIM_P2_IO0, FMC_A0,<br>TIM23_CH1, EVENTOUT|-|
|-|-|11|C4|PF1|I/O|FT_fh|-|I2C2_SCL(boot), I2C5_SCL,<br>OCTOSPIM_P2_IO1, FMC_A1,<br>TIM23_CH2, EVENTOUT|-|
|-|-|12|D4|PF2|I/O|FT_h|-|I2C2_SMBA, I2C5_SMBA,<br>OCTOSPIM_P2_IO2, FMC_A2,<br>TIM23_CH3, EVENTOUT|-|
|-|-|13|E2|PF3|I/O|FT_ha|-|OCTOSPIM_P2_IO3, FMC_A3,<br>TIM23_CH4, EVENTOUT|ADC3_INP5|
|-|-|14|E3|PF4|I/O|FT_ha|-|OCTOSPIM_P2_CLK, FMC_A4,<br>EVENTOUT|ADC3_INN5,<br>ADC3_INP9|
|-|-|15|E4|PF5|I/O|FT_ha|-|OCTOSPIM_P2_NCLK, FMC_A5,<br>EVENTOUT|ADC3_INP4|
|-|10|16|-|VSS|S|-|-|-|-|
|-|11|17|-|VDD|S|-|-|-|-|
|-|-|18|F3|PF6|I/O|FT_ha|-|TIM16_CH1, FDCAN3_RX, SPI5_NSS,<br>SAI1_SD_B, UART7_RX, SAI4_SD_B,<br>OCTOSPIM_P1_IO3, TIM23_CH1,<br>EVENTOUT|ADC3_INN4,<br>ADC3_INP8|
|-|-|19|F2|PF7|I/O|FT_ha|-|TIM17_CH1, FDCAN3_TX, SPI5_SCK,<br>SAI1_MCLK_B, UART7_TX,<br>SAI4_MCLK_B, OCTOSPIM_P1_IO2,<br>TIM23_CH2, EVENTOUT|ADC3_INP3|
|-|-|20|G3|PF8|I/O|FT_ha|-|TIM16_CH1N, SPI5_MISO,<br>SAI1_SCK_B,<br>UART7_RTS/UART7_DE,<br>SAI4_SCK_B, TIM13_CH1,<br>OCTOSPIM_P1_IO0, TIM23_CH3,<br>EVENTOUT|ADC3_INN3,<br>ADC3_INP7|
|-|-|21|G2|PF9|I/O|FT_ha|-|TIM17_CH1N, SPI5_MOSI,<br>SAI1_FS_B, UART7_CTS, SAI4_FS_B,<br>TIM14_CH1, OCTOSPIM_P1_IO1,<br>TIM23_CH4, EVENTOUT|ADC3_INP2|
|-|-|22|G1|PF10|I/O|FT_ha|-|TIM16_BKIN, SAI1_D3, PSSI_D15,<br>OCTOSPIM_P1_CLK, SAI4_D3,<br>DCMI_D11/PSSI_D11, LCD_DE,<br>EVENTOUT|ADC3_INN2,<br>ADC3_INP6|
|C1|12|23|D1|PH0-OSC_IN|I/O|FT|-|EVENTOUT|OSC_IN|



58/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|D1|13|24|E1|PH1-OSC_OUT|I/O|FT|-|EVENTOUT|OSC_OUT|
|E1|14|25|F1|NRST|I/O|RST|-|-|-|
|F1|15|26|H1|PC0|I/O|FT_ha|-|FMC_D12/FMC_AD12,<br>DFSDM1_CKIN0, DFSDM1_DATIN4,<br>SAI4_FS_B, FMC_A25,<br>OTG_HS_ULPI_STP, LCD_G2,<br>FMC_SDNWE, LCD_R5, EVENTOUT|ADC123_INP10|
|F2|16|27|H2|PC1|I/O|FT_ha|-|TRACED0, SAI4_D1, SAI1_D1,<br>DFSDM1_DATIN0, DFSDM1_CKIN4,<br>SPI2_MOSI/I2S2_SDO, SAI1_SD_A,<br>SAI4_SD_A, SDMMC2_CK,<br>OCTOSPIM_P1_IO4, ETH_MDC,<br>MDIOS_MDC, LCD_G5, EVENTOUT|ADC123_INN10,<br>ADC123_INP11,<br>RTC_TAMP3,<br>WKUP6|
|-|-|-|H3|PC2|I/O|FT_a|-|PWR_DEEPSLEEP, DFSDM1_CKIN1,<br>OCTOSPIM_P1_IO5,<br>SPI2_MISO/I2S2_SDI,<br>DFSDM1_CKOUT,<br>OCTOSPIM_P1_IO2,<br>OTG_HS_ULPI_DIR, ETH_MII_TXD2,<br>FMC_SDNE0, EVENTOUT|ADC123_INN11,<br>ADC123_INP12|
|E2<br>(1)|17<br>(1)|28<br>(1)|-|PC2_C(2)|AN<br>A|TT_a|-|-|ADC3_INN1,<br>ADC3_INP0|
|-|-|-|H4|PC3|I/O|FT_a|-|PWR_SLEEP, DFSDM1_DATIN1,<br>OCTOSPIM_P1_IO6,<br>SPI2_MOSI/I2S2_SDO,<br>OCTOSPIM_P1_IO0,<br>OTG_HS_ULPI_NXT,<br>ETH_MII_TX_CLK, FMC_SDCKE0,<br>EVENTOUT|ADC12_INN12,<br>ADC12_INP13|
|F3<br>(1)|18<br>(1)|29<br>(1)|-|PC3_C(2)|AN<br>A|TT_a|-|-|ADC3_INP1|
|-|-|30|-|VDD|S|-|-|-|-|
|G1|19|31|J1|VSSA|S|-|-|-|-|
|-|-|-|K1|VREF-|S|-|-|-|-|
|-|20|32|L1|VREF+|S|-|-|-|-|
|H1|21|33|M1|VDDA|S|-|-|-|-|



DS13313 Rev 4 

59/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|G2|22|34|J2|PA0|I/O|FT_ha|-|TIM2_CH1/TIM2_ETR, TIM5_CH1,<br>TIM8_ETR, TIM15_BKIN,<br>SPI6_NSS/I2S6_WS,<br>USART2_CTS/USART2_NSS,<br>UART4_TX, SDMMC2_CMD,<br>SAI4_SD_B, ETH_MII_CRS,<br>FMC_A19, EVENTOUT|ADC1_INP16,<br>WKUP1|
|H2|23|35|K2|PA1|I/O|FT_ha|-|TIM2_CH2, TIM5_CH2, LPTIM3_OUT,<br>TIM15_CH1N,<br>USART2_RTS/USART2_DE,<br>UART4_RX, OCTOSPIM_P1_IO3,<br>SAI4_MCLK_B,<br>ETH_MII_RX_CLK/ETH_RMII_REF_C<br>LK, OCTOSPIM_P1_DQS, LCD_R2,<br>EVENTOUT|ADC1_INN16,<br>ADC1_INP17|
|J2|24|36|L2|PA2|I/O|FT_ha|-|TIM2_CH3, TIM5_CH3, LPTIM4_OUT,<br>TIM15_CH1, OCTOSPIM_P1_IO0,<br>USART2_TX(boot), SAI4_SCK_B,<br>ETH_MDIO, MDIOS_MDIO, LCD_R1,<br>EVENTOUT|ADC12_INP14,<br>WKUP2|
|K2|25|37|M2|PA3|I/O|FT_ha|-|TIM2_CH4, TIM5_CH4, LPTIM5_OUT,<br>TIM15_CH2, I2S6_MCK,<br>OCTOSPIM_P1_IO2,<br>USART2_RX(boot), LCD_B2,<br>OTG_HS_ULPI_D0, ETH_MII_COL,<br>OCTOSPIM_P1_CLK, LCD_B5,<br>EVENTOUT|ADC12_INP15|
|-|26|38|-|VSS|S|-|-|-|-|
|-|27|39|-|VDD|S|-|-|-|-|
|G3|28|40|J3|PA4|I/O|TT_ha|-|D1PWREN, TIM5_ETR,<br>SPI1_NSS(boot)/I2S1_WS,<br>SPI3_NSS/I2S3_WS, USART2_CK,<br>SPI6_NSS/I2S6_WS,<br>FMC_D8/FMC_AD8,<br>DCMI_HSYNC/PSSI_DE,<br>LCD_VSYNC, EVENTOUT|ADC12_INP18,<br>DAC1_OUT1|
|H3|29|41|K3|PA5|I/O|TT_ha|-|D2PWREN, TIM2_CH1/TIM2_ETR,<br>TIM8_CH1N,<br>SPI1_SCK(boot)/I2S1_CK,<br>SPI6_SCK/I2S6_CK,<br>OTG_HS_ULPI_CK,<br>FMC_D9/FMC_AD9, PSSI_D14,<br>LCD_R4, EVENTOUT|ADC12_INN18,<br>ADC12_INP19,<br>DAC1_OUT2|



60/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|J3|30|42|L3|PA6|I/O|FT_ha|-|TIM1_BKIN, TIM3_CH1, TIM8_BKIN,<br>SPI1_MISO(boot)/I2S1_SDI,<br>OCTOSPIM_P1_IO3,<br>SPI6_MISO/I2S6_SDI, TIM13_CH1,<br>TIM8_BKIN_COMP12, MDIOS_MDC,<br>TIM1_BKIN_COMP12,<br>DCMI_PIXCLK/PSSI_PDCK, LCD_G2,<br>EVENTOUT|ADC12_INP3|
|K3|31|43|M3|PA7|I/O|TT_ha|-|TIM1_CH1N, TIM3_CH2, TIM8_CH1N,<br>SPI1_MOSI(boot)/I2S1_SDO,<br>SPI6_MOSI/I2S6_SDO, TIM14_CH1,<br>OCTOSPIM_P1_IO2,<br>ETH_MII_RX_DV/ETH_RMII_CRS_DV,<br>FMC_SDNWE, LCD_VSYNC,<br>EVENTOUT|ADC12_INN3,<br>ADC12_INP7,<br>OPAMP1_VINM|
|G4|32|44|J4|PC4|I/O|TT_ha|-|PWR_DEEPSLEEP, FMC_A22,<br>DFSDM1_CKIN2, I2S1_MCK,<br>SPDIFRX1_IN3, SDMMC2_CKIN,<br>ETH_MII_RXD0/ETH_RMII_RXD0,<br>FMC_SDNE0, LCD_R7, EVENTOUT|ADC12_INP4,<br>OPAMP1_VOUT,<br>COMP1_INM|
|H4|33|45|K4|PC5|I/O|TT_ha|-|PWR_SLEEP, SAI4_D3, SAI1_D3,<br>DFSDM1_DATIN2, PSSI_D15,<br>SPDIFRX1_IN4, OCTOSPIM_P1_DQS,<br>ETH_MII_RXD1/ETH_RMII_RXD1,<br>FMC_SDCKE0, COMP1_OUT,<br>LCD_DE, EVENTOUT|ADC12_INN4,<br>ADC12_INP8,<br>OPAMP1_VINM|
|J4|34|46|L4|PB0|I/O|TT_ha|-|TIM1_CH2N, TIM3_CH3, TIM8_CH2N,<br>OCTOSPIM_P1_IO1,<br>DFSDM1_CKOUT, UART4_CTS,<br>LCD_R3, OTG_HS_ULPI_D1,<br>ETH_MII_RXD2, LCD_G1, EVENTOUT|ADC12_INN5,<br>ADC12_INP9,<br>OPAMP1_VINP,<br>COMP1_INP|
|K4|35|47|M4|PB1|I/O|FT_ha|-|TIM1_CH3N, TIM3_CH4, TIM8_CH3N,<br>OCTOSPIM_P1_IO0,<br>DFSDM1_DATIN1, LCD_R6,<br>OTG_HS_ULPI_D2, ETH_MII_RXD3,<br>LCD_G0, EVENTOUT|ADC12_INP5,<br>COMP1_INM|
|G5|36|48|J5|PB2|I/O|FT_ha|-|RTC_OUT, SAI4_D1, SAI1_D1,<br>DFSDM1_CKIN1, SAI1_SD_A,<br>SPI3_MOSI/I2S3_SDO, SAI4_SD_A,<br>OCTOSPIM_P1_CLK,<br>OCTOSPIM_P1_DQS, ETH_TX_ER,<br>TIM23_ETR, EVENTOUT|COMP1_INP|



DS13313 Rev 4 

61/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|-|-|49|M5|PF11|I/O|FT_ha|-|SPI5_MOSI, OCTOSPIM_P1_NCLK,<br>SAI4_SD_B, FMC_NRAS,<br>DCMI_D12/PSSI_D12, TIM24_CH1,<br>EVENTOUT|ADC1_INP2|
|-|-|50|L5|PF12|I/O|FT_ha|-|OCTOSPIM_P2_DQS, FMC_A6,<br>TIM24_CH2, EVENTOUT|ADC1_INN2,<br>ADC1_INP6|
|-|-|51|-|VSS|S|-|-|-|-|
|-|-|52|-|VDD|S|-|-|-|-|
|-|-|53|K5|PF13|I/O|FT_ha|-|DFSDM1_DATIN6, I2C4_SMBA,<br>FMC_A7, TIM24_CH3, EVENTOUT|ADC2_INP2|
|-|-|54|M6|PF14|I/O|FT_fha|-|DFSDM1_CKIN6, I2C4_SCL, FMC_A8,<br>TIM24_CH4, EVENTOUT|ADC2_INN2,<br>ADC2_INP6|
|-|-|55|L6|PF15|I/O|FT_fh|-|I2C4_SDA, FMC_A9, EVENTOUT|-|
|-|-|56|K6|PG0|I/O|FT_h|-|OCTOSPIM_P2_IO4, UART9_RX,<br>FMC_A10, EVENTOUT|-|
|-|-|57|J6|PG1|I/O|TT_h|-|OCTOSPIM_P2_IO5, UART9_TX,<br>FMC_A11, EVENTOUT|OPAMP2_VINM|
|H5|37|58|M7|PE7|I/O|TT_ha|-|TIM1_ETR, DFSDM1_DATIN2,<br>UART7_RX, OCTOSPIM_P1_IO4,<br>FMC_D4/FMC_AD4, EVENTOUT|OPAMP2_VOUT,<br>COMP2_INM|
|J5|38|59|L7|PE8|I/O|TT_ha|-|TIM1_CH1N, DFSDM1_CKIN2,<br>UART7_TX, OCTOSPIM_P1_IO5,<br>FMC_D5/FMC_AD5, COMP2_OUT,<br>EVENTOUT|OPAMP2_VINM|
|K5|39|60|K7|PE9|I/O|TT_ha|-|TIM1_CH1, DFSDM1_CKOUT,<br>UART7_RTS/UART7_DE,<br>OCTOSPIM_P1_IO6,<br>FMC_D6/FMC_AD6, EVENTOUT|OPAMP2_VINP,<br>COMP2_INP|
|-|-|61|-|VSS|S|-|-|-|-|
|-|-|62|-|VDD|S|-|-|-|-|
|G6|40|63|J7|PE10|I/O|FT_ha|-|TIM1_CH2N, DFSDM1_DATIN4,<br>UART7_CTS, OCTOSPIM_P1_IO7,<br>FMC_D7/FMC_AD7, EVENTOUT|COMP2_INM|
|H6|41|64|H8|PE11|I/O|FT_ha|-|TIM1_CH2, DFSDM1_CKIN4,<br>SPI4_NSS(boot), SAI4_SD_B,<br>OCTOSPIM_P1_NCS,<br>FMC_D8/FMC_AD8, LCD_G3,<br>EVENTOUT|COMP2_INP|



62/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|J6|42|65|J8|PE12|I/O|FT_h|-|TIM1_CH3N, DFSDM1_DATIN5,<br>SPI4_SCK(boot), SAI4_SCK_B,<br>FMC_D9/FMC_AD9, COMP1_OUT,<br>LCD_B4, EVENTOUT|-|
|K6|43|66|K8|PE13|I/O|FT_h|-|TIM1_CH3, DFSDM1_CKIN5,<br>SPI4_MISO(boot), SAI4_FS_B,<br>FMC_D10/FMC_AD10, COMP2_OUT,<br>LCD_DE, EVENTOUT|-|
|G7|44|67|L8|PE14|I/O|FT_h|-|TIM1_CH4, SPI4_MOSI(boot),<br>SAI4_MCLK_B, FMC_D11/FMC_AD11,<br>LCD_CLK, EVENTOUT|-|
|H7|45|68|M8|PE15|I/O|FT_h|-|TIM1_BKIN, USART10_CK,<br>FMC_D12/FMC_AD12,<br>TIM1_BKIN_COMP12, LCD_R7,<br>EVENTOUT|-|
|J7|46|69|M9|PB10|I/O|FT_fh|-|TIM2_CH3, LPTIM2_IN1, I2C2_SCL,<br>SPI2_SCK/I2S2_CK,<br>DFSDM1_DATIN7, USART3_TX(boot),<br>OCTOSPIM_P1_NCS,<br>OTG_HS_ULPI_D3, ETH_MII_RX_ER,<br>LCD_G4, EVENTOUT|-|
|K7|47|70|M10|PB11|I/O|FT_f|-|TIM2_CH4, LPTIM2_ETR, I2C2_SDA,<br>DFSDM1_CKIN7, USART3_RX(boot),<br>OTG_HS_ULPI_D4,<br>ETH_MII_TX_EN/ETH_RMII_TX_EN,<br>LCD_G5, EVENTOUT|-|
|F8|48|71|H7|VCAP|S|-|-|-|-|
|-|49|-|-|VSS|S|-|-|-|-|
|-|50|72|-|VDD|S|-|-|-|-|
|K8|51|73|M11|PB12|I/O|FT_h|-|TIM1_BKIN, OCTOSPIM_P1_NCLK,<br>I2C2_SMBA, SPI2_NSS/I2S2_WS,<br>DFSDM1_DATIN1, USART3_CK,<br>FDCAN2_RX, OTG_HS_ULPI_D5,<br>ETH_MII_TXD0/ETH_RMII_TXD0,<br>OCTOSPIM_P1_IO0,<br>TIM1_BKIN_COMP12, UART5_RX,<br>EVENTOUT|-|



DS13313 Rev 4 

63/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|J8|52|74|M12|PB13|I/O|FT_h|-|TIM1_CH1N, LPTIM2_OUT,<br>OCTOSPIM_P1_IO2,<br>SPI2_SCK/I2S2_CK, DFSDM1_CKIN1,<br>USART3_CTS/USART3_NSS,<br>FDCAN2_TX, OTG_HS_ULPI_D6,<br>ETH_MII_TXD1/ETH_RMII_TXD1,<br>SDMMC1_D0, DCMI_D2/PSSI_D2,<br>UART5_TX, EVENTOUT|-|
|H10|53|75|L11|PB14|I/O|FT_h|-|TIM1_CH2N, TIM12_CH1,<br>TIM8_CH2N, USART1_TX,<br>SPI2_MISO/I2S2_SDI,<br>DFSDM1_DATIN2,<br>USART3_RTS/USART3_DE,<br>UART4_RTS/UART4_DE,<br>SDMMC2_D0, FMC_D10/FMC_AD10,<br>LCD_CLK, EVENTOUT|-|
|G10|54|76|L12|PB15|I/O|FT_h|-|RTC_REFIN, TIM1_CH3N,<br>TIM12_CH2, TIM8_CH3N,<br>USART1_RX, SPI2_MOSI/I2S2_SDO,<br>DFSDM1_CKIN2, UART4_CTS,<br>SDMMC2_D1, FMC_D11/FMC_AD11,<br>LCD_G7, EVENTOUT|-|
|K9|55|77|L9|PD8|I/O|FT_h|-|DFSDM1_CKIN3, USART3_TX(boot),<br>SPDIFRX1_IN2,<br>FMC_D13/FMC_AD13, EVENTOUT|-|
|J9|56|78|K9|PD9|I/O|FT_h|-|DFSDM1_DATIN3, USART3_RX(boot),<br>FMC_D14/FMC_AD14, EVENTOUT|-|
|H9|57|79|J9|PD10|I/O|FT_h|-|DFSDM1_CKOUT, USART3_CK,<br>FMC_D15/FMC_AD15, LCD_B3,<br>EVENTOUT|-|
|G9|58|80|H9|PD11|I/O|FT_h|-|LPTIM2_IN2, I2C4_SMBA,<br>USART3_CTS/USART3_NSS,<br>OCTOSPIM_P1_IO0, SAI4_SD_A,<br>FMC_A16/FMC_CLE, EVENTOUT|-|
|K10|59|81|L10|PD12|I/O|FT_fh|-|LPTIM1_IN1, TIM4_CH1, LPTIM2_IN1,<br>I2C4_SCL, FDCAN3_RX,<br>USART3_RTS/USART3_DE,<br>OCTOSPIM_P1_IO1, SAI4_FS_A,<br>FMC_A17/FMC_ALE,<br>DCMI_D12/PSSI_D12, EVENTOUT|-|



64/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|J10|60|82|K10|PD13|I/O|FT_fh|-|LPTIM1_OUT, TIM4_CH2, I2C4_SDA,<br>FDCAN3_TX, OCTOSPIM_P1_IO3,<br>SAI4_SCK_A,<br>UART9_RTS/UART9_DE, FMC_A18,<br>DCMI_D13/PSSI_D13, EVENTOUT|-|
|-|-|83|-|VSS|S|-|-|-|-|
|-|-|84|-|VDD|S|-|-|-|-|
|H8|61|85|K11|PD14|I/O|FT_h|-|TIM4_CH3, UART8_CTS, UART9_RX,<br>FMC_D0/FMC_AD0, EVENTOUT|-|
|G8|62|86|K12|PD15|I/O|FT_h|-|TIM4_CH4, UART8_RTS/UART8_DE,<br>UART9_TX, FMC_D1/FMC_AD1,<br>EVENTOUT|-|
|-|-|87|J12|PG2|I/O|FT_h|-|TIM8_BKIN, TIM8_BKIN_COMP12,<br>FMC_A12, TIM24_ETR, EVENTOUT|-|
|-|-|88|J11|PG3|I/O|FT_h|-|TIM8_BKIN2, TIM8_BKIN2_COMP12,<br>FMC_A13, TIM23_ETR, EVENTOUT|-|
|-|-|89|J10|PG4|I/O|FT_h|-|TIM1_BKIN2, TIM1_BKIN2_COMP12,<br>FMC_A14/FMC_BA0, EVENTOUT|-|
|-|-|90|H12|PG5|I/O|FT_h|-|TIM1_ETR, FMC_A15/FMC_BA1,<br>EVENTOUT|-|
|-|-|91|H11|PG6|I/O|FT_h|-|TIM17_BKIN, OCTOSPIM_P1_NCS,<br>FMC_NE3, DCMI_D12/PSSI_D12,<br>LCD_R7, EVENTOUT|-|
|-|-|92|H10|PG7|I/O|FT_h|-|SAI1_MCLK_A, USART6_CK,<br>OCTOSPIM_P2_DQS, FMC_INT,<br>DCMI_D13/PSSI_D13, LCD_CLK,<br>EVENTOUT|-|
|-|-|93|G11|PG8|I/O|FT_h|-|TIM8_ETR, SPI6_NSS/I2S6_WS,<br>USART6_RTS/USART6_DE,<br>SPDIFRX1_IN3, ETH_PPS_OUT,<br>FMC_SDCLK, LCD_G7, EVENTOUT|-|
|-|-|94|-|VSS|S|-|-|-|-|
|F6|-|95|C11|VDD33USB|S|-|-|-|-|
|F10|63|96|G12|PC6|I/O|FT_h|-|TIM3_CH1, TIM8_CH1,<br>DFSDM1_CKIN3, I2S2_MCK,<br>USART6_TX, SDMMC1_D0DIR,<br>FMC_NWAIT, SDMMC2_D6,<br>SDMMC1_D6, DCMI_D0/PSSI_D0,<br>LCD_HSYNC, EVENTOUT|SWPMI_IO|



DS13313 Rev 4 

65/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|E10|64|97|F12|PC7|I/O|FT_h|-|DBTRGIO, TIM3_CH2, TIM8_CH2,<br>DFSDM1_DATIN3, I2S3_MCK,<br>USART6_RX, SDMMC1_D123DIR,<br>FMC_NE1, SDMMC2_D7, SWPMI_TX,<br>SDMMC1_D7, DCMI_D1/PSSI_D1,<br>LCD_G6, EVENTOUT|-|
|F9|65|98|F11|PC8|I/O|FT_h|-|TRACED1, TIM3_CH3, TIM8_CH3,<br>USART6_CK,<br>UART5_RTS/UART5_DE,<br>FMC_NE2/FMC_NCE, FMC_INT,<br>SWPMI_RX, SDMMC1_D0,<br>DCMI_D2/PSSI_D2, EVENTOUT|-|
|E9|66|99|E11|PC9|I/O|FT_fh|-|MCO2, TIM3_CH4, TIM8_CH4,<br>I2C3_SDA(boot), I2S_CKIN,<br>I2C5_SDA, UART5_CTS,<br>OCTOSPIM_P1_IO0, LCD_G3,<br>SWPMI_SUSPEND, SDMMC1_D1,<br>DCMI_D3/PSSI_D3, LCD_B2,<br>EVENTOUT|-|
|D9|67|100|E12|PA8|I/O|FT_fh|-|MCO1, TIM1_CH1, TIM8_BKIN2,<br>I2C3_SCL(boot), I2C5_SCL,<br>USART1_CK, OTG_HS_SOF,<br>UART7_RX, TIM8_BKIN2_COMP12,<br>LCD_B3, LCD_R6, EVENTOUT|-|
|C9|68|101|D12|PA9|I/O|FT_u|-|TIM1_CH2, LPUART1_TX,<br>I2C3_SMBA, SPI2_SCK/I2S2_CK,<br>I2C5_SMBA, USART1_TX(boot),<br>ETH_TX_ER, DCMI_D0/PSSI_D0,<br>LCD_R5, EVENTOUT|OTG_HS_VBUS|
|D10|69|102|D11|PA10|I/O|FT_u|-|TIM1_CH3, LPUART1_RX,<br>USART1_RX(boot), OTG_HS_ID,<br>MDIOS_MDIO, LCD_B4,<br>DCMI_D1/PSSI_D1, LCD_B1,<br>EVENTOUT|-|
|C10|70|103|C12|PA11|I/O|FT_u|-|TIM1_CH4, LPUART1_CTS,<br>SPI2_NSS/I2S2_WS, UART4_RX,<br>USART1_CTS/USART1_NSS,<br>FDCAN1_RX, LCD_R4, EVENTOUT|OTG_HS_DM<br>(boot)|
|B10|71|104|B12|PA12|I/O|FT_u|-|TIM1_ETR,<br>LPUART1_RTS/LPUART1_DE,<br>SPI2_SCK/I2S2_CK, UART4_TX,<br>USART1_RTS/USART1_DE,<br>SAI4_FS_B, FDCAN1_TX,<br>TIM1_BKIN2, LCD_R5, EVENTOUT|OTG_HS_DP<br>(boot)|



66/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|A10|72|105|A12|PA13(JTMS/SWDIO)|I/O|FT|-|JTMS/SWDIO, EVENTOUT|-|
|E7|73|106|G9|VCAP|S|-|-|-|-|
|-|74|107|-|VSS|S|-|-|-|-|
|-|75|108|-|VDD|S|-|-|-|-|
|A9|76|109|A11|PA14(JTCK/SWCLK)|I/O|FT|-|JTCK/SWCLK, EVENTOUT|-|
|A8|77|110|A10|PA15(JTDI)|I/O|FT|-|JTDI, TIM2_CH1/TIM2_ETR, CEC,<br>SPI1_NSS/I2S1_WS,<br>SPI3_NSS(boot)/I2S3_WS,<br>SPI6_NSS/I2S6_WS,<br>UART4_RTS/UART4_DE, LCD_R3,<br>UART7_TX, LCD_B6, EVENTOUT|-|
|B9|78|111|B11|PC10|I/O|FT_fh|-|DFSDM1_CKIN5, I2C5_SDA,<br>SPI3_SCK(boot)/I2S3_CK,<br>USART3_TX, UART4_TX,<br>OCTOSPIM_P1_IO1, LCD_B1,<br>SWPMI_RX, SDMMC1_D2,<br>DCMI_D8/PSSI_D8, LCD_R2,<br>EVENTOUT|-|
|B8|79|112|B10|PC11|I/O|FT_fh|-|DFSDM1_DATIN5, I2C5_SCL,<br>SPI3_MISO(boot)/I2S3_SDI,<br>USART3_RX, UART4_RX,<br>OCTOSPIM_P1_NCS, SDMMC1_D3,<br>DCMI_D4/PSSI_D4, LCD_B4,<br>EVENTOUT|-|
|C8|80|113|C10|PC12|I/O|FT_h|-|TRACED3, FMC_D6/FMC_AD6,<br>TIM15_CH1, I2C5_SMBA,<br>SPI6_SCK/I2S6_CK,<br>SPI3_MOSI(boot)/I2S3_SDO,<br>USART3_CK, UART5_TX,<br>SDMMC1_CK, DCMI_D9/PSSI_D9,<br>LCD_R6, EVENTOUT|-|
|D8|81|114|E10|PD0|I/O|FT_h|-|DFSDM1_CKIN6, UART4_RX,<br>FDCAN1_RX(boot), UART9_CTS,<br>FMC_D2/FMC_AD2, LCD_B1,<br>EVENTOUT|-|
|E8|82|115|D10|PD1|I/O|FT_h|-|DFSDM1_DATIN6, UART4_TX,<br>FDCAN1_TX(boot),<br>FMC_D3/FMC_AD3, EVENTOUT|-|



DS13313 Rev 4 

67/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|B7|83|116|E9|PD2|I/O|FT_h|-|TRACED2, FMC_D7/FMC_AD7,<br>TIM3_ETR, TIM15_BKIN, UART5_RX,<br>LCD_B7, SDMMC1_CMD,<br>DCMI_D11/PSSI_D11, LCD_B2,<br>EVENTOUT|-|
|C7|84|117|D9|PD3|I/O|FT_h|-|DFSDM1_CKOUT,<br>SPI2_SCK/I2S2_CK,<br>USART2_CTS/USART2_NSS,<br>FMC_CLK, DCMI_D5/PSSI_D5,<br>LCD_G7, EVENTOUT|-|
|D7|85|118|C9|PD4|I/O|FT_h|-|USART2_RTS/USART2_DE,<br>OCTOSPIM_P1_IO4, FMC_NOE,<br>EVENTOUT|-|
|B6|86|119|B9|PD5|I/O|FT_h|-|USART2_TX, OCTOSPIM_P1_IO5,<br>FMC_NWE, EVENTOUT|-|
|-|-|120|-|VSS|S|-|-|-|-|
|-|-|121|-|VDD|S|-|-|-|-|
|C6|87|122|A8|PD6|I/O|FT_h|-|SAI4_D1, SAI1_D1, DFSDM1_CKIN4,<br>DFSDM1_DATIN1,<br>SPI3_MOSI/I2S3_SDO, SAI1_SD_A,<br>USART2_RX, SAI4_SD_A,<br>OCTOSPIM_P1_IO6, SDMMC2_CK,<br>FMC_NWAIT, DCMI_D10/PSSI_D10,<br>LCD_B2, EVENTOUT|-|
|D6|88|123|A9|PD7|I/O|FT_h|-|DFSDM1_DATIN4,<br>SPI1_MOSI/I2S1_SDO,<br>DFSDM1_CKIN1, USART2_CK,<br>SPDIFRX1_IN1, OCTOSPIM_P1_IO7,<br>SDMMC2_CMD, FMC_NE1,<br>EVENTOUT|-|
|-|-|124|E8|PG9|I/O|FT_h|-|FDCAN3_TX, SPI1_MISO/I2S1_SDI,<br>USART6_RX, SPDIFRX1_IN4,<br>OCTOSPIM_P1_IO6, SAI4_FS_B,<br>SDMMC2_D0, FMC_NE2/FMC_NCE,<br>DCMI_VSYNC/PSSI_RDY, EVENTOUT|-|
|-|-|125|D8|PG10|I/O|FT_h|-|FDCAN3_RX, OCTOSPIM_P2_IO6,<br>SPI1_NSS/I2S1_WS, LCD_G3,<br>SAI4_SD_B, SDMMC2_D1, FMC_NE3,<br>DCMI_D2/PSSI_D2, LCD_B2,<br>EVENTOUT|-|



68/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|-|-|126|C8|PG11|I/O|FT_h|-|LPTIM1_IN2, USART10_RX,<br>SPI1_SCK/I2S1_CK, SPDIFRX1_IN1,<br>OCTOSPIM_P2_IO7, SDMMC2_D2,<br>ETH_MII_TX_EN/ETH_RMII_TX_EN,<br>DCMI_D3/PSSI_D3, LCD_B3,<br>EVENTOUT|-|
|-|-|127|B8|PG12|I/O|FT_h|-|LPTIM1_IN1, OCTOSPIM_P2_NCS,<br>USART10_TX, SPI6_MISO/I2S6_SDI,<br>USART6_RTS/USART6_DE,<br>SPDIFRX1_IN2, LCD_B4,<br>SDMMC2_D3,<br>ETH_MII_TXD1/ETH_RMII_TXD1,<br>FMC_NE4, TIM23_CH1, LCD_B1,<br>EVENTOUT|-|
|-|-|128|D7|PG13|I/O|FT_h|-|TRACED0, LPTIM1_OUT,<br>USART10_CTS/USART10_NSS,<br>SPI6_SCK/I2S6_CK,<br>USART6_CTS/USART6_NSS,<br>SDMMC2_D6,<br>ETH_MII_TXD0/ETH_RMII_TXD0,<br>FMC_A24, TIM23_CH2, LCD_R0,<br>EVENTOUT|-|
|-|-|129|C7|PG14|I/O|FT_h|-|TRACED1, LPTIM1_ETR,<br>USART10_RTS/USART10_DE,<br>SPI6_MOSI/I2S6_SDO, USART6_TX,<br>OCTOSPIM_P1_IO7, SDMMC2_D7,<br>ETH_MII_TXD1/ETH_RMII_TXD1,<br>FMC_A25, TIM23_CH3, LCD_B0,<br>EVENTOUT|-|
|-|-|130|-|VSS|S|-|-|-|-|
|-|-|131|-|VDD|S|-|-|-|-|
|-|-|132|B7|PG15|I/O|FT_h|-|USART6_CTS/USART6_NSS,<br>OCTOSPIM_P2_DQS, USART10_CK,<br>FMC_NCAS, DCMI_D13/PSSI_D13,<br>EVENTOUT|-|
|A7|89|133|A7|PB3<br>(JTDO/TRACESWO)|I/O|FT_h|-|JTDO/TRACESWO, TIM2_CH2,<br>SPI1_SCK/I2S1_CK,<br>SPI3_SCK/I2S3_CK,<br>SPI6_SCK/I2S6_CK, SDMMC2_D2,<br>CRS_SYNC, UART7_RX, TIM24_ETR,<br>EVENTOUT|-|



DS13313 Rev 4 

69/257 

**Pinouts, pin descriptions and alternate functions** 

**STM32H723xE/G** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|A6|90|134|A6|PB4(NJTRST)|I/O|FT_h|-|NJTRST, TIM16_BKIN, TIM3_CH1,<br>SPI1_MISO/I2S1_SDI,<br>SPI3_MISO/I2S3_SDI,<br>SPI2_NSS/I2S2_WS,<br>SPI6_MISO/I2S6_SDI, SDMMC2_D3,<br>UART7_TX, EVENTOUT|-|
|C5|91|135|B6|PB5|I/O|FT_h|-|TIM17_BKIN, TIM3_CH2, LCD_B5,<br>I2C1_SMBA, SPI1_MOSI/I2S1_SDO,<br>I2C4_SMBA, SPI3_MOSI/I2S3_SDO,<br>SPI6_MOSI/I2S6_SDO, FDCAN2_RX,<br>OTG_HS_ULPI_D7, ETH_PPS_OUT,<br>FMC_SDCKE1, DCMI_D10/PSSI_D10,<br>UART5_RX, EVENTOUT|-|
|B5|92|136|C6|PB6|I/O|FT_fh|-|TIM16_CH1N, TIM4_CH1,<br>I2C1_SCL(boot), CEC, I2C4_SCL,<br>USART1_TX, LPUART1_TX,<br>FDCAN2_TX, OCTOSPIM_P1_NCS,<br>DFSDM1_DATIN5, FMC_SDNE1,<br>DCMI_D5/PSSI_D5, UART5_TX,<br>EVENTOUT|-|
|A5|93|137|D6|PB7|I/O|FT_fa|-|TIM17_CH1N, TIM4_CH2, I2C1_SDA,<br>I2C4_SDA, USART1_RX,<br>LPUART1_RX, DFSDM1_CKIN5,<br>FMC_NL, DCMI_VSYNC/PSSI_RDY,<br>EVENTOUT|PVD_IN|
|D5|94|138|D5|BOOT0|I|B|-|-|VPP|
|B4|95|139|C5|PB8|I/O|FT_fh|-|TIM16_CH1, TIM4_CH3,<br>DFSDM1_CKIN7, I2C1_SCL,<br>I2C4_SCL, SDMMC1_CKIN,<br>UART4_RX, FDCAN1_RX,<br>SDMMC2_D4, ETH_MII_TXD3,<br>SDMMC1_D4, DCMI_D6/PSSI_D6,<br>LCD_B6, EVENTOUT|-|
|A4|96|140|B5|PB9|I/O|FT_fh|-|TIM17_CH1, TIM4_CH4,<br>DFSDM1_DATIN7, I2C1_SDA(boot),<br>SPI2_NSS/I2S2_WS, I2C4_SDA,<br>SDMMC1_CDIR, UART4_TX,<br>FDCAN1_TX, SDMMC2_D5,<br>I2C4_SMBA, SDMMC1_D5,<br>DCMI_D7/PSSI_D7, LCD_B7,<br>EVENTOUT|-|



70/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Pinouts, pin descriptions and alternate functions** 

**Table 7. STM32H723 pin and ball descriptions (continued)** 

|**Pin number**|**Pin number**|**Pin number**|**Pin number**|**Pin name (function**<br>**after reset)**|**Pin type**|**I/O structure**|**Notes**|**Alternate functions**|**Additional**<br>**functions**|
|---|---|---|---|---|---|---|---|---|---|
|**TFBGA100**|**LQFP100**|**LQFP144**|**UFBGA144**|||||||
|D4|97|141|A5|PE0|I/O|FT_h|-|LPTIM1_ETR, TIM4_ETR,<br>LPTIM2_ETR, UART8_RX,<br>SAI4_MCLK_A, FMC_NBL0,<br>DCMI_D2/PSSI_D2, LCD_R0,<br>EVENTOUT|-|
|C4|98|142|A4|PE1|I/O|FT_h|-|LPTIM1_IN2, UART8_TX, FMC_NBL1,<br>DCMI_D3/PSSI_D3, LCD_R6,<br>EVENTOUT|-|
|-|99|-|-|VSS|S|-|-|-|-|
|F7|-|143|E5|PDR_ON|S|-|-|-|-|
|-|100|144|-|VDD|S|-|-|-|-|
|C2|-|-|D2|VSS|S|-|-|-|-|
|E6|-|-|E6|VSS|S|-|-|-|-|
|J1|-|-|E7|VSS|S|-|-|-|-|
|E4|-|-|G4|VSS|S|-|-|-|-|
|E5|-|-|G8|VSS|S|-|-|-|-|
|-|-|-|G10|VSS|S|-|-|-|-|
|-|-|-|H5|VSS|S|-|-|-|-|
|-|-|-|H6|VSS|S|-|-|-|-|
|D2|-|-|D3|VDD|S|-|-|-|-|
|F5|-|-|F4|VDD|S|-|-|-|-|
|K1|-|-|F5|VDD|S|-|-|-|-|
|F4|-|-|F6|VDD|S|-|-|-|-|
|-|-|-|F7|VDD|S|-|-|-|-|
|-|-|-|F8|VDD|S|-|-|-|-|
|-|-|-|F9|VDD|S|-|-|-|-|
|-|-|-|F10|VDD|S|-|-|-|-|
|-|-|-|G5|VDD|S|-|-|-|-|
|-|-|-|G6|VDD|S|-|-|-|-|
|-|-|-|G7|VDD|S|-|-|-|-|



1. There is a direct path between Pxy_C and Pxy pins/balls, through an analog switch. Pxy alternate functions are available on Pxy_C when the analog switch is closed. The analog switch is configured through a SYSCFG register. Refer to the product reference manual for a detailed description of the switch configuration bits 

2. Pxy_C pins have specific electrical limitations described in _Section 6: Electrical characteristics_ . 

DS13313 Rev 4 

71/257 

**Table 8. STM32H723 pin alternate functions** 

||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
|Port A|PA0|-|TIM2_CH<br>1/TIM2_<br>ETR|TIM5_CH1|TIM8_<br>ETR|TIM15_<br>BKIN|SPI6_<br>NSS/I2S<br>6_WS|-|USART2<br>_CTS/<br>USART2<br>_NSS|UART4_<br>TX|SDMMC2_<br>CMD|SAI4_SD_<br>B|ETH_MII_<br>CRS|FMC_A19|-|-|EVENT<br>OUT|
||PA1|-|TIM2_CH<br>2|TIM5_CH2|LPTIM3_<br>OUT|TIM15_<br>CH1N|-|-|USART2<br>_RTS/<br>USART2<br>_DE|UART4_<br>RX|OCTOSPI<br>M_P1_IO3|SAI4_<br>MCLK_B|ETH_MII_<br>RX_CLK/<br>ETH_RMII_<br>REF_CLK|OCTOSPI<br>M_P1_<br>DQS|-|LCD_<br>R2|EVENT<br>OUT|
||PA2|-|TIM2_CH<br>3|TIM5_CH3|LPTIM4_<br>OUT|TIM15_<br>CH1|-|OCTOSPI<br>M_P1_IO0|USART2<br>_TX|SAI4_SCK<br>_B|-|-|ETH_MDIO|MDIOS_<br>MDIO|-|LCD_R<br>1|EVENT<br>OUT|
||PA3|-|TIM2_CH<br>4|TIM5_CH4|LPTIM5_<br>OUT|TIM15_<br>CH2|I2S6_<br>MCK|OCTOSPI<br>M_P1_IO2|USART2<br>_RX|-|LCD_B2|OTG_HS_<br>ULPI_D0|ETH_MII_<br>COL|OCTOSPI<br>M_P1_<br>CLK|-|LCD_B<br>5|EVENT<br>OUT|
||PA4|D1PWR<br>EN|-|TIM5_<br>ETR|-|-|SPI1_<br>NSS/<br>I2S1_WS|SPI3_NSS<br>/I2S3_WS|USART2<br>_CK|SPI6_NSS<br>/I2S6_WS|-|-|-|FMC_D8/<br>FMC_AD8|DCMI_<br>HSYNC/<br>PSSI_DE|LCD_<br>VSYNC|EVENT<br>OUT|
||PA5|D2PWR<br>EN|TIM2_CH<br>1/TIM2_<br>ETR|-|TIM8_CH<br>1N|-|SPI1_<br>SCK/<br>I2S1_CK|-|-|SPI6_SCK<br>/I2S6_CK|-|OTG_HS_<br>ULPI_CK|-|FMC_D9/<br>FMC_AD9|PSSI_D1<br>4|LCD_R<br>4|EVENT<br>OUT|
||PA6|-|TIM1_<br>BKIN|TIM3_CH1|TIM8_<br>BKIN|-|SPI1_<br>MISO/<br>I2S1_SDI|OCTOSPI<br>M_P1_IO3|-|SPI6_<br>MISO/I2S6<br>_SDI|TIM13_CH<br>1|TIM8_<br>BKIN_<br>COMP12|MDIOS_<br>MDC|TIM1_<br>BKIN_<br>COMP12|DCMI_<br>PIXCLK/<br>PSSI_<br>PDCK|LCD_G<br>2|EVENT<br>OUT|
||PA7|-|TIM1_CH<br>1N|TIM3_CH2|TIM8_CH<br>1N|-|SPI1_<br>MOSI/I2S<br>1_SDO|-|-|SPI6_<br>MOSI/I2S6<br>_SDO|TIM14_CH<br>1|OCTOSPI<br>M_P1_IO2|ETH_MII_<br>RX_DV/<br>ETH_RMII_<br>CRS_DV|FMC_SDN<br>WE|-|LCD_<br>VSYNC|EVENT<br>OUT|



**Table 8. STM32H723 pin alternate functions (continued)** 

|DS13313 Rev 4||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port A|PA8|MCO1|TIM1_CH<br>1|-|TIM8_<br>BKIN2|I2C3_<br>SCL|-|I2C5_SCL|USART1<br>_CK|-|-|OTG_HS_<br>SOF|UART7_RX|TIM8_<br>BKIN2_<br>COMP12|LCD_B3|LCD_R<br>6|EVENT<br>OUT|
|||PA9|-|TIM1_CH<br>2|-|LPUART<br>1_TX|I2C3_<br>SMBA|SPI2_<br>SCK/<br>I2S2_CK|I2C5_<br>SMBA|USART1<br>_TX|-|-|-|ETH_TX_<br>ER|-|DCMI_<br>D0/PSSI<br>_D0|LCD_R<br>5|EVENT<br>OUT|
|||PA10|-|TIM1_CH<br>3|-|LPUART<br>1_RX|-|-|-|USART1<br>_RX|-|-|OTG_HS_<br>ID|MDIOS_<br>MDIO|LCD_B4|DCMI_<br>D1/PSSI<br>_D1|LCD_B<br>1|EVENT<br>OUT|
|||PA11|-|TIM1_CH<br>4|-|LPUART<br>1_CTS|-|SPI2_<br>NSS/<br>I2S2_WS|UART4_<br>RX|USART1<br>_CTS/<br>USART1<br>_NSS|-|FDCAN1_<br>RX|-|-|-|-|LCD_R<br>4|EVENT<br>OUT|
|||PA12|-|TIM1_<br>ETR|-|LPUART<br>1_RTS/<br>LPUART<br>1_DE|-|SPI2_<br>SCK/<br>I2S2_CK|UART4_<br>TX|USART1<br>_RTS/<br>USART1<br>_DE|SAI4_FS_<br>B|FDCAN1_<br>TX|-|-|TIM1_<br>BKIN2|-|LCD_R<br>5|EVENT<br>OUT|
|||PA13|JTMS/<br>SWDIO|-|-|-|-|-|-|-|-|-|-|-|-|-|-|EVENT<br>OUT|
|||PA14|JTCK/<br>SWCLK|-|-|-|-|-|-|-|-|-|-|-|-|-|-|EVENT<br>OUT|
|||PA15|JTDI|TIM2_<br>CH1/TIM2<br>_ETR|-|-|CEC|SPI1_<br>NSS/<br>I2S1_WS|SPI3_NSS<br>/I2S3_WS|SPI6_<br>NSS/<br>I2S6_WS|UART4_<br>RTS/<br>UART4_<br>DE|LCD_R3|-|UART7_TX|-|-|LCD_B<br>6|EVENT<br>OUT|



|74/257<br>DS13313 Rev 4|||**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port B|PB0|-|TIM1_CH<br>2N|TIM3_CH3|TIM8_CH<br>2N|OCTO<br>SPIM_P1<br>_IO1|-|DFSDM1_<br>CKOUT|-|UART4_<br>CTS|LCD_R3|OTG_HS_<br>ULPI_D1|ETH_MII_<br>RXD2|-|-|LCD_G<br>1|EVENT<br>OUT|
|||PB1|-|TIM1_CH<br>3N|TIM3_CH4|TIM8_CH<br>3N|OCTO<br>SPIM_P1<br>_IO0|-|DFSDM1_<br>DATIN1|-|-|LCD_R6|OTG_HS_<br>ULPI_D2|ETH_MII_<br>RXD3|-|-|LCD_G<br>0|EVENT<br>OUT|
|||PB2|RTC_<br>OUT|SAI4_D1|SAI1_D1|-|DFSDM1<br>_CKIN1|-|SAI1_SD_<br>A|SPI3_<br>MOSI/I2S<br>3_SDO|SAI4_SD_<br>A|OCTO<br>SPIM_P1_<br>CLK|OCTO<br>SPIM_P1_<br>DQS|ETH_TX_<br>ER|-|TIM23_<br>ETR|-|EVENT<br>OUT|
|||PB3|JTDO/<br>TRACE<br>SWO|TIM2_CH<br>2|-|-|-|SPI1_<br>SCK/<br>I2S1_CK|SPI3_SCK<br>/I2S3_CK|-|SPI6_SCK<br>/I2S6_CK|SDMMC2_<br>D2|CRS_<br>SYNC|UART7_RX|-|-|TIM24_<br>ETR|EVENT<br>OUT|
|||PB4|NJT<br>RST|TIM16_<br>BKIN|TIM3_CH1|-|-|SPI1_<br>MISO/<br>I2S1_SDI|SPI3_<br>MISO/<br>I2S3_SDI|SPI2_<br>NSS/<br>I2S2_WS|SPI6_<br>MISO/<br>I2S6_SDI|SDMMC2_<br>D3|-|UART7_TX|-|-|-|EVENT<br>OUT|
|||PB5|-|TIM17_<br>BKIN|TIM3_CH2|LCD_B5|I2C1_<br>SMBA|SPI1_<br>MOSI/I2S<br>1_SDO|I2C4_<br>SMBA|SPI3_<br>MOSI/I2S<br>3_SDO|SPI6_<br>MOSI/I2S6<br>_SDO|FDCAN2_<br>RX|OTG_HS_<br>ULPI_D7|ETH_PPS_<br>OUT|FMC_SDC<br>KE1|DCMI_<br>D10/PSS<br>I_D10|UART5<br>_RX|EVENT<br>OUT|
|||PB6|-|TIM16_<br>CH1N|TIM4_CH1|-|I2C1_<br>SCL|CEC|I2C4_SCL|USART1<br>_TX|LPUART1<br>_TX|FDCAN2_<br>TX|OCTO<br>SPIM_P1_<br>NCS|DFSDM1_<br>DATIN5|FMC_SDN<br>E1|DCMI_<br>D5/PSSI<br>_D5|UART5<br>_TX|EVENT<br>OUT|
|||PB7|-|TIM17_<br>CH1N|TIM4_CH2|-|I2C1_<br>SDA|-|I2C4_SDA|USART1<br>_RX|LPUART1<br>_RX|-|-|DFSDM1_<br>CKIN5|FMC_NL|DCMI_<br>VSYNC/<br>PSSI_<br>RDY|-|EVENT<br>OUT|
|||PB8|-|TIM16_C<br>H1|TIM4_CH3|DFSDM1<br>_CKIN7|I2C1_<br>SCL|-|I2C4_SCL|SDMMC1<br>_CKIN|UART4_<br>RX|FDCAN1_<br>RX|SDMMC2_<br>D4|ETH_MII_<br>TXD3|SDMMC1_<br>D4|DCMI_<br>D6/PSSI<br>_D6|LCD_B<br>6|EVENT<br>OUT|
|||PB9|-|TIM17_<br>CH1|TIM4_CH4|DFSDM1<br>_DATIN7|I2C1_<br>SDA|SPI2_<br>NSS/I2S<br>2_WS|I2C4_SDA|SDMMC1<br>_CDIR|UART4_<br>TX|FDCAN1_<br>TX|SDMMC2_<br>D5|I2C4_<br>SMBA|SDMMC1_<br>D5|DCMI_<br>D7/PSSI<br>_D7|LCD_B<br>7|EVENT<br>OUT|



**Table 8. STM32H723 pin alternate functions (continued)** 

|DS13313 Rev 4||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port B|PB10|-|TIM2_CH<br>3|-|LPTIM2_<br>IN1|I2C2_<br>SCL|SPI2_<br>SCK/<br>I2S2_CK|DFSDM1_<br>DATIN7|USART3<br>_TX|-|OCTO<br>SPIM_P1_<br>NCS|OTG_HS_<br>ULPI_D3|ETH_MII_<br>RX_ER|-|-|LCD_G<br>4|EVENT<br>OUT|
|||PB11|-|TIM2_CH<br>4|-|LPTIM2_<br>ETR|I2C2_<br>SDA|-|DFSDM1_<br>CKIN7|USART3<br>_RX|-|-|OTG_HS_<br>ULPI_D4|ETH_MII_<br>TX_EN/<br>ETH_RMII_<br>TX_EN|-|-|LCD_G<br>5|EVENT<br>OUT|
|||PB12|-|TIM1_BKI<br>N|-|OCTO<br>SPIM_P1<br>_NCLK|I2C2_SM<br>BA|SPI2_<br>NSS/<br>I2S2_WS|DFSDM1_<br>DATIN1|USART3<br>_CK|-|FDCAN2_<br>RX|OTG_HS_<br>ULPI_D5|ETH_MII_<br>TXD0/<br>ETH_RMII_<br>TXD0|OCTOSPI<br>M_P1_IO0|TIM1_<br>BKIN_<br>COMP12|UART5<br>_RX|EVENT<br>OUT|
|||PB13|-|TIM1_CH<br>1N|-|LPTIM2_<br>OUT|OCTO<br>SPIM_P1<br>_IO2|SPI2_<br>SCK/<br>I2S2_CK|DFSDM1_<br>CKIN1|USART3<br>_CTS/<br>USART3<br>_NSS|-|FDCAN2_<br>TX|OTG_HS_<br>ULPI_D6|ETH_MII_<br>TXD1/<br>ETH_RMII_<br>TXD1|SDMMC1_<br>D0|DCMI_<br>D2/PSSI<br>_D2|UART5<br>_TX|EVENT<br>OUT|
|||PB14|-|TIM1_CH<br>2N|TIM12_CH<br>1|TIM8_CH<br>2N|USART1<br>_TX|SPI2_<br>MISO/<br>I2S2_SDI|DFSDM1_<br>DATIN2|USART3<br>_RTS/<br>USART3<br>_DE|UART4_<br>RTS/UAR<br>T4_DE|SDMMC2_<br>D0|-|-|FMC_D10/<br>FMC_<br>AD10|-|LCD_C<br>LK|EVENT<br>OUT|
|||PB15|RTC_<br>REFIN|TIM1_CH<br>3N|TIM12_CH<br>2|TIM8_CH<br>3N|USART1<br>_RX|SPI2_<br>MOSI/I2S<br>2_SDO|DFSDM1_<br>CKIN2|-|UART4_<br>CTS|SDMMC2_<br>D1|-|-|FMC_D11/<br>FMC_AD1<br>1|-|LCD_G<br>7|EVENT<br>OUT|



|76/257<br>DS13313 Rev 4|||**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port C|PC0|-|FMC_D12<br>/FMC_AD<br>12|-|DFSDM1<br>_CKIN0|-|-|DFSDM1_<br>DATIN4|-|SAI4_FS_<br>B|FMC_A25|OTG_HS_<br>ULPI_STP|LCD_G2|FMC_SDN<br>WE|-|LCD_R<br>5|EVENT<br>OUT|
|||PC1|TRACE<br>D0|SAI4_D1|SAI1_D1|DFSDM1<br>_DATIN0|DFSDM1<br>_CKIN4|SPI2_<br>MOSI/I2S<br>2_SDO|SAI1_SD_<br>A|-|SAI4_SD_<br>A|SDMMC2_<br>CK|OCTO<br>SPIM_P1_<br>IO4|ETH_MDC|MDIOS_<br>MDC|-|LCD_G<br>5|EVENT<br>OUT|
|||PC2|PWR_<br>DEEP<br>SLEEP|-|-|DFSDM1<br>_CKIN1|OCTO<br>SPIM_P1<br>_IO5|SPI2_<br>MISO/I2S<br>2_SDI|DFSDM1_<br>CKOUT|-|-|OCTOSPI<br>M_P1_IO2|OTG_HS_<br>ULPI_DIR|ETH_MII_<br>TXD2|FMC_SDN<br>E0|-|-|EVENT<br>OUT|
|||PC3|PWR_<br>SLEEP|-|-|DFSDM1<br>_DATIN1|OCTO<br>SPIM_P1<br>_IO6|SPI2_<br>MOSI/I2S<br>2_SDO|-|-|-|OCTOSPI<br>M_P1_IO0|OTG_HS_<br>ULPI_NXT|ETH_MII_<br>TX_CLK|FMC_SDC<br>KE0|-|-|EVENT<br>OUT|
|||PC4|PWR_<br>DEEP<br>SLEEP|FMC_A22|-|DFSDM1<br>_CKIN2|-|I2S1_<br>MCK|-|-|-|SPDIFRX1<br>_IN3|SDMMC2_<br>CKIN|ETH_MII_<br>RXD0/ETH<br>_RMII_RXD<br>0|FMC_SDN<br>E0|-|LCD_R<br>7|EVENT<br>OUT|
|||PC5|PWR_<br>SLEEP|SAI4_D3|SAI1_D3|DFSDM1<br>_DATIN2|PSSI_D1<br>5|-|-|-|-|SPDIFRX1<br>_IN4|OCTOSPI<br>M_P1_DQ<br>S|ETH_MII_R<br>XD1/ETH_<br>RMII_RXD1|FMC_SDC<br>KE0|COMP1_<br>OUT|LCD_D<br>E|EVENT<br>OUT|
|||PC6|-|-|TIM3_CH1|TIM8_CH<br>1|DFSDM1<br>_CKIN3|I2S2_<br>MCK|-|USART6<br>_TX|SDMMC1_<br>D0DIR|FMC_<br>NWAIT|SDMMC2_<br>D6|-|SDMMC1_<br>D6|DCMI_<br>D0/PSSI<br>_D0|LCD_H<br>SYNC|EVENT<br>OUT|
|||PC7|DB<br>TRGIO|-|TIM3_CH2|TIM8_CH<br>2|DFSDM1<br>_DATIN3|-|I2S3_<br>MCK|USART6<br>_RX|SDMMC1_<br>D123DIR|FMC_NE1|SDMMC2_<br>D7|SWPMI_TX|SDMMC1_<br>D7|DCMI_<br>D1/PSSI<br>_D1|LCD_G<br>6|EVENT<br>OUT|
|||PC8|TRACE<br>D1|-|TIM3_CH3|TIM8_CH<br>3|-|-|-|USART6<br>_CK|UART5_<br>RTS/<br>UART5_<br>DE|FMC_NE2<br>/FMC_<br>NCE|FMC_INT|SWPMI_RX|SDMMC1_<br>D0|DCMI_<br>D2/PSSI<br>_D2|-|EVENT<br>OUT|



**Table 8. STM32H723 pin alternate functions (continued)** 

||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
|Port C|PC9|MCO2|-|TIM3_CH4|TIM8_CH<br>4|I2C3_<br>SDA|I2S_<br>CKIN|I2C5_SDA|-|UART5_C<br>TS|OCTO<br>SPIM_P1_<br>IO0|LCD_G3|SWPMI_<br>SUSPEND|SDMMC1_<br>D1|DCMI_D<br>3/PSSI_<br>D3|LCD_B<br>2|EVENT<br>OUT|
||PC10|-|-|-|DFSDM1<br>_CKIN5|I2C5_<br>SDA|-|SPI3_SCK<br>/I2S3_CK|USART3<br>_TX|UART4_<br>TX|OCTO<br>SPIM_P1_<br>IO1|LCD_B1|SWPMI_RX|SDMMC1_<br>D2|DCMI_D<br>8/PSSI_<br>D8|LCD_R<br>2|EVENT<br>OUT|
||PC11|-|-|-|DFSDM1<br>_DATIN5|I2C5_<br>SCL|-|SPI3_<br>MISO/<br>I2S3_SDI|USART3<br>_RX|UART4_<br>RX|OCTO<br>SPIM_P1_<br>NCS|-|-|SDMMC1_<br>D3|DCMI_<br>D4/PSSI<br>_D4|LCD_B<br>4|EVENT<br>OUT|
||PC12|TRACE<br>D3|FMC_D6/<br>FMC_AD6|TIM15_CH<br>1|-|I2C5_<br>SMBA|SPI6_<br>SCK/<br>I2S6_CK|SPI3_<br>MOSI/<br>I2S3_SDO|USART3<br>_CK|UART5_<br>TX|-|-|-|SDMMC1_<br>CK|DCMI_<br>D9/PSSI<br>_D9|LCD_R<br>6|EVENT<br>OUT|
||PC13|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|EVENT<br>OUT|
||PC14|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|EVENT<br>OUT|
||PC15|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|EVENT<br>OUT|



|78/257<br>DS13313 Rev 4|||**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port D|PD0|-|-|-|DFSDM1<br>_CKIN6|-|-|-|-|UART4_<br>RX|FDCAN1_<br>RX|-|UART9_<br>CTS|FMC_D2/<br>FMC_AD2|-|LCD_B<br>1|EVENT<br>OUT|
|||PD1|-|-|-|DFSDM1<br>_DATIN6|-|-|-|-|UART4_<br>TX|FDCAN1_<br>TX|-|-|FMC_D3/<br>FMC_AD3|-|-|EVENT<br>OUT|
|||PD2|TRACE<br>D2|FMC_D7/<br>FMC_AD7|TIM3_<br>ETR|-|TIM15_<br>BKIN|-|-|-|UART5_<br>RX|LCD_B7|-|-|SDMMC1_<br>CMD|DCMI_<br>D11/PSSI<br>_D11|LCD_B<br>2|EVENT<br>OUT|
|||PD3|-|-|-|DFSDM1<br>_CKOUT|-|SPI2_<br>SCK/<br>I2S2_CK|-|USART2<br>_CTS/<br>USART2<br>_NSS|-|-|-|-|FMC_CLK|DCMI_<br>D5/PSSI<br>_D5|LCD_G<br>7|EVENT<br>OUT|
|||PD4|-|-|-|-|-|-|-|USART2<br>_RTS/<br>USART2<br>_DE|-|-|OCTOSPI<br>M_P1_IO4|-|FMC_NOE|-|-|EVENT<br>OUT|
|||PD5|-|-|-|-|-|-|-|USART2<br>_TX|-|-|OCTOSPI<br>M_P1_IO5|-|FMC_NWE|-|-|EVENT<br>OUT|
|||PD6|-|SAI4_D1|SAI1_D1|DFSDM1<br>_CKIN4|DFSDM1<br>_DATIN1|SPI3_<br>MOSI/I2S<br>3_SDO|SAI1_SD_<br>A|USART2<br>_RX|SAI4_SD_<br>A|-|OCTO<br>SPIM_P1_<br>IO6|SDMMC2_<br>CK|FMC_<br>NWAIT|DCMI_D<br>10/PSSI_<br>D10|LCD_B<br>2|EVENT<br>OUT|
|||PD7|-|-|-|DFSDM1<br>_DATIN4|-|SPI1_<br>MOSI/I2S<br>1_SDO|DFSDM1_<br>CKIN1|USART2<br>_CK|-|SPDIFRX1<br>_IN1|OCTO<br>SPIM_P1_<br>IO7|SDMMC2_<br>CMD|FMC_NE1|-|-|EVENT<br>OUT|
|||PD8|-|-|-|DFSDM1<br>_CKIN3|-|-|-|USART3<br>_TX|-|SPDIFRX1<br>_IN2|-|-|FMC_D13/<br>FMC_<br>AD13|-|-|EVENT<br>OUT|



**Table 8. STM32H723 pin alternate functions (continued)** 

|DS13313 Rev 4||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port D|PD9|-|-|-|DFSDM1<br>_DATIN3|-|-|-|USART3<br>_RX|-|-|-|-|FMC_D14/<br>FMC_AD1<br>4|-|-|EVENT<br>OUT|
|||PD10|-|-|-|DFSDM1<br>_CKOUT|-|-|-|USART3<br>_CK|-|-|-|-|FMC_D15/<br>FMC_AD1<br>5|-|LCD_B<br>3|EVENT<br>OUT|
|||PD11|-|-|-|LPTIM2_I<br>N2|I2C4_SM<br>BA|-|-|USART3<br>_CTS/<br>USART3<br>_NSS|-|OCTOSPI<br>M_P1_IO0|SAI4_SD_<br>A|-|FMC_A16/<br>FMC_CLE|-|-|EVENT<br>OUT|
|||PD12|-|LPTIM1_<br>IN1|TIM4_CH1|LPTIM2_<br>IN1|I2C4_<br>SCL|FDCAN3<br>_RX|-|USART3<br>_RTS/<br>USART3<br>_DE|-|OCTO<br>SPIM_P1_<br>IO1|SAI4_FS_<br>A|-|FMC_A17/<br>FMC_ALE|DCMI_<br>D12/PSS<br>I_D12|-|EVENT<br>OUT|
|||PD13|-|LPTIM1_<br>OUT|TIM4_CH2|-|I2C4_<br>SDA|FDCAN3<br>_TX|-|-|-|OCTO<br>SPIM_P1_<br>IO3|SAI4_<br>SCK_A|UART9_<br>RTS/<br>UART9_DE|FMC_A18|DCMI_<br>D13/<br>PSSI_<br>D13|-|EVENT<br>OUT|
|||PD14|-|-|TIM4_CH3|-|-|-|-|-|UART8_<br>CTS|-|-|UART9_RX|FMC_D0/<br>FMC_AD0|-|-|EVENT<br>OUT|
|||PD15|-|-|TIM4_CH4|-|-|-|-|-|UART8_<br>RTS/<br>UART8_<br>DE|-|-|UART9_TX|FMC_D1/<br>FMC_AD1|-|-|EVENT<br>OUT|



|80/257<br>DS13313 Rev 4|||**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port E|PE0|-|LPTIM1_<br>ETR|TIM4_<br>ETR|-|LPTIM2_<br>ETR|-|-|-|UART8_<br>RX|-|SAI4_<br>MCLK_A|-|FMC_NBL<br>0|DCMI_<br>D2/PSSI<br>_D2|LCD_R<br>0|EVENT<br>OUT|
|||PE1|-|LPTIM1_<br>IN2|-|-|-|-|-|-|UART8_<br>TX|-|-|-|FMC_NBL<br>1|DCMI_<br>D3/<br>PSSI_D3|LCD_R<br>6|EVENT<br>OUT|
|||PE2|TRACE<br>CLK|-|SAI1_<br>CK1|-|USART1<br>0_RX|SPI4_<br>SCK|SAI1_<br>MCLK_A|-|SAI4_<br>MCLK_A|OCTOSPI<br>M_P1_IO2|SAI4_CK1|ETH_MII_<br>TXD3|FMC_A23|-|-|EVENT<br>OUT|
|||PE3|TRACE<br>D0|-|-|-|TIM15_<br>BKIN|-|SAI1_SD_<br>B|-|SAI4_SD_<br>B|-|-|USART10_<br>TX|FMC_A19|-|-|EVENT<br>OUT|
|||PE4|TRACE<br>D1|-|SAI1_D2|DFSDM1<br>_DATIN3|TIM15_<br>CH1N|SPI4_NS<br>S|SAI1_FS_<br>A|-|SAI4_FS_<br>A|-|SAI4_D2|-|FMC_A20|DCMI_<br>D4/PSSI<br>_D4|LCD_B<br>0|EVENT<br>OUT|
|||PE5|TRACE<br>D2|-|SAI1_CK2|DFSDM1<br>_CKIN3|TIM15_<br>CH1|SPI4_<br>MISO|SAI1_SCK<br>_A|-|SAI4_SCK<br>_A|-|SAI4_CK2|-|FMC_A21|DCMI_<br>D6/PSSI<br>_D6|LCD_G<br>0|EVENT<br>OUT|
|||PE6|TRACE<br>D3|TIM1_<br>BKIN2|SAI1_D1|-|TIM15_<br>CH2|SPI4_<br>MOSI|SAI1_SD_<br>A|-|SAI4_SD_<br>A|SAI4_D1|SAI4_<br>MCLK_B|TIM1_BKIN<br>2_COMP12|FMC_A22|DCMI_<br>D7/PSSI<br>_D7|LCD_G<br>1|EVENT<br>OUT|
|||PE7|-|TIM1_ET<br>R|-|DFSDM1<br>_DATIN2|-|-|-|UART7_<br>RX|-|-|OCTO<br>SPIM_P1_<br>IO4|-|FMC_D4/<br>FMC_AD4|-|-|EVENT<br>OUT|
|||PE8|-|TIM1_CH<br>1N|-|DFSDM1<br>_CKIN2|-|-|-|UART7_<br>TX|-|-|OCTO<br>SPIM_P1_<br>IO5|-|FMC_D5/<br>FMC_AD5|COMP2_<br>OUT|-|EVENT<br>OUT|
|||PE9|-|TIM1_CH<br>1|-|DFSDM1<br>_CKOUT|-|-|-|UART7_<br>RTS/<br>UART7_<br>DE|-|-|OCTO<br>SPIM_P1_<br>IO6|-|FMC_D6/<br>FMC_AD6|-|-|EVENT<br>OUT|



**Table 8. STM32H723 pin alternate functions (continued)** 

||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
|Port E|PE10|-|TIM1_CH<br>2N|-|DFSDM1<br>_DATIN4|-|-|-|UART7_<br>CTS|-|-|OCTO<br>SPIM_P1_<br>IO7|-|FMC_D7/<br>FMC_AD7|-|-|EVENT<br>OUT|
||PE11|-|TIM1_CH<br>2|-|DFSDM1<br>_CKIN4|-|SPI4_<br>NSS|-|-|-|-|SAI4_SD_<br>B|OCTO<br>SPIM_P1_<br>NCS|FMC_D8/<br>FMC_AD8|-|LCD_G<br>3|EVENT<br>OUT|
||PE12|-|TIM1_CH<br>3N|-|DFSDM1<br>_DATIN5|-|SPI4_<br>SCK|-|-|-|-|SAI4_SCK<br>_B|-|FMC_D9/<br>FMC_AD9|COMP1_<br>OUT|LCD_B<br>4|EVENT<br>OUT|
||PE13|-|TIM1_CH<br>3|-|DFSDM1<br>_CKIN5|-|SPI4_<br>MISO|-|-|-|-|SAI4_FS_<br>B|-|FMC_D10/<br>FMC_<br>AD10|COMP2_<br>OUT|LCD_<br>DE|EVENT<br>OUT|
||PE14|-|TIM1_CH<br>4|-|-|-|SPI4_<br>MOSI|-|-|-|-|SAI4_<br>MCLK_B|-|FMC_D11/<br>FMC_<br>AD11|-|LCD_<br>CLK|EVENT<br>OUT|
||PE15|-|TIM1_<br>BKIN|-|-|-|-|-|-|-|-|-|USART10_<br>CK|FMC_D12/<br>FMC_<br>AD12|TIM1_<br>BKIN_<br>COMP12|LCD_<br>R7|EVENT<br>OUT|



|82/257<br>DS13313 Rev 4|||**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port F|PF0|-|-|-|-|I2C2_<br>SDA|-|I2C5_SDA|-|-|OCTO<br>SPIM_P2_<br>IO0|-|-|FMC_A0|TIM23_<br>CH1|-|EVENT<br>OUT|
|||PF1|-|-|-|-|I2C2_<br>SCL|-|I2C5_SCL|-|-|OCTO<br>SPIM_P2_<br>IO1|-|-|FMC_A1|TIM23_<br>CH2|-|EVENT<br>OUT|
|||PF2|-|-|-|-|I2C2_<br>SMBA|-|I2C5_<br>SMBA|-|-|OCTO<br>SPIM_P2_<br>IO2|-|-|FMC_A2|TIM23_<br>CH3|-|EVENT<br>OUT|
|||PF3|-|-|-|-|-|-|-|-|-|OCTO<br>SPIM_P2_<br>IO3|-|-|FMC_A3|TIM23_<br>CH4|-|EVENT<br>OUT|
|||PF4|-|-|-|-|-|-|-|-|-|OCTO<br>SPIM_P2_<br>CLK|-|-|FMC_A4|-|-|EVENT<br>OUT|
|||PF5|-|-|-|-|-|-|-|-|-|OCTO<br>SPIM_P2_<br>NCLK|-|-|FMC_A5|-|-|EVENT<br>OUT|
|||PF6|-|TIM16_<br>CH1|FDCAN3_<br>RX|-|-|SPI5_<br>NSS|SAI1_SD_<br>B|UART7_<br>RX|SAI4_SD_<br>B|-|OCTO<br>SPIM_P1_<br>IO3|-|-|TIM23_<br>CH1|-|EVENT<br>OUT|
|||PF7|-|TIM17_<br>CH1|FDCAN3_<br>TX|-|-|SPI5_<br>SCK|SAI1_<br>MCLK_B|UART7_<br>TX|SAI4_<br>MCLK_B|-|OCTO<br>SPIM_P1_<br>IO2|-|-|TIM23_<br>CH2|-|EVENT<br>OUT|
|||PF8|-|TIM16_<br>CH1N|-|-|-|SPI5_<br>MISO|SAI1_SCK<br>_B|UART7_<br>RTS/<br>UART7_<br>DE|SAI4_SCK<br>_B|TIM13_CH<br>1|OCTO<br>SPIM_P1_<br>IO0|-|-|TIM23_<br>CH3|-|EVENT<br>OUT|
|||PF9|-|TIM17_<br>CH1N|-|-|-|SPI5_<br>MOSI|SAI1_FS_<br>B|UART7_<br>CTS|SAI4_FS_<br>B|TIM14_CH<br>1|OCTO<br>SPIM_P1_<br>IO1|-|-|TIM23_<br>CH4|-|EVENT<br>OUT|



**Table 8. STM32H723 pin alternate functions (continued)** 

||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
|Port F|PF10|-|TIM16_BK<br>IN|SAI1_D3|-|PSSI_<br>D15|-|-|-|-|OCTO<br>SPIM_P1_<br>CLK|SAI4_D3|-|-|DCMI_<br>D11/PSSI<br>_D11|LCD_D<br>E|EVENT<br>OUT|
||PF11|-|-|-|-|-|SPI5_<br>MOSI|-|-|-|OCTO<br>SPIM_P1_<br>NCLK|SAI4_SD_<br>B|-|FMC_<br>NRAS|DCMI_<br>D12/PSS<br>I_D12|TIM24_<br>CH1|EVENT<br>OUT|
||PF12|-|-|-|-|-|-|-|-|-|OCTO<br>SPIM_P2_<br>DQS|-|-|FMC_A6|-|TIM24_<br>CH2|EVENT<br>OUT|
||PF13|-|-|-|DFSDM1<br>_DATIN6|I2C4_<br>SMBA|-|-|-|-|-|-|-|FMC_A7|-|TIM24_<br>CH3|EVENT<br>OUT|
||PF14|-|-|-|DFSDM1<br>_CKIN6|I2C4_<br>SCL|-|-|-|-|-|-|-|FMC_A8|-|TIM24_<br>CH4|EVENT<br>OUT|
||PF15|-|-|-|-|I2C4_<br>SDA|-|-|-|-|-|-|-|FMC_A9|-|-|EVENT<br>OUT|



|84/257<br>DS13313 Rev 4|||**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|**Table 8. STM32H723pin alternate functions(continued)**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port G|PG0|-|-|-|-|-|-|-|-|-|OCTO<br>SPIM_P2_<br>IO4|-|UART9_RX|FMC_A10|-|-|EVENT<br>OUT|
|||PG1|-|-|-|-|-|-|-|-|-|OCTO<br>SPIM_P2_<br>IO5|-|UART9_TX|FMC_A11|-|-|EVENT<br>OUT|
|||PG2|-|-|-|TIM8_<br>BKIN|-|-|-|-|-|-|-|TIM8_BKIN<br>_COMP12|FMC_A12|-|TIM24_<br>ETR|EVENT<br>OUT|
|||PG3|-|-|-|TIM8_<br>BKIN2|-|-|-|-|-|-|-|TIM8_<br>BKIN2_<br>COMP12|FMC_A13|TIM23_<br>ETR|-|EVENT<br>OUT|
|||PG4|-|TIM1_BKI<br>N2|-|-|-|-|-|-|-|-|-|TIM1_<br>BKIN2_<br>COMP12|FMC_A14/<br>FMC_BA0|-|-|EVENT<br>OUT|
|||PG5|-|TIM1_<br>ETR|-|-|-|-|-|-|-|-|-|-|FMC_A15/<br>FMC_BA1|-|-|EVENT<br>OUT|
|||PG6|-|TIM17_<br>BKIN|-|-|-|-|-|-|-|-|OCTO<br>SPIM_P1_<br>NCS|-|FMC_NE3|DCMI_D<br>12/PSSI_<br>D12|LCD_R<br>7|EVENT<br>OUT|
|||PG7|-|-|-|-|-|-|SAI1_<br>MCLK_A|USART6<br>_CK|-|OCTO<br>SPIM_P2_<br>DQS|-|-|FMC_INT|DCMI_D<br>13/PSSI_<br>D13|LCD_<br>CLK|EVENT<br>OUT|
|||PG8|-|-|-|TIM8_<br>ETR|-|SPI6_<br>NSS/I2S<br>6_WS|-|USART6<br>_RTS/<br>USART6<br>_DE|SPDIFRX1<br>_IN3|-|-|ETH_PPS_<br>OUT|FMC_<br>SDCLK|-|LCD_G<br>7|EVENT<br>OUT|
|||PG9|-|-|FDCAN3_<br>TX|-|-|SPI1_<br>MISO/I2S<br>1_SDI|-|USART6<br>_RX|SPDIFRX1<br>_IN4|OCTO<br>SPIM_P1_<br>IO6|SAI4_FS_<br>B|SDMMC2_<br>D0|FMC_NE2/<br>FMC_NCE|DCMI_<br>VSYNC/<br>PSSI_<br>RDY|-|EVENT<br>OUT|



**Table 8. STM32H723 pin alternate functions (continued)** 

|DS13313 Rev 4||**Port**|**AF0**|**AF1**|**AF2**|**AF3**|**AF4**|**AF5**|**AF6**|**AF7**|**AF8**|**AF9**|**AF10**|**AF11**|**AF12**|**AF13**|**AF14**|**AF15**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||||**SYS**|**FMC/**<br>**LPTIM1/**<br>**SAI4/TIM1**<br>**6/17/TIM1**<br>**x/TIM2x**|**FDCAN3/**<br>**PDM_**<br>**SAI1/**<br>**TIM3/4/5/1**<br>**2/15**|**DFSDM1**<br>**/LCD/**<br>**LPTIM2/**<br>**3/4/5/**<br>**LPUART**<br>**1/OCTO**<br>**SPIM_P1**<br>**/2/TIM8**|**CEC/**<br>**DCMI/**<br>**PSSI/**<br>**DFSDM1**<br>**/I2C1/2/3/**<br>**4/5/**<br>**LPTIM2/**<br>**OCTO**<br>**SPIM_P1**<br>**/TIM15/**<br>**USART1/**<br>**10**|**CEC/**<br>**FDCAN3/**<br>**SPI1/I2S**<br>**1/SPI2/**<br>**I2S2/SPI**<br>**3/I2S3/**<br>**SPI4/5/6**|**DFSDM1/I**<br>**2C4/5/**<br>**OCTO**<br>**SPIM_P1/**<br>**SAI1/**<br>**SPI3/**<br>**I2S3/**<br>**UART4**|**SDMMC1**<br>**/SPI2/I2S**<br>**2/SPI3/**<br>**I2S3/**<br>**SPI6/**<br>**UART7/**<br>**USART1/**<br>**2/3/6**|**LPUART1/**<br>**SAI4/**<br>**SDMMC1/**<br>**SPDIFRX1**<br>**/SPI6/**<br>**UART4/5/**<br>**8**|**FDCAN1/2**<br>**/FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**2/SAI4/**<br>**SDMMC2/**<br>**SPDIFRX1**<br>**/TIM13/14**|**CRS/**<br>**FMC/**<br>**LCD/**<br>**OCTO**<br>**SPIM_P1/**<br>**OTG1_FS/**<br>**OTG1_HS/**<br>**SAI4/**<br>**SDMMC2/**<br>**TIM8**|**DFSDM1/**<br>**ETH/I2C4/**<br>**LCD/MDIO**<br>**S/OCTOSP**<br>**IM_P1/**<br>**SDMMC2/**<br>**SWPMI1/**<br>**TIM1x/TIM**<br>**8/UART7/9/**<br>**USART10**|**FMC/LCD/**<br>**MDIOS/**<br>**OCTOSPI**<br>**M_P1/**<br>**SDMMC1/**<br>**TIM1x/**<br>**TIM8**|**COMP/**<br>**DCMI/**<br>**PSSI/**<br>**LCD/**<br>**TIM1x/**<br>**TIM23**|**LCD/**<br>**TIM24/**<br>**UART5**|**SYS**|
||Port G|PG10|-|-|FDCAN3_<br>RX|OCTO<br>SPIM_P2<br>_IO6|-|SPI1_<br>NSS/I2S<br>1_WS|-|-|-|LCD_G3|SAI4_SD_<br>B|SDMMC2_<br>D1|FMC_NE3|DCMI_<br>D2/PSSI<br>_D2|LCD_B<br>2|EVENT<br>OUT|
|||PG11|-|LPTIM1_<br>IN2|-|-|USART1<br>0_RX|SPI1_<br>SCK/I2S<br>1_CK|-|-|SPDIFRX1<br>_IN1|OCTO<br>SPIM_P2_<br>IO7|SDMMC2_<br>D2|ETH_MII_<br>TX_EN/<br>ETH_RMII_<br>TX_EN|-|DCMI_<br>D3/PSSI<br>_D3|LCD_B<br>3|EVENT<br>OUT|
|||PG12|-|LPTIM1_<br>IN1|-|OCTO<br>SPIM_P2<br>_NCS|USART1<br>0_TX|SPI6_<br>MISO/I2S<br>6_SDI|-|USART6<br>_RTS/<br>USART6<br>_DE|SPDIFRX1<br>_IN2|LCD_B4|SDMMC2_<br>D3|ETH_MII_<br>TXD1/ETH<br>_RMII_TXD<br>1|FMC_NE4|TIM23_<br>CH1|LCD_B<br>1|EVENT<br>OUT|
|||PG13|TRACE<br>D0|LPTIM1_<br>OUT|-|-|USART1<br>0_CTS/<br>USART1<br>0_NSS|SPI6_<br>SCK/I2S<br>6_CK|-|USART6<br>_CTS/<br>USART6<br>_NSS|-|-|SDMMC2_<br>D6|ETH_MII_<br>TXD0/ETH<br>_RMII_TXD<br>0|FMC_A24|TIM23_<br>CH2|LCD_R<br>0|EVENT<br>OUT|
|||PG14|TRACE<br>D1|LPTIM1_<br>ETR|-|-|USART1<br>0_RTS/<br>USART1<br>0_DE|SPI6_<br>MOSI/I2S<br>6_SDO|-|USART6<br>_TX|-|OCTO<br>SPIM_P1_<br>IO7|SDMMC2_<br>D7|ETH_MII_<br>TXD1/ETH<br>_RMII_TXD<br>1|FMC_A25|TIM23_<br>CH3|LCD_B<br>0|EVENT<br>OUT|
|||PG15|-|-|-|-|-|-|-|USART6<br>_CTS/<br>USART6<br>_NSS|-|OCTO<br>SPIM_P2_<br>DQS|-|USART10_<br>CK|FMC_NCA<br>S|DCMI_D<br>13/PSSI_<br>D13|-|EVENT<br>OUT|
||Port H|PH0|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|EVENT<br>OUT|
|||PH1|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|EVENT<br>OUT|



**STM32H723xE/G** 

**Electrical characteristics** 

## **6 Electrical characteristics** 

## **6.1 Parameter conditions** 

Unless otherwise specified, all voltages are referenced to VSS. 

## **6.1.1 Minimum and maximum values** 

Unless otherwise specified the minimum and maximum values are guaranteed in the worst conditions of junction temperature, supply voltage and frequencies by tests in production on 100% of the devices with a junction temperature at TJ = 25 °C and TJ = TJmax (given by the selected temperature range). 

Data based on characterization results, design simulation and/or technology characteristics are indicated in the table footnotes. Based on characterization, the minimum and maximum values refer to sample tests and represent the mean value plus or minus three times the standard deviation (mean±3σ). 

## **6.1.2 Typical values** 

Unless otherwise specified, typical data are based on TJ = 25 °C, VDD = 3.3 V (for the 1.7 V ≤ VDD ≤ 3.6 V voltage range). They are given only as design guidelines and are not tested. 

Typical ADC accuracy values are determined by characterization of a batch of samples from a standard diffusion lot over the full temperature range, where 95% of the devices have an error less than or equal to the value indicated (mean±2σ). 

## **6.1.3 Typical curves** 

Unless otherwise specified, all typical curves are given only as design guidelines and are not tested. 

## **6.1.4 Loading capacitor** 

The loading conditions used for pin parameter measurement are shown in _Figure 8_ . 

## **6.1.5 Pin input voltage** 

The input voltage measurement on a pin of the device is described in _Figure 9_ . 

**==> picture [462 x 131] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 8. Pin loading conditions Figure 9. Pin input voltage<br>MCU pin<br>MCU pin<br>C = 50 pF VIN<br>MS19011V2 MS19010V2<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

109/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.1.6 Power supply scheme** 

## **Figure 10. Power supply scheme** 

**==> picture [405 x 530] intentionally omitted <==**

**----- Start of picture text -----**<br>
VCAP<br>LDO  Core domain (VCORE)<br>VDDLDO voltage<br>regulator<br>VSS<br>D3 domain<br>(System<br>logic, D1 domain<br>IO EXTI,  D2 domain (CPU, peripherals,<br>IOs<br>logic Peripherals, (peripherals,  RAM)<br>RAM) RAM) Flash<br>VSS<br>VDD domain<br>LSI, HSI,<br>VDD<br>CSI, HSI48,  Power<br>VBAT HSE, PLLs Backup domain switch<br>charging<br>VSW Backup VBKP<br>VBAT regulator<br>Power switch<br>LSE, RTC,<br>Wakeup logic,  Backup<br>BKUP   IO backup  RAM<br>IOs logic registers, Reset<br>VSS<br>VSS<br>VDD33USB<br>USB<br>FS IOs<br>VDDA<br>Analog domain<br>REF_BUF ADC, DAC<br>VREF+ VREF+ OPAMP,<br>Comparator<br>VREF- VREF-<br>VSSA<br>MSv65399V2<br>Power  switch Power  switch<br>Level shifter<br>**----- End of picture text -----**<br>


1. Refer to application note AN5419 “ _Getting started with STM32H723/733, STM32H725/735 and STM32H730 Value Line hardware development_ “ for the possible power scheme and connected capacitors. 

110/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.1.7 Current consumption measurement** 

## **Figure 11. Current consumption measurement scheme** 

**==> picture [90 x 149] intentionally omitted <==**

**----- Start of picture text -----**<br>
LDO ON<br>IDD_VBAT<br>VBAT<br>IDD<br>VDD<br>VDDLDO<br>VDDA<br>**----- End of picture text -----**<br>


## **6.2 Absolute maximum ratings** 

Stresses above the absolute maximum ratings listed in _Table 9: Voltage characteristics_ , _Table 10: Current characteristics_ , and _Table 11: Thermal characteristics_ may cause permanent damage to the device. These are stress ratings only and the functional operation of the device at these conditions is not implied. Exposure to maximum rating conditions for extended periods may affect device reliability. Device mission profile (application conditions) is compliant with JEDEC JESD47 Qualification Standard, extended mission profiles are available on demand. 

_Note:_ 

_For information on product lifetime estimation, refer to application note AN5337: Guidelines for estimating STM32H7 MCUs lifetime, available from the STMicroelectronics website www.st.com._ 

**Table 9. Voltage characteristics** 

|**Symbols**|**Ratings**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|VDDX- VSS<br>(1)|External main supply voltage (including VDD,<br>VDDLDO, VDDA, VDD33USB, VBAT)|−0.3|4.0|V|
|VIN<br>(2)|Input voltage on FT_xxx pins|VSS−0.3|Min(VDD, VDDA,<br>VDD33USB, VBAT)<br>+4.0(3)(4)|V|
||Input voltage on TT_xx pins|VSS−0.3|4.0|V|
||Input voltage on BOOT0 pin|VSS|9.0|V|
||Input voltage on any other pins|VSS-0.3|4.0|V|
||∆VDDX||Variations between different VDDXpower<br>pins of the same domain|-|50|mV|
||VSSx-VSS||Variations between all the different ground<br>pins|-|50|mV|



DS13313 Rev 4 

111/257 

**STM32H723xE/G** 

**Electrical characteristics** 

1. All main power (VDD, VDDA, VDD33USB, VBAT) and ground (VSS, VSSA) pins must always be connected to the external power supply, in the permitted range. 

2. VIN maximum must always be respected. Refer to _Table 50: I/O current injection susceptibility_ for the maximum allowed injected current values. 

3. This formula has to be applied on power supplies related to the IO structure described by the pin definition table. 

4. To sustain a voltage higher than 4 V the internal pull-up/pull-down resistors must be disabled. 

## **Table 10. Current characteristics** 

||**Table 10. Current characteristics**|||
|---|---|---|---|
|**Symbols**|**Ratings**|**Max**|**Unit**|
|ΣIVDD|Total current into sum of all VDDpower lines (source)(1)|620|mA|
|ΣIVSS|Total current out of sum of all VSSground lines (sink)(1)|620||
|IVDD|Maximum current into each VDDpower pin (source)(1)|100||
|IVSS|Maximum current out of each VSSground pin (sink)(1)|100||
|IIO|Output current sunk or sourced by any I/O and control pin, except<br>Pxy_C|20||
||Output current sunk or sourced by Pxy_C pins|1||
|ΣI(PIN)|Total output current sunk by sum of all I/Os and control pins(2)|140||
||Total output current sourced by sum of all I/Os and control pins(2)|140||
|IINJ(PIN)<br>(3)(4)|Injected current on FT_xxx, TT_xx, RST and B pins except PA4,<br>PA5|−5/+0||
||Injected current on PA4, PA5|−0/0||
|ΣIINJ(PIN)|Total injected current (sum of all I/Os and control pins)(5)|±25||



1. All main power (VDD, VDDA, VDD33USB) and ground (VSS, VSSA) pins must always be connected to the external power supplies, in the permitted range. 

2. This current consumption must be correctly distributed over all I/Os and control pins. The total output current must not be sunk/sourced between two consecutive power supply pins referring to high pin count QFP packages. 

3. Positive injection is not possible on these I/Os and does not occur for input voltages lower than the specified maximum value. 

4. A positive injection is induced by VIN>VDD while a negative injection is induced by VIN<VSS. IINJ(PIN) must never be exceeded. Refer also to _Table 9: Voltage characteristics_ for the maximum allowed input voltage values. 

5. When several inputs are submitted to a current injection, the maximum ∑IINJ(PIN) is the absolute sum of the positive and negative injected currents (instantaneous values). 

**Table 11. Thermal characteristics** 

||**Table 11. Thermal characteristics**|**Table 11. Thermal characteristics**|||
|---|---|---|---|---|
|**Symbol**|**Ratings**||**Value**|**Unit**|
|TSTG|Storage temperature range||−65 to +150|°C|
|TJ|Maximum junction<br>temperature|Industrial temperature range 6|125||



112/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3 Operating conditions** 

## **6.3.1 General operating conditions** 

**Table 12. General operating conditions** 

|**Symbol**|**Parameter**|**Operating**<br>**conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VDD|Standard operating voltage|-|1.62(1)|-|3.6|V|
|VDDLDO|Supply voltage for the internal<br>regulator|VDDLDO≤ VDD|1.62(1)|-|3.6||
|VDD33USB|Standard operating voltage,<br>USB domain|USB used|3.0|-|3.6||
|||USB not used|0|-|3.6||
|VDDA|Analog operating voltage|ADC or COMP used|1.62|-|3.6||
|||DAC used|1.8|-|||
|||OPAMP used|2.0|-|||
|||VREFBUF used|1.8|-|||
|||ADC, DAC, OPAMP,<br>COMP, VREFBUF not<br>used|0|-|||
|VBAT|Supply voltage for Backup<br>domain|-|1.2(2)|-|3.6||
|VIN|I/O Input voltage|TT_xx I/O except<br>Pxy_C|−0.3|-|VDD+0.3||
|||Pxy_C I/O|−0.3|-|Min(VDDA,<br>VDD) + 0.3||
|||BOOT0|0|-|9||
|||All I/Os except<br>BOOT0, TT_xx and<br>Pxy_C|−0.3|-|Min(VDD, VDDA,<br>VDD33USB) + 3.<br>6 < 5.5(3)||
|VCORE|Internal regulator ON (LDO)(4)|VOS3|0.95|1.0|1.05|V|
|||VOS2|1.05|1.10|1.15||
|||VOS1|1.15|1.21|1.26||
|||VOS0|1.30|1.36|1.40||
||Regulator OFF: external VCORE<br>voltage must be supplied from<br>external regulator on VCAP pins|VOS3|0.98|1.03|1.08||
|||VOS2|1.08|1.13|1.18||
|||VOS1|1.18|1.23|1.28||
|||VOS0|1.33|1.38|1.40||



DS13313 Rev 4 

113/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 12. General operating conditions (continued)** 

|**Symbol**|**Parameter**|**Operating**<br>**conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fCPU|Arm®Cortex®-M7 clock<br>frequency|VOS3|-|-|170|MHz|
|||VOS2|-|-|300||
|||VOS1|-|-|400||
|||VOS0|-|-|520||
|||VOS0 and<br>CPU_FREQ_BOOST|-|-|550||
|fACLK|AXI clock frequency|VOS3|-|-|85||
|||VOS2|-|-|150||
|||VOS1|-|-|200||
|||VOS0|-|-|275||
|fHCLK|AHB clock frequency|VOS3|-|-|85||
|||VOS2|-|-|150||
|||VOS1|-|-|200||
|||VOS0|-|-|275||
|fPCLK|APB clock frequency|VOS3|-|-|42.5(5)||
|||VOS2|-|-|75||
|||VOS1|-|-|100||
|||VOS0|-|-|137.5||
|TA<br>(6)|Ambient temperature for<br>temperature range 3|Maximum power<br>dissipation|−40||125|°C|
||Ambient temperature for<br>temperature range 6|Maximum power<br>dissipation|−40||85||
|||Low-power<br>dissipation(7)|−40||105||



1. When RESET is released, the functionality is guaranteed down to VPDRmax or down to the specified VDDmin when the PDR is OFF. The PDR can only be switched OFF though the PDR_ON pin that not available in all packages. 

2. VBAT minimum value can be reduced to 0 V if VDD is present. 

3. This formula has to be applied on power supplies related to the I/O structure described by the pin definition table. 

4. At startup, the external VCORE voltage must remain higher or equal to 1.10 V before disabling the internal regulator (LDO). 

5. This value corresponds to the maximum APB clock frequency when at least one peripheral is enabled. 

6. The device junction temperature must be kept below maximum TJ indicated in _Table 13: Supply voltage and maximum temperature configuration_ and the maximum temperature. 

7. In low-power dissipation state, TA can be extended to this range as long as TJ does not exceed TJmax (see _Section 7.6: Thermal characteristics_ ). 

114/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Table 13. Supply voltage and maximum temperature configuration** 

|**Power scale**|**VCORE source**|**Max. TJ (°C)**|**Min. VDD(V)**|**Min. VDDLDO(V)**|
|---|---|---|---|---|
|VOS0|LDO|105|1.7|1.7|
||External (Bypass)||1.62|-|
|VOS1|LDO|125|1.62|1.62|
||External (Bypass)||-|-|
|VOS2 or VOS3|LDO|125|1.62|1.62|
||External (Bypass)||-|-|
|SVOS4/SVOS5|LDO|125|2|2|
|||105|1.62|1.62|
||External (Bypass)|125|1.62|-|



## **6.3.2** 

## **VCAP external capacitor** 

Stabilization for the main regulator is achieved by connecting an external capacitor CEXT to the VCAP pin. CEXT is specified in _Table 14_ . Two external capacitors can be connected to VCAP pins. 

## **Figure 12. External capacitor CEXT** 

**==> picture [356 x 71] intentionally omitted <==**

**----- Start of picture text -----**<br>
C<br>ESR<br>R Leak<br>MS19044V2<br>**----- End of picture text -----**<br>


1. Legend: ESR is the equivalent series resistance. 

**Table 14. VCAP operating conditions[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|
|---|---|---|
|CEXT|Capacitance of external capacitor|2.2 µF(2)(3)|
|ESR|ESR of external capacitor|< 100 mΩ|



1. When bypassing the voltage regulator, the two 2.2 µF VCAP capacitors are not required and should be replaced by two 100 nF decoupling capacitors. 

2. This value corresponds to CEXT typical value. A variation of +/-20% is tolerated. 

3. I f a third VCAP pin is available on the package, it must be connected to the other VCAP pins but no additional capacitor is required. 

DS13313 Rev 4 

115/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.3 Operating conditions at power-up / power-down** 

Subject to general operating conditions for TA. 

**Table 15. Operating conditions at power-up/power-down** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tVDD|VDDrise time rate|0|∞|µs/V|
||VDDfall time rate|10|∞||
|tVDDA|VDDArise time rate|0|∞||
||VDDAfall time rate|10|∞||
|tVDDUSB|VDDUSBrise time rate|0|∞||
||VDDUSBfall time rate|10|∞||
|tVCORE<br>(1)|VCORErise time rate(2)|0|285||
||VCOREfall time rate|10|∞||



1. tVCORE should be achieved when VCORE is provided by an external supply voltage (bypass with VDDLDO = VCORE). 

2. VCORE rising slope must respect the above constraints. There are no constraints on the delay between VDD rising and VCORE rising. 

116/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.4 Embedded reset and power control block characteristics** 

The parameters given in _Table 16_ are derived from tests performed under ambient temperature and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ . 

**Table 16. Reset and power control block characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|tRSTTEMPO<br>(1)|Reset temporization<br>after BOR0 released|-|-|377|550|µs|
|VBOR0/POR/PDR|Power-on/power-down reset<br>threshold|<br>Rising edge(1)|1.62|1.67|1.71|V|
|||Falling edge|1.58|1.62|1.68||
|VBOR1|Brown-out reset threshold 1|Rising edge|2.04|2.10|2.15||
|||Falling edge|1.95|2.00|2.06||
|VBOR2|Brown-out reset threshold 2|Rising edge|2.34|2.41|2.47||
|||Falling edge|2.25|2.31|2.37||
|VBOR3|Brown-out reset threshold 3|Rising edge|2.63|2.70|2.78||
|||Falling edge|2.54|2.61|2.68||
|VPVD0|Programmable Voltage<br>Detector threshold 0|Rising edge|1.90|1.96|2.01||
|||Falling edge|1.81|1.86|1.91||
|VPVD1|Programmable Voltage<br>Detector threshold 1|Rising edge|2.05|2.10|2.16||
|||Falling edge|1.96|2.01|2.06||
|VPVD2|Programmable Voltage<br>Detector threshold 2|Rising edge|2.19|2.26|2.32||
|||Falling edge|2.10|2.15|2.21||
|VPVD3|Programmable Voltage<br>Detector threshold 3|Rising edge|2.35|2.41|2.47||
|||Falling edge|2.25|2.31|2.37||
|VPVD4|Programmable Voltage<br>Detector threshold 4|Rising edge|2.49|2.56|2.62||
|||Falling edge|2.39|2.45|2.51||
|VPVD5|Programmable Voltage<br>Detector threshold 5|Rising edge|2.64|2.71|2.78||
|||Falling edge|2.55|2.61|2.68||
|VPVD6|Programmable Voltage<br>Detector threshold 6|Rising edge|2.78|2.86|2.94||
|||Falling edge in Run mode|2.69|2.76|2.83||
|Vhyst_POR_PDR|Hysteresis voltage for<br>Power-on/power-down reset<br>(including BOR0)|<br>Hysteresis in Run mode|-|43.00|-|mV|
|Vhyst_BOR_PVD|Hysteresis voltage for BOR<br>(except BOR0)|Hysteresis in Run mode|-|100|-||
|IDD_BOR_PVD<br>(1)|BOR and PVD consumption<br>from VDD|-|-|-|0.630|µA|
|IDD_POR_PVD|POR and PVD consumption<br>from VDD|-|0.8|-|1.200||



DS13313 Rev 4 

117/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 16. Reset and power control block characteristics (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VAVM_0|Analog voltage detector for<br>VDDAthreshold 0|Rising edge|1.66|1.71|1.76|V|
|||Falling edge|1.56|1.61|1.66||
|VAVM_1|Analog voltage detector for<br>VDDAthreshold 1|Rising edge|2.06|2.12|2.19||
|||Falling edge|1.96|2.02|2.08||
|VAVM_2|Analog voltage detector for<br>VDDAthreshold 2|Rising edge|2.42|2.50|2.58||
|||Falling edge|2.35|2.42|2.49||
|VAVM_3|Analog voltage detector for<br>VDDAthreshold 3|Rising edge|2.74|2.83|2.91||
|||Falling edge|2.64|2.72|2.80||
|Vhyst_VDDA|Hysteresis of VDDAvoltage<br>detector|-|-|100|-|mV|
|IDD_PVM|PVM consumption from<br>VDD(1)|-|-|-|0.25|µA|
|IDD_VDDA|Voltage detector<br>consumption on VDDA<br>(1)|Resistor bridge|-|-|2.5|µA|



1. Guaranteed by design. 

## **6.3.5 Embedded reference voltage characteristics** 

The parameters given in _Table 17_ are derived from tests performed under ambient temperature and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ . 

**Table 17. Embedded reference voltage** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VREFINT|Internal reference voltages|-40°C < TJ< TJmax|1.180|1.216|1.255|V|
|tS_vrefint<br>(1)(2)<br>(3)|ADC sampling time when<br>reading the internal reference<br>voltage|-|4.3|-|-|µs|
|tS_vbat<br>(2)|VBAT sampling time when<br>reading the internal VBAT<br>reference voltage|-|9|-|-||
|tstart_vrefint<br>(2)|Start time of reference voltage<br>buffer when ADC is enable|-|-|-|4.4||
|Irefbuf<br>(2)|Reference Buffer<br>consumption for ADC|VDD= 3.3 V|9|13.5|23|µA|
|ΔVREFINT<br>(2)|Internal reference voltage<br>spread over the temperature<br>range|-40°C < TJ< TJmax|-|5|15|mV|
|Tcoeff<br>(2)|Average temperature<br>coefficient|Average temperature<br>coefficient|-|20|70|ppm/°C|
|VDDcoeff<br>(2)|Average Voltage coefficient|3.0 V < VDD< 3.6 V|-|10|1370|ppm/V|



118/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 17. Embedded reference voltage (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VREFINT_DIV1|1/4 reference voltage|-|-|25|-|%<br>VREFINT|
|VREFINT_DIV2|1/2 reference voltage|-|-|50|-||
|VREFINT_DIV3|3/4 reference voltage|-|-|75|-||



1. The shortest sampling time for the application can be determined by multiple iterations. 

2. Guaranteed by design. 

3. Guaranteed by design. and tested in production at 3.3 V. 

**Table 18. Internal reference voltage calibration values** 

|**Symbol**|**Parameter**|**Memory address**|
|---|---|---|
|VREFIN_CAL|Raw data acquired at temperature of 30 °C, VDDA= 3.3 V|1FF1 E860 - 1FF1 E861|



## **6.3.6 Embedded USB regulator characteristics** 

The parameters given in _Table 19_ are derived from tests performed under ambient temperature and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ . 

**Table 19. USB regulator characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VREGOUTV33V|Regulated output voltage|-|3|-|3.6|V|
|IOUT|Output current load sinked by<br>USB block|-|-|-|20|mA|
|TWKUP|Wakeup time|-|-|120|170|us|



## **6.3.7 Supply current characteristics** 

The current consumption is a function of several parameters and factors such as the operating voltage, ambient temperature, I/O pin loading, device software configuration, operating frequencies, I/O pin switching rate, program location in memory and executed binary code. 

The current consumption is measured as described in _Figure 11: Current consumption measurement scheme_ . 

All the Run-mode current consumption measurements given in this section are performed with a CoreMark code. 

DS13313 Rev 4 

119/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Typical and maximum current consumption** 

The MCU is placed under the following conditions: 

- All I/O pins are in analog input mode. 

- All peripherals are disabled except when explicitly mentioned. 

- The flash memory access time is adjusted with the minimum wait states number, depending on the fACLK frequency (refer to the table “Number of wait states according to CPU clock (frcc_c_ck) frequency and VCORE range” available in the reference manual). 

- When the peripherals are enabled, the AHB clock frequency is the CPU frequency divided by 2 and the APB clock frequency is AHB clock frequency divided by 2. 

- For typical values, the power supply is 3 V unless otherwise specified. 

The parameters given in the below tables are derived from tests performed at supply voltage conditions summarized in _Table 12: General operating conditions_ , and at ambient temperature unless otherwise specified. 

120/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 20. Typical and maximum current consumption in Run mode, code with data processing running from ITCM[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**frcc_c_ck**<br>**(MHz)**|**Typ**|**Max(2)**|**Max(2)**|**Max(2)**|**Max(2)**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|---|
|||||||**TJ = **<br>**25 °C**|**TJ = **<br>**85 °C**|**TJ = **<br>**105 °C**|**TJ = **<br>**125 °C**||
|IDD|Supply<br>current in<br>Run mode|All<br>peripherals<br>disabled|VOS0(3)|550|145|170|260|330|-|mA|
|||||520|135|160|260|320|-||
||||VOS0|520|135|160|260|320|-||
|||||480|125|150|250|310|-||
|||||450|115|150|240|300|-||
|||||400|105|130|230|290|-||
||||VOS1|400|90.5|110|170|220|280||
|||||300|69.5|84|150|200|260||
||||VOS2|300|63|74|130|170|220||
|||||280|58|69|120|160|210||
|||||216|45.5|56|110|150|200||
|||||200|42|53|110|140|200||
||||VOS3|170|32.5|40|80|110|160||
|||||168|32|40|79|110|160||
|||||144|28|36|75|110|150||
|||||60|13.5|21|61|90|140||
|||||25|6.9|14|54|83|130||
|||All<br>peripherals<br>enabled|VOS0<br>(3)|550|215|250|360|430|-||
|||||520|205|240|350|420|-||
||||VOS0|520|205|240|350|420|-||
|||||400|160|190|300|370|-||
||||VOS1|400|135|160|230|290|360||
|||||300|105|130|200|250|330||
||||VOS2|300|95|110|170|210|280||
|||||280|88|100|160|210|270||
||||VOS3|170|49|58|110|140|190||



1. Data are in DTCM for best computation performance, the cache has no influence on consumption in this case. 

2. Guaranteed by characterization results, unless otherwise specified. 

3. CPU_FREQ_BOOST is enabled. 

DS13313 Rev 4 

121/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 21. Typical and maximum current consumption in Run mode, code with data processing running from flash memory, cache ON[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**frcc_c_ck**<br>**(MHz)**|**Typ**|**Max(2)**|**Max(2)**|**Max(2)**|**Max(2)**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|---|
|||||||**TJ = **<br>**25 °C**|**TJ = **<br>**85 °C**|**TJ = **<br>**105 °C**|**TJ = **<br>**125 °C**||
|IDD|Supply<br>current in Run<br>mode|All<br>peripherals<br>disabled|VOS0(3)|550|145|170|270|330|-|mA|
|||||520|140|170|260|320|-||
||||VOS0|520|140|170|260|320|-||
|||||400|110|140|230|290|-||
||||VOS1|400|92|110|180|220|290||
|||||300|71|86|150|200|260||
||||VOS2|300|64|75|130|170|220||
|||||280|59|70|120|160|210||
|||||216|46.5|-|-|-|-||
|||||200|42.5|53|110|140|200||
|||||180|36|43|83|120|160||
||||VOS3|170|33.5|41|81|110|160||
|||||168|33|-|-|-|-||
|||||144|29|-|-|-|-||
|||||60|14|-|-|-|-||
|||||25|6.85|-|-|-|-||
|||All<br>peripherals<br>enabled|VOS0<br>(3)|550|220|250|360|430|-||
|||||520|210|240|350|420|-||
||||VOS0|520|210|240|350|420|-||
|||||400|160|190|300|370|-||
||||VOS1|400|140|160|240|290|360||
|||||300|105|130|200|250|330||
||||VOS2|300|96|110|170|210|280||
|||||280|89|110|160|210|270||
||||VOS3|170|50|59|110|140|190||



1. Data are in DTCM for best computation performance, the cache has no influence on consumption in this case. 

2. Guaranteed by characterization results, unless otherwise specified. 

3. CPU_FREQ_BOOST is enabled. 

122/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 22. Typical and maximum current consumption in Run mode, code with data processing running from flash memory, cache OFF[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**frcc_c_ck**<br>**(MHz)**|**Typ**|**Unit**|
|---|---|---|---|---|---|---|
|IDD|Supply current<br>in Run mode|All peripherals<br>disabled|VOS0(2)|550|99|mA|
|||||520|95||
||||VOS0|520|95||
|||||400|76.5||
||||VOS1|400|66.5||
|||||300|51.5||
||||VOS2|300|47.5||
|||||280|43.5||
||||VOS3|170|24.5||
|||All peripherals<br>enabled|VOS0(2)|550|170||
|||||520|165||
||||VOS0|520|165||
|||||400|130||
||||VOS1|400|115||
|||||300|87||
||||VOS2|300|79||
|||||280|73.5||
||||VOS3|170|41||



1. Data are in DTCM for best computation performance, the cache has no influence on consumption in this case. 

2. CPU_FREQ_BOOST is enabled. 

DS13313 Rev 4 

123/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 23. Typical consumption in Run mode and corresponding performance versus code position** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**frcc_c_c k**<br>**(MHz)**|**Coremark**|**Typ**|**Unit**|**IDD/**<br>**Coremark**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|
|||**Peripheral**|**Code**|||||||
|IDD|Supply<br>current in<br>Run mode|All<br>peripherals<br>disabled,<br>cache ON|ITCM|550|2777|145|mA|52.2|µA/<br>Core-<br>mark|
||||FLASH|550|2777|145||52.2||
||||AXI<br>SRAM|550|2777|145||52.2||
||||SRAM 1|550|2777|150||54.0||
||||SRAM 4|550|2777|145||52.2||
|||All<br>peripherals<br>disabled<br>cache OFF|FLASH|550|923|99||107.3||
||||AXI<br>SRAM|550|1271|105||82.6||
||||SRAM 1|550|790|96.5||122.2||
||||SRAM 4|550|723|89.5||123.8||



**Table 24. Typical current consumption in Autonomous mode** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**frcc_c_c k**<br>**(MHz)**|**Typ**|**Unit**|
|---|---|---|---|---|---|---|
|IDD|Supply current in<br>Autonous mode|Run, D1Stop,<br>D2Stop<br>Run,<br>D1Standby,<br>D2Standby|VOS3|64|3.6|mA|
||||VOS3|64|2.6||



**Table 25. Typical and maximum current consumption in Sleep mode** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**frcc_c_ck**<br>**(MHz)**|**Typ**|**Max(1)**|**Max(1)**|**Max(1)**|**Max(1)**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|---|
|||||||**TJ = **<br>**25 °C**|**TJ = **<br>**85 °C**|**TJ = **<br>**105 °C**|**TJ = **<br>**125 °C**||
|IDD(Sleep)|Supply<br>current in<br>Sleep mode|All<br>peripherals<br>disabled|VOS0<br>(2)|550|36|-|-|-|-|mA|
|||||520|33.5|60|170|240|-||
||||VOS0|520|33.5|60|170|240|-||
|||||400|27|52|160|230|-||
||||VOS1|400|22.5|39|110|170|240||
|||||300|18.5|34|110|160|240||
||||VOS2|300|16.5|28|85|130|190||
|||||170|9.7|21|78|120|190||
||||VOS3|170|8.5|17|61|96|150||



1. Guaranteed by characterization results. 

2. CPU_FREQ_BOOST is enabled. 

124/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 26. Typical and maximum current consumption in Stop mode** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Typ**|**Max(1)**|**Max(1)**|**Max(1)**|**Max(1)**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|
||||||**TJ = **<br>**25 °C**|**TJ = **<br>**85 °C**|**TJ = **<br>**105 °C**|**TJ = **<br>**125 °C**||
|IDD(Stop)|Supply<br>current in<br>Stop and<br>DStop<br>modes|Flash memory in low-<br>power mode|SVOS5|0.52|3.7|26|44|72|mA|
||||SVOS4|0.81|6.1|39|64|110||
||||SVOS3|1.15|8.6|51|82|130||
|||Flash memory in<br>normal mode|SVOS5|0.535|3.7|26|44|72||
||||SVOS4|0.96|6.2|39|64|110||
||||SVOS3|1.45|8.8|51|83|130||



1. Guaranteed by characterization results. 

**Table 27. Typical and maximum current consumption in Standby mode** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Typ(1)**|**Typ(1)**|**Typ(1)**|**Typ(1)**|**Max at 3.6 V(2)**|**Max at 3.6 V(2)**|**Max at 3.6 V(2)**|**Max at 3.6 V(2)**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**Backup**<br>**SRAM**|**RTC**<br>**and**<br>**LSE(3)**|**1.65**<br>**V**|**2.4 V**|**3 V**|**3.3 V**|**TJ = **<br>**25 °**<br>**C**|**TJ = **<br>**85 °**<br>**C**|**TJ = **<br>**105 °**<br>**C**|**TJ = **<br>**125 °**<br>**C**||
|IDD<br>(Standby)|Supply<br>current in<br>Standby<br>mode,<br>**IWDG OFF**|OFF|OFF|2.2|2.35|2.5|2.8|-|-|-|-|µA|
|||ON|OFF|3.5|3.7|4|4.3|-|-|-|-||
|||OFF|ON|2.2|2.4|2.85|3.25|4.5|15|30|64||
|||ON|ON|3.5|3.8|4.35|4.75|8.3|39|75|140||



1. These values are given for PDR OFF. When the PDR is ON, the typical current consumption is increased (refer to _Table 16: Reset and power control block characteristics_ . 

2. Guaranteed by characterization results. 

3. The LSE is in Low-drive mode. 

**Table 28. Typical and maximum current consumption in VBAT mode** 

|**Sym-**<br>**bol**|**Para-**<br>**meter**|**Conditions**|**Conditions**|**Typ**|**Typ**|**Typ**|**Typ**|**Max at 3.6 V(1)(2)**|**Max at 3.6 V(1)(2)**|**Max at 3.6 V(1)(2)**|**Max at 3.6 V(1)(2)**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||**Back-up**<br>**SRAM**|**RTC**<br>**and**<br>**LSE(3)**|**1.2 V**|**2 V**|**3 V**|**3.3 V**|**TJ = **<br>**25 °C**|**TJ = **<br>**85 °C**|**TJ = **<br>**105 °**<br>**C**|**TJ = **<br>**125 °**<br>**C**||
|IDD<br>(VBAT)|Supply<br>current in<br>VBAT<br>mode|OFF|OFF|0.008|0.01|0.025|0.05|0.3|3.1|7.4|18|µA|
|||ON|OFF|1.5|1.7|1.9|1.9|4|28|53|91||
|||OFF|ON|0.4|0.5|0.75|0.8|-|-|-|-||
|||ON|ON|1.8|2.1|2.8|3.2|-|-|-|-||



1. Guaranteed by characterization results. 

2. The LDO regulator is used before switching to VBAT mode. 

3. The LSE is in Low-drive mode. 

## **I/O system current consumption** 

The current consumption of the I/O system has two components: static and dynamic. 

DS13313 Rev 4 

125/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **I/O static current consumption** 

All the I/Os used as input with pull-up or pull-down generate a current consumption when the pin is externally held to the opposite level. 

The value of this current consumption can be simply computed by using the pull-up/pulldown resistors values given in _Table 51: I/O static characteristics_ . 

For the output pins, any internal or external pull-up or pull-down and external load must also be considered to estimate the current consumption. 

An additional I/O current consumption is due to I/Os configured as inputs if an intermediate voltage level is externally applied. This current consumption is caused by the input Schmitt trigger circuits used to discriminate the input value. Unless this specific configuration is required by the application, this supply current consumption can be avoided by configuring these I/Os in analog mode. This is notably the case of ADC input pins which should be configured as analog inputs. 

## **Caution:** 

Any floating input pin can also settle to an intermediate voltage level or switch inadvertently, as a result of external electromagnetic noise. To avoid a current consumption related to floating pins, they must either be configured in analog mode, or forced internally to a definite digital value. This can be done either by using pull-up/down resistors or by configuring the pins in output mode. 

## **I/O dynamic current consumption** 

In addition to the internal peripheral current consumption (see _Table 29: Peripheral current consumption in Run mode_ ), the I/Os used by an application also contribute to the current consumption. When an I/O pin switches, it uses the current from the MCU supply voltage to supply the I/O pin circuitry and to charge/discharge the capacitive load (internal and external) connected to the pin: 

I = V × f × C SW DDx SW L 

where 

ISW is the current sunk by a switching I/O to charge/discharge the capacitive load VDDx is the MCU supply voltage 

fSW is the I/O switching frequency 

CL is the total capacitance seen by the I/O pin: C = CINT+ CEXT 

The test pin is configured in push-pull output mode and is toggled by software at a fixed frequency. 

126/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **On-chip peripheral current consumption** 

The MCU is placed under the following conditions: 

- At startup, all I/O pins are in analog input configuration. 

- All peripherals are disabled unless otherwise mentioned. 

- The I/O compensation cell is enabled. 

- frcc_c_ck is the CPU clock. fPCLK = frcc_c_ck/4, and fHCLK = frcc_c_ck/2. The given value is calculated by measuring the difference of current consumption 

   - with all peripherals clocked off 

   - with only one peripheral clocked on 

   - frcc_c_ck = 550 MHz (Scale 0), frcc_c_ck = 400 MHz (Scale 1), frcc_c_ck = 300 MHz (Scale 2), frcc_c_ck = 170 MHz (Scale 3) 

- The ambient operating temperature is 25 °C and VDD=3.3 V 

- The LDO regulator supplies VCORE. 

**Table 29. Peripheral current consumption in Run mode** 

||**Peripheral**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**Unit**|
|---|---|---|---|---|---|---|
|||**VOS0**|**VOS1**|**VOS2**|**VOS3**||
|AHB3|MDMA|3.70|3.10|2.90|2.60|µA/MHz|
||DMA2D|2.70|2.30|2.10|1.90||
||Flash memory|15.20|14.00|12.00|10.90||
||FMC registers|0.90|0.90|0.80|0.70||
||FMC kernel|7.00|6.10|5.60|5.40||
||OCTOSPI1 registers|1.40|1.30|0.50|0.40||
||OCTOSPI1 kernel|3.10|1.20|0.50|0.20||
||SDMMC1 registers|8.70|7.60|6.90|6.10||
||SDMMC1 kernel|2.10|1.80|1.40|1.20||
||OCTOSPI2 registers|1.40|1.30|0.90|0.60||
||OCTOSPI2 kernel|2.50|1.50|1.40|0.50||
||AXI SRAM|8.50|7.50|6.90|6.00||
|AHB1|DMA1|0.70|0.60|0.50|0.40|µA/MHz|
||DMA2|1.00|0.80|0.70|0.70||
||DMAMUX1|0.10|0.10|0.10|0.10||
||ADC1/2 registers|4.50|4.00|3.60|2.30||
||ADC1/2 kernel|0.90|0.80|0.60|0.40||
||USB1 registers|20.80|17.50|16.50|14.80||
||USB1 kernel|1.20|0.90|0.90|0.90||
||USB1 ULPI kernel|31.00|30.00|29.50|27.00||
||Ethernet|17.30|14.40|13.70|12.30||



DS13313 Rev 4 

127/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 29. Peripheral current consumption in Run mode (continued)** 

||**Peripheral**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**Unit**|
|---|---|---|---|---|---|---|
|||**VOS0**|**VOS1**|**VOS2**|**VOS3**||
|AHB2|DCMI|4.80|4.00|3.80|3.40|µA/MHz|
||HSEM|0.60|0.60|0.10|0.10||
||RNG1 registers|1.20|1.00|0.90|0.70||
||RNG1 kernel|15.00|13.60|10.00|9.00||
||SDMMC2 registers|15.00|12.20|11.70|10.40||
||SDMMC2 kernel|2.10|1.80|1.40|1.20||
||BDMA|6.50|5.90|4.80|4.30||
||SRAM1|2.40|2.00|1.80|1.60||
||SRAM2|2.70|2.30|2.00|1.80||
||CORDIC|0.80|0.60|0.50|0.50||
||FMAC|2.40|2.10|1.90|1.60||
|AHB4|GPIOA|0.10|0.10|0.10|0.10|µA/MHz|
||GPIOB|0.90|0.80|0.10|0.10||
||GPIOC|0.50|0.10|0.10|0.10||
||GPIOD|0.90|0.80|0.10|0.10||
||GPIOE|0.90|0.80|0.10|0.10||
||GPIOF|0.30|0.10|0.10|0.10||
||GPIOG|0.90|0.80|0.30|0.20||
||GPIOH|0.10|0.10|0.10|0.10||
||GPIOJ|0.90|0.80|0.30|0.20||
||GPIOK|0.80|0.80|0.10|0.10||
||HSEM|0.60|0.60|0.10|0.10||
||BDMA|6.50|5.90|4.80|4.30||
||CRC|0.90|0.30|0.30|0.30||
||ADC3 registers|2.10|1.40|1.30|1.20||
||ADC3 kernel|0.40|0.30|0.30|0.20||
||Backup SRAM|1.80|1.00|1.00|0.80||
|APB3|LTDC|9.00|7.90|7.70|6.40||
||WWDG1|0.60|0.50|0.50|0.50||



128/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 29. Peripheral current consumption in Run mode (continued)** 

||**Peripheral**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**Unit**|
|---|---|---|---|---|---|---|
|||**VOS0**|**VOS1**|**VOS2**|**VOS3**||
|APB1|TIM2|4.50|4.40|3.30|3.00|µA/MHz|
||TIM3|3.80|3.20|2.90|2.70||
||TIM4|3.60|3.10|2.60|2.50||
||TIM5|4.10|3.40|3.10|2.90||
||TIM6|1.50|1.10|1.00|1.00||
||TIM7|1.40|1.10|0.90|0.90||
||TIM12|2.30|1.80|1.60|1.60||
||TIM13|1.90|1.40|1.30|1.20||
||TIM14|1.60|1.20|1.10|1.10||
||TIM23|4.60|3.90|3.60|3.40||
||TIM24|4.40|3.80|3.50|3.30||
||LPTIM1 registers|3.50|2.90|2.70|2.60||
||LPTIM1 kernel|2.60|2.30|2.00|1.80||
||SPI2 registers|2.10|1.60|0.90|0.80||
||SPI2 kernel|1.50|1.20|1.10|1.00||
||SPI3 registers|2.40|2.00|1.90|1.80||
||SPDIFRX registers|0.60|0.50|0.50|0.50||
||SPDIFRX kernel|3.50|2.80|2.40|2.20||
||USART2 registers|6.60|5.70|5.20|4.90||
||USART2 kernel|4.80|4.80|4.60|3.80||
||USART3 registers|5.90|5.40|4.60|4.30||
||USART3 kernel|4.00|3.40|3.00|2.90||
||UART4 registers|5.60|4.80|3.50|3.10||
||UART4 kernel|3.80|3.20|3.00|2.40||
||UART5 registers|5.60|4.60|4.40|4.00||
||UART5 kernel|3.90|3.40|3.30|3.20||
||UART7 registers|5.40|4.60|4.20|3.90||
||UART7 kernel|3.80|3.30|3.00|3.00||
||UART8 registers|5.60|4.10|3.50|3.40||
||UART8 kernel|3.60|3.20|3.20|3.10||
||I2C1 registers|0.90|0.60|0.60|0.50||
||I2C1 kernel|2.30|2.00|1.80|1.60||
||I2C2 registers|1.00|0.70|0.60|0.60||



DS13313 Rev 4 

129/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 29. Peripheral current consumption in Run mode (continued)** 

||**Peripheral**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**Unit**|
|---|---|---|---|---|---|---|
|||**VOS0**|**VOS1**|**VOS2**|**VOS3**||
|APB1|I2C2 kernel|2.30|1.90|1.70|1.20|µA/MHz|
||I2C3 registers|0.90|0.60|0.50|0.50||
||I2C3 kernel|2.30|2.00|1.00|1.00||
||I2C5 registers|0.90|0.60|0.50|0.50||
||I2C5 kernel|2.20|2.10|1.90|1.80||
||CEC registers|0.60|0.30|0.20|0.20||
||CEC kernel|0.10|0.10|0.10|0.10||
||DAC1|1.60|1.30|1.10|1.10||
||FDCAN1/2/3 registers|24.10|20.90|18.20|17.40||
||FDCAN1/2/3 kernel|9.90|9.90|9.00|8.00||
||CRS|4.90|3.90|3.50|3.20||
||SWPMI registers|1.10|0.80|0.80|0.80||
||SWPMI kernel|1.50|1.10|1.00|1.00||
||OPAMP|0.50|0.40|0.30|0.20||



130/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 29. Peripheral current consumption in Run mode (continued)** 

||**Peripheral**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**Unit**|
|---|---|---|---|---|---|---|
|||**VOS0**|**VOS1**|**VOS2**|**VOS3**||
|APB2|TIM1|5.30|4.40|4.20|3.80|µA/MHz|
||TIM8|5.60|5.40|5.20|3.90||
||USART1 registers|1.80|1.60|1.40|1.10||
||USART1 kernel|3.00|2.90|2.80|2.70||
||USART6 registers|1.90|1.70|1.50|1.20||
||USART6 kernel|4.50|4.00|3.60|3.10||
||UART9 registers|1.70|1.70|1.60|1.10||
||UART9 kernel|3.80|3.30|2.90|2.90||
||USART10 registers|1.80|1.70|1.40|1.10||
||USART10 kernel|3.80|3.30|2.90|2.90||
||SPI1 registers|1.90|1.80|1.40|1.20||
||SPI1 kernel|1.50|1.20|1.10|1.00||
||SPI4 registers|1.80|1.60|1.40|1.10||
||SPI4 kernel|1.50|1.20|1.10|1.00||
||SPI5 registers|1.60|1.60|1.40|1.10||
||SPI5 kernel|1.50|1.20|1.10|1.00||
||TIM15|2.80|2.50|2.30|1.90||
||TIM16|2.00|1.90|1.60|1.30||
||TIM17|2.10|2.00|1.70|1.40||
||SAI1 registers|1.40|1.40|1.20|0.90||
||SAI1 kernel|0.80|0.70|0.70|0.70||
||DFSDM1 registers|5.60|5.40|5.30|4.00||
||DFSDM1 kernel|0.30|0.20|0.20|0.10||
||SYSCFG|1.20|1.10|1.10|1.10||



DS13313 Rev 4 

131/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 29. Peripheral current consumption in Run mode (continued)** 

||**Peripheral**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**IDD(Typ)**|**Unit**|
|---|---|---|---|---|---|---|
|||**VOS0**|**VOS1**|**VOS2**|**VOS3**||
|APB4|LPUART1 registers|1.80|0.90|0.80|0.60|µA/MHz|
||LPUART1 kernel|2.40|2.30|2.00|1.90||
||SPI6 registers|2.60|2.30|2.10|1.80||
||SPI6 kernel|1.20|1.10|1.00|0.90||
||I2C4 registers|0.70|0.70|0.60|0.40||
||I2C4 kernel|2.00|1.70|1.70|1.40||
||LPTIM2 registers|1.50|0.70|0.50|0.30||
||LPTIM2 kernel|2.50|2.10|2.00|1.90||
||LPTIM3 registers|2.90|2.60|2.30|1.90||
||LPTIM3 kernel|2.40|2.00|1.90|1.70||
||LPTIM4 registers|2.60|2.30|2.10|1.80||
||LPTIM4 kernel|2.10|1.80|1.70|1.60||
||LPTIM5 registers|2.60|2.30|2.00|1.70||
||LPTIM5 kernel|2.10|1.80|1.60|1.50||
||COMP1/2|0.70|0.30|0.20|0.10||
||VREF|0.10|0.10|0.10|0.10||
||RTC|0.10|0.10|0.10|0.10||
||WWDG1|0.60|0.50|0.50|0.50||
||SAI4 registers|2.40|2.20|2.10|1.70||
||SAI4 kernel|0.90|0.90|0.90|0.70||
||DTS|2.90|2.60|2.30|2.00||



132/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.8 Wake-up time from low-power modes** 

The wake-up times given in _Table 30_ are measured starting from the wake-up event trigger up to the first instruction executed by the CPU: 

- For Stop or Sleep modes: the wake-up event is WFE. 

- WKUP (PC1) pin is used to wake-up from Standby, Stop and Sleep modes. 

All timings are derived from tests performed under ambient temperature and VDD=3.3 V. 

**Table 30. Low-power mode wakeup timings** 

|**Symbol**|**Parameter**|**Conditions**|**Typ(1)**|**Max(1)**<br>**(2)**|**Unit**|
|---|---|---|---|---|---|
|tWUSLEEP<br>(3)|Wakeup from Sleep|-|14.00|15.00|CPU<br>clock<br>cycles|
|tWUSTOP<br>(3)|Wakeup from Stop<br>mode|SVOS3, HSI, flash memory in Normal mode|4.6|6.2|µs|
|||SVOS3, HSI, flash memory in low-power mode|12.4|17.4||
|||SVOS4, HSI, flash memory in Normal mode|15.5|21.1||
|||SVOS4, HSI, flash memory in low-power mode|23.3|31.8||
|||SVOS5, HSI, flash memory in Normal mode|39.1|52.6||
|||SVOS5, HSI, flash memory in low-power mode|39.1|52.7||
|||SVOS3, CSI, flash memory in Normal mode|30.0|41.6||
|||SVOS3, CSI, flash memory in low-power mode|40.6|55.0||
|||SVOS4, CSI, flash memory in Normal mode|41.0|55.4||
|||SVOS4, CSI, flash memory in low-power mode|51.5|68.8||
|||SVOS5, CSI, flash memory in Normal mode|67.3|89.5||
|||SVOS5, CSI, flash memory in low-power mode|67.2|89.5||
|tWUSTDBY<br>(3)|Wakeup from<br>Standby mode|-|400.0|504.3||



1. Guaranteed by characterization results. 

2. The maximum values have been measured at -40 °C, in worst conditions. 

3. The wake-up times are measured from the wake-up event to the point in which the application code reads the first 

DS13313 Rev 4 

133/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.9 External clock source characteristics** 

## **High-speed external user clock generated from an external source** 

In bypass mode the HSE oscillator is switched off and the input pin is a standard I/O. 

The external clock signal has to respect the _Table 51: I/O static characteristics_ . However, the recommended clock input waveform is shown in _Figure 13_ . 

**Table 31. High-speed external user clock characteristics[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|fHSE_ext|User external clock source frequency|4|25|50|MHz|
|VHSEH|Digital OSC_IN input high-level<br>voltage|0.7 VDD|-|VDD|V|
|VHSEL|Digital OSC_IN input low-level voltage|VSS|-|0.3 VDD||
|tW(HSE)|OSC_IN high or low time|7|-|-|ns|



1. Guaranteed by design. 

## **Figure 13. High-speed external clock source AC timing diagram** 

**==> picture [375 x 177] intentionally omitted <==**

**----- Start of picture text -----**<br>
VHSEH<br>90%<br>10 %<br>VHSEL<br>tr(HSE) tf(HSE) tW(HSE) tW(HSE) t<br>T HS E<br>External fHSE_ext<br>IL<br>clock source OSC_IN<br>STM32<br>ai17528b<br>**----- End of picture text -----**<br>


134/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Low-speed external user clock generated from an external source** 

In bypass mode the LSE oscillator is switched off and the input pin is a standard I/O. The external clock signal has to respect the _Table 51: I/O static characteristics_ . However, the recommended clock input waveform is shown in _Figure 14_ . 

**Table 32. Low-speed external user clock characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fLSE_ext|User external clock source<br>frequency|-|-|32.768|1000|kHz|
|VLSEH|OSC32_IN input pin high-level<br>voltage|-|0.7 VDD|-|VDD|V|
|VLSEL|OSC32_IN input pin low-level<br>voltage|-|VSS|-|0.3 VDD||
|tw(LSEH)<br>tw(LSEL)|OSC32_IN high or low time|-|250|-|-|ns|



1. Guaranteed by design. 

## **Figure 14. Low-speed external clock source AC timing diagram** 

**==> picture [395 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
VLSEH<br>90%<br>10%<br>VLSEL<br>tr(LSE) tf(LSE) tW(LSE) tW(LSE) t<br>TLSE<br>External fLSE_ext<br>clock source OSC32_IN IL<br>STM32<br>ai17529b<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

135/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **High-speed external clock generated from a crystal/ceramic resonator** 

The high-speed external (HSE) clock can be supplied with a 4 to 50 MHz crystal/ceramic resonator oscillator. All the information given in this paragraph are based on characterization results obtained with typical external components specified in _Table 33_ . In the application, the resonator and the load capacitors have to be placed as close as possible to the oscillator pins in order to minimize output distortion and startup stabilization time. Refer to the crystal resonator manufacturer for more details on the resonator characteristics (frequency, package, accuracy). 

**Table 33. 4-50 MHz HSE oscillator characteristics[(1)]** 

|**Symbol**|**Parameter**|**Operating**<br>**conditions(2)**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|F|Oscillator frequency|-|4|-|50|MHz|
|RF|Feedback resistor|-|-|200|-|kΩ|
|IDD(HSE)|HSE current<br>consumption|During startup(3)|-|-|4|mA|
|||VDD=3 V, Rm=30 Ω<br>CL=10 pF at 4 MHz|-|0.35|-||
|||VDD=3 V, Rm=30 Ω<br>CL=10 pF at 8 MHz|-|0.40|-||
|||VDD=3 V, Rm=30 Ω<br>CL=10 pF at 16 MHz|-|0.45|-||
|||VDD=3 V, Rm=30 Ω<br>CL=10 pF at 32 MHz|-|0.65|-||
|||VDD=3 V, Rm=30 Ω<br>CL=10 pF at 48 MHz|-|0.95|-||
|Gmcritmax|Maximum critical crystal<br>gm|Startup|-|-|1.5|mA/V|
|tSU<br>(4)|Start-up time|VDDis stabilized|-|2|-|ms|



1. Guaranteed by design. 

2. Resonator characteristics given by the crystal/ceramic resonator manufacturer. 

3. This consumption level occurs during the first 2/3 of the tSU(HSE) startup time. 

4. tSU(HSE) is the startup time measured from the moment it is enabled (by software) to a stabilized 8 MHz oscillation is reached. This value is measured for a standard crystal resonator and it can vary significantly with the crystal manufacturer. 

_Note: For information on selecting the crystal, refer to application note AN2867 “Oscillator design guide for STM8AF/AL/S, STM32 MCUs and MPUs” available from the ST website www.st.com._ 

136/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Figure 15. Typical application with an 8 MHz crystal** 

**==> picture [380 x 93] intentionally omitted <==**

**----- Start of picture text -----**<br>
Resonator with<br>integrated capacitors<br>C L1<br>OSC_IN fHSE<br>Bias<br>8 MHz<br>RF controlled<br>resonator<br>gain<br>CL2 REXT [(1)] OSC_OUT STM32<br>ai17530b<br>**----- End of picture text -----**<br>


1. REXT value depends on the crystal characteristics. 

## **Low-speed external clock generated from a crystal/ceramic resonator** 

The low-speed external (LSE) clock can be supplied with a 32.768 kHz crystal/ceramic resonator oscillator. All the information given in this paragraph are based on characterization results obtained with typical external components specified in _Table 34_ . In the application, the resonator and the load capacitors have to be placed as close as possible to the oscillator pins in order to minimize output distortion and startup stabilization time. Refer to the crystal resonator manufacturer for more details on the resonator characteristics (frequency, package, accuracy). 

**Table 34. Low-speed external user clock characteristics[(1)]** 

|**Symbol**|**Parameter**|**Operating conditions(2)**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|F|Oscillator frequency|-|-|32.768|-|kHz|
|IDD|LSE current<br>consumption|LSEDRV[1:0] = 00,<br>Low drive capability|-|290|-|nA|
|||LSEDRV[1:0] = 01,<br>Medium Low drive capability|-|390|-||
|||LSEDRV[1:0] = 10,<br>Medium high drive capability|-|550|-||
|||LSEDRV[1:0] = 11,<br>High drive capability|-|900|-||
|Gmcritmax|Maximum critical crystal<br>gm|LSEDRV[1:0] = 00,<br>Low drive capability|-|-|0.5|µA/V|
|||LSEDRV[1:0] = 01,<br>Medium Low drive capability|-|-|0.75||
|||LSEDRV[1:0] = 10,<br>Medium high drive capability|-|-|1.7||
|||LSEDRV[1:0] = 11,<br>High drive capability|-|-|2.7||
|tSU<br>(3)|Startup time|VDD is stabilized|-|2|-|s|



1. Guaranteed by design. 

2. Refer to the note and caution paragraphs below the table, and to the application note AN2867 _“Oscillator design guide for STM8AF/AL/S, STM32 MCUs and MPUs”_ . 

3. tSU is the startup time measured from the moment it is enabled (by software) to a stabilized 32.768k Hz oscillation is reached. This value is measured for a standard crystal resonator and it can vary significantly with the crystal manufacturer. 

DS13313 Rev 4 

137/257 

**STM32H723xE/G** 

**Electrical characteristics** 

_Note: For information on selecting the crystal, refer to the application note AN2867 “Oscillator design guide for STM8AF/AL/S, STM32 MCUs and MPUs” available from the ST website www.st.com._ 

## **Figure 16. Typical application with a 32.768 kHz crystal** 

**==> picture [405 x 120] intentionally omitted <==**

**----- Start of picture text -----**<br>
Resonator with<br>integrated capacitors CL1<br>OSC32_IN fHSE<br>Bias<br>32.768 kHz<br>resonator RF controlled<br>gain<br>OSC32_OUT STM32<br>CL2<br>ai17531c<br>**----- End of picture text -----**<br>


_1. An external resistor is not required between OSC32_IN and OSC32_OUT and it is forbidden to add one._ 

## **6.3.10 Internal clock source characteristics** 

The parameters given in _Table 35_ to _Table 37_ are derived from tests performed under ambient temperature and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ . 

## **48 MHz high-speed internal RC oscillator (HSI48)** 

**Table 35. HSI48 oscillator characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fHSI48|HSI48 frequency|VDD=3.3 V,<br>TJ=30 °C|47.5(1)|48|48.5(1)|MHz|
|TRIM(2)|USER trimming step|-|-|0.175|0.250|%|
|USER TRIM<br>COVERAGE(3)|USER TRIMMING coverage|± 32 steps|±4.70|±5.6|-|%|
|DuCy(HSI48)(2)|Duty Cycle|-|45|-|55|%|
|ACCHSI48_REL(3)(4)|Accuracy of the HSI48 oscillator over<br>temperature (factory calibrated)|TJ=-40 to 125 °C|–4.5|-|3.5|%|
|∆VDD(HSI48)(2)(5)|HSI48 oscillator frequency drift with<br>VDD<br>(6)(the reference is 3.3 V)|VDD=3 to 3.6 V|-|0.025|0.05|%|
|||VDD=1.62 V to 3.6 V|-|0.05|0.1||
|tsu(HSI48)<br>(2)|HSI48 oscillator start-up time|-|-|2.1|4.0|µs|
|IDD(HSI48)<br>(2)|HSI48 oscillator power consumption|-|-|350|400|µA|
|NTjitter(2)|Next transition jitter<br>Accumulated jitter on 28 cycles(7)|-|-|± 0.15|-|ns|
|PTjitter(2)|Paired transition jitter<br>Accumulated jitter on 56 cycles(7)|-|-|± 0.25|-|ns|



1. Guaranteed by test in production. 

2. Guaranteed by design. 

3. Guaranteed by characterization results. 

4. ∆fHSI = ACCHSI48_REL + ∆VDD. 

138/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

5. ∆fHSI = ACCHSI48_REL + ∆VDD. 

6. These values are obtained by using the formula: (Freq(3.6 V) - Freq(3.0 V)) / Freq(3.0 V) or (Freq(3.6 V) - Freq(1.62 V)) / Freq(1.62 V). 

7. Jitter measurements are performed without clock source activated in parallel. 

## **64 MHz high-speed internal RC oscillator (HSI)** 

**Table 36. HSI oscillator characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fHSI|HSI frequency|VDD=3.3 V, TJ=30 °C|63.7(2)|64|64.3(2)|MHz|
|TRIM|HSI user trimming step|Trimming is not a multiple<br>of 32|-|0.24|0.32|%|
|||Trimming is 128, 256 and<br>384|−5.2|−1.8|-||
|||Trimming is 64, 192, 320<br>and 448|−1.4|−0.8|-||
|||Other trimming are a<br>multiple of 32 (not<br>including multiple of 64<br>and 128)|−0.6|−0.25|-||
|DuCy(HSI)|Duty cycle|-|45|-|55|%|
|ΔVDD (HSI)|HSI oscillator frequency drift over<br>VDD(the reference is 3.3 V)|VDD=1.62 to 3.6 V|−0.12|-|0.03|%|
|ΔTEMP(HSI)|HSI oscillator frequency drift over<br>temperature (the reference is<br>64 MHz)|TJ=-20 to 105 °C|−1(3)|-|1(3)|%|
|||TJ=−40 to TJmax °C|−2(3)|-|1(3)||
|tsu(HSI)|HSI oscillator start-up time|-|-|1.4|2|µs|
|tstab(HSI)|HSI oscillator stabilization time|at 1% of target frequency|-|4|8||
|||at 5% of target frequency|-|-|4||
|IDD(HSI)|HSI oscillator power consumption|-|-|300|400|µA|



1. Guaranteed by design unless otherwise specified. 

2. Guaranteed by test in production. 

3. Guaranteed by characterization results. 

DS13313 Rev 4 

139/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **4 MHz low-power internal RC oscillator (CSI)** 

**Table 37. CSI oscillator characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fCSI|CSI frequency|VDD=3.3 V, TJ=30 °C|3.96(2)|4|4.04(2)|MHz|
|TRIM|CSI trimming step|Trimming is not a<br>multiple of 16|-|0.40|0.75|%|
|||Trimming is a multiple<br>of 32|−4.75|−2.75|0.75||
|||Other trimming values<br>not multiple of 16<br>(excluding multiple of<br>32)|−0.43|0.00|0.75||
|DuCy(CSI)|Duty cycle|-|45|-|55|%|
|∆TEMP(CSI)|CSI oscillator frequency drift over<br>temperature|TJ= 0 to 85 °C|−3.7(3)|-|4.5(3)|%|
|||TJ= −40 to 125 °C|−11(3)|-|7.5(3)||
|∆VDD(CSI)|CSI oscillator frequency drift over<br>VDD|VDD= 1.62 to 3.6 V|−0.06|-|0.06|%|
|tsu(CSI)|CSI oscillator startup time|-|-|1|2|µs|
|tstab(CSI)|CSI oscillator stabilization time<br>(to reach ±3% of fCSI)|-|-|-|4|cycle|
|IDD(CSI)|CSI oscillator power consumption|-|-|23|30|µA|



1. Guaranteed by design, unless otherwise specified. 

2. Guaranteed by test in production. 

3. Guaranteed by characterization results. 

## **Low-speed internal (LSI) RC oscillator** 

**Table 38. LSI oscillator characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fLSI|LSI frequency|VDD= 3.3 V, TJ= 25 °C|31.4(1)|32|32.6(1)|kHz|
|||TJ= –40 to 110 °C,<br>VDD= 1.62 to 3.6 V|29.76(2)|-|33.6(2)||
|||TJ= –40 to 125 °C,<br>VDD= 1.62 to 3.6 V|29.4(2)|-|33.6(2)||
|tsu(LSI)<br>(3)|LSI oscillator startup time|-|-|80|130|µs|
|tstab(LSI)<br>(3)|LSI oscillator stabilization time<br>(5% of final value)|-|-|120|170||
|IDD(LSI)<br>(3)|LSI oscillator power consumption|-|-|130|280|nA|



1. Guaranteed by test in production. 

2. Guaranteed by characterization results. 

3. Guaranteed by design. 

140/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.11 PLL characteristics** 

The parameters given in _Table 39_ , _Table 42_ are derived from tests performed under temperature and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ . 

**Table 39. PLL1 characteristics (wide VCO frequency range)[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|fPLL_IN|PLL input clock|-||2|-|16|MHz|
||PLL input clock duty cycle|-||10|-|90|%|
|fPLL_P_OUT|PLL multiplier output clock P|VOS0||1.5|-|550(2)|MHz|
|||VOS1||1.5|-|400(2)||
|||VOS2||1.5|-|300(2)||
|||VOS3||1.5|-|170(2)||
|fVCO_OUT|PLL VCO output|-||192|-|836(3)||
|tLOCK|PLL lock time|Normal mode||15|50|150(3)|µs|
|||Sigma-delta mode (CKIN≥<br>8 MHz)||25|65|170||
|Jitter|Cycle-to-cycle jitter(4)|fPLL_OUT=<br>fVCO_OUT/100|fVCO_OUT<br>= 192 MHz|-|51|-|ps|
||||fVCO_OUT<br>= 400 MHz|-|19|-||
||||fVCO_OUT<br>= 560 MHz|-|10|-||
||||fVCO_OUT<br>= 800 MHz|-|9|-||
||Period jitter||fVCO_OUT<br>= 192 MHz|-|38|-||
||||fVCO_OUT<br>= 560 MHz|-|8|-||
||||fVCO_OUT<br>= 800 MHz|-|7|-||
||Long term jitter|Normal mode<br>(CKIN = 2 MHz)|fVCO_OUT<br>= 192 MHz|-|0.15|-|%|
||||fVCO_OUT<br>= 400 MHz|-|0.14|-||
||||fVCO_OUT<br>= 832 MHz|-|0.16|-||
|||Sigma-delta<br>mode (CKIN =<br>16 MHz)|fVCO_OUT<br>= 192 MHz|-|0.17|-||
||||fVCO_OUT<br>= 500 MHz|-|0.08|-||
||||fVCO_OUT<br>= 836 MHz|-|0.06|-||



DS13313 Rev 4 

141/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 39. PLL1 characteristics (wide VCO frequency range)[(1)] (continued)** 

|IDD(PLL)<br>**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
||PLL power consumption|fVCO_OUT=<br>560 MHz|VDDA|530|557|670|µA|
||||VCORE|1190|1285|6300||
|||fVCO_OUT=<br>192 MHz|VDDA|260|286|513||
||||VCORE|309|377|5700||



1. Guaranteed by design unless otherwise specified. 

2. This value must be limited to the maximum frequency due to the product limitation. 

3. Guaranteed by characterization results. 

4. Integer mode only. 

**Table 40. PLL1 characteristics (medium VCO frequency range)[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|fPLL_IN|PLL input clock|-||1|-|2|MHz|
||PLL input clock duty cycle|-||10|-|90|%|
|fPLL_OUT|PLL multiplier output clock P, Q, R|VOS0||1.17|-|210|MHz|
|||VOS1||1.17|-|210||
|||VOS2||1.17|-|210||
|||VOS3||1.17|-|200||
|fVCO_OUT|PLL VCO output|-||150|-|420||
|tLOCK|PLL lock time|Normal mode||-|60(2)|100(2)|µs|
|||Sigma-delta mode||forbidden||||
|Jitter|Cycle-to-cycle jitter(3)|-|fVCO_OUT=<br>150 MHz|-|145|-|±ps|
||||fVCO_OUT=<br>300 MHz|-|91|-||
||||fVCO_OUT=<br>400 MHz|-|64|-||
||||fVCO_OUT=<br>420 MHz|-|63|-||
||Period jitter|fPLL_OUT=<br>50 MHz|fVCO_OUT=<br>150 MHz|-|55|-|±-ps|
||||fVCO_OUT=<br>400 MHz|-|30|-||
||Long term jitter|Normal mode|fVCO_OUT=<br>400 MHz|-|±0.3|-|%|
|I(PLL)|PLL power consumption on VDD|fVCO_OUT=<br>420 MHz|VDD|-|440|1150|µA|
||||VCORE|-|530|-||
|||fVCO_OUT=<br>150 MHz|VDD|-|180|500||
||||VCORE|-|200|-||



142/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

1. Guaranteed by design unless otherwise specified. 

2. Guaranteed by characterization results. 

3. Integer mode only. 

**Table 41.  PLL2 and PLL3 characteristics (wide VCO frequency range)[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|fPLL_IN|PLL input clock|-||2|-|16|MHz|
||PLL input clock duty cycle|-||10|-|90|%|
|fPLL_OUT|PLL multiplier output clock P,<br>Q, R|VOS0||1.5|-|550(2)|MHz|
|||VOS1||1.5|-|400(2)||
|||VOS2||1.5|-|300(2)||
|||VOS3||1.5|-|170(2)||
|fVCO_OUT|PLL VCO output|-||192|-|960(3)||
|tLOCK|PLL lock time|Normal mode||-|50|150(3)|µs|
|||Sigma-delta mode (fPLL_IN<br>≥ 8 MHz)||-|58|166(3)||
|Jitter|Cycle-to-cycle jitter(4)|fVCO_OUT|= 192 MHz|-|134|-|±ps|
|||fVCO_OUT|= 200 MHz|-|134|-||
|||fVCO_OUT|= 400 MHz|-|76|-||
|||fVCO_OUT|= 800 MHz|-|39|-||
||Long term jitter|Normal<br>mode<br>(fPLL_IN=<br>2 MHz)|fVCO_OUT=<br>560 MHz|-|±0.2|-|%|
|||Normal<br>mode<br>(fPLL_IN=<br>16 MHz)|fVCO_OUT=<br>560 MHz|-|±0.8|-||
|||Sigma-delta<br>mode<br>(fPLL_IN=<br>2 MHz)|fVCO_OUT=<br>560 MHz|-|±0.2|-||
|||Sigma-delta<br>mode<br>(fPLL_IN=<br>16 MHz)|fVCO_OUT=<br>560 MHz|-|±0.8|-||
|IDD(PLL)<br>(3)|PLL power consumption|fVCO_OUT=<br>836 MHz|VDD|-|590|1500|µA|
||||VCORE|-|720|-||
|||fVCO_OUT=<br>192 MHz|VDD|-|180|600||
||||VCORE|-|280|-||



1. Guaranteed by design unless otherwise specified. 

2. This value must be limited to the maximum frequency due to the product limitation. 

DS13313 Rev 4 

143/257 

**STM32H723xE/G** 

**Electrical characteristics** 

3. Guaranteed by characterization results. 

4. Integer mode only. 

## **Table 42. PLL2 and PLL3 characteristics (medium VCO frequency range)[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|fPLL_IN|PLL input clock|-||1|-|2|MHz|
||PLL input clock duty cycle|-||10|-|90|%|
|fPLL_OUT|PLL multiplier output clock<br>P, Q, R|VOS0||1.17|-|210|MHz|
|||VOS1||1.17|-|210|-|
|||VOS2||1.17|-|210|-|
|||VOS3||1.17|-|200|-|
|fVCO_OUT|PLL VCO output|-||150|-|420|-|
|tLOCK|PLL lock time|Normal mode||-|60|100(2)|µs|
|||Sigma-delta mode||forbidden||||
|Jitter|Cycle-to-cycle jitter(3)|fVCO_OUT= 150 MHz||-|145|-|±ps|
|||fVCO_OUT= 200 MHz||-|91|-||
|||fVCO_OUT= 400 MHz||-|64|-||
|||fVCO_OUT= 420 MHz||-|63|-||
||Period jitter|fPLL_OUT=<br>50 MHz|fVCO_OUT=<br>150 MHz|-|55|-|±ps|
|||fVCO_OUT= 400 MHz||-|30|-||
||Long term jitter|Normal mode|fVCO_OUT=<br>400 MHz|-|±0.3|-|%|
|IDD(PLL)|PLL power consumption on<br>VDD|fVCO_OUT=<br>420 MHz|VDD|-|440|1150|µA|
||||VCORE|-|530|-||
|||fVCO_OUT=<br>150 MHz|VDD|-|180|500||
||||VCORE|-|200|-||



1. Guaranteed by design unless otherwise specified. 

2. Guaranteed by characterization results. 

3. Integer mode only. 

144/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.12 Memory characteristics** 

## **Flash memory** 

The characteristics are given at TJ = –40 to 125 °C unless otherwise specified. The devices are shipped to customers with the flash memory erased. 

**Table 43. Flash memory characteristics** 

|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|Supply current|Write / Erase 8-bit mode|-|6.5|-|mA|
||Write / Erase 16-bit mode|-|11.5|-||
||Write / Erase 32-bit mode|-|20|-||
||Write / Erase 64-bit mode|-|35|-||



**Table 44. Flash memory programming** 

|**Symbol**|**Parameter**|**Conditions**|**Min**(1)|**Typ**|**Max(1)**|**Unit**|
|---|---|---|---|---|---|---|
|tprog|Word (266 bits) programming<br>time|Program/erase parallelism x 8|-|290|580(2)|µs|
|||Program/erase parallelism x 16|-|180|360||
|||Program/erase parallelism x 32|-|130|260||
|||Program/erase parallelism x 64|-|100|200||
|tERASE|Sector (128 Kbytes) erase time|Program/erase parallelism x 8|-|2|4|s|
|||Program/erase parallelism x 16|-|1.8|3.6||
|||Program/erase parallelism x 32|-|1.1|2.2||
|tME|Mass erase time (1 Mbyte)|Program/erase parallelism x 8|-|13|26||
|||Program/erase parallelism x 16|-|8|16||
|||Program/erase parallelism x 32|-|6|12||
|||Program/erase parallelism x 64|-|5|10||
|Vprog|Programming voltage|Program parallelism x 8|1.62|-|3.6|V|
|||Program parallelism x 16|||||
|||Program parallelism x 32|||||
|||Program parallelism x 64|1.8|-|3.6||



1. Guaranteed by characterization results. 

2. The maximum programming time is measured after 10K erase operations. 

**Table 45. Flash memory endurance and data retention** 

|**Parameter**|**Conditions**|**Min(1)**|**Unit**|
|---|---|---|---|
|Endurance|TJ= –40 to +125 °C|10|kcycles|
|Data retention|1 kcycle at TA= 85 °C|30|Years|
||10 kcycles at TA= 55 °C|20||



DS13313 Rev 4 

145/257 

**STM32H723xE/G** 

**Electrical characteristics** 

1. Guaranteed by characterization results. 

## **6.3.13 EMC characteristics** 

Susceptibility tests are performed on a sample basis during device characterization. 

## **Functional EMS (electromagnetic susceptibility)** 

While a simple application is executed on the device (toggling 2 LEDs through I/O ports). the device is stressed by two electromagnetic events until a failure occurs. The failure is indicated by the LEDs: 

- **Electrostatic discharge (ESD)** (positive and negative) is applied to all device pins until a functional disturbance occurs. This test is compliant with the IEC 61000-4-2 standard. 

- **FTB** : A burst of fast transient voltage (positive and negative) is applied to VDD and VSS through a 100 pF capacitor, until a functional disturbance occurs. This test is compliant with the IEC 61000-4-4 standard. 

A device reset allows normal operations to be resumed. 

The test results are given in _Table 46_ . They are based on the EMS levels and classes defined in application note AN1709 “ _EMC design guide for STM8, STM32 and Legacy MCUs_ ”. 

**Table 46. EMS characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Level/**<br>**Class**|
|---|---|---|---|
|VFESD|Voltage limits to be applied on any I/O pin to induce<br>a functional disturbance|VDD= 3.3 V, TA= 25 °C,<br>LQFP176, conforming to<br>IEC 61000-4-2|3B|
|VFTB|Fast transient voltage burst limits to be applied<br>through 100 pF on VDDand VSSpins to induce a<br>functional disturbance|VDD= 3.3 V, TA= 25 °C,<br>LQFP176, conforming to<br>IEC 61000-4-4|5A|



As a consequence, it is recommended to add a serial resistor (1 kΏ) located as close as possible to the MCU to the pins exposed to noise (connected to tracks longer than 50 mm on PCB). 

## **Designing hardened software to avoid noise problems** 

EMC characterization and optimization are performed at component level with a typical application environment and simplified MCU software. It should be noted that good EMC performance is highly dependent on the user application and the software in particular. 

Therefore, it is recommended that the user applies EMC software optimization and prequalification tests in relation with the EMC level requested for his application. 

## **Software recommendations** 

The software flowchart must include the management of runaway conditions such as: 

- Corrupted program counter 

- Unexpected reset 

- Critical Data corruption (control registers...) 

146/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Prequalification trials** 

Most of the common failures (unexpected reset and program counter corruption) can be reproduced by manually forcing a low state on the NRST pin or the Oscillator pins for 1 second. 

To complete these trials, ESD stress can be applied directly on the device, over the range of specification values. When unexpected behavior is detected, the software can be hardened to prevent unrecoverable errors occurring (see application note AN1015 _“Software techniques for improving microcontrollers EMC performance”)._ 

## **Electromagnetic Interference (EMI)** 

The electromagnetic field emitted by the device are monitored while a simple application, executing EEMBC code, is running. This emission test is compliant with SAE IEC61967-2 standard, which specifies the test board and the pin loading. 

**Table 47. EMI characteristics for fHSE =  8 MHz and fCPU = 550 MHz** 

|**Symbol**<br>SEMI|**Parameter**|**Conditions**|**Monitored**<br>**frequency band**|**Max**|**Unit**|
|---|---|---|---|---|---|
||Peak<br>level(1)|VDD= 3.6 V, TA= 25 °C, LQFP176 package,<br>compliant with IEC61967-2|0.1 to 30 MHz|14|dBµV|
||||30 to 130 MHz|20||
||||130 MHz to 1 GHz|27||
||||1 GHz to 2 GHz|17||
||Level(2)||0.1 MHz to 2 GHz|2.5|-|



1. Refer to AN1709 “EMI radiated test” chapter. 

2. Refer to AN1709 “EMI level classification” chapter. 

## **6.3.14 Absolute maximum ratings (electrical sensitivity)** 

Based on three different tests (ESD, LU) using specific measurement methods, the device is stressed in order to determine its performance in terms of electrical sensitivity. 

## **Electrostatic discharge (ESD)** 

Electrostatic discharges (a positive then a negative pulse) are applied to the pins of each sample according to each pin combination. This test conforms to the ANSI/ESDA/JEDEC JS-001 and  ANSI/ESDA/JEDEC JS-002  standards. 

**Table 48. ESD absolute maximum ratings** 

|**Symbol**|**Ratings**|**Conditions**|**Packages**|**Class **|**Maximum**<br>**value(1)**|**Unit**|
|---|---|---|---|---|---|---|
|VESD(HBM)|Electrostatic discharge<br>voltage (human body model)|TA= 25 °C conforming to<br>ANSI/ESDA/JEDEC JS-001|<br>All packages|2|2000|V|
|VESD(CDM)|Electrostatic discharge<br>voltage (charge device<br>model)|TA= +25 °C conforming to<br>ANSI/ESDA/JEDEC JS-002|<br>All LQFP<br>packages<br>All BGA and<br>WLCSP packages|C1|250||
|||||C2a|500||



1. Guaranteed by characterization results. 

DS13313 Rev 4 

147/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Static latchup** 

Two complementary static tests are required on six parts to assess the latchup performance: 

- A supply overvoltage is applied to each power supply pin 

- A current injection is applied to each input, output and configurable I/O pin 

These tests are compliant with JESD78 IC latchup standard. 

## **Table 49. Electrical sensitivities** 

|**Symbol**|**Parameter**|**Conditions**|**Class**|
|---|---|---|---|
|LU|Static latchup class|Conforming to JESD78,<br>TJ= TJMax|II level A|



## **6.3.15 I/O current injection characteristics** 

As a general rule, a current injection to the I/O pins, due to external voltage below VSS or above VDD (for standard, 3.3 V-capable I/O pins) should be avoided during the normal product operation. However, in order to give an indication of the robustness of the microcontroller in cases when an abnormal injection accidentally happens, susceptibility tests are performed on a sample basis during the device characterization. 

## **Functional susceptibility to I/O current injection** 

While a simple application is executed on the device, the device is stressed by injecting current into the I/O pins programmed in floating input mode. While current is injected into the I/O pin, one at a time, the device is checked for functional failures. 

The failure is indicated by an out of range parameter: ADC error above a certain limit (higher than 5 LSB TUE), out of conventional limits of induced leakage current on adjacent pins (out of –5 µA/+0 µA range), or other functional failure (for example reset, oscillator frequency deviation). 

The following tables are the compilation of the SIC1/SIC2 and functional ESD results. 

Negative induced A negative induced leakage current is caused by negative injection and positive induced leakage current by positive injection. 

**Table 50. I/O current injection susceptibility[(1)]** 

|**Symbol**|**Description**|**Functional susceptibility**|**Functional susceptibility**|**Unit**|
|---|---|---|---|---|
|||**Negative**<br>**injection**|**Positive**<br>**injection**||
|IINJ|PA12, PE8|5|0|mA|
||PC4, PE12, PF15, PH0|0|NA||
||PA0, PA0_C, PA1, PA1_C, PC2, PC2_C, PC3, PC3_C, PA4,<br>PA5, PE7, PG1, PH4, PH5, BOOT0|0|0||
||All other I/Os|5|NA||



1. Guaranteed by characterization results. 

148/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.16 I/O port characteristics** 

## **General input/output characteristics** 

Unless otherwise specified, the parameters given in _Table 51: I/O static characteristics_ are derived from tests performed under the conditions summarized in _Table 12: General operating conditions_ . All I/Os are CMOS and TTL compliant (except for BOOT0). 

_Note: For information on GPIO configuration, refer to application note AN4899 “STM32 GPIO configuration for hardware settings and low-power consumption”, available from the ST website www.st.com._ 

## **Table 51. I/O static characteristics** 

|**Symbol**|**Parameter**|**Condition**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VIL|I/O input low level voltage<br>except BOOT0|1.62 V<VDD<3.6 V|-|-|0.3VDD<br>(1)|V|
||I/O input low level voltage<br>except BOOT0||-|-|0.4VDD−0.1<br>(2)||
||BOOT0 I/O input low level<br>voltage||-|-|0.19VDD+0.1<br>(2)||
|VIH|I/O input high level voltage<br>except BOOT0 and Pxy_C I/Os|1.62 V<VDD<3.6 V|0.7VDD<br>(1)|-|-|V|
||Pxy_C pin input high level<br>voltage||0.7VDD<br>(3)||||
||I/O input high level voltage<br>except BOOT0||0.47VDD+<br>0.25(2)|-|-||
||BOOT0 I/O input high level<br>voltage||0.17VDD+<br>0.6(2)|-|-||
|VHYS<br>(2)|TT_xx, FT_xxx and NRST I/O<br>input hysteresis|1.62 V< VDD<3.6 V|-|250|-|mV|
||BOOT0 I/O input hysteresis||-|200|-||
|Ilkg<br>(4)|FT_xx Input leakage current(2)|0< VIN≤ Max(VDDXXX)(9)|-|-|+/-250|nA|
|||Max(VDDXXX) < VIN≤ 5.5 V<br>(5)(6)(9)|-|-|1500||
||FT_u IO|0< VIN≤ Max(VDDXXX)(9)|-|-|+/- 350||
|||Max(VDDXXX) < VIN≤ 5.5 V<br>(5)(6)(9)|-|-|5000(7)||
||TT_xx Input leakage current|0< VIN≤ Max(VDDXXX)(9)|-|-|+/-250||
||VPP (BOOT0 alternate<br>function)|0< VIN≤ VDD|-|-|15||
|||VDD< VIN≤ 9 V|||35||
|RPU|Weak pull-up equivalent<br>resistor(8)|VIN=VSS|30|40|50|kΩ|
|RPD|Weak pull-down equivalent<br>resistor(8)|VIN=VDD<br>(9)|30|40|50||
|CIO|I/O pin capacitance|-|-|5|-|pF|



DS13313 Rev 4 

149/257 

**STM32H723xE/G** 

**Electrical characteristics** 

1. Compliant with CMOS requirements. 

2. Guaranteed by design. 

3. To use these I/Os in digital input mode, VDD must respect the following condition: 0.7 VDD < VDDA + 0.3 V. 

4. This parameter represents the pad leakage of the I/O itself. The total product pad leakage is provided by the following formula: ITotal_Ieak_max = 10 μA + [number of I/Os where VIN is applied on the pad] ₓ Ilkg(Max). 

5. All FT_xx IO except FT_lu, FT_u and PC3. 

6. VIN must be less than Max(VDDXXX) + 3.6 V. 

7. To sustain a voltage higher than MIN(VDD, VDDA, VDD33USB) +0.3 V, the internal pull-up and pull-down resistors must be disabled. 

8. The pull-up and pull-down resistors are designed with a true resistance in series with a switchable PMOS/NMOS. This PMOS/NMOS contribution to the series resistance is minimal (~10% order). 

9. Max(VDDXXX) is the maximum value of all the I/O supplies. 

All I/Os are CMOS and TTL compliant (no software configuration required). Their characteristics cover more than the strict CMOS-technology or TTL parameters. The coverage of these requirements for FT I/Os is shown in _Figure 17_ . 

## **Figure 17. VIL/VIH for all I/Os except BOOT0** 

**==> picture [405 x 263] intentionally omitted <==**

**----- Start of picture text -----**<br>
3<br>2.5<br>TLL requirement: VIHmin = 2 V<br>2<br>1.5<br>1<br>TLL requirement: VILmin = 0.8 V<br>0.5<br>0<br>1.6 1.8 2 2.2 2.4 2.6 2.8 3 3.2 3.4 3.6<br>MSv46121V3<br>=0.47VDD+0.25<br>Based on simulation VIHmin<br>=0.4VDD-0.1<br>ILmax<br>Based on simulation VCMOS requirement: VILmax=0.3VDD<br>=0.7VDD<br>CMOS requirement: VIHmin<br>Voltage<br>**----- End of picture text -----**<br>


150/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Output driving current** 

The GPIOs (general purpose input/outputs) can sink or source up to ±8 mA, and sink or source up to ±20 mA (with a relaxed VOL/VOH). 

In the user application, the number of I/O pins which can drive current must be limited to respect the absolute maximum rating specified in _Section 6.2_ . In particular: 

- The sum of the currents sourced by all the I/Os on VDD, plus the maximum Run consumption of the MCU sourced on VDD, cannot exceed the absolute maximum rating ΣIVDD (see _Table 10_ ). 

- The sum of the currents sunk by all the I/Os on VSS plus the maximum Run consumption of the MCU sunk on VSS cannot exceed the absolute maximum rating ΣIVSS (see _Table 10_ ). 

DS13313 Rev 4 

151/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Output voltage levels** 

Unless otherwise specified, the parameters given in _Table 52: Output voltage characteristics for all I/Os except PC13, PC14 and PC15_ and _Table 53: Output voltage characteristics for PC13, PC14 and PC15_ are derived from tests performed under ambient temperature and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ . All I/Os are CMOS and TTL compliant. 

**Table 52. Output voltage characteristics for all I/Os except PC13, PC14 and PC15[(1)]** 

|**Symbol**|**Parameter**|**Conditions(3)**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|VOL|Output low level voltage|CMOS port(2)<br>IIO= 8 mA<br>2.7 V ≤ VDD≤ 3.6 V|-|0.4|V|
|VOH|Output high level voltage|CMOS port(2)<br>IIO= −8 mA<br>2.7 V ≤ VDD≤ 3.6 V|VDD− 0.4|-||
|VOL<br>(3)|Output low level voltage|TTL port(2)<br>IIO= 8 mA<br>2.7 V ≤ VDD≤ 3.6 V|-|0.4||
|VOH<br>(3)|Output high level voltage|TTL port(2)<br>IIO= −8 mA<br>2.7 V ≤ VDD≤ 3.6 V|2.4|-||
|VOL<br>(3)|Output low level voltage|IIO= 20 mA<br>2.7 V ≤ VDD≤ 3.6 V|-|1.3||
|VOH<br>(3)|Output high level voltage|IIO= −20 mA<br>2.7 V ≤ VDD≤ 3.6 V|VDD− 1.3|-||
|VOL<br>(3)|Output low level voltage|IIO= 4 mA<br>1.62 V ≤ VDD≤ 3.6 V|-|0.4||
|VOH (3)|Output high level voltage|IIO= −4 mA<br>1.62 V ≤VDD< 3.6 V|VDD− 0.4|-||
|VOL<br>(3)|Output low level voltage for Pxy_C<br>pins|IIO= 1 mA<br>1.62 V ≤ VDD< 3.6 V|-|0.4||
|VOH<br>(3)|Output high level voltage for Pxy_C<br>pins(4)|IIO= 1 mA<br>1.62 V ≤ VDD< 3.6 V|Min(VDD− 0.4,<br>VDDA+ 0.3)|-||
|VOLFM+<br>(3)|Output low level voltage for an FTf<br>I/O pin in FM+ mode|IIO= 20 mA<br>2.3 V ≤ VDD≤ 3.6 V|-|0.4||
|||IIO= 10 mA<br>1.62 V ≤ VDD≤ 3.6 V|-|0.4||



1. The IIO current sourced or sunk by the device must always respect the absolute maximum rating specified in _Table 9: Voltage characteristics_ , and the sum of the currents sourced or sunk by all the I/Os (I/O ports and control pins) must always respect the absolute maximum ratings ΣIIO. 

2. TTL and CMOS outputs are compatible with JEDEC standards JESD36 and JESD52. 

3. Guaranteed by design. 

4. If VDDA + 0.3V < VDD - 0.4 V, an injection current from VDD to VDDA can be observed that can perturb the analog peripherals. 

152/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 53. Output voltage characteristics for PC13, PC14 and PC15(1)** 

|**Symbol**|**Parameter**|**Conditions(3)**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|VOL|Output low level voltage|CMOS port(2)<br>IIO= 3 mA<br>2.7 V≤ VDD≤3.6 V|-|0.4|V|
|VOH|Output high level voltage|CMOS port(2)<br>IIO= −3 mA<br>2.7 V≤ VDD≤3.6 V|VDD−0.4|-||
|VOL<br>(3)|Output low level voltage|TTL port(2)<br>IIO= 3 mA<br>2.7 V≤ VDD≤3.6 V|-|0.4||
|VOH<br>(2)|Output high level voltage|TTL port(2)<br>IIO= −3 mA<br>2.7 V≤ VDD≤3.6 V|2.4|-||
|VOL<br>(2)|Output low level voltage|IIO= 1.5 mA<br>1.62 V≤ VDD≤3.6 V|-|0.4||
|VOH<br>(2)|Output high level voltage|IIO= −1.5 mA<br>1.62 V≤ VDD≤3.6 V|VDD−0.4|-||



1. The IIO current sourced or sunk by the device must always respect the absolute maximum rating specified in _Table 9: Voltage characteristics_ , and the sum of the currents sourced or sunk by all the I/Os (I/O ports and control pins) must always respect the absolute maximum ratings ΣIIO. 

2. TTL and CMOS outputs are compatible with JEDEC standards JESD36 and JESD52. 

3. Guaranteed by design. 

DS13313 Rev 4 

153/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Output buffer timing characteristics (HSLV option disabled)** 

The HSLV bit of SYSCFG_CCCSR register can be used to optimize the I/O speed when the product voltage is below 2.7 V. 

**Table 54. Output timing characteristics (HSLV OFF)[(1)]** 

|**Speed**|**Symbol**|**Parameter**|**conditions**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|00|Fmax<br>(2)|Maximum frequency|C=50 pF, 2.7 V≤ VDD≤3.6 V|-|12|MHz|
||||C=50 pF, 1.62 V≤VDD≤2.7 V|-|3||
||||C=30 pF, 2.7 V≤VDD≤3.6 V|-|12||
||||C=30 pF, 1.62 V≤VDD≤2.7 V|-|3||
||||C=10 pF, 2.7 V≤VDD≤3.6 V|-|16||
||||C=10 pF, 1.62 V≤VDD≤2.7 V|-|4||
||tr/tf<br>(3)|Output high to low level<br>fall time and output low<br>to high level rise time|C=50 pF, 2.7 V≤ VDD≤3.6 V|-|16.6|ns|
||||C=50 pF, 1.62 V≤VDD≤2.7 V|-|33.3||
||||C=30 pF, 2.7 V≤VDD≤3.6 V|-|13.3||
||||C=30 pF, 1.62 V≤VDD≤2.7 V|-|25||
||||C=10 pF, 2.7 V≤VDD≤3.6 V|-|10||
||||C=10 pF, 1.62 V≤VDD≤2.7 V|-|20||
|01|Fmax<br>(2)|Maximum frequency|C=50 pF, 2.7 V≤ VDD≤3.6 V|-|60|MHz|
||||C=50 pF, 1.62 V≤VDD≤2.7 V|-|15||
||||C=30 pF, 2.7 V≤VDD≤3.6 V|-|80||
||||C=30 pF, 1.62 V≤VDD≤2.7 V|-|15||
||||C=10 pF, 2.7 V≤VDD≤3.6 V|-|110||
||||C=10 pF, 1.62 V≤VDD≤2.7 V|-|20||
||tr/tf<br>(3)|Output high to low level<br>fall time and output low<br>to high level rise time|C=50 pF, 2.7 V≤ VDD≤3.6 V|-|5.2|ns|
||||C=50 pF, 1.62 V≤VDD≤2.7 V|-|10||
||||C=30 pF, 2.7 V≤VDD≤3.6 V|-|4.2||
||||C=30 pF, 1.62 V≤VDD≤2.7 V|-|7.5||
||||C=10 pF, 2.7 V≤VDD≤3.6 V|-|2.8||
||||C=10 pF, 1.62 V≤VDD≤2.7 V|-|5.2||



154/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 54. Output timing characteristics (HSLV OFF)[(1)] (continued)** 

|**Speed**|**Symbol**|**Parameter**|**conditions**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|10|Fmax<br>(2)|Maximum frequency|C=50 pF, 2.7 V≤VDD≤3.6 V(4)|-|85|MHz|
||||C=50 pF, 1.62 V≤VDD≤2.7 V(4)|-|35||
||||C=30 pF, 2.7 V≤VDD≤3.6 V(4)|-|110||
||||C=30 pF, 1.62 V≤VDD≤2.7 V(4)|-|40||
||||C=10 pF, 2.7 V≤VDD≤3.6 V(4)|-|166||
||||C=10 pF, 1.62 V≤VDD≤2.7 V(4)|-|100||
||tr/tf<br>(3)|Output high to low level<br>fall time and output low<br>to high level rise time|C=50 pF, 2.7 V≤VDD≤3.6 V(4)|-|3.8|ns|
||||C=50 pF, 1.62 V≤VDD≤2.7 V(4)|-|6.9||
||||C=30 pF, 2.7 V≤VDD≤3.6 V(4)|-|2.8||
||||C=30 pF, 1.62 V≤VDD≤2.7 V(4)|-|5.2||
||||C=10 pF, 2.7 V≤VDD≤3.6 V(4)|-|1.8||
||||C=10 pF, 1.62 V≤VDD≤2.7 Vv|-|3.3||
|11|Fmax<br>(2)|Maximum frequency|C=50 pF, 2.7 V≤VDD≤3.6 Vv|-|100|MHz|
||||C=50 pF, 1.62 V≤VDD≤2.7 V(4)|-|50||
||||C=30 pF, 2.7 V≤VDD≤3.6 Vv|-|133||
||||C=30 pF, 1.62 V≤VDD≤2.7 V(4)|-|66||
||||C=10 pF, 2.7 V≤VDD≤3.6 V(4)|-|220||
||||C=10 pF, 1.62 V≤VDD≤2.7 V(4)|-|85||
||tr/tf<br>(3)|Output high to low level<br>fall time and output low<br>to high level rise time|C=50 pF, 2.7 V≤VDD≤3.6 V(4)|-|3.3|ns|
||||C=50 pF, 1.62 V≤VDD≤2.7 V(4)|-|6.6||
||||C=30 pF, 2.7 V≤VDD≤3.6 V(4)|-|2.4||
||||C=30 pF, 1.62 V≤VDD≤2.7 V(4)|-|4.5||
||||C=10 pF, 2.7 V≤VDD≤3.6 V(4)|-|1.5||
||||C=10 pF, 1.62 V≤VDD≤2.7 V(4)|-|2.7||



1. Guaranteed by design. 

2. The maximum frequency is achieved with a duty cycle of 45 to 55 %, when loaded by the specified capacitance. 

3. The fall and rise times are defined between 90% and 10% and between 10% and 90% of the output waveform, respectively. 

4. Compensation system enabled. 

DS13313 Rev 4 

155/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Output buffer timing characteristics (HSLV option enabled)** 

**Table 55. Output timing characteristics (HSLV ON)[(1)]** 

|**Speed**|**Symbol**|**Parameter**|**conditions**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|00|Fmax<br>(2)|Maximum frequency|C=50 pF, 1.62 V≤VDD≤2.7 V|-|10|MHz|
||||C=30 pF, 1.62 V≤VDD≤2.7 V|-|10||
||||C=10 pF, 1.62 V≤VDD≤2.7 V|-|10||
||tr/tf<br>(3)|Output high to low level<br>fall time and output low<br>to high level rise time|C=50 pF, 1.62 V≤VDD≤2.7 V|-|11|ns|
||||C=30 pF, 1.62 V≤VDD≤2.7 V|-|9||
||||C=10 pF, 1.62 V≤VDD≤2.7 V|-|6.6||
|01|Fmax<br>(2)|Maximum frequency|C=50 pF, 1.62 V≤VDD≤2.7 V|-|50|MHz|
||||C=30 pF, 1.62 V≤VDD≤2.7 V|-|58||
||||C=10 pF, 1.62 V≤VDD≤2.7 V|-|66||
||tr/tf<br>(3)|Output high to low level<br>fall time and output low<br>to high level rise time|C=50 pF, 1.62 V≤VDD≤2.7 V|-|6.6|ns|
||||C=30 pF, 1.62 V≤VDD≤2.7 V|-|4.8||
||||C=10 pF, 1.62 V≤VDD≤2.7 V|-|3||
|10|Fmax<br>(2)|Maximum frequency|C=50 pF, 1.62 V≤VDD≤2.7 V(4)|-|55|MHz|
||||C=30 pF, 1.62 V≤VDD≤2.7 V(4)|-|80||
||||C=10 pF, 1.62 V≤VDD≤2.7 V(4)|-|133||
||tr/tf<br>(3)|Output high to low level<br>fall time and output low<br>to high level rise time|C=50 pF, 1.62 V≤VDD≤2.7 V(4)|-|5.8|ns|
||||C=30 pF, 1.62 V≤VDD≤2.7 V(4)|-|4||
||||C=10 pF, 1.62 V≤VDD≤2.7 V(4)|-|2.4||
|11|Fmax<br>(2)|Maximum frequency|C=50 pF, 1.62 V≤VDD≤2.7 V(4)|-|60|MHz|
||||C=30 pF, 1.62 V≤VDD≤2.7 V(4)|-|90||
||||C=10 pF, 1.62 V≤VDD≤2.7 V(4)|-|175||
||tr/tf<br>(3)|Output high to low level<br>fall time and output low<br>to high level rise time|C=50 pF, 1.62 V≤VDD≤2.7 V(4)|-|5.3|ns|
||||C=30 pF, 1.62 V≤VDD≤2.7 V(4)|-|3.6||
||||C=10 pF, 1.62 V≤VDD≤2.7 V(4)|-|1.9||



1. Guaranteed by design. 

2. The maximum frequency is achieved with a duty cycle of 45 to 55 %, when loaded by the specified capacitance. 

3. The fall and rise times are defined between 90% and 10% and between 10% and 90% of the output waveform, respectively. 

4. Compensation system enabled. 

156/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Analog switch between ports Pxy_C and Pxy** 

PA0_C, PA1_C, PC2_C and PC3_C can be connected internally to PA0, PA1, PC2 and PC3, respectively (refer to SYSCFG_PMCR register in RM0468 reference manual). The switch is controlled by VDDSWITCH voltage level. It is defined through BOOSTVDDSEL bit of SYSCFG_PMCR. If the switch is closed the switch characteristics are given in the table below. 

**Table 56. Pxy_C and Pxy analog switch characteristics** 

|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|Switch<br>impedance|Switch control boosted||-|-|315|Ω|
||Switch control<br>not boosted|VDDSWITCH> 2.7 V|-|-|315||
|||VDDSWITCH> 2.4 V|-|-|335||
|||VDDSWITCH> 2.0 V|-|-|390||
|||VDDSWITCH> 1.8 V|-|-|445||
|||VDDSWITCH> 1.62 V|-|-|550||



## **6.3.17 NRST pin characteristics** 

The NRST pin input driver uses CMOS technology. It is connected to a permanent pull-up resistor, RPU (see _Table 51: I/O static characteristics_ ). 

Unless otherwise specified, the parameters given in _Table 57_ are derived from tests performed under the ambient temperature and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ . 

**Table 57. NRST pin characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|RPU<br>(2)|Weak pull-up equivalent<br>resistor(1)|VIN= VSS|30|40|50|㏀|
|VF(NRST)<br>(2)|NRST Input filtered pulse|1.71 V < VDD< 3.6 V|-|-|50|ns|
|VNF(NRST)<br>(2)|NRST Input not filtered pulse|1.71 V < VDD< 3.6 V|350|-|-||
|||1.62 V < VDD< 3.6 V|1000|-|-||



1. The pull-up is designed with a true resistance in series with a switchable PMOS. This PMOS contribution to the series resistance must be minimum (~10% order). 

2. Guaranteed by design. 

DS13313 Rev 4 

157/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 18. Recommended NRST pin protection** 

**==> picture [364 x 124] intentionally omitted <==**

**----- Start of picture text -----**<br>
VDD<br>External<br>reset circuit [(1)]<br>NRST [(2)] RPU Internal Reset<br>Filter<br>0.1 μF<br>STM32<br>ai14132d<br>**----- End of picture text -----**<br>


1. The reset network protects the device against parasitic resets. 

2. The user must ensure that the level on the NRST pin can go below the VIL(NRST) max level specified in _Table 51_ . Otherwise the reset is not taken into account by the device. 

## **6.3.18 FMC characteristics** 

Unless otherwise specified, the parameters given in _Table 58_ to _Table 71_ for the FMC interface are derived from tests performed under the ambient temperature, fHCLK frequency and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- HSLV activated when VDD ≤ 2.7 V 

- VOS level set to VOS0. 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output alternate function characteristics. 

## **Asynchronous waveforms and timings** 

_Figure 19_ through _Figure 21_ represent asynchronous waveforms and _Table 58_ through _Table 65_ provide the corresponding timings. The results shown in these tables are obtained with the following FMC configuration: 

- AddressSetupTime = 0x1 

- AddressHoldTime = 0x1 

- DataSetupTime = 0x1 (except for asynchronous NWAIT mode , DataSetupTime = 0x5) 

- BusTurnAroundDuration = 0x0 

- Capacitive load CL = 30 pF 

In all timing tables, the TKERCK is the fmc_ker_ck clock period. 

158/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 58. Asynchronous non-multiplexed SRAM/PSRAM/NOR read timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NE)|FMC_NE low time|3Tfmc_ker_ck–1|3Tfmc_ker_ck+1|ns|
|tv(NOE_NE)|FMC_NEx low to FMC_NOE low|0|0.5||
|tw(NOE)|FMC_NOE low time|2Tfmc_ker_ck–1|2Tfmc_ker_ck+1||
|th(NE_NOE)|FMC_NOE high to FMC_NE high<br>hold time|Tfmc_ker_ck|-||
|tv(A_NE)|FMC_NEx low to FMC_A valid|-|0.5||
|th(A_NOE)|Address hold time after<br>FMC_NOE high|2Tfmc_ker_ck|-||
|tsu(Data_NE)|Data to FMC_NEx high setup<br>time|Tfmc_ker_ck+14|-||
|tsu(Data_NOE)|Data to FMC_NOEx high setup<br>time|13|-||
|th(Data_NOE)|Data hold time after FMC_NOE<br>high|0|-||
|th(Data_NE)|Data hold time after FMC_NEx<br>high|0|-||
|tv(NADV_NE)|FMC_NEx low to FMC_NADV low|-|4||
|tw(NADV)|FMC_NADV low time|-|Tfmc_ker_ck+1||



1. Guaranteed by characterization results. 

**Table 59. Asynchronous non-multiplexed SRAM/PSRAM/NOR read-NWAIT timings[(1)(2)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NE)|FMC_NE low time|7Tfmc_ker_ck–1|7Tfmc_ker_ck+1|ns|
|tw(NOE)|FMC_NOE low time|5Tfmc_ker_ck–1|5Tfmc_ker_ck+1||
|tw(NWAIT)|FMC_NWAIT low time|Tfmc_ker_ck– 0.5|-||
|tsu(NWAIT_NE)|FMC_NWAIT valid before FMC_NEx<br>high|4Tfmc_ker_ck+9|-||
|th(NE_NWAIT)|FMC_NEx hold time after<br>FMC_NWAIT invalid|3Tfmc_ker_ck+12|-||



1. Guaranteed by characterization results. 

2. NWAIT pulse width is equal to 1 fmc_ker_ck cycle. 

DS13313 Rev 4 

159/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 19. Asynchronous non-multiplexed SRAM/PSRAM/NOR read waveforms** 

**==> picture [381 x 358] intentionally omitted <==**

**----- Start of picture text -----**<br>
tw(NE)<br>FMC_NE<br>tv(NOE_NE) t w(NOE) t h(NE_NOE)<br>FMC_NOE<br>FMC_NWE<br>tv(A_NE) t h(A_NOE)<br>FMC_A[25:0] Address<br>tv(BL_NE) t h(BL_NOE)<br>FMC_NBL[1:0]<br>t h(Data_NE)<br>tsu(Data_NOE) th(Data_NOE)<br>tsu(Data_NE)<br>FMC_D[15:0] Data<br>t v(NADV_NE)<br>tw(NADV)<br>FMC_NADV (1)<br>FMC_NWAIT<br>th(NE_NWAIT)<br>tsu(NWAIT_NE)<br>MS32753V1<br>**----- End of picture text -----**<br>


1. Mode 2/B, C and D only. In Mode 1, FMC_NADV is not used. 

160/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 60. Asynchronous non-multiplexed SRAM/PSRAM/NOR write timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NE)|FMC_NE low time|3Tfmc_ker_ck–1|3Tfmc_ker_ck+ 1|ns|
|tv(NWE_NE)|FMC_NEx low to FMC_NWE low|Tfmc_ker_ck–1|Tfmc_ker_ck||
|tw(NWE)|FMC_NWE low time|Tfmc_ker_ck–0.5|Tfmc_ker_ck+0.5||
|th(NE_NWE)|FMC_NWE high to FMC_NE high<br>hold time|Tfmc_ker_ck|-||
|tv(A_NE)|FMC_NEx low to FMC_A valid|-|1||
|th(A_NWE)|Address hold time after FMC_NWE<br>high|Tfmc_ker_ck–0.5|-||
|tv(BL_NE)|FMC_NEx low to FMC_BL valid|-|0.5||
|th(BL_NWE)|FMC_BL hold time after FMC_NWE<br>high|Tfmc_ker_ck–0.5|-||
|tv(Data_NE)|Data to FMC_NEx low to Data valid|-|Tfmc_ker_ck+ 2||
|th(Data_NWE)|Data hold time after FMC_NWE high|Tfmc_ker_ck|-||
|tv(NADV_NE)|FMC_NEx low to FMC_NADV low|-|5||
|tw(NADV)|FMC_NADV low time|-|Tfmc_ker_ck+ 1||



1. Guaranteed by characterization results. 

**Table 61. Asynchronous non-multiplexed SRAM/PSRAM/NOR write-NWAIT timings[(1)(2)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NE)|FMC_NE low time|8Tfmc_ker_ck–1|8Tfmc_ker_ck+1|ns|
|tw(NWE)|FMC_NWE low time|6Tfmc_ker_ck–1|6Tfmc_ker_ck+1||
|tsu(NWAIT_NE)|FMC_NWAIT valid before FMC_NEx<br>high|5Tfmc_ker_ck+13|-||
|th(NE_NWAIT)|FMC_NEx hold time after<br>FMC_NWAIT invalid|4Tfmc_ker_ck+12|-||



1. Guaranteed by characterization results. 

2. NWAIT pulse width is equal to 1 fmc_ker_ck cycle. 

DS13313 Rev 4 

161/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 20. Asynchronous non-multiplexed SRAM/PSRAM/NOR write waveforms** 

**==> picture [374 x 317] intentionally omitted <==**

**----- Start of picture text -----**<br>
tw(NE)<br>FMC_NEx<br>FMC_NOE<br>tv(NWE_NE ) tw(NWE ) th(NE_NWE)<br>FMC_NWE<br>tv(A_NE) th(A_NWE )<br>FMC_A[25:0] Address<br>tv(BL_NE) th(BL_NWE )<br>FMC_NBL[1:0] NBL<br>tv(Data_NE ) th(Data_NWE )<br>FMC_D[15:0] Data<br>tv(NADV_NE)<br>tw(NADV)<br>FMC_NADV [(1)]<br>FMC_NWAIT<br>th(NE_NWAIT)<br>tsu(NWAIT_NE)<br>MS32754V1<br>**----- End of picture text -----**<br>


1. Mode 2/B, C and D only. In Mode 1, FMC_NADV is not used. 

162/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 62. Asynchronous multiplexed PSRAM/NOR read timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NE)|FMC_NE low time|4Tfmc_ker_ck–1|4Tfmc_ker_ck+1|ns|
|tv(NOE_NE)|FMC_NEx low to FMC_NOE low|2Tfmc_ker_ck|2Tfmc_ker_ck<br>+0.5||
|ttw(NOE)|FMC_NOE low time|Tfmc_ker_ck–1|Tfmc_ker_ck+1||
|th(NE_NOE)|FMC_NOE high to FMC_NE high hold<br>time|Tfmc_ker_ck|-||
|tv(A_NE)|FMC_NEx low to FMC_A valid|-|0.5||
|tv(NADV_NE)|FMC_NEx low to FMC_NADV low|0|4.0||
|tw(NADV)|FMC_NADV low time|Tfmc_ker_ck–0.5|Tfmc_ker_ck+1||
|th(AD_NADV)|FMC_AD(address) valid hold time<br>after FMC_NADV high)|Tfmc_ker_ckk–4|-||
|th(A_NOE)|Address hold time after FMC_NOE<br>high|Tfmc_ker_ck–0.5|-||
|tsu(Data_NE)|Data to FMC_NEx high setup time|Tfmc_ker_ck+14|-||
|tsu(Data_NOE)|Data to FMC_NOE high setup time|13|-||
|th(Data_NE)|Data hold time after FMC_NEx high|0|-||
|th(Data_NOE)|Data hold time after FMC_NOE high|0|-||



1. Guaranteed by characterization results. 

**Table 63. Asynchronous multiplexed PSRAM/NOR read-NWAIT timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NE)|FMC_NE low time|8Tfmc_ker_ck–1|8Tfmc_ker_ck+1|ns|
|tw(NOE)|FMC_NWE low time|5Tfmc_ker_ck–1|5Tfmc_ker_ck+1||
|tsu(NWAIT_NE)|FMC_NWAIT valid before<br>FMC_NEx high|4Tfmc_ker_ck+9|-||
|th(NE_NWAIT)|FMC_NEx hold time after<br>FMC_NWAIT invalid|3Tfmc_ker_ck+12|-||



1. Guaranteed by characterization results. 

DS13313 Rev 4 

163/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 21. Asynchronous multiplexed PSRAM/NOR read waveforms** 

**==> picture [358 x 357] intentionally omitted <==**

**----- Start of picture text -----**<br>
tw(NE )<br>FMC_ NE<br>tv(NOE_NE) th(NE_NOE)<br>FMC_NOE<br>tw(NOE)<br>FMC_NWE<br>tv(A_NE) th(A_NOE)<br>FMC_ A[25:16] Address<br>tv(BL_NE) th(BL_NOE)<br>FMC_ NBL[1:0] NBL<br>th(Data_NE)<br>tsu(Data_ NE)<br>tv(A_NE) tsu(Data_N OE) th(Data_NOE)<br>FMC_ AD[15:0] Address Data<br>tv(NADV_NE) th(AD_NADV)<br>tw(NADV)<br>FMC_NADV<br>FMC_NWAIT<br>th(NE_NWAIT)<br>tsu(NWAIT_NE )<br>MS32755V1<br>**----- End of picture text -----**<br>


164/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 64. Asynchronous multiplexed PSRAM/NOR write timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NE)|FMC_NE low time|4Tfmc_ker_ck–1|4Tfmc_ker_ck|ns|
|tv(NWE_NE)|FMC_NEx low to FMC_NWE low|Tfmc_ker_ck–1|Tfmc_ker_ck+0.5||
|tw(NWE)|FMC_NWE low time|2Tfmc_ker_ck–0.5|2Tfmc_ker_ck+0.5||
|th(NE_NWE)|FMC_NWE high to FMC_NE high hold<br>time|Tfmc_ker_ck–0.5|-||
|tv(A_NE)|FMC_NEx low to FMC_A valid|-|1||
|tv(NADV_NE)|FMC_NEx low to FMC_NADV low|0|5.0||
|tw(NADV)|FMC_NADV low time|Tfmc_ker_ck–0.5|Tfmc_ker_ck+ 1||
|th(AD_NADV)|FMC_AD(adress) valid hold time after<br>FMC_NADV high)|Tfmc_ker_ck–4.5|-||
|th(A_NWE)|Address hold time after FMC_NWE<br>high|Tfmc_ker_ck– 0.5|-||
|th(BL_NWE)|FMC_BL hold time after FMC_NWE<br>high|Tfmc_ker_ck– 0.5|-||
|tv(BL_NE)|FMC_NEx low to FMC_BL valid|-|0.5||
|tv(Data_NADV)|FMC_NADV high to Data valid|-|Tfmc_ker_ck+2||
|th(Data_NWE)|Data hold time after FMC_NWE high|Tfmc_ker_ck|-||



1. Guaranteed by characterization results. 

**Table 65. Asynchronous multiplexed PSRAM/NOR write-NWAIT timings[(1)(2)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NE)|FMC_NE low time|9Tfmc_ker_ck–1|9Tfmc_ker_ck|ns|
|tw(NWE)|FMC_NWE low time|7Tfmc_ker_ck–0.5|7Tfmc_ker_ck+0.5||
|tsu(NWAIT_NE)|FMC_NWAIT valid before FMC_NEx<br>high|5Tfmc_ker_ck+9|-||
|th(NE_NWAIT)|FMC_NEx hold time after<br>FMC_NWAIT invalid|4Tfmc_ker_ck+12|-||



1. Guaranteed by characterization results. 

2. NWAIT pulse width is equal to 1 fmc_ker_ck cycle. 

DS13313 Rev 4 

165/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Synchronous waveforms and timings** 

_Figure 24_ through _Figure 23_ represent synchronous waveforms and _Table 68_ through _Table 67_ provide the corresponding timings. The results shown in these tables are obtained with the following FMC configuration: 

- BurstAccessMode = FMC_BurstAccessMode_Enable 

- MemoryType = FMC_MemoryType_CRAM 

- WriteBurst = FMC_WriteBurst_Enable 

- CLKDivision = 1 

- DataLatency = 1 for NOR flash, DataLatency = 0 for PSRAM, CL = 30 pF 

In all the timing tables, the Tfmc_ker_ck is the fmc_ker_ck clock period, with the following FMC_CLK maximum values: 

- For 2.7 V<VDD<3.6 V: maximum FMC_CLK = 137 MHz at CL = 20 pF 

- For 1.8 V<VDD<1.9 V: maximum FMC_CLK = 100 MHz at CL = 20 pF 

- For 1.62 V<VDD<1.8 V: maximumFMC_CLK = 88 MHz at CL = 15 pF 

**Table 66. Synchronous non-multiplexed NOR/PSRAM read timings[(1)]** 

|**Symbol**|**Parameter**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|tw(CLK)|FMC_CLK period||2Tfmc_ker_ck–0.5|-|ns|
|t(CLKL-NExL)|FMC_CLK low to FMC_NEx low (x=0..2)||-|3||
|td(CLKH-NExH)|FMC_CLK high to FMC_NEx high (x= 0…2)||Tfmc_ker_ck+1.5|-||
|td(CLKL-NADVL)|FMC_CLK low to<br>FMC_NADV low|1.62 V <VDD< 3.6 V|-|5.5||
|||2.7 V <VDD< 3.6 V||2.0||
|td(CLKL-NADVH)|FMC_CLK low to<br>FMC_NADV high|1.62 V <VDD< 3.6 V|1|-||
|||2.7 V <VDD< 3.6 V||-||
|td(CLKL-AV)|FMC_CLK low to FMC_Ax valid (x=16…25)||-|3||
|td(CLKH-AIV)|FMC_CLK high to FMC_Ax invalid (x=16…25)||Tfmc_ker_ck|-||
|td(CLKL-NOEL)|FMC_CLK ow to FMC_NOE low||-|2.5||
|td(CLKH-NOEH)|FMC_CLK high to FMC_NOE high||Tfmc_ker_ck+1|-||
|tsu(DV-CLKH)|FMC_D[15:0] valid data before FMC_CLK high||3|-||
|th(CLKH-DV)|FMC_D[15:0] valid data after FMC_CLK high||0|-||
|t(NWAIT-CLKH)|FMC_NWAIT valid before FMC_CLK high||3|-||
|th(CLKH-NWAIT)|FMC_NWAIT valid after FMC_CLK high||2.5|-||



1. Guaranteed by characterization results. 

166/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 22. Synchronous non-multiplexed NOR/PSRAM read timings** 

**==> picture [405 x 338] intentionally omitted <==**

**----- Start of picture text -----**<br>
tw(CLK) tw(CLK)<br>FMC_CLK<br>td(CLKL-NExL) td(CLKH-NExH)<br>Data latency = 0<br>FMC_NEx<br>td(CLKL-NADV L) td(CLKL-NADVH)<br>FMC_NADV<br>td(CLKL-AV) td(CLKH-AIV)<br>FMC_A[25:0]<br>td(CLKL-NOEL) td(CLKH-NOEH)<br>FMC_NOE<br>tsu(DV-CLKH) t h(CLKH-DV)<br>tsu(DV-CLKH) th(CLKH-DV)<br>FMC_D[15:0] D1 D2<br>tsu(NWAITV-CLKH) th(CLKH-NWAITV)<br>FMC_NWAIT<br>(WAITCFG = 1b,<br>WAITPOL + 0b)<br>tsu(NWAITV-CLKH) t h(CLKH-NWAITV)<br>FMC_NWAIT<br>(WAITCFG = 0b,<br>WAITPOL + 0b)<br>tsu(NWAITV-CLKH) th(CLKH-NWAITV)<br>MS32759V1<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

167/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 67. Synchronous non-multiplexed PSRAM write timings[(1)]** 

|**Symbol**|**Parameter**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|t(CLK)|FMC_CLK period||2Tfmc_ker_ck–0.5|-|ns|
|td(CLKL-NExL)|FMC_CLK low to FMC_NEx low (x=0..2)||-|3||
|t(CLKH-NExH)|FMC_CLK high to FMC_NEx high (x= 0…2)||Tfmc_ker_ck+1.5|-||
|td(CLKL-NADVL)|FMC_CLK low to<br>FMC_NADV low|1.62 V <VDD< 3.6 V|-|5.5||
|||2.7 V <VDD< 3.6 V||2||
|td(CLKL-NADVH)|FMC_CLK low to<br>FMC_NADV high|1.62 V <VDD< 3.6 V|1|-||
|||2.7 V <VDD< 3.6 V||-||
|td(CLKL-AV)|FMC_CLK low to FMC_Ax valid (x=16…25)||-|3||
|td(CLKH-AIV)|FMC_CLK high to FMC_Ax invalid (x=16…25)||Tfmc_ker_ck|-||
|td(CLKL-NWEL)|FMC_CLK low to FMC_NWE low||-|2.5||
|td(CLKH-NWEH)|FMC_CLK high to FMC_NWE high||Tfmc_ker_ck+1|-||
|td(CLKL-Data)|FMC_D[15:0] valid data after FMC_CLK low||-|3.5||
|td(CLKL-NBLL)|FMC_CLK low to FMC_NBL low||-|2||
|td(CLKH-NBLH)|FMC_CLK high to FMC_NBL high||Tfmc_ker_ck+0.5|-||
|tsu(NWAIT-<br>CLKH)|FMC_NWAIT valid before FMC_CLK high||3|-||
|th(CLKH-NWAIT)|FMC_NWAIT valid after FMC_CLK high||2.5|-||



1. Guaranteed by characterization results. 

168/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**==> picture [405 x 338] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 23. Synchronous non-multiplexed PSRAM write timings<br>tw(CLK) tw(CLK)<br>FMC_CLK<br>td(CLKL-NExL) td(CLKH-NExH)<br>Data latency = 0<br>FMC_NEx<br>td(CLKL-NADV L) td(CLKL-NADVH)<br>FMC_NADV<br>td(CLKH-AIV)<br>td(CLKL-AV)<br>FMC_A[25:0]<br>td(CLKL-NWEL) td(CLKH-NWEH)<br>FMC_NWE<br>td(CLKL-Data ) td(CLKL-Data)<br>FMC_D[15:0] D1 D2<br>FMC_NWAIT<br>(WAITCFG = 0b, WAITPOL + 0b) tsu(NWAITV-CLKH ) td(CLKH-NBLH )<br>th(CLKH-NWAITV)<br>FMC_NBL<br>MS32760V1<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

169/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 68. Synchronous multiplexed NOR/PSRAM read timings[(1)]** 

|**Symbol**|**Parameter**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|tw(CLK)|FMC_CLK period||2Tfmc_ker_ck–0.5|-|ns|
|td(CLKL-NExL)|FMC_CLK low to FMC_NEx low (x=0..2)||-|3||
|td(CLKH_NExH)|FMC_CLK high to FMC_NEx high (x= 0…2)||Tfmc_ker_ck+1.5|-||
|td(CLKL-NADVL)|FMC_CLK low to<br>FMC_NADV low|1.62 V <VDD< 3.6 V|-|5.5||
|||2.7 V <VDD< 3.6 V||2||
|td(CLKL-NADVH)|FMC_CLK low to<br>FMC_NADV high|1.62 V <VDD< 3.6 V|1|-||
|||2.7 V <VDD< 3.6 V||-||
|td(CLKL-AV)|FMC_CLK low to FMC_Ax valid (x=16…25)||-|3||
|td(CLKH-AIV)|FMC_CLK high to FMC_Ax invalid (x=16…25)||Tfmc_ker_ck|-||
|td(CLKL-NOEL)|FMC_CLK low to FMC_NOE low||-|2.5||
|td(CLKH-NOEH)|FMC_CLK high to FMC_NOE high||Tfmc_ker_ck+1|-||
|td(CLKL-ADV)|FMC_CLK low to FMC_AD[15:0] valid||-|3||
|td(CLKL-ADIV)|FMC_CLK low to FMC_AD[15:0] invalid||0|-||
|tsu(ADV-CLKH)|FMC_A/D[15:0] valid data before FMC_CLK high||3|-||
|th(CLKH-ADV)|FMC_A/D[15:0] valid data after FMC_CLK high||0|-||
|tsu(NWAIT-<br>CLKH)|FMC_NWAIT valid before FMC_CLK high||3|-||
|th(CLKH-NWAIT)|FMC_NWAIT valid after FMC_CLK high||2.5|-||



1. Guaranteed by characterization results. 

170/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 24. Synchronous multiplexed NOR/PSRAM read timings** 

**==> picture [395 x 344] intentionally omitted <==**

**----- Start of picture text -----**<br>
tw(CLK) tw(CLK) BUSTURN = 0<br>FMC_CLK<br>Data latency = 0<br>td(CLKL-NExL) td(CLKH-NExH )<br>FMC_NEx<br>td(CLKL-NADVL ) td(CLKL-NADVH)<br>FMC_NADV<br>td(CLKL-AV) td(CLKH-AIV)<br>FMC_A[25:16]<br>td(CLKL-NOEL) td(CLKH-NOEH)<br>FMC_NOE<br>td(CLKL-ADIV) t h(CLKH-ADV)<br>td(CLKL-ADV) tsu(ADV-CLKH ) tsu(ADV-CLK H) th(CLKH-ADV)<br>FMC_AD[15:0] AD[15:0] D1 D2<br>tsu(NWAITV-CLKH ) th(CLKH-NWAITV)<br>FMC_NWAIT<br>(WAITCFG = 1b,<br>WAITPOL + 0b)<br>tsu(NWAITV-CLKH ) th(CLKH-NWAITV)<br>FMC_NWAIT<br>(WAITCFG = 0b,<br>WAITPOL + 0b)<br>tsu(NWAITV-CLKH) th(CLKH-NWAITV)<br>MS32757V1<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

171/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 69. Synchronous multiplexed PSRAM write timings[(1)]** 

|**Symbol**|**Parameter**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|tw(CLK)|FMC_CLK period, VDD= 2.7 to 3.6 V||2Tfmc_ker_ck–0.5|-|ns|
|td(CLKL-NExL)|FMC_CLK low to FMC_NEx low (x =0..2)||-|3||
|td(CLKH-NExH)|FMC_CLK high to FMC_NEx high<br>(x = 0…2)||Tfmc_ker_ck+1.5|-||
|td(CLKL-NADVL)|FMC_CLK low to<br>FMC_NADV low|1.62 V <VDD< 3.6 V|-|5.5||
|||2.7 V <VDD< 3.6 V||2.0||
|td(CLKL-NADVH)|FMC_CLK low to<br>FMC_NADV high|1.62 V <VDD< 3.6 V|1|-||
|||2.7 V <VDD< 3.6 V||-||
|td(CLKL-AV)|FMC_CLK low to FMC_Ax valid (x =16…25)||-|3||
|td(CLKH-AIV)|FMC_CLK high to FMC_Ax invalid (x =16…25)||Tfmc_ker_ck|-||
|td(CLKL-NWEL)|FMC_CLK low to FMC_NWE low||-|2.5||
|t(CLKH-NWEH)|FMC_CLK high to FMC_NWE high||Tfmc_ker_ck+1|-||
|td(CLKL-ADV)|FMC_CLK low to to FMC_AD[15:0] valid||-|2.5||
|td(CLKL-ADIV)|FMC_CLK low to FMC_AD[15:0] invalid||0|-||
|td(CLKL-DATA)|FMC_A/D[15:0] valid data after FMC_CLK low||-|3.5||
|td(CLKL-NBLL)|FMC_CLK low to FMC_NBL low||-|2||
|td(CLKH-NBLH)|FMC_CLK high to FMC_NBL high||Tfmc_ker_ck+0.5|-||
|tsu(NWAIT-CLKH)|FMC_NWAIT valid before FMC_CLK high||3|-||
|th(CLKH-NWAIT)|FMC_NWAIT valid after FMC_CLK high||2.5|-||



1. Guaranteed by characterization results. 

172/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**==> picture [405 x 374] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 25. Synchronous multiplexed PSRAM write timings<br>tw(CLK) tw(CLK) BUSTURN = 0<br>FMC_CLK<br>Data latency = 0<br>td(CLKL-NExL) td(CLKH-NExH)<br>FMC_NEx<br>td(CLKL-NADVL ) td(CLKL-NADVH)<br>FMC_NADV<br>td(CLKL-AV) td(CLKH-AIV)<br>FMC_A[25:16]<br>td(CLKL-NWEL) td(CLKH-NWEH)<br>FMC_NWE<br>td(CLKL-ADIV ) td(CLKL-Data )<br>td(CLKL-ADV) td(CLKL-Dat a)<br>FMC_AD[15:0] AD[15:0] D1 D2<br>FMC_NWAIT<br>(WAITCFG = 0b,<br> WAITPOL + 0b)<br>tsu(NWAITV-CLKH ) th(CLKH-NWAITV)<br>td(CLKH-NBLH)<br>FMC_NBL<br>MS32758V1<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

173/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **NAND controller waveforms and timings** 

_Figure 26_ through _Figure 29_ represent synchronous waveforms, and _Table 70_ and _Table 71_ provide the corresponding timings. The results shown in this table are obtained with the following FMC configuration and a capacitive load (CL) of 30 pF: 

- COM.FMC_SetupTime = 0x01 

- COM.FMC_WaitSetupTime = 0x03 

- COM.FMC_HoldSetupTime = 0x02 

- COM.FMC_HiZSetupTime = 0x01 

- ATT.FMC_SetupTime = 0x01 

- ATT.FMC_WaitSetupTime = 0x03 

- ATT.FMC_HoldSetupTime = 0x02 

- ATT.FMC_HiZSetupTime = 0x01 

- Bank = FMC_Bank_NAND 

- MemoryDataWidth = FMC_MemoryDataWidth_16b 

- ECC = FMC_ECC_Enable 

- ECCPageSize = FMC_ECCPageSize_512Bytes 

- TCLRSetupTime = 0 

- TARSetupTime = 0 

In all timing tables, the Tfmc_ker_ck is the fmc_ker_ck clock period. 

**Table 70. Switching characteristics for NAND flash read cycles[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(N0E)|FMC_NOE low width|4Tfmc_ker_ck– 0.5|4Tfmc_ker_ck+0.5|ns|
|tsu(D-NOE)|FMC_D[15-0] valid data before<br>FMC_NOE high|11|-||
|th(NOE-D)|FMC_D[15-0] valid data after<br>FMC_NOE high|0|-||
|td(ALE-NOE)|FMC_ALE valid before FMC_NOE low|-|3Tfmc_ker_ck+0.5||
|th(NOE-ALE)|FMC_NWE high to FMC_ALE invalid|4Tfmc_ker_ck–1|-||



1. Guaranteed by characterization results. 

174/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**==> picture [405 x 213] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 26. NAND controller waveforms for read access<br>FMC_NCEx<br>ALE (FMC_A17)<br>CLE (FMC_A16)<br>td(ALE-NOE) th(NOE-ALE)<br>FMC_NWE<br>tw(NOE)<br>FMC_NOE (NRE)<br>tsu(D-NOE) th(NOE-D)<br>FMC_D[y:0]<br>MSv73150V1<br>**----- End of picture text -----**<br>


1. y = 7 or 15 depending on the NAND flash memory interface. 

**Table 71. Switching characteristics for NAND flash write cycles[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(NWE)|FMC_NWE low width|4Tfmc_ker_ck– 0.5|4Tfmc_ker_ck+0.5|ns|
|tv(NWE-D)|FMC_NWE low to FMC_D[15-0]<br>valid|0|-||
|th(NWE-D)|FMC_NWE high to FMC_D[15-0]<br>invalid|2Tfmc_ker_ck+1.5|-||
|td(D-NWE)|FMC_D[15-0] valid before<br>FMC_NWE high|5Tfmc_ker_ck– 5|-||
|td(ALE-NWE)|FMC_ALE valid before FMC_NWE<br>low|-|3Tfmc_ker_ck+0.5||
|th(NWE-ALE)|FMC_NWE high to FMC_ALE invalid|2Tfmc_ker_ck– 0.5|-||



1. Guaranteed by characterization results. 

DS13313 Rev 4 

175/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Figure 27. NAND controller waveforms for write access** 

**==> picture [405 x 196] intentionally omitted <==**

**----- Start of picture text -----**<br>
FMC_NCEx<br>ALE (FMC_A17)<br>CLE (FMC_A16)<br>td(ALE-NWE) tw(NWE) th(NWE-ALE)<br>FMC_NWE<br>FMC_NOE (NRE)<br>td(D-NWE)<br>tv(NWE-D) th(NWE-D)<br>FMC_D[y:0]<br>MSv73151V1<br>**----- End of picture text -----**<br>


1. y = 7 or 15 depending on the NAND flash memory interface. 

## **SDRAM waveforms and timings** 

In all timing tables, the TKERCK is the fmc_ker_ck clock period, with the following FMC_SDCLK maximum values: 

- For 2.7 V<VDD<3.6 V: maximum FMC_CLK = 95 MHz at 20 pF 

- For 1.8 V<VDD<1.9 V: maximum FMC_CLK = 90 MHz at 20 pF 

- For 1.62 V<DD<1.8 V: maximum FMC_CLK = 85 MHz at 15 pF 

**Table 72. SDRAM read timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(SDCLK)|FMC_SDCLK period|2Tfmc_ker_ck–<br>0.5|2Tfmc_ker_ck<br>+0.5|ns|
|tsu(SDCLKH _Data)|Data input setup time|3|-||
|th(SDCLKH_Data)|Data input hold time|1.5|-||
|td(SDCLKL_Add)|Address valid time|-|2.0||
|td(SDCLKL- SDNE)|Chip select valid time|-|1.5(2)||
|th(SDCLKL_SDNE)|Chip select hold time|0|-||
|td(SDCLKL_SDNRAS)|SDNRAS valid time|-|1||
|th(SDCLKL_SDNRAS)|SDNRAS hold time|0|-||
|td(SDCLKL_SDNCAS)|SDNCAS valid time|-|2.0||
|th(SDCLKL_SDNCAS)|SDNCAS hold time|0.5|-||



1. Guaranteed by characterization results. 

2. Using PC2_C I/O adds 4.5 ns to this timing. 

176/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 73. LPSDR SDRAM read timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tW(SDCLK)|FMC_SDCLK period|2Tfmc_ker_ck–<br>0.5|2Tfmc_ker_ck+0.5|ns|
|tsu(SDCLKH_Data)|Data input setup time|3|-||
|th(SDCLKH_Data)|Data input hold time|2.5|-||
|td(SDCLKL_Add)|Address valid time|-|2||
|td(SDCLKL_SDNE)|Chip select valid time|-|1.5(2)(3)||
|th(SDCLKL_SDNE)|Chip select hold time|0|-||
|td(SDCLKL_SDNRAS|SDNRAS valid time|-|1||
|th(SDCLKL_SDNRAS)|SDNRAS hold time|0|-||
|td(SDCLKL_SDNCAS)|SDNCAS valid time|-|2||
|th(SDCLKL_SDNCAS)|SDNCAS hold time|0.5|-||



1. Guaranteed by characterization results. 

2. Using PC2 I/O adds 4 ns to this timing. 

3. Using PC2_C I/O adds 16.5 ns to this timing. 

## **Figure 28. SDRAM read access waveforms (CL = 1)** 

**==> picture [362 x 278] intentionally omitted <==**

**----- Start of picture text -----**<br>
FMC_SDCLK<br>td(SDCLKL_AddC)<br>td(SDCLKL_AddR)<br>th(SDCLKL_AddR)<br>FMC_A[12:0] Row n Col1 Col2 Coli Coln<br>th(SDCLKL_AddC)<br>td(SDCLKL_SNDE) th(SDCLKL_SNDE)<br>FMC_SDNE[1:0]<br>td(SDCLKL_NRAS) th(SDCLKL_NRAS)<br>FMC_SDNRAS<br>td(SDCLKL_NCAS) th(SDCLKL_NCAS)<br>FMC_SDNCAS<br>FMC_SDNWE<br>tsu(SDCLKH_Data) th(SDCLKH_Data)<br>FMC_D[31:0] Data1 Data2 Datai Datan<br>MS32751V2<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

177/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 74. SDRAM Write timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(SDCLK)|FMC_SDCLK period|2Tfmc_ker_ck– 0.5|2Tfmc_ker_ck+0.5|ns|
|td(SDCLKL _Data)|Data output valid time|-|2||
|th(SDCLKL _Data)|Data output hold time|0.5|-||
|td(SDCLKL_Add)|Address valid time|-|2||
|td(SDCLKL_SDNWE)|SDNWE valid time|-|2||
|th(SDCLKL_SDNWE)|SDNWE hold time|0|-||
|td(SDCLKL_ SDNE)|Chip  select valid time|-|1.5(2)||
|th(SDCLKL-_SDNE)|Chip  select hold time|0|-||
|td(SDCLKL_SDNRAS)|SDNRAS valid time|-|1||
|th(SDCLKL_SDNRAS)|SDNRAS hold time|0|-||
|td(SDCLKL_SDNCAS)|SDNCAS valid time|-|2||
|td(SDCLKL_SDNCAS)|SDNCAS hold time|0.5|-||



1. Guaranteed by characterization results. 

2. Using PC2_C I/O adds 4.5 ns to this timing. 

**Table 75. LPSDR SDRAM Write timings[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tw(SDCLK)|FMC_SDCLK period|2Tfmc_ker_ck– 0.5|2Tfmc_ker_ck+0.5|ns|
|td(SDCLKL _Data)|Data output valid time|-|2||
|th(SDCLKL _Data)|Data output hold time|0|-||
|td(SDCLKL_Add)|Address valid time|-|2.5||
|td(SDCLKL-SDNWE)|SDNWE valid time|-|2||
|th(SDCLKL-SDNWE)|SDNWE hold time|0|-||
|td(SDCLKL- SDNE)|Chip  select valid time|-|1.5(2)(3)||
|th(SDCLKL- SDNE)|Chip  select hold time|0|-||
|td(SDCLKL-SDNRAS)|SDNRAS valid time|-|1||
|th(SDCLKL-SDNRAS)|SDNRAS hold time|0|-||
|td(SDCLKL-SDNCAS)|SDNCAS valid time|-|2||
|td(SDCLKL-SDNCAS)|SDNCAS hold time|0.5|-||



1. Guaranteed by characterization results. 

2. Using PC2 I/O adds 4 ns to this timing. 

3. Using PC2_C I/O adds 16.5 ns to this timing. 

178/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**==> picture [405 x 343] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 29. SDRAM write access waveforms<br>FMC_SDCLK<br>td(SDCLKL_AddC)<br>td(SDCLKL_AddR)<br>th(SDCLKL_AddR)<br>FMC_A[12:0] Row n Col1 Col2 Coli Coln<br>th(SDCLKL_AddC)<br>td(SDCLKL_SNDE) th(SDCLKL_SNDE)<br>FMC_SDNE[1:0]<br>td(SDCLKL_NRAS) th(SDCLKL_NRAS)<br>FMC_SDNRAS<br>td(SDCLKL_NCAS) th(SDCLKL_NCAS)<br>FMC_SDNCAS<br>td(SDCLKL_NWE) th(SDCLKL_NWE)<br>FMC_SDNWE<br>td(SDCLKL_Data)<br>FMC_D[31:0] Data1 Data2 Datai Datan<br>td(SDCLKL_NBL) th(SDCLKL_Data)<br>FMC_NBL[3:0]<br>MS32752V2<br>**----- End of picture text -----**<br>


## **6.3.19 Octo-SPI interface characteristics** 

Unless otherwise specified, the parameters given in _Table 76_ and _Table 78_ for OCTOSPI are derived from tests performed under the ambient temperature, fHCLK frequency and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- HSLV activated when VDD ≤ 2.5 V 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output alternate function characteristics. 

DS13313 Rev 4 

179/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 76. OCTOSPI characteristics in SDR mode[(1)(2)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|F(CLK)|OCTOSPI clock frequency|1.71 V < VDD< 3.6 V,<br>VOS0,<br>CLOAD= 15 pF|-|-|92|MHz|
|||1.71 V < VDD< 3.6 V,<br>VOS0, CLOAD=20 pF|-|-|90||
|||2.7 V < VDD< 3.6 V,<br>VOS0,<br>CLOAD= 20 pF|-|-|140||
|tw(CKH)|OCTOSPI clock high and low<br>time, even division|PRESCALER[7:0] = n<br>= 0,1,3,5|t(CK)/2|-|t(CK)/2+1|ns|
|tw(CKL)|||t(CK)/2–1|-|t(CK)/2||
|tw(CKH)|OCTOSPI clock high and low<br>time, odd division|PRESCALER[7:0] = n<br>= 2,4,6,8|(n/2)*t(CK)/<br>(n+1)|-|(n/2)*t(CK)/<br>(n+1)+1||
|tw(CKL)|||(n/2+1)*t(CK)/<br>(n+1)–1|-|(n/2+1)*t(CK)<br>/(n+1)||
|ts(IN)<br>(3)|Data input setup time|-|3.0|-|-||
|th(IN)<br>(3)|Data input hold time|-|1.5|-|-||
|tv(OUT)|Data output valid time|-|-|0.5|1(4)||
|th(OUT)|Data output hold time|-|0|-|-||



1. All values apply to Octal and Quad-SPI mode. 

2. Guaranteed by characterization results. 

3. Delay block bypassed. 

4. Using PC2 or PC3 I/O in the data bus adds 4 ns to this timing value. 

## **Figure 30. OCTOSPI SDR read/write timing diagram** 

**==> picture [404 x 140] intentionally omitted <==**

**----- Start of picture text -----**<br>
tr(CLK) t(CLK) tw(CLKH) tw(CLKL) tf(CLK)<br>Clock<br>tv(OUT) th(OUT)<br>Data output D0 D1 D2<br>ts(IN) th(IN)<br>Data input D0 D1 D2<br>MSv36878V3<br>**----- End of picture text -----**<br>


180/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 77. OCTOSPI characteristics in DTR mode (no DQS)[(1)(2)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|FCK<br>(3)|OCTOSPI clock frequency|1.71 V < VDD< 3.6 V,<br>VOS0, CLOAD= 15 pF|-|-|90(4)|MHz|
|||1.71 V < VDD< 3.6 V,<br>VOS0, CLOAD= 20 pF|-|-|87(4)||
|||2.7 V < VDD< 3.6 V,<br>VOS0, CLOAD= 20 pF|-|-|110||
|tw(CKH)|OCTOSPI clock high and<br>low time, even division|PRESCALER[7:0] = n<br>= 0,1,3,5|t(CK)/2<br>t(CK)/2–1|-|t(CK)/2+1|ns|
|tw(CKL)||||-|t(CK)/2||
|tw(CKH)|OCTOSPI clock high and<br>low time, odd division|PRESCALER[7:0] = n<br>= 2,4,6,8|(n/2)*t(CK)/<br>(n+1)<br>(n/2+1)*t(CK)/(<br>n+1) – 1|-|(n/2)*t(CK)/<br>(n+1)+1||
|tw(CKL)||||-|(n/2+1)*<br>t(CK)/(n+1)||
|tsr(IN)<br>tsf(IN)<br>(5)|Data input setup time|-|3.0|-|-||
|thr(IN)<br>thf(IN)<br>(5)|Data input hold time|-|1.50|-|-||
|tvr(OUT)<br>tvf(OUT)|Data output valid time|DHQC = 0|-|6|7(6)||
|||DHQC = 1,<br>Prescaler = 1,2 ...|-|tpclk/4+<br>1<br>|tpclk/4+1.25<br>(6)||
|thr(OUT)<br>thf(OUT)|Data output hold time|DHQC = 0|4.5|-|-||
|||DHQC = 1,<br>Prescaler = 1,2 ...|tpclk/4|-|-||



1. All values apply to Octal and Quad-SPI mode. 

2. Guaranteed by characterization results. 

3. DHQC must be set to reach the mentioned frequency. 

4. Using PC2 or PC3 I/O in the data bus decreases the frequency to 47 MHz. 

5. Delay block bypassed. 

6. Using PC2 or PC3 I/O in the data bus adds 4 ns to this timing value. 

**==> picture [404 x 148] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 31. OCTOSPI DTR mode timing diagram<br>tr(CLK) t(CLK) tw(CLKH) tw(CLKL) tf(CLK)<br>Clock<br>tvf(OUT) thr(OUT) tvr(OUT) thf(OUT)<br>Data output D0 D1 D2 D3 D4 D5<br>tsf(IN) thf(IN) tsr(IN) thr(IN)<br>Data input D0 D1 D2 D3 D4 D5<br>MSv36879V4<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

181/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 78. OCTOSPI characteristics in DTR mode (with DQS)/Octal and Hyperbus[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|FCK<br>(2)(3)|OCTOSPI clock frequency|2,7 V < VDD< 3.6 V,<br>VOS0, CLOAD= 20 pF|-|-|100|MHz|
|||1.71 V < VDD< 3.6 V,<br>VOS0, CLOAD= 20 pF|-|-|100(4)||
|tw(CKH)|OCTOSPI clock high and<br>low time, even division|PRESCALER[7:0] = n =<br>0,1,3,5|t(CK)/2|-|t(CK)/2+1|ns|
|tw(CKL)|||t(CK)/2–1|-|t(CK)/2||
|tw(CKH)|OCTOSPI clock high and<br>low time, odd division|PRESCALER[7:0] = n =<br>2,4,6,8|(n/2)*t(CK)/<br>(n+1)|-|(n/2)*t(CK)/<br>(n+1)+1|ns|
|tw(CKL)|||(n/2+1)*t(CK)/(<br>n+1)–1|-|(n/2+1)*t(CK)/<br>(n+1)||
|tv(CK)|Clock valid time|-|-|-|t(CK)+1||
|th(CK)|Clock hold time|-|t(CK)/2|-|-||
|VODr(CK)|CK,CK<br>crossing level on CK<br>rising edge|VDD = 1.8 V|922|-|1229|mV|
|VODf(CK)|CK,CK<br>crossing level on CK<br>falling edge|VDD = 1.8 V|1000|-|1277||
|tw(CS)|Chip select high time|-|3*t(CK)|-|-|ns|
|tv(DQ)|Data input vallid time|-|0|-|-||
|tv(DS)|Data strobe input valid time|-|0|-|-||
|th(DS)|Data strobe input hold time|-|0|-|-||
|tv(RWDS)|Data strobe output valid<br>time|-|-|-|3 x t(CK)||
|tsr(DQ)|Data input setup time|Rising edge|0|-|-||
|tsf(DQ)||Falling edge|0|-|-||
|thr(DQ)|Data input hold time|Rising edge|1|-|-||
|thf(DQ)||Falling edge|1|-|-||
|tvr(OUT)|Data output valid time rising<br>edge|DHQC = 0|-|6|7(5)||
|||DHQC = 1,<br>Prescaler = 1,2...|-|tpclk/4+<br>1|tpclk/4+1.25<br>(5)||
|tvf(OUT)|Data output valid time<br>falling edge|DHQC = 0|-|5.5|6(5)||
|||DHQC = 1,<br>Prescaler = 1,2...|-|tpclk/4+<br>0.5|tpclk/4+0.75<br>(5)||
|thr(OUT)|Data output hold time rising<br>edge|DHQC = 0|4.5|-|-||
|||DHQC = 1,<br>Prescaler = 1,2...|tpclk/4|-|-||
|thf(OUT)|Data output hold time falling<br>edge|DHQC = 0|4.5|-|-||
|||DHQC = 1,<br>Prescaler = 1,2...|tpclk/4|-|-||



1. Guaranteed by characterization results. 

182/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

2. Maximum frequency values are given for a RWDS to DQ skew of maximum +/-1.0 ns. 

3. Activating DHQC is mandatory to reach this frequency 

4. Using PC2 or PC3 I/O on data bus decreases the frequency to 47 MHz. 

5. Using PC2 or PC3 I/O on the data bus adds 4 ns to this timing value. 

## **Figure 32. OCTOSPI Hyperbus clock timing diagram** 

**==> picture [404 x 327] intentionally omitted <==**

**----- Start of picture text -----**<br>
tr(CLK) t(CLK) tw(CLKH) tw(CLKL) tf(CLK)<br>tf(NCLK) t(NCLK) tw(NCLKL) tw(NCLKH) tr(NCLK)<br>NCLK<br>VOD(CLK)<br>CLK<br>MSv47732V3<br>Figure 33. OCTOSPI Hyperbus read timing diagram<br>tw(CS)<br>NCS<br>tv(CLK) t  ACC  = Initial access th(CLK)<br>CLK, NCLK<br>tv(RWDS) tv(DS) th(DS)<br>RWD S<br>tv(OUT) th(OUT) Latency count tv(DQ) ts(DQ) th(DQ)<br>DQ[7: 0] 47:40 39:32 31:24 23:16 15:8 7:0 DnA DnB Dn+1A Dn+1B<br>C ommand address<br>Memory drives DQ[7:0] and RWDS.<br>Host drives DQ[7:0] and the memory drives RWDS. MSv47733V3<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

183/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 34. OCTOSPI Hyperbus write timing diagram** 

**==> picture [404 x 218] intentionally omitted <==**

**----- Start of picture text -----**<br>
tw(CS)<br>NCS<br>Read write recove ry A ccess laten cy<br>tv(CLK) th(CLK)<br>CLK, NCLK<br>tv(RWDS) High = 2x latency count tv(OUT) th(OUT)<br>Low = 1x latency count<br>RW DS<br>Latency count<br>tv(OUT) th(OUT) tv(OUT) th(OUT)<br>DQ[ 7:0] 47:40 39:32 31:24 23:16 15:8 7:0 DnA DnB Dn+1A Dn+1B<br>C ommand address Host drives DQ[7:0] and RWDS.<br>Host drives DQ[7:0] and the memory drives RWDS.<br>MSv47734V3<br>**----- End of picture text -----**<br>


## **6.3.20 Delay block (DLYB) characteristics** 

Unless otherwise specified, the parameters given in _Table 79_ for Delay Block are derived from tests performed under the ambient temperature, frcc_c_ck frequency and VDD supply voltage summarized in _Table 12: General operating conditions_ , with the following configuration: 

**Table 79. Delay Block characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|tinit|Initial delay|-|900|1300|1900|ps|
|t∆|Unit Delay|-|28|33|41|-|



## **6.3.21 16-bit ADC characteristics** 

Unless otherwise specified, the parameters given in _Table 80_ , _Table 81_ and _Table 82_ are derived from tests performed under the ambient temperature, fPCLK2 frequency and VDDA supply voltage conditions summarized in _Table 12: General operating conditions_ . 

**Table 80. 16-bit ADC characteristics[(1)(2)]** 

|||**Table 80. 16-bit ADC characteristics(1)(2)**|||||
|---|---|---|---|---|---|---|
|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|VDDA|Analog supply<br>voltage for ADC<br>ON|-|1.62|-|3.6|V|
|VREF+|Positive<br>reference voltage|VDDA≥ 2 V|1.62|-|VDDA||
|||VDDA< 2 V|VDDA||||
|VREF-|Negative<br>reference voltage|-|VSSA||||



184/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 80. 16-bit ADC characteristics[(1)(2)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Conditions**||**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|
|fADC|ADC clock<br>frequency|1.62 V ≤ VDDA ≤ 3.6 V|||BOOST = 11|0.12|-|50|MHz|
||||||BOOST = 10|0.12|-|25||
||||||BOOST = 01|0.12|-|12.5||
||||||BOOST = 00|-|-|6.25||
|fs<br>(3)|Sampling rate for<br>Direct channels|Resolution = 16 bits,<br>VDDA>2.5 V|TJ= 90 °C|fADC= 36 MHz|SMP = 1.5|-|-|3.60|MSps|
|||Resolution = 16 bits||fADC= 37 MHz|SMP = 2.5|-|-|3.35||
|||Resolution = 14 bits|TJ= 125 °C|fADC= 50 MHz|SMP = 2.5|-|-|5.00||
|||Resolution = 12 bits||fADC= 50 MHz|SMP = 2.5|-|-|5.50||
|||Resolution = 10 bits||fADC= 50 MHz|SMP = 1.5|-|-|7.10||
|||Resolution = 8 bits||fADC= 50 MHz|SMP = 1.5|-|-|8.30||
|||Resolution = 14 bits|TJ= 140 °C|fADC= 49 MHz|SMP = 1.5|-|-|4.90||
|||Resolution = 12 bits||fADC= 50 MHz|SMP = 1.5|-|-|5.50||
|||Resolution = 10 bits||fADC= 50 MHz|SMP = 1.5|-|-|6.70||
|||Resolution = 8 bits||fADC= 50 MHz|SMP = 1.5|-|-|8.30||
||Sampling rate for<br>Fast channels|Resolution = 16 bits,<br>VDDA>2.5 V|TJ= 90 °C|fADC= 32 MHz|SMP = 2.5|-|-|2.90||
|||Resolution = 16 bits||fADC= 31 MHz|SMP = 2.5|-|-|2.80||
|||Resolution = 14 bits|TJ= 125 °C|fADC= 33 MHz|SMP = 2.5|-|-|3.30||
|||Resolution = 12 bits||fADC= 39 MHz|SMP = 2.5|-|-|4.30||
|||Resolution = 10 bits||fADC= 48 MHz|SMP = 2.5|-|-|6.00||
|||Resolution = 8 bits||fADC= 50 MHz|SMP = 2.5|-|-|7.10||
|||Resolution = 12 bits|TJ= 140 °C|fADC= 37 MHz|SMP = 2.5|-|-|4.10||
|||Resolution = 10 bits||fADC= 46 MHz|SMP = 2.5|-|-|5.70||
|||Resolution = 8 bits||fADC= 50 MHz|SMP = 2.5|-|-|7.10||
||Sampling rate for<br>Slow channels(4)|Resolution = 16 bits|TJ= 90 °C|||-|-|1.00||
|||resolution = 14 bits|TJ= 125 °C|||-|-|||
|||resolution = 12 bits||||-|-|||
|||resolution = 10 bits||||-|-|||
|||resolution = 8 bits||||-|-|||
|||resolution = 12 bits|TJ= 140 °C|||-|-|||
|||resolution = 10 bits||||-|-|||
|||resolution = 8 bits||||-|-|||
|VAIN<br>(5)|Conversion<br>voltage range|-||||0|-|VREF+|V|
|VCMIV|Common mode<br>input voltage|-||||VREF/2<br>− 10%|VREF/<br>2|VREF/2<br>+ 10%|V|



DS13313 Rev 4 

185/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 80. 16-bit ADC characteristics[(1)(2)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|---|
|RAIN<br>(6)|External input<br>impedance|Resolution = 16 bits, TJ= 125 °C|-|-|-|-|170|Ω|
|||Resolution = 14 bits, TJ= 125 °C|-|-|-|-|435||
|||Resolution = 12 bits, TJ=125 °C|-|-|-|-|1,150||
|||Resolution = 10 bits, TJ= 125 °C|-|-|-|-|5,650||
|||Resolution = 8 bits, TJ= 125 °C|-|-|-|-|26,500||
|CADC|Internal sample<br>and hold<br>capacitor|-|||-|4|-|pF|
|tADCVREG<br>_STUP|ADC LDO startup<br>time|-|||-|5|10|us|
|tSTAB|ADC Power-up<br>time|LDO already started|||1|-|-|conver<br>sion<br>cycle|
|tCAL|Offset and<br>linearity<br>calibration time|-|||16,5010|||1/fADC|
|tOFF_<br>CAL|Offset calibration<br>time|-|||1,280|||1/fADC|
|tLATR|Trigger<br>conversion<br>latency regular<br>and injected<br>channels without<br>conversion abort|CKMODE = 00|||1.5|2|2.5|1/fADC|
|||CKMODE = 01|||-|-|2.5||
|||CKMODE = 10|||-|-|2.5||
|||CKMODE = 11|||-|-|2.25||
|tLATRINJ|Trigger<br>conversion<br>latency regular<br>injected channels<br>aborting a regular<br>conversion|CKMODE = 00|||2.5|3|3.5|1/fADC|
|||CKMODE = 01|||-|-|3.5||
|||CKMODE = 10|||-|-|3.5||
|||CKMODE = 11|||-|-|3.25||
|tS|Sampling time|-|||1.5|-|810.5|1/fADC|
|tCONV|Total conversion<br>time (including<br>sampling time)|Resolution = N bits|||ts + 0.5<br>+ N/2|-|-|1/fADC|
|tTRIG|External trigger<br>period|-|||tCONV|-|-|1/fADC|



186/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 80. 16-bit ADC characteristics[(1)(2)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|---|
|IDDA_D<br>(ADC)|ADC<br>consumption on<br>VDDA,<br>BOOST=11,<br>Differential mode|Resolution = 16 bits, fADC= 25 MHz|-|-|-|1,440|-|µA|
|||Resolution = 14 bits, fADC= 30 MHz|-|-|-|1,350|-||
|||Resolution = 12 bits, fADC= 40 MHz|-|-|-|990|-||
||ADC<br>consumption on<br>VDDA,<br>BOOST=10,<br>Differential mode,<br>fADC= 25 MHz|Resolution = 16 bits|-|-|-|1,080|-||
|||Resolution = 14 bits|-|-|-|810|-||
|||Resolution = 12 bits|-|-|-|585|-||
||ADC<br>consumption on<br>VDDA,<br>BOOST=01,<br>Differential mode,<br>fADC= 12.5 MHz|Resolution = 16 bits|-|-|-|630|-||
|||Resolution = 14 bits|-|-|-|432|-||
|||Resolution = 12 bits|-|-|-|315|-||
||ADC<br>consumption on<br>VDDA,<br>BOOST=00,<br>Differential mode,<br>fADC= 6.25 MHz|Resolution = 16 bits|-|-|-|360|-||
|||Resolution = 14 bits|-|-|-|270|-||
|||Resolution = 12 bits|-|-|-|225|-||
|IDDA_SE<br>(ADC)|ADC<br>consumption on<br>VDDA,<br>BOOST=11,<br>Single-ended<br>mode|Resolution = 16 bits, fADC=25 MHz|-|-|-|720|-||
|||Resolution = 14 bits, fADC=30 MHz|-|-|-|675|-||
|||Resolution = 12 bits, fADC=40 MHz|-|-|-|495|-||
||ADC<br>consumption on<br>VDDA,<br>BOOST=10,<br>Singl-ended<br>mode,<br>fADC= 25 MHz|Resolution = 16 bits|-|-|-|540|-||
|||Resolution = 14 bits|-|-|-|405|-||
|||Resolution = 12 bits|-|-|-|292.5|-||
||ADC<br>consumption on<br>VDDA,<br>BOOST=01,<br>Single-ended<br>mode,<br>fADC= 12.5 MHz|Resolution = 16 bits|-|-|-|315|-||
|||Resolution = 14 bits|-|-|-|216|-||
|||Resolution = 12 bits|-|-|-|157.5|-||
||ADC<br>consumption on<br>VDDA<br>BOOST=00,<br>Single-ended<br>mode<br>fADC=6.25 MHz|Resolution = 16 bits|-|-|-|180|-||
|||Resolution = 14 bits|-|-|-|135|-||
|||Resolution = 12 bits|-|-|-|112.5|-||
|IDD<br>(ADC)|ADC<br>consumption on<br>VDD|fADC=50 MHz|-|-|-|400|-||
|||fADC=25 MHz|-|-|-|220|-||
|||fADC=12.5 MHz|-|-|-|180|-||
|||fADC=6.25 MHz|-|-|-|120|-||
|||fADC=3.125 MHz|-|-|-|80|-||



1. Guaranteed by design. 

2. The voltage booster on ADC switches must be used for VDDA < 2.4 V (embedded I/O switches). 

3. These values are valid for TFBGA100, UFBGA169 and UFBGA176+25 packages and one ADC. The values for other packages and multiple ADCs may be different. 

4. For slow channels, the performance should be limited to 1 Msps what ever the value of fADC. 

DS13313 Rev 4 

187/257 

**STM32H723xE/G** 

**Electrical characteristics** 

5. Depending on the package, VREF+ can be internally connected to VDDA and VREF- to VSSA. 

6. The tolerance is 10 LSBs for 16-bit resolution, 4 LSBs for 14-bit resolution, and 2 LSBs for 12-bit, 10-bit and 8-bit resolutions. 

**Table 81. Minimum sampling time vs RAIN (16-bit ADC)[(1)(2)]** 

||**Table 81. Minimum sampling**|**time vs RAIN(16-bit ADC)(1)(2)**|**time vs RAIN(16-bit ADC)(1)(2)**|**time vs RAIN(16-bit ADC)(1)(2)**|
|---|---|---|---|---|
|**Resolution**|**RAIN (Ω)**|**Minimum sampling time (s)**|||
|||**Direct**<br>**channels(3)**|**Fast channels(4)**|**Slow channels(5)**|
|16 bits|47|7.37E-08|1.14E-07|1.72E-07|
|14 bits|47|6.29E-08|9.74E-08|1.55E-07|
||68|6.84E-08|1.02E-07|1.58E-07|
||100|7.80E-08|1.12E-07|1.62E-07|
||150|9.86E-08|1.32E-07|1.80E-07|
||220|1.32E-07|1.61E-07|2.01E-07|
|12 bits|47|5.32E-08|8.00E-08|1.29E-07|
||68|5.74E-08|8.50E-08|1.32E-07|
||100|6.58E-08|9.31E-08|1.40E-07|
||150|8.37E-08|1.10E-07|1.51E-07|
||220|1.11E-07|1.34E-07|1.73E-07|
||330|1.56E-07|1.78E-07|2.14E-07|
||470|2.16E-07|2.39E-07|2.68E-07|
||680|3.01E-07|3.29E-07|3.54E-07|
|10 bits|47|4.34E-08|6.51E-08|1.08E-07|
||68|4.68E-08|6.89E-08|1.11E-07|
||100|5.35E-08|7.55E-08|1.16E-07|
||150|6.68E-08|8.77E-08|1.26E-07|
||220|8.80E-08|1.08E-07|1.40E-07|
||330|1.24E-07|1.43E-07|1.71E-07|
||470|1.69E-07|1.89E-07|2.13E-07|
||680|2.38E-07|2.60E-07|2.80E-07|
||1000|3.45E-07|3.66E-07|3.84E-07|
||1500|5.15E-07|5.35E-07|5.48E-07|
||2200|7.42E-07|7.75E-07|7.78E-07|
||3300|1.10E-06|1.14E-06|1.14E-06|



188/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 81. Minimum sampling time vs RAIN (16-bit ADC)[(1)(2)] (continued)** 

|**T**|**able 81. Minimum sampling time**|**vs RAIN(16-bit ADC)(1)(2) (continued)**|**vs RAIN(16-bit ADC)(1)(2) (continued)**|**vs RAIN(16-bit ADC)(1)(2) (continued)**|
|---|---|---|---|---|
|**Resolution**|**RAIN (Ω)**|**Minimum sampling time (s)**|||
|||**Direct**<br>**channels(3)**|**Fast channels(4)**|**Slow channels(5)**|
|8 bits|47|3.32E-08|5.10E-08|8.61E-08|
||68|3.59E-08|5.35E-08|8.83E-08|
||100|4.10E-08|5.83E-08|9.22E-08|
||150|5.06E-08|6.76E-08|9.95E-08|
||220|6.61E-08|8.22E-08|1.11E-07|
||330|9.17E-08|1.08E-07|1.32E-07|
||470|1.24E-07|1.40E-07|1.63E-07|
||680|1.74E-07|1.91E-07|2.12E-07|
||1000|2.53E-07|2.70E-07|2.85E-07|
||1500|3.73E-07|3.93E-07|4.05E-07|
||2200|5.39E-07|5.67E-07|5.75E-07|
||3300|8.02E-07|8.36E-07|8.38E-07|
||4700|1.13E-06|1.18E-06|1.18E-06|
||6800|1.62E-06|1.69E-06|1.68E-06|
||10000|2.36E-06|2.47E-06|2.45E-06|
||15000|3.50E-06|3.69E-06|3.65E-06|



1. Guaranteed by design. 

2. Data valid at up to 130 °C, with a 47 pF PCB capacitor, and VDDA=1.6 V. 

3. Direct channels are connected to analog I/Os (PA0_C, PA1_C, PC2_C and PC3_C) to optimize ADC performance. 

4. Fast channels correspond to PA6, PB1, PC4, PF11, PF13 for ADCx_INPx, and to PA7, PB0, PC5, PF12, PF14 for ADCx_INNx. 

5. Slow channels correspond to all ADC inputs except for the Direct and Fast channels. 

DS13313 Rev 4 

189/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 82. 16-bit ADC accuracy[(1)(2)]** 

|**Symbol**|**Parameter**|**Conditions(3)**|**Conditions(3)**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|ET|Total undadjusted error|Direct<br>channel|Single ended|-|+10/–20|-|LSB|
||||Differential|-|±15|-||
|||Fast channel|Single ended|-|+10/–20|-||
||||Differential|-|±15|-||
|||Slow<br>channel|Single ended|-|±10|-||
||||Differential||±10|-||
|EO|Offset error||-|-|±10|-||
|EG|Gain error||-|-|±15|-||
|ED|Differential linearity error|Single ended||-|+3/–1|-||
|||Differential||-|+4.5/–1|-||
|EL|Integral linearity error|Direct<br>channel|Single ended|-|±11|-||
||||Differential|-|±7|-||
|||Fast channel|Single ended|-|±13|-||
||||Differential|-|±7|-||
|||Slow<br>channel|Single ended|-|±10|-||
||||Differential|-|±6|-||
|ENOB|Effective number of bits|Single ended||-|12.2|-|Bits|
|||Differential||-|13.2|-||
|SINAD|Signal-to-noise and<br>distortion ratio|Single ended||-|75.2|-|dB|
|||Differential||-|81.2|-||
|SNR|Signal-to-noise ratio|Single ended||-|77.0|-||
|||Differential||-|81.0|-||
|THD|Total harmonic distortion|Single ended||-|87|-||
|||Differential||-|90|-||



1. Guaranteed by characterization results for BGA packages. The values for LQFP packages might differ. 

2. ADC DC accuracy values are measured after internal calibration. 

3. ADC clock frequency = 25 MHz, ADC resolution = 16 bits, VDDA=VREF+=3.3 V, BOOST=11 and 16-bit mode. 

Note: ADC accuracy vs. negative injection current: injecting a negative current on any analog input pins should be avoided as this significantly reduces the accuracy of the conversion being performed on another analog input. It is recommended to add a Schottky diode (pin to ground) to analog pins which may potentially inject negative currents. 

Any positive injection current within the limits specified for IINJ(PIN) and ΣIINJ(PIN) does not affect the ADC accuracy. 

190/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 35. ADC accuracy characteristics** 

**==> picture [405 x 523] intentionally omitted <==**

**----- Start of picture text -----**<br>
VREF+ VDDA<br>[1LSB =   (or      )]<br>Output code 2 [n] 2 [n]<br>EG<br>(1) Example of an actual transfer curve<br>2 [n] -1  (2) Ideal transfer curve<br>2 [n] -2  (3) End-point correlation line<br>2 [n] -3  (2)<br>n = ADC resolution<br>ET = total unadjusted error: maximum deviation<br>7 E T (3) (1) EO = offset error: maximum deviation between the first between the actual and ideal transfer curves<br>actual transition and the first ideal one<br>65 EO EL EG = gain error: deviation between the last ideal transition and the last actual one<br>4 ED = differential linearity error: maximum deviation<br>3 ED between actual steps and the ideal one<br>2 EL = integral linearity error: maximum deviation between<br>1 1 LSB ideal any actual transition and the end point correlation line<br>0 VREF+ (VDDA)<br>VSSA<br>MSv19880V6<br>1. Example of an actual transfer curve.<br>2. Ideal transfer curve.<br>3. End point correlation line.<br>4. ET = Total Unadjusted Error: maximum deviation between the actual and the ideal transfer curves.<br>EO = Offset Error: deviation between the first actual transition and the first ideal one.<br>EG = Gain Error: deviation between the last ideal transition and the last actual one.<br>ED = Differential Linearity Error: maximum deviation between actual steps and the ideal one.<br>EL = Integral Linearity Error: maximum deviation between any actual transition and the end point<br>correlation line.<br>Figure 36. Typical connection diagram when using the ADC with FT/TT pins<br>featuring analog switch function<br>VDDA(4) VREF+(4)<br>I/O  Sample-and-hold ADC converter<br>analog<br>RAIN(1) switch RADC<br>Converter<br>VAIN Cparasitic(2) Ilkg(3) Sampling  CADC<br>switch with<br>multiplexing<br>VSS VSS VSSA<br>MSv67871V3<br>1. Refer to  Table 80: 16-bit ADC characteristics  for the values of RAIN and CADC.<br>REF+ REF+ REF+ REF+ REF+ REF+ REF+ REF+ REF+ REF+ REF+<br>n)*V n)*V n)*V n)*V n)*V n)*V n)*V n/2)*V n/2)*V n/2)*V nn/2)*V<br>(1/2 (2/2 (3/2 (4/2 (5/2 (6/2 (7/2 n-3 n-2 n-1 (2<br>(2 (2 (2<br>**----- End of picture text -----**<br>


2. Cparasitic represents the capacitance of the PCB (dependent on soldering and PCB layout quality) plus the pad capacitance (refer to _Table 51: I/O static characteristics_ ). A high Cparasitic value downgrades conversion accuracy. To remedy this, fADC should be reduced. 

3. Refer to _Table 51: I/O static characteristics_ for the value of I . lkg 

4. Refer to _Figure 10: Power supply scheme_ . 

DS13313 Rev 4 

191/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **General PCB design guidelines** 

Power supply decoupling should be performed as shown in _Figure 37_ or _Figure 38_ , depending on whether VREF+ is connected to VDDA or not. The 100 nF capacitors should be ceramic (good quality). They should be placed them as close as possible to the chip. 

**Figure 37. Power supply and reference decoupling (VREF+ not connected to VDDA)** 

**==> picture [259 x 170] intentionally omitted <==**

**----- Start of picture text -----**<br>
STM32<br>VREF+(1)<br>1 μF // 100 nF<br>VDDA<br>1 μF // 100 nF<br>VSSA/VREF-(1)<br>**----- End of picture text -----**<br>


**==> picture [37 x 6] intentionally omitted <==**

**----- Start of picture text -----**<br>
MSv50648V2<br>**----- End of picture text -----**<br>


1. When VREF+ and VREF- inputs are not available, they are internally connected to VDDA and VSSA, respectively. 

**Figure 38. Power supply and reference decoupling (VREF+ connected to VDDA)** 

**==> picture [249 x 172] intentionally omitted <==**

**----- Start of picture text -----**<br>
STM32<br>VREF+/VDDA(1)<br>1 μF // 100 nF<br>VREF-/VSSA(1)<br>**----- End of picture text -----**<br>


**==> picture [37 x 5] intentionally omitted <==**

**----- Start of picture text -----**<br>
MSv50649V1<br>**----- End of picture text -----**<br>


1. When VREF+ and VREF- inputs are not available, they are internally connected to VDDA and VSSA, respectively. 

192/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.22 12-bit ADC characteristics** 

Unless otherwise specified, the parameters given in _Table 83_ , _Table 84_ and _Table 85_ are derived from tests performed under the ambient temperature and VDDA supply voltage conditions summarized in _Table 12: General operating conditions_ . In _Table 83_ , _Table 84_ and _Table 85_ , fADC refers to fadc_ker_ck. 

**Table 83. 12-bit ADC characteristics[(1)(2)]** 

|**Sym-**<br>**bol**|**Parameter**|||**Conditions**|**Conditions**|||**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|---|---|
|VDDA|Analog<br>power<br>supply for<br>ADC ON|||-||||1.62|-|3.6|V|
|VREF+<br>(3)|Positive<br>reference<br>voltage|||VDDA≥ VREF+||||1.62|-|VDDA||
|VREF-|Negative<br>reference<br>voltage|||-||||VSSA|-|-||
|fADC|ADC clock<br>frequency|||1,62 V ≤ VDDA≤ 3.6 V||||1.5|-|75|MHz|
|fS<br>(4)|Sampling<br>rate for<br>Direct<br>channels|Resolution<br>= 12 bits|Continuous<br>and<br>Discontinuous<br>mode(5)|2.4 V ≤ VDDA≤ 3.6 V|–40 °C ≤ TJ≤ 130 °C|fADC= 75<br>MHz|SMP<br>= 2.5|-|-|5|MSPS|
|||||<br>1.6V ≤ VDDA≤ 3.6 V||fADC= 60<br>MHz||-|-|4||
||||Single mode|2.4 V ≤ VDDA≤ 3.6 V||fADC= 50<br>MHz(6)||-|-|3.33||
|||||1.6 V ≤ VDDA≤ 3.6 V||fADC= 38<br>MHz(6)||-|-|2.53||
|||Resolution<br>= 10 bits|<br>Continuous<br>and<br>Discontinuous<br>mode(5)|<br>1.6V ≤ VDDA≤ 3.6V|–40 °C ≤ TJ≤ 130 °C|fADC= 75<br>MHz|SMP<br>= 2.5|-|-|5.77||
||||<br>Single mode|2.4 V ≤ VDDA≤ 3.6 V||fADC= 58<br>MHz(6)||-|-|4.46||
|||||1.6V ≤ VDDA≤ 3.6V||fADC= 42<br>MHz(6)||-|-|3.23||
|||Resolution<br>= 8 bits|<br>Continuous<br>and<br>Discontinuous<br>mode(5)|<br>1.6V ≤ VDDA≤ 3.6V|–40 °C ≤ TJ≤ 130 °C|fADC= 75<br>MHz|SMP<br>= 2.5|-|-|6.82||
||||<br>Single mode|2.4 V ≤ VDDA≤ 3.6 V||fADC= 67<br>MHz(6)||-|-|6.09||
|||||1.6V ≤ VDDA≤ 3.6V||fADC= 48<br>MHz(6)||-|-|4.36||
|||Resolution<br>= 6 bits|<br>Continuous<br>and<br>Discontinuous<br>mode(5)|<br>1.6V ≤ VDDA≤ 3.6V|–40 °C ≤ TJ≤ 130 °C|fADC= 75<br>MHz|SMP<br>= 2.5|-|-|8.33||
||||<br>Single mode|2.4 V ≤ VDDA≤ 3.6 V||fADC= 75<br>MHz(6)||-|-|8.33||
|||||1.6V ≤ VDDA≤ 3.6V||fADC= 55<br>MHz(6)||-|-|6.11||



DS13313 Rev 4 

193/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 83. 12-bit ADC characteristics[(1)(2)] (continued)** 

|**Sym-**<br>**bol**|**Parameter**|||**Conditions**|**Conditions**|||**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|---|---|---|---|
|fS<br>(4)<br>(conti-<br>nued)|Sampling<br>rate for fast<br>channels<br>(VIN[0:5])|Resolution<br>= 12 bits|<br>Continuous<br>and<br>Discontinuous<br>mode(5)|2.4 V ≤ VDDA≤ 3.6 V|–40 °C ≤ TJ≤ 130 °C|fADC= 65<br>MHz|SMP<br>= 2.5|-|-|4.33|MSPS|
|||||<br>1.6V ≤ VDDA≤ 3.6V||fADC= 58<br>MHz||-|-|3.87||
||||Single mode|2.4 V ≤ VDDA≤ 3.6 V||fADC= 32<br>MHz(6)||-|-|2.13||
|||||1.6V ≤ VDDA≤ 3.6V||fADC=<br>26 MHz(6)||-|-|1.73||
|||Resolution<br>= 10 bits|<br>Continuous<br>and<br>Discontinuous<br>mode(5)|<br>1.6V ≤ VDDA≤ 3.6V|–40 °C ≤ TJ≤ 130 °C|fADC= 75<br>MHz|SMP<br>= 2.5|-|-|5.77||
||||<br>Single mode|2.4 V ≤ VDDA≤ 3.6 V||fADC= 36<br>MHz(6)||-|-|2.77||
|||||1.6V ≤ VDDA≤ 3.6V||fADC= 30<br>MHz(6)||-|-|2.31||
|||Resolution<br>= 8 bits|<br>Continuous<br>and<br>Discontinuous<br>mode(5)|<br>1.6V ≤ VDDA≤ 3.6V|–40 °C ≤ TJ≤ 130 °C|fADC= 75<br>MHz|SMP<br>= 2.5|-|-|6.82||
||||<br>Single mode|2.4 V ≤ VDDA≤ 3.6 V||fADC=44<br>MHz(6)||-|-|4.00||
|||||1.6V ≤ VDDA≤ 3.6V||fADC= 35<br>MHz(6)||-|-|3.18||
|||Resolution<br>= 6 bits|<br>Continuous<br>and<br>Discontinuous<br>mode(5)|<br>1.6V ≤ VDDA≤ 3.6V|–40 °C ≤ TJ≤ 130 °C|fADC= 75<br>MHz|SMP<br>= 2.5|-|-|8.33||
||||<br>Single mode|2.4 V ≤ VDDA≤ 3.6 V||fADC= 56<br>MHz(6)||-|-|6.22||
|||||1.6V ≤ VDDA≤ 3.6V||fADC= 42<br>MHz(6)||-|-|4.66||
||Sampling<br>rate for slow<br>channels|Resolution<br>= 12 bits|<br>-<br> <br> <br>|-|–40 °C ≤ TJ≤ 130 °C|fADC= 15<br>MHz(6)|SMP<br>= 2.5|-|-|1.00||
|||Resolution<br>= 10 bits||||||-|-|1.28||
|||Resolution<br>= 8 bits||||||-|-|1.63||
|||Resolution<br>= 6 bits||||||-|-|2.08||
|tTRIG|External<br>trigger<br>period|||Resolution = 12 bits||||-|-|15|1/fADC|
|VAIN|Conversion<br>voltage<br>range|||-||||0|-|VREF+|V|
|VCMIV|Common<br>mode input<br>voltage|||-||||VREF<br>/2−<br>10%|VREF<br>/2|VREF/2<br>+ 10%||
|RAIN<br>(7)|External<br>input<br>impedance|||Resolution = 12 bits, TJ= 125 °C||||-|-|220|Ω|
|||||Resolution = 10 bits, TJ= 125 °C||||-|-|2100||
|||||Resolution = 8 bits, TJ= 125 °C||||-|-|12000||
|||||Resolution = 6 bits, TJ= 125 °C||||-|-|80000||



194/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 83. 12-bit ADC characteristics[(1)(2)] (continued)** 

|||**Table 83. 12-bit ADC characteristics(1)(2) (continued)**|||||
|---|---|---|---|---|---|---|
|**Sym-**<br>**bol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|CADC|Internal<br>sample and<br>hold<br>capacitor|-|-|5|-|pF|
|tADCV<br>REG_<br>STUP|ADC LDO<br>startup time|-|-|5|10|µs|
|tSTAB|ADC power-<br>up time|LDO already started|1|-|-|con-<br>version<br>cycle|
|tOFF_<br>CAL|Offset<br>calibration<br>time|-|135|-|-|1/fADC|
|tLATR|Trigger<br>conversion<br>latency for<br>regular and<br>injected<br>channels<br>without<br>aborting the<br>conversion|CKMODE = 00|1.5|2|2.5||
|||CKMODE = 01|-|-|2.5||
|||CKMODE = 10|-|-|2.5||
|||CKMODE = 11|-|-|2.25||
|tLATR<br>INJ|Trigger<br>conversion<br>latency for<br>regular and<br>injected<br>channels<br>when a<br>regular<br>conversion<br>is aborted|CKMODE = 00|2.5|3|3.5||
|||CKMODE = 01|-|-|3.5||
|||CKMODE = 10|-|-|3.5||
|||CKMODE = 11|-|-|3.25||
|tS|Sampling<br>time|-|2.5|-|640.5||
|tCONV|Total<br>conversion<br>time<br>(including<br>sampling<br>time)|N-bits resolution|tS+<br>0.5 +<br>N|-|-||
|IDDA_<br>D(ADC)|ADC<br>consumption<br>on VDDAand<br>VREF,<br>Differential<br>mode|<br>fS= 5 MSPS|-|430|-|µA|
|||<br>fS= 1 MSPS|-|133|-||
|||fS=  0.1 MSPS|-|51|-||
|IDDA_<br>SE<br>(ADC)|ADC<br>consumption<br>on VDDAand<br>VREF,<br>Single-<br>ended mode|<br>fS= 5 MSPS|-|350|-||
|||<br>fS= 1 MSPS|-|122|-||
|||fS=  0.1 MSPS|-|47|-||
|IDD<br>(ADC)|ADC<br>consumption<br>on VDDper<br>fADC|<br>-|-|2.4|-|µA/<br>MHz|



1. Guaranteed by design. 

2. The voltage booster on ADC switches must be used for VDDA < 2.4 V (embedded I/O switches). 

3. Depending on the package, VREF+ can be internally connected to VDDA and VREF- to VSSA. 

4. Guaranteed by characterization for BGA and CSP packages. The values for LQFP packages may be different. 

5. The conversion of the first element in the group is excluded. 

DS13313 Rev 4 

195/257 

**STM32H723xE/G** 

**Electrical characteristics** 

6. fADC value corresponds to the maximum frequency that can be reached considering a 2.5 sampling period. For other SMPy sampling periods, the maximum frequency is fADC value * SMPy / 2.5 with a limitation to 75 MHz. 

7. The tolerance is 2 LSBs for 12-bit, 10-bit and 8-bit resolutions. It is otherwise specified. 

**Table 84. Minimum sampling time vs RAIN (12-bit ADC)[(1)(2)]** 

||**Table 84. Minimum**|**sampling time vs RAIN(12-bit ADC)(1)(2)**|**sampling time vs RAIN(12-bit ADC)(1)(2)**|**sampling time vs RAIN(12-bit ADC)(1)(2)**|
|---|---|---|---|---|
|**Resolution**|**RAIN (Ω)**|**Minimum sampling time (s)**|||
|||**Direct channels(3)**|**Fast channels(4)**|**Slow channels(5)**|
|12 bits|47|5.55E-08|7.04E-08|1.03E-07|
||68|5.76E-08|7.22E-08|1.05E-07|
||100|6.17E-08|7.65E-08|1.07E-07|
||150|7.02E-08|8.45E-08|1.13E-07|
||220|8.59E-08|1.00E-07|1.22E-07|
||330|1.11E-07|1.26E-07|1.41E-07|
||470|1.46E-07|1.61E-07|1.69E-07|
||680|1.98E-07|2.17E-07|2.25E-07|
|10 bits|47|4.90E-08|6.06E-08|8.77E-08|
||68|5.07E-08|6.27E-08|8.95E-08|
||100|5.41E-08|6.67E-08|9.22E-08|
||150|6.18E-08|7.50E-08|9.59E-08|
||220|7.51E-08|8.70E-08|1.04E-07|
||330|9.46E-08|1.07E-07|1.17E-07|
||470|1.22E-07|1.34E-07|1.42E-07|
||680|1.63E-07|1.77E-07|1.86E-07|
||1000|2.27E-07|2.42E-07|2.43E-07|
||1500|3.27E-07|3.40E-07|3.35E-07|
||2200|4.53E-07|4.86E-07|4.73E-07|
||3300|6.56E-07|6.93E-07|6.72E-07|



196/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 84. Minimum sampling time vs RAIN (12-bit ADC)[(1)(2)] (continued)** 

|**Resolution**|**RAIN (Ω)**|**Minimum sampling time (s)**|**Minimum sampling time (s)**|**Minimum sampling time (s)**|
|---|---|---|---|---|
|||**Direct channels(3)**|**Fast channels(4)**|**Slow channels(5)**|
|8 bits|47|4.35E-08|5.31E-08|7.36E-08|
||68|4.47E-08|5.48E-08|7.47E-08|
||100|4.72E-08|5.79E-08|7.63E-08|
||150|5.33E-08|6.35E-08|7.88E-08|
||220|6.26E-08|7.26E-08|8.47E-08|
||330|7.84E-08|8.80E-08|9.48E-08|
||470|9.80E-08|1.07E-07|1.14E-07|
||680|1.28E-07|1.39E-07|1.43E-07|
||1000|1.76E-07|1.88E-07|1.90E-07|
||1500|2.49E-07|2.66E-07|2.64E-07|
||2200|3.50E-07|3.63E-07|3.63E-07|
||3300|5.09E-07|5.27E-07|5.24E-07|
||4700|7.00E-07|7.28E-07|7.09E-07|
||6800|9.84E-07|1.03E-06|1.00E-06|
||10000|1.43E-06|1.48E-06|1.44E-06|
||15000|2.10E-06|2.18E-06|2.11E-06|
|6 bits|47|3.79E-08|4.58E-08|5.74E-08|
||68|3.88E-08|4.69E-08|5.81E-08|
||100|4.09E-08|4.89E-08|5.93E-08|
||150|4.48E-08|5.25E-08|6.14E-08|
||220|5.07E-08|5.81E-08|6.58E-08|
||330|6.04E-08|6.79E-08|7.46E-08|
||470|7.37E-08|8.10E-08|8.60E-08|
||680|9.31E-08|1.01E-07|1.04E-07|
||1000|1.23E-07|1.32E-07|1.34E-07|
||1500|1.71E-07|1.82E-07|1.82E-07|
||2200|2.39E-07|2.50E-07|2.49E-07|
||3300|3.43E-07|3.57E-07|3.49E-07|
||4700|4.72E-07|4.92E-07|4.81E-07|
||6800|6.65E-07|6.89E-07|6.68E-07|
||10000|9.54E-07|9.88E-07|9.54E-07|
||15000|1.40E-06|1.45E-06|1.39E-06|



1. Guaranteed by design. 

2. Data valid up to 130 °C, with a 22 pF PCB capacitor and VDDA = 1.62 V. 

DS13313 Rev 4 

197/257 

**STM32H723xE/G** 

**Electrical characteristics** 

3. Direct channels are connected to analog I/Os (PA0_C, PA1_C, PC2_C and PC3_C) to optimize ADC performance. 

4. Fast channels correspond to ADCx_INx[0:5]. 

5. Slow channels correspond to all ADC inputs except for the Direct and Fast channels. 

**Table 85. 12-bit ADC accuracy[(1)(2)]** 

|**Symbol**|**Parameter**|**Conditions**||**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|ET|Total<br>unadjusted<br>error|Direct channel|Single<br>ended|-|3.5|5|±LSB|
||||Differential|-|2.5|3||
|||Fast channel|Single<br>ended|-|3.5|5||
||||Differential|-|2.5|3||
|||Slow channel|Single<br>ended|-|3.5|5||
||||Differential|-|2.5|3||
|EO|Offset error|-||-|+/-2|+/-5||
|EG|Gain error|-||-|TBD<br>(3)|-||
|ED|Differential<br>linearity<br>error|Single ended||-|+/-<br>0.75|+1.5/-<br>1||
|||Differential||-|+/-0.5|+1.25<br>/-1||
|EL|Integral<br>linearity<br>error|Direct channel|Single<br>ended|-|+/-1|+/-2.5||
||||Differential|-|+/-1|+/-2||
|||Fast channel|Single<br>ended|-|+/-1|+/-2.5||
||||Differential|-|+/-1|+/-2||
|||Slow channel|Single<br>ended|-|+/-1|+/-2.5||
||||Differential|-|+/-1|+/-2||
|ENOB|Effective<br>number of<br>bits|Single ended||-|11.2|-|bits|
|||Differential||-|11.5|-||
|SINAD|Signal-to-<br>noise and<br>distortion<br>ratio|Single ended||-|68.9|-|dB|
|||Differential||-|71.1|-||
|SNR|Signal-to-<br>noise ratio|Single ended||-|69.1|-||
|||Differential||-|71.4|-||
|THD|Total<br>harmonic<br>distortion|Single ended||-|-79.6|-||
|||Differential||-|-81.8|-||



198/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

1. Guaranteed by characterization for BGA packages. The maximum values are preliminary data. The values for LQFP packages may be different. 

2. ADC DC accuracy values are measured after internal calibration in Continuous and Discontinuous mode. 

3. TBD stands for “to be defined”. 

## **6.3.23 DAC characteristics** 

**Table 86. DAC characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|VDDA|Analog supply voltage|-||1.8|3.3|3.6|V|
|VREF+|Positive reference voltage|-||1.80|-|VDDA||
|VREF-|Negative reference<br>voltage|-||-|VSSA|-||
|RL|Resistive Load|DAC output buffer<br>ON|connected<br>to VSSA|5|-|-|kΩ|
||||connected<br>to VDDA|25|-|-||
|RO|Output Impedance|DAC output buffer OFF||10.3|13|16||
|RBON|Output impedance<br>sample and hold mode,<br>output buffer ON|DAC output buffer<br>ON|VDD= 2.7 V|-|-|1.6|kΩ|
||||VDD= 2.0 V|-|-|2.6||
|RBOFF|Output impedance<br>sample and hold mode,<br>output buffer OFF|DAC output buffer<br>OFF|VDD= 2.7 V|-|-|17.8|kΩ|
||||VDD= 2.0 V|-|-|18.7||
|CL|Capacitive Load|DAC output buffer OFF||-|-|50|pF|
|CSH||Sample and Hold mode||-|0.1|1|µF|
|VDAC_OUT|Voltage on DAC_OUT<br>output|DAC output buffer ON||0.2|-|VREF+<br>− 0.2|V|
|||DAC output buffer OFF||0|-|VREF+||
|tSETTLING|Settling time (full scale:<br>for a 12-bit code transition<br>between the lowest and<br>the highest input codes<br>when DAC_OUT reaches<br>the final value of ±0.5LSB,<br>±1LSB, ±2LSB, ±4LSB,<br>±8LSB)|Normal mode, DAC<br>output buffer ON,<br>CL ≤50 pF,<br>RL≥ 5㏀|±0.5 LSB|-|2.05|3|µs|
||||±1 LSB|-|1.97|2.87||
||||±2 LSB|-|1.67|2.84||
||||±4 LSB|-|1.66|2.78||
||||±8 LSB|-|1.65|2.7||
|||Normal mode, DAC output buffer<br>OFF, ±1LSB CL=10 pF||-|1.7|2||
|tWAKEUP<br>(2)|Wakeup time from off<br>state (setting the ENx bit<br>in the DAC Control<br>register) until the final<br>value of ±1LSB is reached|Normal mode, DAC output buffer<br>ON, CL ≤50 pF, RL= 5㏀||-|5|7.5|µs|
|||Normal mode, DAC output buffer<br>OFF, CL ≤10 pF|||2|5||
|PSRR|DC VDDAsupply rejection<br>ratio|Normal mode, DAC output buffer<br>ON, CL ≤50 pF, RL= 5㏀||-|−80|−28|dB|



DS13313 Rev 4 

199/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 86. DAC characteristics[(1)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|tSAMP|Sampling time in Sample<br>and Hold mode<br>CL=100 nF<br>(code transition between<br>the lowest input code and<br>the highest input code<br>when DAC_OUT reaches<br>the ±1LSB final value)|MODE<2:0>_V12=100/101<br>(BUFFER ON)||-|0.7|2.6|ms|
|||MODE<2:0>_V12=110<br>(BUFFER OFF)||-|11.5|18.7||
|||MODE<2:0>_V12=111<br>(INTERNAL BUFFER OFF)||-|0.3|0.6|µs|
|Ileak|Output leakage current|-||(3)|||nA|
|CIint|Internal sample and hold<br>capacitor|-||1.8|2.2|2.6|pF|
|tTRIM|Middle code offset trim<br>time|Minimum time to verify the each<br>code||50|-|-|µs|
|Voffset|Middle code offset for 1<br>trim code step|VREF+= 3.6 V||-|850|-|µV|
|||VREF+= 1.8 V||-|425|-||
|IDDA(DAC)|DAC quiescent<br>consumption from VDDA|DAC output buffer<br>ON|No load,<br>middle code<br>(0x800)|-|360|-|µA|
||||No load,<br>worst code<br>(0xF1C)|-|490|-||
|||DAC output buffer<br>OFF|No load,<br>middle/<br>worst code<br>(0x800)|-|20|-||
|||Sample and Hold mode,<br>CSH=100 nF||-|360*TON/<br>(TON+TOFF)<br>(4)|-||
|IDDV(DAC)|DAC consumption from<br>VREF+|DAC output buffer<br>ON|No load,<br>middle code<br>(0x800)|-|170|-||
||||No load,<br>worst code<br>(0xF1C)|-|170|-||
|||DAC output buffer<br>OFF|No load,<br>middle/<br>worst code<br>(0x800)|-|160|-||
|||Sample and Hold mode, Buffer<br>ON, CSH=100 nF (worst code)||-|170*TON/<br>(TON+TOFF)<br>(4)|-||
|||Sample and Hold mode, Buffer<br>OFF, CSH=100 nF (worst code)||-|160*TON/<br>(TON+TOFF)<br>(4)|-||



1. Guaranteed by design unless otherwise specified. 

200/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

2. In buffered mode, the output can overshoot above the final value for low input code (starting from the minimum value). 

3. Refer to _Table 51: I/O static characteristics_ . 

4. TON is the refresh phase duration, while TOFF is the hold phase duration. Refer to the product reference manual for more details. 

**Table 87. DAC accuracy[(1)]** 

|||**Table 87. DAC accuracy(1**|**Table 87. DAC accuracy(1**|||||
|---|---|---|---|---|---|---|---|
|**Symbol**|**Parameter**|**Conditions**||**Min**|**Typ**|**Max**|**Unit**|
|DNL|Differential non<br>linearity(2)|DAC output buffer ON||−2|-|2|LSB|
|||DAC output buffer OFF||−2|-|2||
|-|Monotonicity|10 bits||-|-|-|-|
|INL|Integral non linearity(3)|DAC output buffer ON, CL≤50 pF,<br>RL ≥5㏀||−4|-|4|LSB|
|||DAC output buffer OFF,<br>CL≤ 50 pF, no RL||−4|-|4||
|Offset|Offset error at code<br>0x800(3)|DAC output<br>buffer ON,<br>CL ≤50 pF,<br>RL≥5㏀|VREF+= 3.6 V|-|-|±12|LSB|
||||VREF+= 1.8 V|-|-|±25||
|||DAC output buffer OFF,<br>CL≤ 50 pF, no RL||-|-|±8||
|Offset1|Offset error at code<br>0x001(4)|DAC output buffer OFF,<br>CL≤ 50 pF, no RL||-|-|±5|LSB|
|OffsetCal|Offset error at code<br>0x800 after factory<br>calibration|DAC output<br>buffer ON,<br>CL ≤50 pF,<br>RL≥5㏀|VREF+= 3.6 V|-|-|±5|LSB|
||||VREF+= 1.8 V|-|-|±7||
|Gain|Gain error(5)|DAC output buffer ON,CL≤50 pF,<br>RL≥5㏀||-|-|±1|%|
|||DAC output buffer OFF,<br>CL≤50 pF, no RL||-|-|±1||
|TUE|Total unadjusted error|DAC output buffer ON, CL≤50 pF,<br>RL≥5㏀||-|-|±30|LSB|
|||DAC output buffer OFF, CL ≤<br>50 pF, no RL||||±12||
|TUECal|Total unadjusted error<br>after calibration|DAC output buffer ON, CL≤50 pF,<br>RL≥5㏀||-|-|±23||
|SNR|Signal-to-noise ratio(6)|DAC output buffer ON,CL ≤50 pF,<br>RL≥5㏀, 1 kHz, BW = 500 KHz||-|67.8|-|dB|
|||DAC output buffer OFF,<br>CL≤50 pF, no RL,1 kHz, BW  =<br>500 KHz||-|67.8|-||



DS13313 Rev 4 

201/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 87. DAC accuracy[(1)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|THD|Total harmonic<br>distortion(6)|DAC output buffer ON, CL≤50 pF,<br>RL≥5㏀, 1 kHz|-|−78.6|-|dB|
|||DAC output buffer OFF,<br>CL≤50 pF, no RL, 1 kHz|-|−78.6|-||
|SINAD|Signal-to-noise and<br>distortion ratio(6)|DAC output buffer ON, CL≤50 pF,<br>RL≥5㏀, 1 kHz|-|67.5|-|dB|
|||DAC output buffer OFF,<br>CL≤50 pF, no RL, 1 kHz|-|67.5|-||
|ENOB|Effective number of<br>bits|DAC output buffer ON,<br>CL ≤50 pF, RL≥5㏀, 1 kHz|-|10.9|-|bits|
|||DAC output buffer OFF,<br>CL≤50 pF, no RL, 1 kHz|-|10.9|-||



1. Guaranteed by characterization results. 

2. Difference between two consecutive codes minus 1 LSB. 

3. Difference between the value measured at Code i and the value measured at Code i on a line drawn between Code 0 and last Code 4095. 

4. Difference between the value measured at Code (0x001) and the ideal value. 

5. Difference between the ideal slope of the transfer function and the measured slope computed from code 0x000 and 0xFFF when the buffer is OFF, and from code giving 0.2 V and (VREF+ - 0.2 V) when the buffer is ON. 

6. Signal is −0.5dBFS with Fsampling=1 MHz. 

## **Figure 39. 12-bit buffered /non-buffered DAC** 

**==> picture [332 x 139] intentionally omitted <==**

**----- Start of picture text -----**<br>
Buffered/Non-buffered DAC<br>Buffer(1)<br>R L<br>12-bit  DAC_OUTx<br>digital to<br>analog<br>converter<br>C L<br>ai17157V3<br>**----- End of picture text -----**<br>


1. The DAC integrates an output buffer that can be used to reduce the output impedance and to drive external loads directly without the use of an external operational amplifier. The buffer can be bypassed by configuring the BOFFx bit in the DAC_CR register. 

202/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.24 Voltage reference buffer characteristics** 

**Table 88. VREFBUF characteristics[(1)]** 

|||**Table 88. VREFBUF characteristics(1**|**Table 88. VREFBUF characteristics(1**|**)**||||
|---|---|---|---|---|---|---|---|
|**Symbol**|**Parameter**|**Conditions**||**Min**|**Typ**|**Max**|**Unit**|
|VDDA|Analog supply voltage|Normal mode,<br>VDDA= 3.3 V|VSCALE = 000|2.8|3.3|3.6|V|
||||VSCALE = 001|2.4|-|3.6||
||||VSCALE = 010|2.1|-|3.6||
||||VSCALE = 011|1.8|-|3.6||
|||Degraded mode(2)|VSCALE = 000|1.62|-|2.80||
||||VSCALE = 001|1.62|-|2.40||
||||VSCALE = 010|1.62|-|2.10||
||||VSCALE = 011|1.62|-|1.80||
|VREFBUF<br>_OUT|Voltage Reference<br>Buffer Output, at 30 °C,<br>Iload= 100 µA|Normal mode at 30 °C,<br>Iload= 100 µA|VSCALE = 000|2.4980|2.5000|2.5035||
||||VSCALE = 001|2.0460|2.0490|2.0520||
||||VSCALE = 010|1.8010|1.8040|1.8060||
||||VSCALE = 011|1.4995|1.5015|1.5040||
|||Degraded mode(2)|VSCALE = 000|VDDA−<br>150 mV|-|VDDA||
||||VSCALE = 001|VDDA−<br>150 mV|-|VDDA||
||||VSCALE = 010|VDDA−<br>150 mV|-|VDDA||
||||VSCALE = 011|VDDA−<br>150 mV|-|VDDA||
|TRIM|Trim step resolution|-|-|-|±0.05|±0.1|%|
|CL|Load capacitor|-|-|0.5|1|1.50|µF|
|esr|Equivalent Serial<br>Resistor of CL|-|-|-|-|2|Ω|
|ILOAD|Static load current|-|-|-|-|4|mA|
|Iline_reg|Line regulation|2.8 V ≤ VDDA≤ 3.6 V|Iload= 500 µA|-|200|-|ppm/V|
||||Iload= 4 mA|-|100|-||
|Iload_reg|Load regulation|500 µA ≤ ILOAD≤ 4 mA|Normal mode|-|50|-|ppm/<br>mA|
|Tcoeff|Temperature coefficient|−40 °C < TJ<|+130 °C|-|-|Tcoeff<br>VREFINT<br>+ 100|ppm/<br>°C|
|PSRR|Power supply rejection|DC|-|-|60|-|dB|
|||100KHz|-|-|40|-||



DS13313 Rev 4 

203/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 88. VREFBUF characteristics[(1)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|tSTART|Start-up time|CL=0.5 µF|-|-|300|-|µs|
|||CL=1 µF|-|-|500|-||
|||CL=1.5 µF|-|-|650|-||
|IINRUSH|Control of maximum<br>DC current drive on<br>VREFBUF_OUTduring<br>startup phase(3)|-||-|8|-|mA|
|IDDA<br>(VREFBUF)|VREFBUF<br>consumption from<br>VDDA|ILOAD= 0 µA|-|-|15|25|µA|
|||ILOAD= 500 µA|-|-|16|30||
|||ILOAD= 4 mA|-|-|32|50||



1. Guaranteed by design, unless otherwise specified. 

2. In degraded mode, the voltage reference buffer cannot accurately maintain the output voltage (VDDA−drop voltage). 

3. To properly control VREFBUF IINRUSH current during the startup phase and the change of scaling, VDDA voltage should be in the range of 1.8 V-3.6 V, 2.1 V-3.6 V, 2.4 V-3.6 V and 2.8 V-3.6 V for VSCALE = 011, 010, 001 and 000, respectively. 

## **6.3.25 Analog temperature sensor characteristics** 

**Table 89. Temperature sensor characteristics** 

|**Symbol**|**Parameter**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|TL<br>(1)|VSENSElinearity with temperature|-|-|±3|°C|
|Avg_Slope(2)|Average slope|-|2|-|mV/°C|
|V30<br>(3)|Voltage at 30°C ± 5 °C|-|0.62|-|V|
|tstart_run|Startup time in Run mode (buffer startup)|-|-|25.2|µs|
|tS_temp<br>(1)|ADC sampling time when reading the temperature|9|-|-||
|Isens<br>(1)|Sensor consumption|-|0.18|0.31|µA|
|Isensbuf<br>(1)|Sensor buffer consumption|-|3.8|6.5||



1. Guaranteed by design. 

2. Guaranteed by characterization results. 

3. Measured at VDDA = 3.3 V ± 10 mV. The V30 ADC conversion result is stored in the TS_CAL1 byte. 

**Table 90. Temperature sensor calibration values** 

|**Symbol**|**Parameter**|**Memory address**|
|---|---|---|
|TS_CAL1|Temperature sensor raw data acquired value at<br>30 °C, VDDA=3.3 V|0x1FF1 E820 -0x1FF1 E821|
|TS_CAL2|Temperature sensor raw data acquired value at<br>130 °C, VDDA=3.3 V|0x1FF1 E840 - 0x1FF1 E841|



204/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.26 Digital temperature sensor characteristics** 

**Table 91. Digital temperature sensor characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fDTS<br>(2)|Output Clock frequency|-|500|750|1150|kHz|
|TLC<br>(2)|Temperature linearity coefficient|VOS2|1660|2100|2750|Hz/°<br>C|
|TTOTAL_ERROR<br>(2)|Temperature offset<br>measurement, all VOS|TJ= −40°C to<br>30°C|−13|-|4|°C|
|||TJ= 30°C to<br>Tjmax|−7|-|2||
|TVDD_CORE|Additional error due to supply<br>variation|VOS2|0|-|0|°C|
|||VOS0, VOS1,<br>VOS3|−1|-|1||
|tTRIM|Calibration time|-|-|-|2|ms|
|tWAKE_UP|Wake-up time from off state until<br>DTS ready bit is set|-|-|67|116.00|μs|
|IDDCORE_DTS|DTS consumption on<br>VDD_CORE|-|8.5|30|70.0|μA|



1. Guaranteed by design, unless otherwise specified. 

2. Guaranteed by characterization results. 

## **6.3.27 Temperature and VBAT monitoring** 

**Table 92. VBAT monitoring characteristics** 

|**Symbol**|**Parameter**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|R|Resistor bridge for VBAT|-|26|-|KΩ|
|Q|Ratio on VBATmeasurement|-|4|-|-|
|Er(1)|Error on Q|–10|-|+10|%|
|tS_vbat<br>(1)|ADC sampling time when reading VBATinput|9|-|-|µs|
|VBAThigh|High supply monitoring|-|3.55|-|V|
|VBATlow|Low supply monitoring|-|1.36|-||



1. Guaranteed by design. 

**Table 93. VBAT charging characteristics** 

|**Symbol**|**Parameter**|**Condition**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|RBC|Battery charging resistor|VBRS in PWR_CR3= 0|-|5|-|KΩ|
|||VBRS in PWR_CR3= 1||1.5|-||



DS13313 Rev 4 

205/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 94. Temperature monitoring characteristics** 

|**Symbol**|**Parameter**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|TEMPhigh|High temperature monitoring|-|117|-|°C|
|TEMPlow|Low temperature monitoring|-|**–**25|-||



## **6.3.28 Voltage booster for analog switch** 

**Table 95. Voltage booster for analog switch characteristics[(1)]** 

|**Symbol**|**Parameter**|**Condition**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VDD|Supply voltage|-|1.62|2.6|3.6|V|
|tSU(BOOST)|Booster startup time|-|-|-|50|µs|
|IDD(BOOST)|Booster consumption|1.62 V ≤ VDD≤ 2.7 V|-|-|125|µA|
|||2.7 V < VDD< 3.6 V|-|-|250||



1. Guaranteed by characterization results. 

## **6.3.29 Comparator characteristics** 

**Table 96. COMP characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VDDA|Analog supply voltage|-|1.62|3.3|3.6|V|
|VIN|Comparator input voltage<br>range|-|0|-|VDDA||
|VBG|Scaler input voltage|-|(2)||||
|VSC|Scaler offset voltage|-|-|±5|±10|mV|
|IDDA(SCALER)|Scaler static consumption<br>from VDDA|BRG_EN=0 (bridge disable)|-|0.2|0.3|µA|
|||BRG_EN=1 (bridge enable)|-|0.8|1||
|tSTART_SCALER|Scaler startup time|-|-|140|250|µs|
|tSTART|Comparator startup time to<br>reach propagation delay<br>specification|High-speed mode|-|2|5|µs|
|||Medium mode|-|5|20||
|||Ultra-low-power mode|-|15|80||
|tD<br>(3)|Propagation delay for<br>200 mV step with 100 mV<br>overdrive|High-speed mode|-|50|80|ns|
|||Medium mode|-|0.5|0.9|µs|
|||Ultra-low-power mode|-|2.5|7||
||Propagation delay for step<br>> 200 mV with 100 mV<br>overdrive only on positive<br>inputs|High-speed mode|-|50|120|ns|
|||Medium mode|-|0.5|1.2|µs|
|||Ultra-low-power mode|-|2.5|7||
|Voffset|Comparator offset error|Full common mode range|-|±5|±20|mV|



206/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 96. COMP characteristics[(1)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|Vhys|Comparator hysteresis|No hysteresis||-|0|-|mV|
|||Low hysteresis||4|10|22||
|||Medium hysteresis||8|20|37||
|||High hysteresis||16|30|52||
|IDDA(COMP)|Comparator consumption<br>from VDDA|Ultra-low-<br>power mode|Static|-|400|600|nA|
||||With 50 kHz<br>±100 mV overdrive<br>square signal|-|800|-||
|||Medium mode|Static|-|5|7|µA|
||||With 50 kHz<br>±100 mV overdrive<br>square signal|-|6|-||
|||High-speed<br>mode|Static|-|70|100||
||||With 50 kHz<br>±100 mV overdrive<br>square signal|-|75|-||



1. Guaranteed by design, unless otherwise specified. 

2. Refer to _Table 17: Embedded reference voltage_ . 

3. Guaranteed by characterization results. 

## **6.3.30 Operational amplifier characteristics** 

**Table 97. Operational amplifier characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VDDA|Analog supply voltage<br>Range|-|2|3.3|3.6|V|
|CMIR|Common Mode Input<br>Range|-|0|-|VDDA||
|VIOFFSET|Input offset voltage|25°C, no load on output|-|-|±1.5|mV|
|||All voltages and<br>temperature, no load|-|-|±2.5||
|ΔVIOFFSET|Input offset voltage drift|-|-|±3.0|-|μV/°C|
|TRIMOFFSETP<br>TRIMLPOFFSETP|Offset trim step at low<br>common input voltage<br>(0.1*VDDA)|-|-|1.1|1.5|mV|
|TRIMOFFSETN<br>TRIMLPOFFSETN|Offset trim step at high<br>common input voltage<br>(0.9*VDDA)|-|-|1.1|1.5||
|ILOAD|Drive current|-|-|-|500|μA|
|ILOAD_PGA|Drive current in PGA mode|-|-|-|270||



DS13313 Rev 4 

207/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 97. Operational amplifier characteristics[(1)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|CLOAD|Capacitive load|-||-|-|50|pF|
|CMRR|Common mode rejection<br>ratio|-||-|80|-|dB|
|PSRR|Power supply rejection<br>ratio|CLOAD≤ 50pf /<br>RLOAD≥ 4 kΩ(2)at 1 kHz,<br>Vcom=VDDA/2||50|66|-|dB|
|GBW|Gain bandwidth for high<br>supply range|200 mV ≤ Output dynamic<br>range ≤ VDDA- 200 mV||4|7.3|12.3|MHz|
|SR|Slew rate (from 10% and<br>90% of output voltage)|Normal mode||-|3|-|V/µs|
|||High-speed mode||-|24|-||
|AO|Open loop gain|200 mV ≤ Output dynamic<br>range ≤ VDDA- 200 mV||59|90|129|dB|
|φm|Phase margin|-||-|55|-|°|
|GM|Gain margin|-||-|12|-|dB|
|VOHSAT|High saturation voltage|Iload=max or RLOAD=min,<br>Input at VDDA||VDDA<br>−100 mV|-|-|mV|
|VOLSAT|Low saturation voltage|Iload=max or RLOAD=min,<br>Input at 0 V||-|-|100||
|tWAKEUP|Wake up time from OFF<br>state|Normal<br>mode|CLOAD≤ 50pf,<br>RLOAD≥ 4 kΩ,<br>follower<br>configuration|-|0.8|3.2|µs|
|||High<br>speed<br>mode|CLOAD≤ 50pf,<br>RLOAD≥ 4 kΩ,<br>follower<br>configuration|-|0.9|2.8||
|PGA gain|Non inverting gain error<br>value|PGA gain = 2||−1|-|1|%|
|||PGA gain = 4||−2|-|2||
|||PGA gain = 8||−2.5|-|2.5||
|||PGA gain = 16||−3|-|3||
||Inverting gain error value|PGA gain = 2||−1|-|1||
|||PGA gain = 4||−1|-|1||
|||PGA gain = 8||−2|-|2||
|||PGA gain = 16||−3|-|3||
||External non-inverting gain<br>error value|PGA gain = 2||−1|-|1||
|||PGA gain = 4||−3|-|3||
|||PGA gain = 8||−3.5|-|3.5||
|||PGA gain = 16||−4|-|4||



208/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 97. Operational amplifier characteristics[(1)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|Rnetwork|R2/R1 internal resistance<br>values in non-inverting<br>PGA mode(3)|PGA Gain=2||-|10/10|-|kΩ/<br>kΩ|
|||PGA Gain=4||-|30/10|-||
|||PGA Gain=8||-|70/10|-||
|||PGA Gain=16||-|150/10|-||
||R2/R1 internal resistance<br>values in inverting PGA<br>mode(3)|PGA Gain = -1||-|10/10|-||
|||PGA Gain = -3||-|30/10|-||
|||PGA Gain = -7||-|70/10|-||
|||PGA Gain = -15||-|150/10|-||
|Delta R|Resistance variation (R1<br>or R2)|-||−15|-|15|%|
|PGA BW|PGA bandwidth for<br>different non inverting gain|Gain=2||-|GBW/2|-|MHz|
|||Gain=4||-|GBW/4|-||
|||Gain=8||-|GBW/8|-||
|||Gain=16||-|GBW/16|-||
||PGA bandwidth for<br>different inverting gain|Gain = -1||-|5.00|-|MHz|
|||Gain = -3||-|3.00|-||
|||Gain = -7||-|1.50|-||
|||Gain = -15||-|0.80|-||
|en|Voltage noise density|at<br>1 KHz|output loaded<br>with 4 kΩ|-|140|-|nV/√<br>Hz|
|||at<br>10 KHz||-|55|-||
|IDDA(OPAMP)|OPAMP consumption from<br>VDDA|Normal<br>mode|no Load,<br>quiescent mode,<br>follower|-|570|1000|µA|
|||High-<br>speed<br>mode||-|610|1200||



1. Guaranteed by design, unless otherwise specified. 

2. RLOAD is the resistive load connected to VSSA or to VDDA. 

3. R2 is the internal resistance between the OPAMP output and th OPAMP inverting input. R1 is the internal resistance between the OPAMP inverting input and ground. PGA gain = 1 + R2/R1. 

DS13313 Rev 4 

209/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.31 Digital filter for Sigma-Delta Modulators (DFSDM) characteristics** 

Unless otherwise specified, the parameters given in _Table 98_ for DFSDM are derived from tests performed under the ambient temperature, fPCLKx frequency and supply voltage conditions summarized in _Table 12: General operating conditions_ . 

- Output speed is set to OSPEEDRy[1:0] = 10 

- Capacitive load CL = 30 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output alternate function characteristics (DìFSDM_CKINx, DFSDM_DATINx, DFSDM_CKOUT for DFSDM). 

**Table 98. DFSDM measured timing** 

|**Symbol**|**Parameter**|**Conditions**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|---|
|fDFSDMCLK|DFSDM<br>clock|1.62 < VDD< 3.6 V||-|-|(1)|MHz|
|fCKIN<br>(1/TCKIN)|Input clock<br>frequency|SPI mode<br>(SITP[1:0] = 0,1),<br>External clock mode<br>(SPICKSEL[1:0] = 0)||-|-|20||
|||SPI mode<br>(SITP[1:0] = 0,1),<br>Internal clock mode<br>(SPICKSEL[1:0] # 0)||-|-|20||
|fCKOUT|Output clock<br>frequency|1.62 < VDD< 3.6 V||-|-|20||
|DuCyCKOUT|Output clock<br>frequency<br>duty cycle|1.62 < VDD<br>< 3.6 V|Even<br>division,<br>CKOUTDIV<br>= n, 1, 3, 5..|45|50|55|%|
||||Odd<br>division,<br>CKOUTDIV<br>= n, 2, 4, 6..|(((n/2+1)/(n+1))<br>*100)−5|(((n/2+1)/(n+1))<br>*100)|(((n/2+1)/(n+1))<br>*100)+5||



210/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 98. DFSDM measured timing (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|twh(CKIN)<br>twl(CKIN)|Input clock<br>high and low<br>time|SPI mode<br>(SITP[1:0] = 0,1),<br>External clock mode<br>(SPICKSEL[1:0] = 0)|TCKIN/2−0.5|TCKIN/2|-|ns|
|tsu|Data input<br>setup time|SPI mode<br>(SITP[1:0] = 0,1),<br>External clock mode<br>(SPICKSEL[1:0] = 0)|2|-|-||
|th|Data input<br>hold time|SPI mode<br>(SITP[1:0] = 0,1),<br>External clock mode<br>(SPICKSEL[1:0] = 0)|1|-|-||
|TManchester|Manchester<br>data period<br>(recovered<br>clock period)|Manchester mode<br>(SITP[1:0] = 2,3),<br>Internal clock mode<br>(SPICKSEL[1:0] # 0)|(CKOUTDIV+1)<br>* TDFSDMCLK|-|(2*CKOUTDIV)<br>* TDFSDMCLK||



1. The maximum DFSDM kernel clock frequency is specified in the RCC chapter of the reference manual (RM0468). 

DS13313 Rev 4 

211/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 40. Channel transceiver timing diagrams** 

**==> picture [423 x 563] intentionally omitted <==**

**----- Start of picture text -----**<br>
(SPICKSEL=0)<br>twl twh tr tf<br>tsu th<br>SITP = 00<br>tsu th<br>SITP = 01<br>SPICKSEL=3<br>SPICKSEL=2<br>SPICKSEL=1<br>twl twh tr tf<br>tsu th<br>SITP = 0<br>tsu th<br>SITP = 1<br>SITP = 2<br>SITP = 3<br>recovered clock<br>recovered data 0 0 1 1 0<br>MS30766V2<br>DFSDM_CKINy<br>DFSDM_DATINy<br>SPI timing : SPICKSEL = 0<br>DFSDM_CKOUT<br>SPI timing : SPICKSEL = 1, 2, 3<br>DFSDM_DATINy<br>DFSDM_DATINy<br>Manchester timing<br>**----- End of picture text -----**<br>


212/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.32 Camera interface (DCMI) timing specifications** 

Unless otherwise specified, the parameters given in _Table 99_ for DCMI are derived from tests performed under the ambient temperature, fHCLK frequency and VDD supply voltage summarized in _Table 12: General operating conditions_ , with the following configuration: 

- DCMI_PIXCLK polarity: falling 

- DCMI_VSYNC and DCMI_HSYNC polarity: high 

- Data formats: 14 bits 

- Capacitive load CL=30 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- VOS level set to VOS0 

**Table 99. DCMI characteristics[(1)]** 

||**Table 99. DCMI characteristics(1)**||||
|---|---|---|---|---|
|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|-|Frequency ratio DCMI_PIXCLK/fHCLK|-|0.4|-|
|DCMI_PIXCLK|Pixel Clock input|-|110|MHz|
|Dpixel|Pixel Clock input duty cycle|30|70|%|
|tsu(DATA)|Data input setup time|2|-|ns|
|th(DATA)|Data hold time|1|-||
|tsu(HSYNC),<br>tsu(VSYNC)|DCMI_HSYNC/ DCMI_VSYNC input setup time|2|-||
|th(HSYNC),<br>th(VSYNC)|DCMI_HSYNC/ DCMI_VSYNC input hold time|1|-||



1. Guaranteed by characterization results. 

## **Figure 41. DCMI timing diagram** 

**==> picture [359 x 165] intentionally omitted <==**

**----- Start of picture text -----**<br>
1/DCMI_PIXCLK<br>DCMI_PIXCLK<br>tsu(HSYNC) th(HSYNC)<br>DCMI_HSYNC<br>tsu(VSYNC) th(HSYNC)<br>DCMI_VSYNC<br>tsu(DATA) th(DATA)<br>DATA[0:13]<br>MS32414V2<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

213/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.33 Parallel synchronous slave interface (PSSI) characteristics** 

Unless otherwise specified, the parameters given in _Table 100_ and _Table 101_ for PSSI are derived from tests performed under the ambient temperature, fHCLK frequency and VDD supply voltage summarized in _Table 12: General operating conditions_ . 

**Table 100. PSSI transmit characteristics[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|-|Frequency ratio<br>PSSI_PDCK/fHCLK|-|0.4|-|
|PSSI_PDCK|PSSI Clock input|-|50|MHz|
|||-|35(2)||
|Dpixel|PSSI Clock input duty cycle|30|70|%|
|tov(DATA)|Data output valid time|-|10|ns|
|-|-|-|14(2)||
|toh(DATA)|Data output hold time|4.5|-||
|tov((DE)|DE output valid time|-|10||
|toh(DE)|DE output hold time|4|-||
|tsu(RDY)|RDY input setup time|0|-||
|th(RDY)|RDY input hold time|0|-||



1. Guaranteed by characterization results. 

2. This value is obtained by using PA9, PA10 or PH4 I/O. 

**Table 101. PSSI receive characteristics[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|-|Frequency ratio<br>PSSI_PDCK/fHCLK|-|0.4|-|
|PSSI_PDCK|PSSI Clock input|-|110|MHz|
|Dpixel|PSSI Clock input duty cycle|30|70|%|
|tsu(DATA)|Data input setup time|1.5|-|ns|
|th(DATA)|Data input hold time|0.5|-||
|tsu((DE)|DE input setup time|2|-||
|th(DE)|DE input hold time|1|-||
|tov(RDY)|RDY output valid time|-|15||
|toh(RDY)|RDY output hold time|5.5|-||



1. Guaranteed by characterization results. 

214/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.34 LCD-TFT controller (LTDC) characteristics** 

Unless otherwise specified, the parameters given in _Table 102_ for LCD-TFT are derived from tests performed under the ambient temperature, fHCLK frequency and VDD supply voltage summarized in _Table 12: General operating conditions_ , with the following configuration: 

- LCD_CLK polarity: high 

- LCD_DE polarity: low 

- LCD_VSYNC and LCD_HSYNC polarity: high 

- Pixel formats: 24 bits 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Capacitive load CL=30 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- HSLV activated when VDD ≤ 2.7 V 

- VOS level set to VOS0 

**Table 102. LTDC characteristics[(1)]** 

|**Symbol**||**Parameter**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fCLK|LTDC clock<br>output<br>frequency|2.7<VDD<3.6 V, 20 pF||-|150|MHz|
|||2.7<VDD<3.6 V|||133||
|||1.62<VDD<3.6 V|||90/76.5(2)||
|DCLK|LTDC clock output||duty cycle|45|55|%|
|tw(CLKH),<br>tw(CLKL)|Clock High time, l||ow time|tw(CLK)//2−0.5|tw(CLK)/2+0.5|ns|
|tv(DATA)|Data output valid time||2.7<VDD<3.6 V|-|2.0||
||||1.62<VDD<3.6 V||2.5/6.5(2)||
|th(DATA)|Data output hold time|||0|-||
|tv(HSYNC),<br>tv(VSYNC),<br>tv(DE)|HSYNC/VSYNC/DE output<br>valid time||2.7<VDD<3.6 V|-|1.5||
||||1.62<VDD<3.6 V|-|2.0||
|th(HSYNC),<br>th(VSYNC),<br>th(DE)|HSYNC/VSYNC/DE output hold time|||0|-||



1. Guaranteed by characterization results. 

2. This value is valid when PA[9], PA[10], PA[11], PA[12], PA[15], PB[11], PH[4], PJ[8], PJ[9], PJ[10], PJ[11], PK[0], PK[1] or PK[2] is used. 

DS13313 Rev 4 

215/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 42. LCD-TFT horizontal timing diagram** 

**==> picture [357 x 254] intentionally omitted <==**

**----- Start of picture text -----**<br>
tCLK<br>LCD_CLK<br>LCD_VSYNC<br>tv(HSYNC) tv(HSYNC)<br>LCD_HSYNC<br>tv(DE) th(DE)<br>LCD_DE<br>tv(DATA)<br>LCD_R[0:7]<br>LCD_G[0:7] Pixel Pixel Pixel<br>LCD_B[0:7] 1 2 N<br>th(DATA)<br>HSYNC Horizontal Active width Horizontal<br>width back porch back porch<br>One line<br>MS32749V1<br>**----- End of picture text -----**<br>


## **Figure 43. LCD-TFT vertical timing diagram** 

**==> picture [351 x 189] intentionally omitted <==**

**----- Start of picture text -----**<br>
tCLK<br>LCD_CLK<br>tv(VSYNC) tv(VSYNC)<br>LCD_VSYNC<br>LCD_R[0:7]<br>LCD_G[0:7] M lines data<br>LCD_B[0:7]<br>VSYNC Vertical Active width Vertical<br>width back porch back porch<br>One frame<br>MS32750V1<br>**----- End of picture text -----**<br>


216/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.35 Timer characteristics** 

The parameters given in _Table 103_ are guaranteed by design. 

Refer to _Section 6.3.16: I/O port characteristics_ for details on the input/output alternate function characteristics (output compare, input capture, external clock, PWM output). 

**Table 103. TIMx characteristics[(1)(2)]** 

|**Symbol**|**Parameter**|**Conditions(3)**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|tres(TIM)|Timer resolution time|AHB/APBx prescaler=1<br>or 2 or 4, fTIMxCLK=<br>275 MHz|1|-|tTIMxCLK|
|||AHB/APBx<br>prescaler>4, fTIMxCLK=<br>137.5 MHz|1|-|tTIMxCLK|
|fEXT|Timer external clock<br>frequency on CH1 to CH4|fTIMxCLK= 240 MHz|0|fTIMxCLK/2|MHz|
|ResTIM|Timer resolution||-|16/32|bit|
|tMAX_COUNT|Maximum possible count<br>with 32-bit counter|-|-|65536 ×<br>65536|tTIMxCLK|



1. TIMx is used as a general term to refer to the TIM1 to TIM17 timers. 

2. Guaranteed by design. 

3. The maximum timer frequency on APB1 or APB2 is up to 275 MHz, by setting the TIMPRE bit in the RCC_CFGR register, if APBx prescaler is 1 or 2 or 4, then TIMxCLK = rcc_hclk1, otherwise TIMxCLK = 4x F or TIMxCLK = 4x F . rcc_pclkx1 rcc_pclkx2 

## **6.3.36 Low-power timer characteristics** 

The parameters given in _Table 104_ are guaranteed by design. 

Refer to _Section 6.3.16: I/O port characteristics_ for details on the input/output alternate function characteristics (output compare, input capture, external clock, PWM output). 

**Table 104. LPTIMx characteristics[(1)(2)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tres(TIM)|Timer resolution time|1|-|tTIMxCLK|
|fLPTIMxCLK|Timer kernel clock|0|137.5|MHz|
|fEXT|Timer external clock frequency on Input1 and<br>Input2|0|fLPTIMxCLK/2||
|ResTIM|Timer resolution|-|16|bit|
|tMAX_COUNT|Maximum possible count|-|65536|tTIMxCLK|



1. LPTIMx is used as a general term to refer to the LPTIM1 to LPTIM5 timers. 

2. Guaranteed by design. 

DS13313 Rev 4 

217/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **6.3.37 Communication interfaces** 

## **I[2] C interface characteristics** 

The I[2] C interface meets the timings requirements of the I[2] C-bus specification and user manual revision 03 for: 

- Standard-mode (Sm): with a bit rate up to 100 kbit/s 

- Fast-mode (Fm): with a bit rate up to 400 kbit/s 

- Fast-mode Plus (Fm+): with a bit rate up to 1 Mbit/s. 

The I[2] C timings requirements are guaranteed by design when the I[2] C peripheral is properly configured (refer to RM0399 reference manual) and when the i2c_ker_ck frequency is greater than the minimum shown in the table below: 

**Table 105. Minimum i2c_ker_ck frequency in all I[2] C modes** 

|**Symbol**|**Parameter**|**Condition**|**Condition**|**Min**|**Unit**|
|---|---|---|---|---|---|
|f(I2CCLK)|I2CCLK<br>frequency|Standard-mode|-|2|MHz|
|||Fast-mode|Analog Filtre ON<br>DNF=0|8||
||||Analog Filtre OFF<br>DNF=1|9||
|||Fast-mode Plus|Analog Filtre ON<br>DNF=0|17||
||||Analog Filtre OFF<br>DNF=1|16|-|



The SDA and SCL I/O requirements are met with the following restrictions: 

- The SDA and SCL I/O pins are not “true” open-drain. When configured as open-drain, the PMOS connected between the I/O pin and VDD is disabled, but still present. 

- The 20 mA output drive requirement in Fast-mode Plus is not supported. This limits the maximum load CLoad supported in Fm+, which is given by these formulas: 

tr(SDA/SCL)=0.8473xRP * CLoad 

- RP(min)= (VDD-VOL(max))/IOL(max) 

Where RP is the I2C lines pull-up. Refer to _Section 6.3.16: I/O port characteristics_ for the I[2] C I/Os characteristics. 

All I[2] C SDA and SCL I/Os embed an analog filter. Refer to the table below for the analog filter characteristics: 

**Table 106. I[2] C analog filter characteristics[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|
|tAF|Maximum pulse width of spikes that<br>are suppressed by analog filter|50(2)|80(3)|ns|



1. Guaranteed by characterization results. 

2. Spikes with widths below tAF(min) are filtered. 

3. Spikes with widths above tAF(max) are not filtered. 

218/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **USART interface characteristics** 

Unless otherwise specified, the parameters given in _Table 107_ for USART are derived from tests performed under the ambient temperature, fPCLKx frequency and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Capacitive load CL = 30 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output alternate function characteristics (NSS, CK, TX, RX for USART). 

**Table 107. USART characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fCK|USART clock frequency|Master mode,<br>1.62 V < VDD< 3.6 V|-|-|17.0|MHz|
|||Slave receiver mode,<br>1.62 V < VDD< 3.6 V|||45.0||
|||Slave transmitter mode,<br>1.62 V < VDD< 3.6 V|-|-|27.0||
|||Slave transmitter mode,<br>2.5 V < VDD< 3.6 V|||37.0||
|tsu(NSS)|NSS setup time|Slave mode|tker+1|-|-|ns|
|th(NSS)|NSS hold time|Slave mode|2|-|-||
|tw(CKH),<br>tw(CKL)|CK high and low time|Master mode|1/fCK/2-2|1/fCK/2|1/fCK/2+2||
|tsu(RX)|Data input setup time|Master mode|16|-|-||
|||Slave mode|1.0|-|-||
|th(RX)|Data input hold time|Master mode|0|-|-||
|||Slave mode|2.0|-|-||
|tv(TX)|Data output valid time|Slave mode, ,<br>1.62 V < VDD< 3.6 V|-|12.0|18||
|||Slave mode, ,<br>2.5 V < VDD< 3.6 V|-|12.0|13.5||
|||Master mode|-|0.5|1||
|th(TX)|Data output hold time|Slave mode|9|-|-||
|||Master mode|0|-|-||



1. Guaranteed by characterization results. 

DS13313 Rev 4 

219/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 44. USART timing diagram in master mode** 

**==> picture [405 x 207] intentionally omitted <==**

**----- Start of picture text -----**<br>
1/fCK<br>CPHA = 0<br>CPOL = 0<br>CPHA = 0<br>CPOL = 1<br>CPHA = 1<br>CPOL = 0<br>CPHA = 1<br>CPOL = 1<br>tw(CKH)<br>tsu(RX) tw(CKL)<br>RX<br>INPUT MSB IN BIT6 IN LSB IN<br>th(RX)<br>TX<br>MSB OUT BIT1 OUT LSB OUT<br>OUTPUT<br>tv(TX) th(TX)<br>MSv65386V4<br>CK output<br>CK output<br>**----- End of picture text -----**<br>


1. Measurement points are done at 0.5VDD and with external CL = 30 pF. 

## **Figure 45. USART timing diagram in slave mode** 

**==> picture [405 x 216] intentionally omitted <==**

**----- Start of picture text -----**<br>
NSS<br>input<br>1/f CK t h(NSS)<br>t su(NSS) t w(CKH)<br>CPHA = 0<br>CPOL = 0<br>CPHA = 0<br>CPOL = 1<br>t w(CKL) t v(TX) t h(TX)<br>TX output First bit OUT Next bits OUT Last bit OUT<br>t h(RX)<br>t su(RX)<br>RX input First bit IN Next bits IN Last bit IN<br>MSv65387V4<br>CK input<br>**----- End of picture text -----**<br>


220/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **SPI interface characteristics** 

Unless otherwise specified, the parameters given in _Table 108_ for SPI are derived from tests performed under the ambient temperature, fPCLKx frequency and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Capacitive load CL = 30 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- HSLV activated when VDD ≤ 2.7 V 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output alternate function characteristics (SS, SCK, MOSI, MISO for SPI). 

**Table 108. SPI characteristics[(1)(2)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fSCK|SPI clock frequency|Master mode,<br>2.7 V < VDD< 3.6 V, SPI1, 2, 3|-|-|125|MHz|
|||Master mode,<br>1.62 V < VDD< 3.6 V, SPI1, 2,<br>3|||80/66(3)||
|||Master mode,<br>1.62 V < VDD< 3.6 V, SPI4, 5,<br>6|||68.5||
|||Slave receiver mode,<br>1.62 V < VDD< 3.6 V, SPI1, 2,<br>3|||100||
|||Slave receiver mode,<br>1.62 V < VDD< 3.6 V, SPI4, 5,<br>6|||68.5||
|||Slave mode transmitter/full<br>duplex, 2.7 V < VDD< 3.6 V|||45||
|||Slave mode transmitter/full<br>duplex, 1.62 V < VDD< 3.6 V|||42.5/31(4)||
|tsu(NSS)|NSS setup time|Slave mode|2|-|-|-|
|th(NSS)|NSS hold time|Slave mode|1|-|-||
|tw(SCKH),<br>tw(SCKL)|SCK high and low time|Master mode|tSCK/2-1(5)|tSCK/2(5)|tSCK/2+1(5)||



DS13313 Rev 4 

221/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 108. SPI characteristics[(1)(2)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|tsu(MI)|Data input setup time|Master mode|2.5|-|-|ns|
|tsu(SI)||Slave mode|1|-|-||
|th(MI)|Data input hold time|Master mode|3|-|-||
|th(SI)||Slave mode|1.5|-|-||
|ta(SO)|Data output access time|Slave mode|9|13|27||
|tdis(SO)|Data output disable time|Slave mode|0|1|5||
|tv(SO)|Data output valid time|Slave mode,<br>2.7 V < VDD< 3.6 V|-|7.5|11||
|||Slave mode,<br>1.62 V < VDD< 3.6 V|-|7.5|12/16(4)||
|tv(MO)||Master mode,<br>1.62 V < VDD< 3.6 V|-|1|1.5/5.5(6)||
|th(SO)|Data output hold time|Slave mode|7|-|-||
|th(MO)||Master mode|0.5|-|-||



1. Guaranteed by characterization results. 

2. The values given in the above table might be degraded when PC3_C/PC2_C I/Os are used (not available on all packages). 

3. This value is obtained by using PA9 or PA12 I/O. 

4. This value is obtained by using PC2 or PJ11 I/O. 

5. tSCK = tker_ck * baud rate prescaler. 

6. This value is obtained by using PC3 or PJ10 I/O. 

## **Figure 46. SPI timing diagram - slave mode and CPHA = 0** 

**==> picture [461 x 234] intentionally omitted <==**

**----- Start of picture text -----**<br>
NSS input<br>t c(SCK) th(NSS)<br>t su(NSS) t w(SCKH)<br>CPHA=0<br>CPOL=0<br>CPHA=0<br>CPOL=1<br>t a(SO) t v(SO) t h(SO) t dis(SO)<br>MISO output First bit OUT Next bits OUT Last bit OUT<br>t su(SI) t h(SI)<br>MOSI input First bit IN Next bits IN Last bit IN<br>MSv41658V2<br>t w(SCKL)<br>SCK input<br>**----- End of picture text -----**<br>


222/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 47. SPI timing diagram - slave mode and CPHA = 1** 

**==> picture [461 x 226] intentionally omitted <==**

**----- Start of picture text -----**<br>
NSS input<br>t h(NSS)<br>CPHA=1<br>CPOL=0<br>CPHA=1<br>CPOL=1<br>ta(SO) tdis(SO)<br>MISO output First bit OUT Next bits OUT Last bit OUT<br>t su(SI) t h(SI)<br>MOSI input First bit IN Next bits IN Last bit IN<br>MSv41659V2<br>t w(SCKH)<br>t h(SO)<br>t c(SCK)<br>t w(SCKL) tv(SO)<br>tsu(NSS)<br>SCK input<br>**----- End of picture text -----**<br>


## **Figure 48. SPI timing diagram - master mode** 

**==> picture [405 x 262] intentionally omitted <==**

**----- Start of picture text -----**<br>
High<br>NSS input<br>CPHA=0<br>CPOL=0<br>CPHA=0<br>CPOL=1<br>CPHA=1<br>CPOL=0<br>CPHA=1<br>CPOL=1<br>tsu(MI) t h(MI)<br>MISO input First bit IN Next bits IN Last bit IN<br>MOSI output First bit OUT Next bits OUT Last bit OUT<br>tv(MO) th(MO)<br>MSv72626V1<br>t c(SCK)<br>tw(SCKH)<br>tw(SCKL)<br>SCK output<br>SCK output<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

223/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **I[2] S Interface characteristics** 

Unless otherwise specified, the parameters given in _Table 109_ for I[2] S  are derived from tests performed under the ambient temperature, fPCLKx frequency and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Capacitive load CL = 30 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- HSLV activated when VDD ≤ 2.7 V 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output alternate function characteristics (CK,SD,WS). 

**Table 109. I[2] S dynamic characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|fMCK|I2S main clock output|-|-|50|MHz|
|||Master transmitter|-|50/40(2)||
|||Master receiver|-|50/40(2)||
|||Slave transmitter|-|41.5/31(3)||
|||Slave receiver|-|50||
|tv(WS)|WS valid time|Master mode|-|2/6(4)|ns|
|th(WS)|WS hold time||1|-||
|tsu(WS)|WS setup time|Slave mode|3|-||
|th(WS)|WS hold time||1|-||
|tsu(SD_MR)|Data input setup time|Master receiver|2.5|-||
|tsu(SD_SR)||Slave receiver|1|-||
|th(SD_MR)|Data input hold time|Master receiver|3|-||
|th(SD_SR)||Slave receiver|1.5|-||
|tv(SD_ST)|Data output valid time|Slave transmitter (after enable<br>edge)|-|12/16(3)||
|tv(SD_MT)||Master transmitter (after<br>enable edge)|-|2/6(5)||
|th(SD_ST)|Data output hold time|Slave transmitter (after enable<br>edge)|6.5|-||
|th(SD_MT)||Master transmitter (after<br>enable edge)|0.5|-||



1. Guaranteed by characterization results. 

2. This value is obtained when PA9 or PA12 are used. 

3. This value is obtained when PC2 is used. 

4. This value is obtained when PA11 or PA15 are used. 

224/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

5. This value is obtained when PC3 is used. 

## **Figure 49. I[2] S slave timing diagram (Philips protocol)[(1)]** 

**==> picture [48 x 54] intentionally omitted <==**

**==> picture [40 x 44] intentionally omitted <==**

**==> picture [41 x 62] intentionally omitted <==**

1. LSB transmit/receive of the previously transmitted byte. No LSB transmit/receive is sent before the first byte. 

**Figure 50. I[2] S master timing diagram (Philips protocol)[(1)]** 

**==> picture [47 x 52] intentionally omitted <==**

**==> picture [42 x 43] intentionally omitted <==**

**==> picture [74 x 76] intentionally omitted <==**

**==> picture [39 x 60] intentionally omitted <==**

1. LSB transmit/receive of the previously transmitted byte. No LSB transmit/receive is sent before the first byte. 

DS13313 Rev 4 

225/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **SAI characteristics** 

Unless otherwise specified, the parameters given in _Table 110_ for SAI are derived from tests performed under the ambient temperature, fPCLKx frequency and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 10 

- Capacitive load  CL = 30 pF 

- IO Compensation cell activated. 

- Measurement points are done at CMOS levels: 0.5VDD 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output 

alternate function characteristics (SCK,SD,WS). 

**Table 110. SAI characteristics[(1)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|fMCK|SAI Main clock output|-|-|50|MHz|
|fCK|SAI clock frequency(2)|Master transmitter, 2.7 V ≤ VDD≤ 3.6 V|-|45||
|||Master transmitter, 1.62 V ≤ VDD≤ 3.6 V|-|32||
|||Master receiver, 1.62 V ≤ VDD≤ 3.6 V|-|32||
|||Slave transmitter, 2.7 V ≤ VDD≤ 3.6 V|-|47.5||
|||Slave transmitter, 1.62 V ≤ VDD≤ 3.6 V|-|41.5||
|||Slave receiver, 1.62 V ≤ VDD≤ 3.6 V|-|50||



226/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 110. SAI characteristics[(1)] (continued)** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Max**|**Unit**|
|---|---|---|---|---|---|
|tv(FS)|FSvalid time|Master mode, 2.7 V ≤ VDD≤ 3.6 V|-|11|ns|
|||Master mode, 1.62 V ≤ VDD≤ 3.6 V|-|15.5||
|tsu(FS)|FSsetup time|Slave mode|2.5|-||
|th(FS)|FShold time|Master mode|6|-||
|||Slave mode|0.5|-||
|tsu(SD_A_MR)|Data input setup time|Master receiver|3|-||
|tsu(SD_B_SR)||Slave receiver|3.5|-||
|th(SD_A_MR)|Data input hold time|Master receiver|3.5|-||
|th(SD_B_SR)||Slave receiver|0|-||
|tv(SD_B_ST)|Data output valid time|Slave transmitter (after enable edge),<br>2.7 V ≤ VDD≤ 3.6 V|-|10.5||
|||Slave transmitter (after enable edge),<br>1.62 V ≤ VDD≤ 3.6 V|-|12||
|th(SD_B_ST)|Data output hold time|Slave transmitter (after enable edge)|6.5|-||
|tv(SD_A_MT)|Data output valid time|Master transmitter (after enable edge),<br>2.7 V ≤ VDD≤ 3.6 V|-|10.5||
|||Master transmitter (after enable edge),<br>1.62 V ≤ VDD≤ 3.6 V|-|14.5||
|th(SD_A_MT)|Data output hold time|Master transmitter (after enable edge)|6|-||



1. Guaranteed by characterization results. 

2. APB clock frequency must be at least twice SAI clock frequency. 

## **Figure 51. SAI master timing waveforms** 

**==> picture [461 x 233] intentionally omitted <==**

**----- Start of picture text -----**<br>
1/fSCK<br>SAI_SCK_X<br>(CKSTR = 0)<br>SAI_SCK_X<br>(CKSTR = 1)<br>th(FS)<br>SAI_FS_X<br>(output)<br>tv(FS) tv(SD_MT) th(SD_MT)<br>SAI_SD_X<br>Slot n Slot n+2<br>(transmit)<br>tsu(SD_MR) th(SD_MR)<br>SAI_SD_X<br>Slot n<br>(receive)<br>MS32771V2<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

227/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**==> picture [183 x 11] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 52. SAI slave timing waveforms<br>**----- End of picture text -----**<br>


**==> picture [458 x 232] intentionally omitted <==**

**----- Start of picture text -----**<br>
1/fSCK<br>SAI_SCK_X<br>(CKSTR = 0)<br>SAI_SCK_X<br>(CKSTR = 1)<br>tw(CKH_X) tw(CKL_X) th(FS)<br>SAI_FS_X<br>(input)<br>tsu(FS) tv(SD_ST) th(SD_ST)<br>SAI_SD_X Slot n Slot n+2<br>(transmit)<br>tsu(SD_SR) th(SD_SR)<br>SAI_SD_X Slot n<br>(receive)<br>MS32772V2<br>**----- End of picture text -----**<br>


## **MDIO characteristics** 

Unless otherwise specified, the parameters given in _Table 111_ for the MDIO are derived from tests performed under the ambient temperature, fPCLKx frequency and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 10 

- I/O Compensation cell activated. 

- Measurement points are done at CMOS levels: 0.5VDD 

- HSLV activated when VDD ≤ 2.7 V 

- VOS level set to VOS0 

**Table 111. MDIO slave timing parameters** 

|**Symbol**|**Parameter**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|FMDC|Management Data Clock|-|-|30|MHz|
|td(MDIO)|Management Data Iput/output output valid time|8|10|18|ns|
|tsu(MDIO)|Management Data Iput/output setup time|1|-|-||
|th(MDIO)|Management Data Iput/output hold time|1|-|-||



228/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Figure 53. MDIO slave timing diagram** 

**==> picture [364 x 157] intentionally omitted <==**

**----- Start of picture text -----**<br>
tMDC)<br>td(MDIO)<br>tsu(MDIO) th(MDIO)<br>MSv40460V1<br>**----- End of picture text -----**<br>


## **SD/SDIO MMC card host interface (SDMMC) characteristics** 

Unless otherwise specified, the parameters given in _Table 112_ and _Table 113_ for SDIO are derived from tests performed under the ambient temperature, fPCLKx frequency and VDD supply voltage summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Capacitive load CL=30 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- HSLV activated when VDD ≤ 2.7 V 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output characteristics. 

**Table 112. Dynamics characteristics: SD / MMC characteristics, VDD = 2.7 to 3.6 V(1)(2)** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fPP|Clock frequency in data transfer<br>mode|-|0|-|120|MHz|
|-|SDIO_CK/fPCLK2 frequency ratio|-|-|-|8/3|-|
|tW(CKL)|Clock low time|fPP=52MHz|8.5|9.5|-|ns|
|tW(CKH)|Clock high time||8.5|9.5|-||
|**CMD, D inputs (referenced to CK) in eMMC legacy/SDR/DDR and SD HS/SDR/DDR mode**|||||||
|tISU|Input setup time HS|-|2.5|-|-|ns|
|tIH|Input hold time HS|-|0.5|-|-||
|tIDW<br>(3)|Input valid window (variable window)|-|1.5|-|-||
|**CMD, D outputs (referenced to CK) in eMMC legacy/SDR/DDR and SD HS/SDR/DDR mode**|||||||
|tOV|Output valid time HS|-|-|5.5|6|ns|
|tOH|Output hold time HS|-|4.5|-|-||



DS13313 Rev 4 

229/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 112. Dynamics characteristics: SD / MMC characteristics, VDD = 2.7 to 3.6 V[(1)(2)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|**CMD, D inputs (referenced to CK) in SD default mode**|||||||
|tISUD|Input setup time SD|-|1.5||-|ns|
|tIHD|Input hold time SD|-|0.5||-||
|**CMD, D outputs (referenced to CK) in SD default mode**|||||||
|tOVD|Output valid default time SD|-|-|1|1|ns|
|tOHD|Output hold default time SD|-|0|-|-||



1. Guaranteed by characterization results. 

2. Above 100 MHz, CL = 20 pF. 

3. The minimum window of time where the data needs to be stable for proper sampling in tuning mode. 

**Table 113. Dynamics characteristics: eMMC characteristics VDD = 1.71V to 1.9V[(1)(2)]** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|fPP|Clock frequency in data transfer<br>mode|-|0|-|85|MHz|
|-|SDIO_CK/fPCLK2 frequency ratio|-|-|-|8/3|-|
|tW(CKL)|Clock low time|fPP=52 MHz|8.5|9.5|-|ns|
|tW(CKH)|Clock high time||8.5|9.5|-||
|**CMD, D inputs (referenced to CK) in eMMC mode**|||||||
|tISU|Input setup time HS|-|1.5|-|-|ns|
|tIH|Input hold time HS|-|1.5|-|-||
|tIDW<br>(3)|Input valid window (variable<br>window)|-|3.5|-|-||
|**CMD, D outputs (referenced to CK) in eMMC mode**|||||||
|tOVD|Output valid time HS|-|-|6|6.5|ns|
|tOHD|Output hold time HS|-|5.5|-|-||



1. Guaranteed by characterization results. 

2. CL = 20 pF. 

3. The minimum window of time where the data needs to be stable for proper sampling in tuning mode. 

230/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**==> picture [405 x 290] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 54. SD high-speed mode<br>tC(CK)<br>tW(CKH) tW(CKL)<br>CK<br>tOH<br>tOV<br>D, CMD output<br>tISU tIH<br>D, CMD input<br>MSv69709V1<br>Figure 55. SD default mode<br>CK<br>tOV tOH<br>D, CMD output MSv69710V1<br>**----- End of picture text -----**<br>


## **Figure 56. SDMMC DDR mode** 

**==> picture [405 x 177] intentionally omitted <==**

**----- Start of picture text -----**<br>
D input Valid data Valid data<br>tISU tIH tISU tIH<br>tW(CKH)<br>CK<br>tW(CKL)<br>tOV tOV<br>tOH tOH<br>D output Valid data Valid data<br>MSv69158V1<br>**----- End of picture text -----**<br>


## **USB OTG_FS characteristics** 

Unless otherwise specified, the parameters given in _Table 115_ for ULPI are derived from tests performed under the ambient temperature, fPCLKx frequency and VDD supply voltage summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Capacitive load CL=20 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- VOS level set to VOS0 

DS13313 Rev 4 

231/257 

**STM32H723xE/G** 

**Electrical characteristics** 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output characteristics. 

**Table 114. USB OTG_FS electrical characteristics** 

|**Symbol**|**Parameter**|**Condition**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|VDD33US<br>B|USB transceiver operating voltage|-|3.0(1)|-|3.6|V|
|RPUI|Embedded USB_DP pull-up value<br>during idle|-|900|1250|1600|Ω|
|RPUR|Embedded USB_DP pull-up value<br>during reception|-|1400|2300|3200||
|ZDRV|Output driver impedance(2)|Driver high<br>and low|28|36|44||



1. The USB functionality is ensured down to 2.7 V. However, not all USB electrical characteristics are degraded in the 2.7 to 3.0 V voltage range. 

2. No external termination series resistors are required on USB_DP (D+) and USB_DM (D-); the matching impedance is already included in the embedded driver. 

## **USB OTG_HS characteristics** 

Unless otherwise specified, the parameters given in _Table 115_ for ULPI are derived from tests performed under the ambient temperature, fPCLKx frequency and VDD supply voltage summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Capacitive load CL=20 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output characteristics. 

**Table 115. Dynamics characteristics: USB ULPI[(1)]** 

|**Symbol**|**Parameter**|**Condition**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|tSC|Control in (ULPI_DIR , ULPI_NXT)<br>setup time|-|5.5|-|-|ns|
|tHC|Control in (ULPI_DIR, ULPI_NXT) hold<br>time|-|0|-|-||
|tSD|Data in setup time|-|2.5|-|-||
|tHD|Data in hold time|-|0|-|-||
|tDC/tDD|Control/Datal output delay|2.7 V < VDD< 3.6 V,<br>CL= 20 pF|-|6.0|8.0||
|||1.71 V < VDD< 3.6 V<br>, CL= 15 pF|-|6.0|12||
|1.<br>Guaranteed by characterization results.|||||||



232/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**==> picture [405 x 185] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 57. ULPI timing diagram<br>Clock<br>tSC tHC<br>Control In<br>(ULPI_DIR,<br>ULPI_NXT) tS D tHD<br>data In<br>(8-bit)<br>tDC tDC<br>Control out<br>(ULPI_STP)<br>tD D<br>data out<br>(8-bit)<br>ai17361c<br>**----- End of picture text -----**<br>


## **Ethernet interface characteristics** 

Unless otherwise specified, the parameters given in _Table 116_ , _Table 117_ and _Table 118_ for SMI, RMII and MII are derived from tests performed under the ambient temperature, frcc_c_ck frequency and VDD supply voltage conditions summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 10 

- Capacitive load CL=20 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- IO Compensation cell activated. 

- HSLV activated when VDD ≤ 2.7 V 

- VOS level set to VOS1 

Due to timing constraint Pxy_C I/Os cannot be used as ethernet signals. 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output characteristics: 

**Table 116. Dynamics characteristics: Ethernet MAC signals for SMI[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|tMDC|MDC cycle time( 2.5 MHz)|400|400|403|ns|
|Td(MDIO)|Write data valid time|0.5|1.5|4||
|tsu(MDIO)|Read data setup time|12.5|-|-||
|th(MDIO)|Read data hold time|0|-|-||



1. Guaranteed by characterization results. 

DS13313 Rev 4 

233/257 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 58. Ethernet SMI timing diagram** 

**==> picture [54 x 85] intentionally omitted <==**

**----- Start of picture text -----**<br>
ETH_MDC<br>ETH_MDIO(O)<br>ETH_MDIO(I)<br>**----- End of picture text -----**<br>


**==> picture [205 x 110] intentionally omitted <==**

**----- Start of picture text -----**<br>
tMDC<br>td(MDIO)<br>tsu(MDIO) th(MDIO)<br>**----- End of picture text -----**<br>


MS31384V1 

**Table 117. Dynamics characteristics: Ethernet MAC signals for RMII[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|tsu(RXD)|Receive data setup time|2|-|-|ns|
|tih(RXD)|Receive data hold time|2|-|-||
|tsu(CRS)|Carrier sense setup time|1.5|-|-||
|tih(CRS)|Carrier sense hold time|1.5|-|-||
|td(TXEN)|Transmit enable valid delay time|8|9|10.5||
|td(TXD)|Transmit data valid delay time|7|8|9.5||



1. Guaranteed by characterization results. 

**Figure 59. Ethernet RMII timing diagram** 

**==> picture [390 x 169] intentionally omitted <==**

**----- Start of picture text -----**<br>
RMII_REF_CLK<br>td(TXEN)<br>td(TXD)<br>RMII_TX_EN<br>RMII_TXD[1:0]<br>tsu(RXD) tih(RXD)<br>tsu(CRS) tih(CRS)<br>RMII_RXD[1:0]<br>RMII_CRS_DV<br>ai15667b<br>**----- End of picture text -----**<br>


234/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 118. Dynamics characteristics: Ethernet MAC signals for MII[(1)]** 

|**Symbol**|**Parameter**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|
|tsu(RXD)|Receive data setup time|2.0|-|-|ns|
|tih(RXD)|Receive data hold time|2.0|-|-||
|tsu(DV)|Data valid setup time|1.5|-|-||
|tih(DV)|Data valid hold time|1.5|-|-||
|tsu(ER)|Error setup time|1.5|-|-||
|tih(ER)|Error hold time|0.5|-|-||
|td(TXEN)|Transmit enable valid delay time|9.0|11|19||
|td(TXD)|Transmit data valid delay time|8.5|10|19||



1. Guaranteed by characterization results. 

## **Figure 60. Ethernet MII timing diagram** 

**==> picture [405 x 235] intentionally omitted <==**

**----- Start of picture text -----**<br>
MII_RX_CLK<br>tsu(RXD) tih(RXD)<br>tsu(ER) tih(ER)<br>tsu(DV) tih(DV)<br>MII_RXD[3:0]<br>MII_RX_DV<br>MII_RX_ER<br>MII_TX_CLK<br>td(TXEN)<br>td(TXD)<br>MII_TX_EN<br>MII_TXD[3:0]<br>ai15668b<br>**----- End of picture text -----**<br>


## **JTAG/SWD interface characteristics** 

Unless otherwise specified, the parameters given in _Table 119_ and _Table 120_ for JTAG/SWD are derived from tests performed under the ambient temperature, frcc_c_ck frequency and VDD supply voltage summarized in _Table 12: General operating conditions_ , with the following configuration: 

- Output speed is set to OSPEEDRy[1:0] = 11 

- Capacitive load CL=30 pF 

- Measurement points are done at CMOS levels: 0.5VDD 

- VOS level set to VOS0 

Refer to _Section 6.3.16: I/O port characteristics_ for more details on the input/output 

characteristics: 

DS13313 Rev 4 

235/257 

**STM32H723xE/G** 

**Electrical characteristics** 

**Table 119. Dynamics JTAG characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|Fpp|TCKclock frequency|2.7V <VDD< 3.6 V|-|-|37|MHz|
|1/tc(TCK)||1.62 <VDD< 3.6 V|-|-|27.5||
|tisu(TMS)|TMS input setup time|-|2.5|-|-||
|tih(TMS)|TMS input hold time|-|1|-|-||
|tisu(TDI)|TDI input setup time|-|1.5|-|-|-|
|tih(TDI)|TDI input hold time|-|1|-|-|-|
|tov(TDO)|TDO output valid time|2.7V <VDD< 3.6 V|-|8|13.5|-|
|||1.62 <VDD< 3.6 V|-|8|18|-|
|toh(TDO)|TDO output hold time|-|7|-|-|-|



**Table 120. Dynamics SWD characteristics** 

|**Symbol**|**Parameter**|**Conditions**|**Min**|**Typ**|**Max**|**Unit**|
|---|---|---|---|---|---|---|
|Fpp|SWCLK clock frequency|2.7V <VDD< 3.6 V|-|-|71|MHz|
|1/tc(SWCLK)||1.62 <VDD< 3.6 V|-|-|52.5||
|tisu(SWDIO)|SWDIO input setup time|-|2.5|-|-|-|
|tih(SWDIO)|SWDIO input hold time|-|1|-|-|-|
|tov(SWDIO)|SWDIO output valid time|2.7V <VDD< 3.6 V|-|8.5|14|-|
|||1.62 <VDD< 3.6 V|-|8.5|19|-|
|toh(SWDIO)|SWDIO output hold time|-|8|-|-|-|



## **Figure 61. JTAG timing diagram** 

**==> picture [405 x 164] intentionally omitted <==**

**----- Start of picture text -----**<br>
tc(TCK)<br>TCK<br>tsu(TMS/TDI) th(TMS/TDI)<br>tw(TCKL) tw(TCKH)<br>TDI/TMS<br>tov(TDO) toh(TDO)<br>TDO<br>MSv40458V1<br>**----- End of picture text -----**<br>


236/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Electrical characteristics** 

## **Figure 62. SWD timing diagram** 

**==> picture [405 x 163] intentionally omitted <==**

**----- Start of picture text -----**<br>
tc(SWCLK)<br>SWCLK<br>tsu(SWDIO) th(SWDIO) twSWCLKL) tw(SWCLKH)<br>SWDIO<br>(receive)<br>tov(SWDIO) toh(SWDIO)<br>SWDIO<br>(transmit)<br>MSv40459V1<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

237/257 

**STM32H723xE/G** 

**Package information** 

## **7 Package information** 

In order to meet environmental requirements, ST offers these devices in different grades of ECOPACK packages, depending on their level of environmental compliance. ECOPACK specifications, grade definitions and product status _are available at www.st.com._ ECOPACK is an ST trademark. 

## **7.1 Device marking** 

Refer to technical note “Reference device marking schematics for STM32 microcontrollers and microprocessors” (TN1433) available on _www.st.com_ , for the location of pin 1 / ball A1 as well as the location and orientation of the marking areas versus pin 1 / ball A1. 

Parts marked as “ES”, “E” or accompanied by an engineering sample notification letter, are not yet qualified and therefore not approved for use in production. ST is not responsible for any consequences resulting from such use. In no event will ST be liable for the customer using any of these engineering samples in production. ST’s Quality department must be contacted prior to any decision to use these engineering samples to run a qualification activity. 

A WLCSP simplified marking example (if any) is provided in the corresponding package information subsection. 

## **7.2 LQFP100 package information (1L)** 

This LQFP is 100 lead, 14 x 14 mm low-profile quad flat package. 

_Note: See list of notes in the notes section._ 

DS13313 Rev 4 

237/257 

**Package information** 

**STM32H723xE/G** 

## **Figure 63. LQFP100 - Outline[(15)]** 

**==> picture [447 x 478] intentionally omitted <==**

**----- Start of picture text -----**<br>
�2 ��<br>(2)<br>R1<br>R2<br>H<br>(6)<br>D1/4 B GAUGE PLANE<br>S<br>B �<br>E1/4<br>�� L<br>4x N/4 TIPS<br>aaaC A-BD 4x ( L1)<br>bbb H A-B D (1) (11)<br>BOTTOM VIEW SECTION A-A<br>(N-4) x e (13)<br>C<br>A<br>(9) (11)<br>0.05 A2 A1 b aaa C A-BD ccc C b WITH PLATING<br>(12)<br>SIDE VIEW<br>D (4)<br>(2) (5) D1 (11) c c1 (11)<br>D (3)<br>(10) N (4)<br>b 1 BASE METAL<br>1 (11)<br>23 E1/4 SECTION B-B<br>D1/4<br>(6) (2)<br>A B (5)<br>E1 E<br>SECTION A-A<br>A A<br>TOP VIEW 1L_LQFP100_ME_V3<br>SECTION B-B<br>**----- End of picture text -----**<br>


## **Table 121. LQFP100 - Mechanical data** 

|**Symbol**|**millimeters**|**millimeters**|**inches(14)**|**inches(14)**|**inches(14)**|
|---|---|---|---|---|---|
||**Min**<br>**Typ**|**Max**|**Min**|**Typ**|**Max**|
|A|-<br>1.50|1.60|-|0.0590|0.0630|
|A1(12)|0.05<br>-|0.15|0.0019|-|0.0059|
|A2|1.35<br>1.40|1.45|0.0531|0.0551|0.0570|



238/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Package information** 

**Table 121. LQFP100 - Mechanical data (continued)** 

|**Symbol**|**millimeters**|**millimeters**|**millimeters**|**inches(14)**|**inches(14)**|**inches(14)**|
|---|---|---|---|---|---|---|
||**Min**|**Typ**|**Max**|**Min**|**Typ**|**Max**|
|b(9)(11)|0.17|0.22|0.27|0.0067|0.0087|0.0106|
|b1(11)|0.17|0.20|0.23|0.0067|0.0079|0.0090|
|c(11)|0.09|-|0.20|0.0035|-|0.0079|
|c1(11)|0.09|-|0.16|0.0035|-|0.0063|
|D(4)|16.00 BSC|||0.6299 BSC|||
|D1(2)(5)|14.00 BSC|||0.5512 BSC|||
|E(4)|16.00 BSC|||0.6299 BSC|||
|E1(2)(5)|14.00 BSC|||0.5512 BSC|||
|e|0.50 BSC|||0.0197 BSC|||
|L|0.45|0.60|0.75|0.177|0.0236|0.0295|
|L1(1)(11)|1.00|||-|0.0394|-|
|N(13)|100||||||
|θ|0°|3.5°|7°|0°|3.5°|7°|
|θ1|0°|-|-|0°|-|-|
|θ2|10°|12°|14°|10°|12°|14°|
|θ3|10°|12°|14°|10°|12°|14°|
|R1|0.08|-|-|0.0031|-|-|
|R2|0.08|-|0.20|0.0031|-|0.0079|
|S|0.20|-|-|0.0079|-|-|
|aaa(1)|0.20|||0.0079|||
|bbb(1)|0.20|||0.0079|||
|ccc(1)|0.08|||0.0031|||
|ddd(1)|0.08|||0.0031|||



DS13313 Rev 4 

239/257 

**Package information** 

**STM32H723xE/G** 

## **Notes:** 

1. Dimensioning and tolerancing schemes conform to ASME Y14.5M-1994. 

2. The Top package body size may be smaller than the bottom package size by as much as 0.15 mm. 

3. Datums A-B and D to be determined at datum plane H. 

4. To be determined at seating datum plane C. 

5. Dimensions D1 and E1 do not include mold flash or protrusions. Allowable mold flash or protrusions is “0.25 mm” per side. D1 and E1 are Maximum plastic body size dimensions including mold mismatch. 

6. Details of pin 1 identifier are optional but must be located within the zone indicated. 

7. All Dimensions are in millimeters. 

8. No intrusion allowed inwards the leads. 

9. Dimension “b” does not include dambar protrusion. Allowable dambar protrusion shall not cause the lead width to exceed the maximum “b” dimension by more than 0.08 mm. Dambar cannot be located on the lower radius or the foot. Minimum space between protrusion and an adjacent lead is 0.07 mm for 0.4 mm and 0.5 mm pitch packages. 

10. Exact shape of each corner is optional. 

11. These dimensions apply to the flat section of the lead between 0.10 mm and 0.25 mm from the lead tip. 

12. A1 is defined as the distance from the seating plane to the lowest point on the package body. 

13. “N” is the number of terminal positions for the specified body size. 

14. Values in inches are converted from mm and rounded to 4 decimal digits. 

15. Drawing is not to scale. 

## **Figure 64. LQFP100 - Footprint example** 

**==> picture [282 x 181] intentionally omitted <==**

**----- Start of picture text -----**<br>
75 51<br>76 50<br>0.5<br>0.3<br>16.7 14.3<br>100 26<br>1.2<br>1 25<br>12.3<br>16.7<br>1L_LQFP100_FP_V1<br>**----- End of picture text -----**<br>


1. Dimensions are expressed in millimeters. 

240/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Package information** 

## **7.3 TFBGA100 package information (A08Q)** 

This TFBGA is 100 - ball, 8X8 mm, 0.8 mm pitch fine pitch ball grid array package. 

_Note:_ 

_See list of notes in the notes section._ 

## **Figure 65. TFBGA100 - Outline[(13)]** 

**==> picture [405 x 421] intentionally omitted <==**

**----- Start of picture text -----**<br>
E1<br>e SE<br>K<br>J<br>H<br>G e<br>SD F<br>E D1<br>D<br>C<br>B<br>A<br>A1 ball pad<br>corner 1 2 3 4 5 6 7 8 9 10 Øb (N balls)<br>Ø eee M C A B<br>BOTTOM VIEW<br>Ø fff M C<br>ddd C ccc C<br>7 Seating<br>plane<br>A<br>C SIDE VIEW A1 A2<br>B E A<br>8 A1 ball pad<br>corner<br>(DATUM A)<br>D<br>(DATUM B)<br>(4x)<br>aaa C<br>TOP VIEW<br>A08Q_UFBGA100_ME_V2<br>**----- End of picture text -----**<br>


DS13313 Rev 4 

241/257 

**Package information** 

**STM32H723xE/G** 

**Table 122. TFBGA100 - Mechanical data** 

|**Symbol**|**millimeters(1)**|**millimeters(1)**|**millimeters(1)**|**inches(12)**|**inches(12)**|**inches(12)**|
|---|---|---|---|---|---|---|
||**Min**|**Typ**|**Max**|**Min**|**Typ**|**Max**|
|A(2)(3)|-|-|1.20|-|-|0.0472|
|A1(4)|0.15|-|-|0.0059|-|-|
|A2|-|0.74|-|-|0.0291|-|
|b(5)|0.35|0.40|0.45|0.0138|0.0157|0.0177|
|D|8.00 BSC(6)|||0.3150 BSC|||
|D1|7.20 BSC|||0.2835 BSC|||
|E|8.00 BSC|||0.3150 BSC|||
|E1|7.20 BSC|||0.2835 BSC|||
|e(9)|0.80 BSC|||0.0315 BSC|||
|N(11)|100||||||
|SD(12)|0.40 BSC|||0.0157 BSC|||
|SE(12)|0.40 BSC|||0.0157 BSC|||
|aaa|0.15|||0.0059|||
|ccc|0.20|||0.0079|||
|ddd|0.10|||0.0039|||
|eee|0.15|||0.0059|||
|fff|0.08|||0.0031|||



## **Notes:** 

1. Dimensioning and tolerancing schemes conform to ASME Y14.5M-2018. 

2. TFBGA stands for thin profile fine pitch ball grid array: 1.00 mm < A ≤ 1.20 mm / fine pitch e < 1.00 mm. 

3. The profile height, A, is the distance from the seating plane to the highest point on the package. It is measured perpendicular to the seating plane. 

4. A1 is defined as the distance from the seating plane to the lowest point on the package body. 

5. Dimension b is measured at the maximum diameter of the terminal (ball) in a plane parallel to primary datum C. 

6. BSC stands for BASIC dimensions. It corresponds to the nominal value and has no tolerance. For tolerances refer to form and position table. On the drawing these dimensions are framed. 

7. Primary datum C is defined by the plane established by the contact points of three or more solder balls that support the device when it is placed on top of a planar surface. 

8. The terminal (ball) A1 corner must be identified on the top surface of the package by using a corner chamfer, ink or metalized markings, or other feature of package body or 

242/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Package information** 

integral heat slug. A distinguish feature is allowable on the bottom surface of the package to identify the terminal A1 corner. Exact shape of each corner is optional. 

9. e represents the solder ball grid pitch. 

10. N represents the total number of balls on the BGA. 

11. Basic dimensions SD and SE are defined with respect to datums A and B. It defines the position of the centre ball(s) in the outer row or column of a fully populated matrix. 

12. Values in inches are converted from mm and rounded to 4 decimal digits. 

13. Drawing is not to scale. 

## **Figure 66. TFBGA100 - Footprint example** 

**==> picture [95 x 95] intentionally omitted <==**

**==> picture [89 x 31] intentionally omitted <==**

**----- Start of picture text -----**<br>
Dpad<br>Dsm<br>**----- End of picture text -----**<br>


BGA_WLCSP_FT_V1 

**Table 123. TFBGA100 - Example of PCB design rules (0.8 mm pitch BGA)** 

|**Dimension**|**Values**|
|---|---|
|Pitch|0.8|
|Dpad|0.400 mm|
|Dsm|0.470 mm typ. (depends on the soldermask<br>registration tolerance)|
|Stencil opening|0.400 mm|
|Stencil thickness|Between 0.100 mm and 0.125 mm|
|Pad trace width|0.120 mm|



DS13313 Rev 4 

243/257 

**Package information** 

**STM32H723xE/G** 

## **7.4 LQFP144 package information (1A)** 

This LQFP is a 144-pin, 20 x 20 mm low-profile quad flat package. 

_Note: See list of notes in the notes section._ 

## **Figure 67. LQFP144 - Outline[(15)]** 

**==> picture [452 x 470] intentionally omitted <==**

**----- Start of picture text -----**<br>
BOTTOM VIEW<br>2 1<br>(2)<br>R1<br>R2<br>H<br>(6) B GAUGE PLANE<br>D 1/4<br>S<br>B<br>L<br>3<br>E 1/4 (L1)<br>(1) (11)<br>4x N/4 TIPS<br>aaa C A-B D SECTION A-A<br>bbb H A-B D 4x<br>(N-4)x e<br>C<br>A<br>0.05 A2 A1(12) b ddd C A-B D ccc C<br>D (4)<br>D1 (2)(5)<br>(10) N (3) D (4) b (9)(11) WITH PLATING<br>1<br>2<br>3 E 1/4<br>(11) (11)<br>c c1<br>D 1/4 (6)<br>(3) A B (3) (2)(5)<br>E1 E b1 BASE METAL<br>(11)<br>SECTION B-B<br>A A<br>(Section A-A)<br>TOP VIEW<br>1A_LQFP144_ME_V2<br>SECTION B-B<br>0.25<br>**----- End of picture text -----**<br>


244/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Package information** 

## **Table 124. LQFP144 - Mechanical data** 

|**Symbol**|**millimeters**|**millimeters**|**millimeters**|**inches(14)**|**inches(14)**|**inches(14)**|
|---|---|---|---|---|---|---|
||**Min**|**Typ**|**Max**|**Min**|**Typ**|**Max**|
|A|-|-|1.60|-|-|0.0630|
|A1(12)|0.05|-|0.15|0.0020|-|0.0059|
|A2|1.35|1.40|1.45|0.0531|0.0551|0.0571|
|b(9)(11)|0.17|0.22|0.27|0.0067|0.0087|0.0106|
|b1(11)|0.17|0.20|0.23|0.0067|0.0079|0.0090|
|c(11)|0.09|-|0.20|0.0035|-|0.0079|
|c1(11)|0.09|-|0.16|0.0035|-|0.0063|
|D(4)|22.00 BSC|||0.8661 BSC|||
|D1(2)(5)|20.00 BSC|||0.7874 BSC|||
|E(4)|22.00 BSC|||0.8661 BSC|||
|E1(2)(5)|20.00 BSC|||0.7874 BSC|||
|e|0.50 BSC|||0.0197 BSC|||
|L|0.45|0.60|0.75|0.0177|0.0236|0.0295|
|L1|1.00 REF|||0.0394 REF|||
|N(13)|144||||||
|θ|0°|3.5°|7°|0°|3.5°|7°|
|θ1|0°|-|-|0°|-|-|
|θ2|10°|12°|14°|10°|12°|14°|
|θ3|10°|12°|14°|10°|12°|14°|
|R1|0.08|-|-|0.0031|-|-|
|R2|0.08|-|0.20|0.0031|-|0.0079|
|S|0.20|-|-|0.0079|-|-|
|aaa|0.20|||0.0079|||
|bbb|0.20|||0.0079|||
|ccc|0.08|||0.0031|||
|ddd|0.08|||0.0031|||



DS13313 Rev 4 

245/257 

**Package information** 

**STM32H723xE/G** 

## **Notes:** 

1. Dimensioning and tolerancing schemes conform to ASME Y14.5M-1994. 

2. The Top package body size may be smaller than the bottom package size by as much as 0.15 mm. 

3. Datums A-B and D to be determined at datum plane H. 

4. To be determined at seating datum plane C. 

5. Dimensions D1 and E1 do not include mold flash or protrusions. Allowable mold flash or protrusions is “0.25 mm” per side. D1 and E1 are Maximum plastic body size dimensions including mold mismatch. 

6. Details of pin 1 identifier are optional but must be located within the zone indicated. 

7. All Dimensions are in millimeters. 

8. No intrusion allowed inwards the leads. 

9. Dimension “b” does not include dambar protrusion. Allowable dambar protrusion shall not cause the lead width to exceed the maximum “b” dimension by more than 0.08 mm. Dambar cannot be located on the lower radius or the foot. Minimum space between protrusion and an adjacent lead is 0.07 mm for 0.4 mm and 0.5 mm pitch packages. 

10. Exact shape of each corner is optional. 

11. These dimensions apply to the flat section of the lead between 0.10 mm and 0.25 mm from the lead tip. 

12. A1 is defined as the distance from the seating plane to the lowest point on the package body. 

13. “N” is the number of terminal positions for the specified body size. 

14. Values in inches are converted from mm and rounded to 4 decimal digits. 

15. Drawing is not to scale. 

246/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Package information** 

**==> picture [190 x 11] intentionally omitted <==**

**----- Start of picture text -----**<br>
Figure 68. LQFP144 - Footprint example<br>**----- End of picture text -----**<br>


**==> picture [405 x 269] intentionally omitted <==**

**----- Start of picture text -----**<br>
1.35<br>108 73<br>109 0.35 72<br>0.50<br>19.90 17.85<br>22.60<br>144 37<br>1 36<br>19.90<br>2 2.60<br>1A_LQFP144_FP<br>**----- End of picture text -----**<br>


1. Dimensions are expressed in millimeters. 

DS13313 Rev 4 

247/257 

**Package information** 

**STM32H723xE/G** 

## **7.5 UFBGA144 package information** 

**Figure 69. UFBGA - 144 balls, 7 x 7 mm, 0.50 mm pitch, ultra fine pitch ball grid array package outline** 

**==> picture [398 x 264] intentionally omitted <==**

**----- Start of picture text -----**<br>
Z Seating plane<br>ddd Z<br>A4 A3 A2 A1 A<br>E1 A1 ball  A1 ball  X<br>identifier index area E<br>e F<br>A<br>F<br>D1 D<br>e<br>Y<br>M<br>12 1<br>BOTTOM VIEW Øb (144 balls) TOP VIEW<br>Ø eee M Z Y X<br>Ø fff M Z A0AS_ME_V2<br>**----- End of picture text -----**<br>


1. Drawing is not to scale. 

**Table 125. UFBGA - 144 balls, 7 x 7 mm, 0.50 mm pitch, ultra fine pitch ball grid array package mechanical data** 

|**Symbol**|**millimeters**|**millimeters**|**millimeters**|**inches(1)**|**inches(1)**|**inches(1)**|
|---|---|---|---|---|---|---|
||**Min.**|**Typ.**|**Max.**|**Min.**|**Typ.**|**Max.**|
|A|0.460|0.530|0.600|0.0181|0.0209|0.0236|
|A1|0.050|0.080|0.110|0.0020|0.0031|0.0043|
|A2|0.400|0.450|0.500|0.0157|0.0177|0.0197|
|A3|-|0.130|-|-|0.0051|-|
|A4|0.270|0.320|0.370|0.0106|0.0126|0.0146|
|b|0.230|0.280|0.320|0.0091|0.0110|0.0126|
|D|6.950|7.000|7.050|0.2736|0.2756|0.2776|
|D1|5.450|5.500|5.550|0.2146|0.2165|0.2185|
|E|6.950|7.000|7.050|0.2736|0.2756|0.2776|
|E1|5.450|5.500|5.550|0.2146|0.2165|0.2185|
|e|-|0.500|-|-|0.0197|-|
|F|0.700|0.750|0.800|0.0276|0.0295|0.0315|



248/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Package information** 

**Table 125. UFBGA - 144 balls, 7 x 7 mm, 0.50 mm pitch, ultra fine pitch ball grid array package mechanical data (continued)** 

|**Symbol**|**millimeters**|**millimeters**|**millimeters**|**inches(1)**|**inches(1)**|**inches(1)**|
|---|---|---|---|---|---|---|
||**Min.**|**Typ.**|**Max.**|**Min.**|**Typ.**|**Max.**|
|ddd|-|-|0.100|-|-|0.0039|
|eee|-|-|0.150|-|-|0.0059|
|fff|-|-|0.050|-|-|0.0020|



1. Values in inches are converted from mm and rounded to 4 decimal digits. 

**Figure 70. UFBGA - 144 balls, 7 x 7 mm, 0.50 mm pitch, ultra fine pitch ball grid array package recommended footprint** 

**==> picture [95 x 94] intentionally omitted <==**

**==> picture [89 x 31] intentionally omitted <==**

**----- Start of picture text -----**<br>
Dpad<br>Dsm<br>**----- End of picture text -----**<br>


BGA_WLCSP_FT_V1 

**Table 126. UFBGA144 recommended PCB design rules (0.50 mm pitch BGA)** 

|**Dimension**|**Recommended values**|
|---|---|
|Pitch|0.50 mm|
|Dpad|0.280 mm|
|Dsm|0.370 mm typ. (depends on the soldermask<br>registration tolerance)|
|Stencil opening|0.280 mm|
|Stencil thickness|Between 0.100 mm and 0.125 mm|
|Pad trace width|0.120 mm|



DS13313 Rev 4 

249/257 

**Package information** 

**STM32H723xE/G** 

## **7.6 Thermal characteristics** 

The maximum chip-junction temperature, TJmax, in degrees Celsius, may be calculated using the following equation: 

TJmax = TA max + (PD max × Θ JA) 

Where: 

- TA max is the maximum ambient temperature in ° C, 

- Θ JA is the package junction-to-ambient thermal resistance, in ° C/W, 

- PD max is the sum of PINT max and PI/O max (PD max = PINT max + PI/Omax), 

- PINT max is the product of IDD and VDD, expressed in Watts. This is the maximum chip internal power. 

PI/O max represents the maximum power dissipation on output pins where: 

- PI/O max = Σ (VOL × IOL) + Σ ((VDD – VOH) × IOH), 

taking into account the actual VOL / IOL and VOH / IOH of the I/Os at low and high level in the application. 

**Table 127. Thermal characteristics** 

|**Symbol**|**Definition**|**Parameter**|**Value**|**Unit**|
|---|---|---|---|---|
|ΘJA|Thermal resistance<br>junction-ambient|**Thermal resistance junction-ambient**<br>LQFP100 - 14 x 14 mm /0.5 mm pitch|43.8|°C/W|
|||**Thermal resistance junction-ambient**<br>TFBGA100 - 8 x 8 mm /0.8 mm pitch|43.2||
|||**Thermal resistance junction-ambient**<br>LQFP144 - 20 x 20 mm /0.5 mm pitch|44.8||
|||**Thermal resistance junction-ambient**<br>UFBGA144 - 7 x 7 mm /0.5 mm pitch|36||
|ΘJB|Thermal resistance<br>junction-board|**Thermal resistance junction-ambient**<br>LQFP100 - 14 x 14 mm /0.5 mm pitch|19.8|°C/W|
|||**Thermal resistance junction-ambient**<br>TFBGA100 - 8 x 8 mm /0.8 mm pitch|24.8||
|||**Thermal resistance junction-ambient**<br>LQFP144 - 20 x 20 mm /0.5 mm pitch|24.4||
|||**Thermal resistance junction-ambient**<br>UFBGA144 - 7 x 7 mm /0.5 mm pitch|21.1||
|ΘJC|Thermal resistance<br>junction-case|**Thermal resistance junction-ambient**<br>LQFP100 - 14 x 14 mm /0.5 mm pitch|7.3|°C/W|
|||**Thermal resistance junction-ambient**<br>TFBGA100 - 8 x 8 mm /0.8 mm pitch|13.2||
|||**Thermal resistance junction-ambient**<br>LQFP144 - 20 x 20 mm /0.5 mm pitch|7.4||
|||**Thermal resistance junction-ambient**<br>UFBGA144 - 7 x 7 mm /0.5 mm pitch|8.7||



250/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Package information** 

## **7.6.1 Reference documents** 

- JESD51-2 Integrated Circuits Thermal Test Method Environment Conditions - Natural Convection (Still Air). Available from www.jedec.org. 

- For information on thermal management, refer to application note “ _Guidelines for thermal management on STM32 applications_ ” (AN5036) available from _www.st.com_ . 

DS13313 Rev 4 

251/257 

**Ordering information** 

**STM32H723xE/G** 

## **8 Ordering information** 

Example: 

STM32 H 723 V G T 6 TR 

Device family 

STM32 = Arm-based 32-bit microcontroller 

Product type H = High performance Device subfamily 723 = STM32H723 Pin count V = 100 pins Z = 144 pins Flash memory size E = 512 Kbytes G = 1024 Kbytes Package T = LQFP ECOPACK2 I = UFBGA pitch 0.5 mm ECOPACK2 H = TFBGA ECOPACK2 Temperature range 

6 = Industrial temperature range –40 to 85 °C 

## Packing 

TR = tape and reel 

No character = tray or tube 

For a list of available options (speed, package, etc.) or for further information on any aspect of this device, please contact your nearest ST sales office. 

252/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Important security notice** 

## **9 Important security notice** 

The STMicroelectronics group of companies (ST) places a high value on product security, which is why the ST product(s) identified in this documentation may be certified by various security certification bodies and/or may implement our own security measures as set forth herein. However, no level of security certification and/or built-in security measures can guarantee that ST products are resistant to all forms of attacks. As such, it is the responsibility of each of ST's customers to determine if the level of security provided in an ST product meets the customer needs both in relation to the ST product alone, as well as when combined with other components and/or software for the customer end product or application. In particular, take note that: 

- ST products may have been certified by one or more security certification bodies, such as Platform Security Architecture (www.psacertified.org) and/or Security Evaluation standard for IoT Platforms (www.trustcb.com). For details concerning whether the ST product(s) referenced herein have received security certification along with the level and current status of such certification, either visit the relevant certification standards website or go to the relevant product page on www.st.com for the most up to date information. As the status and/or level of security certification for an ST product can change from time to time, customers should re-check security certification status/level as needed. If an ST product is not shown to be certified under a particular security standard, customers should not assume it is certified. 

- Certification bodies have the right to evaluate, grant and revoke security certification in relation to ST products. These certification bodies are therefore independently responsible for granting or revoking security certification for an ST product, and ST does not take any responsibility for mistakes, evaluations, assessments, testing, or other activity carried out by the certification body with respect to any ST product. 

- Industry-based cryptographic algorithms (such as AES, DES, or MD5) and other open standard technologies which may be used in conjunction with an ST product are based on standards which were not developed by ST. ST does not take responsibility for any flaws in such cryptographic algorithms or open technologies or for any methods which have been or may be developed to bypass, decrypt or crack such algorithms or technologies. 

- While robust security testing may be done, no level of certification can absolutely guarantee protections against all attacks, including, for example, against advanced attacks which have not been tested for, against new or unidentified forms of attack, or against any form of attack when using an ST product outside of its specification or intended use, or in conjunction with other components or software which are used by customer to create their end product or application. ST is not responsible for resistance against such attacks. As such, regardless of the incorporated security features and/or any information or support that may be provided by ST, each customer is solely responsible for determining if the level of attacks tested for meets their needs, both in relation to the ST product alone and when incorporated into a customer end product or application. 

- All security features of ST products (inclusive of any hardware, software, documentation, and the like), including but not limited to any enhanced security features added by ST, are provided on an "AS IS" BASIS. AS SUCH, TO THE EXTENT PERMITTED BY APPLICABLE LAW, ST DISCLAIMS ALL WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE IMPLIED WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE, unless the applicable written and signed contract terms specifically provide otherwise. 

DS13313 Rev 4 

253/257 

**STM32H723xE/G** 

**Revision history** 

## **10 Revision history** 

**Table 128. Document revision history** 

|**Date**|**Revision**|**Changes**|
|---|---|---|
|10-Jul-2020|1|Initial release.|
|03-Sep-2020|2|Renamed_Section 3.30_into_True random number generator (RNG)_.<br>Replaced VDDIOxby VDDin_Section 6: Electrical characteristics_.<br>Updated IIOin_Table 10: Current characteristics_.<br>Updated_Table 24: Typical current consumption in Autonomous mode_,<br>_Table 27: Typical and maximum current consumption in Standby mode_and<br>_Table 28: Typical and maximum current consumption in VBAT mode_.<br>Added_Section 6.3.15: I/O current injection characteristics_.<br>Removed reference to PI8 in_Table 52: Output voltage characteristics for all_<br>_I/Os except PC13, PC14 and PC15_and_Table 53: Output voltage_<br>_characteristics for PC13, PC14 and PC15_.<br>Added_Section 6.3.15: I/O current injection characteristics_.<br>Added_Section : Analog switch between ports Pxy_C and Pxy_.|
|07-Dec-2021|3|Added indication that patents apply to the devices in_Section : Features_.<br>Added reference to errata sheet in_Section 1: Introduction_.<br>_Table 1: STM32H723xE/G features and peripheral counts_:<br>– Changed number of general-purpose 32-bit timers to 4.<br>– For LQFP100 and TFBGA100 packages, replaced 2 Octo-SPI/Quad-SPI<br>interfaces by 1 and remove note.<br>In_Section 3.7.1: Power supply scheme_, changed VDDpower supply<br>requirements.<br>_Section 3.34: Universal synchronous/asynchronous receiver transmitter_<br>_(USART)_: changed USART communication speed to 17 Mbit/s<br>_Table 7: STM32H723 pin and ball descriptions_:<br>– Added_Note 1._to the package pin/balls corresponding to Pxy_C.<br>– For PA15(JTDI), replaced SPI3_NSS/I2S3_WS alternate function by<br>SPI3_NSS(boot)/I2S3_WS.<br>Moved LSI clock from backup domain to VDD domain in_Figure 10: Power_<br>_supply scheme_.<br>Added VBATin_Table 12: General operating conditions_.<br>Updated_Table 15: Operating conditions at power-up/power-down_title and<br>added tVCORE.Added tVCOREin_Table 15: Operating conditions at power-_<br>_up/power-down_.<br>Updated measurement conditions for_Typical and maximum current_<br>_consumption_.<br>_Section : On-chip peripheral current consumption_: updated measurement<br>conditions and_Table 29: Peripheral current consumption in Run mode_.<br>Updated_Table 31: High-speed external user clock characteristics_.<br>Changed unit for PLL long-term jitter in_Table 39: PLL1 characteristics (wide_<br>_VCO frequency range)_.<br>Renamed ILEAKinto Ilkgin_Table 51: I/O static characteristics_.|



254/257 

DS13313 Rev 4 

**STM32H723xE/G** 

**Revision history** 

**Table 128. Document revision history** 

|**Date**|**Revision**|**Changes**|
|---|---|---|
|07-Dec-2021|3 (continued)|_Table 55: Output timing characteristics (HSLV ON)_: updated load capacitance<br>condition for tr/tfand speed = 10.<br>Updated_Figure 30: OCTOSPI SDR read/write timing diagram_,_Figure 31:_<br>_OCTOSPI DTR mode timing diagram_,_Figure 32: OCTOSPI Hyperbus clock_<br>_timing diagram_,_Figure 33: OCTOSPI Hyperbus read timing diagram_and<br> _Figure 34: OCTOSPI Hyperbus write timing diagram_.<br>Updated sampling rate for slow channels in_Table 80: 16-bit ADC_<br>_characteristics_.<br>Updated_Figure 35: ADC accuracy characteristics_and_Figure 36: Typical_<br>_connection diagram when using the ADC with FT/TT pins featuring analog_<br>_switch function_as well as notes below figure.<br>Updated TLmax value in_Table 89: Temperature sensor characteristics_.<br>Changed temperature condition to 130 °C for TS_CAL2 in_Table 90:_<br>_Temperature sensor calibration values_.<br>Updated_Figure 37: Power supply and reference decoupling (VREF+not_<br>_connected to VDDA)_.<br>Updated_Figure 44: USART timing diagram in master mode_and_Figure 45:_<br>_USART timing diagram in slave mode_.<br>Updated_Figure 54: SD high-speed mode_,_Figure 55: SD default mode_and<br>_Figure 56: SDMMC DDR mode_.<br>Updated_Figure 60: Ethernet MII timing diagram_.<br>Updated_Figure 63: LQFP100 - Outline(15)_,_Table 129: LQFP176 - Mechanical_<br>_data_, and_Figure 66: TFBGA100 - Footprint example_.|
|16-Nov-2023|4|Updated_Figure 1: STM32H723xE/G block diagram_.<br>In_Table 1: STM32H723xE/G features and peripheral counts_: changed the<br>number of available Ethernet MII and SAI PDM interfaces.<br>Updated I2S communication modes in_Section 3.36: Serial peripheral interface_<br>_(SPI)/inter- integrated sound interfaces (I2S)_.<br>Updated_Section 3.36: Serial peripheral interface (SPI)/inter- integrated sound_<br>_interfaces (I2S)_.<br>Updated_Section 3.37: Serial audio interfaces (SAI)_.<br>Added note to_Chapter 6.2_.<br>Updated IIOdefinition in_Table 10: Current characteristics_.<br>Updated VINin_Table 12: General operating conditions_to cover the case of<br>Pxy_C.<br>In_Table 16: Reset and power control block characteristics_:<br>– renamed power-on/power-down reset threshold VPOR/PDRinto<br>VBOR0/POR/PDR.<br>– updated description of Vhyst_POR_PDR.<br>– renamed Hysteresis voltage for Power-on/power-down reset (including<br>BOR0) into Vhyst_POR_PDR.<br>Updated measurement conditions for_Typical and maximum current_<br>_consumption_parameters.<br>Updated_Section : High-speed external clock generated from a crystal/ceramic_<br>_resonator_.|



DS13313 Rev 4 

255/257 

**STM32H723xE/G** 

**Revision history** 

## **Table 128. Document revision history** 

|**Date**|**Revision**|**Changes**|
|---|---|---|
|16-Nov-2023|4 (continued)|Updated_Table 47: EMI characteristics for fHSE =  8 MHz and_<br>_fCPU = 550 MHz_.<br>Updated_Section : I/O static current consumption_and_Section : I/O dynamic_<br>_current consumption_.<br>Updated VIHand VOHin_Table 51: I/O static characteristics_and_Table 52:_<br>_Output voltage characteristics for all I/Os except PC13, PC14 and PC15_,<br>respectively, to cover the case of Pxy_C I/Os.<br>Updated note 2 in_Table 54: Output timing characteristics (HSLV OFF)_and<br>_Table 55: Output timing characteristics (HSLV ON)_.<br>Reorganized_Section 6.3.18: FMC characteristics_and updated_Figure 26:_<br>_NAND controller waveforms for read access_and_Figure 27: NAND controller_<br>_waveforms for write access_.<br>Updated tTRIGin_Table 82: 16-bit ADC accuracy_.<br>Changed VDAC_OUTmaximum value (buffer ON) in_Table 86: DAC_<br>_characteristics_.<br>Updated fDFSDMCLKmaximum value in_Table 98: DFSDM measured timing_.<br>In_Table 107: USART characteristics_, changed tw(SCKH)and tw(SCKL)into<br>tw(CKH)and tw(CKL), respectively.<br>Updated_Figure 46: SPI timing diagram - slave mode and CPHA = 0_,<br>_Figure 47: SPI timing diagram - slave mode and CPHA = 1_and_Figure 48: SPI_<br>_timing diagram - master mode_.<br>Updated_Figure 51: SAI master timing waveforms_and_Figure 52: SAI slave_<br>_timing waveforms_.<br>_Section : Ethernet interface characteristics_:<br>– added constraints on Pxy_C I/Os.<br>– updated typical td(TXEN)value in_Table 118: Dynamics characteristics:_<br>_Ethernet MAC signals for MII_.<br>Added_Section 7.1: Device marking_, and removed device marking sections for<br>all packages.<br>Updated_Table 127: Thermal characteristics_withΘJA,ΘJB, andΘJCvalues for<br>the UFBGA144 package.<br>Changed SPIx_SS to SPIx_NSS in:<br>– _Figure 1: STM32H723xE/G block diagram_.<br>– _Section 3.36: Serial peripheral interface (SPI)/inter- integrated sound_<br>_interfaces (I2S)_.<br>– _Table 7: STM32H723 pin and ball descriptions_.<br>– _Table 8: STM32H723 pin alternate functions_.<br>– _Section : SPI interface characteristics_.|



256/257 

DS13313 Rev 4 

**STM32H723xE/G** 

## **IMPORTANT NOTICE – PLEASE READ CAREFULLY** 

STMicroelectronics NV and its subsidiaries (“ST”) reserve the right to make changes, corrections, enhancements, modifications, and improvements to ST products and/or to this document at any time without notice. Purchasers should obtain the latest relevant information on ST products before placing orders. ST products are sold pursuant to ST’s terms and conditions of sale in place at the time of order acknowledgement. 

Purchasers are solely responsible for the choice, selection, and use of ST products and ST assumes no liability for application assistance or the design of Purchasers’ products. 

No license, express or implied, to any intellectual property right is granted by ST herein. 

Resale of ST products with provisions different from the information set forth herein shall void any warranty granted by ST for such product. 

ST and the ST logo are trademarks of ST. For additional information about ST trademarks, please refer to _www.st.com/trademarks_ . All other product or service names are the property of their respective owners. 

Information in this document supersedes and replaces information previously supplied in any prior versions of this document. 

© 2023 STMicroelectronics – All rights reserved 

DS13313 Rev 4 

257/257 

