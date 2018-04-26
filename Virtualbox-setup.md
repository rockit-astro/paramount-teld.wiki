### Host Machine:

Browse to https://www.virtualbox.org/wiki/Linux_Downloads and then follow the instructions at the bottom to add the repo file to /etc/yum.repos.d/.

```
sudo yum install VirtualBox-5.2 gcc make perl kernel-devel
sudo /sbin/vboxconfig
```

Download windows 7 and enterprise key from https://warwick.ac.uk/services/its/servicessupport/software/microsoft/download/windows.

Create VM, mount iso, install Windows the usual way.

### Windows setup
* Install Windows 7 using ISO and key from the university software website
* Install all windows update

### Configuring telescope:
* Install TheSkySix using ISO and license key.
* Run the USB driver installer, which will then fail because of priviledges.
* Find it in Program files and then manually run as administrator.
* Install ASCOM platform.
* Install the "Ascom2XMount Adapter".
* From the start menu run ASCOM Platform 6 &rarr; Tools &rarr; ASCOM Diagnostics
  * select Tools &rarr; Telescope chooser (use .NET).
  * Select the driver for TheSky then set properties:
    * TheSky v6
    * German Equatorial Mount
    * Can find home + home on connect
    * Can set tracking
    * Mount can be parked
    * DISABLE slew-start delay
    * Use directguide
    * Can get pointing state
  * Go into Telescope &rarr; Server Settings and enable everything for remote connections
  * Need to run TheSkySix at least once as administrator so that it can register COM objects.

  * Scripting API: http://www.bisque.com/scriptTheSkyX/classsky6_r_a_s_c_o_m_tele.html
### Python setup
* Download and install python3.6 (64 bit), enable adding to path.
* Open a cmd prompt and `pip install pypiwin32`.



The following command will dump all com objects to a text file:
```gci HKLM:\Software\Classes -ea 0| ? {$_.PSChildName -match '^\w+\.\w+$' -and (gp "$($_.PSPath)\CLSID" -ea 0)} | ft PSChildName > COM.txt```

Note the readme for controlling the paramount via ascom ```file:///C:/Program%20Files%20(x86)/Common%20Files/ASCOM/Telescope/TheSky%20Controlled%20Telescope%20ASCOM%20Driver.pdf```