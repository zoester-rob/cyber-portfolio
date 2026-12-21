# Creating An Outage And Incident Policy For A Small Business
*December 2026*

## Context
The client, a UK-based recruitment agency, relied on a very large cloud-based applicant tracking system (ATS) to conduct their business which, in an outage or attack, would severely impact business continuity and revenue.

## Risk
As the ATS is maintained by a third party, should their systems be affected, the client would have no ability to continue business for as long as the system was down. Any back-up however, must secure and protect the SPII contained within the data.

## Approach
- I began by asking the core users of the database about how they used it and what elements would be essential in the event of an outage in order to ensure data minimisation.
- The core message was that access to almost all of the data was essential and should be no older than one hour.
- I then worked with claude.ai to design a scripted, scheduled back-up system using Apps Script in Google Sheets which firstly backed-up the entire database, then refreshes key information hourly and more detailed information nightly. In the event of an outage, the business would be at most an hour behind.
- I tested the back-up several times before deploying to ensure confidentiality, integrity and availability.
- To maintain data security, the back-up is located within a locked shared drive with device and access management strictly enforced and alerts set up in case of suspicious activity.
- The API key is stored in Script Properties not within the code, with read-only permissions.
- To make this workable, I wrote a policy and process; created an incident reporting channel and workflow on Slack; and created a staff training tool on Typeform.
- I decided against desktop sync or CSV copies, so personal data doesn't spread to other devices. I use device management and alerts rather than context-aware access so that we could avoid blocking staff phones.
- The backup follows the organisation's two-year retention policy.
- Extension: a copy outside Google Workspace. Working with Claude I created and executed a daily snapshot on Google Cloud Storage. Code: a Python job using requests and google-cloud-storage, packaged with Docker and built by Cloud Build into Artifact Registry.

## Frameworks
1. UK GDPR	Art. 5(1)(f) security of personal data, Art. 32 security of processing, Arts. 33–34 breach notification (72 hours)
2. UK GDPR Art. 5(1)(e) storage limitation
3. NIST Cybersecurity Framework 2.0	Respond and Recover functions; Govern for the policy and training
4. NIST SP 800-61 Rev. 3	Incident response guidance (preparation, detection, response, lessons learned)
5. ISO/IEC 27001:2022 Annex A	5.24–5.27 incident management, 5.23 cloud services, 5.30 ICT readiness for business continuity, 8.13 information backup, 6.3 awareness training, 5.15 (access control), 8.5 (secure authentication)
6. ISO 22301	Business continuity management
7. NCSC Small Business Guide Backups and incident response

## Outcome
The directors approved the policy and training with no changes and all staff completed their training by the deadline. One member of staff did not achieve the pass mark but, despite prompting, did not retake the test. I followed up with an email covering the points they had missed.

## Learning
During the creation of the back-up, I mistakenly provided a secret key to Claude which I then immediately rotated. This is reflected in the final policy.
When setting up the Google Cloud backup, I neglected to use the naming convention that Claude had specified in the code which caused the first run to fail. I diagnosed the issue and corrected.

## Artifacts
[Slack screenshots](https://docs.google.com/document/d/1yx1RRuisyblzfKt0owPw13WrKlK4z0L1tvK7pxWvwI8/edit?usp=sharing)
