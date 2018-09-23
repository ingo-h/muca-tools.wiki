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
I have taken many code and ideas from the communitiy. Many thanks to this people and institutions:  
[1] Ferry Boender: [Exploring UPnP with Python](https://www.electricmonk.nl/log/2016/07/05/exploring-upnp-with-python/)  
[2] Python community: [Python 3.5.5 documentation](https://docs.python.org/3.5/)  
[3] Fotis: [Using the Python mock library to fake regular functions during tests](https://fgimian.github.io/blog/2014/04/10/using-the-python-mock-library-to-fake-regular-functions-during-tests/)  
[4] Mike Lin: [Python Mocking 101: Fake It Before You Make It](https://blog.fugue.co/2016-02-11-python-mocking-101.html)  