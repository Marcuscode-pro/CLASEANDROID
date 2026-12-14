<div align="center">

# Registro de personas en Android con SQLite

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

![Periodo](https://img.shields.io/badge/Periodo-2026--2-blue?style=flat-square) ![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=flat-square) ![Commits](https://img.shields.io/github/commit-activity/t/Marcuscode-pro/CLASEANDROID?style=flat-square&label=Commits)

</div>

---

## Capturas / Demo

<p align="center">
  <img src="docs/screenshots/main.png" alt="Vista principal" width="750">
</p>

> Pantalla de registro y listado de personas.

## Funcionalidad

- [x] **Proyecto base:** creación de la aplicación Android [Commit](https://github.com/Marcuscode-pro/CLASEANDROID/commit/efcebfe)
- [x] **Registro y listado:** formulario para guardar nombre y apellido en SQLite y pantalla de listado [Commit](https://github.com/Marcuscode-pro/CLASEANDROID/commit/587c394)
- [x] **Mejoras de interfaz:** rediseño de las pantallas de registro y listado [Commit](https://github.com/Marcuscode-pro/CLASEANDROID/commit/d75fba5)

## Tecnologías

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)

`Java` | `Android` | `SQLite` | `Gradle`

## Ejecución

```bash
# Instrucciones paso a paso
git clone https://github.com/Marcuscode-pro/CLASEANDROID.git
cd CLASEANDROID
# 1. Abrir la carpeta en Android Studio
# 2. Esperar la sincronización de Gradle
# 3. Ejecutar en un emulador o dispositivo con el botón Run
```

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 5 |
| Issues/PRs fusionados | 1/1 |
| Cobertura de pruebas | No aplica (sin pruebas automatizadas) |
| Última actualización | 2026-12-14 |

## Reflexión y Aprendizajes

- **Habilidades desarrolladas:** Crear una app móvil con actividades, formularios y almacenamiento local.
- **Qué funcionó bien:** Separar la definición de la tabla (`FeedReaderContract`) del acceso a datos (`FeedReaderDbHelper`).
- **Qué se podría mejorar:** Corregir la sentencia `CREATE TABLE`: falta un espacio antes de `TEXT` en la columna `apellido`, y eso cambia el nombre de la columna.
- **Conceptos clave aplicados de la materia:** Programación orientada a objetos en Java, eventos de interfaz y persistencia con SQL.
