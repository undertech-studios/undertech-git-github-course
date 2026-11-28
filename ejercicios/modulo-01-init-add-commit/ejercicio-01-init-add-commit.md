# 🛠️ Ejercicio Práctico 01: Tu Primer Commit Local

¡Bienvenido/a al primer ejercicio práctico del curso! En este reto aprenderás a utilizar los comandos fundamentales de Git para inicializar un proyecto, rastrear cambios en el área de preparación (*Staging Area*) y guardar tu primera instantánea (*Commit*).

---

## 🎯 Objetivos del Ejercicio

1. Entender el flujo entre el **Working Tree**, el **Staging Area** y el **Repositorio Local**.
2. Practicar la selección de archivos con `git add`.
3. Crear un commit atómico con un mensaje descriptivo mediante `git commit -m`.
4. Inspeccionar el historial de cambios con `git log`.

---

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de haber configurado tu identidad global en Git. Si aún no lo has hecho en tu terminal, ejecuta:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

---

## 🚀 Instrucciones Paso a Paso

### Paso 1: Navega hasta la carpeta del ejercicio
Abre tu terminal (en VS Code o GitHub Codespaces) y ve a esta carpeta:

```bash
cd ejercicios/modulo-01-init-add-commit
```

### Paso 2: Comprueba el estado actual
Consulta el estado de tu directorio de trabajo para ver los archivos pendientes de rastrear (*untracked*):

```bash
git status
```
> 💡 *Verás que el archivo `app-inicial.js` aparece marcado en rojo porque Git aún no lo está rastreando.*

### Paso 3: Mueve el archivo al Staging Area
Añade `app-inicial.js` al área de preparación para indicarle a Git que formará parte de tu próxima instantánea:

```bash
git add app-inicial.js
```

Comprueba de nuevo el estado con `git status`. ¡Verás que el archivo ahora aparece en verde (*Staged*)!

### Paso 4: Crea tu primer Commit
Guarda la instantánea en tu historial local con un mensaje claro y descriptivo siguiendo las buenas prácticas:

```bash
git commit -m "feat: agrega script inicial de bienvenida"
```

### Paso 5: Verifica el historial
Comprueba que tu commit se ha registrado correctamente consultando el historial simplificado:

```bash
git log --oneline
```

---

## ✅ ¿Cuándo está completado este ejercicio?
El ejercicio estará superado cuando al ejecutar `git status` recibas el mensaje:  
`nothing to commit, working tree clean` y tu commit aparezca en el historial con su identificador único (*Hash*).

---

👉 **Siguiente paso**: Una vez completado este reto, estarás listo/a para pasar al Módulo 2 y aprender a trabajar con ramas y resolver conflictos.
