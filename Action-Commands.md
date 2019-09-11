# Action Commands

1. Create/Find your **Bot TOKEN** and **Chat ID**, [this](https://www.shellhacks.com/telegram-api-send-message-personal-notification-bot/) is a good guide that covers how to make your system **linux** commands

2. Setup Octoprint/Octopi if you haven't....

3. Install **Action Commands** plugin

4. Add the following commands as per the screenshot bellow in combination with your **System Command** from step **1**
  // action:**m600**  
  // action:**mmuAttention**  
  // action:**mmuFailedLoadFINDA**  
  // action:**mmuFailedLoadIR_SENSOR**  
  // action:**mmuFailedUnload**  
  // action:**jamDetected**  

![MMU2S-Octoprint-Action-Command-Setup](https://github.com/TheZeroBeast/TZB-MMU2S-Firmware/blob/MMU2S-TZB/MMU2S-Octoprint-Action-Command-Setup-3.0.0-RC2.png)


**Note:** I have stumbled on a couple of **characters** that OctoPi/Octoprint doesn't like. Exclamation(!) marks & apostrophes (').  
There is most likely a way to escape these characters but I've just avoided them at this stage.