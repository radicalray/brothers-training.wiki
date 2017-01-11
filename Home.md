## Welcome to the brothers-training wiki!

Here are some non-obvious notes about the site:

### Setup Super Admin
To create a super admin that can see across localities, set member's locality to ```Admin``` in the database.

## Debugging authentication/sessions
### Account lockdown
If you try too many times logging into your account with an incorrect password (i.e. during development), your account will be locked down. Clear your login_attempts table so you can login again.

### Login redirects break on blank page
Login redirects will break when you put ```print``` or ```echo``` statements in authentication functions to debug or add extra spaces/text outside of any ```<?php ?>``` tags. Your error logs will complain header has already been sent before you can try to set it to another ```Location```

### Changing the year
The year variable is stored in ```navigation.php``` as ```$year```, update to propagate throughout the site.

### Update localities list in dropdowns
Edit ```includes/localities.txt``` in the format: ```value|name```, for example:
```
Cambridge, MA|Cambridge, MA
Boston, MA|Boston, MA
```