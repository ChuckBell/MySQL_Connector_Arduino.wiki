### Welcome to the MySQL_Connector_Arduino wiki!
**`Under Construction and Subject to Change` **

This wiki is the new face of the Connector/Arduino project. Here you will find (for those that abhor long technical documentation) how to get started quickly using the connector as well as several examples of using the connector with some of the more popular Arduino boards. Later, you can find more details about the connector and how it works. 

For those of you new to this project, it is strongly recommended that you attempt the example sketches **before** attempting your complete project sketch. In fact, if you have problems, taking time to read through the troubleshooting section should provide you with answers to the most common problems. Pay particular attention to the limitations section.

Finally, please be sure to read **all** of the Wiki before opening a new issue for the connector. While the project page is monitored, it is not monitored daily so issues can go some time before being addressed. Plus, at this point, most of the common problems have already been solved. With that, enjoy!

- [Quick Start](https://github.com/ChuckBell/MySQL_Connector_Arduino/wiki#quick-start)
- [Limitations](https://github.com/ChuckBell/MySQL_Connector_Arduino/wiki#limitations)
- [Examples](https://github.com/ChuckBell/MySQL_Connector_Arduino/wiki#examples)
- [Troubleshooting](https://github.com/ChuckBell/MySQL_Connector_Arduino/wiki#troubleshooting)
- [Frequently Asked Questions](https://github.com/ChuckBell/MySQL_Connector_Arduino/wiki#frequently-asked-questions)
- [Change Log](https://github.com/ChuckBell/MySQL_Connector_Ardiuno/wiki#change-log)
- [API](https://github.com/ChuckBell/MySQL_Connector_Arduino/wiki#api-documentation)
- [For More Information](https://github.com/ChuckBell/MySQL_Connector_Arduino/wiki#for-more-information)

# Quick Start
To start using Connector/Arduino (hence connector or library), you must first have the Arduino IDE installed along with the correct drivers (if required) to access your Arduino board.

To install the connector, open the Arduino IDE and select _Sketch_ | _Include Library_ | _Manager Libraries..._ and wait until the manger finishes loading. Then, type `MySQL` in the search box and click _Install_ to install the latest version of the connector. The following shows an example of what you should see in the Library Manager.

![Install the MySQL Connector with Library Manager](https://github.com/ChuckBell/Wiki-Images/blob/master/connector_arduino/LibraryManager.png)

You also need access to a MySQL server running on your local network or accessible from your local network (watch out for firewalls!). In addition, you need to create a user account on the MySQL server for your Arduino. Since most will be using a local MySQL server, it is fine to use an account that is not tied to a specific host. Savvy MySQL users will want to improve that if you plan to use a MySQL server on the Internet.

To create a user account that has access to the database(s) you want to use from your Arduino, issue the following commands. Substitute a user name and password of your choice. Also, be sure to list the databases that you want to grant access.

`CREATE USER 'arduino_user'@'%' IDENTIFIED WITH mysql_native_password BY 'secret';`
`GRANT ALL ON <comma separated list of databases> TO 'arduino_user';`

Notice the use of `mysql_native_password` in the `IDENTIFIED WITH` clause. This is for the latest versions of MySQL that support newer authentication protocols (the default has changed). If you are using a (much) older version, you may not need this clause. 

# Limitations
Microcontrollers by their nature have limited memory and limited processing power. Despite that, you can achieve quite a lot with the Arduino platform. However, there are real limits of what can be done within the limited memory and processing power of the Arduino platform wit respect to memory intensive or processor intensive applications such as network clients.

Thus, it may come as no surprise that the Connector/Arduino library has a number of limitations that place bounds on what is possible with such limited hardware. The following lists the major limitations of the library for you to consider when building you own MySQL client sketches. While some of these may be mitigated by using a "bigger" Arduino, you should consider these the upper bounds for what is possible on the more popular Arduino boards.

* Query strings (the SQL statements) must fit into memory. The connector uses an internal buffer for building data packets to send to the server. However, the library supports the use of PROGMEM strings.
* Similarly, the combined length of a row returned from the server (data size in bytes) must fit into memory. Attempting to read a row from a table with 250 columns of integers isn't going to work. Keep your results sets as narrow (fewest columns) as possible and use a `WHERE` clause to limit the number of rows returned. 
* Result sets from `SELECT` (for example) queries must be read starting with fetching the columns then the complete rows one row at a time and one field at a time. Failure to do so will result in mysterious packet errors (because you didn't read all of the data).
* Server error responses are processed immediately if and only if the `#debug` directive is defined. If so, the connector prints the error code and message to the serial monitor otherwise, the errors may be suppressed.
* The connector is written to support the current and recent releases of MySQL from Oracle Corporation. While there are variants maintained by other vendors, they may have some modifications that introduce subtle incompatibilities. If you encounter strange errors or issues using the connector with your MySQL server, ensure you are using the server binaries distributed by Oracle.
* For newer versions of MySQL that use the newest security plugins, you must use the `mysql_native_password` plugin for any user you want to use with the connector. The connector does not support the latest authentication plugins.
* The connector is written to adhere to the Arduino Ethernet (and compatible WiFi) class libraries. If you plan to use a shield that comes with its own library, be sure to check that it is 100% compatible (has same classes and methods). Otherwise, you will not be able to use the connector with that shield without modification. 

# Examples

# Troubleshooting
This section presents a short but proven practice for troubleshooting sketches that use the connector. Should you have a situation where your sketch fails or doesn't work when modified or moved to another network, deployed, etc., following this process can help isolate the problem.
1. Verify the network. Try connecting another computer in place of the Arduino to ensure you can connect to the network and the database sever. Correct any network issues before moving on.
2. Verify your user account. With the same computer, try logging into the database using the credentials in your sketch. Correct any issues with permissions and user accounts before moving on.
3. Check permissions. If you restart your Arduino and still cannot connect, go back and verify your permissions again.
4. Check network hardware. Make sure there are no firewalls, port scanners, etc. that are blocking access to the database server.
5. Isolate your code. Once all connection problems are solved, check your code. Chances are you can comment out or remove most of the code to check only the bare minimum parts. I recommend breaking the code into sections and testing each until you encounter the section with the problem.
6. Check your hardware. When all else fails, try another Arduino. I've seen cases where an Arduino breaks or has a short or some other failure where it can boot and run simple sketches but anything more than that it fails.

# Frequently Asked Questions
The following are a list of questions that have been asked numerous times on the forums. They address a lot of common pitfalls and explain a few new techniques not discussed above. Be sure to scan this list before making new inquiries on the forums. The following are listed in no particular order.

### Can I use the connector to connect to other database servers?
No. The connector was developed and tested to work with MySQL server from Oracle.

### Can I use the connector with non-Arduino compatible Ethernet modules?
The connector only works with Ethernet shields and modules that support the Arduino Ethernet class. If your module requires a new Ethernet class that differs, it will not work with the connector.

### My sketch is locking up. What do I do?
The problem can be one of several things, but the most likely cause is running out of memory or dropping the network. Check your memory usage to ensure you have enough memory. You can switch to a large Arduino if your sketch outgrows your board. For network issues, you can use the connect/close or the reboot techniques above.

### I'm getting “multiple definition of `Connector::check_ok_packet()` and similar compiler errors. What is wrong?
If you are seeing compiler errors about duplicate functions and similar, it is because you have the connector code in more than one place. That is, you have duplicated the code in your Libraries or sketch folder. On Windows machines, this is possible if you copy the archive to a temporary folder or unzip it in multiple locations. Be sure only one copy of the `MySQL_*` files exist in the `Libraries` folder.

### I’m getting `error: 'column_names' was not declared in this scope` and similar compiler errors. What is wrong?
You must enable `WITH_SELECT` in `MySQL_Cursor.h` to enable the methods for processing result sets (`SELECT` queries).

### I get compiler errors when trying to do a query with variables.
Be sure to `sprintf()` and `dtostrf()` to format your query with variables. The code does not support variable substitution.

### What is the 3306 in the example code?
It is the port on which the MySQL server is listening. You can specify another port, but your MySQL server must be setup to listen on the port. 3306 is the default setting.

### My queries aren’t working!
You should test your queries using the mysql client before attempting to run your sketch. Many times there are small syntax errors that you must fix before the query will work.

### Why aren’t select queries enabled by default?
I purposefully disabled the code to process result sets to save a few bytes. That is, if your sketch (like most) are just inserting data, it does not need the extra code taking up valuable memory. 

### I keep getting `Connection failed`. 
If you are getting a connection failed message (as written into your sketch), it is most likely your Arduino is not connected to the network properly or your user account and password is not correct or the user does not have permissions to connect. Use a second computer and the credentials from your sketch to check to see you can connect. Resolve any issues and retry your sketch.

### I get the error, `Connector does not name a type`. What’s wrong?
The most likely scenario is you have not placed the connector in your Arduino Libraries folder or you have renamed it or you placed it in another folder. Be sure it is installed correctly and restart your IDE.

### Can I assign an IP to the Arduino?
Yes, use one of the alternative set of parameters for the Ethernet class to setup the IP manually. See `https://www.arduino.cc/en/Reference/EthernetBegin`.

### Can I use a hostname instead of an IP address for the server?
Yes, but it requires using the dns library as follows.

`#include <Dns.h>
...
char hostname[] = "www.google.com”;  // change to your server’s hostname/URL
...
IPAddress server_ip;
DNSClient dns;
dns.begin(Ethernet.dnsServerIP());
dns.getHostByName(hostname, server_ip);  
Serial.println(server_ip)
Serial.println("Connecting...");
if (conn.connect(server_ip, 3306, user, password)) {
...`

### Can I use more than one query?
Yes, just make sure you have enough memory for the strings.

### I get `PACKET_ERROR`. What’s that?
This error occurs when the connector receives the wrong packet header or an unexpected response from the server. It occurs most often when using select queries where there are additional rows that are not read. See the examples above to ensure you are processing the entire result set. You can also use a WHERE or LIMIT clause to help restrict the number of rows returned.

### I see garbage characters in the serial monitor.
Check to make sure the baud rate of the serial monitor matches your sketch. Change one or the other to match and you should see valid characters.

### I get `Connection Failed`. What could be wrong?
You have one or more of the following incorrect:
* server address
* using static IP (try DHCP)
* the network connection isn't viable or behind a switch
* the user credentials do not work

Your best diagnostic is to use a second computer on the same Ethernet line with the same credentials (server address, user, password) and attempt to connect. If you can, then you may have a problem with your hardware.

### I still cannot get the connection to work, what else can I try?
You should use one of the examples that come with the Arduino IDE such as the Web Client sketch. Try this and if that works, you know your Ethernet shield is working. You can do the same for the WiFi shield. Once you verify the shield works, go back and check your MySQL server and test connecting to it from another computer until the credentials and permissions are correct.

### I am using a second computer but I still cannot login to the database.
The top causes are:
* the IP address of the server has changed
* there is a firewall blocking incoming connections on 3306
* the network port/router/switch doesn't work
* the user and host permissions are not correct (Cannot login)

### How can I find my MySQL server IP address?
There are many ways. If you are running Linux, Unix, or Mac OS X, use this:

`ifconfig`

For Windows use this:

`ipconfig`

You will find the IP address in the output of these commands.

You can also do this in a mysql client:

`show variables like 'hostname';`

Then use ping (from a terminal) to ping the hostname shown. The output will show the IP address.

### Does the connector work with GPRS modules?
No. Only the Arduino Ethernet or WiFi shields.

### How do I record the date and time of my event?
Use a timestamp column in your table. This will be updated with the current time and date when the row is inserted.

### How do I use `PROGMEM` for storing strings?
Include the program memory space header then declare your string with the keyword as shown. Remember to use the optional second parameter in the query method when passing in these strings for queries. 

`#include <avr/pgmspace.h>
...
const PROGMEM char query[] = "SELECT name, population FROM world.city";
...
conn.execute(query, true);`

### Can I use the new WiFi Shield 101?
Yes. There is an example on how to use the new WiFi Shield 101. See the File|Examples|MySQL Connector Arduino menu.

### Can I use the Ethernet Shield 2?
Yes and no. Yes, the connector will work with the new shield but you will need to make a minor change to the MySQL_Packet.h file. Open the MySQL_Packet.h file and change:

`#include <Ethernet.h>`

 to:

`#include <Ethernet2.h>`

And no because you cannot use the new shield (currently) with the Arduino IDE from arduino.cc. You must download the arduino.org software, not the software from arduino.cc. Yes, there is a difference. I won't go into that here, but suffice to say there are differences. To download the IDE, go to http://www.arduino.org/software. You can run it along side another version, just make sure you install it in another location. Once installed, you can compile your sketch but first change the include directives to list the following.

`#include <SPI.h>          // <---- Add this include
#include <Ethernet2.h>    // <---- Change to use the new library :)`

# Change Log

# API Documentation
This section is for those who want to know a bit more about how the connector works and what functions are available. If you plan to modify the connector for your own use or to improve some part under the license, this section should give you a place to get started.

# For More Information
You may submit questions and problems with using the connector (but *not* generic Arduino questions) as an issue on Github, but before asking your question, *be sure you’ve read this document in its entirety* before opening a new issue. Chances are, others have seen your problem and a solution already exists. I will also accept special requests emailed to me directly at drcharlesbell@gmail.com, but I reserve the right to delay my response until time permits. Thus, do not expect an immediate answer (but sometimes I will respond within 24-72 hours).
