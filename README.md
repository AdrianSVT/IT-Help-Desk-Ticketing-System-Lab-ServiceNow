# IT Help Desk Ticketing System Lab — ServiceNow

## Overview

In this home lab, I emulated a real-world IT help desk environment by working through common support tickets using the ServiceNow ticketing system. Each scenario walks through the full ticket lifecycle, from assignment and troubleshooting to documentation and resolution. The tickets covered in this lab include an account lockout, a password reset, and a internet connection issue.

---

## Ticket 1: Account Lockout

### Scenario
User "Abel Tutor" submitted a ticket stating that he was locked out of his account after multiple failed login attempts. I opened the ticket to review the information provided and assigned it to myself, as shown below.

<img width="1256" height="864" alt="abel tutor ticket open" src="https://github.com/user-attachments/assets/64307b20-b8d1-4fca-b6f9-a8c9f13afb57" />

### Troubleshooting

I navigated to **Active Directory Users and Computers**, expanded `mydomain.com`, then `_USERS`. I right-clicked the `_USERS` OU and selected **Find** from the dropdown menu, which allowed me to search for the user by name.

<img width="268" height="266" alt="Abel tutor search" src="https://github.com/user-attachments/assets/7d5c9ce6-ca8a-4ebf-bc5d-886e28459e91" />

Once I located "Abel Tutor", I right-clicked his name and selected **Properties** from the dropdown menu. I then navigated to the **Account** tab, where I could confirm that his account was locked. I checked the box labeled **Unlock Account** and clicked **Apply**.

<img width="212" height="158" alt="unlocking account" src="https://github.com/user-attachments/assets/fde90d38-eee9-4e97-ba28-f65fc1e48f25" />


### Resolution

I navigated back to ServiceNow and documented my process under the **Work Notes** section of the ticket. I then contacted the user and asked him to attempt logging in again. The login was successful and he was able to access his account.

To close out the ticket, I navigated to the **Resolution Information** tab, populated the required fields, and clicked **Resolve**. The ticket is now marked as resolved.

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
