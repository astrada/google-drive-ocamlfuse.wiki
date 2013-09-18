The default setup opens a web browser for the authorization step.  On a headless server without a GUI interface or a web browser, you can get it to work by using a web browser on a separate computer, and pasting the results into the `~/.gdfuse/default/config` (or `~/.gdfuse/label/config` if you use labels) of your headless server.
 
Caveat: I do not know whether this is the "optimal" way to do this.  I was in a pinch, and this approach worked.  At first, I had a difficult time getting it to work, but Alessandro responded immediately with help, and we got it to work.   These are the steps I followed, and of course, please edit this page if you have tips or a better approach.

1. Install normally as per the [[Installation]] page
2. Authorization
   The first time, run `google-drive-ocamlfuse` without parameters or with the `-label` parameter.
   I used labels because I plan on using multiple accounts.  In this document, I use the label "me".

          $ google-drive-ocamlfuse -label me

This command will create the default application directory (`~/.gdfuse/default`), containing the configuration file `config` (see the [[Configuration]] page) for more details about configuration). And it will start a web browser to obtain authorization
 