# Creating An Outage And Incident Policy For A Small Business
*December 2026*

## Context
The client, a UK-based recruitment agency, relied on a very large cloud-based applicant tracking system (ATS) to conduct their business which, in an outage or attack, would severely impact business continuity and revenue.

## Risk
As the ATS is maintained by a third party, should their systems be affected, the client would have no ability to continue business for as long as the system was down. Any back-up however, must secure and protect the SPII contained within the data.

## Approach
- I began by asking the core users of the database about how they used it and what elements would be essential in the event of an outage in order to ensure data minimisation.
- I then worked with claude.ai to design a back-up system using a connector with Google Sheets which firstly backed-up the entire database, then refreshes key information hourly and more detailed information nightly. In the event of an outage, the business would be at most an hour behind.
- I tested the back-up several times before deploying.
- To maintain data security, the back-up is located within a locked shared drive with device and access management strictly enforced and alerts set up in case of suspicious activity.
- To make this workable, I wrote a policy and process; created an incident reporting channel and workflow on Slack; and created a staff training tool on Typeform.

## Frameworks
1. UK GDPR	Art. 5(1)(f) security of personal data, Art. 32 security of processing, Arts. 33–34 breach notification (72 hours)
2. NIST Cybersecurity Framework 2.0	Respond and Recover functions; Govern for the policy and training
3. NIST SP 800-61 Rev. 3	Incident response guidance (preparation, detection, response, lessons learned)
4. ISO/IEC 27001:2022 Annex A	5.24–5.27 incident management, 5.23 cloud services, 5.30 ICT readiness for business continuity, 8.13 information backup, 6.3 awareness training
5. ISO 22301	Business continuity management
6. NCSC Small Business Guide Backups and incident response

## Outcome
The directors approved the policy and training with no changes and all staff completed their training by the deadline. One member of staff did not achieve the pass mark but, despite prompting, did not retake the test. I followed up with an email covering the points they had missed.

## Learning
During the creation of the back-up, I mistakenly provided a secret key to Claude which I then immediately rotated. This is reflected in the final policy.

## Artifacts
[Anon AI Policy](link)
[Incident flow-chart](link)
[Slack screenshots]
[Quiz screenshots]
