
### AWR1843 & Particle Argon
When trying to communicate, the AWR1843 natively uses UART at a baud rate of 918000 which is too fast for the computer to read. When trying to interface the Argon, the two cannot communicate via UART as the Argon can utilise a baud rate of 115200. If the computer itself cannot read the data being sent from the AWR1843 then trying to interface the Argon via UART wouldn't work also due to the discrepancies in the data transmission rate. Therefore, the solution to interfacing the two boards was to have them communicate via SPI and convert the message to JSON to be sent to the dashboard. Although, this solution seems to be good resolution to the problem, it introduces a few more challenges to the process. First, it was hard to get the Argon to cooperate as the slave so a polling SPI was used to determine when to read/write the data. Another problem with using SPI was that the AWR1843 sends a dense amount of data which makes it hard to transfer it via bluetooth due to the slow transmission speed.

### Data Transfer
When attempting to transmit the data using the Zephyr JSON library, the program would continuously hang. The cause for this error was hard to pin-point exactly, but could be narrowed down to the use of the Zephyr JSON library. Therefore, a JSON library was developed to handle sending information to the dashboard. The library was essentially based off the TCP protocol as we needed to split the data into separate bytes and reassemble it after being sent. The main reason for having to do this was that the data being sent to the dashboard consisted of floats and we didn't know the size for each data package. This meant that we needed to split the data into bytes and then measure them and chop them into equal parts since bluetooth can only handle 20 bytes for the package. Therefore, we send the datastream as separate chunks and reassemble it once it had been received. To do this, a handshake protocol was used to send header 1 then the data then header 2 and some data etc. This allowed us to decipher what order to compile the data to receive the complete message. It compares the ID at the end to make sure the IDs come in chronological order. The library also compares the expected size with the actual size that it was told initially, and if they do not match it drops the entire datastream. This library was then used to transfer data to the dashboard in real time. A main benefit of doing this was to increase the reusability of the code and allow the JSON to be implemented on future generations of the device if required.


### Machine Learning
For the data processing component of the sensor, the mmW development kit handles a lot of the processing duties. The on-board ADC does most of the filtering for us to help achieve good data samples. Since the output consists of the coordinate of the point that it detects, most of the signal processing is handled by default using the actual board. For the machine learning aspect of our approach, we decided to use a form of clustering to help analyse the reading from the sensor. The clustering works by taking a series of points and identifying if they belong to a single object. It helps create a relationship for points within a range of 10-25cm and identifies them as one object. This method was developed using the Sci-KitLearn library. The clustering algorithm is particularly useful as the mmW can detect objects with an approximate 10cm error which means that most objects will be correctly categorised into appropriate clusters. This is beneficial in allowing us to distinguish static objects from moving objects, which enables us to determine the room occupancy.


### Reconfigurability
The following steps were taken to ensure that the project could be deployed in the field by non-project members:
* Well maintained GitHub repository with up to date file structure and helpful commit messages
* Detailed Wiki outlining the purposes and aims of the project as well as the system overview
* Appropriately commented code to ensure readability by non-familiar users
* Organised file structure including the use of re-usable libraries for repeated code (e.g. JSON)
* One main script to be run once all the appropriate hardware has been flashed


### Completeness of KPIs
Radar Sensor
* Can more realistically achieve a range of 10x10m
* 20x20m possible using larger areas
* Resolution is accurate to within 10cm
* Has a velocity resolution of 1m/s

Communication Systems
* Transmits at 2 frames per second
* Has a delay of no greater than 1 second
* Data loss is negligible hence  is < 10%

Machine Learning
* Can accurately determine a group of points as a single object
* Filters out static objects
* Objects must be moving at least 0.1m/s to be detected as a cluster

Data Visualisation
* Data updates within 1 second and accurately tracks position in real time
* Can accurately update multiple objects in real time

Firmware Integration
* Can track at least 3 occupants, and can even track more than the desired occupancy 
* Works extremely well at closer ranges e.g. < 7m
* Updates data to the online dashboard

