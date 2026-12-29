# Server-side vulnerabilities:
## Authentication and Authorization
- Authentication vulnerabilities can allow attackers to gain access to sensitive data and functionality.  
- They also expose additional attack surface for further exploits.  
- Authentication is the process of verifying that a user is who they claim to be.   
- Authorization involves verifying whether a user is allowed to do something.  
## Example:
- For example, authentication determines whether someone attempting to access a website with the username Carlos123 really is the same person who created the account.  
- Once Carlos123 is authenticated, their permissions determine what they are authorized to do. For example, they may be authorized to access personal information about other users, or perform actions such as deleting another user's account.  

## Brute Force Attacks
- A brute-force attack is when an attacker uses a system of trial and error to guess valid user credentials.  
- These attacks are typically automated using wordlists of usernames and passwords.  
- Automating this process, especially using dedicated tools, potentially enables an attacker to make vast numbers of login attempts at high speed.  
- Using basic logic or publicly available knowledge, attackers can fine-tune brute-force attacks to make much more educated guesses.  
## Example:
- Usernames are especially easy to guess if they conform to a recognizable pattern, such as an email address.  
- For example, it is very common to see business logins in the format firstname.lastname@somecompany.com.  
- However, even if there is no obvious pattern, sometimes even high-privileged accounts are created using predictable usernames, such as admin or administrator.  
## Attack Strategies:
- During auditing, check whether the website discloses potential usernames publicly.
- For example, are you able to access user profiles without logging in?
- Even if the actual content of the profiles is hidden, the name used in the profile is sometimes the same as the login username.
- You should also check HTTP responses to see if any email addresses are disclosed.
- Occasionally, responses contain email addresses of high-privileged users, such as administrators or IT support.
## Mitigation Strategies:
- Many websites adopt some form of password policy, which forces users to create high-entropy passwords that are, theoretically at least, harder to crack using brute-force alone.
- This typically involves enforcing passwords with:
- A minimum number of characters
- A mixture of lower and uppercase letters
- At least one special character
