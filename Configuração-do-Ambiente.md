# ⚙️ Configuração do Ambiente

Siga os passos abaixo para configurar o ambiente e executar o projeto.

---

## 🖥️ Backend (API)

1. Acesse a pasta do backend:

```bash
cd back-end
```

2. Crie e ative um ambiente virtual:

```bash
python -m venv venv
source venv/bin/activate  # No Windows: venv\Scripts\activate
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Aplique as migrações para configurar o banco de dados:

```bash
python manage.py migrate
```

5. Inicie o servidor de desenvolvimento:

```bash
python manage.py runserver
```

A API estará disponível em: [http://localhost:8000](http://localhost:8000)

---

## 🌐 Frontend (SPA)

1. Acesse a pasta do frontend:

```bash
cd front-end
```

2. Instale as dependências:

```bash
npm install
```

3. Rode o servidor de desenvolvimento:

```bash
npm run dev
```

A interface estará acessível em: [http://localhost:5173](http://localhost:5173)