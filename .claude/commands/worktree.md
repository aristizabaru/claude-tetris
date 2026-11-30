---
description: Crea un worktree en .trees/ y ejecuta ahí el requerimiento, aislado del código principal
argument-hint: <requerimiento>
---

# Requerimiento

$ARGUMENTS

Si el requerimiento está vacío, pídelo y no crees nada.

# Pasos

## 1. Elegir el nombre

Crea un `[nombre]` a partir del requerimiento: en kebab-case, solo minúsculas ASCII, números y guiones, de 2 a 5 palabras, que describa el cambio (por ejemplo, `pausa-con-menu`).

Revisa `git worktree list` y `git branch --all`. Si ya existe un worktree o una rama con ese nombre, no lo reutilices: añade un sufijo (`-2`, `-3`, ...).

## 2. Crear el worktree

Desde la raíz del repositorio principal:

```bash
git worktree add .trees/[nombre]
```

Esto crea además la rama `[nombre]` a partir del `HEAD` actual. Los cambios sin commit del directorio principal no pasan al worktree: si los hay (`git status`), avísalo.

Si el comando falla, muestra el error y detente. No trabajes sobre el código principal como alternativa.

## 3. Ejecutar el requerimiento

Empieza a implementarlo de inmediato, sin pedir confirmación, cumpliendo estas reglas de aislamiento:

- Lee, crea y edita archivos **solo** dentro de `.trees/[nombre]/`, usando rutas que apunten al worktree. No modifiques nada del directorio principal.
- Ejecuta los comandos dentro del worktree (`git -C .trees/[nombre] ...`, `node --check .trees/[nombre]/game.js`).
- No hagas commit, merge, push ni elimines el worktree a menos que el usuario o el requerimiento lo pidan.
- Respeta las convenciones de `CLAUDE.md`.

## 4. Informar

Al terminar, indica:

- El nombre y la ruta del worktree y su rama.
- Qué cambiaste y qué verificaste (y qué quedó sin verificar).
- Cómo probarlo: `open .trees/[nombre]/index.html`.
- Cómo descartarlo si no se quiere: `git worktree remove .trees/[nombre]` y `git branch -d [nombre]`.

Las peticiones de seguimiento sobre este requerimiento se siguen haciendo en el mismo worktree.
