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
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL4.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL5.png)

# Deliverable 2. What is the process domain for the sshd process? Take a screenshot with that domain highlighted.

`ps -efZ | grep apache`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL6.png)

# Deliverable 3. What is the selinux type for /var/www/html/index.html? Take a screenshot with that type highlighted

`cd /var/www/html`

`ls -lZ`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL7.png)

- Copy /etc/redhat-release to /var/www/html

`cp /etc/redhat-release /var/www/html`

# Deliverable 4. Provide a screenshot similar to the one below

- Open xubuntu-lan again, navigate to 10.0.5.6:80/redhat-release in chrome

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL8.png)

- Examine the original context type of /etc/redhat-release.

# Deliverable 5. What was it? Based upon the copy operation, what can you conclude happens during a copy?

- The redhat-release contains information about the CentOS Linux distro. The file was moved to the /var/www/html folder by the copy operationand the file attributes changed to match folder 

- Create a file in your sudo user's home directory and move it to /var/www/html

- In web01

`cd`

`echo $USER $HOSTNAME > userhost.txt`

`cat userhost.txt`

`sudo mv userhost.txt /var/www/html`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL9.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL10.png)

- Navigate to the file in chrome 10.0.5.100/userhost.txt, you should get an error.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL11.png)

# Deliverable 6.

- 6a. What is the selinux type associated with your moved file?

- unconfined

- In web01

`cd /var/www/html`

`ls -lZ`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL12.png)

- 6b. What happens to the selinux context when you move a file?

- The context stays the same. If its copied the context will change

- Examine /var/log/httpd/error_log for any reference to your new file.

`cd /var/log/httpd`

`cat error_log | grep userhost.txt`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL13.png)

- This is where things start to go sideways. Everyone can read the file, including apache. Why is the permission denied?

# Deliverable 7: Examine /var/log/audit/audit.log or use the semanage techniques shown in the video for any reference to the unfortunate file. What did you find?

- Provide a screenshot of the relevant log entry.

`cat /var/log/audit/audit.log | grep userhost.txt`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL14.png)

- Make the fix using restorecon (might google this)
- On web01

`restorecon /var/www/html/userhost.txt`

- On xubuntu-lan, Navigate to the file in chrome 10.0.5.100/userhost.txt

- Provide another screenshot showing a successful browsing session to the file similar to this:

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL15.png)

# Enabling User Dirs.

- Figure out how to enable user directories for apache. These changes will involve modification of SELinux Boolean parameters as well as changing/setting the context of directories and files.

- NOTE: Apache user directories allow access to files in the user’s home directory via a url like: http://10.0.5.100/~argus/

- By default, it will want users to create a “public_html” folder in their home directory - and apache will look for an index.html file there.

- For example, if Apache userdir is set up, the url above will translate to the following file location: /home/argus/public_html/index.html

- To enable user directories for Apache, you will need to follow these steps:

- Install the necessary packages:

`sudo yum install httpd mod_userdir`

- Edit the /etc/httpd/conf.d/userdir.conf and uncomment the line that loads the mod_userdir module by removing the # symbol at the beginning of the line:

`cd /etc/httpd/conf.d`

`nano userdir.conf`

~ Comment out the following line: UserDir disabled
~ Uncomment the following line: UserDir public_html

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL16.png)

- Create a public_html folder, then create an index page.

(Complete for all users)

`cd /home/regularuser`

`mkdir public_html`

`cd public_html`

`nano index.html`

~ add the following text to the file "regularuser index page"

- Modify SELinux Boolean parameters to allow user directories for Apache. Run the following command to allow Apache to read user directories:

`sudo setsebool -P httpd_read_user_content 1`

`sudo setsebool -P httpd_enable_homedirs on`

- Change the SELinux context of the user's home directory to allow Apache to access it.

`sudo semanage fcontext -a -t httpd_sys_content_t "/home/regularuser/public_html(/.*)?"`

`sudo semanage fcontext -a -t httpd_sys_content_t "/home/switcheduser/public_html(/.*)?"`

`sudo semanage fcontext -a -t httpd_sys_content_t "/home/guestuser/public_html(/.*)?"`

`sudo semanage fcontext -a -t httpd_sys_content_t "/home/restrictedduser/public_html(/.*)?"`

- Set the correct permissions for the user's public_html directory

`chmod 755 /home/regularuser/public_html`

`chmod 755 /home/switcheduser/public_html`

`chmod 755 /home/guestuser/public_html`

`chmod 755 /home/restrictedduser/public_html`

- Restart the Apache service to apply the changes:

`sudo systemctl restart httpd`

- In xubuntu-lan

- After completing these steps, users can access their public_html directory via the URL http://10.0.5.100/~username/ and Apache will look for an index.html file in the public_html directory.

# Deliverable 8. Provide a screenshot similar to the one below that shows an index page served from the the home directory of regularuser. Make sure to capture the directory and file permissions as well as current SELinux Enforcement, these changes should survive a reboot.

- Screenshot of index page + ssh into the regularuser and execute the command below

- In xubuntu-lan

`ssh regularuser@10.0.5.100`

`ls -lRZ`

## SELinux and SSH Ports

- In web01
- semanage can be used to list and modify SELinux settings. Adjust SELinux to change the allowed ssh port from 22 to 2222.

`sudo semanage port -a -t ssh_port_t -p tcp 2222`

`sudo systemctl restart sshd`

`semanage port -l | grep ssh`

`firewall-cmd --permanent --zone=public --add-port=2222/tcp`

`firewall-cmd --reload`

`cd /etc/ssh`

`nano sshd_config`

~ find the line: #Port 22
~ Below that line add: Port 2222
~ save and exit

`sudo systemctl reload sshd`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL17.png)

# Deliverable 9. Provide screenshots showing an SSH connection from Xubuntu-LAN to rocky over port 2222.

- In xubuntu-lan

`ssh regularuser@10.0.5.100 -p 2222`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL18.png)

# Preventing su

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL19.png)

- Note the semanage login command used to switch regular user from the unconfined user to the user_u selinux user. Do this and then restart your ssh session as regularuser. Attempt to switch to switcheduser.

- On web01

`semanage login -a -s user_u regularuser`

- On xubuntu-lan

`ssh regularuser@10.0.5.100 -p 2222`

`id -Z`

`su - switcheduser`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL20.png)

# Deliverable 10: Screenshot showing the selinux error in audit.log. See if you can find at least two denied messages such as these (note 1003 shows the link between the event and regular user:

- On web01

`cat /var/log/audit/audit.log | grep switcheduser | grep failed`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL21.png)

# Guest User

- Figure out how to associate the guestuser account with the guest_u SELinux user.
 
- Provide a screenshot that shows the id -Z command run within a guestuser login

- On web01

`semanage login -a -s guest_u guestuser`

- On xubuntu-lan

`ssh guestuser@10.0.5.100 -p 2222`

`id -Z`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL22.png)

- SELinux bools (Boolean, true/false settings) can be used to adjust SELinux settings. The following booleans are associated with the guest_u SELinux user:

`getsebool -a | grep guest`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL23.png)

- As guestuser, create a bash script that outputs a friendly message:
- In xubuntu-lan, in ssh session to guest user

`nano friendly.sh`

~ Type the following in the terminal: "Hi, this is a friendly message from your guest!"
~ save and exit

`chmod +x friendly.sh`

`./friendly.sh`

- Figure out how to set the guest_exec_content flag to "off" and do so permanently. This flag controls whether user's associated with guest_u can run executables.

- In web01

`sudo setsebool -P guest_exec_content false`

- In xubuntu-lan, in ssh session to guest user

`ls`

`./friendly.sh`

`ls -l`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL24.png)

# Deliverable 11. Find a log entry that shows that SELinux prevented the execution of the script.

- In web01

`cat /var/log/audit/audit.log | grep friendly.sh`

`journalctl | grep friendly.sh`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL25.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL26.png)

# Preventing sudo for a member of the wheel (sudoers) DAC group

*As root stop httpd *add restricteduser to the wheel group

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL28.png)

*Use sudo to restart httpd as restricteduser

`systemctl stop httpd`

`systemctl status httpd`

`usermod -aG wheel restricteduser`

~ exit, log in as restricteduser

`systemctl restart httpd`

`systemctl status httpd`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL27.png)

- Associate restricteduser to the user_u SELinux user. Logout as the restricted user, login again and reattempt the restart of httpd. This should fail.

- On web01 (logged in as root)

`semanage login -a -s user_u restricteduser`

~ exit, log in as restricteduser

`id -Z`

`id`

`sudo systemctl restart httpd`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/SEL29.png)