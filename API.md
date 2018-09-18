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

### Address[POST]
+ endereço: /local
    + body:

    {
	"Cep":"00111-222",
	"Estado":"RJ",
	"Cidade":"Rio de Janeiro",
	"Bairro":"Centro",
	"Rua":"São Jose",
	"Numero":"87"
    }

+ Response 404
{
}
### Address[GET]
+ endereço: /local
    + body:

+ Response 404
{
}

### Address[GET]
+ endereço: /local/id
    + body:

+ Response 404
{
}

### Address[DELETE]
+ endereço: /local/id
    + body:

+ Response 404
{
}

### citezen[post]
+ endereço: /cidadao
    + body:
    {
	"Nome":"Yuri",
	"Email":"yuri@sj90.com.br",
	"Cpf":"12345678992",
	"Senha":"123mudar"
    }

+ Response 404
{
}

### citezen[PUT]
+ endereço: /cidadao
    + body:
    {
	"CidadaoKey":"2eefac75-acab-4f41-96e3-0aa4f5b8ff86",
	"Nome":"Yuri Pereira de Souza",
	"Email":"yuripsouza@sj90.com.br",
	"Cpf":"12345678992",
	"Senha":"123mudar"
    }

+ Response 404
{
}

### citezen[GET]
+ endereço: /cidadao/id
    + body:

+ Response 404
{
}

### citezen[DELETE]
+ endereço: /cidadao/KEY
    + body:

+ Response 404
{
}

### scheduling[POST]
+ endereço: /agendamento
    + body:
    {
	"Data":"05/04/2018",
	"Hora":"14:00:00",
	"Tipo":"A",
	"Status":"A",
	"EnderecoKey":"fe725a29-56a9-4daa-805b-91bb9c24775c"
    }

+ Response 404
{
}

### scheduling[PUT]
+ endereço: /agendamento
    + body:
    {
	"AgendamentoKey":"e90fe4e8-548d-4d90-8c51-0627778bcf00",
	"Data":"09/04/2018",
	"Hora":"14:00:00",
	"Tipo":"A",
	"Status":"A",
	"EnderecoKey":"2c5e0627-a21b-4ede-ab6b-a118276f2548"
    }

+ Response 404
{
}

### scheduling[GET]
+ endereço: /agendamento/id
    + body:

+ Response 404
{
}

### scheduling[GET]
+ endereço: /agendamento/
    + body:

+ Response 404
{
}

### scheduling[DELETE]
+ endereço: /agendamento/KEY
    + body:

+ Response 404
{
}