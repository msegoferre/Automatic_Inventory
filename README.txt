Objetivo: Sistema que descubre automáticamente los equipos de una red, recopila información (SO, hardware, software instalado, puertos abiertos, usuarios) y la centraliza en una base de datos consultable vía web.

Stack propuesto:

- Descubrimiento y recolección: Python (con nmap, psutil, WMI/pywinrm para Windows, paramiko/SSH para Linux)
- Base de datos: PostgreSQL o SQLite (para empezar)
- API/Backend: FastAPI (Python)
- Frontend: HTML/CSS/JS básico o Vue.js/React si quieres profundizar
- Despliegue: Docker + Docker Compose