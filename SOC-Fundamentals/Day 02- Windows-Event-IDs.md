Event ID	Meaning	                       Why It Matters 
4624	    Successful Logon	             Shows who logged into a system, when they logged in, and where the login originated, helping establish normal user activity.
4625	    Failed Logon	                 Multiple failed logins can indicate password guessing, brute-force attempts, or the use of invalid credentials.
4634	    Logoff	                       Helps determine when a user session ended and is useful for tracking session duration and user activity.
4648	    Logon Using Explicit Credentials	Indicates that a user supplied credentials for another account, which may reveal lateral movement or misuse of                                                     administrative tools like runas.
4672	    Special Privileges             Assigned	Identifies logins by accounts with elevated privileges, making it important for monitoring administrative access.
4688	    Process Creation	             Records when a new process starts, making it essential for detecting malware execution, suspicious scripts, and attacker                                              activity.
4697	    Service Installed	             Indicates that a new service was installed, which could be a legitimate change or an attacker establishing persistence.
4720	    User Account Created           Shows that a new user account was created, which may indicate normal administration or unauthorized account creation by an                                            attacker.
4732	    Member Added to Security Group Reveals when a user is added to a security group, helping detect privilege escalation or unauthorized permission changes.
1102	    Audit Log Cleared	             Indicates that security logs were deleted, a common anti-forensics technique used to hide malicious activities.

Screenshots: Here are first three screenshots given from my experiment

1. 4624 - Successful logon - It shows hoe user trying to log in the system
   ![Successful logon](https://github.com/simanta2330/SOC-Portfolio/blob/main/SOC-Fundamentals/Screenshot%202026-06-20%20005518.png)
2. 4625 - Failed logon- It indicates failed login attempt to the system
   ![Failed Logon](https://github.com/simanta2330/SOC-Portfolio/blob/main/SOC-Fundamentals/Screenshot%202026-06-20%20011637.png)
3. 4624 - Logoff- It shows session duration tracking of the user
   ![Logoff](https://github.com/simanta2330/SOC-Portfolio/blob/main/SOC-Fundamentals/Screenshot%202026-06-20%20015754.png)

Observed- why does an attacker clear logs (1102) matters to a SOC analyst
Answer: 
Clearing logs always matters to a SOC analyst because these logs may indicate an attempt to remove evidence and hide malicious activitesd from the investigation report.
