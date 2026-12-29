# **WordPress Hardening Checklist**

Site: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_     Checked by: \_\_\_\_\_\_\_\_\_\_\_\_\_\_     Date: \_\_\_\_\_\_\_\_\_\_

# 

# **Accounts and access**

- [ ] Use a unique, strong password for every admin, hosting, database and SFTP account, stored in a password manager.  
- [ ] Turn on two-factor authentication for all admin and hosting accounts.  
- [ ] Remove unused accounts and give each user the lowest role they need.  
- [ ] Limit failed login attempts.

# **Updates, themes and plugins**

- [ ] Update WordPress core, themes, plugins and PHP, and turn on automatic updates where safe.  
- [ ] Delete unused and unsupported themes and plugins.  
- [ ] Install themes and plugins only from trusted sources.

# **Configuration**

- [ ] Force HTTPS across the whole site.  
- [ ] Disable file editing in the dashboard (DISALLOW\_FILE\_EDIT).  
- [ ] Disable XML-RPC if nothing relies on it.  
- [ ] Install a security plugin with a firewall and malware scanning, such as Wordfence.

# **Backups**

- [ ] Schedule automatic backups of files and database.  
- [ ] Keep a copy off the web server.  
- [ ] Test that a backup can be restored.

# **Monitoring**

- [ ] Verify the site in Google Search Console and check email alerts reach someone.  
- [ ] Turn on security plugin alerts.  
- [ ] Review users, plugins and scan results monthly.

# **If the site is hacked**

- [ ] Take a copy of the site and logs before changing anything.  
- [ ] Take the site offline or into maintenance mode.  
- [ ] Remove malicious code and backdoors, or restore a known clean backup.  
- [ ] Update everything, then reset all passwords, sessions and security keys (salts).  
- [ ] Check for unknown admin users, files and scheduled tasks.  
- [ ] Assess whether personal data was affected, record the decision, and report to the ICO within 72 hours if required.  
- [ ] Check Search Console, request a review if flagged, and make sure spam URLs return 404 or 410\.  
- [ ] Keep an incident timeline and note lessons learned.

AI label: created from a case study owned by [Zoë Robinson](https://www.linkedin.com/in/zoe-robinson-marketing) with assistance from claude.ai

---
© 2026 Zoë Robinson. 
[WordPress Hardening Checklist](https://github.com/zoester-rob/cyber-portfolio/blob/8236deef862de0853320b0cbc261e45b83b78995/tools/wordpress-hardening-checklist.md) © 2026 by [Zoë Robinson](https://github.com/zoester-rob) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) <img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="CC" width="16"> <img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="BY" width="16">

You're welcome to use, share and adapt this checklist with credit.
Suggestions are welcome: open an issue or a pull request.
