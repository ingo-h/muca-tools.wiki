# Specifications
* programming language Python
* object oriented
* test driven
* command line tools
* capable of piping
* usable for scripting

# Outlook
Idea (not yet implemented):  
`~$ mucassdp --uuid=7f3a7b | mucascpd --service=audiorenderer | mucasoap volume=+5`

If you have a fixed device you can use `mucassdp` and `mucascpd` for one time to get device and service for `mucasoap` and then use that direct to set the volume e.g. with an infra red remote control using `lirc`.

# References
[1] [Exploring UPnP with Python](https://www.electricmonk.nl/log/2016/07/05/exploring-upnp-with-python/)