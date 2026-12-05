# 🐳 Flask + Docker

Ejercicio de contenerización: una API mínima en **Flask** empaquetada con Docker y Docker Compose.

## 🚀 Uso

```bash
git clone https://github.com/josuearizah/docker.git
cd docker
docker build -t flask-hola .
docker run -p 5000:5000 flask-hola
```

Abre http://localhost:5000 (rutas: `/`, `/index`, `/index2`).

Con Compose: `docker compose -f Docker-compose.yml up --build`

## 🧰 Tecnologías

Python 3.13 · Flask · Docker · Docker Compose
