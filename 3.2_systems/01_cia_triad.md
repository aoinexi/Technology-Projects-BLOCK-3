# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?
Only the owner can read and write the file
- How does file permission protect confidentiality?
It denies access to group members and others, while only the owner having access to it

## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?
Map data of any size into fixed size values.
1. Save the output.
0ca1d5847fb9cbdc751ef9b928953c6d64656e0a8152c137bdf9dadb927587f7

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.


** Questions**
- Did the hash change?
Yes the hash has changed
- Why do security systems use hashing?
To secure sensitive data if it is a cryptographic hash function, and to access data quickly and effectiently.

# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```

**Questions**
- Why is system uptime important?
So the system can be accessed at anytime from any user, the longer the uptime the larger the chance of system failure.
- What happens if a system is unavailable?
Processes that are done by the system stop and loses it's utility in any use case.
## Deliverables
Include:
- Screenshot of file permissions
- Screenshot of hash results
- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.
Activity demonstrated how to make files confidential, and integrity is demonstrated by encrypting the secret.txt with hashes whilst being complete, and also accessible by the owner of the file.
