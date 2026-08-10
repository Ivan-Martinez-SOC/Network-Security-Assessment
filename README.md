# Adversary Simulation and Vulnerability Assessment

The following project was conducted in a isolated controlled environment. 

> [!CAUTION]
> Do not do any of the following without discussing the scope of testing and being granted written permission.

### Table of Contents
[Initial Setup](#initial-setup) <br>
[Vulnerability Assessment](#vulnerability-assessment) <br>
[Adversary Simulation](#adversary-simulation) <br>
[Mitigation Recommendations](#mitigation-recommendations) <br>

### Initial Setup

<p>In this project I will be conducting a vulnerability assessment on a vulnerable server, Exploit the vulnerabilities to explore the variety of attack vectors and provide mitigation strategies to help improve the confidentiality of the server. </p>
<p>The machine I will be using to conduct the security assessment and exploitation is a Kali Linux Virtual Machine (VM). Kali Linux can be found here: https://www.kali.org/get-kali/#kali-platforms </p>
<p>The vulnerable server I will be using is the Metasploitable 2 testing machine created by H. D. Moore and the Metasploit team, which is part of Rapid7. The server is free and accessible here: https://docs.rapid7.com/metasploit/metasploitable-2/  </p>

<img width="603" height="304" alt="image" src="https://github.com/user-attachments/assets/68d24cf5-47c7-4cdd-a94e-06f50fa4663a" />
<p><i> Network Diagram of Project </i></p>

<p>Before isolating the Kali Machine, I ensured that OpenVAS was installed, updated and working. I let the machine on and idle with OpenVAS online for a day to let the vulnerability database finish installing. Once everything was ready, I isolated the Kali machine with the Metasploitable machine to conduct the vulnerability assessment. </p>

<p>I have setup the two machines isolated in their own segmented network. Both machines are connected to one another in their own subnet and are able to communicate with each other. To make sure both virtual machines are able to connect, I used a ping command to ensure connectivity.</p>

### Vulnerability Assessment

<p>Under the Kali Linux VM, I ran OpenVAS and I conducted a vulnerability scan on the vulnerable server.</p>
<p>The following are the results of my scan. </p>

<img width="793" height="389" alt="image" src="https://github.com/user-attachments/assets/17af44f2-9e2d-4649-91b0-006f2d9b6997" />
<p></p>
<img width="791" height="405" alt="image" src="https://github.com/user-attachments/assets/00696db5-bb96-40b4-95fa-f74befc8de25" />

### Adversary Simulation

### Mitigation Recommendations
