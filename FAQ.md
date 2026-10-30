**English** · [Italiano](Domande-frequenti)

# FAQ

**Is BUSMASTER-NG free?**
Yes. Like BUSMASTER it is released under the GNU LGPL v3 or later, also for commercial use.

**Is it an official ETAS or Bosch product?**
No. It is an independent community fork; ETAS and Bosch are the authors of the original BUSMASTER.

**Is there an installer?**
Yes, from 3.4.2: `BUSMASTER-NG_<version>_setup.exe`, which also adds the runtimes that are missing. If you prefer
no setup, every release also has two portable zips (Windows 10 / 11 and Windows 7). See [Installation](Installation).

**Does it work on Windows 7?**
Yes, on Windows 7 SP1. Since 3.4.1 it starts on a clean Windows 7 PC and the *Simulation* driver works; the
other functions and the interface drivers are not tested there yet. Reports are welcome.

**Does it support CAN FD?**
On the bus, yes, with interfaces that support it: frames up to 64 bytes are sent and received and shown as bytes.
Databases cannot describe CAN FD messages yet, so their signals are not decoded.

**Why is my float signal shown as a big integer?**
The database engine inherited from BUSMASTER does not decode IEEE float signals. See
[Databases and DBC](Databases-and-DBC#limits).

**Can I load a DBC without converting it?**
Yes: *CAN → Load DBC*. It converts the DBC in the background and associates the result.

**Can I use my BUSMASTER 3.2.2 configurations?**
Yes, they open unchanged. See [Coming from the original BUSMASTER](Coming-from-the-original-BUSMASTER).

**Is the Japanese interface available?**
The Japanese resources of the original project are still included but are not maintained.

**How can I help?**
Report bugs, test with your hardware (especially Windows 7 and the less common interfaces), or send fixes:
see [CONTRIBUTING](https://github.com/teoCLMR/busmaster-ng/blob/master/CONTRIBUTING.md).
