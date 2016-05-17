### Topics
* Short range and low power wireless protocols (e.g., zigbee)
* AT commands

### Short range and low power wireless protocols (e.g., zigbee)
* **introduction**

  ZigBee is an IEEE 802.15.4-based specification for a suite of high-level communication protocols used to create personal area networks with small, low-power digital radios.

  * The ZigBee protocol:

    The ZigBee protocol has been created and ratified by member companies of the ZigBee Alliance. Over 300 leading semiconductor manufacturers, technology firms, OEMs and service companies comprise the ZigBee Alliance membership. The ZigBee protocol was designed to provide an easy-to-use wireless data solution characterized by secure, reliable wireless network architectures.

  * The ZigBee advantage:

    The ZigBee protocol is designed to communicate data through hostile RF environments that are common in commercial and industrial applications.

    ZigBee protocol features include:

    * Support for multiple network topologies such as point-to-point,
    * point-to-multipoint and mesh networks
    * Low duty cycle – provides long battery life
    * Low latency
    * Direct Sequence Spread Spectrum (DSSS)
    * Up to 65,000 nodes per network
    * 128-bit AES encryption for secure data connections
    * Collision avoidance, retries and acknowledgements

  * ZigBee application:

    ZigBee enables broad-based deployment of wireless networks with low-cost, low-power solutions. It provides the ability to run for years on inexpensive batteries for a host of monitoring and control applications.

* **Related to our lab**

  In this lab, we will use XBee which is one type of devices using ZigBee protocol. With XBee chips, we can send and receive data between Nitrogen6X and Propeller board so that we can control the BOE-BOT robot.

* **Question for the topics or our lab**

 No question about this topic now!

### AT commands
* **introduction**

  AT commands are instructions used to control a modem. AT is the abbreviation of ATtention. Every command line starts with "AT" or "at".

  These commands came from Hayes command set. Hayes command set is a specific command language originally developed by Dennis Hayes for the Hayes Smartmodem 300 baud modem in 1981.

  Here are some of the tasks that can be done using AT commands with a GSM/GPRS modem or mobile phone:

  * Get basic information about the mobile phone or GSM/GPRS modem. For example, name of manufacturer (AT+CGMI), model number (AT+CGMM), IMEI number (International Mobile Equipment Identity) (AT+CGSN) and software version (AT+CGMR).

  * Get basic information about the subscriber. For example, MSISDN (AT+CNUM) and IMSI number (International Mobile Subscriber Identity) (AT+CIMI).
 
  * Get the current status of the mobile phone or GSM/GPRS modem. For example, mobile phone activity status (AT+CPAS), mobile network registration status (AT+CREG), radio signal strength (AT+CSQ), battery charge level and battery charging status (AT+CBC).

  * Establish a data connection or voice connection to a remote modem.

  * Send and receive fax.

* **Related to our lab**
  
  Since the XBee RF modules supports AT command mode, we can use AT commands to configure the XBee module. Thus, in this lab, we will try to use AT commands through kermit terminal to configure the XBee chips.

* **Question for the topics or our lab**

 No question about this topic now!

  