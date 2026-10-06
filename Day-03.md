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
