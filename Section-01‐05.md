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

## Controlling Your Systems

You are assigned remote computers in a Red Hat Online Learning (ROLE) classroom. Self-paced courses are accessed through a web application that is hosted at [rol.redhat.com](http://rol.redhat.com/). Log in to this site with your Red Hat Customer Portal user credentials


At the start of an exercise, if instructed to reset a single virtual machine node, click ACTION → Reset for only that specific virtual machine.

At the start of an exercise, if instructed to reset all virtual machines, click ACTION → Reset on every virtual machine in the list.

If you want to return the classroom environment to its original state at the start of the course, then click DELETE to remove the entire classroom environment. After the lab has been deleted, then click CREATE to provision a new set of classroom systems.

## The Auto-stop and Auto-destroy Timers

The Red Hat Online Learning enrollment entitles you to a set allotment of computer time. To help conserve your allotted time, the ROLE classroom uses timers, which shut down or delete the classroom environment when the appropriate timer expires.

To adjust the timers, locate the two + buttons at the bottom of the course management page. Click the auto-stop + button to add another hour to the auto-stop timer. Click the auto-destroy + button to add another day to the auto-destroy timer. Auto-stop has a maximum of 11 hours, and auto-destroy has a maximum of 14 days. Be careful to keep the timers set while you are working, so that your environment is not unexpectedly shut down. Be careful not to set the timers unnecessarily high, which could waste your subscription time allotment


## The syntax for running an exercise script

The action is a choice of start, grade, or finish. All exercises support start and finish. Only end-of-chapter labs and comprehensive review labs support grade.

```
[student@workstation ~]$ lab action exercise
```

start
* The start action verifies the required resources to begin an exercise. It might include configuring settings, creating resources, checking prerequisite services, and verifying necessary outcomes from previous exercises. You can take an exercise at any time, even without taking preceding exercises.

grade
* For gradable activities, the grade action directs the lab command to evaluate your work, and shows a list of grading criteria with a PASS or FAIL status for each. To achieve a PASS status for all criteria, fix the failures and rerun the grade action.

finish
* The finish action cleans up resources that were configured during the exercise. You can take an exercise as many times as you want.





