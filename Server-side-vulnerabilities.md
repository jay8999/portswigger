# Portswigger Apprentice Room: Server-side Vulnerabilities 

## Lab 1 (Path Traversal):
url/image?filename=../../../../../../etc/passwd  
../ is used to back out into the root directory.  
uses image path to get access to passwd file instead of an image.  

## Lab 2 (Unprotected admin functionality)
url/robots.txt
has no requirements to view this file, and contains details about the /administrator-panel function.  
after viewing the robots.txt file you can change the url to url/administrator-panel and access the admin control panel which allows you to delete user carlos.  

## Lab 3
url  
inspect the page using f12 and locate the if statement within the javascript that says if admin do such and such.  
in that block there is a href line that redirects the user to url/admin-a818kw if they are admin.  
using that url we can access the admin panel even if we are not an admin and delete carlos.  

## Lab 4
url  
Login using the credentials we were given wiener:peter.  
go to url/admin  
press f12 and find the cookies section with the 403 unauthorized error.  
there u can see the value of the admin is simply a true or false.  
go to application, cookies and then just change it to true.  
refresh the page and you can delete the user carlos.  

## Lab 5
url  
Login using aforementioned credentials wiener:peter.  
read the first blog on 21st century dreaming and click on carlos who is the author.  
press f12  
on that page his user guid is present in the network tab.  
copy that guid and go to the my account page, and paste it in at the top.  
url/my-account?id=67caa973-f94e-475c-af9f-f7b1fe0523ba  
the api key is:  
vvFUQcGAzRFCHsdiePqKp0zoOuovbgbt  

## Lab 6
url  
Login using aforementioned credentials wiener:peter.  
inspect element (f12) the password change input field.  
change the url to url/my-account?id=administrator.  
refresh and in the html you should be able to see the password inside the value section: wdzvivjs5s8rq0s9awb3  
log out of your account and login to administrator account using the password.  
delete carlos.  









