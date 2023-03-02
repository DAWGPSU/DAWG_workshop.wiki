The Roar supercomputer is Penn State's high-performance research cloud. Anyone who has a Penn State account can access Roar upon request. Here, we will cover a basic configuration of Roar for further data processing and analysis. 

For more information, please visit [the Roar website](https://www.icds.psu.edu/computing-services/).

# Request Roar account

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

# Access to Roar (Unix command line)

There are a few different ways to access Roar. You can connect via i) ssh, ii) interactive desktop, iii) ACI Shell Access.

## Set up ssh connection

**For Mac**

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
