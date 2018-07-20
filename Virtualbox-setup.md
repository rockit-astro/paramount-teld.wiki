### Host Machine:

Browse to https://www.virtualbox.org/wiki/Linux_Downloads and then follow the instructions at the bottom to add the repo file to /etc/yum.repos.d/.

```
sudo yum install VirtualBox-5.2 gcc make perl kernel-devel
sudo /sbin/vboxconfig
```

Browse to the virtualbox website and download/install the extension pack for RDP access.
Search the web for instructions on how to set up VM autostart, and TODO update this page.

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
* Find `C:\Program Files\Python36\python.exe` and right click &rarr; send shortcut to desktop. Set the path to the rasa-teld dir and add teld as a start argument.  Drag the shortcut to the start menu Startup Items to automatically run the daemon on login.