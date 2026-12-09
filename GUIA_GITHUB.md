# Publicación y actualización desde VSC

## 1. Carpeta de entrega

Abrir en VSC la carpeta `Entrega_GitHub_Competencia02Final`. Los archivos principales son `Competencia02Final.ipynb`, `README.md` y `requirements_R.txt`. El notebook contiene las salidas reales de Competencia02 y el código completo de reproducción.

## 2. Primera publicación

1. Abrir Terminal → Nueva terminal y comprobar Git con `git --version`.
2. Si la carpeta todavía no tiene repositorio, ejecutar `git init -b main`.
3. Configurar la identidad local con `git config user.name "Nombre"` y `git config user.email "Correo"`.
4. Seleccionar los archivos con `git add Competencia02Final.ipynb README.md requirements_R.txt .gitignore`.
5. Guardar la versión con `git commit -m "Entrega inicial de Competencia02Final"`.
6. Pulsar Ctrl+Shift+P y seleccionar **Publish to GitHub**.
7. Iniciar sesión, indicar el nombre del repositorio y seleccionar la visibilidad. La opción pública permite acceder mediante el enlace sin una invitación individual.
8. Abrir el repositorio en GitHub y verificar la presencia de los archivos y los resultados del notebook.

[Guía oficial de VSC](https://code.visualstudio.com/docs/sourcecontrol/quickstart).

## 3. Actualizaciones posteriores

Editar el archivo dentro de la carpeta conectada a GitHub y guardar con Ctrl+S. Ejecutar:

```bash
git add Competencia02Final.ipynb README.md GUIA_GITHUB.md
git commit -m "Actualizo redaccion e indicadores"
git push origin main
```

Si solo cambia el notebook, basta con incluir ese archivo en `git add`. Guardar en VSC actualiza el archivo local; `git push` publica los cambios guardados en Git.

## 4. Enlace de entrega

Abrir la página principal del repositorio y copiar la dirección del navegador. Para compartir el notebook directamente, abrir ese archivo y copiar su dirección. El enlace del repositorio se mantiene después de las actualizaciones.

La vista de GitHub muestra el código y los resultados guardados; no ejecuta entrenamientos. [Visualización de notebooks](https://docs.github.com/en/repositories/working-with-files/using-files/working-with-non-code-files#working-with-jupyter-notebook-files-on-github).
