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
User "Abel Tutor" submitted a ticket requesting a password reset because he forgot his credentials. I assigned the ticket to myself and began troubleshooting.

### Troubleshooting

I navigated to **Active Directory Users and Computers**, expanded `mydomain.com`, then `_USERS`. I right-clicked the `_USERS` OU and selected **Find** to search for the user.

Once I located "Abel Tutor", I right-clicked his name and selected **Reset Password** from the dropdown menu. I entered a new temporary password and enabled the option requiring the user to change their password at next logon. I then clicked **OK**.

### Resolution

I followed up with the user, providing them with the temporary credentials and advising them to create a new password that complies with the current password policy. The user confirmed that they were able to log in and change their password successfully.

I documented my process in the **Work Notes** section of the ticket, filled out the resolution information, and closed the ticket.

---

## Ticket 3: No Internet Connection

### Scenario
I received a ticket reporting connection issues with a workstation. I assigned the ticket to myself and, given the nature of the issue, traveled to the workstation in person. Upon arrival, I was able to confirm that the workstation had no connection to the network.

### Troubleshooting

I opened the command prompt and ran the following command to check the IP configuration:

```cmd
ipconfig
```

The output confirmed that no default gateway had been set. I then ran a second command to investigate further:

```cmd
route print
```

The output confirmed that no gateway was configured in the routing table. I manually added the gateway route by running the following command:

```cmd
route add 0.0.0.0 mask 0.0.0.0 172.16.0.1
```

To verify that the route was successfully added, I ran `route print` again. The route was now present in the routing table. I also verified the change visually in the network settings and tested internet connectivity by pinging `www.google.com`:

```cmd
ping www.google.com
```

The ping was successful, confirming that internet connectivity had been restored.

### Resolution

The user confirmed that they were satisfied with the resolution and were able to access the network again. I navigated back to the open ticket, documented my process in the **Work Notes** section, filled out the resolution information, and closed the ticket.
