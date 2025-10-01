# Introduction

## Red Hat System Administration I

Red Hat System Administration I (RH124) is designed for IT professionals without previous Linux system administration experience. The course provides students with Linux administration "survival skills" by focusing on core administration tasks. Red Hat System Administration I also provides a foundation for students who plan to become full-time Linux system administrators by introducing key command-line concepts and enterprise-level tools. These concepts are further developed in the follow-on course, Red Hat System Administration II (RH134).

## Orientation to the Classroom Environment

<img width="744" height="377" alt="image" src="https://github.com/user-attachments/assets/ff5499c2-b6d0-4cdd-8e95-c0bddbe07eb6" />

In this course, the main computer system for hands-on learning activities is `workstation`. Students also use two other machines for these activities: `servera and serverb`. 

All three systems are in the `lab.example.com` DNS domain.

All student computer systems have a standard user account, student, which has the password student. 
* The root password on all student systems is `redhat`.

## Table 1. Classroom Machines

<!--StartFragment-->
Machine name | IP address | Role
-- | -- | --
bastion.lab.example.com | 172.25.250.254 | Gateway system to connect the student private network to the classroom server (must always be running)
classroom.example.com | 172.25.254.254 | Server that hosts the required classroom materials
workstation.lab.example.com | 172.25.250.9 | Graphical workstation for student use
servera.lab.example.com | 172.25.250.10 | Managed server "A"
serverb.lab.example.com | 172.25.250.11 | Managed server "B"
<!--EndFragment-->

The primary function of `bastion` is to act as a router between the network that connects the student machines and the classroom network. If bastion is down, then other student machines can access only systems on the individual student network.

Several systems in the classroom provide supporting services. Two servers, `content.example.com` and `materials.example.com`, are sources for software and lab materials in hands-on activities. Information about how to use these servers is provided in the instructions for those activities. These activities are provided by the workstation virtual machine. Both classroom and bastion must always be running for proper use of the lab environment.

## Note

When logging on to servera or serverb, you might see a message about activating cockpit. You can ignore the message.
```
[student@workstation ~]$ ssh student@serverb
Warning: Permanently added 'serverb,172.25.250.11' (ECDSA) to the list of known hosts.
Activate the web console with: systemctl enable --now cockpit.socket

[student@serverb ~]$
```







