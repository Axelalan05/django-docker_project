```markdown
# Django Docker Project - Guía de Aprendizaje

## 📋 Descripción del Proyecto

Este proyecto configura un entorno de desarrollo Django utilizando Docker y Docker Compose, permitiendo un desarrollo aislado y reproducible.

## 🏗️ Estructura del Proyecto

```
DJANGO-PROJECT/
├── .idea/                          # Configuración del IDE
├── config/
│   └── django-image/
│       ├── Dockerfile              # Imagen personalizada de Django
│       └── requirements.txt        # Dependencias de Python
├── src/
│   └── django/
│       └── app/                    # Proyecto Django
│           ├── __pycache__/
│           ├── __init__.py
│           ├── asgi.py
│           ├── settings.py
│           ├── urls.py
│           └── wsgi.py
├── db.sqlite3                      # Base de datos SQLite
├── manage.py                       # Utilidad de Django
├── docker-compose.yml              # Orquestación de contenedores
└── Readme.md                       # Este archivo
```

## 🐳 Conceptos de Docker

### Dockerfile

El `Dockerfile` define cómo se construye la imagen de Docker:

```dockerfile
FROM python:3.12-bookworm           # Imagen base de Python
RUN apt-get update && ...           # Instala dependencias del sistema
WORKDIR /usr/src/app                # Define el directorio de trabajo
RUN pip install --upgrade pip       # Actualiza pip
COPY requirements.txt ./            # Copia archivo de requisitos
RUN pip install -r requirements.txt # Instala dependencias Python
EXPOSE 8000                         # Expone el puerto 8000
RUN django-admin startproject app . # Crea proyecto Django
CMD ["python", "manage.py", ...]    # Comando por defecto
```

**Componentes importantes:**
- **python:3.12-bookworm**: Versión específica de Python sobre Debian
- **libgdal-dev**: Librería para datos geoespaciales
- **graphviz**: Para generación de gráficos y visualizaciones
- **WORKDIR**: Todo el código se ejecuta desde `/usr/src/app`

### docker-compose.yml

Orquesta múltiples contenedores y sus configuraciones:

```yaml
services:
  django:
    image: django-project          # Nombre de la imagen
    build:
      context: ./config/django-image  # Dónde está el Dockerfile
    volumes:
      - ./src/django:/usr/src/app:delegated  # Sincronización de código
    ports:
      - "8000:8000"                # Mapeo de puertos (host:contenedor)
    networks:
      - red                        # Red personalizada
```

**Conceptos clave:**
- **volumes**: Sincroniza código local con el contenedor (desarrollo en vivo)
- **ports**: `host:container` - accedes desde `localhost:8000`
- **networks**: Permite comunicación entre contenedores
- **delegated**: Optimización de rendimiento para volúmenes en Mac/Windows

## 🚀 Comandos Fundamentales

### Construcción e Inicio

```bash
# Construir imagen y levantar contenedores
docker-compose up --build

# Levantar en segundo plano (detached)
docker-compose up -d

# Reconstruir imagen sin caché
docker-compose build --no-cache
```

### Gestión de Contenedores

```bash
# Ver contenedores activos
docker-compose ps

# Ver logs en tiempo real
docker-compose logs -f

# Ver logs de un servicio específico
docker-compose logs -f django

# Detener contenedores
docker-compose stop

# Detener y eliminar contenedores
docker-compose down

# Detener y eliminar contenedores, volúmenes e imágenes
docker-compose down -v --rmi all
```

### Ejecutar Comandos en el Contenedor

#### Método 1: Bash Interactivo
```bash
# Abrir terminal dentro del contenedor
docker-compose run django bash

# Una vez dentro, puedes ejecutar:
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py shell
exit  # Para salir
```

#### Método 2: Comandos Directos
```bash
# Ejecutar comando sin entrar al contenedor
docker-compose run django python manage.py migrate

# Con el contenedor ya corriendo
docker-compose exec django python manage.py createsuperuser
```

**Diferencia entre `run` y `exec`:**
- **run**: Crea un NUEVO contenedor temporal
- **exec**: Ejecuta en un contenedor YA EXISTENTE (más rápido)