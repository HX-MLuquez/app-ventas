# Introducción a Git y GitHub

---

# **Git desde cero**

> “Git es un sistema de control de versiones. Nos permite registrar cambios, volver atrás y trabajar de forma segura. Git maneja 3 estados: Working Tree (Árbol de trabajo, es el lugar donde editamos los archivos, aquí trabajamos libremente sin usar Git todavía), Staging Area (Área de preparación, donde preparamos los cambios para el commit, usando git add) y Repository (Repositorio, donde se guardan los commits, con git commit).”

### **Ejemplo: Paso a paso**

1. **Crear carpeta**

```
mkdir app-ventas
cd app-ventas
```

2. **Inicializar Git**

```
git init
```

(Se muestra ".git" en VS Code)

3. **Crear archivo README e insertar nueva etiqueta** (Working Tree)

```html
<h2>Vamos a ingresar una nueva etiqueta desde la rama master</h2>
```

4. **git status → muestra untracked files**

```bash
git status
```

5. **Agregar al staging** (Staging Area)

```bash
git add README.md
```

o

```bash
git add .
```

6. **Commit**

```bash
git commit -m "Primer commit: agrega README y etiqueta h2"
```

> “Acá vemos el flujo completo: edito → agrego al staging → confirmo con un commit.”

```bash
git log --oneline
```

---

# **Ramas**

> “Las ramas nos permiten trabajar en nuevas funcionalidades sin romper la rama principal.”
> “La rama principal suele llamarse main o master. Crear una rama es como clonar el proyecto para hacer cambios aislados.”
> “Luego, podemos unir esos cambios con la rama principal usando merge.”

### **Ejemplo:**

1. Crear una rama:

- Hay varias maneras, primero solo crear la rama y luego nos pasamos a ella:

```bash
git branch nueva-rama
git switch nueva-rama
```

o

```bash
git branch nueva-rama
git checkout nueva-rama
```

- O directamente crear y cambiar:

```bash
git switch -c feature-header
```

o

```bash
git checkout -b feature-header
```

2. Editar el archivo index.html en la nueva rama:

```bash
<div>
  <h2>Nueva sección desde feature-header</h2>
  <p>Esta es una nueva sección agregada en la rama feature-header.</p>
</div>
```

3. Add + Commit:

```bash
git add .
git commit -m "Feature: agrega nueva sección desde feature-header"
```

4. Volver a master/main:

```bash
git switch master
```

5. Editar en master/main:

```bash
<div>
  <h2>Aclaración desde main</h2>
  <p>Esta es una aclaración agregada en la rama main.</p>
</div>
```

6. Commit en master/main:

```bash
git commit -am "Master: agrega aclaración final desde rama master"
```

7. Merge:

```bash
git merge feature-header
```

**Vamos a ver aparecer un conflicto**, perfecto, veamos cómo resolverlo:

- Mostrar conflicto en VS Code
- Resolver eliminando marcadores
- Volver a commit

> “Esto es un conflicto. Son comunes. Git no sabe qué línea conservar, así que nosotros debemos decidir.”

---

Esto fue una introducción rápida a Git, ramas y commits. Luego veremos cómo conectar esto con GitHub.

---

---

---

---

---

---

---

---

# **GitHub y repositorio remoto**

> “GitHub nos permite subir nuestro código para colaborar con otros. Veamos cómo conectar nuestro repo local con uno remoto.”

### **Ejemplo:**

1. En GitHub → New Repository

   - Nombre: demo-git
   - No agregar README

2. Copiar comando de GitHub:

```bash
git remote add origin https://github.com/usuario/demo-git.git
```

3. Push inicial:

```bash
git push -u origin main
```

- La -u es para setear la rama upstream. Esto nos permite en futuros pushes solo usar `git push` como `git pull` y no tener que especificar la rama y el remoto cada vez cual `git push origin main`.

4. Mostrar cómo GitHub se actualiza automáticamente.

---

### **Extra: Crear un Pull Request**

1. Crear rama en GitHub o local:

```bash
git switch -c fix-typo
echo "Typo fix" >> README.md

git add .
git commit -am "Fix: agrega aclaración final"
git push -u origin fix-typo
```

2. En GitHub → **Compare & pull request**

> “Los pull requests permiten revisar código antes de integrarlo. Es la base de cualquier flujo profesional.”

---

> “Listo. Vimos Git básico, ramas y GitHub. Con esta base ya podemos empezar a trabajar en equipo y manejar versiones de nuestro código.”

---

---

---

---

---
