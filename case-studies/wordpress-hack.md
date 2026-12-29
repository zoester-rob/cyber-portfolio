# Recovering and Protecting a Hacked Wordpress Site
November 2026

## Context
I was monitoring Google Search Console for a client when I received a notification that 115,000 malicious/spam pages had been added to their Wordpress website. The spam pages were not yet indexed but I knew the site would be penalised if the issue was not resolved quickly. After a quick investigation, I found that the site was unprotected and the hack had been carried out through compromised admin credentials, by multiple threat actors.

## Risks
- Search visibility was at risk including downgrading, site suspension, a warning being shown to users.
- The domain could be blacklisted, affecting email deliverability.
- User trust could be damaged.
- Data breach and legal risk: the attacker could read the database, including customer details and form submissions. Under UK GDPR that can be a reportable breach (to the ICO within 72 hours if it's likely to put people at risk), with possible liability.
- Costs of cleanup.
- A second site owned by the business was at risk of also being hacked if left unprotected.

## Approach
At the time, I did not feel I had sufficient Wordpress skills to tackle the clean-up myself and so I enlisted the help of a skilled WP developer. I completed the investigation so that I could provide the full scope of work required:
1. Take the site offline.
2. Find and remove the malicious code.
3. Update the theme file.
4. Update all out of date plugins.
5. Test the site and ensure it retains the original look and feel plus functions.
While they worked on these elements I continued as follows:
6. Instructed the client to change all passwords immediately.
7. Enforced two-factor authentication.
8. Installed Wordfence; found the hackers and blocked them.
9. Used Wordfence to provide additional details to the dev.
10. Installed Wordfence on the second site and updated plugins and theme.
11. Added 2FA to domain host and changed passwords.
Once all the work was completed, I requested removal of all the malicious pages from Google. I then rebuilt the site from scratch on Squarespace and retired the old sites. 

## Frameworks
- NIST CSF 2.0: Identify, Protect -	Scoped the affected and at-risk sites; two-factor authentication, password changes, updates.
- NIST CSF 2.0: Detect, Respond, Recover - Search Console alert and investigation; took the site offline, removed code, blocked attackers; tested and rebuilt.
- Cyber Essentials controls	- User access control, security update management, malware protection.
- OWASP Top 10:2025	- Authentication failures; software supply chain failures.
- UK GDPR, Articles 32 and 33	- Security of processing; assessing whether a breach must be reported to the ICO.
  
## Outcome
1. Site: Site cleaned and restored with original look and feel and functions intact within a week.
2. Search: The spam pages did not get indexed and no more warnings were issued; there was no ranking loss.
3. Data: No evidence of access to user data other than the owner's admin password; no requirement to report to ICO.
4. Second site: Though the second site was also very out of date, it had not been attacked and using Wordfence secured it.
5. Long term: Rebuilt on Squarespace and retired the old sites, removing the need to maintain WordPress and its plugins.

## Learning
- Prevention is cheaper than recovery. Two-factor authentication, regular updates and a security plugin should be in place before there is a problem.
- Monitoring matters. Search Console alerted me before the spam pages were indexed.
- I can lead a response without doing every task. Knowing my limits, scoping the work and bringing in a specialist let containment and clean-up run in parallel.
- Next time: take a copy of the site and logs before anything is changed, confirm how the credentials were obtained, reset all active sessions and security keys, and record a timeline and breach decision as I go.

## Artifacts
[Wordpress Hardening Checklist](https://docs.google.com/document/d/e/2PACX-1vSJ8tHr3WiqvI-IiEYiLY0pdcC5EPRkWZ54LFD6TIHDUpofYv763UmG9UBPt3kx5RDJCLI9_4uDCxZ7/pub)
I created this based on my experience with this website.
