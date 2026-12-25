# Capstone Scope


## What it does
An Application functionality where users register, log in, and upload/view/delete their own profile photo."
## Actors
user need to register without registration no data view to anyone and once registration done verification done then login done then only view , upload , delete only to own profile view no option to view other or do any crud thing and once login done its will be valid for 30 min session but if any user did logout then it will be sesion terminate at spot . 
## Endpoints
for registration = /api/xe/register post method here name , email , password thing will be taken in name only alpha numeric allow no extra space or extra character and not more than 12 
for verify email = /api/xe/verify/me post method here in emaail magic link will come need to open in browser if new come old expier otherwise expire in 600 sec anyways 
for login = /api/xe/login post method
for forget password = api/xe/forget post method same when forget hit from application 
for chnage password = api/xe/newpasswd post method in email got magic link open got screen to set new pass 
for view  = /api/xe/me get method
for upload = api/xe/me/photo post method
for logout = /api/xe/me/logout post 
for delete /api/xe/me/delete in delete method only 
all will use only https and thoese will be only the aloow method like in upload i said post api so only post api will work for other it should giv methd not allowed and refresh token api will be not there to generarte new token once 30 min done if user not logout then it will be auto logout and all email related thing wil be handle by semgrid and the view photo will be only user will see image its not support multi pic upload only 1 photo per person if they need to upload new they need to delte there old photo first and for for view photo user will get only photo of there and for viewing it will api call /api/xe/me get method so here from jwt data willl be got like in jwt they will find owner and do 

## Data
email , hash password , file name , image 
## Data classification & compliance
email its personal email only and its required to indentify the user and later torubleshot or resolving customer issue , hash password of customer but there is no api which return the hash passeord or anything , file name , image  this both are getting saved but its will not contain the exif too we will strip it  but there is no optonn to get other data and no payment related daata is there 
## Stack & deployment
fasteapi , db , storage for image different storage for password and different for email no mix i will use different db for all thung like pssword different to control the blast radius and xs or su acess to db , semgrid for email stuffs , jwt setup 
## Out of scope
no social link , no video , no multi image , no link , no other than png and jpg no svg and stuffs 