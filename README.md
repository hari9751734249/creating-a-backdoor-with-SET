# creating-a-backdoor-with-SET
creating a backdoor with SET - Ethical Hacking Techniques course

# AIM:
To Create a backdoor with Social Engineering Toolkit (SET)

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode


### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:
Social Engineering attacks are the various cons used by the hackers to trick people into providing sensitive data to the attackers. 
The command sudo setoolkit in the prompt gives menu with set prompt:
## OUTPUT
<img width="683" height="491" alt="Screenshot 2026-11-26 102352" src="https://github.com/user-attachments/assets/e6c8f728-3a61-4113-8aca-e66426573383" />



The command sudo setoolkit in the prompt gives menu with set prompt. Select menu1 for Social Engineering Attacks:
## OUTPUT
<img width="959" height="539" alt="Screenshot 2026-11-26 102443" src="https://github.com/user-attachments/assets/a0e1d86e-a4a5-44c2-858e-9a4e1484e9a0" />



It displays the following menu and select 2 for Website Attack Vectors:
## OUTPUT
<img width="959" height="530" alt="Screenshot 2026-11-26 102515" src="https://github.com/user-attachments/assets/1e873395-e345-4a05-89f2-7cf52dba214c" />



The Credential Harvester Attack Method displays the following menu. In this menu1 for Web Templates is selected:
## OUTPUT
<img width="959" height="536" alt="Screenshot 2026-11-26 102552" src="https://github.com/user-attachments/assets/4feab8d2-3506-4873-9618-9e8747509b74" />


It shows the following screen in which the ip address of the attacker need to be given which is the default value:
## OUTPUT
<img width="959" height="378" alt="image" src="https://github.com/user-attachments/assets/7db26c3a-d1fb-47b9-8300-54e1a339e40f" />




It shows the following screen in which the option Google can be selected:
## OUTPUT
<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/a6224818-3764-4efe-9ef5-a4158e41c976" />





SET starts my Kali Linux Webserver on port 80, with the fake Google account login page. The setup is done:
## OUTPUT
<img width="627" height="497" alt="image" src="https://github.com/user-attachments/assets/405efd9c-ce4a-4c5c-af13-e8227b663a4e" />



In windows IE, on giving the url http://192.168.1.2 (use appropriate IP address), the fake Google page is displayed. The victim can enter the username and password
## OUTPUT
<img width="522" height="364" alt="Screenshot 2026-11-26 104109" src="https://github.com/user-attachments/assets/8d72c07f-bbc4-4a23-b68d-4a02f1279b4e" />



SET logs the information regarding the Google credentials:
## OUTPUT
<img width="959" height="538" alt="image" src="https://github.com/user-attachments/assets/cacb49b8-2bc1-4519-a6a1-90e6ae0f29bd" />




SET logs the information in the xml file under /root/.set directory:
## OUTPUT
<img width="959" height="525" alt="Screenshot 2026-11-26 105354" src="https://github.com/user-attachments/assets/1a1c6a85-e861-4672-a335-34497d15b9b5" />











## RESULT:
The Social Engineering Toolkit (SET) is used to create backdoor is  examined successfully
