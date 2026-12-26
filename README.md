[README.md](https://github.com/user-attachments/files/36872323/README.md)

# Consultoria Telefonia Móvel Corporativa — Site institucional e CRM

Projeto Django com Bootstrap e templates HTML. O site público recebe contatos e cria leads no CRM. O nome e os serviços são exemplos editáveis nos templates.

## Estrutura

```text
manage.py
requirements.txt
institucional/     # configurações, rotas e WSGI
crm/
  models.py        # Lead, Interacao e Tarefa
  forms.py         # formulários públicos e internos
  views.py         # páginas e operações
  urls.py          # rotas internas
templates/         # páginas HTML e registration/login.html
static/css/        # estilos
```

## Executar no Windows (PowerShell)

Instale Python 3.12 ou superior e execute na raiz do projeto.

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py makemigrations crm
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py createsuperuser
.\.venv\Scripts\python.exe manage.py runserver
```

Abra http://127.0.0.1:8000/ e acesse /login/ para o CRM. Em /admin/, crie usuários comuns para vendedores e marque a opção de acesso administrativo para administradores. O administrador pode excluir leads. Usuários ativos autenticados podem consultar e editar todos os leads. Administradores com acesso ao painel Django também precisam das permissões correspondentes ou de uma conta de superusuário.

## Dados

Lead guarda contato, empresa, origem, notas, responsável e etapa. Interacao registra tipo, autor, descrição e data. Tarefa guarda prazo, responsável e conclusão. Ambas pertencem a um lead. A conversão é a proporção de leads ganhos sobre o total.

SQLite é usado por padrão. Para PostgreSQL, configure POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_HOST e POSTGRES_PORT no ambiente antes de executar migrate. Configure DJANGO_SECRET_KEY, DJANGO_DEBUG=0 e DJANGO_ALLOWED_HOSTS no ambiente de produção. O servidor runserver destina-se ao desenvolvimento.

## Carteiras diárias e base de contatos

O administrador vê toda a base e pode importar e distribuir contatos por consultor e dia em CRM → Distribuir. O consultor vê apenas os leads atribuídos a ele para a data atual, no fuso America/Sao_Paulo. Para retomar um contato em outro dia, o administrador deve atribuí-lo novamente. Leads recebidos pelo site ficam sem consultor até a distribuição.

A base fornecida foi copiada para `private_data/base_contatos.tsv`, pasta ignorada pelo Git. Após instalar as dependências e executar migrate, importe com

```powershell
.\.venv\Scripts\python.exe manage.py importar_base private_data/base_contatos.tsv
```

Também é possível enviar o arquivo pela tela CRM → Importar. O importador aceita TSV ou CSV UTF-8 com cabeçalhos cnpj e razao. Preserva as colunas nomeadas em dados_origem e evita repetir linhas com a mesma identidade de contato. A importação não atribui consultores automaticamente.

Para criar o administrador solicitado, execute

```powershell
.\.venv\Scripts\python.exe manage.py createsuperuser --username ViniciusADM
```

Informe a senha solicitada no terminal. Crie os consultores em /admin/ como usuários comuns, sem marcar acesso administrativo. Administradores usam contas com acesso administrativo. A senha não é armazenada nos arquivos do projeto.

Para executar os testes de carteira e importação

```powershell
.\.venv\Scripts\python.exe manage.py test crm
```
