# 🤝 Módulo 3: Registro de Colaboradores de la Comunidad

¡Bienvenido/a al **Reto Práctico de Colaboración** del **Curso de Git y GitHub de Undertech Studios**!

El objetivo de este ejercicio es aplicar de manera real y práctica los conceptos aprendidos en el **Módulo 3**: hacer un **Fork** de un repositorio, trabajar en una **Rama secundaria**, realizar un **Commit** y proponer tus cambios mediante una **Pull Request (PR)**.

---

## 🎯 Instrucciones del Reto (Paso a Paso)

Sigue estos 6 sencillos pasos para agregar tu nombre a la tabla de la comunidad:

### Paso 1: Haz un Fork del Repositorio
En la parte superior derecha del repositorio oficial en GitHub, haz clic en el botón `Fork`.

### Paso 2: Clona tu Fork a tu máquina local
Abre tu terminal y clona tu versión del repositorio:
```bash
git clone git-repository-url
cd undertech-git-github-course
```

### Paso 3: Crea una rama propia
```bash
git switch -c feature/mi-nombre
```

### Paso 4: Registra tus datos en este archivo
Añade una fila al final de la Tabla de Colaboradores.

### Paso 5: Guarda y sube tus cambios
```bash
git add comunidad/colaboradores.md
git commit -m "feat: agregar usuario a colaboradores"
git push origin feature/mi-nombre
```

### Paso 6: Abre una Pull Request (PR)
Ve a tu repositorio en GitHub y haz clic en Compare and pull request.

---

## 👥 Tabla Oficial de Colaboradores

| Nombre / Apodo | Usuario de GitHub | Fecha de Ingreso | Mensaje / Proyecto Destacado |
| :--- | :--- | :--- | :--- |
| **Undertech Studios** | `@undertech-studios` | 2026-11-28 | 🚀 Creadores del curso. ¡Bienvenidos a la comunidad! |
| *Tu Nombre Aquí* | `@tu_usuario` | YYYY-MM-DD | Escribe aquí tu saludo o proyecto... |

