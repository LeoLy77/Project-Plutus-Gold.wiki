# 1.0 Hardware Interfacing

### AWR1843 & Particle Argon
When trying to communicate, the AWR1843 natively uses UART at a baud rate of 918000 which is too fast for the computer to read. When trying to interface the Argon, the two cannot communicate via UART as the Argon can utilise a baud rate of 115200. If the computer itself cannot read the data being sent from the AWR1843 then trying to interface the Argon via UART wouldn't work also due to the discrepancies in the data transmission rate. Therefore, the solution to interfacing the two boards was to have them communicate via SPI and convert the message to JSON to be sent to the dashboard. Although, this solution seems to be good resolution to the problem, it introduces a few more challenges to the process. First, it was hard to get the Argon to cooperate as the slave so a polling SPI was used to determine when to read/write the data. Another problem with using SPI was that the AWR1843 sends a dense amount of data which makes it hard to transfer it via bluetooth due to the slow transmission speed.


### Machine Learning
machine learning -> so many data points (challenge to identify human)