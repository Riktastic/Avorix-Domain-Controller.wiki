**Well hello, this guide will help you with setting up your very own Domain Controller.**
**With a Domain Controller users are able to store thier files in a single location and they won't even notice it,**
**install software and printers remotely and configure a security policy to which the users and the computers have to abide.**
**But before we begin there are a few requirements before beginning with this guide:**

### Knowledge requirements
1. Basic knowledge of the Linux command shell. Most of the process is automated but it is required to be able to solve problems.
1. Basic networking knowledge, you will need to know what: 
   1. The difference between a switch and a router is
   1. The difference between a static and a DHCP IP-address is
   1. What a domainname actually is, a domainname is a nickname for an IP-address.
   1. How a computer is able communicate with the Internet.
1. Basic knowledge of creating shares in Windows.
1. Basic knowledge of maintaining an Active Directory Domain, YouTube has lots of free tutorials about this subject.

### Hardware requirements
1. A Raspberry Pi with Raspbian Lite, other computers with a Debian Jessie based operating system might work but these installations are not supported by the developers of this project.
1. A client computer with Windows Vista/Win7/8/8.1/10 or Windows Server 2008/2008 R2/2012/2012 R2.
1. A decent network with Internet access.

[Configuring the Raspberry Pi](https://github.com/RHeijmann/Avorix-Domain-Controller/wiki/Installation:-1.-Configuring-the-Raspberry-Pi)