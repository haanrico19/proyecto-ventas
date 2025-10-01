# Proyecto de Generación y Clasificación de Datos

Este proyecto en **Java** genera archivos de prueba con productos, vendedores y ventas (archivos `.txt`).

## Estructura del repositorio
```
proyecto-ventas/
├── src/main/java/com/universidad/proyecto/  # código fuente Java
├── docs/                                    # documentación y PDF de entrega
├── .gitignore
├── README.md
├── LICENSE
└── pom.xml
```

## Ejecutar (sin Maven)
1. Compilar:
   ```bash
   javac -d out src/main/java/com/universidad/proyecto/*.java
   ```
2. Ejecutar:
   ```bash
   java -cp out com.universidad.proyecto.GenerateInfoFiles
   ```

## Ejecutar (con Maven)
Si tienes Maven instalado:
```bash
mvn package
java -cp target/proyecto-ventas-1.0-SNAPSHOT.jar com.universidad.proyecto.GenerateInfoFiles
```

## Subir a GitHub (resumen)
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
# crear repo en GitHub y luego:
git remote add origin https://github.com/tuusuario/proyecto-ventas.git
git push -u origin main
```

Cambia `tuusuario` por tu nombre de usuario en GitHub.
# proyecto-ventas
