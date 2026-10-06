Three events:
Event 1: (Failed logon)
Event ID: 4625
4625- An account failed to log on
As a SOC analyst we can not say this is an attack only seeing the event log. To clarify this we have to analyze the log in detail.

Powershell CMD:
--> auditpol /get /subcategory:"Other Object Access Events"
Output: 
System audit policy
Category/Subcategory                      Setting
Object Access
  Other Object Access Events              Success and Failure
CMD: auditpol /get /subcategory:"User Account Management"
output:
System audit policy
Category/Subcategory                      Setting
Account Management
  User Account Management                 Success

CMD: C:\Windows\System32>auditpol /get /category:*
Ouptut:
Ouptut:
Ouptut:
![Audit Policy Output](./Auditpol-output.png)
Creating Task Audit Test Successfully
CMD: schtasks /create /tn "AuditTest" /tr "cmd.exe /c echo hi" /sc onlogon /f
output:
![Audit Policy Output](./Audit-test.png)

Testing User Account Management Log (Event ID: 4798)
CMD: schtasks /create /tn "LabtestTask" /tr "cmd.exe /c echo test" /sc onlogon /f
output:
![Screenshot](./Test1.png)

We explore system log named service control management
CMD: sc create LabTestSvc binPath= "cmd.exe /c echo test" start= demand
output:
![Screenshot](./Service-log.png)
Creating new users and checks if the log is created or not
CMD: net user labuser123 "Lab@Pass12345" /add
output:
![Screenshot](./user-log.png)

i check wheather an attacker can be a part of the local administrator group. when it will be happened, the expected log is created or not. Moreover, A member was added to a security enable local group.
output:
![Screenshot](./administrator-log.png)

System Architecture

                Persistence Lab
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
 Scheduled Task     Service        New User
        │              │              │
       4698           7045           4720
                                       │
                                       ↓
                              Administrators Group
                                       │
                                      4732
After performing the testing and analysis i terminate all the process
output:
![Screenshot](./termination.png)

Analysis:
I simulate three common windows persistence mechanism. Creating a new user account, installing Windows Services, and creating scheduled tasks. To determine how a SOC analyst may detect persistence-related activities, the associated Windows Event IDs were examined. 

A scheduled task was generated, according to the Security log's 4698 event. Important elements like TaskName, TaskContent, and SubjectUserName can be used to identify which account created the task, what command it will run, and which task was generated. It can be necessary to look into suspicious commands like encoded PowerShell, scripts, or executables operating from places like AppData or Temp.

The System log, not the Security log, contains the 7045 event. It shows that a fresh Windows service has been set up. Suspicious services can be found using fields like ServiceName, ImagePath, StartType, and AccountName. Persistence may be indicated by a strange executable path or command along with an unknown service name.

The creation of a new user account is indicated by the 4720 event. The 4732 event offers a crucial related indicator if the newly formed account is later added to the Administrators group. Therefore, an attempt to create a new privileged account for persistence or ongoing access may be indicated by seeing 4720 followed by 4732 for the same account.

A 4726 event, which denotes the deletion of a user account, was produced during the cleanup phase. This shows that even after the associated account or persistence artifact has been deleted, Windows event logs can retain proof of actions.

Overall, this lab showed that a single event shouldn't be the basis for persistence detection. In order to ascertain whether an action is anticipated or suspicious, a SOC analyst should correlate several events, look at usernames, instructions, file paths, service names, and timestamps.
