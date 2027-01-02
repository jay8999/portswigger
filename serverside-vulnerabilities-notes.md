# Server-side vulnerabilities:
# Authentication and Authorization
- Authentication vulnerabilities can allow attackers to gain access to sensitive data and functionality.  
- They also expose additional attack surface for further exploits.  
- Authentication is the process of verifying that a user is who they claim to be.   
- Authorization involves verifying whether a user is allowed to do something.  
## Example:
- For example, authentication determines whether someone attempting to access a website with the username Carlos123 really is the same person who created the account.  
- Once Carlos123 is authenticated, their permissions determine what they are authorized to do. For example, they may be authorized to access personal information about other users, or perform actions such as deleting another user's account.  

# Brute Force Attacks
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
## Attack Strategies: (Cont.):
- While high-entropy passwords are difficult for computers alone to crack, we can use a basic knowledge of human behavior to exploit the vulnerabilities that users unwittingly introduce to this system.
- Rather than creating a strong password with a random combination of characters, users often take a password that they can remember and try to crowbar it into fitting the password policy.
## Example:
- For example, if mypassword is not allowed, users may try something like Mypassword1! or Myp4$$w0rd instead.
- In cases where the policy requires users to change their passwords on a regular basis, it is also common for users to just make minor, predictable changes to their preferred password. For example, Mypassword1! becomes Mypassword1? or Mypassword2!.
- This knowledge of likely credentials and predictable patterns means that brute-force attacks can often be much more sophisticated, and therefore effective, than simply iterating through every possible combination of characters.

# Username Enumeration
- Username enumeration is when an attacker is able to observe changes in the website's behavior in order to identify whether a given username is valid.
- Username enumeration typically occurs either on the login page
## Example:
- For example, when you enter a valid username but an incorrect password, or on registration forms when you enter a username that is already taken.
- This greatly reduces the time and effort required to brute-force a login because the attacker is able to quickly generate a shortlist of valid usernames.

# Bypassing Two Factor Authentication
- At times, the implementation of two-factor authentication is flawed to the point where it can be bypassed entirely.

## Example:
- If the user is first prompted to enter a password, and then prompted to enter a verification code on a separate page, the user is effectively in a "logged in" state before they have entered the verification code.
- In this case, it is worth testing to see if you can directly skip to "logged-in only" pages after completing the first authentication step.
- Occasionally, you will find that a website doesn't actually check whether or not you completed the second step before loading the page.

# SSRF (Server-side request forgery)
- Server-side request forgery is a web security vulnerability that allows an attacker to cause the server-side application to make requests to an unintended location
- Typically, SSRF attacks might cause the server to make a connection to an internal only service within the organization's infrastructure
- In other cases, they may be able to force the server to connect to arbitrary external systems.
- This can lead to sensitive data being leaked such as authorization credentials

## SSRF Attack Against a Server
- In an SSRF attack against a server, the attacker causes the application to make an HTTP request back to the server that is hosting the application, via it's loopback network interface.
- This usually involves supplying an URL with a hostname like 127.0.0.1 (a reserved IP address that points to the loopback adapter) or localhost (a commonly used name for the same adapter).

## Example
- Imagine a shopping application that lets the user view whether an item is in stock in a particular store
- To provide the stock information, the application must query various backend REST APIs
- It does this by passing the URL to the relevant backend API endpoint via a frontend HTTP request
- When a user views the stock status for an item, their browser makes the following request:

        POST /product/stock HTTP/1.0
        Content-Type: application/x-www-form-urlencoded
        Content-Length: 118
  
        stockApi=http://stock.weliketoshop.net:8080/product/stock/check%3FproductId%3D6%26storeId%3D1

- This causes the server to make a request to the specified URL, retrieve the stock status, and return this to the user
- In this example, an attacker can modify the request to specify an URL local to the server:

       POST /product/stock HTTP/1.0
       Content-Type: application/x-www-form-urlencoded
       Content-Length: 118
    
       stockApi=http://localhost/admin
  
- The server fetches the contents of the /admin URL and returns it to the user.
- An attacker can visit the /admin URL, but the administrative functionality is normally only accessible to authenticated users
- This means an attacker won't see anything of interest
- However, if the request to the /admin URL comes from the local machine, the normal access controls are bypassed
- The application grants full access to the administrative functionality, because the request appears to originate from a trusted location

## Why?
- Why do applications behave in this way, and implicitly trust requests that come from the local machine?
- This can arise for various reasons:

- The access control check might be implemented in a different component that sits in front of the application server. When a connection is made back to the server, the check is bypassed
- For disaster recovery purposes, the application might allow administrative access without logging in, to any user coming from the local machine
- This provides a way for an administrator to recover the system if they lose their credentials
- This assumes that only a fully trusted user would come directly from the server
- The administrative interface might listen on a different port number to the main application, and might not be reachable directly by users

## SSRF attacks against other back-end systems
- In some cases, the application server is able to interact with backend systems that are not directly reachable by users
- These systems often have non routable private IP addresses
- The backend systems are normally protected by the network topology, so they often have a weaker security posture
- In many cases, internal backend systems contain sensitive functionality that can be accessed without authentication by anyone who is able to interact with the systems

## Example
- In the previous example, imagine there is an administrative interface at the back-end URL:

        http://192.168.0.68/admin

- An attacker can submit the following request to exploit the SSRF vulnerability, and access the administrative interface:

        POST /product/stock HTTP/1.0
        Content-Type: application/x-www-form-urlencoded
        Content-Length: 118
        
        stockApi=http://192.168.0.68/admin

# File Upload Vulnerabilities
- File upload vulnerabilities are when a web server allows users to upload files to its filesystem without sufficiently validating things like their:
- name,
- type,
- contents,
- or size

- Failing to properly enforce restrictions on these could mean that even a basic image upload function can be used to upload arbitrary and potentially dangerous files instead
- This could even include server-side script files that enable remote code execution
- In some cases, the act of uploading the file is in itself enough to cause damage
- Other attacks may involve a follow-up HTTP request for the file, typically to trigger its execution by the server
- Given the fairly obvious dangers, it's rare for websites in the wild to have no restrictions whatsoever on which files users are allowed to upload
- More commonly, developers implement what they believe to be robust validation that is either inherently flawed or can be easily bypassed

## Example:
- For example, they may attempt to blacklist dangerous file types, but fail to account for parsing discrepancies when checking the file extensions
- As with any blacklist, it's also easy to accidentally omit more obscure file types that may still be dangerous
- In other cases, the website may attempt to check the file type by verifying properties that can be easily manipulated by an attacker using tools like Burp Proxy or Repeater
- Ultimately, even robust validation measures may be applied inconsistently across the network of hosts and directories that form the website, resulting in discrepancies that can be exploited

# Web Shells
- A web shell is a malicious script that enables an attacker to execute arbitrary commands on a remote web server simply by sending HTTP requests to the right endpoint
- From a security perspective, the worst possible scenario is when a website allows you to upload server-side scripts, such as PHP, Java, or Python files, and is also configured to execute them as code

- If you're able to successfully upload a web shell, you effectively have full control over the server.
- This means you can read and write arbitrary files, exfiltrate sensitive data, even use the server to pivot attacks against both internal infrastructure and other servers outside the network

## Example:
- For example, the following PHP one-liner could be used to read arbitrary files from the server's filesystem:

        <?php echo file_get_contents('/path/to/target/file'); ?>

- Once uploaded, sending a request for this malicious file will return the target file's contents in the response
- A more versatile web shell may look something like this:

        <?php echo system($_GET['command']); ?>

- This script enables you to pass an arbitrary system command via a query parameter as follows:

        GET /example/exploit.php?command=id HTTP/1.1

## Exploiting flawed validation of file uploads
- In the wild, it's unlikely that you'll find a website that has no protection against file upload attacks like we saw in the previous lab
- But just because defenses are in place, that doesn't mean that they're robust
- You can sometimes still exploit flaws in these mechanisms to obtain a web shell for remote code execution

- When submitting HTML forms, the browser typically sends the provided data in a POST request with the content type application/x-www-form-urlencoded
- This is fine for sending simple text like your name or address
- However, it isn't suitable for sending large amounts of binary data, such as an entire image file or a PDF document
- In this case, the content type multipart/form-data is preferred

## Example:
- Consider a form containing fields for uploading an image, providing a description of it, and entering your username
- Submitting such a form might result in a request that looks something like this:

        POST /images HTTP/1.1
            Host: normal-website.com
            Content-Length: 12345
            Content-Type: multipart/form-data; boundary=---------------------------012345678901234567890123456
        
            ---------------------------012345678901234567890123456
            Content-Disposition: form-data; name="image"; filename="example.jpg"
            Content-Type: image/jpeg
        
            [...binary content of example.jpg...]
        
            ---------------------------012345678901234567890123456
            Content-Disposition: form-data; name="description"
        
            This is an interesting description of my image.
        
            ---------------------------012345678901234567890123456
            Content-Disposition: form-data; name="username"
        
            wiener
            ---------------------------012345678901234567890123456--

- As you can see, the message body is split into separate parts for each of the form's inputs
- Each part contains a Content-Disposition header, which provides some basic information about the input field it relates to
- These individual parts may also contain their own Content-Type header, which tells the server the MIME type of the data that was submitted using this input
- One way that websites may attempt to validate file uploads is to check that this input-specific Content-Type header matches an expected MIME type
- If the server is only expecting image files, for example, it may only allow types like image/jpeg and image/png
- Problems can arise when the value of this header is implicitly trusted by the server
- If no further validation is performed to check whether the contents of the file actually match the supposed MIME type, this defense can be easily bypassed using tools like Burp Repeater

# OS command injection
- OS command injection is also known as shell injection
- It allows an attacker to execute operating system (OS) commands on the server that is running an application
- And typically fully compromise the application and its data
- Often, an attacker can leverage an OS command injection vulnerability to compromise other parts of the hosting infrastructure
- And exploit trust relationships to pivot the attack to other systems within the organization

## Useful commands
- After you identify an OS command injection vulnerability, it's useful to execute some initial commands to obtain information about the system
- Below is a summary of some commands that are useful on Linux and Windows platforms:
| Purpose of command | Linux | Windows |
| --- | --- | --- |
| Name of current user | `whoami` | `whoami` |
| Operating system | `uname -a` | `ver` |
| Network configuration | `ifconfig` | `ipconfig /all` |
| Network connections | `netstat -an` | `netstat -an` |
| Running processes | `ps -ef` | `tasklist` |

## Injecting OS commands
- In this example, a shopping application lets the user view whether an item is in stock in a particular store
- This information is accessed via a URL:

        https://insecure-website.com/stockStatus?productID=381&storeID=29

- To provide the stock information, the application must query various legacy systems
- For historical reasons, the functionality is implemented by calling out to a shell command with the product and store IDs as arguments

        stockreport.pl 381 29

- This command outputs the stock status for the specified item, which is returned to the user
- The application implements no defenses against OS command injection, so an attacker can submit the following input to execute an arbitrary command

        & echo aiwefwlguh &

- If this input is submitted in the productID parameter, the command executed by the application is:

        stockreport.pl & echo aiwefwlguh & 29

- The echo command causes the supplied string to be echoed in the output
- This is a useful way to test for some types of OS command injection
- The & character is a shell command separator
- In this example, it causes three separate commands to execute, one after another
- The output returned to the user is:
        
        Error - productID was not provided
        aiwefwlguh
        29: command not found

- The three lines of output demonstrate that:
- The original stockreport.pl command was executed without its expected arguments, and so returned an error message
- The injected echo command was executed, and the supplied string was echoed in the output
- The original argument 29 was executed as a command, which caused an error
- Placing the additional command separator & after the injected command is useful because it separates the injected command from whatever follows the injection point
- This reduces the chance that what follows will prevent the injected command from executing






















