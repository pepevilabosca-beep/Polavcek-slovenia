# Polavček / POLAVI — sitio estático

Este directorio contiene **un solo archivo** (`index.html`) listo para **GitHub Pages**: diseño Polavček, SL/EN, mapa de tiendas (Leaflet) y contenido incrustado (CSS, JS e imágenes en data URI).

## Nuevo repositorio en GitHub

1. En GitHub: **New repository** → nombre (por ejemplo `polavi-web` o `polavcek-stran`).
2. **No** marques “Add a README” si vas a subir esta carpeta (evita conflicto al primer push).
3. En tu Mac, en esta carpeta `polavi-github`:

```bash
cd /ruta/a/polavi-github
git init -b main
git add index.html README.md
git commit -m "Sitio estático Polavček para GitHub Pages"
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

## Activar GitHub Pages

En el repositorio: **Settings → Pages → Build and deployment**

- **Source:** Deploy from a branch  
- **Branch:** `main` / **folder:** `/ (root)`  
- Guardar.

La web quedará en:

`https://TU_USUARIO.github.io/TU_REPO/`

*(La primera vez puede tardar uno o dos minutos.)*

## Ver en local

Abre `index.html` en el navegador o:

```bash
python3 -m http.server 8080
```

y entra en `http://localhost:8080`.
