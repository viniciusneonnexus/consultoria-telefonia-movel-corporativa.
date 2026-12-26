


# Consultoria Telefonia Móvel Corporativa

## Estrutura do Projeto

```text
consultoria-telefonia-movel-corporativa/
│
├── manage.py
├── requirements.txt
├── render.yaml
├── README.md
├── .gitignore
├── PUBLICAR_RENDER.md
│
├── institucional/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── crm/
│   ├── __init__.py
│   ├── apps.py
│   ├── models.py
│   ├── forms.py
│   ├── views.py
│   ├── urls.py
│   ├── importacao.py
│   ├── tests.py
│   ├── migrations/
│   └── management/
│       └── commands/
│
├── templates/
│   ├── base.html
│   ├── home.html
│   ├── about.html
│   ├── dashboard.html
│   ├── leads.html
│   ├── pipeline.html
│   ├── detalhe.html
│   ├── distribuir.html
│   ├── form.html
│   ├── excluir.html
│   └── registration/
│       └── login.html
│
└── static/
    └── css/
        └── site.css
```

## Tecnologias

- Python
- Django
- HTML5
- CSS3
- Bootstrap
- PostgreSQL
- SQLite

## Funcionalidades

- Site institucional
- Login de funcionários
- Dashboard administrativo
- Carteira diária de consultores
- Importação de contatos
- Distribuição de contatos
- Funil de vendas
- Histórico de interações
- Agendamento de tarefas
