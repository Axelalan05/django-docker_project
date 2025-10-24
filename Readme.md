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
└── README.md                       # Este archivo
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

# Detener contenedores
docker-compose stop

# Detener y eliminar contenedores
docker-compose down

# Detener y eliminar todo (contenedores, volúmenes, imágenes)
docker-compose down -v --rmi all
```

### Ejecutar Comandos en el Contenedor

```bash
# Abrir terminal dentro del contenedor
docker-compose run django bash

# Ejecutar comando sin entrar al contenedor
docker-compose run django python manage.py migrate

# Con el contenedor ya corriendo (más rápido)
docker-compose exec django python manage.py createsuperuser
```

**Diferencia entre `run` y `exec`:**
- **run**: Crea un NUEVO contenedor temporal
- **exec**: Ejecuta en un contenedor YA EXISTENTE (más rápido)

## 🛠️ Comandos Django Útiles

### Migraciones
```bash
# Crear y aplicar migraciones
docker-compose run django python manage.py makemigrations
docker-compose run django python manage.py migrate
```

### Aplicaciones y Base de Datos
```bash
# Crear nueva app
docker-compose run django python manage.py startapp nombre_app

# Crear superusuario
docker-compose run django python manage.py createsuperuser

# Abrir shell de Django
docker-compose run django python manage.py shell
```

### Testing
```bash
# Ejecutar tests
docker-compose run django python manage.py test

# Verificar el proyecto
docker-compose run django python manage.py check
```

## 🧪 Comandos para Experimentar

```bash
# Explorar el contenedor
docker-compose run django bash
docker-compose run django ls -la

# Ver información del sistema
docker-compose run django python --version
docker-compose run django pip list

# Inspección de Docker
docker-compose ps -a
docker stats
docker network ls
docker volume ls

# Limpieza
docker container prune
docker image prune
docker system prune -a  # ¡CUIDADO! Elimina todo

# Debugging con logs
docker-compose logs --tail=100 -f django
```

## 📝 Flujo de Trabajo Típico

1. **Inicio del día:**
   ```bash
   docker-compose up -d
   ```

2. **Crear una nueva funcionalidad:**
   ```bash
   docker-compose exec django python manage.py startapp nueva_app
   # Editar código localmente
   docker-compose exec django python manage.py makemigrations
   docker-compose exec django python manage.py migrate
   ```

3. **Probar cambios:**
   ```bash
   docker-compose logs -f
   # Navegar a http://localhost:8000
   ```

4. **Ejecutar tests:**
   ```bash
   docker-compose run django python manage.py test
   ```

5. **Fin del día:**
   ```bash
   docker-compose down
   ```

## 🔍 Solución de Problemas

### El contenedor no inicia
```bash
# Ver logs detallados
docker-compose logs django

# Reconstruir imagen
docker-compose build --no-cache
docker-compose up
```

### Cambios no se reflejan
```bash
# Verificar volúmenes
docker-compose config

# Reiniciar contenedor
docker-compose restart django
```

### Limpiar completamente
```bash
docker-compose down -v
docker-compose build --no-cache
docker-compose up
```

## 🎓 Conceptos Avanzados

### Volúmenes Delegados
- `:delegated` mejora el rendimiento en Mac/Windows
- Permite ligeros retrasos en sincronización
- Ideal para desarrollo donde el contenedor escribe frecuentemente

### Redes Docker
- Los contenedores en la misma red pueden comunicarse por nombre
- Aislamiento de otros proyectos Docker
- Útil para agregar bases de datos, Redis, etc.

### Multi-stage Builds
Para producción, considera usar builds de múltiples etapas:
```dockerfile
# Etapa de construcción
FROM python:3.12 as builder
# ... instalar dependencias

# Etapa de producción
FROM python:3.12-slim
COPY --from=builder ...
```

## 📚 Recursos Adicionales

- [Documentación oficial de Django](https://docs.djangoproject.com/)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Reference](https://docs.docker.com/compose/compose-file/)
- [Django Best Practices](https://django-best-practices.readthedocs.io/)

## ⚡ Tips Rápidos

- Usa `docker-compose exec` en lugar de `run` cuando el contenedor ya está corriendo
- Agrega `--rm` a `docker-compose run` para eliminar contenedores temporales automáticamente
- Usa `.dockerignore` para excluir archivos innecesarios de la imagen
- Mantén los logs limpios con `docker-compose logs --tail=50`

## 🚀 Inicio Rápido

```bash
# 1. Clonar el repositorio
git clone https://github.com/Axelaian05/django-docker_project.git
cd django-docker_project

# 2. Levantar el proyecto
docker-compose up --build

# 3. Acceder a la aplicación
# Abrir navegador en http://localhost:8000

# 4. Crear superusuario (en otra terminal)
docker-compose exec django python manage.py createsuperuser
```

---

**¡Feliz desarrollo con Django y Docker! 🐳🎉**