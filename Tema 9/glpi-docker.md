# Instalar GLPI con Docker Desktop en Windows 11

Esta guía instala GLPI 12.0.3 y MariaDB 10.11 con una base de datos nueva. GLPI quedará disponible en [http://localhost:8085](http://localhost:8085). Si usas XAMPP en el puerto 80, puedes mantenerlo abierto.

## 1. Comprueba Docker Desktop

Abre Docker Desktop y espera a que arranque. Abre PowerShell desde el menú Inicio y ejecuta estos comandos.

```powershell
docker info --format '{{.OSType}}'
docker compose version
```

El primero debe devolver `linux` y el segundo debe mostrar la versión de Docker Compose.

## 2. Crea y arranca GLPI

Copia el bloque completo, pégalo en PowerShell y pulsa **Intro** si la última línea queda pendiente. Si aparece un aviso al pegar varias líneas, acepta. Las líneas `@'` y `'@` delimitan el contenido de `compose.yaml`.

```powershell
$glpiDir = Join-Path ([Environment]::GetFolderPath('MyDocuments')) 'glpi-docker'
New-Item -ItemType Directory -Path $glpiDir -Force | Out-Null
Set-Location $glpiDir

if (-not (Test-Path .env)) {
    $dbPassword = [Guid]::NewGuid().ToString('N')
    "GLPI_DB_PASSWORD=$dbPassword" | Set-Content -Path .env -Encoding ascii
}

if (-not (Test-Path compose.yaml)) {
@'
services:
  glpi:
    image: glpi/glpi:12.0.3
    restart: unless-stopped
    ports:
      - "127.0.0.1:8085:80"
    environment:
      GLPI_DB_HOST: db
      GLPI_DB_PORT: "3306"
      GLPI_DB_NAME: glpi
      GLPI_DB_USER: glpi
      GLPI_DB_PASSWORD: ${GLPI_DB_PASSWORD:?Falta GLPI_DB_PASSWORD en .env}
    volumes:
      - glpi_data:/var/glpi
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mariadb:10.11
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: glpi
      MARIADB_USER: glpi
      MARIADB_PASSWORD: ${GLPI_DB_PASSWORD:?Falta GLPI_DB_PASSWORD en .env}
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 20

volumes:
  glpi_data:
  db_data:
'@ | Set-Content -Path compose.yaml -Encoding ascii
}

docker compose up -d
docker compose ps
```

El bloque crea la carpeta `glpi-docker` en tus Documentos y entra en ella. Después realiza estas acciones.

| Archivo o comando | Función |
| --- | --- |
| `.env` | Guarda la contraseña generada para la conexión entre GLPI y MariaDB. |
| `compose.yaml` | Define los dos servicios, sus volúmenes y el puerto `8085`. |
| `docker compose up -d` | Descarga las imágenes que falten y arranca los servicios en segundo plano. |
| `docker compose ps` | Muestra el estado de los servicios. |

Al terminar, busca `db` con estado **healthy** y `glpi` con estado **Up**. En la fila de GLPI debe aparecer el puerto `127.0.0.1:8085->80/tcp`.

## 3. Abre GLPI

Entra en [http://localhost:8085](http://localhost:8085). En la primera instalación, GLPI tarda unos minutos en preparar la base de datos. El acceso web inicial es **`glpi` / `glpi`**. Cambia la contraseña al entrar y revisa las demás cuentas predeterminadas.

Si la página aún no carga, consulta los mensajes desde la misma ventana de PowerShell.

```powershell
docker compose ps
docker compose logs -f glpi
```

Pulsa **Ctrl+C** para salir de la vista de mensajes. Los contenedores seguirán funcionando. Desde la carpeta `glpi-docker`, puedes detener los servicios con `docker compose stop` y volver a arrancarlos con `docker compose up -d`. Los volúmenes conservan los datos.

[Imagen oficial y documentación de GLPI para Docker](https://github.com/glpi-project/docker-images)
