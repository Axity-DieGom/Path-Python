# Laboratorio #1

## Descripción

En este laboratorio se configuró el entorno inicial para desarrollar proyectos en Python

### Comandos realizadas

Instalar el manejador de paquetes Poetry:
```
pip install poetry
```

Crear el directorio con una estructura de carpetas inicial, adicionalmente, generar el "pyproject.toml" donde se guardan las dependencias del proyecto:
```
poetry new laboratorio-01
```

Instalar las dependencias solicitadas:
```
poetry add --group dev black isort ruff mypy pre-commit
```

Una vez configurado el hook del pre-commit se añade los cambios en el stage y se lanza el comando:
```
pre-commit run --all-files
```

Una vez lanzado saldrán los posibles errores que tiene el proyecto.