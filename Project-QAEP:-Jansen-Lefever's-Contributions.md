   A large part of my time on this project was researching and theory testing different ideas. One of my first jobs was to find out if we could successfully PXE boot a Linux computer. What I had to do was reconfigure Windows Deployment Services to boot up Linux instead of Windows 10. The tricky part was having to go into file explorer and copy the right files to the right place. This also included setup up .cfg files for the WDS to read and build off of.  Here are the refences I used: 

https://www.veeam.com/blog/windows-deployment-service-guide.html

https://tool.frogg.fr/Tutorial_Linux_PXE_on_WDS

https://www.howtogeek.com/162809/how-to-pxe-boot-an-ubuntu-image-from-windows-server-2008/

The furthest I got with this process was that I was able to boot into the PXE menu but then none of the options would work. My instructor David pointed out that the code I had copied over for the .cfg files were meant for the software VMWare, not VirtualBox, which is what I was using. After changing the configuration files I now was no longer reading the .cfg file. I decided to try a different process with another ISO file. After another two and a half hours of work with a different ISO and files copied over and reconfigured .cfg's I was still getting the message that it was unable to read the files necessary to boot the Linux ISO. Sadly I had to move on from this project as I had spent most of Tuesday evening and Wednesday morning trouble shooting and passed the task onto Tom.

   Another task we wanted to accomplish was automating the setup and login for Thunderbird on Linux. I started my googling up solutions but most of what I found was other people having the same problem. I decided to start digging through the actual files Thunderbird had on my system, looking for where it was housing the login and profile info. I manage to find the place where Thunderbird encrypts the login info and where it stores it. However all of this was written in JavaScript. While I'm sure there is a way to configure the code to accept a profile off of a users login I didn't have the knowledge or the time to figure it out. I decided instead to write a SOP for our client.

   The Other thing I tried to tackle was getting One Drive on Linux. This was total possible to do. The two solution I found though both had issues. The first one would download the drive but suffered from connection issues and needed a lot of extra steps from the client to get working. The other would get One Drive on the system but was only accessible through the command. Again not the most user friendly experience.    

   Okay, so those are the things that didn't work. What did work was the basic script I wrote for the Linux Automation. I wrote that up on Monday and the Cody made it look prettier along with adding feature and killing some bugs with it. What I pushed to git is what's below. I did steal a few line from the labsetup script that we got in 102. The main goals with that script was to update Linux, remove the snap store as well as other bloatware, install git, VS Code, slack, enable SSH and RDP. My other script contribution was adding Slack and Brave with PowerShell. I ended going with Chocolaty upon learning that you need to use packages to download software in PowerShell. Stupid. I think I got it to where it'll work.

   I also wrote two SOPS. The first one I mentioned above about how to configure and setup 365 on Thunderbird. This was a little tricky since I don't have a account so I had to look up what was the proper configuration for getting those two systems talking. I also wrote a quick SOP for connecting to a windows machine using RDP. Pretty straight forward but we figure that if this were a sales team that wasn't comfortable using a program like that that we should have a guide. My other big written contribution was a outline for our slide deck for our prestation. I wrote up a few bullet points to help give Tom something more to work off of. A jumping off point if you will.

   For the prestation I also did a short bit about what SSH and RDP were as well as ran the Linux side of things. My big role during the showcase was running technical. I spent a good portion of Thursday evening a Friday morning making sure that everything was up and running as well as doing the tasks we were talking about during the prestation itself.             


Theses are my two SOP's. One on RDP and the other on Thunderbird
https://docs.google.com/document/d/1dN3LIoNQBeIBr8bXWG0rECOUu-nlojav4EhdBF4VhqE/edit

https://docs.google.com/document/d/1hQUDEbkUwuEV_nASO3b4mGNKfW75jLc-vAkUtM4VuWc/edit

This is my prestation prep that I wrote and sent to Tom to help frame our slides. 
https://docs.google.com/document/d/1N9q8maWG3IJkKPdq6RxHMRIhxWAGS3M_mC_ZnpUDIGQ/edit

Here are my two main code contributions. One PS script for installing Slack and Brave, another for automating Linux setup.
https://github.com/cwishart1/QAEP-AutomatedDeployment/blob/main/Scripts/ChocoInstall.ps1

https://github.com/cwishart1/QAEP-AutomatedDeployment/blob/main/Scripts/ClientSetup.sh          