## J1708 -> RS232 converter

Данный проект представляет из себя конвертер J1708 -> RS232. 
Используемый MCU: STM8S103F3P6. Используется два uart - аппаратный и софтовый.

### Pin description: 

```
--SOFT UART
PORTD2 - SOFT UART TX
PORTD3 - SOFT UART RX
Used TIMER1 for sampling
--HW UART
PORTD5 - HW UART1 TX
PORTD6 - HW UART1 RX
--LED
PORTB5 - LED RUN
```
### Параметры
```
--BAUDRATE
9600
Fclk = 16 MHz (internal RC)
```

