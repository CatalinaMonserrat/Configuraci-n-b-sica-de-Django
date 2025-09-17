# Proyecto Django – M6_AE2_ABP

Primer proyecto en Django, mostrando un template inicial en la ruta principal.

# Cómo ejecutar
Crear entorno virtual y activarlo
```bash
python -m venv .venv
.venv\Scripts\activate     # Windows
source .venv/bin/activate  # Mac/Linux
```
Instalar dependencias
```bash
pip install django
```
Migraciones e iniciar servidor
```bash
python manage.py migrate
python manage.py runserver
```

Abrir en el navegador:
👉 http://127.0.0.1:8000/

Estructura básica
mysite/
├─ manage.py
└─ mysite/
   ├─ settings.py
   ├─ urls.py
   └─ templates/
      └─ home.html


✅ Al acceder a / se muestra el template home.html.
