# Adversary Simulation and Vulnerability Assessment
#### Tools: Kali Linux, OpenVAS, Nmap, Metasploit 


> [!CAUTION]
> The following project was conducted in a isolated controlled environment. <br>
> Do not do any of the following without discussing the scope of testing and being granted written permission.

## Table of Contents
[Initial Setup](#initial-setup) <br>
[Vulnerability Assessment](#vulnerability-assessment) <br>
[Adversary Simulation](#adversary-simulation) <br>
[Mitigation Recommendations](#mitigation-recommendations) <br>

## Initial Setup

<p>In this project I will be conducting a vulnerability assessment on a vulnerable server, Exploit the vulnerabilities to explore the variety of attack vectors and provide mitigation strategies to help improve the confidentiality of the server. </p>
<p>The machine I will be using to conduct the security assessment and exploitation is a Kali Linux Virtual Machine (VM). Kali Linux can be found here: https://www.kali.org/get-kali/#kali-platforms </p>
<p>The vulnerable server I will be using is the Metasploitable 2 testing machine created by H. D. Moore and the Metasploit team, which is part of Rapid7. The server is free and accessible here: https://docs.rapid7.com/metasploit/metasploitable-2/  </p>

<img width="603" height="304" alt="image" src="https://github.com/user-attachments/assets/68d24cf5-47c7-4cdd-a94e-06f50fa4663a" />
<p><i> Network Diagram of Project </i></p>

<p>Before isolating the Kali Machine, I ensured that OpenVAS was installed, updated and working. I let the machine on and idle with OpenVAS online for a day to let the vulnerability database finish installing. Once everything was ready, I isolated the Kali machine with the Metasploitable machine to conduct the vulnerability assessment. </p>

<p>I have setup the two machines isolated in their own segmented network. Both machines are connected to one another in their own subnet and are able to communicate with each other. To make sure both virtual machines are able to connect, I used a ping command to ensure connectivity.</p>

## Vulnerability Assessment

<p>Under the Kali Linux VM, I ran OpenVAS and I conducted a vulnerability scan on the vulnerable server.</p>
<p>The following are the results of my scan. </p>

<img width="500" height="300" alt="a1" src="https://github.com/user-attachments/assets/c411f1d2-e6e8-4a23-abae-d8dd7ce72fe4" />

<img width="500" height="180" alt="screenshot cd4" src="https://github.com/user-attachments/assets/9040c90e-0779-4859-81bd-aaaa738b3bcc" />

<img width="500" height="300" alt="a3" src="https://github.com/user-attachments/assets/df9aac6f-6af6-4b23-9d57-53b0ee252d6e" />


List of some Vulnerabilities found:
- Operating System (OS) End of Life (EOL) Detection
- Possible Backdoor: Ingreslock
- The rexec service is running
- TWiki < 4.2.4 Multiple XSS / Command Execution Vulnerabilities
- Distributed Ruby (dRuby/DRb) Multiple RCE Vulnerabilities
- rlogin Passwordless Login

## Adversary Simulation

<p>In this section, I will be conducting a adversary simulation on the Metasploitable Machine. For this simulation, the adversary knows the Metasploitable system is connected with the 169.254.254.176 address. The main objective is to gain initial access to the system to laterally move to other systems in the organization.</p>

#### Nmap Scan

<p> Knowing what to scan, the nmap tool will be used to find open ports and vulnerabilities to exploit on the system. A nmap SYN scan will be conducted to make less noise in the network. In the Cyber Kill Chain, this is in the reconnaissance phase. But for the MITRE ATT&CK framework, this is in the Discovery phase. </p>

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/64db2092-97ab-4f26-a4db-a18a141f0dc1" />

<p>We can see that a variety of ports are open in the system. Knowing this information, we will plan out and execute some attack vectors. </p>

#### Exploiting rlogin
<p>In this part, I will demonstrate exploiting the rlogin passwordless login vulnerability using metasploit. This vulnerability allows an attacker to remote into a systems root login without needing to use a password. In the Cyber Kill Chain, this is the exploitation phase. But for the MITRE ATT&CK framework, this is the initial access phase.</p>
<p>After reviewing the nmap results, I can see that the login port 513 is open in the system so the rlogin service is running in the system. In the following screenshot, I will be using the rlogin authentication scanner tool to exploit that service in the system. I set my username as root and my password as test (but setting the password is not necessary for this exploit). I also set the rlogin host to the Metasploitable machine which for this project will be 169.254.254.196 address. Running the tool after setting these parameters showcased that I was able to get a shell execution in the target system meaning I got command-line access to the system by using this exploit to login to the host using root and no password.</p>

<img width="400" height="130" alt="image" src="https://github.com/user-attachments/assets/8fc7c03d-7d0c-4f0f-924f-4844540c742f" />

<p>After a successful exploit attempt was achieved, I went ahead and logged into the Metasploitable machine remotely from the Kali VM. Now I have root access to the machine. </p>

<img width="400" height="300" alt="b4 2" src="https://github.com/user-attachments/assets/bbb8724f-4e81-4916-9ab4-b122423e67de" />


## Mitigation Recommendations

#### Hardening Techniques
<p> Consider disabling unused ports and services. If possible uninstall them. From the nmap scan conducted in the adversary simulation, the ssh service is running in the system. Therefore, services such as rlogin should be disabled and ssh should be used alternatively. </p>
