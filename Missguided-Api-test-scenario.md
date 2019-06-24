Test scenarios

register user api test
{
	"firstname": "alex",
     "lastname": "oyedele",
     "email": "legzy35@gmail.com",
     "password": "Allstar27"
}

Outcome
response 200


negative scenario

{
	"firstname": "alex",
     "lastname": "oyedele",
     "email": "legzy35@gmail.com##########",
     "password": "Allstar27"
}

outcome
response 400
bad request

Login

{
     "email": "niyo4real2002@yahoo.com",
     "password": "Allstar27"
}

Outcome
response 200

Negative

{
     "email": "",
     "password": "Allstar27"
}

Outcome
response 400
bad request

Delete request
logout
https://missguided.poq.io

Get view product details
https://missguided.poq.io


