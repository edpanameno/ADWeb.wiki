When developing this application on a machine that is not part of the domain, the application is giving error messages when trying to view groups for a user.  The following is the error message that you get:

`Unhandled Exception: System.DirectoryServices.AccountManagement.PrincipalOperationException: Information about the domain could not be retrieved (1355).
`

The fix for this is to add the DNS server of the domain on your local network settings. This was getting a bit cumbersome during the development of the application and as a result, I ended up re-writing the code that was causing the issue so that it used DirectoryEntry objects as this resolved the problem.  You can check out Issue [#79](../issues/79) for more information on this.