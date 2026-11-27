# Basic Firewall Configuration

## Task 1 --- Install the Firewall

Run:

    sudo apt install ufw

### Screenshot

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/e8cf4224-9a2b-4ddb-b4ad-efd74601dfb0" />


------------------------------------------------------------------------

## Task 2 --- Enable the Firewall

Run:

    sudo ufw enable

### Screenshot

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/3e8f9396-fe5b-42c2-880b-5f0cc703fd0c" />


### Questions

1.  What message appears after enabling the firewall?
Firewall is active and enabled on system startup
2.  Why are firewalls important?
Stops other users from gaining access through your system using the network by filtering them.
------------------------------------------------------------------------

## Task 3 --- Allow SSH Access

Run:

    sudo ufw allow ssh
    sudo ufw status

### Screenshot

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/67231566-f9c8-4859-be65-82217a0e8b58" />


### Questions

1.  What rule was added?
Allow SSH for firewall
2.  Why must SSH be allowed?
Allowing devices through by permitting Secure Shell connections to securely access the computer remotely.
### Reflection

Explain how firewalls help protect systems from unauthorised access.
Monitoring incoming and outgoing network traffic, or allowing or blocking connections according to rules for app identity, IP address, or network port to prevent unwanted connections.
