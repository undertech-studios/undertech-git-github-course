# 📘 Módulo 1: Fundamentos y Arquitectura Local

> **Curso Práctico de Git y GitHub** | *Undertech Studios*  
> **Nivel**: Principiante | **Módulo**: 1 de 4  

---

## 🎯 Objetivos de Aprendizaje

Al finalizar este módulo serás capaz de:
1. Distinguir con claridad entre **Git** (sistema de control de versiones local y distribuido) y **GitHub** (plataforma remota de colaboración en la nube).
2. Comprender la arquitectura de las **3 áreas locales de Git** (*Working Tree*, *Staging Area* y *Repositorio .git*).
3. Configurar tu identidad de autor y ejecutar tus primeros comandos esenciales (`git config`, `git init`, `git status`, `git add`, `git commit` y `git log`).

---

## 🧠 1. Conceptos Fundamentales: Git vs. GitHub

* **Git**: Es un sistema de control de versiones distribuido creado por Linus Torvalds en 2005. Opera principalmente en local y registra la evolución de tu proyecto mediante instantáneas (*snapshots*) en lugar de simples deltas o diferencias de archivos.
* **GitHub**: Es una plataforma en la nube que aloja repositorios de Git. Añade herramientas de colaboración social como *Pull Requests*, *Issues*, gestión de permisos y automatizaciones (*GitHub Actions*).

| Característica | Git | GitHub |
| :--- | :--- | :--- |
| **Entorno** | Local (tu ordenador) | Remoto (nube / servidores de GitHub) |
| **Conexión** | Funciona 100% offline | Requiere acceso a internet |
| **Función principal** | Trazar el historial de cambios mediante commits | Alojar repositorios, colaborar en equipo y revisar código |
| **Comandos / Herramienta** | Terminal / CLI (`git init`, `git commit`) | Interfaz Web, Pull Requests, Issues, Actions |

---

## 🏗️ 2. La Arquitectura de las 3 Áreas Locales

Cuando trabajas en local, Git organiza tus archivos en tres espacios o estados distintos:

```text
+-----------------------+        git add        +------------------------+      git commit      +------------------------+
|  Working Tree         |  ------------------>  |  Staging Area (Index)  |  ----------------->  |  Repository (.git)     |
|  (Directorio Trabajo) |                       |  (Zona de Preparación) |                      |  (Historial Commits)   |
+-----------------------+                       +------------------------+                      +------------------------+
```

1. **Directorio de Trabajo (*Working Tree*)**: La carpeta visible de tu sistema de archivos donde editas, creas y borras archivos en tu editor de código (VS Code, etc.).
2. **Área de Preparación (*Staging Area / Index*)**: Una zona intermedia donde seleccionas explícitamente qué cambios específicos formarán parte del próximo *commit*.
3. **Repositorio (*Historial de Commits / .git*)**: La base de datos oculta (directorio `.git/`) donde Git guarda de forma permanente el historial de fotos (*snapshots*) de tu proyecto.

---

## 💻 3. Comandos Esenciales del Módulo 1

### A. Configuración de Identidad (Obligatorio antes del primer commit)
```bash
# Configurar tu nombre de usuario global
git config --global user.name "Tu Nombre Completo"

# Configurar tu correo electrónico (asociado a tu cuenta de GitHub)
git config --global user.email "tu.email@ejemplo.com"

# Verificar la configuración activa
git config --list
```

### B. Creación del Repositorio e Inicialización
```bash
# Crear una nueva carpeta para el proyecto
mkdir mi-primer-proyecto
cd mi-primer-proyecto

# Inicializar un repositorio Git (crea la carpeta oculta .git)
git init
```

### C. Flujo de Confirmación de Cambios
```bash
# Consultar el estado del directorio de trabajo y del staging
git status

# Preparar un archivo específico para el commit
git add README.md

# Preparar TODOS los archivos modificados y nuevos
git add .

# Guardar la instantánea en el historial local
git commit -m "Initial commit: agrega estructura inicial"

# Consultar el historial de commits compacto
git log --oneline
```

---

## 🔗 4. Recursos del Módulo y Siguientes Pasos

* 📚 **Teoría en Google Drive (Solo Lectura)**:
  * `📄 Leccion_01_Git_vs_GitHub.pdf`: Explicación detallada y comparativa.
  * `📄 Leccion_02_Instalacion_y_Configuracion.pdf`: Guía de instalación en Windows, macOS y Linux + comandos iniciales.
  * `🎥 Video_01_Conceptos_Principales.mp4`: Video explicativo animado (disponible en Studio).

* 🛠️ **Práctica Activa en GitHub**:
  * Dirígete a la carpeta `ejercicios/modulo-01-init-add-commit/` de este Monorepo para resolver el primer reto práctico interactivo.

---

<p align="center">
  <b>Undertech Studios</b> • <i>Curso Práctico de Git y GitHub</i>
</p>
