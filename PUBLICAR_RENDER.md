# Publicação no Render

O pacote contém o código Django e o arquivo render.yaml. O arquivo privado de contatos não faz parte do pacote.

## 1. GitHub

Extraia o ZIP no computador. Crie um repositório privado no GitHub e envie os arquivos extraídos, mantendo a estrutura. O arquivo render.yaml deve ficar na raiz, junto de manage.py. Não envie a base de contatos, banco local ou senhas.

## 2. PostgreSQL

Crie um projeto em https://neon.com/ no plano gratuito e copie a URL de conexão PostgreSQL apresentada no painel. Guarde-a para a etapa seguinte.

## 3. Render

Em https://render.com/ abra Blueprints e crie uma nova instância usando o repositório do GitHub. O Render lê render.yaml e solicita os valores de DATABASE_URL e DJANGO_ADMIN_PASSWORD. Use a URL do Neon e uma senha forte e exclusiva para a conta ViniciusADM. A senha informada precisa passar pela validação padrão do Django.

Aplique o Blueprint e acompanhe os logs até o serviço ficar ativo. O plano Free pode suspender o serviço por inatividade e tem limites de uso.

## 4. Primeiro acesso

Abra a URL onrender.com fornecida pelo Render e entre em /login/. Depois da criação da conta, remova DJANGO_ADMIN_PASSWORD das variáveis do serviço e faça uma nova implantação para que a senha inicial deixe de ser necessária no ambiente. O comando de inicialização não altera contas existentes.

## 5. Contatos

No CRM, abra Importar e selecione a base TSV original que ficou no computador. Depois use Distribuir para atribuir contatos aos consultores e ao dia desejado. Crie os consultores em /admin/ como usuários comuns.

O código foi preparado para implantação. Execute os testes antes de usar dados reais. O serviço gratuito é indicado para demonstração e pode ficar indisponível enquanto desperta.
