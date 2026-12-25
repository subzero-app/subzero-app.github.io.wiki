```
NOTE: As of December 25, 2026 -- Both US and EU endpoints time out on sign-ups, so there is no way to create a new account. This affects the official Zero App too (since it is a server side issue).
```
Do you need to sign-in to Zero Cloud platform?

It depends.  The following functionality depends on whether you signed into you Zero Motorcycles' Cloud platform or not:

  * Ability to retrieve the list of purchased Cypher upgrades for your motorcycle (there is no purchase option through subZero due to quite strict checks Google and Apple impose on applications that implement financial transactions outside their marketplaces, so it is not worth the risk to implement it)
  * During the Firmware Update checks, if you are signed in, you will get a more precise list of the firmware updates.  However, I never seen that to be different from what the app is presenting for users who are not signed in.
  * Ability to deregister the Starcom's Telematic unit (CCM) from your motorcycle (we cannot shut it off completely, but your GPS coordinates can be unbound from your VIN and this makes it bearable for the privacy conscious people).

The second bullet point is the primary reason why you may want to sign-in with your official Zero account.  It should be noted that once you unbind the CCM from the VIN (and ensure that Telematics Privacy is set to "Disabled"), you can sign-out from your account and keep it that way.