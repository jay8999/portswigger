# Portswigger Apprentice Room: Server-side Vulnerabilities 

## Lab 1 (Path Traversal):
url/image?filename=../../../../../../etc/passwd  
../ is used to back out into the root directory.  
uses image path to get access to passwd file instead of an image.  

## Lab 2 (Unprotected admin functionality)
url/robots.txt
has no requirements to view this file, and contains details about the /administrator-panel function.  
after viewing the robots.txt file you can change the url to url/administrator-panel and access the admin control panel which allows you to delete user carlos.  

## Lab 3 (Unprotected admin functionality with unpredictable URL)
url  
inspect the page using f12 and locate the if statement within the javascript that says if admin etc.  
in that block there is a href line that redirects the user to url/admin-a818kw if they are admin.  
using that url we can access the admin panel even if we are not an admin and delete carlos.  

## Lab 4 (User role controlled by request parameter)
url  
Login using the credentials we were given wiener:peter.  
go to url/admin  
press f12 and find the cookies section with the 403 unauthorized error.  
there u can see the value of the admin is simply a true or false.  
go to application, cookies and then just change it to true.  
refresh the page and you can delete the user carlos.  

## Lab 5 (User ID controlled by request parameter, with unpredictable user IDs)
url  
Login using aforementioned credentials wiener:peter.  
read the first blog on 21st century dreaming and click on carlos who is the author.  
press f12  
on that page his user guid is present in the network tab.  
copy that guid and go to the my account page, and paste it in at the top.  
url/my-account?id=67caa973-f94e-475c-af9f-f7b1fe0523ba  
the api key is:  
vvFUQcGAzRFCHsdiePqKp0zoOuovbgbt  

## Lab 6 (User ID controlled by request parameter with password disclosure)
url  
Login using aforementioned credentials wiener:peter.  
inspect element (f12) the password change input field.  
change the url to url/my-account?id=administrator.  
refresh and in the html you should be able to see the password inside the value section: wdzvivjs5s8rq0s9awb3  
log out of your account and login to administrator account using the password.  
delete carlos.  

## Lab 7 (Username enumeration via different responses)
url/login  
put in two dummy values into the username and password fields, such as test:test.  
then forward that to burp suite via the proxy tab  
and when you get the post value send it to intruder within burp suite  
open both username and password word lists  
select the username and password fields and set them as payload positions.  
paste the username list into payload position 1 and paste the password list into payload position 2.  
go into settings and find the grep match section and clear the responses already there.  
then add "Invalid username" and "Incorrect password"  
Select pitchfork attack and then click start attack.  
make sure the target is set to the correct url  
after running through the list there is 1 username that returns Incorrect Password instead of Invalid username:  
arcsight  
now that we have that username we run that attack again targeting only that username using burp suite  
change the attack to cluster bomb and remove all usernames except for arcsight  
run the attack again  
afterwards the only entry that works is arcsight:dallas  
login and the lab is solved.  

## Lab 8 (2FA simple bypass)
url/login  
enter the provided credentials:  
wiener:peter  
go to the email client and enter the 2fa code  
url/my-account?id=wiener  
now you are in and you can see the account page  
my first idea was to just change the id to carlos after logging in  
so i tried it  
first logged in using carlos' credentials:  
carlos:montoya  
then i was on the 2fa page and instead of doing it i changed the url to:  
url/my-account?id=carlos  
thus the 2fa was bypassed and we are in the account, solving the lab.  

## Lab 9 (Basic SSRF against the local server)
url/product?productId=2 (product id doesnt matter)
turn on intercept on burp suite  
click check stock  
find the post request and send it to repeater  
in the repeater tab find the stockApi parameter and replace it with http://localhost/admin  
look at the response and you will find /admin/delete?username=carlos  
add this onto the http://localhost/ and send it again  
once you turn off intercept and refresh the main page you will see carlos has been deleted  

## Lab 10 (Basic SSRF against another back-end system)
url/product?productId=2 (product id doesn't matter)  
turn on intercept on burp suite  
click check stock on the page  
find the post request and send it to repeater and intruder  
once there locate the stock api line:  
stockApi=http%3A%2F%2F192.168.0.1%3A8080%2Fproduct%2Fstock%2Fcheck%3FproductId%3D1%26storeId%3D1  
highlight the 1 following the 0 and set it as payload  
then change the payload type to numbers  
set it from 2 to 254 and choose sniper attack  
start attack and wait for a 200 response  
.97 returns 200 so this must be the vulnerable ip  
change the api to http://192.168.0.97:8080/admin  
and go to repeater and send it  
the response will return similar information to the lab above  
now just replace the api once more to:  
http://192.168.0.97:8080/admin/delete?username=carlos  
and send  
user carlos will then be deleted and the lab is complete  

## Lab 11 (Remote code execution via web shell upload)
url/login  
login with provided credentials wiener:peter  
write a php file and you can call it anything, in my case i named in avatar.php  
inside this file i wrote:  

  echo file_get_contents('/home/carlos/secret');

this code simply spits out the function file_get_contents which is equivalent to read in other languages and the file path leading to the file that must be read  
turn on intercept  
upload the file under the avatar picture on the account page  
look for a post request that sent the uploaded avatar file  
after the file is uploaded forward the post request  
return back to the account page  
look for a get request that is retrieving the php file (avatar file)  
send that get request to repeater  
make sure you see the line near the top that should say:  

  GET /files/avatars/avatar.php

then send the request  
it should return:  
QwfouvfenPkmWS9wt8dCQ0GbfK8fTO1t  
submit the answer and the lab is complete  

## Lab 12 (Web shell upload via Content-Type restriction bypass)
url/login  
login with provided credentials wiener:peter  
im going to use the same webshell we used for the last lab  
this time im naming it exploit.php  
upload the file  
then turn intercept on  
and click upload  
send the post request to repeater and click send  
you will see that the upload fails as the file doesn't meet the requirements  
look for Content-Type: application/octet-stream  
change it to Content-Type: image/jpeg  
then send it again and the upload should work  
now that the file is uploaded, refresh the page  
forward the get request for myaccount  
then wait for the get request for the avatar and send it to the repeater  
now using repeater send it and you should get this:  
XVqfOH3G4RUb5CtBqPq0m1FiHehSuNXS  
submit and the lab is complete  




















