# Certifier Framework for Confidential Computing - Intern Project

We propose to host an intern for work related to Confidential Computing. The mentors will be John Manferdelli and Paul England of Datica Research.

## Project and Background

Confidential computing has focused largely on server side functionality including AMD SE SMP, Intel TDX and Intel SGX.  The Certifier Framework for Confidential Computing has greatly simplified building, deploying and managing Confidential Computing-enabled Confidential computing application development.  However, many important use cases  for Confidential Computing require client side support. 

At VMware, the Certifier Framework for Confidential Computing prototyped applications (including data collection and key management) with client-side support on RISC-V and ARM platforms.  However, these platforms are not widely available.

At Datica, we propose to enable client side confidential computing as soon as possible.  To further this, we will add client side support in the Certifier for Android applications using Android play integrity [[1]](https://developer.android.com/google/play/integrity) and on Raspberry Pi’s platforms using OTP support [[2]](https://github.com/raspberrypi/rp2350_hacking_challenge) based on DICE.

To this end, it would be helpful to have one or more “Client Applications” that are useful right out of the box and, as with other Certifier framework sample applications, serve as examples.

The two initial applications we would have an intern implement are:

1. A secure messaging app (between two CC platforms); and,
2. A secure vault for keys and personal data that can be employed by client side programs not specifically CC enabled.

Each of these projects would take about three to four weeks and greatly help drive client side support and would benefit by having expert mentoring by investigators with deep knowledge of all these technologies.  The intern could also help with Certifier support for these platforms.

As there is increasing support on ARM, RISC-V and even AMD based clients for “native” Confidential Computing these applications will become widely useful and, in fact, we also plan to support “embedded controllers” using DICE [[3]](https://trustedcomputinggroup.org/what-is-a-device-identifier-composition-engine-dice/) to enable secure edge systems.

----
## References

1. Googele [Play integrity and signing services](https://developer.android.com/google/play/integrity)
1. GitHub [Rasberry Pi's Hacking Challenge](https://github.com/raspberrypi/rp2350_hacking_challenge)
1. Dice: [What is a Device Identifier Composition Engine](https://trustedcomputinggroup.org/what-is-a-device-identifier-composition-engine-dice/)


## Appendix

### Updates from John, on potential work in this area:

My cohorts at Datica and I have identified a way to use "play integrity" on Android to implement CC on Android.  So we'll do a port to that.   

If we get an intern, we'll have them write a secure messaging application which can use the Play integrity mechanism so we can get people using the CF on Android. 

I'm still *VERY* interested in supporting other client platforms but I haven't heard from the RISC-V or Samsung people.   I've bought a couple of Raspberry Pi-5's, which are great ($150 for Mac-like performance, 16GB main memory and 500GB NVRAM disks available) so I might look at a Trust Zone host.  However, I really want the native ARM-VM support if possible, so let me know if you hear anything.  WE could also consider nitro and network cards.

----
P.S. (From John)  Here's a picture of the pi-5 I just bough ($150) to do the work mentioned in the proposal.  It's pretty fast and very quiet.


![CFCC-Intern-PI-photo](https://github.com/user-attachments/assets/bd64e70d-69f7-4b16-b71b-d2aa9cd7cf26)