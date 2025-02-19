Welcome to the UART_Projects wiki!

| Project Name | Description |
| --- | --- |
[Nucleo-G071RB_UART_DMA_Idle_Circular](https://github.com/karlyamashita/Nucleo-G071RB_UART_DMA_Idle_Circular) | This project demonstrates how to setup UART with DMA (`Circular mode`) and idle detection. Receive any string of variable length.
[Nucleo-G431RB_Three_UART](https://github.com/karlyamashita/Nucleo-G431RB_Three_UART) | This project will show you how to 3 UART instances with DMA (`Normal mode`) and Idle detection. Receive any string of variable length.
[Nucleo-G431RB_UART_Packets](https://github.com/karlyamashita/Nucleo-G431RB_UART_Packets) | This project will show how to create a UART data structure with a ring buffer for receiving binary packets with a checksum. This is for fixed size packets. This will queue a good packet for parsing by user. If the packet has missing byte(s), extra byte(s) or corrupt byte(s), it will **not** queue the packet.
[Nucleo-G431_UART_IT_Idle](https://github.com/karlyamashita/Nucleo-G431_UART_IT_Idle) | This Project will show you how to use HAL_UARTEx_ReceiveToIdle_IT and HAL_UARTEx_RxEventCallback to receive variable length data packets. 
