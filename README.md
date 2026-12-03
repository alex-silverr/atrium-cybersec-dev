# Laboratory 12 - Atrium security fix

Problem chosen:

**B** - Profile update: Alice saves a change in Bob's profile

### Scans before fix

![](./lab12/before-check.png)
![](./lab12/before-check%20access.png)

### The Fix

While this is not the best fix, it was solved by changing the id passed on the db request from an id passed in the page's request to the id of the user currently logged in. That means that Alice is still able to send a request of a profile update to a page with a different id than hers, but the update will update her own profile instead

![](./lab12/fix-id.png)

### Verification

At first, the fix was causing an issue with Alice updating her own profile, but it was a wrong call of the user profile information stored in session. After it was fixed, a test was made updating Alice's own profile through normal means, which was successful, and changing the request to another employee's id. The request with another id was successful but, as intended, only updated Alice's own profile. The NPM check was also re-run and the issue is no longer being reported.

![](./lab12/alice-save-successful.png)
![](./lab12/alice-other-save-success.png)
![](./lab12/after-check-access.png)