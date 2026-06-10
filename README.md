# Docker Infrastructure

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

Infraestructura como código para el entorno DevSecOps. Levanta Jenkins master con dos nodos agentes (dev y staging) en una red interna con volumen persistente, usando un solo comando.

---

## Servicios

| Servicio | Imagen | Puerto | Descripción |
|----------|--------|--------|-------------|
| `jenkins-master` | jenkins/jenkins:lts | 8080, 50000 | Servidor Jenkins principal |
| `nodo-dev` | jenkins/ssh-agent | — | Agente para entorno de desarrollo |
| `nodo-staging` | jenkins/ssh-agent | — | Agente para entorno de staging |

---

## Requisitos

- Docker Desktop instalado
- Docker Compose v2+

---

## Levantar la infraestructura

```bash
docker compose up -d
```

## Detener la infraestructura

```bash
docker compose down
```

## Ver logs

```bash
docker compose logs -f
```

---

## Acceso a Jenkins

Una vez levantado, accede en: **http://localhost:8080**

---

## Arquitectura de Red

```
jenkins-net (red interna)
├── jenkins-master  → 172.19.0.2  (puerto 8080 expuesto)
├── nodo-dev        → 172.19.0.3
└── nodo-staging    → 172.19.0.4
```

Volumen persistente: `jenkins-data` → `/var/jenkins_home`

---

## Relación con otros repositorios

El pipeline DevSecOps que corre sobre esta infraestructura está en [jenkins-devsecops-pipeline](https://github.com/Yoselin-C/jenkins-devsecops-pipeline).

---

## Contacto

**Yulisa Calo**  
Systems Engineering Student — Universidad Mariano Gálvez de Guatemala  
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Yoselin-C)
