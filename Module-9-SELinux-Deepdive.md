# SELinux Deepdive
## Prerequisites
- On web01, do the following
- Ensure that httpd is running on one of your rocky servers (web01/02)

`systemctl status httpd`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL1.png)

- Ensure that server has access to the Internet for updates etc.

`ping google.com`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL2.png)

- Create a custom index page with your name and SEC-440 lab info

`cd /var/www/html`

`nano index.html`

~ Edit landing page to say "Dereks SEC-440 Page"

- Open xubuntu-lan, in chrome navigate to the index page

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL3.png)

- NOTE: you will need to use SSH later in lab and web01 and/or web02 may have google 2fa auth configured. May need to disable temporarily (see /etc/pam.d/sshd and comment out line)

- Go back to web01

`cd /etc/pam.d`

`nano sshd`

~ comment out the last line

# Deliverable 1. Provide a screenshot that shows you accessing your index page from a web browser on one of your xubuntu workstations.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL3.png)

# SELinux Packages

- Install the following selinux related packages

```
sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans
```
- Add the following users to your Rocky VM:

* regularuser
* switcheduser
* guestuser
* restrictedduser

```
useradd regularuser
passwd regularuser
useradd switcheduser
passwd switcheduser
useradd guestuser
passwd guestuser
useradd restrictedduser
passwd restrictedduser
```
