services:
  - type: web
    name: consultoria-telefonia-movel-corporativa
    runtime: python
    plan: free
    buildCommand: pip install -r requirements.txt && python manage.py collectstatic --noinput
    startCommand: python manage.py migrate --noinput && python manage.py bootstrap_admin && gunicorn institucional.wsgi:application --bind 0.0.0.0:$PORT
    envVars:
      - key: DJANGO_DEBUG
        value: "0"
      - key: DJANGO_SECRET_KEY
        generateValue: true
      - key: DATABASE_URL
        sync: false
      - key: DJANGO_ADMIN_USERNAME
        value: ViniciusADM
      - key: DJANGO_ADMIN_PASSWORD
        sync: false
      - key: PYTHON_VERSION
        value: "3.12.12"
