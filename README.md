**HMO Consultores y Auditores — Web Django ABP6
**
Aplicación web desarrollada con Django como parte del proyecto ABP6, orientada a la presentación de servicios contables y auditoría para PYMES, junto con la captación de potenciales clientes mediante formulario de contacto.

---

## Objetivo

Desarrollar una solución web funcional que permita:

- Presentar servicios profesionales de HMO Consultores
- Captar clientes potenciales mediante formulario
- Almacenar información en base de datos
- Gestionar contactos desde panel administrativo

---

## Descripción del sistema

El sistema funciona bajo el flujo:
Usuario → Navegación web → Formulario → Base de datos → Panel Admin → Gestión de cliente


Incluye:

- Página de inicio
- Página de servicios
- Página de contacto con formulario funcional
- Botón directo a WhatsApp
- Simulación de envío de correo automático
- Panel de administración Django

---

## Tecnologías utilizadas

- Python 3
- Django
- SQLite
- HTML5
- CSS3
- Visual Studio Code

---

## Estructura del proyecto
hmo_project/
│
├── hmo_project/ # Configuración principal
├── core/ # App principal
│ ├── models.py
│ ├── views.py
│ ├── admin.py
│
├── templates/ # HTML
├── static/ # CSS
├── db.sqlite3
├── manage.py
└── requirements.txt

---

## Instalación y ejecución
### 1. Clonar repositorio

```bash
git clone <tu-repo>
cd hmo_project
## 2. Crear entorno virtual
python -m venv venv
venv\Scripts\activate

## 3. Instalar dependencias
pip install -r requirements.txt

## 4. Migraciones
python manage.py makemigrations
python manage.py migrate

## 5. Crear superusuario
python manage.py createsuperuser

## 6. Ejecutar servidor
python manage.py runserver

Abrir en navegador:
http://127.0.0.1:8000
