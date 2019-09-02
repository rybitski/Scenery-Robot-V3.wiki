![](http://rybitski.com/wp-content/uploads/2019/09/DATA-FLOW.jpg)

### Introduction
The next step is to set up the server. The server used here is called Express.js and, Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications. For more explanations on exactly what node is, refer to the Control Interface portion.

### What is Express and what is a Pi?
Express is a web application framework that is based on Node.js, which itself is basically more robust way to run Javascript for a website. Express is not a very strong server, focusing more on being lightweight and easy to use. This is ideal for our purposes since we are not sending much data at all, rather we need a server that can work on small devices like the Pi.

What is this Raspberry Pi? It is a small single board computer with a large number of capabilities but a limited performance level. For us, the Pi is just a tiny computer tower. We basically just need it to act as a computer, so the server code can turn it into a server. 

### Making your Server
What you will need to set up a server:

 1. A laptop
 2. A Raspberry Pi
 3. An SD card
 4. The router you already set up
 5. A monitor, keyboard and mouse to connect to the Pi

#### Step 1 - Setting up the Pi
The Pi does not come preloaded with a robust operating system so we need to actually put something on it that can run. I recommend using Raspbian, which I have found is easy to install and use. To install Raspbian, just refer to their easy guide: [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/). The one addition I have is that plugging in a keyboard, mouse and monitor to the Pi makes its setup miles easier. 

#### Step 2 - Setting up Node.js on the Pi
At this point, when you boot your Pi, there should be a normal GUI that looks like any other desktop. Now you need to connect to actual wifi (NOT the router that you have yet). Go into the terminal and install npm and node. There are a couple steps to this (most of this tutorial was from biskis from his [page](https://www.instructables.com/id/Install-Nodejs-and-Npm-on-Raspberry-Pi/) . First enter the command:

    uname -m
There are three options: ARMv6, ARMv7 or ARMv8. If the response starts with armv6 than that's the version that you will need. For example for raspberry pi zero W you will need ARMv6. 
Go to  [node.js download page](https://nodejs.org/en/download/)  and check right click on the version of ARM that you need and choose Copy Link address.

After that in the terminal using wget download the tar.gz file for that version. Just type wget, paste the link copied before and make sure the extension is .tar.gz. If it's something else change it to this and it should be ok. For example I will need ARMv6 and I will type this in my terminal:

    wget https://nodejs.org/dist/v8.9.0/node-v8.9.0-linux-armv6l.tar.gz
Using tar that is already installed with the system on your raspberry pi just type this (make sure you change the filename with the file that you have)

    tar -xzf node-v8.9.0-linux-armv6l.tar.gz
Then copy Node.js to /usr/local

    cd node-v6.11.1-linux-armv6l/
    sudo cp -R * /usr/local/
Check if node and npm are installed correctly. This lines should print the version of node and npm installed.

`node -v`  
`npm -v`

#### Step 3 - Getting the Server Script on the Pi
This step is relatively easy. All you have to do is go on to our github and download the "Middleman" folder. Make sure it is in a locale under usr/local (so it has access to Node and npm). 

#### Step 4 - Making the Server "Forever"
An important aspect is making the Pi portable and self sufficient. Therefore, we don't want to have to open up a monitor and use a mouse/keyboard every time we want to start a server. We will use a script called [forever.js](https://github.com/foreverjs/forever) to have the server start on bootup regardless of anything else. All you have to do is open up the terminal and enter: 

`sudo npm install forever -g`

Then navigate (in the terminal) to the Middleman directory and type this into terminal:

`forever start index.js`

#### Step 5 - Setting the correct network
At this point, you no longer need connection to the internet to use the Pi. There are two ways to connect to the robot's wifi. The one we recommend is to hardwire the connection directly from the router to the Pi with an ethernet cable. The option is to go to change the wifi in the top right of the desktop to the correct wifi. Either way, after doing this, navigate to the /etc/wpa_supplicant/wpa_supplicant.conf file in the Pi and delete all other networks.

That's it! You now have a Pi serving as a virtual server!

