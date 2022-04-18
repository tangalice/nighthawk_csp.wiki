Analysis: the csp.nighthawkcodingsociety.com implementation is for educational purposes. It has some obvious flaws in its security. Discuss some of the flaws that you see in its security as implemented.


* when logging in, a user is allowed infinite attempts. this could pose as a security risk if people were able to try over and over again to guess an account's info and gain access to an account that doesn't belong to them
* other than this, if someone genuinely forgot their password, instead of trying to guess their password they should be able to have a "forgot password" options that uses their email to reset their password. the flaw is that there is no way to recover forgotten password information of a user. once someone's account information is lost, it cannot be recovered.
* this reveals another flaw in the implementation. when a user is signing up, any email account can be used without verifying that an email is actually theirs. without this verification, future information recovery becomes very difficult and it is not good if someone is able to make an account with your email without your permission
* there is also nothing that prevent's multiple accounts from being made from the same email. Modern platforms that use accounts has a security system that allows one email to be connected to one account, which makes online activity and your account more secure. 

the nighthawk coding society implementation is not ver realistic as it has many flaws that are revealed when a real user is trying to do things like create an account or recover information or even if their email has been used for someone else's account. 
