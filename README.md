\# SSH EC2 Connect Script (Windows)



A simple script for Windows to connect to an AWS EC2 instance via SSH.



\## Features

\- It works on CMD or on PowerShell

\- Simple and lightweight



\## Requirements

\- Windows 10 / 11

\- OpenSSH installed

\- AWS EC2 instance running Linux



\## Usage



Edit the script and replace:

\- `PATH\_TO\_YOUR\_KEY.pem` 	-> to the path where is your .pem

\- `USER` 			-> to your user

\- `EC2\_PUBLIC\_IP`		-> to your EC2's public IP



Then run:

bat

connect\_ec2.bat

