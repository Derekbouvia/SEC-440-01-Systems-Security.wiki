# Availability and Redundancy Security Reflection

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Availability%20and%20Redundancy%20Security%20Reflection.png)

## Problem 1

- MySQL Replication traffic is not encrypted, this can allow for unwanted viewing of data that is posted to the web application.

## Solution

- Set up Replication to implement Encrypted Connections between the mysql instances so that it would prevent possible exposing of sensitive information such as new users or credentials.

## Problem 2

- The services that are being used are using default ports that are well known.

## Solution

- Since adversaries typically have a list of known ports to use, a smart solution would be to change the ports in the configurations to something less likely to be guessed to make it more difficult for attackers to be able to see the services being used.

## Problem 3

- VyOS Firewalla are allowing all traffic through currently.

## Solution

- Creating specific zones like LAN-to-WAN, WAN-to-LAN, etc to segment the network and allow more custom traffic flow. Setting traffic to drop by default and then proceed to only allow essential traffic with resolve the issue.