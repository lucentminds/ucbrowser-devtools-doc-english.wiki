## 2 - Preperations

### 2.1 - Mobile terminal 

Enter the official website of UC Developer Center (website address), download UC browser development platform for Android Person version (UCBrowser_DevTools.apk, Download) mounted to the phone. Before commissioning, open USB debugging (Settings - Developer Options - USB Debug) on ??the phone side.

![image-2.1](image/image-2.1.png)



### 2.2 - PC side 
PC machine, and install Chrome on a PC, supports Chrome 40 version (__does not support FireFox Safari and other browsers__).

Download adb tool (adb_tool.zip, Download) to your PC. 

### 2.3 Connect your phone to PC

Android platform UC browser developer version, remote debugging currently only supports USB connection. USB connection mode Need to build Android SDK development environment on the PC or install adb tools.


### 2.3.1 - ADB environment settings on Windows
To ensure that Windows computers have Android SDK development environment or installed adb tools, if no, can participate Check the following adb tools.

With the Windows operating system adb installation reference 

 1. on the PC, through the network to download and install ~~pea pod~~ [wandoujia](Notes#wandoujia) (or other Android phone assistant);

 0. Open the USB debug mode on the phone: Settings > Developer Options> USB Debugging
 
 0. connected to the phone and PC, if the PC without mobile phone, ~~pea pod~~ [wandoujia](Notes#wandoujia) will automatically download and install; 
 
 0. the phone and PC connected to the ~~pea pod~~ [wandoujia](Notes#wandoujia) can be identified as a normal connection 
 
 0. extract the adb_tool.zip to the `C:\WINDOWS\system32` directory 

 0. Start > Run > enter cmd.exe into the Windows command prompt window, enter adb, if no error And can see the `Android Debug Bridge version 1.0.31` prompt, it means adb Successful installation 

### 2.3.2 - MAC ADB environment settings on MAC
UC browser developer version is suitable for the development environment is the MAC machine, the same, also need to have MAC machine Android SDK development environment or the installation of adb tools, if not, you can refer to the following installation adb tools. 

adb installation reference on MAC machine operating system (Mac OS X 10.7.4 and above). 

1. Download Android sdk for mac
    
    Open the safari browser, enter the URL: Http://developer.android.com/sdk/index.html The displayed page is probably as follows:  
    ![image007](image/image007.jpg)

0. Click the "Download the SDK" link to start and download the android-adk development package. 

    In this example, I downloaded the installation package is: `adt-bundle-mac-x86_64.zip`. Safari automatically decompression after the directory is `adt-bundle-mac-x86_64-20130522/` The full catalog on mac is: `/Users/huangmy/Downloads/dt-bundle-mac-x86_64-20130522/`  
    
    _Note: This is the author of the mac machine directory structure, the reader should pay attention to replace their own mac machine directory the following If the description of the directory, no special instructions, are the author of the mac machine directory structure, the reader should pay attention to Replace it with your own mac machine directory._
    
    For easy management, move the android-adk directory from the download directory to the android work directory. First created Android work directory, then move the directory. The specific operation is as follows: 
    
    Open a command line window (terminal) and enter the following command:  

    ```shell
    mkdir /Users/huangmy/android
    cd /Users/huangmy/Downloads/
    mv adt-bundle-mac-x86_64-20130522/ ../android/
    ```

0. Configure environment variables
    
    Open a command line window (terminal), edit the current user's configuration file (.bash_profile), enter the following command:
    
    ```shell
    vim ~ / .bash_profile
    ```
    (Note: I use the VIM text tool, the reader also use this tool (need to install the tool VIM), you can also use the other Text editing tools)
    
    At the end of the file, enter the following line: 
    
    ```shell
    ANDROID_SDK_PATH=/Users/huangmy/android/adt-bundle-mac-x86_64-20130522/sdk
    export ANDROID_SDK_PATH
    export PATH=$PATH:$ANDROID_SDK_PATH/platform-tools:$ ANDROID_SDK_PATH/tools
    ```
    Screenshots are as follows: Enter the end, save and exit VIM.
    
    ![image009](image/image009.png)

    Make the configuration file take effect immediately, enter the command: 

    ```shell
    source ~/.bash_profile
    ```
    Check android adb tool is valid, you can enter the command: Adb version After the carriage return, if you see the adb version of the information, then adb tool is now available. As shown below: Note: different adb version, adb version may not be the same example, the author is installed on the ad machine adb version number.
    
    ![image011](image/image011.png)