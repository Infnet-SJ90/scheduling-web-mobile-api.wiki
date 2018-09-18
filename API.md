### Auth [POST]
+ endereço: /authentication
    + body:
    {
	"Email":"exjoao@sj90.com.br",
	"Senha":"123mudar",
	"AuthenticationType":1
    }

+ Response 404
{
}

### Create a Products [POST]
Allows the creation of a new product

+ Request (application/json)

        {        
          'exemplo': 'x'
        }