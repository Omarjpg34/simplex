# Método Simplex — Problemas 3 y 8

Animación paso a paso del método simplex para los problemas de Investigación de Operaciones.

## Ver en línea

👉 **https://TU-USUARIO.github.io/simplex-io/**

## Contenido

- `index.html` — página completa con ambos problemas animados

## Cómo subir a GitHub Pages (paso a paso)

### 1. Crear el repositorio

1. Ve a [github.com](https://github.com) e inicia sesión
2. Clic en **New repository** (botón verde, arriba a la derecha)
3. Nombre: `simplex-io`
4. Visibilidad: **Public**
5. NO marques "Add a README" (ya tienes uno)
6. Clic en **Create repository**

### 2. Subir los archivos

**Opción A — Sin instalar nada (desde el navegador):**

1. En la página del repositorio recién creado, clic en **uploading an existing file**
2. Arrastra `index.html` y `README.md` a la zona de carga
3. En "Commit changes" escribe: `Agregar simplex animado`
4. Clic en **Commit changes**

**Opción B — Con Git (terminal):**

```bash
git init
git add .
git commit -m "Agregar simplex animado"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/simplex-io.git
git push -u origin main
```

### 3. Activar GitHub Pages

1. Ve a tu repositorio → **Settings** (pestaña de arriba)
2. En el menú izquierdo clic en **Pages**
3. En "Source" selecciona **Deploy from a branch**
4. Branch: **main** / carpeta: **/ (root)**
5. Clic en **Save**
6. Espera ~2 minutos y tu página estará en:
   `https://TU-USUARIO.github.io/simplex-io/`

## Créditos

TecNM · Instituto Tecnológico de Villahermosa  
Investigación de Operaciones
