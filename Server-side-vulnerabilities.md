# Portswigger Apprentice Room: Server-side vulnerabilities 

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

