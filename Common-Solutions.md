The following are code fragments and suggestions for solving some of the more common problems working with MySQL, data, and the connector.

### Enabling DEBUG Mode
The DEBUG mode adds additional messages to the Serial Monitor when connecting and running queries. It can be especially helpful when developing your sketches. It is highly recommended to enable DEBUG until you are satisfied your sketches are running correctly.

To enable debug mode, open the `MySQL_Packet.h` file and add the following line near the top but before the class declaration. You should now see the additional messages as well as the version of the MySQL server when connected. 

`#define DEBUG`

DEBUG mode also allows you to use the `print_packet()` method for deeper debugging of the connector as well as seeing the text of any error messages returned from the server.

### Specify Default Database

### Getting Number of Rows Affected

### Replacing Values in SQL Commands for Variables

### Storing Floating Point Values

### Inserting Multiple Rows in a Single Query

### Recording Datetime for a Row

### Using a Lookup Table

### Retrieving a Field Value in a Variable

### Preventing Dropped Connections

### Using PROGMEM for Query Strings (SQL)

### Connect/Reconnect

### Reboot

