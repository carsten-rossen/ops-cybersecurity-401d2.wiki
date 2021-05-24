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

What XSS is used for:
* impersonating victim user
* carrying out actions permitted under the victims privileges
* reading user-accessible data
* capturing user's login credentials
* performing virtual defacement of web site
* infecting trojan functionality into the web site

You can find vulnerabilities in your web site by using Burp Suite's web vulnerability scanner.

CSP: Content security policy

How to prevent XSS attacks:
* filter input on arrival
* encode data on input
* use appropriate response headers
* content security policy

XSS vulnerabilities are very common, but XSS attacks are less common.
CSRF is different: it involves performing actions that the user does not intend to.
SQL injection: server-side vulnerability that targets the apps database.