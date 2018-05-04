### Host Machine:

Browse to https://www.virtualbox.org/wiki/Linux_Downloads and then follow the instructions at the bottom to add the repo file to /etc/yum.repos.d/.

```
sudo yum install VirtualBox-5.2 gcc make perl kernel-devel
sudo /sbin/vboxconfig
```

#### Network adaptor
* In the virtualbox menu select File &rarr; Host Network Manager.
* Press the Create button to create a new Host-only network.
* Configure with the IPv4 address 192.168.250.1
* Disable DHCP server.

### Windows setup
* Create VM and select ISO for installation.
* Install Windows 7 using ISO and key from the university software website https://warwick.ac.uk/services/its/servicessupport/software/microsoft/download/windows.
* Set the product key following the instructions at the bottom of the Warwick software page.
* Install all windows updates.  The first check takes a long time to process.
* Install VirtualBox Guest Additions.
* With the VM shut down configure network Adaptor 2 for the host-only network set up above.  Boot back into windows and give it a static ip 192.168.250.2
* Run `netplwiz` from the start menu run dialog, uncheck "Users must enter a user name and password" then enter the ops password in the dialog that appears after pressing apply.
* Pull up the firewall config and add an inbount rule allowing port 9035 for rasa-teld.

### Configuring telescope:
* Install TheSkySix using ISO and license key.
* Run the USB driver installer, which will then fail because of priviledges.
* Find it in Program files and then manually run as administrator.
* Go into TheSkySix &rarr; Telescope &rarr; Server Settings and enable everything for remote connections
* Need to run TheSkySix at least once as administrator so that it can register COM objects.
* Scripting API: http://www.bisque.com/scriptTheSkyX/classsky6_r_a_s_c_o_m_tele.html

### Other dependencies
* Download and install python3.6 (64 bit), enable adding to path.
* Download and install Notepad++.
* Download and install git for windows - set Notepad++ as the default editor.
* Open a cmd prompt as admin and `pip3 install pypiwin32 Pyro4 astropy`.

### TCS code
* Clone and run `setup.py install` the warwick-observatory-common repo. Need to run cmd as administrator to have permission to install.
* Clone the rasa-teld repo.
* Download the "Non-Sucking Service Manager" from https://nssm.cc/
* Extract the 64 bit executable and run `nssm install rasa-teld` from a cmd prompt.
* Set the Path to `C:\Program Files\Python36\python.exe`
* Set the Startup directory to `C:\Users\ops\rasa-teld`
* Set the arguments to `teld`
* On the Log on tab select "Allow service to interact with desktop" and change account to ops.
* Install service.
* Start the service using `nssm start rasa-teld` (cmd must be run as admin)