# Hydra-Brute-Force-Lab

## Overview
This project demonstrates how to use Hydra to perform a brute-force attack on authentication services in a controlled lab environment.
It simulates real-world attack scenarios to better understand how weak credentials can be exploited.

---

## Objectives 
. Simulate brute-force attacks 
. Learn Hydra commands & option
. Analyze authentication weaknesses.
. Strengthen defensive security mindset

---

## Tools & Environment 
. Kali Linux
. Hydra
. Target Services
. SSH
. HTTP Login Forms

---

## Hydra Commands Used 

### SSH Attack 
- hydra -l <username> -P <full path to pass> 10.113.167.228 ssh

---

### HTTP POST Form Attack 
- hydra -l <username> -P <wordlist> 10.113.167.228 http-post-form "/:username=^USER^&password=^PASS^:Your username or password is incorrect" -V

---

## Result 
. Successfully identified valid credentials 
. Demonstrated risks of weak passwords
. Observed Hydra performance with different wordlists

---

## Screenshots

### VPN Connection Established 
The VPN is Successfully connected and shows lnitialization sequence completed. 
VPN Connected
<img width="1920" height="902" alt="Screenshot_2026-04-24_13-49-01" src="https://github.com/user-attachments/assets/17ead3d9-ea1b-4371-aa77-a53173696454" />

---

### Checking Network Interface (tun0)
After connectiog to VPN, the tun0 interface appears in ifconfig.
ifconfig tun0
<img width="1920" height="902" alt="Screenshot_2026-04-24_13-52-28" src="https://github.com/user-attachments/assets/51e266a0-7885-4f81-9465-95f8e3440758" />

---

### Hydra SSH Brute Force Running Hydra against SSH service to find valid credentials.<img 
Hydra SSH
width="1920" height="900" alt="Screenshot_2026-04-25_22-41-37" src="https://github.com/user-attachments/assets/3b537618-22c0-4912-940b-3d89dd873e26" />

---

### Hydra Web Attack Executing Hydra on a web login form using POST request.
Hydra Web
<img width="1920" height="902" alt="Screenshot_2026-04-26_00-14-52" src="https://github.com/user-attachments/assets/0eb15199-233b-4eaf-a8a2-d9600f1c1e1a" />
<img width="1922" height="904" alt="Screenshot_2026-04-26_00-15-34" src="https://github.com/user-attachments/assets/73fcc2bd-2163-432e-bb8f-19b3081fb3d1" />

---

## Disclaimer 
This project is strictly for educarional purposes only.
All tests were performed in a controlled lab environment.

Unauthorized use of these techniques is illegal.

---

## Security Recommendations 
. Enforce stong password policies
. Enable Multi-Foctor Authenication(MFA)
. Limit login attempts (Account Lockout)
. Monitor authentication logs 

--- 

## Key Takeeways
. Brute-force attacks are simple but effrctive 
. Weak credentials = easy compromise 
. Defense is as important as attack knowledge 

---

## Future Improvements 
. Add wordlist optimization techniques 
. Test on more services (FTP, RDP, etc)
. Automate attack detection


