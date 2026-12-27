# C.V.V.J: Coleção de Veículos Vintage de Jundiaí

[English](README.md)

Sistema full-stack pra gerenciar veículos antigos e os serviços feitos neles. Backend em FastAPI + SQLAlchemy 2.0 e frontend em JavaScript puro.

## Sobre

O C.V.V.J é um sistema pra organizar e gerenciar uma coleção de veículos antigos (placa preta) de uma oficina em Jundiaí, SP. Ele permite cadastrar veículos, enviar fotos, acompanhar quais estão ativos e gerenciar os serviços feitos em cada um.

Este projeto foi a base do [Nidaris](https://github.com/felipebsa/Nidaris), meu SaaS para proprietários gerenciarem imóveis de aluguel.

## Funcionalidades

- Gestão de veículos
- Histórico de serviços
- Envio de imagens
- Status ativo/inativo
- API REST

## Estrutura do projeto

```
cvvj/
├── backend/
│   ├── models/
│   │   ├── vehicle.py
│   │   ├── services.py
│   │   └── vehicle_images.py
│   ├── schemas/
│   │   ├── vehicle.py
│   │   ├── services.py
│   │   └── vehicle_images.py
│   ├── routes/
│   │   ├── vehicle.py
│   │   ├── services.py
│   │   └── vehicle_images.py
│   ├── uploads/
│   ├── database.py
│   └── main.py
├── frontend/
│   ├── css/
│   │   └── global.css
│   ├── js/
│   │   └── script.js
│   ├── index.html
│   ├── central.html
│   ├── servicos.html
│   └── status.html
├── .gitignore
├── README.md
└── requirements.txt
```

## Instalação

**Requisitos:** Python 3.8+

```bash
# Clone o repositório
git clone https://github.com/felipebsa/cvvj.git
cd cvvj/backend

# Crie o ambiente virtual
python -m venv venv
venv\Scripts\activate  # Windows

# Instale as dependências
pip install -r ../requirements.txt

# Rode o servidor
python -m uvicorn main:app --reload
```

API em: **http://localhost:8000**  
Documentação interativa em: **http://localhost:8000/docs**  
Frontend: abra `frontend/index.html` com o Live Server na porta **5500**

## Endpoints da API

### Veículos

| Método | Rota | Descrição |
|--------|-------|-------------|
| GET | `/vehicles/all/` | Lista todos os veículos |
| GET | `/vehicles/id/{id}` | Busca um veículo pelo ID |
| GET | `/vehicles/actives/{active}` | Lista veículos por status ativo |
| POST | `/vehicles/register` | Cadastra um veículo |
| PUT | `/vehicles/{id}` | Atualiza os dados do veículo |
| PATCH | `/vehicles/{id}` | Alterna o status ativo do veículo |
| DELETE | `/vehicles/{id}` | Exclui um veículo |

### Serviços

| Método | Rota | Descrição |
|--------|-------|-------------|
| GET | `/services` | Lista todos os serviços |
| GET | `/services/id/{id}` | Busca um serviço pelo ID |
| GET | `/services/finish/{finish}` | Lista serviços por status de conclusão |
| GET | `/services/vehicle/{id}` | Lista os serviços de um veículo |
| POST | `/services/register` | Cadastra um serviço |
| PUT | `/services/update/{id}` | Atualiza os dados do serviço |
| PATCH | `/services/{id}` | Alterna o status de conclusão do serviço |
| DELETE | `/services/delete/{id}` | Exclui um serviço |

### Imagens dos veículos

| Método | Rota | Descrição |
|--------|-------|-------------|
| GET | `/vehicle_images/id/{id}` | Busca uma imagem pelo ID |
| GET | `/vehicle_images/vehicle/{id}` | Lista as imagens de um veículo |
| POST | `/vehicle_images/register` | Vincula o caminho de uma imagem a um veículo |
| POST | `/vehicle_images/upload/{vehicle_id}` | Envia um arquivo de imagem |
| DELETE | `/vehicle_images/delete/{id}` | Exclui uma imagem |

## Modelos de dados

### Veículo

| Campo | Tipo | Descrição |
|-------|------|-------------|
| vehicle_id | int | Chave primária |
| model | str | Modelo do veículo |
| kind | str | Tipo do veículo |
| date | str | Ano de fabricação |
| plate | str | Placa |
| active | bool | Status ativo (padrão: true) |

### Serviço

| Campo | Tipo | Descrição |
|-------|------|-------------|
| service_id | int | Chave primária |
| vehicle_id | int | Chave estrangeira → vehicles |
| title | str | Título do serviço |
| desc | str | Descrição do serviço |
| date | str | Data do serviço |
| labor_value | float | Custo da mão de obra (opcional) |
| parts_value | float | Custo das peças (opcional) |
| parts_desc | str | Descrição das peças (opcional) |
| finish | bool | Status de conclusão (padrão: false) |

### Imagem do veículo

| Campo | Tipo | Descrição |
|-------|------|-------------|
| image_id | int | Chave primária |
| vehicle_id | int | Chave estrangeira → vehicles |
| image_path | str | Caminho do arquivo de imagem no disco |

## Stack

**Backend**
- [Python 3](https://python.org)
- [FastAPI](https://fastapi.tiangolo.com)
- [SQLAlchemy 2.0](https://sqlalchemy.org)
- [Pydantic](https://docs.pydantic.dev)
- [SQLite](https://sqlite.org)
- [Uvicorn](https://www.uvicorn.org)

**Frontend**
- HTML5 / CSS3
- JavaScript puro (Fetch API)
- [Tabler Icons](https://tabler.io/icons)

## Limitações conhecidas

Este é um projeto de estudo, e deixei estes pontos como estavam:

- Não tem login: quem acessa a API pode criar, editar e excluir registros
- O CORS aceita requisições de qualquer origem
- O envio de imagens não confere o tipo nem o tamanho do arquivo
- `/vehicle_images/register` aceita qualquer caminho de arquivo, e excluir essa imagem apaga o arquivo do disco

Por isso, rode só localmente e com dados fictícios.

## Status

Backend e frontend estão completos.
