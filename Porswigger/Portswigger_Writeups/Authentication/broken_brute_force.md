## Brute-Force Restricitons = — PortSwigger Web Security Academy

## Tools used:Burp Suite-Intruder

## The Vulnerability
IP gets blocked after evry n number of tries.Which means if the attacker logs in after n-1 attempts ,the total login counts would reset.This allows the attacker effectively gaining

## How I Found It
Try running some login credentials and understand that after how much attempts the browser blocks the user.So,login with valid credentials before we get locked out.This is the key idea for brute-forcing with maximum time effieicency.

## The Exploit
For this lab we have a target username named `carlos`.Since we have this username,we only need to find the valid password associated.So we can add two parameters-`username` and `password`.After adding them,we can configure the wordlist accordingly by spacing the usernames and passwords with threshold frequency until the valid credentials.This way,we can brute-force all the passwords much quickly before getting locked out.

## How to Defend Against It
Time constraints must be there regardless of the valid credential logins.