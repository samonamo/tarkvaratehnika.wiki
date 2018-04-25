Proovida SQL injectionit.
Teiste kasutjate infole ligipääs.

POST users/register
{
	"email": "valid_email@test.test",
	"password": "'password'); DROP TABLE USER;--",  
}

