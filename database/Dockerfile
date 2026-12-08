FROM mysql:8.4

# Incluye el esquema inicial dentro de la imagen, de modo que se ejecute
# automáticamente al inicializar un volumen nuevo. Esto evita depender de
# un bind-mount (que no es visible para el daemon cuando Jenkins corre en
# un contenedor) y permite construir la imagen del servicio MySQL.
COPY init/ /docker-entrypoint-initdb.d/
