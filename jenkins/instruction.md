# Instrucciones:
**Paso a paso:**
1. cd "tu_ruta"
2. docker compose pull
3. docker compose up -d
4. docker compose ps

***Nota:** Si todo va bien veras: Si todo va bien, verás el contenedor jenkins en estado Up.*

**Luego:**
- Navegador → http://localhost:8080
- Para ver la contraseña inicial:
```bash
docker exec -it jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
- Copias eso, lo pegas en la pantalla de Jenkins, instalas plugins recomendados y creas tu usuario admin.

- Instalar plugins recomendados.
- Plugins recomendados para devops-lab:
    - Docker Pipeline
    - Docker Commons
    - Maven Integration
    - Docker
    - SonarQube Scanner
    - Pipeline Utility Steps
    - Artifactory
---