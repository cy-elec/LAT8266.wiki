***

All commands can be categorized into three different groups, which are labeled 1 to 3 respectively.<br>
1. Command Mode → executed by just printing the command<br>
  The command mode will just execute the specified command
2. Query Mode → executed when adding a `?` after the command<br>
  The query mode will not execute the command, but return it's current settings
3. Set Mode → executed when adding a `=` after the command, followed by the value to be set<br>
  The set mode will not execute the command, but set the specified settings<br>
  **!! Attention !!** Strings are not encapsulated by `"`. Spaces in Strings have to be escaped by a `\`.

Commands may be chained with the separator `;`

### Booleans
  * `True = SUCCESS`
  * `False = FAILURE`

#### One must always invoke loop_cmd() - see Functions table down below

***

## Commands

<p align="center" >
<span><u>LAT 1</u></span><br>
<span>Simple Test Command that echoes <code>OK</code></span><br><br>
<span><u>VER 1</u></span><br>
<span>Print version info</span><br><br>
<span><u>HELP 1</u></span><br>
<span>Print links to this wiki and an on-board WebPage</span><br><br>
</p>

***

<p align="center" >
<span><u>HTREQUEST 1</u></span><br>
<span>Request an HTTP request using the loaded Header and Body.<br>Note that one has to specify HTHOST and HTPORT as well</span><br><br>
<span><u>HTTIMEOUT 23</u></span><br>
<span>Set the timeout for each HT operation in ms</span><br><br>
<span><u>HTDEFAULT 1</u></span><br>
<span>Request an HTTP request using a default header.<br>Use HTHOST, HTTYPE, HTPATH and HTPORT beforehand to set the necessary values</span><br><br>
<span><u>HTHOST 23</u></span><br>
<span>Set the HTTP host.<br>This will be used in HTDEFAULT and HTREQUEST to connect to the specified host</span><br><br>
<span><u>HTPATH 23</u></span><br>
<span>Set the path of the next HTTP request.<br>This will be used in HTDEFAULT</span><br><br>
<span><u>HTTYPE 23</u></span><br>
<span>Set the HTTP Request Type.<br>This will be used in HTDEFAULT</span><br><br>
<span><u>HTPORT 23</u></span><br>
<span>Set the port to connect to.<br>This will be used in HTDEFAULT and HTREQUEST to connect to the specified host</span><br><br>
<span><u>HTHEADER 23</u></span><br>
<span>Set the HTTP request Header manually.<br>To set the header, initiate the command with <code>HTHEADER=</code> and wait for the response <code>READ</code>.<br>Then transmit the whole header over UART.</span><br><br>
<span><u>HTBODY 23</u></span><br>
<span>Set the HTTP request Body manually.<br>To set the body, initiate the command with <code>HTBODY=</code> and wait for the response <code>READ</code>.<br>Then transmit the whole body over UART.</span><br><br>
<span><u>HTHEADERIN 12</u></span><br>
<span>Get the HTTP response header</span><br><br>
<span><u>HTBODYIN 12</u></span><br>
<span>Get the HTTP response body</span><br><br>
<span><u>HTCODE 12</u></span><br>
<span>Get the HTTP response code</span><br><br>
<span><u>HTBUFFER 123</u></span><br>
<span>Toggle the HTTP internal buffer on or off.<br>When disabled, incoming header and body will be printed to UART immediately and not saved internally.<br>VALUES <code>TRUE | FALSE</code></span><br><br>
</p>

***

<p align="center" >
<span><u>WIFISSID 23</u></span><br>
<span>Set or Query the Wi-Fi SSID</span><br><br>
<span><u>WIFIPASSWD 23</u></span><br>
<span>Set or Query the Wi-Fi Password.<br>Read access can be disabled by calling <code>LAT8266_HIDE_PASSWD()</code></span><br><br>
<span><u>WIFIRSSI 12</u></span><br>
<span>Query RSSI</span><br><br>
<span><u>WIFICONN 123</u></span><br>
<span>Query connection or Connect to Wi-Fi.<br>Set-Mode: Set Timeout in ms</span><br><br>
<span><u>WIFIIP 12</u></span><br>
<span>Query Wi-Fi IP</span><br><br>
<span><u>WIFICHNL 12</u></span><br>
<span>Query Wi-Fi channel</span><br><br>
<span><u>WIFIMAC 12</u></span><br>
<span>Query Mac Address</span><br><br>
<span><u>WIFINAME 123</u></span><br>
<span>Set or Query Wi-Fi Name</span><br><br>
<span><u>WIFIAUTO 3</u></span><br>
<span>Set Wi-Fi auto-reconnect - VALUES <code>TRUE | FALSE</code></span><br><br>
<span><u>WIFIAUTOSTART 23</u></span><br>
<span>Set or Query Wi-Fi auto-connect on startup - connection to previously established Wi-Fi network.<br>VALUES <code>TRUE | FALSE</code></span><br><br>
<span><u>WIFISCAN 123</u></span><br>
<span>Scan networks or Query last scan.<br> Set-Mode: Provide timeout in ms and execute</span><br><br>
<span><u>WIFIDISC 1</u></span><br>
<span>Disconnect from Wi-Fi network</span><br><br>
</p>

***
<p align="center">
<span><u>APSSID 23</u></span><br>
<span>Set or Query the softAP SSID</span><br><br>
<span><u>APPASSWD 23</u></span><br>
<span>Set or Query the softAP password</span><br><br>
<span><u>APCONN 123</u></span><br>
<span>Query connection or start softAP.<br>Set-Mode: Set max station num</span><br><br>
<span><u>APDISC 1</u></span><br>
<span>Disconnect softAp</span><br><br>
<span><u>APIP 12</u></span><br>
<span>Query the softAP WebInterface IP</span><br><br>
<span><u>APSTATION 1</u></span><br>
<span>Query the softAP connected station num.</span><br><br>
<span><u>APMAC 1</u></span><br>
<span>Query the softAP MAC address</span><br><br>
<span><u>APHIDE 123</u></span><br>
<span>Toggle the network visibility of the softAP.<br>VALUES <code>TRUE (hidden) | FALSE (visible)</code></span><br><br>
</p>

***

<p align="center" >
<span><u>MDNSSERVICE 23</u></span><br>
<span>Set or Query MDNS Service</span><br><br>
<span><u>MDNSQNAME 3</u></span><br>
<span>Query provided MDNS Name and display IP and Port of said device</span><br><br>
<span><u>MDNSNAME 12</u></span><br>
<span>Query own MDNS Name</span><br><br>
</p>

***

<p align="center" >
<span><u>REBOOT</u></span><br>
<span>Reboot/Reset the whole chip.<br>This also means that previously changed, and volatile memory blocks will be cleared.<br>E.g. user input, Wi-Fi connection, etc.</span><br><br>
</p>

***

<h2>Functions and Global Variables</h2>

| Function Name  | Description | Return Value|
| ------------- | ------------- | ------------- |
| WiFiStatusStr(void) | Reurns the current WiFi station status as text | String |
| LAT8266_HIDE_WIFI_PASSWD(void)  | Disable wifi password query. Cannot be disabled until reboot  | void |
| LAT8266_HIDE_AP_PASSWD(void)  | Disable softAP password query. Cannot be disabled until reboot  | void |
| LAT8266_WEB_INTERFACE(bool/void) | Disable/Enable Reflect.Web Interface / get current value | void/bool |
| connect(WIFI_CONNDEFAULTTIME, SILENT_MODE) | Connect to a specified network.<br>WIFI_CONNDEFAULTTIME - timeout in ms<br>SILENT_MODE - reduce output on UART| bool |
| disconnect(WIFI_CONNDEFAULTTIME) | Disconnect from current Wi-Fi network.<br>WIFI_CONNDEFAULTTIME - timeout in ms | bool |
| connectAP(HIDDEN, STATION_NUM, SILENT_MODE) | Create to a softAP.<br>HIDDEN - boolean to set visibility<br>STATION_NUM - sets max number of allowed stations (8 MAX)<br> SILENT_MODE - reduce output on UART | bool |
| disconnectAP(void) | Disconnect softAP.<br> void | bool |
| scan(WIFI_SCANDEFAULTTIME) | Scan for other Wi-Fi Networks.<br>WIFI_SCANDEFAULTTIME - timeout in ms | void |
| printLastScan(void) | Print last scan to UART | void |
| reflect(String) | Invoke UART commands from within code by supplying a command chain.<br>Syntax is the same as the normal UART Command syntax | void |
| loop_cmd(void) | **HAS TO BE CALLED IN THE MAIN LOOP TO WORK PROPERLY** | void |
| printHeader(void) | Print request header to UART | void |
| printBody(void) | Print request body to UART | void |
| printHeaderInput(void) | Print response header to UART | void |
| printBodyInput(void) | Print response body to UART | void |
| setHeader(String) | Set request header| bool |
| setBody(String) | Set request body | bool |
| getHttpCode(void) | Get response code | int |
| httpUsingDefault(void) | Invoke HTTP Request using the default command | void |
| httpRequest(void) | Invoke a manual HTTP Request | void |
| VAR: glb_RequestTimeout | HTTP Request timeout| unsigned long |
| VAR: MAC | Holds device MAC Address. Modifying won't change anything | String |
| VAR: MDNSName | Holds MDNS Name. Modifying won't have an impact until reconnecting | String |
