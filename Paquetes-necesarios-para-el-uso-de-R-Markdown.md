# R and R packages
El primer paso es comprobar que se tenga la versión actualizada de R para poder proceder a instalar los paquetes adicionales. Puede hacerse según se consideren necesarios o todos en la misma descarga.  install.packages ("bookdown", dependencias = TRUE).
Para probar la versión de desarrollo de bookdown en GitHub se debe instalar devtools.

# Pandoc
Cuando se compila un documento de Bookdown, no es necesario instalar knitr o rmarkdown pues son paquetes requeridos por la función que se descargan automáticamente. Sin embargo, cuando se trata de Pandoc, si es necesario activar la librería si no se está usando RStudio.