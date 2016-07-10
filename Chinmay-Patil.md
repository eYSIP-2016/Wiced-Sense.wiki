### Work done for the period 14/06/2016 to 27/06/2016
***
* Read about what is **BLE** and how it is different from other communication technologies.
* Researched about **Wiced Sense** and downloaded its sdk.
* Searched for different methods in which data from wiced sense tag can be acquired and pushed to network.
  Eg. Cylon js , Node js , PhoneGap , Android app , IBM bluemix
* Installed Ubuntu 16.04 on the system by partitioning file systems through gparted. Also understood about making
a **persistent usb stick** for any operating system.
* Got familiar with ubuntu os and installed cylon js , node js , cylon-ble on the system.
* Learnt basic coding in cylon js to **acquire data** from ble device on terminal.
* Read about various methods in cylon js to interact with web like HTTP, MQTT , Socket.io
* Successful in **logging** the data from ble device to local system.
* Tried programming the wiced sense tag using wiced sense sdk. Understood the method of **firmware recovery**.
* Started work on progress presentation.

### Work done for the period 28/06/2016 to 6/07/2016
***
* Modified the cylon code to get the data into csv format.
* Logged the data that is converted into **csv format** into a csv file.
* Understood the procedure to push the data from csv file into **mySQL database**.
* After testing this method we came to know that this method was not efficient and had data loss.
* Searched for other methods for taking the data into database. Used **'querystring'** module in node js for formatting URL query strings.
* Studied about cylon http api to send data over url to database.
* Succeeded in getting the data dynamically into the database directly from the cylon code.
* **Calculated the formulas** to convert the data from the sensors into a meaningful form. For eg. converted the x,y,z values from the magnetometer into angle. So that the compass can be rotated by that amount of degrees.
* Implemented communication between 2 Xbee modules.
* Programmed firebird 5 for the speed control task using pwm.
* Added **Xbee communication** to that code so that the bot can be triggered from cylon to reduce speed if it crosses a particular limit.
* Installed **serialport** library for **node js**. Established communication between cylon js and firebird 5 using Xbee.

### Work done on 7/07/16
***
* Took data samples for acceleration of firebird 5 by placing smart-phone on it and logging the data in csv.
* Plotted the data in **matlab** for x,y and z axis.
* Used **cumtrapz** function ( Cumulative trapezoidal numerical integration ) to get velocity from the acceleration samples.
* Searched for the method to get the proper output for the velocity of the robot.

### Work done on 8/07/16
***
* Discussed with mentors about the problem regarding finding the velocity.
* Read different documents for getting smooth output for velocity.
* Used abs function to get modulus of the obtained velocity and then passed it through low pass filter for approximating the results. The output is quite stable and needs to be tested for wiced.

### Work done on 9/07/16
***
* Searched for different methods for area mapping.
* Downloaded documents regarding area mapping and SLAM ( Self Localisation and Mapping ) and started reading the same.