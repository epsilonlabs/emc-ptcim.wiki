Welcome to the emc-ptcim wiki!

##How to install

###Install Eclipse with Modelling Tools
You need to install the Eclipse IDE containing the modelling tools. For this specific driver you need to download the **Windows 32-bit** installation. You can download the Eclipse MARS version containing the modelling framework from [here](http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/mars/2/eclipse-modeling-mars-2-win32.zip). 

Extract the contents of the zip archive to a place in your hard disk. File eclipse.exe used to run the Eclipse IDE. In the first screen you will be asked to select a workspace in your hard disk where your project will be (or are) stored.

###Install Epsilon
You need to install the Epsilon suite (**interim** version) in the Eclipse IDE you've downloaded. 

1. Run Eclipse by navigating to the folder where you had the zip file extracted and run the "eclipse.exe" file.

2. Select the workspace

3. Navigate to Help --> Install new software... from the top menu.

4. In the window that opens click the "Add..." button
    1. Insert a name for the Epsilon update site (e.g. Epsilon Interim)
    2. Copy and paste this URL in the Location field: http://download.eclipse.org/epsilon/interim/
    3. Click the OK button

5. From the next screen select to install the _Epsilon Core_ and _Epsilon Core Development Tools_ packages as shown in the screenshot below. Click Next. 
[[/images/installEpsilon1.png]]

6. Click next in the next screen.

7. Accept the license agreement and click finish.

8. Eclipse will install Epsilon and will ask you to accept installation from unsigned sources. Click OK and when prompted to restart click yes.

**NB:** Epsilon requires Java to be installed. You need to download and install a **_32-bit_** Java version (JRE or JDK) to work with PTC models. Download Java from [here](https://www.java.com/en/download/manual.jsp#win). Step by step instructions on how to install Java are available from Oracle's website [here](https://www.java.com/en/download/help/windows_offline_download.xml).

###Install the PTC Integrity Modeller (IM) driver
Before using Epsilon for accessing your PTC IM models you need to install the PTC IM driver for epsilon. You can do this by using the appropriate update site. Step by step instructions follow.

1. Run Eclipse by navigating to the folder where you had the zip file extracted and run the "eclipse.exe" file.

2. Select the workspace

3. Navigate to Help --> Install new software... from the top menu.

4. In the window that opens click the "Add..." button
    1. Insert a name for the PTC IM driver's update site (e.g. Epsilon PTC IM)
    2. Copy and paste this URL in the Location field: https://dl.bintray.com/zolotas4/EpsilonPTC
    3. Click the OK button
5. From the next screen select to install the _EMC PTC Integrity Modeller_ package as shown in the screenshot below. Click Next.
[[/images/PTCDriverInstall1.png]]

6. Click next in the next screen.

7. Accept the license agreement and click finish.

8. Eclipse will install Epsilon and will ask you to accept installation from unsigned sources. Click OK and when prompted to restart click yes.

##How to run
Double click the eclipse.exe file located in the folder you have extracted the Eclipse zip archive. Select your workspace. Assuming you have Eclipse, Epsilon and the PTC IM driver installed as described in the [previous steps](https://github.com/epsilonlabs/emc-ptcim/wiki#how-to-install)) you are ready to create new projects and Epsilon scripts to manage your models.

##How to create a new project

##How to create a new script

###General information

####Epsilon Object Language (EOL)

####Epsilon Validation Language (EVL)

####Epsilon Generation Language (EGL)

##How to run a script

###EOL

###EVL

###EGL