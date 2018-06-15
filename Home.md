# About application / O aplikaci
## English
Logger is application for logging logs via UDP.

The application receives UDP messages in the following format (and then writes these logs into a file):

`\n<device name>/<process>;yyyy-MM-dd hh:mm:ss <Log level>  <message>`

where the Log level is as follows:

* E - Error
* W - Warning
* I - Info
* D - Debug
* X - eXtended

For example:

`DEV-01/measurement;2018-01-01 15:24:52 E  Read error`

## Česky

Logger je aplikace pro záznam logů přicházejících přes protokol UDP.

Aplikace přijímá UDP zprávy v následujícím formátu (a následně tyto logy zapisuje do souboru):

`\n<název zařízení>/<proces>;yyyy-MM-dd hh:mm:ss <Log level>  <zpráva>`

kde Log level je následující:

* E - Error
* W - Warning
* I - Info
* D - Debug
* X - eXtended

Např.:

`DEV-01/measurement;2018-01-01 15:24:52 E  Read error`


![alt text](https://github.com/fialot/Logger/blob/master/LoggerEN.png)