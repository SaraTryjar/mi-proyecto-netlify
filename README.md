
# Mi Proyecto Netlify

Proyecto estático mínimo (HTML + CSS + JS) para desplegar en Netlify.

## Estructura
- `index.html`: Página principal con un botón que muestra una alerta.
- `styles.css`: Estilos básicos.

## Pasos rápidos

### 1) Crear repositorio en GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/mi-proyecto-netlify.git
git push -u origin main
```

### 2) Desplegar en Netlify (Import from Git)
1. Inicia sesión en Netlify.
2. Add new site → Import an existing project.
3. Conecta con GitHub y selecciona el repo `mi-proyecto-netlify`.
4. Branch to deploy: `main`.
5. Build command: (vacío para sitio estático).
6. Publish directory: (raíz del proyecto).
7. Deploy site.
```

