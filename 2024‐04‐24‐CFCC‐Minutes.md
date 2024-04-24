## Certifier Framework Monthly Meeting

**Date**: Wed, Apr, 24, 2024,                **Time**: 6-7am PST

## Attendees
- Community: Chris Ramming, John Manferdelli, Aditya Gurajada
- Broadcom: Ye Li, Radoslav Gerganov, Sung Lee
- Samsung: Bokdeuk-Jeong, Jinbum Park
- Others: None

## Agenda

1. Meeting organizational details, logistics, date/time. Calendar notification to all attendees?
   - Wake-up call to attendees from PT time zone?

1. Extending invite to Keystone team members? Anyone else ...?

2. Discuss Meeting minutes: In Git repo [here](), or in Shared Google folder, here (off LinuxFoundation -> [Certifier Framework](https://drive.google.com/drive/folders/1AMT7A9HJ3bAn22QBIAnrs-5WRtvOISw-) shared folder)

   Resolution: Agreed to archive minutes in github. Jinbum suggested to use Gh-Wiki. Agreed.

1. Git push access to login `gapisback`. Rado faced same issue with `rgerganov` GH login-ID. Ye? Chris?
   - How about access to new repo for Samsung colleagues?
   - Aditya unable to assign open issues to `gapisback` login. Others?
   - **Resolved:** Ye Li fixed this by adding `gapisback` as contributor to repo.

1. Purging [?] references to `VMware` name in various places in repo. (E.g. [Security overview](https://github.com/ccc-certifier-framework/certifier-framework-for-confidential-computing/security), Update docs to update references to https://github.com/vmware-research etc....)

  - **Resolution:** Agreed to replace reference to `VMware` where applicable to move to new location of this repo.

1. Who wants to participate in the [CCC-Summit 2024] (https://confidentialcomputing.io/event/confidential-computing-summit-2024/) (5th/6th June). Nominations to request 'free passes' for our reps.
    - Is anyone planning to attend? Submit a talk at this summit? John?
 
1. Who's working on what, affecting the repo? See updates below.

1. Future enhancements to Certifier Framework ?
1. Queue cleanup. Repo cleanup. Fixing bugs ... Availability of reviewers - John, Ye, others?

1. Scrubbing and sanitizing [open issues](https://github.com/ccc-certifier-framework/certifier-framework-for-confidential-computing/issues) list.

   - **Resolution:** Some background effort to scrub the open-issues queue and resolve issues is desirable.

## Action Items

1. (aditya) Code-cleanup, ... references to `VMware` etc ...
2. (adtya) Clean-up issue #240 install instructions
3. (aditya) Inform Keystone team about monthly meetings: Dayeol, Evgeny, Kubi ...
4. (aditya) ~Investigate opening Wiki to maintain meeting notes~. Completed.
5. CCC- ~Talk to Ben Sternthal repo owner for admin issues.~ Resolved.
6. (aditya) will chase down open issues, queue cleanup etc.


## Minutes \& Status Updates

1. **Round-table:** All members presented their objective and what they wish to get out of this recurring meeting.
   Overall, there was general consensus that we should continue this collaborative communication to
   keep interest and progress alive on the certifier Framework project.

1. (John) Objective is to continue to push forward on Certifier Framework and get more people to use it.

   - (Chris) Interested to fix privacy / security problems in CC. CFCC is the glue to
     enable this. Sees this project immensely important to works that CCC is doing.

     - Govt would like to see all CCC efforts successful and CFCC enables that.
     - We need community involvement and raise attention. Get companies, other govt agencies
     and univ students / faculties to get more inolved.

     - Make this meeting locus of energy to spearhead CCC and CFCC.

1. (Samsung) - Keep the interaction w/ CFCC and keep the project going forward.
   Interested to discuss what new interfaces we need to add and extend support for Islet platform.

    - (Chris): We need to leverage Samsung's expertise on edge deployments of CC.

    - (Bokdeuk): H/w not out there, yet. Still working on simulator. 
    - Another collaboration w/Univ Korea Advanced Institute of Science & Technology [KAIST](https://www.kaist.ac.kr/en/), Daejeon. 

       They are using Unikernel called [OSV](http://osv.io/): OSv is the [open-source](https://osv.io/frequently-asked-questions) 
       [versatile](https://www.mikelangelo-project.eu/technology/universal-unikernel-osv/) modular unikernel designed to run 
       [unmodified Linux applications](https://github.com/cloudius-systems/osv/wiki/OSv-Linux-ABI-Compatibility)
       securely on micro-VMs in the cloud

       Using CFCC on this Unikernel. They will submit a paper when this is ready.

    - Exploring more use-cases on user-devices:
        - On-device AI - may use Certifier Framework
        - Gaming scenario

    - Implementing Sealing key service support in Islet. Need to discuss this.
      Linux-SIG in CCC provides interface at Linux OS-level.

1. Bokdeuk and John talked about some Linux support and integration with CFCC. Bokdeuk to open a discussion
   post when more info is available.

1. (Jinbum) Working on Islet - Privacy preserving framework leveraging ARM-CCA. Thinking about
    more scenarios where privacy matters a lot. Also working on another research project, and
    will share when more progress is done.


1. (Rado) Support for NVidia H100 is in the works ... need h/w access.

1. (Ye) Keep up with CFCC and intends to continue features related to ESX / VSphere and CC.
   Currently looking at improving SEV-support, and would like to keep up with CCC meeting. So this
   forum will be a good place to share / get info. Updates like the one from Samsung reg.
   Linux interfaces are interesting; would like to keep up with these kinds of CCC follow-up
   efforts.

1. (Rado) Similar situation as Ye. Would like to follow and contribute to dev as CFCC.

1. (John) Almost done implementing the NIST quantum safe finalists (dilithium, kyber) to see what effect they will have on The Certifier framework
   - Discuss use-case & application:

1. John gave a talk at the National Academy of Science on the certifier. Some interest from Salesforce & DoE

1. John shared these links to videos from his recent travels / meetings:
    - [Spring 2024 Meeting of the Forum on Cyber Resilience](https://vimeo.com/event/4222962)
    - [Workshop on Enabling a Resilient US Microelectronics Ecosystem](https://vimeo.com/event/4222944)

1. FYI: [PET Webinar: Enabling A Greater Data Economy Through Confidential Computing](https://confidentialcomputing.io/event/pet-webinar-enabling-a-greater-data-economy-through-confidential-computing/),
    May 15 @ 8:00 am - 9:00 am

1. Chris: Attending CCC and Govt affairs meeting. Create white paper reg cryptographic techniques
   and relationship to CCC. Create joint WP between CCC and the [Multi-Party Computing[(https://www.mpcalliance.org/) alliance.
   MPC alliance is focussed on "Powering secure computation, together".