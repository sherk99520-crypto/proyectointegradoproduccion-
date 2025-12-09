# ======================================================
# INSTRUCCIONES PARA SUBIR A PYTHONANYWHERE
# ======================================================

## 1. CREAR CUENTA
- Ve a https://www.pythonanywhere.com
- Crea una cuenta gratuita (o de pago si necesitas más recursos)

## 2. SUBIR ARCHIVOS
### Opción A: Subir ZIP
1. Comprime la carpeta "proyecto integrado" en un archivo .zip
2. En PythonAnywhere, ve a "Files"
3. Crea una carpeta (ej: /home/tuusuario/teknetau)
4. Sube el .zip y descomprímelo con la consola Bash:
   ```bash
   cd /home/tuusuario/teknetau
   unzip proyecto_integrado.zip
   ```

### Opción B: Usando Git
1. Sube tu proyecto a GitHub
2. En la consola Bash de PythonAnywhere:
   ```bash
   cd /home/tuusuario
   git clone https://github.com/tuusuario/tu-repo.git teknetau
   ```

## 3. CREAR ENTORNO VIRTUAL
En la consola Bash:
```bash
cd /home/tuusuario/teknetau
python3 -m venv venv
source venv/bin/activate
pip install flask werkzeug openpyxl
```

## 4. CONFIGURAR WEB APP
1. Ve a la pestaña "Web"
2. Click en "Add a new web app"
3. Selecciona "Manual configuration"
4. Selecciona Python 3.10 (o la versión más reciente disponible)

## 5. CONFIGURAR WSGI
1. En la sección "Code", busca el link al archivo WSGI
2. Reemplaza todo el contenido con:

```python
import sys
import os

# Ruta a tu proyecto
project_home = '/home/TUUSUARIO/teknetau'
if project_home not in sys.path:
    sys.path.insert(0, project_home)

# Activar entorno virtual
activate_this = '/home/TUUSUARIO/teknetau/venv/bin/activate_this.py'
with open(activate_this) as f:
    exec(f.read(), {'__file__': activate_this})

# Variables de entorno (IMPORTANTE para seguridad)
os.environ['SECRET_KEY'] = 'GENERA_UNA_CLAVE_SEGURA_AQUI_123456789'
os.environ['FLASK_ENV'] = 'production'

from app import app as application
```

## 6. CONFIGURAR ARCHIVOS ESTÁTICOS
1. En la sección "Static files":
   - URL: /static/
   - Directory: /home/TUUSUARIO/teknetau/static

## 7. CONFIGURAR VIRTUALENV
En la sección "Virtualenv":
- Path: /home/TUUSUARIO/teknetau/venv

## 8. RECARGAR LA APP
Click en el botón verde "Reload" en la parte superior

## 9. VERIFICAR
Tu app estará disponible en: https://TUUSUARIO.pythonanywhere.com

# ======================================================
# NOTAS IMPORTANTES
# ======================================================

## Seguridad
- CAMBIA la SECRET_KEY por una clave única y segura
- Puedes generar una con: python -c "import secrets; print(secrets.token_hex(32))"

## Base de Datos
- SQLite funciona perfectamente en PythonAnywhere
- La base de datos se guardará en: /home/TUUSUARIO/teknetau/database/teknetau.db

## Credenciales por defecto
- Usuario: admin
- Contraseña: admin123
- ¡CAMBIA LA CONTRASEÑA INMEDIATAMENTE después del primer login!

## Logs
- Puedes ver los logs de error en: 
  /var/log/TUUSUARIO.pythonanywhere.com.error.log
- Logs de acceso en:
  /var/log/TUUSUARIO.pythonanywhere.com.access.log

## Si hay errores
1. Revisa los logs de error
2. Verifica que el path del entorno virtual es correcto
3. Asegúrate que todas las dependencias están instaladas
4. Verifica los permisos de la carpeta database

## Actualizar la app
1. Sube los nuevos archivos
2. Click en "Reload" en el panel Web
