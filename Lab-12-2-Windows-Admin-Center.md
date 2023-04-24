# Lab 12-2 - Windows Admin Center

## Pre-Lab Configuration:

### AD01
- Make sure system is on your LAN Network
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC1.png)

- Before configuring Networking, use sconfig to turn updates to Manual

- Open powershell, run as admin

`sconfig`

`5`

`M`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC2.png)

- Set timezone to EST

- Still in sconfig

`sconfig`

`9`

- Select EST

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC3.png)


- Set Hostname to be AD01

- still in sconfig

`sconfig`

`2`

- make hostname AD01`

- Must restart to make changes

- IP is 10.0.5.5/24

- Go to Control Panel -> Network and Internet -> Network and Sharing Center -> Change Adapter Settings -> Ethernet0 -> Properties -> IPv4 

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC4.png)

- Install AD/DS, providing a domain of yourname.local

- Open server manager, click Manage, select Add Roles and Features

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC5.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC6.png)

- Defaults for rest of Wizard

- Click Yellow Flag, Finish deployment set up

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC7.png)

- Defaults for rest of Wizard

- DHCP is a good idea (On your LAN only), you can either integrate that within AD or on one of your linux lan systems

- Go to Server Manager -> Manage -> Add Roles and Features
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC8.png)

- Defaults for the rest of Wizard

- Click on the yellow flag, Complete post deployment DHCP configuration, go with defaults

Create a named Domain Admin and a named Domain User

- In Server Manager -> AD DS -> Right click on AD01 -> select Active Directory Users and Computers

- Open derek.local forest -> right click on Users -> select new -> select user

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC9.png)

- Double click on the new user after creation to open the user properties box -> Click member of -> click add

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC10.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC11.png)

- Click apply

## FS01

- Make sure system is on your LAN Network

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC12.png)

- Before configuring Networking, use sconfig to turn updates to Manual

- Open powershell, run as admin

`sconfig`

`5`

`M`

- Set Timezone to be EST
- still in sconfig

`sconfig`

`9`

-  select EST

- Set the Hostname to be FS01

- still in sconfig

`sconfig`

`2`

- make hostname FS01

- IP Address is 10.0.5.7

- Go to Control Panel -> Network and Internet -> Network and Sharing Center -> Change Adapter Settings -> Ethernet0 -> Properties -> IPv4 

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC13.png)

- Join to yourname.local

- In FS01 -> Control Panel -> Select System and Security -> System _. In the Computer name, domain and work group settings section click settings

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC14.png)

## WKS1

- Make sure system is on your LAN Network

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC15.png)

- Joined to your domain

- Control Panel -> Network and Internet -> Network and Sharing Center -> Change Adapter Settings -> Ethernet0 -> Properties -> IPv4

- Control panel -> System and Security -> System > In the Computer name, domain and work group settings section, Change Settings -> Click Change button next to 'To rename this computer or change its domain or workgroup'
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC16.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC17.png)

- DHCP is a nice touch but not required


# LAB - Windows Admin Center

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC18.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC19.png)

- On FS01

- Open server manager -> click 'Get more info at aka.ms/WindowsAdminCenter

- From here click Download Windows Admin Center Link

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC20.png)

- From here click download

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC21.png)

- Download Windows admin center -> go through Wizard and select defaults

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC22.png)

- Open fs01.derek.local in chrome browser

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC23.png)

- Add ad01 and wks1 to Windows Admin Centre

- https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/use/manage-servers

- To add ad01

-Click add -> Select Add Server

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC24.png)

- Click 'Search active Directory' and type ad01 in to the search bar then select the ad box

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC25.png)

- Click Add

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC26.png)

- To add wks1

- Click add -> Select add Windows PC

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC27.png)

- Click search Active Directory -> Type wks1 into the search bar and select wks1 box

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC28.png)

- Click Add

## Deliverable 1. Screenshot similar to the one below, showing three of your windows systems.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC29.png)

## Deliverable 2. Figure out how to add functionality to WAC that will allow us to manage AD and DNS Provide screenshots similar to the two below

- Go to settings -> Available Extensions

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC30.png)

- Select Active Directory -> Install -> Select DNS -> Install (its between available extensions and Name)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC31.png)

- Active Directory

- Click on ad01 -> Select manage as -> Log in with credentials -> click on ad01 again

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC32.png)
 
## Deliverable 2:

Under Tools -> Select Active Directory -> Select Browse -> Click Computers

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC33.png)

- Under Tools -> Select DNS -> In forward lookup zones click on derek.local and a records tab pops up

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC34.png)

## Deliverable 3. Figure out how to invoke a remote powershell session with AD01 (MGMT01 in screenshot)

- Under Tools, Select powershell to invoke a remote session

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC35.png)

## Deliverable 4: Figure out how to deal with this error for wks1 and demonstrate your success by using the Remote Desktop Feature within WAC

- Click Windows Admin Center in top left corner
- Click wks1.derek.local and will get an error in image below

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC36.png)

## To fix the error do the following,

- In AD01, do some group policy management

https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation#

- Launch the ad01 vm, click tools, select group policy management.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC37.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC38.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC39.png)

- Add a WMI Filer: https://server-essentials.com/support/wmi-filter-for-a-group-policy-that-queries-for-a-specific-version-of-windows-with-producttype

- Right click 'WMI Filters' and create a filter called Windows PCs

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC40.png)

- Add a name and description and click add

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC41.png)

- Add the query below to the window and click OK

`select * from Win32_OperatingSystem where ProductType ="1"`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC42.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC43.png)

- Click save

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC44.png)

- Go to the Windows Admin Center GPO created earlier

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC45.png)

- Add 'Domain Users' and 'Domain Computers' to Security Filtering and set WMI Filtering to the Windows PCs’ WMI Filter.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC46.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC47.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC48.png)

- Remove Authenticated Users from the Windows Admin Center GPO, click ok, click ok again on the warning message

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC49.png)

Select the 'Delegation' tab, Select Add, Add Authenticated Users

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC50.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC51.png)

- Right Click 'Windows Admin Center GPO', click edit

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC52.png)

- Expand preferences -> expand control panel settings ->select services hive -> right click services -> select new -> select service

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC53.png)

- Edit the settings to look like the image below, click apply, click ok

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC54.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC55.png)

- Now we need to Enable the predefined Windows Firewall rule for WinRM traffic. In the same Group Policy select Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Windows Firewall with Advanced Security -> Inbound Rules

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC56.png)

- Right click, select new rule

- New Inbound Rile Wizard

- Rule Type: Predefined: Windows Remote Management, click next

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC57.png)

- Predefined Rules: Only select second option, click next

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC58.png)

Action: Allow the connection, click finish

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC59.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC60.png)

- Exit Group Policy Management Editor, and go back to Group Policy Management, Select the settings tab, here you can double check to make sure your settings were changed

![](https://github.com/Derekbouvia/SEC-440-01-Syhttps://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC61.pngstems-Security/blob/main/wiki_images/WAC61.png)

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC62.png)

- Open wks1, run a powershell as admin, run the following commands

`gpupdate`

`Get-Service winrm`

`Get-NetFirewallRule -DisplayGroup 'Windows Remote Management' -PolicyStore ActiveStore -PolicyStoreSourceType GroupPolicy | Select DisplayName, Enabled`

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC63.png)

- Go back to fs01, retry connecting to wks1, log into the box with your derek-adm@derek.local domain credentials

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC64.png)

- Open wk1, select remote desktop tool and attempt to remote to wk1, you will get a message saying remote connections are not allowed, to fix this click 'go to settings'

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC65.png)

- Click 'Allow remote connections to this computer', click save

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC66.png)

- Go back to the remote desktop tool and retry remoting

## DELIVERABLE 4:
![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/WAC69.png)