https://portswigger.net/web-security/cross-site-scripting

XSS: Cross-site scripting
* "web security vulnerability that allows an attacker to compromise the interactions that users have with a vulnerable application"
  * basically the attacker can mosey around the web app with the same privileges as the compromised user

XSS works by making the web site return malicious JavaScript to users

Types of XSS attacks
* reflected XSS: script comes from current HTTP request
  * the script executes in the user's browser
* stored XSS: script comes from website database
* DOM-based XSS: vulnerability is client-side code, not server-side code