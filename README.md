# Postman + Newman API Automation CI

[![Postman Newman API CI](https://github.com/PinoJoel/postman-newman-api-ci/actions/workflows/newman.yml/badge.svg)](https://github.com/PinoJoel/postman-newman-api-ci/actions/workflows/newman.yml)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman%20CLI-FF6C37?style=flat-square&logo=postman&logoColor=white)
![CI/CD](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

Automatización de colecciones de **Postman** ejecutadas por línea de comandos con **Newman**, generando reportes visuales enriquecidos (`newman-reporter-htmlextra`) e integradas en **GitHub Actions CI/CD**.

---

## 🎯 Cobertura de Pruebas

| ID | Escenario | Tipo | Validación Principal |
| :--- | :--- | :--- | :--- |
| **PM-01** | `GET /users` (Listado + Contrato) | Funcional / SLA | HTTP `200`, SLA `< 3s`, 10 registros, contrato JSON y captura dinámica de `firstUserId` |
| **PM-02** | `GET /users/{{firstUserId}}` (Encadenado) | Chaining / Integración | Uso de variable de entorno capturada, validación de ID y formato de email |
| **PM-03** | `GET /users/999999` (Inexistente) | Negativo | HTTP `404` y payload vacío `{}` |
| **PM-04** | `POST /posts` (Alta de recurso) | CRUD | HTTP `201`, eco de payload e ID numérico generado |

---

## 🗂️ Arquitectura del Proyecto

```text
postman-newman-api-ci/
├── .github/workflows/
│   └── newman.yml                                   # Pipeline CI/CD + artefacto HTML
├── collections/
│   └── jsonplaceholder_api.postman_collection.json  # Colección Postman v2.1 con assertions
├── environments/
│   └── prod.postman_environment.json                # Variables de entorno (baseUrl, SLA)
└── package.json
```

---

## 🚀 Cómo ejecutar localmente

```bash
# 1. Clonar el repositorio
git clone https://github.com/PinoJoel/postman-newman-api-ci.git
cd postman-newman-api-ci

# 2. Instalar Newman y el reporter HTML
npm install

# 3. Ejecutar la colección y generar el reporte HTML en reports/newman-report.html
npm test
```

---

👨‍💻 **Autor:** [Joel Pino](https://www.linkedin.com/in/pinojoe/) — QA Automation Engineer & SDET
