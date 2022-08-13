# Error Codes and Issues

| SECTION | Error Code | Issue |
| ---------- | ---------- | ---------- |
| * | ERROR xxx  | xxx ~ invoked command -> command not recognized |
| * | ERROR NOCMD | there is no command option available for the specified command - refer to [[Commands, Functions and Variables]] |
| * | ERROR VALUE | the provided value is not applicable to the command |
| HTTP | ERROR INCOMPLETE | HTDEFAULT either HOST or PATH is missing |
| HTTP | ERROR BODYFOUND | HTDEFAULT requesting query type and cannot clear body - HTTP bad request |
| HTTP | ERROR MDNSQ | HTREQUEST cannot resolve mdns host |
| HTTP | ERROR TIMEDOUT | HTREQUEST exceeded glb_RequestTimeout |
| HTTP | ERROR CANCELLED | HTREQUEST connection closed |
| HTTP | ERROR REQUEST | HTREQUEST could not connect to host |
| HTTP | ERROR NOCONN | HTREQUEST not connected to the internet |
| HTTP | ERROR TIMEDOUT | HTHEADER or HTBODY timed out before reading end of header/body |
| MDNS | ERROR ALLOCQ | MDNSQNAME could not allocate memory |
| MDNS | ERROR MDNSBEGIN | MDNSQNAME could not start mdns service |
| MDNS | ERROR ALLOCM | MDNSSERVICE could not allocate memory |
| MDNS | ERROR MDNSQ | MDNSQNAME cannot resolve mdns name |
| WIFI | ERROR TIMEDOUT | WIFICONN exceeded provided timeout |
| WIFI | ERROR SSID | WIFICONN missing SSID |
| WIFI | ERROR TIMEDOUT | WIFISCAN exceeded provided timeout |
| WIFI | ERROR TIMEDOUT_NOCONN | WIFISCAN exceeded provided timeout or failed to reconnect |
| WIFI | ERROR NOSCAN | WIFISCAN? invoked query before execution |
| WIFI | ERROR SCANNING | WIFISCAN failed to scan |
| WIFI | ERROR ACCESS | WIFIPASSWD? read access has been disabled |
| AP | ERROR ACCESS | APPASSWD? read access has been disabled |
| AP | ERROR CAP | APCONN failed to create softAP |
| AP | ERROR SSID | APCONN SSID is empty |
| AP | ERROR DISC | failed to disconnect softAP |
| AP | ERROR PASSZ | password length is too short (must be >= 8) |