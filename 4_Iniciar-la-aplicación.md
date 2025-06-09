# Twitter-like Platform Architecture

## Inicio rápido 🚀

Para evaluadores y desarrolladores, podés levantar toda la plataforma con unos pocos comandos:

### Requisitos Previos
- Docker y Docker Compose
- Go (versión 1.19 o superior)
- AWS CLI (para DynamoDB y OpenSearch locales)
- Make

### Configuración con un solo comando
```bash
# Configura todo y levanta todos los servicios
make setup && make run-all
```

### Configuración paso a paso
```bash
# 1. Verificar dependencias
make check-deps

# 2. Instalar dependencias faltantes (solo en macOS)
make install-deps

# 3. Configurar infraestructura (bases de datos, tablas, índices)
make setup-infra

# 4. Compilar todos los servicios
make build

# 5. Levantar todos los servicios
make run-all
```

### Comandos disponibles
- `make help` - Muestra todos los comandos
- `make setup` - Configura todo (dependencias + infra + compilación)
- `make run-all` - Ejecuta todos los servicios
- `make stop-all` - Detiene todos los servicios
- `make logs` - Muestra logs de todos los servicios
- `make test` - Ejecuta todos los tests
- `make clean` - Limpia todos los recursos generados
- `make health` - Verifica el estado de los servicios

### URLs de los serivicios
Después de ejecutar make run-all, los servicios estarán disponibles en:
- **User Service**: http://localhost:8080/swagger/index.html
- **Tweet Service**: http://localhost:8081/swagger/index.html  
- **Timeline Service**: http://localhost:8082/swagger/index.html