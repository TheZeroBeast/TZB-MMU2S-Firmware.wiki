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

<img width="600" alt="MMU2S-Octoprint-Action-Command-Setup-3 0 0-RC2" src="https://user-images.githubusercontent.com/20939095/65760864-1c09ea80-e161-11e9-979f-a723e4bcd417.png">


**Note:** I have stumbled on a couple of **characters** that OctoPi/Octoprint doesn't like. Exclamation(!) marks & apostrophes (').  
There is most likely a way to escape these characters but I've just avoided them at this stage.