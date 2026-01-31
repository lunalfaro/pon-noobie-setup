# 📘 PON PERSONALIZADO NOOBIE - TOMO II
## Guía Detallada (Entiende QUÉ estás haciendo)

**Versión:** 1.0  
**Fecha:** Enero 30, 2026  
**Para:** Curiosos que quieren entender todo  
**Tiempo:** 2-3 horas de lectura + práctica

---

## 🧠 ANTES DE EMPEZAR: CONCEPTOS BÁSICOS

### **¿Qué es un VPS?**

Un VPS es una computadora virtual que:
- Está en internet 24/7
- La alquilas a una empresa (Hetzner)
- Puedes instalar lo que quieras
- Cuesta dinero (~€14/mes)

```
ANTES (sin VPS):
Tu laptop
├─ n8n corre aquí
├─ Chroma corre aquí
├─ Si apago laptop, muere todo
└─ Mi IP es dinámica (cambia)

AHORA (con VPS):
Computadora en Hetzner (Frankfurt, Alemania)
├─ n8n corre aquí 24/7
├─ Chroma corre aquí 24/7
├─ Aunque apagues tu laptop, sigue funcionando
└─ Tiene IP fija (123.45.67.89)
```

### **¿Qué es Docker?**

Docker es un "contenedor" de software.

```
SIN Docker:
Instalar n8n
├─ Descargar código
├─ Instalar dependencias Node.js
├─ Configurar Puerto 5678
├─ Instalar PostgreSQL
├─ Configurar conexión BD
└─ Algo falla, no sabes qué

CON Docker:
Descargar imagen n8n (ya todo configurado)
├─ docker run n8n
└─ ¡Funciona!

Docker es como: "Dame una caja con n8n ya armado"
```

### **¿Qué es Linux/Ubuntu?**

El sistema operativo de tu VPS (como Windows, pero para servidores).

```
Diferencia clave:
Windows: Interfaz visual (mouse, botones)
Linux: Terminal (escribes comandos)

En tu VPS:
└─ No hay pantalla
└─ Todo por terminal (text)
└─ Más seguro y rápido
```

---

## 📊 ARQUITECTURA EXPLICADA

### **¿Cómo fluye la información?**

```
CLIENTE (empresa-a.duckdns.org)
    ↓
Entra en Nginx (portero)
    ↓
Nginx mira: "¿De dónde vienes?"
    ↓
"De empresa-a → Ok, eres empresa_a"
    ↓
Nginx agrega header: X-Tenant-ID=empresa_a
    ↓
Envía a n8n
    ↓
n8n procesa:
├─ Lee Dropbox de empresa_a (con su token)
├─ Extrae datos
├─ Escribe en Notion de empresa_a
└─ Guarda en PostgreSQL (tabla empresa_a)
    ↓
Cliente ve su KG en su Notion
    ↓
Datos NUNCA se mezclan ✅
```

### **¿Por qué multiple clientes en 1 VPS?**

```
ANTES (sin multi-tenant):
Cliente A → VPS A (€14/mes)
Cliente B → VPS B (€14/mes)
Cliente C → VPS C (€14/mes)
TOTAL: €42/mes

AHORA (con multi-tenant):
Cliente A → VPS (€14/mes) ← COMPARTIDA
Cliente B → VPS (€14/mes) ← COMPARTIDA
Cliente C → VPS (€14/mes) ← COMPARTIDA
TOTAL: €14/mes

¡Ahorras €28! Y datos completamente separados.
```

---

## 🖥️ PASO 1: ENTENDER EL SERVIDOR HETZNER

### **¿Qué es Hetzner?**

Empresa alemana que alquila computadoras en internet.

Como AWS, pero más simple y barata.

### **¿Qué significa CPX31?**

Especificación del servidor:

```
CPX31 = Cloud Processor X3, 1 modelo

Especificaciones:
├─ RAM: 8 GB (memoria rápida)
├─ CPU: 2 cores (procesadores)
├─ Disco: 80 GB NVMe (muy rápido)
├─ Network: 1 Gbps (conexión internet)
├─ Precio: €14/mes
└─ Localización: Frankfurt, Alemania

¿Por qué este modelo?
✓ Suficiente para n8n + Chroma + Ollama
✓ Barato
✓ Escalable (si crece, cambias a CCX33)
```

### **¿Por qué Ubuntu 24.04 LTS?**

```
LTS = Long Term Support (soporte 5 años)

Ubuntu = Versión más popular de Linux
├─ Fácil para principiantes
├─ Mucha documentación
├─ Muchas comunidades
└─ Muy seguro

Versión 24.04:
├─ Salió en abril 2024
├─ Tendrá soporte hasta 2029
└─ Incluye últimas herramientas
```

---

## 🔑 PASO 2: SSH EXPLICADO (Acceso a VPS)

### **¿Qué es SSH?**

SSH = Secure Shell

Una forma SEGURA de hablar con tu servidor remoto.

```
SIN SSH (inseguro):
Tu laptop ──────X────→ Servidor
                ↑
            Hackers leen todo

CON SSH (seguro):
Tu laptop ←→ Servidor
             ↑↓
         Encriptado (nadie lee)
```

### **¿Cómo funciona SSH?**

```
PASO 1: Tu laptop genera clave privada (secreto)
        └─ NUNCA la compartes

PASO 2: Tu laptop genera clave pública
        └─ La pones en el servidor

PASO 3: Cuando conectas:
        Tu laptop: "Soy yo, aquí está mi clave"
        Servidor: "Ok, tu clave pública coincide"
        ✓ Conexión establecida
```

### **Terminal: ¿Qué son esos comandos?**

```bash
ssh root@123.45.67.89
├─ ssh: Programa que abre conexión segura
├─ root: Usuario (administrador)
├─ @: "en"
└─ 123.45.67.89: IP del servidor

cd /root
├─ cd: "change directory" (ir a carpeta)
├─ /root: Carpeta personal del usuario root

ls
├─ ls: "list" (mostrar archivos de carpeta actual)

mkdir mvp-setup
├─ mkdir: "make directory" (crear carpeta)
├─ mvp-setup: Nombre de la carpeta

nano archivo.txt
├─ nano: Editor de texto
├─ archivo.txt: Archivo a editar
└─ Ctrl+X: Salir
└─ Y: Sí, guardar
└─ Enter: Confirmar
```

---

## 📦 PASO 3: DOCKER EXPLICADO

### **¿Qué es Docker?**

Imagina que quieres enviar un pastel:

```
MANERA ANTIGUA (sin Docker):
Receta de pastel
├─ Necesitas harina
├─ Necesitas huevos
├─ Necesitas hornero
├─ Necesitas cocina
└─ Si falta algo, no funciona

MANERA DOCKER:
Caja (contenedor) con pastel ya hecho
├─ Abres caja
├─ Pastel sale perfecto
└─ Sin necesidad de ingredientes

Docker = Caja que contiene TODO lo que necesita
         una aplicación para funcionar.
```

### **¿Por qué Docker?**

```
SIN Docker:
- Instalas n8n manualmente
- Instalas PostgreSQL manualmente
- Instalas Chroma manualmente
- Instalas Ollama manualmente
- Algo no funciona, no sabes qué
- Dura HORAS

CON Docker:
- docker compose up -d
- ¡Todos los programas se instalan juntos!
- Dura MINUTOS
- Todo garantizado que funciona
```

### **Docker Compose: La "receta"**

Un archivo `docker-compose.yml` es como una receta:

```yaml
version: '3.8'

services:
  # El chef dice: "Quiero n8n"
  n8n:
    image: n8nio/n8n:latest    # Descarga esta imagen
    ports:
      - "5678:5678"            # Abre puerto 5678
    depends_on:
      - postgres               # Primero levanta postgres
    restart: unless-stopped    # Si cae, reinicia

  # El chef dice: "Quiero PostgreSQL"
  postgres:
    image: postgres:15         # Descarga esta imagen
    environment:
      POSTGRES_PASSWORD: ...   # Contraseña
    volumes:
      - postgres_data:/data    # Guarda datos aquí
    restart: unless-stopped
```

**¿Qué pasa cuando ejecutas?**

```bash
docker compose up -d

Docker:
1. Lee el archivo
2. Descarga imágenes (n8n, postgres, chroma, etc)
3. Las levanta en orden
4. Todo en contenedores separados
5. Conecta entre sí automáticamente
6. ¡Funciona!

-d = detached (corre en background)
```

---

## 🌐 PASO 4: NGINX MULTI-TENANT EXPLICADO

### **¿Qué es Nginx?**

Nginx = "Engine X"

Un programa que:
- Escucha en puerto 80/443 (HTTP/HTTPS)
- Recibe requests de internet
- Los enruta a programas internos

```
INTERNET
    ↓
Nginx (portero)
├─ De empresa-a.duckdns.org → n8n (tenant_a)
├─ De empresa-b.duckdns.org → n8n (tenant_b)
└─ De tuyo.duckdns.org → n8n (personal)
    ↓
n8n (mismo programa, 3 veces diferente)
├─ Tenant A: Ve datos de A
├─ Tenant B: Ve datos de B
└─ Tu personal: Ve tus datos
```

### **¿Cómo lo logra?**

Con un "header" llamado `X-Tenant-ID`:

```
Cliente A hace request:
└─ GET /api/documents
└─ Host: empresa-a.duckdns.org

Nginx:
1. Mira Host
2. Es empresa-a → ok
3. Agrega header: X-Tenant-ID=empresa_a
4. Envía a n8n: GET /api/documents (X-Tenant-ID: empresa_a)

n8n:
1. Lee header X-Tenant-ID
2. Es empresa_a
3. SOLO accede a datos de empresa_a
4. Retorna respuesta
```

### **Configuración Nginx (simplificada)**

```nginx
# /etc/nginx/nginx.conf

# MAPEO: Dominio → Tenant ID
map $host $tenant_id {
    empresa-a.duckdns.org "empresa_a";
    empresa-b.duckdns.org "empresa_b";
    tuyo.duckdns.org "personal";
    default "";
}

# SERVER: Escucha en puerto 80
server {
    listen 80;
    listen 443 ssl http2;
    
    # ACEPTAR todos estos dominios
    server_name empresa-a.duckdns.org 
                empresa-b.duckdns.org 
                tuyo.duckdns.org;
    
    # REDIRECCIONAR a n8n
    location / {
        proxy_pass http://localhost:5678;
        
        # AGREGAR header con tenant_id
        proxy_set_header X-Tenant-ID $tenant_id;
    }
}
```

---

## 🗄️ PASO 5: POSTGRESQL EXPLICADO

### **¿Qué es PostgreSQL?**

Una base de datos (BD).

```
SIN BD:
Información en archivos sueltos
├─ archivo1.txt
├─ archivo2.txt
└─ Desordenado, lento, inseguro

CON PostgreSQL:
Información organizada en TABLAS
├─ Tabla: tenants (clientes)
├─ Tabla: golden_dataset (aprendizaje)
├─ Tabla: extractions (extracción datos)
└─ Rápido, seguro, organizado
```

### **Schema (estructura) para tu MVP**

```sql
-- TABLA 1: Clientes (tenants)
CREATE TABLE tenants (
    id INT PRIMARY KEY,
    tenant_id VARCHAR(50) UNIQUE,      -- "empresa_a"
    client_name VARCHAR(255),          -- "Empresa A"
    dropbox_token VARCHAR(500),        -- Token encriptado
    notion_token VARCHAR(500),         -- Token encriptado
    domain VARCHAR(255),               -- "empresa-a.duckdns.org"
    created_at TIMESTAMP               -- Cuándo se creó
);

-- TABLA 2: Golden Dataset (aprendizaje)
CREATE TABLE golden_dataset (
    id INT PRIMARY KEY,
    tenant_id VARCHAR(50),             -- ¿A quién pertenece?
    entrada VARCHAR(1000),             -- Texto que procesó
    salida VARCHAR(1000),              -- Resultado
    confianza DECIMAL,                 -- % (0-100)
    tipo_resultado VARCHAR(50),        -- "fecha", "nombre", etc
    timestamp TIMESTAMP                -- Cuándo pasó
);

-- TABLA 3: Extracciones
CREATE TABLE extractions (
    id INT PRIMARY KEY,
    tenant_id VARCHAR(50),
    archivo_nombre VARCHAR(255),
    documento_id VARCHAR(100),
    entidades_encontradas INT,
    errores INT,
    status VARCHAR(50),                -- "success", "error"
    timestamp TIMESTAMP
);
```

### **¿Qué hacemos con esto?**

```
Cliente A hace request:
└─ n8n recibe: X-Tenant-ID=empresa_a
└─ n8n consulta: SELECT * FROM golden_dataset WHERE tenant_id='empresa_a'
└─ Retorna SOLO datos de empresa_a
└─ Cliente B NO ve los datos de Cliente A ✅
```

---

## 🔍 PASO 6: CHROMA EXPLICADO

### **¿Qué es Chroma?**

Una "base de datos vectorial".

```
BASE DE DATOS NORMAL (PostgreSQL):
├─ Guardar: "Contrato de Juan"
├─ Buscar: "contrato juan" (búsqueda exacta)

BASE VECTORIAL (Chroma):
├─ Guardar: Número gigante [0.123, 0.456, 0.789, ...]
│           (representa el SIGNIFICADO)
├─ Buscar: "Juan contrato" (búsqueda por SIGNIFICADO)
├─ Responde: "Sí, es similar a: Contrato de Juan"
└─ Encuentra aunque escribas diferente
```

### **¿Cómo funciona?**

```
PASO 1: Tomar documento
"Contrato de Juan García, $10,000"

PASO 2: Convertir a números (embedding)
[0.123, 0.456, 0.789, 0.012, 0.345, ...]
↑
Estos números representan el SIGNIFICADO

PASO 3: Guardar en Chroma
chroma.add(
    embeddings=[[0.123, 0.456, 0.789, ...]],
    ids=["empresa_a_doc_1"],
    metadatas=[{
        tenant_id: "empresa_a",
        filename: "contrato.pdf",
        type: "contrato"
    }]
)

PASO 4: Buscar
Usuario: "¿Documentos de Juan?"
Query embedding: [0.111, 0.444, 0.777, ...]
Chroma: "Esto es similar a empresa_a_doc_1"
Retorna: "Contrato de Juan García"
```

### **¿Por qué Chroma en lugar de PostgreSQL?**

```
PostgreSQL:
└─ Buscar: SELECT * WHERE contenido LIKE '%Juan%'
└─ SOLO encuentra si escribes EXACTO

Chroma:
└─ Buscar: "documentos de juan"
└─ Encuentra aunque escribas diferente
└─ BUSQUEDA SEMÁNTICA (por significado)
```

---

## 🤖 PASO 7: OLLAMA EXPLICADO

### **¿Qué es Ollama?**

Ollama = IA local (no es ChatGPT).

```
ChatGPT (OpenAI):
├─ En internet (nube)
├─ Envías prompt
├─ OpenAI procesa
├─ Responde
├─ Cuesta dinero por cada uso
└─ ¿Datos privados? No sabemos dónde van

Ollama (local):
├─ En TU VPS
├─ Ejecutas modelo localmente
├─ Nadie ve tus datos
├─ Gratis (cuesta computadora)
├─ Más lento que OpenAI
└─ Privado ✅
```

### **¿Cómo lo usamos?**

```
En tu n8n workflow:

Determinismo falla:
├─ Regex no encuentra fecha
├─ No sabe qué tipo de documento

Fallback a Ollama:
├─ Pregunta: "¿Qué tipo de documento es?"
├─ Ollama responde: "Contrato"
├─ Pregunta: "¿Cuál es la fecha?"
├─ Ollama responde: "2024-01-30"

Golden Dataset aprende:
├─ "Cuando falla regex + Ollama dice X"
├─ Próxima vez, usa nueva regla regex
├─ Ollama se usa menos
```

### **Modelos disponibles**

```
Mistral 7B (recomendado para MVP):
├─ 7 Billones de parámetros
├─ ~4GB RAM
├─ Rápido
├─ Bueno para determinismo

Llama 2 13B:
├─ Más grande
├─ ~8GB RAM
├─ Más potente
├─ Para análisis complejos

Ninguno rivaliza con ChatGPT
├─ Pero son GRATIS
├─ Corre en tu VPS
└─ Privado
```

---

## 🚀 PASO 8: n8n WORKFLOWS EXPLICADO

### **¿Qué es un workflow?**

Un workflow = receta de pasos.

```
Receta de cocina:
1. Calentar horno
2. Mezclar ingredientes
3. Poner en horno
4. Esperar 30 min
5. Sacar

Workflow n8n:
1. Leer de Dropbox
2. Extraer entidades
3. Si falla → Ollama
4. Escribir en Notion
5. Guardar en PostgreSQL
```

### **Nodos n8n**

Cada paso es un "nodo".

```
Node 1: Dropbox List Files
├─ Lee archivos de Dropbox
├─ Retorna: lista de archivos

Node 2: For each file
├─ Para cada archivo, ejecuta los siguientes nodos

Node 3: Extract entities (determinismo)
├─ Regex, reglas IF/THEN
├─ Retorna: entidades encontradas

Node 4: IF confianza > 80%
├─ ¿Confianza alta?
├─ SÍ → Ir a Node 6
├─ NO → Ir a Node 5

Node 5: Ollama (fallback)
├─ Pregunta a IA
├─ Retorna: entidades + confianza

Node 6: Notion Create Item
├─ Escribir resultado en Notion
├─ Retorna: ID del item creado

Node 7: PostgreSQL Insert
├─ Guardar en golden_dataset
├─ Para que aprenda
```

### **Conecciones entre nodos**

```
Los nodos se conectan entre sí:

[Dropbox] → [For Each] → [Extract] → [IF] 
                           ↓
                        [Ollama]
                           ↓
                        [Notion]
                           ↓
                       [PostgreSQL]
```

---

## 📥 PASO 9: TOKENS EXPLICADO

### **¿Qué es un token?**

Un token = "llave de acceso"

```
SIN token:
"Quiero acceder a tu Dropbox"
Dropbox: "¿Quién eres? No te conozco"

CON token:
"Quiero acceder a tu Dropbox, token: abc123xyz"
Dropbox: "Ok, el token abc123xyz tiene permiso"
Usuario: "Ok, acceso concedido"
```

### **Tipos de tokens**

```
Dropbox token:
├─ Da acceso a archivos en Dropbox
├─ Cliente lo genera en Dropbox
├─ Lo pega en n8n credentials
└─ n8n NUNCA ve el archivo físico, solo metadata

Notion token:
├─ Da acceso a workspace Notion
├─ Cliente lo genera en Notion
├─ Lo pega en n8n credentials
└─ n8n puede leer/escribir en Notion

LongChart API token (opcional):
├─ Si usas LangChain para queries
├─ Acceso a embeddings
└─ NO son datos del cliente
```

### **¿Dónde ve el token en n8n?**

```
n8n Dashboard:
├─ Credentials (izquierda)
├─ + New (agregar nuevo)
├─ Tipo: Dropbox
├─ Pega token aquí
├─ Save
└─ Ahora puedes usarlo en workflows

¿Dónde se guarda?
└─ PostgreSQL, encriptado
└─ n8n NUNCA lo muestra en pantalla
```

---

## 🔐 PASO 10: SEGURIDAD EXPLICADA

### **¿Cómo se protegen los datos?**

```
NIVEL 1: Contraseña VPS
└─ ssh root@IP
└─ Pide contraseña
└─ Alguien en internet NO puede entrar sin ella

NIVEL 2: SSH Keys
└─ Mejor que contraseña
└─ Tú tienes clave privada
└─ Servidor tiene clave pública
└─ Solo tú puedes entrar

NIVEL 3: Firewall
└─ Bloquea puertos innecesarios
└─ Solo abre: 22 (SSH), 80 (HTTP), 443 (HTTPS)

NIVEL 4: HTTPS/SSL
└─ Encripta comunicación internet ↔ VPS
└─ Candadito verde en navegador 🔒

NIVEL 5: Tokens encriptados
└─ Dropbox/Notion token guardado encriptado
└─ Alguien con acceso a BD NO puede leerlo

NIVEL 6: Multi-tenant
└─ Cada cliente SOLO ve sus datos
└─ Cliente A NO ve datos de Cliente B
└─ Aunque estén en misma BD
```

### **¿Cómo evitar problemas?**

```
✓ HAZLO:
├─ Cambia contraseña VPS a algo fuerte
├─ Usa SSH keys en lugar de contraseña
├─ Actualiza Linux regularmente
├─ Haz backups
├─ Controla acceso a credenciales

✗ NO HAGAS:
├─ Compartir contraseña VPS
├─ Poner tokens en logs
├─ Abrir todos los puertos
├─ Ignorar actualizaciones de seguridad
└─ Usar contraseña débil
```

---

## 💾 PASO 11: BACKUPS EXPLICADO

### **¿Por qué backups?**

```
SIN backup:
├─ VPS se daña
├─ Pierdes TODO
├─ Los clientes pierden su KG
└─ Te demandan

CON backup:
├─ VPS se daña
├─ Restauras backup
├─ Clientes recuperan sus datos
└─ Problema resuelto
```

### **Qué hacer backup**

```
IMPORTANTE (hacer backup):
├─ PostgreSQL (tenants, golden_dataset)
├─ Chroma vectorstore (índices)
├─ n8n workflows (configuración)

NO IMPORTANTE (no es backup):
├─ Dockerfiles (está en git)
├─ Scripts (está en git)
├─ Ollama modelos (redescargan)
```

### **Cómo hacer backup**

```bash
# Backup PostgreSQL
docker exec postgres-mvp pg_dump -U n8n n8n > backup.sql

# Backup Chroma
cp -r /root/chroma_data /root/backups/chroma_$(date +%Y%m%d)

# Backup n8n workflows
docker exec n8n-mvp tar -czf /n8n_backup.tar.gz /home/node/.n8n

# Guardar en lugar seguro (Dropbox, S3, etc)
```

---

## 🎯 PASO 12: ESCALAMIENTO EXPLICADO

### **Fase 1 (Ahora): 1-3 clientes en VPS pagada (€14/mes)**

```
VPS Pagada (Hetzner CPX31, 8GB)
├─ Cliente A
├─ Cliente B
├─ Cliente C (opcional)
├─ Tu asistente personal
└─ Costo: €14/mes
```

### **Fase 2 (En 3 meses): Agregar más clientes**

```
OPCIÓN A: Misma VPS
├─ Sigue siendo CPX31
├─ Aguanta hasta 5-10 clientes
├─ Costo: €14/mes
└─ Riesgo: Si cae, todos caen

OPCIÓN B: VPS más grande
├─ Upgrade a CCX33 (32GB)
├─ Aguanta 20-50 clientes
├─ Costo: €83/mes
└─ Mejor confiabilidad

OPCIÓN C: Múltiples VPS
├─ VPS para clientes
├─ VPS para tu asistente
├─ Costo: €28/mes
└─ Máxima separación
```

### **¿Cuándo cambiar?**

```
SEÑALES DE CAMBIO:
├─ n8n responde lento
├─ CPU constantemente >80%
├─ RAM constantemente >85%
├─ Clientes se quejan
└─ Tienes >5 clientes
```

---

## 🏗️ PASO 13: RECUPERACIÓN DE ERRORES

### **Errores comunes en Terminal**

```bash
# ERROR: "Permission denied"
bash: ./install.sh: Permission denied

SOLUCIÓN:
chmod +x install.sh

---

# ERROR: "No such file or directory"
./install.sh: No such file or directory

SOLUCIÓN:
ls -la  # Ver qué hay
pwd     # Ver dónde estoy
```

### **Errores Docker**

```bash
# ERROR: "Cannot connect to Docker daemon"
SOLUCIÓN:
sudo systemctl start docker
sudo usermod -aG docker $USER

---

# ERROR: "Port 5678 already in use"
SOLUCIÓN:
docker ps     # Ver qué usa puerto 5678
docker stop id_contenedor
```

### **Errores n8n**

```bash
# Ver logs
docker logs n8n-mvp

# Si está roto, reinicia
docker restart n8n-mvp

# Si sigue roto, elimina y recrea
docker rm n8n-mvp
docker compose up -d n8n
```

---

## 📞 RESUMEN PASO A PASO

1. **Compra VPS** → Hetzner CPX31 (€14/mes, Ubuntu 24.04)
2. **Accede via SSH** → `ssh root@IP`
3. **Ejecuta script** → `./install-noobie.sh`
4. **Configura DuckDNS** → tuapellido.duckdns.org
5. **Configura SSL** → Let's Encrypt automático
6. **Accede n8n** → https://tuapellido.duckdns.org
7. **Agrega tokens cliente** → Dropbox + Notion
8. **Crea workflow** → Indexar documentos
9. **Prueba con cliente piloto** → ¡Funciona!
10. **Agrega cliente 2** → Repite paso 7-9
11. **Monitorea** → Ver logs, backups
12. **Escala** → Más clientes o upgrade VPS

---

**¡Lo hiciste! Ahora pasa a TOMO III para el código específico.** 🚀

