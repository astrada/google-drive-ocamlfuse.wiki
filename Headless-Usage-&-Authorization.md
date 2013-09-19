Temporary note:  This page is a work in progress!  I started it but will not be able to get back to it for a few days.  I saw that Alessandro posted a link to the page... just so readers are aware this is really the beginnings of a first draft! 


In the basic procedure described in [[Usage]], you need a web browser for the authorization step.  On a headless server without a GUI interface or a web browser, you can get it to work by using a web browser on a separate computer, and pasting the results into the `~/.gdfuse/default/config` file (or `~/.gdfuse/label/config` if you use labels) of your headless server.
 
Caveat: I do not know whether this is the "optimal" way to do this.  I was in a pinch, and this approach worked.  At first, I had a difficult time getting it to work, but Alessandro responded immediately with help, and we got it to work.   These are the steps I followed, and of course, please edit this page if you have tips or a better approach.   

(I used the "Alternate Authorization Mode"  although the Standard Authorization mode using the GAE (Google App Engine) service may work too.)

1. Install normally as per the [[Installation]] page
1. In the computer with the web browser, create an OAuth2 application and credentials.
   These steps are similar to those described in the "Alternate Authorization Mode" section in [[Authorization]], 
   1. Create a project: https://code.google.com/apis/console/   
   1. Select services:  https://code.google.com/apis/console/?pli=1#:services
      Choose service "Drive API"
   1. Click on "API Access" in the left hand pane.
   1. Click on the button "Create an OAuth 2.0 Client ID …"
       1. Choose any product name, e.g "My OCAMLDrive".   Leave the rest of the fields blank
       1. Next pg:  Client ID Settings:  
            Application Type:  "Installed Application"
            Installed Application Type:  "Other"
       1. Click "Create Client ID"

   You will get a Client ID, a Client Secret, and a Redirect URIs.  The latter should be  "urn:ietf:wg:oauth:2.0:oob".   I also had another Redirect URI,"http://localhost", which I ignored.

Note also on this page a button for "Reset client secret…", which you shouldn't need to use, but I ended up using because I took too long to do these steps and the authorization code timed out.




   has button "Create an OAuth 2.0 Client ID …"

1. Authorization
   The first time, run `google-drive-ocamlfuse` without parameters or with the `-label` parameter.
   I used labels because I plan on using multiple accounts.  In this document, I use the label "me".

          $ google-drive-ocamlfuse -label me

This command will create the default application directory (`~/.gdfuse/me/`), containing the configuration file `config` (see the [[Configuration]] page) for more details about configuration). And it will try to start a web browser to obtain authorization.  Since there is no web browser present, you will get an error such as:
`/bin/sh: 1: xdg-open: not found
/bin/sh: 1: firefox: not found
/bin/sh: 1: google-chrome: not found
Cannot retrieve auth tokens.
Failure("Error opening URL:https://accounts.google.com/o/oauth2/auth?client_id=#####.apps.googleusercontent.com&redirect_uri=https%3A%2F%2Fgd-ocaml-auth.appspot.com%2Foauth2callback&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fdrive&response_type=code&access_type=offline&approval_prompt=force&state=xxxxxxxxxxxxx")`

where I have substituted "xxxxxx" as needed for to obscure my personal info.

 