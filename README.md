# odoo-docker-laboratorio

Laboratorio técnico para el despliegue de Odoo v17 usando Docker Compose y administración desde VS Code. Este entorno permite testear, documentar y desarrollar módulos personalizados de forma aislada y reproducible.

---

## 🎯 Objetivo del Proyecto

Desplegar una instancia funcional de Odoo v17 en un entorno virtualizado usando Docker Compose, con administración desde VS Code, para fines de laboratorio, documentación y desarrollo técnico.

---

## 🧱 Arquitectura General

- **Frontend:** Interfaz web de Odoo accesible vía navegador
- **Backend:** Contenedores de Odoo y PostgreSQL
- **Persistencia:** Volúmenes Docker para base de datos y addons
- **Desarrollo:** VS Code con acceso a archivos locales y contenedores

---

## 🧩 Componentes Principales

| Componente              | Descripción |
|-------------------------|-------------|
| `odoo`                  | Imagen oficial de Odoo v17, expone el puerto 8069 |
| `db`                    | Contenedor de PostgreSQL como base de datos |
| `volumes`               | Persistencia de datos y rutas para addons personalizados |
| `docker-compose.yml`    | Archivo de orquestación de servicios |
| `VS Code`               | Editor para administrar archivos y contenedores |

---

## 🔄 Flujo de Trabajo

1. Instalación de Docker y Docker Compose en Ubuntu virtualizado
2. Creación del archivo `docker-compose.yml` con servicios `odoo` y `db`
3. Lanzamiento de contenedores con `docker-compose up`
4. Acceso a Odoo vía navegador en `localhost:8069`
5. Administración de archivos y contenedores desde VS Code
6. Preparación del entorno para desarrollo de módulos personalizados

---

## ⚙️ Decisiones Técnicas

- Uso de Docker para aislamiento, portabilidad y facilidad de reinicio
- Volúmenes para persistencia y desarrollo sin perder datos
- VS Code como entorno de desarrollo por su integración con Docker
- Separación clara entre servicios para facilitar mantenimiento

---

## ⚠️ Consideraciones

- Verificación de permisos para Docker (`sudo usermod -aG docker $USER`)
- Montaje correcto de rutas para addons personalizados
- Documentación de errores y soluciones para reproducibilidad
- Posibilidad de escalar el entorno para pruebas multiusuario

---

## 📁 Próximos pasos

- Crear y documentar un módulo personalizado de prueba
- Subir capturas y ejemplos al repositorio
- Redactar README técnico del módulo y su instalación

---

## ✍️ Autor

**Moisés C.J.**  
Estudiante de Ingeniería en Sistemas – FICCT UAGRM  
Apasionado por la resolución técnica, documentación clara y desarrollo modular

