# Observing Network Traffic on Rapsberry Pi

## Task 1 --- Install tcpdump

Run:

    sudo apt install tcpdump

### Screenshot

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/aa3ab586-8b77-4e49-9594-6981d7d9a213" />


------------------------------------------------------------------------

## Task 2 --- Capture Network Traffic

Run:

    sudo tcpdump

Let the capture run for about 20 seconds.

### Screenshot

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/dcb4c3d7-1733-49f9-b482-79ee03410ca7" />


### Questions

1.  What types of traffic do you observe?
Requests from IP addresses near me, connections to rus.roehampton.ac.uk.domain, and some from s3-us-east-1-r-w.amazonwas.com.
2.  Can you identify IP addresses?
Some identified IP address maybe local neighbours of the system. 10.248.172.135, 10.248.172.140, 10.248.172.19
3.  Do you see DNS queries?
Yes, a lot of requests that translates a domain name to an IP address like rus.roehampton.ac.uk.domain into 10.248.172.133.39896

### Reflection

Explain what network monitoring can reveal about system activity.

------------------------------------------------------------------------

## Task 3 --- Security Discussion

### Questions

1.  Could sensitive information appear in network traffic?
Possible if a connection lacks encryption, that would allow sensitive information to appear in network traffic.
2.  Why is HTTPS important for protecting communications?
Encrypts communication between browser and a website through TLS, preventing interception and tampering by attackers.

### Reflection

Describe what you learned about network visibility and security.
Network visibility is seen through traffic, and security is done by encryption like HTTPS.
