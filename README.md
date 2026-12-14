# Backend-Indemin

<p align="center">
  <img src="assets/logo.svg" alt="Logo de la aplicación" width="110" />
</p>

[![Python](https://img.shields.io/badge/Python-3776ab?style=for-the-badge&labelColor=1e3a8a&logo=python&logoColor=white)](https://www.python.org) [![Flask](https://img.shields.io/badge/Flask-64748b?style=for-the-badge&labelColor=1e293b&logo=flask&logoColor=white)](https://flask.palletsprojects.com)

Backend de la plataforma **Indemin**: API REST en **Flask** para usuarios,
checklists y máquinas, consumida por el frontend [`adminweb`](https://github.com/barriagada666-collab/adminweb).

## Stack

- Python 3 · Flask · Flask-CORS · requests

## Estructura

```
backend/
├─ app.py              Aplicación Flask y registro de blueprints
├─ config.py           Configuración (puerto, CORS, etc.)
├─ api/                Blueprints: usuario, checklist, maquinas, update_checklist
├─ src/                Lógica y utilidades
└─ requirements.txt
```

## Instalación y ejecución

```sh
cd backend
pip install -r requirements.txt
python app.py
```

El servidor escucha por defecto en `http://localhost:5000`, que es el origen
que espera el frontend `adminweb`.
