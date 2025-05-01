# 🖥️ Backend - Detalhes

O backend da aplicação foi desenvolvido em **Django** e **Django REST Framework** e utiliza as seguintes tecnologias:

---

## 🚀 Tecnologias Utilizadas

- [Django](https://www.djangoproject.com/) – Framework web para desenvolvimento rápido e seguro.
- [Django REST Framework](https://www.django-rest-framework.org/) – Extensão para criação de APIs RESTful.
- [SQLite](https://www.sqlite.org/index.html) – Banco de dados leve e integrado.
- [django-cors-headers](https://pypi.org/project/django-cors-headers/) – Configuração de CORS para integração com o frontend.

---

## 🛠️ Endpoints Disponíveis

| Método | Endpoint         | Descrição                          |
|--------|------------------|------------------------------------|
| GET    | `/api/task/`     | Lista todas as tarefas            |
| POST   | `/api/task/`     | Cria uma nova tarefa              |
| GET    | `/api/task/<id>/`| Retorna os detalhes de uma tarefa |
| PUT    | `/api/task/<id>/`| Atualiza uma tarefa existente      |
| DELETE | `/api/task/<id>/`| Exclui uma tarefa                 |

---

📄 Para mais detalhes, consulte o arquivo [`back-end/README.md`](../back-end/README.md).