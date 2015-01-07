## Checklist

### Production-Ready necessities

* Setup NodeBB and start developing plugins for all functionality.

* Better Landing Page for demo

* Product manager emails sent out when codes are low for the products they manage... ability for them to easily add the codes on the app themselves so Sean doesn't have to?

* Ability to add/delete/manage existing products.

* Figure out DNS Situation for server // Most likely just an email to IT asking them what's needed to take it live. Not necessary until app is complete and approved for replacement.

* Review / Research Firewall / security settings on server // Most likely an email to IT asking if windows authentication is applied to the directory or to the app. Not necessary until app is complete and approved for replacement. Worst case scenario is we have separate user accounts from SSO, and then a whitelist.

* Finish Backend functionality

    - SQL or different Database?
        + LevelDB?
    - Used Codes Database / functionality

* Test Cross-Browser
    - Firefox
    - Chrome
    - Safari
	- IE 8
    - IE 9
    - IE 10
    - IE 11

* Beta Session
	- Have frequent users test out the demo for feedback/suggestions before we submit to Sean. This will allow us to have the ideas from everyone who uses it incorporated BEFORE management gets their input.

* Stress Test
    - What's the absolute maximum number of codes we'll ever see in the database? Put 20K codes in each product and see how app functions
	

### Additional planned features

* History / Backbutton usage

* Cursor focus solely on input box on homepage and filters on secondary search option

* Search results traversable with keyboard
     - Tab key used here or to change views?

* Views changable with keyboard
    - Tab key Used here or to traverse search results?

* Different copy-pastable formats of received Code

* Display number of codes remaining on each product view/panel

* Authentication ?

* Write / Automate Tests

* Second search option (show all products, remove by filter with categories i.e. "dummies," "Higher Ed," etc

* Usage monitoring? ( functions that send simple data to record things like how many times the home page search was used vs the second search option)

* Replace Ampersand View with Famo.us / write Amerpsand-Famous-VIew

* "Report Issue" option 

* Recycled Codes


### Forums

* Protected forums and pages for certain access levels, like managers.
* Forums are not separated by groups, but certain groups may have their own protected forums for sensitive discussion, such as T2.
* Forums can be monitored by any approved supervisor of any department.
* Custom knowledge base with product information.
* Custom scheduling app.
* Custom reg code generator.
* Custom support stats.
* Custom admin interface.
* Statistics and logs for all activities to ensure users are being professional.
* API integration for sandboxing.
* Accessible anywhere, without an SSO login. Requires a pre-approved user account which is verified with your Wiley email.
* Emails are encrypted when stored, and names are first name + last initial to prevent potentially damaging information being leaked.
* Sensitive data is stored separately from the app, and is requested by the app only for verified users. You can't go in and get a registration code without first logging into an approved account.
* Passwords should not be set to a specific length.
* Portal integration?
* Encrypt and backup database frequently to prevent data loss.
* Document necessary development and management information in case of job loss.
* Special login url causes the primary LP page to redirect to another site. You must enter the correct URL to log in.
* No Robots.