# SQL injection:
POST users/register
{
	"email": "valid_email@test.test",
	"password": "'password'); DROP TABLE USER;--"
}

Ei õnnestu kuna rakendus ei kasuta inlined INSERT INTO statmente, vaid toetub Springframeworkile, mis on implementinud JPA.

# Kasutajate andmed
Rakendus ei kasuta HTTPS-i. Info liigub tekstina üle võrgu.

Võimalik token või sessioon üle võtta kui lugeda cleartexti.
