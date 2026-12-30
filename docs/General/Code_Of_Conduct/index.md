# BHK Lab Code of Conduct

Everyone in BHK lab agrees to work safely, honestly and respectfully, and to protect the data and systems we are trusted with. This code sets the shared standard; it adds to, and never replaces, UHN policies, research ethics board (REB) approvals, data sharing agreements and the law.

It applies to:

- Everyone who works in or with the lab: the principal investigator (PI), staff, postdocs, graduate and undergraduate students, visiting researchers, volunteers and contractors

- Every setting: on site, remote, at conferences, in shared online spaces (chat, code repositories, video calls) and on social media when speaking about lab work

- Every system: lab and personal devices used for lab work, institutional accounts, cloud environments, high-performance computing (HPC) clusters and third-party tools

Where this code and an institutional policy differ, check with Benjamin or lab admins first.

## Research integrity and reproducibility

Our results must be honest, traceable and reproducible by someone outside the lab. Fabrication, falsification and plagiarism are serious misconduct and will be reported under UHN’s research integrity policy.

- Record what you did as you do it: analysis decisions, parameters, software versions and data versions

- Keep all code for published or shared results under version control, with a README that explains how to rerun it

- Report negative, null and inconvenient results; never drop samples, outliers or analyses without a documented reason

- Do not selectively re-run analyses until a result becomes significant; pre-specify the analysis plan where practical

- Cite the data, software and ideas of others, including public datasets and packages

- Declare conflicts of interest to the PI and in publications

- Disclose any use of generative AI in writing, code or analysis as the journal, funder or institution requires, and verify AI output before relying on it

- Raise an error as soon as you find it, including in your own published work; honest mistakes are corrected, not punished.

## Data management, privacy and research ethics

Patient and participant data are used only as approved, only by approved people, and only in approved places. Every dataset’s REB approval, consent terms and data sharing or data use agreement set the limits; when in doubt, ask the PI or the DataRaven team lead before you act.

Data classes used in the lab:


| Class        | Examples                                                                                                  | Where it may live                                                                                     | Sharing                                               |
| ------------ | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Restricted   | Identifiable health records, personal health information, controlled-access genomic data, linkage keys    | Approved institutional storage or HPC project space only; never on laptops, USB drives or personal cloud | Named, approved people only; never outside the agreement |
| Confidential | De-identified patient data, unpublished results, grant drafts, partner data under agreement               | Institutional storage, approved cloud and lab repositories set to private                             | Lab members and named collaborators                   |
| Internal     | Lab code, protocols, meeting notes                                                                        | Lab repositories and shared drives                                                                    | Lab members; public once approved                     |
| Public       | Published datasets, released code, papers                                                                 | Anywhere                                                                                              | Open, with licence and citation                       |

Rules for all lab members:

- Complete required training before you touch data: [Institution] privacy training, research ethics training (for example TCPS 2 CORE in Canada) and any dataset-specific training

- Never try to re-identify a person, or link datasets in a way not approved

- Use the minimum data needed; work on de-identified data wherever possible

- Keep a data inventory entry for each dataset you bring in: source, agreement, approval number, location, owner, retention date

- Delete or return data when the agreement or project ends, and record that you did

- Never paste restricted or confidential data into email, chat, issue trackers, public notebooks or external AI tools

- Follow applicable privacy law and policy, for example Ontario’s Personal Health Information Protection Act (PHIPA), and any foreign rules attached to the data, such as GDPR or HIPAA

## Digital security

Every lab member is responsible for the security of the accounts, devices, code and data they use. A single leaked password, token or laptop can expose patient data and end a data agreement for the whole lab, so these rules are mandatory.

### Accounts and passwords

- Use multi-factor authentication (MFA) on every account that offers it: institutional, email, GitHub, cloud consoles, HPC and data portals

- Use a password manager and a unique, long password (or passphrase) for every account

- Never share accounts, passwords, MFA codes or SSH keys, even with lab members; request your own access instead

- Protect SSH keys with a passphrase, and never copy private keys between machines or into repositories

- Report and change any password you think may be exposed, straight away

- DO NOT SAVE passwords shared via 1Password. 

### Devices

- Turn on full-disk encryption, a screen lock of 5 minutes or less, and automatic operating system and software updates

- Run institution-approved endpoint protection on devices used for lab work

- Lock your screen whenever you step away, including in the lab

- Personal devices may hold internal or public data only, unless [Institution] has enrolled and approved them

- Do not leave laptops or drives unattended in cars, conference venues or public places

- Report a lost or stolen device to IT and the PI within 24 hours

### Code, secrets and repositories

- Never commit secrets (passwords, API keys, tokens, database credentials, cloud keys) to any repository, public or private; keep them in environment variables or a secrets manager, and add those files to .gitignore

- If a secret is committed, treat it as leaked: revoke and rotate it first, then clean the history and report it

- Never commit data files with restricted or confidential data, including in test fixtures, notebooks’ saved outputs, logs or screenshots

- Keep repositories private by default; make one public only with the PI’s approval, after a check for data and secrets

- Give access to lab repositories and cloud projects only as needed, and remove it when someone leaves (via offboarding)

### Cloud, HPC and storage

- Use only institution-approved cloud accounts and services for lab data; no personal Dropbox, Google Drive, WeTransfer or similar for confidential or restricted data

- Never make storage buckets, shared folders or notebooks public by default; check sharing settings before you send a link

- Follow [HPC usage policies](docs/software_development/Remote_Development/High_Performance_Computing_for_Health); do not run jobs on login nodes or share allocations without approval

- Read BHK lab's Cloud Policy in teh internal drive. Shut down unused cloud resources and keep cost alerts on

- Back up irreplaceable work to approved storage, and test that you can restore it

### Communication and phishing

- MUST COMPLETE - UHN mandated cyber security training

- Be skeptical of unexpected links, attachments, login prompts, MFA requests and urgent requests for money, gift cards or data, even if they appear to come from fake UHN domains, the PI or a colleague

### AI and external tools

- Use only AI tools and external services that UHN has approved for the classes of data listed in the table above

- Never put restricted or confidential data, unpubli

- Check AI-generated code for security flaws and leaked secrets before you run or commit it. We highly recommend a human code review.

- Do not install browser extensions, plugins or AI agents that can read your email, files or repositories without approval from the PI or UHN Digital

### What to do when incidents happen

Report any suspected security or privacy incident at once, ideally within 1 hour, to the PI, UHN IT security/Digital. Incidents include a lost device, hacking, a leaked secret, a misdirected email with data, unexpected public access, malware or a suspicious login. Do not try to investigate or hide it yourself; early reports limit harm, and good-faith reports are never punished.

### Onboarding and offboarding

- New members: complete security and privacy training, set up MFA and encryption, and confirm with the lab manager before first data access

- Departing members: return devices, transfer code and data to the lab, delete lab data from personal devices, and have all access removed on or before the last day

## Collaboration, communication and credit

We agree on roles and credit early, write them down, and revisit them as projects change.

- Discuss authorship order and contributions at the start of each project and again before submission; follow the ICMJE criteria and record contributions using CRediT roles

- Credit everyone who contributed, including technical staff, students and data contributors, in authorship or acknowledgements

- Agree with external collaborators, in writing, who owns the data and code, who may publish what, and when

- Do not share unpublished lab results, code or data outside the lab, including in talks, posters, preprints or social media, without PI approval

- Use the lab’s agreed channels: Slack for day-to-day work, institutional email for formal or external matters, and lab repositories for code review

- Reply to lab messages within a reasonable time during working hours; update Slack status when you will be away

- Leave work in a state others can pick up: documented code, shared notes and clear file names

- Speak publicly on behalf of the lab or UHN only with approval; make clear when views are your own

## Wellbeing and working hours

- Sustainable work produces better science. No one is expected to work evenings, weekends or holidays as a matter of routine.

- Messages sent outside working hours do not need a reply until the next working day, unless agreed in advance for a deadline

- Take your vacation; plan it with the PI and hand over urgent work before you go

- Raise workload, health or personal concerns early with the PI or another trusted person; accommodations are arranged through UHN’s process and kept confidential

- Mentors meet trainees regularly, set clear expectations and support career goals beyond the lab

- Know where to get help: UHN’s employee and student assistance programs and mental health services