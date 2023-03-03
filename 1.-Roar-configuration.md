The Roar supercomputer is Penn State's high-performance research cloud. Anyone who has a Penn State account can access Roar upon request. Here, we will cover a basic configuration of Roar for further data processing and analysis. 

For more information, please visit [the Roar website](https://www.icds.psu.edu/computing-services/).

# 1. Request Roar account

1. Go to https://www.icds.psu.edu/computing-services/roar-user-guide/
2. Click the "Account Request" box at the Top-right side of the page
3. If you have not activated Two-Factor authentication, you need to set up with Duo (https://accounts.psu.edu/2fa)
4. Click "Sign up for your account" 
5. Sign in with your PSU account
6. Fill out the form
    1) Affiliation
    2) University Role
    3) Sponsor Account (Please put your PI's information)
    4) ICDS Linux Clusters (Roar Collab is a new platform that eventually transfers Roar resources in the future; you can mark both
of them, but we will use "Roar" still)
  
7. Click "Submit"
8. Wait 1-2 business days and you will get an email to be approved

# 2. Access to Roar 

There are a few different ways to access Roar. You can connect via i) ssh, ii) interactive desktop, iii) ACI Shell Access.

## 2-1. Set up ssh connection

Please note that we are connecting the "**submission portal**," the batch portion of Roar. You CANNOT use the full resources of computation power if you run your job from the submission portal, and it is highly not recommended. In the later part of the instruction, we will also cover how to submit your job using the "qsub" command. You can still navigate your files, and delete and organize files. 

**For Mac and Linux**

1. Open 'terminal'
2. Type the following command
```
ssh <your penn state account(i.e., abc1234)>@submit.aci.ics.psu.edu
```
![image](https://user-images.githubusercontent.com/126822453/222590280-34faa380-9185-4e05-8a57-1f39b9d8d66a.png)

3. Once you run this command, the system will ask you for your Penn State account password 2-factor authentication via Duo app. Once authentication is completed, you should be connected to Roar. 

**NOTE: You WILL NOT see anything typed even if you are typing your password, don't worry and keep going and press "enter"**

![image](https://user-images.githubusercontent.com/126822453/222590312-9a23f528-a838-4370-a8ed-6d6678e7f0dd.png)

4. You are good to go!

![image](https://user-images.githubusercontent.com/126822453/222590400-5b27b8db-41f1-40bc-90a5-a581f0ef7d37.png)

**For Windows**

For Windows users, you need external programs to connect SSH ([Putty](https://www.putty.org)). Alternatively, you can install and use Ubuntu on your machine. If you have ubuntu installed from the app store, you can follow the instruction above as Linux OS.

1. Install and open the Putty

![image](https://user-images.githubusercontent.com/126822453/222592163-9d18ac84-518b-43f2-bb40-84b273ecc0ba.png)

2. You can log in to the Roar by using the below - 
  * Host Name - submit.aci.ics.psu.edu
  * Connection type - SSH 
  * Username (login as) - your PSU username (i.e., abc1234)
  * Password - your PSU password

3. The system will ask you for 2-factor authentication via the Duo app once you open the windows. Once authentication is completed, you should be connected to Roar. 

## 2-2. ACI shell access

You can connect to the submission portal via web-based shell access. It is very similar to SSH, so consider using this approach if you have a problem connecting via SSH. 

1. Go to https://portal2.aci.ics.psu.edu
2. Click "Clusters" from the top menu, then click ">_ACI Shell Access"

<img width="550" alt="image" src="https://user-images.githubusercontent.com/126822453/222604044-7523c9d2-d829-4395-8b58-acfa3ae7419b.png">

3. You will see a very similar screen than you connect via SSH. Once you open the windows, the system will ask you for 2-factor authentication via the Duo app. Once authentication is completed, you should be connected to Roar.

<img width="550" alt="image" src="https://user-images.githubusercontent.com/126822453/222604111-261c0df2-6635-4d96-b38a-40e281b3246f.png">


## 2-3. Interactive Desktop

Unlike SSH or shell access to submit.aci.ics.psu.edu, Opening an interactive desktop means you are **[requesting resources](https://www.icds.psu.edu/computing-services/roar-user-guide/roar-system-layout/)** from the Roar. You can run your code, get the results, and monitor your job. It is a "virtual" computer you are borrowing from the university. 

1. Go to https://portal2.aci.ics.psu.edu
2. Click "Interactive Apps" from the top menu, then click "ACI RHEL7 Interactive Desktop."

<img width="550" alt="image" src="https://user-images.githubusercontent.com/126822453/222604839-f6b32b04-d8f6-48c3-b1e1-e8264f00a584.png">

3. You can launch an interactive desktop using the below configurations - 
  * Desktop Environment - MATE Gnome2
  * Allocation - Open (OR choose paid allocation if you have any)
  * Number of hours - You can use up to 48 hours if using Open allocation, and more time can be used if you use paid allocation.
  * Node type - ACI-i is only available for open account submissions. Other node types can be used too.

<img width="550" alt="image" src="https://user-images.githubusercontent.com/126822453/222604853-61c03a37-1ed0-4fd5-8eb0-99e0e9469ac1.png">

### Launch RStudio Server

You can also launch Rstudio Server from the interactive apps menu. 

1. Go to https://portal2.aci.ics.psu.edu
2. Click "Interactive Apps" on the top menu bar

<img width="550" alt="Screen Shot 2022-09-16 at 1 01 09 PM" src="https://user-images.githubusercontent.com/77017866/192337338-fce9edfe-57ee-4d1e-acf0-12c1457bb90c.png">

3. Click "Rstudio Server" on the left menu bar

<img width="550" alt="Screen Shot 2022-09-16 at 1 01 23 PM" src="https://user-images.githubusercontent.com/77017866/192337492-d0a7b951-8e31-4242-ae9a-ad6e832c1d2f.png">

4. Requesting Rstudio server
 * Allocation - open (unless you already have your own paid allocation from your lab)
 * Environment type - Use predefined environments from the dropdown (unless you want to use R installed in your environment)
 * Select an R version from the RISE Software Stack - You can select from v3.5.2. to v4.2.2.
 * Number of hours (up to 48 hours - if you request more times, it will take more time to open the session, so do not request more than what you need)
 * Select Number of Cores (up to 20 - same has a number of hours, amount of requested resources will affect the time to start the session)
 * Select Memory per core (in GB) (TOTAL memory you can request in 128 GB ( Number of cores * memory per core = total memory)
 * Select Note type (If you are using "Open" allocation, leave this as ACI-b Standard or Basic Core)

5. Click "Launch" at the bottom
    
6. Wait until the session is open - it would take several minutes; if it does not open later than 30 minutes, there might be something wrong with your setting. 

<When you launch your session and are still "Queued">
<img width="550" alt="Screen Shot 2022-09-16 at 1 01 58 PM" src="https://user-images.githubusercontent.com/77017866/192339620-4d97f394-aab4-430d-9254-92dd312bb821.png">

<After several minutes, your session is ready to run ("Running")>
<img width="550" alt="Screen Shot 2022-09-16 at 1 12 49 PM" src="https://user-images.githubusercontent.com/77017866/192339650-ad06199e-3257-4965-951b-52375014be1a.png">

7. Click "Connect to Rstudio Server