# Capstone Scope


## What it does
An Application functionality where users register, log in, and upload/view/delete their own profile photo."
## Actors
user need to register without registration no data view to anyone and once registration done verification done then login done then only view , upload , delete only to own profile view no opiotn to view other or do any crud thing 
## Endpoints
for registration = /api/xe/register
for verify = /api/xe/verify/me
for login = /api/xe/login
for forget password = api/xe/login
for chnage password = api/xe/newpasswd
for view  = /api/xe/me
for edit = /api/xe/me but in put 
for delete /api/xe/me/delete in delete method only 
no post api will allow for edit and delete 

## Data
email , encrypted password , file name , image 
## Data classification & compliance
here only file name and image no payment realted sensitive data no sar dl or pci related 
## Stack & deployment
faster api , db , storage for image 
## Out of scope
no social link , no video , no multi image , no link , no other than png and jpg no svg and stuffs 