# **What is UAC?** 

UAC (User Account Control) is a windows security feature that forces any new process to run in non-elevated mode by default. Any process executed by any user including administrators themselves has to follow the rules of the UAC I.e., ‘Do not trust any user running the process’. If actions has to be performed, then it must be authorized.  

If a user wants to run the process in an elevated privilege mode (in other words with administrative level privileges), then the UAC will present itself with a dialogue box to confirm if the process is authorized to run. Most of you might have seen this dialogue box whenever executing any application with administrative level privileges.

![image](https://github.com/Redfox-Secuirty/Windows-UAC-Bypass/assets/173128884/f93ca7d3-a553-431a-99d8-e01e061f5b0f)

## **Why to Enable UAC?** 

Take a scenario where a user downloads a malicious application file and the user is within administrator group. If UAC is not enabled then the application can easily run with administrative privileges without authorization. 

## **What are Integrity Levels in UAC?**
 
UAC follows mechanism known as Mandatory Integrity Control (MIC) where every user, processes and resources is provided with Integrity Level (IL) more like an access card with different level of access. Here we call it as access token which ranges from low to high. Users having higher IL can access resources with same level of IL or lower. 

![image](https://github.com/Redfox-Secuirty/Windows-UAC-Bypass/assets/173128884/0f6458b9-a6d7-40ae-8578-155559329eec)

![image](https://github.com/Redfox-Secuirty/Windows-UAC-Bypass/assets/173128884/d515768e-0125-4308-b78b-c7825a5271bd)

![image](https://github.com/Redfox-Secuirty/Windows-UAC-Bypass/assets/173128884/1ed691c3-6969-42ca-bdb2-ca0e24aa456f)

### **Settings in UAC**
 
UAC provides different levels of notification type: 

> * **Always Notify:** User will get notified whenever elevated privileges is to be performed.  

> * **Notify me only when apps try to make changes to my computer:** The user will not be notified when a program that the user executes needs elevated privileges. 

> * **Notify me only when apps try to make changes to my computer (do not dim my desktop):** It’s similar to the above settings but doesn’t dim the desktop. 

> * **Never notify:** The user will not be prompted for any changes made to the computer. 

## **How to bypass UAC?** 

Well, there are many tricks to bypass UAC depending upon the scenarios.   

**Summary** 

> * GUI-based bypasses 

> * Bypass using Fodhelper
  
> * Bypassing Windows Defender 

**GUI based bypasses:** 

This is the basic and easy way of bypassing UAC without reflecting to real world scenario.  

**A tale of msconfig** 

Let’s take a scenario where the administrator has executed a process msconfig. No UAC prompt is provided for it due to auto elevation which allows certain binaries to run with elevated privileges without requiring user’s interaction.  

Start Run and type ‘msconfig’ to open the System Configuration. 

![image](https://github.com/Redfox-Secuirty/Windows-UAC-Bypass/assets/173128884/170003f9-4480-469e-a41f-cd3152376296)

![image](https://github.com/Redfox-Secuirty/Windows-UAC-Bypass/assets/173128884/980e0b5e-a96f-431b-add3-71b645adf792)

Let’s fire our [Process Hacker](https://processhacker.sourceforge.io/downloads.php) tool which can be helpful in monitoring and managing processes. We can see that in process hacker that the msconfig  runs with high IL process.

![image](https://github.com/Redfox-Secuirty/Windows-UAC-Bypass/assets/173128884/79e66740-a8da-4193-993c-fda805f381f2)

If we are able to spawn a shell from msconfig then we will able to inherit the same level token as msconfig I.e., high IL token. We go to Tools tab. Click on Command Prompt and Launch it. 

![image](https://github.com/Redfox-Secuirty/Windows-UAC-Bypass/assets/173128884/431ceda3-ebe7-419e-bb05-ea2b376242ca)
