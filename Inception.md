# Broadly
As a SysAdmin, I required automated reboots with flexible scheduling, because we need to minimize downtime, while responding to events that require a reboot, including, but not limited to, the release of a new kernel.  We have such a system, but it's about to be rendered useless by the impending transition from 

# Review of the current system
* At the beginning of the week, a script queries vCenter for a list of all the Linux servers. It walks down the list, sorted alphabetically.  The 1st server is added to the Tuesday list, the 2nd server is added to the Wednesday list, and the 3rd server is added to the Thursday list.
* On Tuesday/Wed/Thur at the appointed time, a different script wakes up, queries the appropriate list, shuts down all the servers in the list, and then restarts the servers. Limited allowances are made for "servers with special needs", via customized configuration. 
* Pro: 
    * Reliable
    * Flexible enough for our needs
* Con: 
    * Reboots way more than actually required for new kernels
    * No GUI; custom programming is required for all changes; thus inflexible
    * Requires access to the vCenter API (which we're about to lose)
    * Does not reboot *everything*. No support for other VM's hosted on other hypervisors outside the cluster
    * Not represented in Ansible; not packaged


# Base Requirements
* Security is Job #1
* Simplicity is key to low maintenance, low cost, and Security
* This is all about flexible, easy control over which servers will reboot, and when!
* Having a complete inventory of all servers is hard... can we make this easier?
* We don't want all the servers rebooting at once, but within a random window
* There may be situations (Christmas) in which we want to disable all reboots
* As sysAdmin, I need to be able to broadly visualize which servers will be rebooted "tonight" and maybe over different time periods
* As sysAdmin, in steady-state, we want servers to reboot only after a new kernel is installed
* As sysAdmin, I need to be able to disable the steady-state of all reboots, when Christmas or summer vacations appear on our calendar
* As sysAdmin, I expect that each server will only reboot once, in response to a new kernel
* As sysAdmin, I want the Dev and Staging systems to be rebooted *FIRST*; Prod systems should wait to be rebooted 
* As sysAdmin, I want the Database Replicas to be rebooted before the Primaries
* As sysAdmin, I want the HAproxy Secondaries to be rebooted after the Primaries
* As sysAdmin, I know some applications are Critical, have multiple webservers behind the load-balancer, and should not have both webservers rebooting at the same time. 
* As SysAdmin, it's not a great idea to have all the Prod systems reboot at the same time, or even on the same night. Yet, we want most systems to have the new kernel running ASAP. 
* As sysAdmin, I need to avoid creating a trainwreck or multi-car-pileup. If servers are commanded to reboot, and they go down, but do not come back up, it's important to halt all further reboot operations until a sysAdmin resolves the situation
* As a sysAdmin, I know that v5 hosts westvault, and if we reboot the hypervisor, it will automatically reboot the guest OS
* As a sysAdmin, I don't want to have to provide a lot of "state" to the system.  It should be able to sort Dev-and-Staging systems from Prod automatically, based on their network. But I'll need to represent
* As a sysAdmin, if the server receives a query about a client that it's never seen before, it should look at the "master" status and return that as the answer.
* As a sysAdmin, if a new kernel arrives, I want automation to kick in & start arranging the reboot schedule.  I don't want to have to take any actions, unless there is an exceptional situation arising,  like throwing the master automation switch to *NO!*, before Christmas holidays begin.

# Limiting the Scope
* As sysAdmin, sometimes I need a COLD shutdown of a server in VMWare, to make some virtual-hardware change visible to the guest OS.  I recognize that this system is not capable of interacting with VMWare, so I cannot use it to accomplish that goal.
* As sysAdmin, occasionally, I need to schedule an exceptional reboot on one or more servers.  I won't use this system to accomplish that; I have the skills to automate in a fashion that won't repeat.  Or, maybe this is supported on the Client - touch a file, the system reboots, and removes the file?
* As a sysAdmin, I know that an individual server should not reboot if it's already running the new kernel
* As a sysAdmin, I know that an individual server should not reboot if the new kernel has not been installed

# Security As the #1 Job
* If we deploy a service that is insecure, we've lost. 

# Proposed Solution, viewed from 3000m
* A "client" side wakes up frequently during the day, queries a server whether it should be rebooted, and performs the reboot
* The "server" is a web-service running on "repo", where firewall rules automatically allow connection
* Nagios integration: 
    * Nagios is manually configured with the knowledge of what kernel version "should" be running. 
    * But we could do better - we could write a new plugin that does a better job of recognizing when a new kernel package appears in a repository, and both reconfigures Nagios with the new knowledge, and alerts "the Server" that the reboot cycle should be triggered
    

# Server Features
* As a sysAdmin, I want a single "master switch" that controls all servers at once, eg it's either On or Off, eg for the Christmas Vacation requirement. 
* As a sysAdmin, I know I can refer to Nagios to determine which servers require a reboot.  But, that only works after I receive a fairly random email from a mailing list I've signed up for, and I read it & find out that a new kernel has been released.  Or I'm logged into a system, and realize that the system has a newer kernel ready to install via "yum check-update".  Or, Nagios reports that the system has already rebooted, and isn't running the "correct" kernel (it's running a newer kerne.). 

# Client Features
* It's a crontab, set to wake at 6, 8, noon, 16, 17, 18, 


