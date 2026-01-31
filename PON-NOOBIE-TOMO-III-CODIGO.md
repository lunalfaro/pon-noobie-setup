# 📘 PON PERSONALIZADO NOOBIE - TOMO III
## Código Listo para Copiar/Pegar

**Versión:** 1.0  
**Para:** La parte de "ahora sí, hacelo"  
**Tiempo:** Copy-paste + esperar a que se instale

---

## ⚡ ARCHIVOS NECESARIOS

Tienes que copiar estos 5 archivos a tu VPS:

1. `docker-compose.yml` (configuración Docker)
2. `install-noobie.sh` (script automático)
3. `nginx.conf` (configuración servidor web)
4. `init.sql` (crear tablas en BD)
5. `.env` (variables secretas)

---

## 📝 ARCHIVO 1: docker-compose.yml

**¿Dónde guardarlo?** `/root/mvp-setup/docker-compose.yml`

```yaml
version: '3.8'

services:
  # ==================== n8n ====================
  # Máquina de automatización (orquestador)
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n-mvp
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=${N8N_HOST}
      - N8N_PROTOCOL=https
      - N8N_EDITOR_BASE_URL=https://${N8N_HOST}/
      - N8N_TRUSTED_HOSTS=localhost,127.0.0.1,${N8N_HOST}
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n_user
      - DB_POSTGRESDB_PASSWORD=${DB_PASSWORD}
      - NODE_ENV=production
      - N8N_LOG_LEVEL=info
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - n8n-net
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:5678/healthz"]
      interval: 30s
      timeout: 10s
      retries: 5

  # ==================== PostgreSQL ====================
  # Base de datos (almacenar tenants, golden_dataset, etc)
  postgres:
    image: postgres:15-alpine
    container_name: postgres-mvp
    environment:
      POSTGRES_DB: n8n
      POSTGRES_USER: n8n_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - n8n-net
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n_user -d n8n"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ==================== Chroma ====================
  # Base de datos vectorial (búsqueda semántica)
  chroma:
    image: chromadb/chroma:latest
    container_name: chroma-mvp
    ports:
      - "8000:8000"
    volumes:
      - chroma_data:/chroma/data
    environment:
      CHROMA_SERVER_HOST: 0.0.0.0
      CHROMA_SERVER_HTTP_PORT: 8000
      CHROMA_DB_IMPL: duckdb+parquet
      PERSIST_DIRECTORY: /chroma/data
    networks:
      - n8n-net
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/api/v1"]
      interval: 30s
      timeout: 10s
      retries: 3

  # ==================== Ollama ====================
  # IA local (fallback cuando determinismo falla)
  ollama:
    image: ollama/ollama:latest
    container_name: ollama-mvp
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    environment:
      OLLAMA_HOST: 0.0.0.0:11434
    networks:
      - n8n-net
    restart: unless-stopped
    # Nota: Ollama descarga modelos cuando se usa
    # Primer uso tarda más (descarga ~4GB para Mistral)

  # ==================== Nginx ====================
  # Reverse proxy (control de acceso multi-tenant)
  nginx:
    image: nginx:alpine
    container_name: nginx-mvp
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
      - ./www:/usr/share/nginx/html:ro
    networks:
      - n8n-net
    depends_on:
      - n8n
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:80"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  n8n_data:
  postgres_data:
  chroma_data:
  ollama_data:

networks:
  n8n-net:
    driver: bridge
```

---

## 🚀 ARCHIVO 2: install-noobie.sh

**¿Dónde guardarlo?** `/root/mvp-setup/install-noobie.sh`

```bash
#!/bin/bash

# ============================================
# SCRIPT DE INSTALACIÓN PARA PRINCIPIANTES
# ============================================

set -e  # Salir si algo falla

echo "════════════════════════════════════════"
echo "   INSTALACIÓN MVP (Noobie Edition)"
echo "════════════════════════════════════════"
echo ""

# ============ PASO 1: Sistema ============
echo "📦 PASO 1: Actualizar sistema..."
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl wget git vim nano

# ============ PASO 2: Docker ============
echo "🐳 PASO 2: Instalar Docker..."

# Desinstalar versiones viejas
sudo apt remove -y docker docker-client docker-client-latest \
    docker-common docker-doc docker-latest docker-latest-logrotate \
    docker-logrotate docker-engine || true

# Instalar Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Agregar usuario al grupo docker
sudo usermod -aG docker $USER
newgrp docker

# Verificar
docker --version
docker compose version

# ============ PASO 3: Directorio MVP ============
echo "📁 PASO 3: Crear estructura de directorios..."
cd /root
mkdir -p mvp-setup/{ssl,backups,data}
cd mvp-setup

# ============ PASO 4: Crear archivo .env ============
echo "🔐 PASO 4: Crear archivo .env..."

cat > .env << 'EOF'
# ============ CONFIGURACIÓN GENERAL ============
N8N_HOST=tuyo.duckdns.org
DB_PASSWORD=cambiar_esto_por_contraseña_fuerte
POSTGRES_USER=n8n_user
POSTGRES_PASSWORD=cambiar_esto_por_contraseña_fuerte

# ============ PUERTOS ============
N8N_PORT=5678
POSTGRES_PORT=5432
CHROMA_PORT=8000
OLLAMA_PORT=11434

# ============ AMBIENTE ============
NODE_ENV=production
N8N_LOG_LEVEL=info
EOF

echo "⚠️  IMPORTANTE: Edita .env con contraseñas fuertes"
echo "   nano .env"
echo ""

# ============ PASO 5: Levantar servicios ============
echo "⬆️  PASO 5: Levantando servicios..."
echo ""

docker compose pull
docker compose up -d

echo ""
echo "✅ Esperando a que servicios se levanten..."
sleep 10

# ============ PASO 6: Verificación ============
echo ""
echo "🔍 PASO 6: Verificando servicios..."
echo ""

echo "Verificando n8n..."
docker ps | grep n8n-mvp && echo "✅ n8n corriendo" || echo "❌ n8n no está corriendo"

echo "Verificando PostgreSQL..."
docker ps | grep postgres-mvp && echo "✅ PostgreSQL corriendo" || echo "❌ PostgreSQL no está corriendo"

echo "Verificando Chroma..."
docker ps | grep chroma-mvp && echo "✅ Chroma corriendo" || echo "❌ Chroma no está corriendo"

echo "Verificando Ollama..."
docker ps | grep ollama-mvp && echo "✅ Ollama corriendo" || echo "❌ Ollama no está corriendo"

echo "Verificando Nginx..."
docker ps | grep nginx-mvp && echo "✅ Nginx corriendo" || echo "❌ Nginx no está corriendo"

echo ""
echo "════════════════════════════════════════"
echo "   ✅ INSTALACIÓN COMPLETADA"
echo "════════════════════════════════════════"
echo ""
echo "PRÓXIMOS PASOS:"
echo "1. Edita .env con contraseñas fuertes:"
echo "   nano .env"
echo ""
echo "2. Configura DuckDNS:"
echo "   ./setup-duckdns.sh"
echo ""
echo "3. Configura SSL:"
echo "   ./setup-ssl.sh"
echo ""
echo "4. Accede a n8n:"
echo "   http://localhost:5678 (local)"
echo "   https://tuapellido.duckdns.org (remoto)"
echo ""
echo "5. Ver logs:"
echo "   docker logs n8n-mvp"
echo "   docker logs postgres-mvp"
echo ""

# ============ Guardar estado ============
echo "✅ Instalación completada: $(date)" >> installation.log
```

---

## 🌐 ARCHIVO 3: nginx.conf

**¿Dónde guardarlo?** `/root/mvp-setup/nginx.conf`

```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    client_max_body_size 20M;

    # ============ MAPEO: Dominio → Tenant ============
    # Cuando cliente accede a empresa-a.duckdns.org
    # Nginx agrega header X-Tenant-ID=empresa_a
    
    map $host $tenant_id {
        empresa-a.duckdns.org "empresa_a";
        empresa-b.duckdns.org "empresa_b";
        empresa-c.duckdns.org "empresa_c";
        tuyo.duckdns.org "personal";
        default "";
    }

    # ============ HTTP → HTTPS Redirect ============
    server {
        listen 80;
        server_name _;
        return 301 https://$host$request_uri;
    }

    # ============ HTTPS SERVER ============
    server {
        listen 443 ssl http2;

        # Aceptar todos estos dominios
        server_name tuyo.duckdns.org
                    empresa-a.duckdns.org
                    empresa-b.duckdns.org
                    empresa-c.duckdns.org;

        # Certificados SSL (Let's Encrypt)
        ssl_certificate /etc/nginx/ssl/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/privkey.pem;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers on;

        # ============ REDIRECCIONAR A n8n ============
        location / {
            proxy_pass http://n8n:5678;
            
            # AGREGAR HEADER CON TENANT_ID
            proxy_set_header X-Tenant-ID $tenant_id;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-Host $host;
            proxy_set_header Host $host;
            
            # WebSocket support (n8n lo necesita)
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            
            # Timeouts
            proxy_connect_timeout 60s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
        }

        # ============ CHROMA API ============
        location /chroma/ {
            proxy_pass http://chroma:8000/;
            proxy_set_header X-Tenant-ID $tenant_id;
            proxy_set_header Host $host;
        }

        # ============ OLLAMA API ============
        location /ollama/ {
            proxy_pass http://ollama:11434/;
            proxy_set_header Host $host;
        }
    }
}
```

---

## 🗄️ ARCHIVO 4: init.sql

**¿Dónde guardarlo?** `/root/mvp-setup/init.sql`

```sql
-- ============================================
-- INICIALIZACIÓN DE BASE DE DATOS
-- ============================================

-- Crear esquema
CREATE SCHEMA IF NOT EXISTS mvp;

-- ============ TABLA 1: Tenants (Clientes) ============
CREATE TABLE IF NOT EXISTS mvp.tenants (
    id SERIAL PRIMARY KEY,
    tenant_id VARCHAR(50) UNIQUE NOT NULL,
    client_name VARCHAR(255) NOT NULL,
    dropbox_token VARCHAR(500),
    notion_token VARCHAR(500),
    domain VARCHAR(255) UNIQUE,
    status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT valid_status CHECK (status IN ('active', 'inactive', 'suspended'))
);

-- Índice para búsquedas rápidas
CREATE INDEX idx_tenant_id ON mvp.tenants(tenant_id);
CREATE INDEX idx_domain ON mvp.tenants(domain);

-- ============ TABLA 2: Golden Dataset ============
-- Registra cada extracción para mejorar sistema
CREATE TABLE IF NOT EXISTS mvp.golden_dataset (
    id SERIAL PRIMARY KEY,
    tenant_id VARCHAR(50) NOT NULL,
    documento_nombre VARCHAR(255),
    documento_id VARCHAR(100),
    entrada VARCHAR(2000),              -- Texto original
    salida VARCHAR(2000),               -- Resultado de extracción
    tipo_entidad VARCHAR(100),          -- "fecha", "nombre", "monto"
    confianza DECIMAL(5, 2),            -- 0-100
    fuente VARCHAR(50),                 -- "regex", "ollama", "manual"
    estado VARCHAR(50),                 -- "success", "error", "manual_review"
    feedback VARCHAR(1000),             -- Comentario del cliente
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES mvp.tenants(tenant_id) ON DELETE CASCADE
);

CREATE INDEX idx_golden_tenant ON mvp.golden_dataset(tenant_id);
CREATE INDEX idx_golden_tipo ON mvp.golden_dataset(tipo_entidad);
CREATE INDEX idx_golden_timestamp ON mvp.golden_dataset(timestamp);

-- ============ TABLA 3: Extractions Log ============
-- Registro de cada procesamiento de documento
CREATE TABLE IF NOT EXISTS mvp.extractions (
    id SERIAL PRIMARY KEY,
    tenant_id VARCHAR(50) NOT NULL,
    archivo_nombre VARCHAR(255),
    archivo_id VARCHAR(100),
    archivo_tamaño BIGINT,
    archivo_tipo VARCHAR(50),           -- "pdf", "docx", "xlsx", etc
    entidades_encontradas INT DEFAULT 0,
    entidades_confiadas INT DEFAULT 0,
    entidades_fallidas INT DEFAULT 0,
    estado VARCHAR(50),                 -- "success", "error", "partial"
    error_mensaje TEXT,
    workflow_name VARCHAR(255),
    duration_seconds INT,               -- Cuánto tardó
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES mvp.tenants(tenant_id) ON DELETE CASCADE
);

CREATE INDEX idx_extractions_tenant ON mvp.extractions(tenant_id);
CREATE INDEX idx_extractions_estado ON mvp.extractions(estado);
CREATE INDEX idx_extractions_timestamp ON mvp.extractions(timestamp);

-- ============ TABLA 4: Workflows ============
-- Control de qué workflows está usando cada cliente
CREATE TABLE IF NOT EXISTS mvp.workflows (
    id SERIAL PRIMARY KEY,
    tenant_id VARCHAR(50) NOT NULL,
    workflow_name VARCHAR(255),
    workflow_id VARCHAR(100),
    estado VARCHAR(50) DEFAULT 'active', -- "active", "paused", "error"
    ultima_ejecución TIMESTAMP,
    proxima_ejecución TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (tenant_id) REFERENCES mvp.tenants(tenant_id) ON DELETE CASCADE
);

CREATE INDEX idx_workflows_tenant ON mvp.workflows(tenant_id);

-- ============ DATA DE PRUEBA ============
-- Inserta clientes de ejemplo (BORRAR EN PRODUCCIÓN)

INSERT INTO mvp.tenants (tenant_id, client_name, domain, status)
VALUES
    ('empresa_a', 'Empresa A', 'empresa-a.duckdns.org', 'active'),
    ('empresa_b', 'Empresa B', 'empresa-b.duckdns.org', 'active'),
    ('personal', 'Tu Asistente Personal', 'tuyo.duckdns.org', 'active')
ON CONFLICT DO NOTHING;

-- ============ VISTAS ÚTILES ============

-- Vista: Resumen de extracciones por tenant
CREATE OR REPLACE VIEW mvp.v_extractions_summary AS
SELECT
    tenant_id,
    COUNT(*) as total_archivos,
    COUNT(CASE WHEN estado='success' THEN 1 END) as exitosos,
    COUNT(CASE WHEN estado='error' THEN 1 END) as errores,
    ROUND(AVG(duration_seconds), 2) as tiempo_promedio_seg,
    MAX(timestamp) as ultima_ejecución
FROM mvp.extractions
GROUP BY tenant_id;

-- Vista: Golden Dataset stats
CREATE OR REPLACE VIEW mvp.v_golden_stats AS
SELECT
    tenant_id,
    tipo_entidad,
    COUNT(*) as total,
    ROUND(AVG(confianza), 2) as confianza_promedio,
    COUNT(CASE WHEN fuente='regex' THEN 1 END) as extraidas_determinismo,
    COUNT(CASE WHEN fuente='ollama' THEN 1 END) as extraidas_llm
FROM mvp.golden_dataset
GROUP BY tenant_id, tipo_entidad;

-- ============ PERMISOS ============
-- Crear usuario de aplicación (más seguro que root)

-- (Nota: n8n user ya existe, este es extra)
-- CREATE USER n8n_app WITH PASSWORD 'app_password';
-- GRANT CONNECT ON DATABASE n8n TO n8n_app;
-- GRANT USAGE ON SCHEMA mvp TO n8n_app;
-- GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA mvp TO n8n_app;

-- ============ FIN ============
```

---

## 🔐 ARCHIVO 5: .env (TEMPLATE)

**¿Dónde guardarlo?** `/root/mvp-setup/.env`

⚠️ **IMPORTANTE:** Cambia todos los valores `cambiar_esto`

```bash
# ============ CONFIGURACIÓN n8n ============
# Este es tu dominio en DuckDNS
N8N_HOST=tuyo.duckdns.org

# Contraseña BASE DE DATOS (genera algo FUERTE)
# Usa: openssl rand -base64 32
DB_PASSWORD=cambiar_esto_por_algo_muy_fuerte_32_caracteres

# ============ PostgreSQL ============
POSTGRES_USER=n8n_user
POSTGRES_PASSWORD=cambiar_esto_por_algo_muy_fuerte_32_caracteres
POSTGRES_DB=n8n

# ============ PUERTOS (dejar como está) ============
N8N_PORT=5678
POSTGRES_PORT=5432
CHROMA_PORT=8000
OLLAMA_PORT=11434

# ============ AMBIENTE ============
NODE_ENV=production
N8N_LOG_LEVEL=info

# ============ SEGURIDAD ============
# Cambia esto a una contraseña random para n8n admin
N8N_ADMIN_EMAIL=tu_email@example.com
N8N_ADMIN_PASSWORD=cambiar_esto_por_contraseña_fuerte

# ============ DUCKDNS (será configurado después) ============
DUCKDNS_TOKEN=tu_token_duckdns
DUCKDNS_DOMAIN=tuyo

# ============ OPCIONAL: Credenciales iniciales ============
# Para cliente piloto (opcional, puede agregarse después en UI)
# DROPBOX_TOKEN_EMPRESA_A=abc123...
# NOTION_TOKEN_EMPRESA_A=xyz789...
```

---

## 🛠️ SCRIPTS AUXILIARES

### Script: setup-duckdns.sh

**¿Dónde guardarlo?** `/root/mvp-setup/setup-duckdns.sh`

```bash
#!/bin/bash

echo "🌐 Configurar DuckDNS"
echo "================================"
echo ""
echo "1. Ve a https://www.duckdns.org"
echo "2. Registrate"
echo "3. Crea dominio: 'tuapellido'"
echo "4. Copia el TOKEN"
echo ""
read -p "Ingresa tu TOKEN DuckDNS: " DUCKDNS_TOKEN
read -p "Ingresa tu DOMINIO (sin .duckdns.org): " DUCKDNS_DOMAIN

# Crear script de actualización automática
cat > /root/mvp-setup/update-duckdns.sh << EOF
#!/bin/bash
curl "https://www.duckdns.org/update?domains=${DUCKDNS_DOMAIN}&token=${DUCKDNS_TOKEN}&ip="
EOF

chmod +x /root/mvp-setup/update-duckdns.sh

# Agregar a cron (ejecutar cada 5 minutos)
crontab -e << EOF
*/5 * * * * /root/mvp-setup/update-duckdns.sh >> /root/mvp-setup/duckdns.log 2>&1
EOF

echo "✅ DuckDNS configurado"
echo "Tu dominio: https://${DUCKDNS_DOMAIN}.duckdns.org"
```

### Script: setup-ssl.sh

**¿Dónde guardarlo?** `/root/mvp-setup/setup-ssl.sh`

```bash
#!/bin/bash

echo "🔐 Configurar SSL con Let's Encrypt"
echo "===================================="
echo ""

read -p "Ingresa tu EMAIL para Let's Encrypt: " EMAIL
read -p "Ingresa tu DOMINIO (ej: tuyo.duckdns.org): " DOMAIN

# Instalar certbot
sudo apt install -y certbot python3-certbot-nginx

# Generar certificado
sudo certbot certonly --standalone \
    -d $DOMAIN \
    -d *.duckdns.org \
    --email $EMAIL \
    --agree-tos \
    --no-eff-email

# Copiar certificado a directorio de Nginx
mkdir -p /root/mvp-setup/ssl
sudo cp /etc/letsencrypt/live/$DOMAIN/fullchain.pem /root/mvp-setup/ssl/
sudo cp /etc/letsencrypt/live/$DOMAIN/privkey.pem /root/mvp-setup/ssl/
sudo chown $USER:$USER /root/mvp-setup/ssl/*

# Auto-renovación
(crontab -l 2>/dev/null; echo "0 3 * * * certbot renew --quiet && cp /etc/letsencrypt/live/$DOMAIN/* /root/mvp-setup/ssl/") | crontab -

echo "✅ SSL configurado"
echo "Tu sitio ahora es: https://$DOMAIN"
```

---

## 🚀 RESUMEN: COMANDO POR COMANDO

### **En tu computadora:**

```bash
# 1. Abre terminal
# 2. Conecta a VPS
ssh root@123.45.67.89

# 3. Tu contraseña
password: (pega aquí)
```

### **Dentro de tu VPS:**

```bash
# 1. Crear directorio
cd /root
mkdir mvp-setup
cd mvp-setup

# 2. COPIAR LOS 5 ARCHIVOS (abajo está cómo)
# (docker-compose.yml, install-noobie.sh, nginx.conf, init.sql, .env)

# 3. Editar .env con contraseñas fuertes
nano .env

# 4. Ejecutar instalación
chmod +x install-noobie.sh
./install-noobie.sh

# 5. Esperar ~20 minutos (¡toma café!)

# 6. Configurar DuckDNS
chmod +x setup-duckdns.sh
./setup-duckdns.sh

# 7. Configurar SSL
chmod +x setup-ssl.sh
./setup-ssl.sh

# 8. Reiniciar Nginx
docker restart nginx-mvp

# 9. ¡LISTO!
# Accede a: https://tuapellido.duckdns.org
```

---

## 📥 CÓMO COPIAR LOS ARCHIVOS

### **OPCIÓN A: Git (Recomendado)**

```bash
cd /root
git clone https://github.com/tu-repo/mvp-setup.git
cd mvp-setup
```

### **OPCIÓN B: Manual (Si no conoces Git)**

**En tu computadora:**
1. Copia el contenido de cada archivo
2. Abre un editor (Notepad)
3. Pega el contenido
4. Guarda como: `docker-compose.yml`, `install-noobie.sh`, etc

**Luego en la VPS:**

```bash
# Crear los archivos
nano docker-compose.yml
# Pega contenido + Ctrl+X + Y + Enter

nano install-noobie.sh
# Pega contenido + Ctrl+X + Y + Enter

# Etc con cada archivo...
```

---

## ✅ VERIFICACIÓN FINAL

Después de la instalación, verifica:

```bash
# Ver contenedores corriendo
docker ps

# Ver logs de n8n
docker logs n8n-mvp

# Ver logs de PostgreSQL
docker logs postgres-mvp

# Intenar conectar a PostgreSQL
docker exec postgres-mvp psql -U n8n_user -d n8n -c "SELECT * FROM mvp.tenants;"

# Acceder a n8n
# En navegador: https://tuapellido.duckdns.org
```

---

## 🎉 ¡LO HICISTE!

Si todo llegó a ✅, ahora tienes:
- n8n corriendo
- PostgreSQL con base de datos
- Chroma listo para búsquedas
- Ollama descargando modelo
- Nginx enrutando multi-tenant

**Próximo paso:** Crea tu primer workflow (TOMO IV)

