# OAuth Integration

## CSRF and the state Parameter:

CSRF and the state paramete are the core concepts in OAuth security,
CSRF is tricking the user to do a certain action without their knowlege:
It happens when a user is logged into a website then the attacker tricks the user into visiting a malicious link or page.
That malicious page sends a request to the real website using the user info,
The real website thinks it's a valid request from the user.
so the user is redericted back to the the app with attacker's authorization code.
the state parameter is token that the app generates randomly and stores it before redirecting to the OAuth provider.this will make sure that the callback is really from the same user who started the login process not a third party attacker.

## Redirect URI Attacks: 

the redirect URI is also one of the important parts of OAuth security, and it's also one of the sources of vulnerabilities.It is the URL where the OAuth provider sends the user back after they are authorized your app. for example when a user wants to login with a certain provider like (google github facebook...), the provider askes for permission afetr granted the provider rederects the suer back to the original app that URL is the rederected URI, that URI it is where the authorization code is delivered.
If an attacker can get access to that redirect URI, they can steal the authorization code and exchange it for an access token.

**How an attacker exploits it:** 

The attacker crafts an OAuth request using the valid domain but with a malicious path, e.g.:
The victim clicks the link and authorizes the app.
The OAuth provider redirects the user to a link with added sudomain or route by the attacker
The attacker’s page reads the authorization code from the URL and sends it to the attacker’s server.
The attacker exchanges the code for an access token and gains unauthorized access to the victim’s account.
Because the redirect URI validation allows any path on the domain, the attacker can create a malicious page on that domain and steal the authorization code.
## User Experience vs. Security:
OAuth is designed to make login easy, but it must also be secured, so they need to be balanced.
 While users want a fast and simple login process, OAuth must also protect data and avoid attacks such as CSRF or redirect uri. security often needs additional things like redirect URI validation, state parameter. A good OAuth implementation minimizes bad UX for the user while maintaining strong protections, making sure that the login process stays smooth without risking safety.