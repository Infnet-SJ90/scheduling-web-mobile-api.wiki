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

+ Response 200
{
    "result": {
        "token": "4e1bd0ee-6e46-4f96-89a4-8486888cd012"
    },
    "errors": null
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

+ Response 403 Forbidden
{
    "errors": [
        {
            "message": "Address already exists"
        }
    ]
}

+ Response 200 Ok
{
    "result": {
        "addressKey": "b9df5a31-39fc-4395-99bb-d9c147284d87",
        "cep": "20004-222",
        "estado": "RJ",
        "cidade": "Rio de Janeiro",
        "bairro": "Centro",
        "rua": "São Jose",
        "numero": "87"
    },
    "errors": null
}

### Address[GET]
+ endereço: /local
    + body:

+ Response 404
{
}

+ Response 200 Ok

{
    "result": [
        {
            "addressKey": "8002ded9-f88f-414c-bb89-8a75ac571e3d",
            "cep": "00111-22",
            "estado": "RJ",
            "cidade": "Rio de Janeiro",
            "bairro": "Centro",
            "rua": "São Jose",
            "numero": "87"
        }],
    "errors": null
}

### Address[GET]
+ endereço: /local/id
    + body:

+ Response 404
{
}

+ Response 200 ok
{
    "result": {
        "addressKey": "b8c7ccbd-827a-4ae8-b855-cc111264296e",
        "cep": "00111-22",
        "estado": "RJ",
        "cidade": "Rio de Janeiro",
        "bairro": "Centro",
        "rua": "São Jose",
        "numero": "13"
    },
    "errors": null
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

+ Response 403 Forbidden
{
    "errors": [
        {
            "message": "Citezen already exists"
        }
    ]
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

+ Response 200 Ok
{
    "result": {
        "citezenKey": "2eefac75-acab-4f41-96e3-0aa4f5b8ff86",
        "nome": "Yuri Pereira de Souza",
        "email": "yuripsouza@sj90.com.br",
        "cpf": "12345678992",
        "senha": "123mudar"
    },
    "errors": null
}

### citezen[GET]
+ endereço: /cidadao/id
    + body:

+ Response 404
{
}

+ Response 200 Ok
{
    "result": {
        "citezenKey": "2eefac75-acab-4f41-96e3-0aa4f5b8ff86",
        "nome": "Yuri Pereira de Souza",
        "email": "yuripsouza@sj90.com.br",
        "cpf": "12345678992",
        "senha": "123mudar"
    },
    "errors": null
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

+ Response 400 Bad request
{
    "errors": [
        {
            "message": "A Data deve ser superior a atual"
        }
    ]
}

+ Response 200 Ok
{
    "result": {
        "schedulingKey": "d214e9b0-2a18-490e-a6ab-998fbc959187",
        "data": "23/09/2018",
        "hora": "14:00",
        "tipo": "A",
        "status": "A",
        "address": {
            "addressKey": "fe725a29-56a9-4daa-805b-91bb9c24775c",
            "cep": "24110500",
            "estado": "RJ",
            "cidade": "Niteroi",
            "bairro": "Fonseca",
            "rua": "DMFP",
            "numero": "127"
        }
    },
    "errors": null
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

+ Response 400 Bad Request
{
    "errors": [
        {
            "message": "A Data deve ser superior a atual"
        }
    ]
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