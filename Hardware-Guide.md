One of the most often asked questions about the connector is how to make it work with a specific set of hardware. Most of the questions center around how to make the connector work with a specific Arduino board, shield, networking module, etc. While it isn't practical to list each and every combination of hardware and how to modify the connector to make it work, there is a way you can determine if your hardware is capable of using the connector. This section reveals this mystery by examinging the following areas.
* Arduino Compatibilty
* Modifying the Connector
* Selecting the Right MySQL Server
* Setting Expectations

Once you've read through the following sections, you should have a better idea whether you can use the connector with your chosen hardware and what (if any) changes are needed. Indeed, you can use these sections as an evaluation guide to help you set your hardware up for use with the connector. If you find any of these areas do not match your hardware, you can at least be prepared for any potential challenges if you choose non-Arduino or similiar unorthodox hardware.

### Arduino Compatibility
The first and most common hardware (and software) issue concerns Arduino compatibility. The connector was written to work with any networking shield connected to an Arduino or Arduino compatible board with sufficient memory (see limitations) that **also** conforms to the `Ethernet` or `WiFi` libraries.

More specifically, if you are trying to use an Arduino-like device with a shield or module that is advertised as "Arduino friendly", be certain the hardware used the Arduino networking libraries. If either the device or the shield or module require special compilers, libraries, etc., it is unlikely the connector will work without modification.

That isn't to say the connector won't work with your hardware; only that you may have some work to do to make it work. For example, some shields and modules come with thier own libraries that can and will work because they have the same classes and methods as the Arduino libraries. The trick to getting them to work is modifying the connector code to use the new library.

### Modifying the Connector


### Selecting the Right MySQL Server
This was discussed in the limitations section, but it is important to include as part of the process of getting your hardware ready. Recall, the connector was written for use with an Oracle-provided MySQL server version 5.6 or later. While there are other variants of MySQL that may work, you should start by using an Oracle-provided release until you are certain your sketches work. Too many times users have attempted to write their entire sketch only to discover some minor incompatibility with their MySQL installation. Do yourself a big favor and start with the version that is known to work (Oracle's MySQL) then, if you're brave enough, you venture down the variant pathway.

In addition, if you are using MySQL 8.0, be sure to use the `mysql_native_password` authentication plugin for all of the user accounts you create. The connector does not conform to the newer SHA1-based authentication plugins. 

### Setting Expectations

