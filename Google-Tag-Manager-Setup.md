Google Tag Manager is a system where you can attach "tags" to a website which capture analytics for specific events (clicks, AJAX, etc...). It's predominantly a client side solution that is configurable through a web interface outside of the application that you are collecting analytics from. This architecture supports maximum flexibility to manage analytics tracking outside of the application code base therefore minimizing the need to re-deploy software for a change to the analytics. 

##   
_**<span style="color:#808080">Google Docs Reference: [https://support.google.com/tagmanager#topic=3441530](https://support.google.com/tagmanager#topic=3441530)</span>**_

## Tag Manager Implementation in DDMS

While Tag Manager is predominantly managed throught the Tag Manager interface there is some configuration that must happen in the DDMS code base.  Primarily there is a need to capture events (AJAX) and send useful information to Tag Manager in a flexible way. [TerraFrame](/wiki/show/MDSS/TerraFrame) has implemented these hooks in a way where AJAX requests are captured to provide enough information to support the current need for Tag Manager configuration as well as future modifcation.  

## Basic Setup Overview

1.  If you're organization doesn't have one allready, setup a Google account that will be used to manage and store analytics data.
2.  Create a new Tag Manager account. You can have multiple Tag Manager accounts under one Google account. This is how you can manage analytics for multiple deployments through one administrative account.
3.  Prepare the default Tag Manger configuration container by replacing all the Tag Manager and Google Analytics account ID's using find and replace. 
4.  Import the modified default Tag Manager configuration container to the new account.
5.  Register the Tag Manager accont ID code with the deployed system using the DDMS manager.
6.  Validate the Analytics instalation. 

### 1\. Setup A Google Account 

Your organization will need an account where the analytics data can be stored and manged long-term. Either a standard or business account will work for these purposes.

*   https://accounts.google.com/signup/v2/webcreateaccount?hl=en&flowName=[GlifWebSignIn](/wiki/show/MDSS/GlifWebSignIn)&flowEntry=[SignUp](/wiki/show/MDSS/SignUp)

### 2\. Create A New Tag Manager Account

A Tag Manager `account is a sub-account under your general Google account. You can have multiple Tag Manager accounts. Each Tag Manager account maps to a website where you're capturing analytics from.

1.  From Tag Manager home click on 'CREATE ACCOUNT'.
    1.  https://tagmanager.google.com/#/home
2.  Give this new account a unique name that will help you identify it. This account will be used for a single deployment so make it identifiable to that deployment (ex: DDMS - India).  Select the country the instance will be deployed to and click 'continue'.
3.  Enter a container name for the account. This is often a URL for the website but does NOT have to be a real accessible and live URL. For example, if the app will run on localhost you could enter 'http://localhost/Indiaddms'.
4.  Select the 'web' obtion at the bottom and click 'create'.

**NOTE:** After hitting 'create' and accepting the terms of service a modal will appear with the title "Install Google Tag Manager". You can access this information later from the administration section of the new account so you can safely close this modal to keep going or copy the Tag Manger ID now because you'll need it later.  The ID is in the format GTM-xxxxxxx.  
![](https://www.assembla.com/spaces/MDSS/documents/d7oFbiuFSr6iPhdmr6CpXy/download/d7oFbiuFSr6iPhdmr6CpXy)  

_**<span style="color:#808080">Google Docs Reference: [https://support.google.com/tagmanager/answer/6103696](https://support.google.com/tagmanager/answer/6103696)</span>**_  

### 3\. Prepare A Tag Manager Configuration Container

A configuration container is a configuration in JSON format that defines the Tag Manager configuration. This simple text based format enables the ability to easily share and duplicate Tag Manager configurations. 

1.  Locate the default container configuration at <span style="color:#ff0000">..future releases will include a reference to a configuration file..</span>
2.  Open the container configuration file with a text editor (EX: Notepad).
3.  Search for and replace all existing Tag Manager IDs with your Tag Manager id. Tag Manager IDs start with "GTM-" followed by 6 to 7 characters. 
    *   You can find your Tag Manager ID by navigating to 'Admin/Install Google Tag Manager' from your newly created Tag Manager Account. The ID is embeded in the tracking snippet. See the image in the last section (above) for an example.
4.  Search for and replace all existing Google Analytics IDs with your Google Analytics ID. Google Analytics IDs start with "UA-" followed by 6 to 8 numbers and a trailing "-1" (ex: UA-xxxxxxx-x).
    *   You can find your Google Analytics ID by navigating to 'Admin/Property Settings' from you Google Analytics account. The tracking ID should be at the top.
5.  Save the modified container configuration file.

### 4\. Import The Modified Configuration Container

Configuration containers can be imported to an account to ease replication of configurations accross accounts. 

1.  In Tag Manager navigate to 'Admin/Import Container'.
2.  Click the "choose container file" button and navigate to the file you just modified in the last step.
3.  At this point you haven't created a workspace yet so click "New" under the "Choose workspace" section. This will open a modal where you will need to give the workspace a name. 
4.  Select the "Overwright" option in the last section. 
5.  Click "Confirm"

_**<span style="color:#808080">Google Docs Reference:  [https://support.google.com/tagmanager/answer/6106997?hl=en](https://support.google.com/tagmanager/answer/6106997?hl=en)</span>**_

###   
6\. Register Your Tag Manager Account With DDMS

Your Google Tag Manager account must be registered with DDMS to configure the backend code that sends tracking data to the Tag Manager cloud. 

1.  Open the DDMS Manager and stop DDMS if it is running. The DDMS Manager must be stopped when modifying system configuration settings.
2.  Click on the settings button.
3.  Enter your Tag Manager and Google Analytics codes into relevant fields.
    *   You can find your Tag Manager ID by navigating to 'Admin/Install Google Tag Manager' from your newly created Tag Manager Account. The ID is embeded in the tracking snippet. See the image in the last section (above) for an example.
    *   You can find your Google Analytics ID by navigating to 'Admin/Property Settings' from you Google Analytics account. The tracking ID should be at the top.
4.  Save and start DDMS.

![](https://www.assembla.com/spaces/MDSS/documents/cbvikeuGur6inSdmr6bg7m/download/cbvikeuGur6inSdmr6bg7m)

### 7\. Validate The Tag Manager Setup

When setup correctly events configured in the container configuration will be tracked and sent to your Google Analytics account. We can validate the setup by performing an action in the DDMS deploy that fires an event and validating that it is registered in the Google Analytics web interface.

1.  Log in to Google Analytics.
2.  Navigate to 'REAL-TIME/events' in Google Analytics.
3.  In another tab, log in to DDMS and create a new Kaleidoscope. 
4.  Go back to the Google Analytics tab and verify that an event was registered with Event Category equal to 'Kaleidoscopes' and Event Action equal to 'Create New'.

![](https://www.assembla.com/spaces/MDSS/documents/blQsx0uG8r6jBddmr6bg7m/download/blQsx0uG8r6jBddmr6bg7m)