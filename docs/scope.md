# Capstone Scope


## What it does
An Application functionality where users register, log in, and upload/view/delete their own profile photo."
## Actors
user need to register without registration no data view to anyone and once registration done verification done then login done then only view , upload , delete only to own profile view no opiotn to view other or do any crud thing and once login done its will be valid for 30 min session but if any user did logout then it will be sesion terminate at spot . 
## Endpoints
for registration = /api/xe/register post method
for verify email = /api/xe/verify/me post method
for login = /api/xe/login post method
for forget password = api/xe/forget post method 
for chnage password = api/xe/newpasswd post method
for view  = /api/xe/me get method
for edit = /api/xe/me but in put  only put 
for logout = /api/xe/me/logout post 
for delete /api/xe/me/delete in delete method only 
all will use only https and thoese will be only the aloow method like in edit i said put api so only put api will work for other it should giv methd not allowed and refresh token api will be there to generarte new token once 30 min done if user not logout then it will be auto logout and all email related thing wil be handle by semgrid

## Data
email , hash password , file name , image 
## Data classification & compliance
here only file name and image no payment realted sensitive data no sar dl or pci related 
## Stack & deployment
faster api , db , storage for image , semgrid for emwail stuffs , 
## Out of scope
no social link , no video , no multi image , no link , no other than png and jpg no svg and stuffs 