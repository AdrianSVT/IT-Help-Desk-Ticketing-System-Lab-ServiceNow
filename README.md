# IT Help Desk Ticketing System Lab — ServiceNow

## Overview

In this home lab, I will be emulating a ticketing system and troubleshooting some common IT tickets using the ServiceNow ticketing system. Each scenario walks through the full ticket lifecycle, from receiving and assigning the ticket, to troubleshooting the issue, documenting the process, and resolving the ticket.

---

## Ticket 1: Account Lockout

### Scenario
In this scenario, I received a ticket from user "Abel Tutor" stating that he was locked out of his account after multiple failed login attempts. The first thing I did was open the ticket to review the information provided and assign it to myself before beginning any troubleshooting.

<img width="1256" height="864" alt="abel tutor ticket open" src="https://github.com/user-attachments/assets/64307b20-b8d1-4fca-b6f9-a8c9f13afb57" />

### Troubleshooting

With the ticket assigned, I navigated to "Active Directory Users and Computers" to locate the user. I expanded `mydomain.com` and then `_USERS`, right-clicked the `_USERS` OU, and selected `Find`. This brought up a search window where I was able to search for the user by name.

<img width="268" height="266" alt="Abel tutor search" src="https://github.com/user-attachments/assets/7d5c9ce6-ca8a-4ebf-bc5d-886e28459e91" />

Once I found "Abel Tutor", I right-clicked his name and selected **Properties** from the dropdown menu. I then navigated to the **Account** tab. From here I could see that his account was indeed locked. To resolve this, I checked the box labeled **Unlock Account** and clicked **Apply** to confirm the change.

<img width="212" height="158" alt="unlocking account" src="https://github.com/user-attachments/assets/fde90d38-eee9-4e97-ba28-f65fc1e48f25" />

### Resolution

Before reaching out to the user, I navigated back to ServiceNow and documented the steps I took to unlock the account under the **Work Notes** section of the ticket. This is an important step as it keeps a clear record of what was done and when. I then contacted the user and asked him to attempt logging in again. The login was successful and he was able to access his account without any further issues.

<img width="852" height="74" alt="documenting work notes" src="https://github.com/user-attachments/assets/9fbc5a1a-601a-4130-a4db-74dc857b9785" />

With the issue confirmed as resolved, I navigated to the **Resolution Information** tab in the ticket, populated the required fields appropriately, and clicked **Resolve**.

<img width="1276" height="221" alt="resolution info" src="https://github.com/user-attachments/assets/b440fc60-1e0e-4842-9e4b-5c501384ec72" />

 The ticket is now marked as resolved.

<img width="1864" height="50" alt="after resolved ticket" src="https://github.com/user-attachments/assets/e0e56cb6-c272-4e06-ba99-6f46476ffc72" />

 

---

## Ticket 2: Password Reset

### Scenario
In this scenario, user "Abel Tutor" submitted a ticket requesting a password reset because he had forgotten his credentials. As with the previous ticket, I assigned it to myself and began troubleshooting right away.

<img width="1339" height="788" alt="sent in ticket " src="https://github.com/user-attachments/assets/3d22ef49-57c3-48da-bcfc-3b459b88d956" />


### Troubleshooting

I navigated to **Active Directory Users and Computers**, expanded `mydomain.com` then `_USERS`, right-clicked the `_USERS` OU, and selected **Find** to locate the user. Once I found **Abel Tutor**, I right-clicked his name and this time selected **Reset Password** from the dropdown menu rather than opening his properties.

<img width="267" height="266" alt="abel tutor search" src="https://github.com/user-attachments/assets/6e6716a7-df17-47cf-9da7-013c2828825d" />

Once I found "Abel Tutor", I right-clicked his name and this time selected **Reset Password** from the dropdown menu rather than opening his properties. In the password reset window, I entered a new temporary password for the user. I also made sure to enable the option that requires the user to change their password at next logon. This is important because it ensures the user sets a password that only they know while still complying with the current password policy. Once everything was set, I clicked **OK** to apply the change

<img width="273" height="305" alt="reset password drop down" src="https://github.com/user-attachments/assets/8b38a3da-e501-4e7e-8f41-4d478c788391" />

<img width="203" height="143" alt="password reset USE this ONE" src="https://github.com/user-attachments/assets/56c48de4-05c7-467b-9780-53f093c1ecc4" />

### Resolution

I then followed up with the user directly, providing them with the temporary credentials and advising them to create a new password that they can remember but that also meets the current password policy requirements. The user confirmed that they were able to log in successfully and change their password without any issues.

I documented the full process in the **Work Notes** section of the ticket and filled out the **Resolution Information** to close the ticket out properly.

<img width="968" height="131" alt="worknotes" src="https://github.com/user-attachments/assets/3c5e1641-1523-41a8-a51a-a3dafb07c5ec" />
<img width="1255" height="202" alt="resolutiion info" src="https://github.com/user-attachments/assets/073ce273-893f-46f9-8849-e9da062d606a" />

 The ticket is now marked as resolved.

<img width="1907" height="46" alt="closed ticket" src="https://github.com/user-attachments/assets/b99b4593-e86c-4a6f-b273-8742b0b940a0" />


---

## Ticket 3: No Internet Connection

### Scenario
In this scenario, I received a ticket reporting connection issues with a workstation. I assigned the ticket to myself and, given the nature of the issue, made the decision to travel to the workstation in person rather than attempting to troubleshoot remotely. Upon arrival, I was able to visually confirm that the workstation had no connection to the network.

<img width="90" height="29" alt="no internet connection Icon" src="https://github.com/user-attachments/assets/37936a6b-6370-44fd-bf73-175216c5c885" />

### Troubleshooting

To begin diagnosing the issue, I opened the command prompt and ran the following command to check the current IP configuration:

```cmd
ipconfig
```
<img width="292" height="158" alt="ipconfig no gateway" src="https://github.com/user-attachments/assets/e9ee1cd6-f1db-4369-9be4-262796668673" />


The output immediately revealed that no default gateway had been set on the machine, which would explain the lack of connectivity. To investigate further and get a clearer picture of the routing configuration, I ran a second command:

```cmd
route print
```
<img width="334" height="186" alt="Route print " src="https://github.com/user-attachments/assets/c48ca07b-7f5b-41df-bb44-59fb4eae9531" />


This confirmed that there was no gateway configured in the routing table. With the root cause identified, I manually added the missing gateway route by running the following command:

```cmd
route add 0.0.0.0 mask 0.0.0.0 172.16.0.1
```
To verify that the route was successfully added, I ran `route print` once more and confirmed that the gateway was now present in the routing table. 

<img width="328" height="212" alt="added default route mananually route priint" src="https://github.com/user-attachments/assets/7934b675-3b9e-4cd8-9c98-2dbef67ced53" />

I also verified the change visually through the network settings. 

<img width="178" height="129" alt="network established" src="https://github.com/user-attachments/assets/d7d7fbf1-3f60-425f-8e07-6172d6a89b4e" />

To fully confirm that internet connectivity had been restored, I tested the connection by pinging www.google.com:

```cmd
ping www.google.com
```
<img width="254" height="125" alt="able to access the internet" src="https://github.com/user-attachments/assets/db5f837a-ac75-4c36-b3c6-36ff5a3e4cd9" />

The ping returned successful replies, confirming that the issue had been fully resolved. The user confirmed that they were satisfied with the solution and were able to access the network again without any issues.

### Resolution

I navigated back to the open ticket, documented my troubleshooting process step by step in the "Work Notes" section, filled out the resolution information, and closed the ticket.

<img width="1212" height="176" alt="work notes" src="https://github.com/user-attachments/assets/4f9424e6-2510-4a0d-92f6-a7adc167f459" />

<img width="1250" height="209" alt="resolution information" src="https://github.com/user-attachments/assets/fa1a9f8c-f882-4154-be12-b70726be2504" />

The ticket is now marked as resolved.

<img width="1870" height="47" alt="resolved ticket" src="https://github.com/user-attachments/assets/e9116f14-b9af-4173-8dfc-7b14d60d5c58" />



