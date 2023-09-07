Ransomware presentation:

## Slide 1:
_Abstract:_
In the era of technology the threat of ransomware is more prominent, than before. It poses an evolving danger to individuals, businesses and society as a whole. This presentation seeks to provide insights, into the world of ransomware delving into its characteristics, strategies and the significant influence it holds.
Let’s explore how attacker manage to infiltrate systems and hold data hostage. We'll delve into real life instances that highlight the indiscriminate impact of this threat.
By understanding the risks and implementing robust cybersecurity measures, individuals and organizations can reduce their vulnerability to ransomware attacks.

## Slide 2:
_How does Ransomware work? :_
Ransomware refers to a type of software known as malware, which encrypts the data or entire computer system of its target making it impossible to access. 
The individuals responsible, for this act then demand a payment in cryptocurrency in order to provide the victim with the necessary decryption key that will restore their files or system.
Ransom is demanded in cryptocurrency in order to maintain anonymity of the attacker.
Ransomware attacks can have severe consequences, including financial losses, business disruptions, data loss etc.

## Slide 3:
Gateway for ransom breach:
Spread of ransomware is due to 
(i)	Phishing attacks
(ii)	Installation of software from untrusted websites
(iii)	The attacker uses RDP (Remote Desktop Protocol) to breach a system. RDP enables the attacker to gain remote access to the victim’s devices and installs malware with the owner unaware of this.

The files are encrypted and a text file is available to the victim explaining how to make the payment in order to retrieve the files.
It also blocks the basic computer functions.
![aftermath 1](https://github.com/adithya-9801/Ransomware--presentation/assets/103358857/756b8dbd-c447-449e-aaf1-163940038dc1)
![image](https://github.com/adithya-9801/Ransomware--presentation/assets/103358857/74f09acf-2fcd-4478-bee1-a00af51e26e4)

## Slide 4:
Types of Ransomware:
(i)	Locker Ransomware: Instead of encrypting files, locker ransomware locks out of the device, denying access to the entire system. It typically displays a full-screen ransom note until the payment is completed by the victim.
(ii)	Crypto Ransomware: It encrypts files on the victim's system, rendering them inaccessible until a ransom is paid.
(iii)	Scareware: Scareware doesn't encrypt your files but tricks you into believing that your computer is infected with malware or has legal issues. It then prompts you to pay for a fake antivirus or to resolve the non-existent problems. 
(iv)	Leakware: Also known as "double extortion" ransomware, not only encrypts your files but threatens to release sensitive information if the ransom isn't paid.

## Slide 5:
_How Ransomware affects a network? :_
(i)	Ransomware can be embedded into pdf’s, doc files or any other software’s.
(ii)	When the pdf’s or the software’s downloaded or installed, the attacker silently gets access to the PowerShell or the command prompt of the victim’s computer.
(iii)	Which allows the attacker to create and execute a payload using script languages like java and python. ("Payload" refers to the malicious code or software component that carries out the harmful actions of the malware.)

![image](https://github.com/adithya-9801/Ransomware--presentation/assets/103358857/870d083e-a6eb-4f1c-9c58-7f3ff4f85278)

(iv)	The payload won’t always be a ransomware or malicious code , instead it can be an exploitation technique used to gain access inside a network.
(v)	The attacker gains a backdoor with elevated privilege into the network.

## Slide 6: 
_Approaches made to infiltrate the network:_
The attacker follows 3 approach to get hold of a network:
(i)	Discovery
(ii)	Persistence
(iii)	Escalating privileges

Network discovery:
The attacker discovers the network to understand more about the environment they are in. The attacker mostly collects info of the hosts and network data

![image](https://github.com/adithya-9801/Ransomware--presentation/assets/103358857/a8f9e8be-31df-4921-b8d7-0ef4ebc4252a)

![image](https://github.com/adithya-9801/Ransomware--presentation/assets/103358857/773a9b42-3923-40b4-97d9-476c583daa8b)


Network scanning and enumeration gives the attacker the visibility into network topology, host operating systems and the possible vulnerabilities that these hosts are subjected to.

![image](https://github.com/adithya-9801/Ransomware--presentation/assets/103358857/0d95a0fd-0e76-41b6-8258-1b908de7c431)


_Persistence:_
_Attacker may create persistence thorugh creating additional user accounts that look similar to other accounts._

![image](https://github.com/adithya-9801/Ransomware--presentation/assets/103358857/a932b118-2e68-4389-9ed9-8b8fef95509f)


Persistence allows the attacker to hold their stance inside a network by creating additional user accounts similar to the existing accounts.
The attacker then performs 

_dll hijacking:_
It is a technique where an attacker manipulates the way a windows application loads dynamic link library (DLL) files. When a program runs, it often relies on various DLL files for functions and resources. If an attacker can place a malicious DLL with the same name as an expected DLL in a directory where the application looks for DLLs, they can trick the program into loading the malicious DLL instead.

_Abuse of windows registry system:_
The Windows Registry is a hierarchical database used to store configuration settings and options for both the Windows operating system and installed applications. Attackers often abuse the Windows Registry to hide their presence, and execute malicious actions on a compromised system.

_Escalating privileges:_
The overall goal is to achieve domain admin or system level privileges.
In order to escalate privilege the attacker bypasses the user access control, dumps the credentials and exploiting known vulnerabilities.

The attacker then establishes a communication line between a set of computers on the networks to an attacker controlled command control.
Attacker tries to mimic normal traffic activity and avoid detection controls to extract sensitive data and send further instructions to the victim’s computer.
The attacker impersonates the traffic using c2 server on the application layer protocols such as DNS.

_Preventive measures:_
Backup of files
System security updates
Anti virus with anti-ransom features.

![image](https://github.com/adithya-9801/Ransomware--presentation/assets/103358857/ef61e7d6-2fd7-443f-91aa-b92cf557732e)











