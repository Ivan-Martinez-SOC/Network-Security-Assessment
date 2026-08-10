# Adversary Simulation and Vulnerability Assessment

The following project was conducted in a isolated controlled environment. 

> [!CAUTION]
> Do not conduct any of the following without discussing the scope of testing and being granted written permission.

## Initial Setup

<p>In this project I will be conducting a vulnerability assessment on a vulnerable server, Exploit the vulnerabilities to explore the variety of attack vectors and provide mitigation strategies to help improve the confidentiality of the server. </p>
<p>The machine I will be using to conduct the security assessment and exploitation is a Kali Linux Virtual Machine (VM). Kali Linux can be found here: https://www.kali.org/get-kali/#kali-platforms </p>
<p>The vulnerable server I will be using is the Metasploitable 2 testing machine created by H. D. Moore and the Metasploit team, which is part of Rapid7. The server is free and accessible here: https://docs.rapid7.com/metasploit/metasploitable-2/  </p>

<img width="603" height="304" alt="image" src="https://github.com/user-attachments/assets/68d24cf5-47c7-4cdd-a94e-06f50fa4663a" />
<p><i> Network Diagram of Project </i></p>

<p>Before isolating the Kali Machine, I ensured that OpenVAS was installed, updated and working. I let the machine on and idle with OpenVAS online for a day to let the vulnerability database finish installing. Once everything was ready, I isolated the Kali machine with the Metasploitable machine to conduct the vulnerability assessment. </p>

<p>I have setup the two machines isolated in their own segmented network. Both machines are connected to one another in their own subnet and are able to communicate with each other. To make sure both virtual machines are able to connect, I used a ping command to ensure connectivity.</p>



## Vulnerability Assessment

## Adversary Simulation

## Mitigation Recommendations
