# Detecting Suspicious Activity

## Objective

Learn about **detective security controls**.

---

## Step 1 – View authentication logs

```bash
sudo cat /var/log/auth.log
```

## Step 2 – Search for login attempts
```bash
grep "Failed password" /var/log/auth.log
```

## Step 3 – View recent logins
```bash
last
```

## Questions
- What information appears in authentication logs?
Details of user directories and different users of the system and their user id and session details.
- Why are logs important in cybersecurity?
They are time stamp behaviour of user activity helping security teams to identify suspicious behaviour, investigate incidents, and determine what happened and when.
- What might indicate suspicious activity?
Repeated logins, unknown IP addresses or locations, unusual login times, or unexpected succesful logins can indicate suspicious activity recorded from logs.


## Deliverables
Include screenshots of:
- authentication logs
- <img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/f4e5384a-64dc-40bb-934b-75c569a62f8a" />

- failed login search results
- <img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/08f529d8-82fb-4ff7-b4f6-f0597e63af87" />
