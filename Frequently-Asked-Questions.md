The following are a list of questions that have been asked numerous times on the forums. They address a lot of common pitfalls and explain a few new techniques not discussed above. Be sure to scan this list before making new inquiries on the forums. The following are listed in no particular order.

### My sketch worked before I upgraded to the latest version of the connector. What can I do?
When a new version of the connector is released, a lot of testing is done to ensure the code works the same or better than the last release. However, sometimes new changes are introduced that can make older sketches not work as well. In the unlikely event this happens, you can always downgrade the connector in the Library Manager to a previous version. If that fixes the problem, check the change notes to see what has changed and whether you need to change your sketch. If nothing seems obvious, open an issue and report the problem so it can be fixed in the next release.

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

    #include <Dns.h>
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
    ...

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

    #include <avr/pgmspace.h>
    ...
    const PROGMEM char query[] = "SELECT name, population FROM world.city";
    ...
    conn.execute(query, true);

### Can I use the new WiFi Shield 101?
Yes. There is an example on how to use the new WiFi Shield 101. See the File|Examples|MySQL Connector Arduino menu.

### Can I use the Ethernet Shield 2?
Yes and no. Yes, the connector will work with the new shield but you will need to make a minor change to the MySQL_Packet.h file. Open the MySQL_Packet.h file and change:

`#include <Ethernet.h>`

 to:

`#include <Ethernet2.h>`

And no because you cannot use the new shield (currently) with the Arduino IDE from arduino.cc. You must download the arduino.org software, not the software from arduino.cc. Yes, there is a difference. I won't go into that here, but suffice to say there are differences. To download the IDE, go to http://www.arduino.org/software. You can run it along side another version, just make sure you install it in another location. Once installed, you can compile your sketch but first change the include directives to list the following.

`#include <SPI.h>          // <---- Add this include`
`#include <Ethernet2.h>    // <---- Change to use the new library :)`

### I get an error that #include "Print.h" doesn't include the write method.

If you've updated your board libraries to Arduino 1.8.6 or later, you may receive a compilation error reporting an issue with the #include "Print.h" in MySQL_Encrypt_Sha1.h/.cpp as follows.

`.../Arduino/libraries/MySQL_Connector_Arduino/src/MySQL_Encrypt_Sha1.h:37:11: error: 'Print' has not been declared
`     using Print::write;
     
You can resolve the issue by changing the include to the following in MySQL_Encrypt_Sha1.h. This is due to slight reordering of the classes and methods in the Arduino SDK.

`#include <Arduino.h>
