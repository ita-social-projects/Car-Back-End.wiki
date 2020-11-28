When you upload Car-Front-End, you need to run. At the first, we will try to do this on AVD.

Firstly, you need to download Android Studio and open it. Then, you need to open SDK Manager. You can do this from starting window (Configure > SDK Manager) or go to Tools > SDK Manager inside Android Studio. 

![](https://miro.medium.com/max/875/1*Ir97Hdkj_4irGmwSjj7dUw.png) ![](https://i.ibb.co/RjTvbS3/2020-11-28-091600.png)

In SDK Manager choose SDK Platforms (Android version), SDK Tools, SDK Update Sites and memorize Android SDK Location. 

![](https://miro.medium.com/max/875/1*WQVNbeDyLWEoEEaP-wYYBA.png) ![](https://miro.medium.com/max/875/1*OCt0Kb0MA7fzUDQkP_mmgA.png) ![](https://miro.medium.com/max/875/1*wiGrT01Q1VdsIEFwrDheHQ.png)

After that you need to configure environment variables. Search and select System (Control Panel), then click on the Advanced system settings link and then click Environment Variables. 

![](https://i.ytimg.com/vi/83SccoBYSfA/maxresdefault.jpg)

Under the section System Variables, select ANDROID_HOME and JAVA_HOME or create them. Inside first write Android SDK Location and in second one - location of your Java JDK. 

![](https://miro.medium.com/max/525/1*C1la-xvKP6HvyX827PYenw.png) ![](https://miro.medium.com/max/520/1*C1a3lNIeLlVlbnN8u5Tt4A.png)

Also, in User variables > PATH you need to add paths to our SDK and JDK. For these examples, they will be:

_C:\Users\{user_name}\AppData\Local\Android\Sdk\platform-tools_
_C:\Program Files\Java\jdk-14.0.1\bin_

After that all, you can go to Tools > AVD Manager. In opened window choose Create Virtual Device, customize settings and run virtual device. 

![](https://miro.medium.com/max/875/1*5rtI6C-OFKuEmDpx4Y9ZyQ.png)
![](https://miro.medium.com/max/381/1*ZH0QHnjoAG9ra_fVCjhWGQ.png)

At last, you can go to our Car-Front-End project. Open first terminal in Car-Front-End\SoftServeCarMobile folder and write command 'npm start'. After that open new terminal in the same folder and write command 'npm run android'. All in all, our application may run in your AVD. 

Good lack! 