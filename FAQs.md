**What on earth is this terminal and how do I tell it to do things?**
This terminal is a way for you to communicate directly to the computer to tell it to do things like run programs without the need for a graphical interface. It's basically the same for Mac and Linux computers so I suggest taking 5 minutes to look at a handy [tutorial](https://macpaw.com/how-to/use-terminal-on-mac). If you're on Windows in 2019, you're in luck! Windows 10 now offers the ability to run a bash shell natively. Just refer to [this](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/). 

**How do I proceed if I cannot locate my YUN on the WiFi network?**

The first and easiest item to check is to see if the YUN is emitting its own WiFi signal. If it is, it has forgotten your WiFi network and will need to be set up again with the network details. The YUN will “strand” itself if it boots up without the WiFi network being available, and it will not make further attempts to connect to the known network even if the YUN is restarted. If the YUN does not emit a WiFi signal, there are many free mobile apps that allow you to scan for devices on the network, and if the YUN is connected, you should be able to see its IP address.

  

**I cannot access the YUN with .local**, **so how do I load the web interface?**

On some configurations, the YUN will not be accessible with “.local” URL formats, so you must type in the IP address of the YUN directly into the web browser. If the YUN is emitting its own WiFi signal, it will use the default IP address of 192.168.240.1 .

  

**How do I perform runtime debugging for my code if it is running on the YUN?**

The Arduino code Process simply triggers a session on the Linux environment where the code executes, so you can see what the code outputs without running it from the Arduino code, instead using SSH over PuTTY, which will show terminal output. Be careful if you use printline debugging, as the console is what the Process library reads to process Bridge data.

**How do I contact you if I have more questions, bugs to report, or general problems with our entire framework?***

If you navigate to [https://github.com/rybitski/Scenery-Robot-V3/issues](https://github.com/rybitski/Scenery-Robot-V3/issues), the issues section of our GitHub, and post the matter at hand, the developer most able will respond as quickly as we can.



