# 📘 PON PERSONALIZADO NOOBIE - TOMO I
## Guía Rápida para tu MVP (Para Principiantes Absolutos)

**Versión:** 1.0  
**Fecha:** Enero 30, 2026  
**Audiencia:** Noobie completo  
**Tiempo Total:** 3-4 horas (TODO listo funcionando)

---

## 🎯 OBJETIVO FINAL

Al terminar esta guía tendrás:
- ✅ Una VPS con n8n funcionando
- ✅ Tu primer cliente indexando documentos
- ✅ Un asistente cerebro digital personal
- ✅ Sistema multi-cliente (sin costo extra)

---

## 📊 LO QUE HAREMOS (Arquitectura Simple)

```
┌──────────────────────────────────────────┐
│   CLIENTE PILOTO (su Dropbox)            │
│   Documentos → indexados → Notion (KG)   │
└──────────────────────────────────────────┘
              ↓
┌──────────────────────────────────────────┐
│   VPS PAGADA (Hetzner €14/mes)           │
│   - n8n (máquina que orquesta)           │
│   - Chroma (busca documentos)            │
│   - Ollama (IA fallback)                 │
│   - PostgreSQL (guarda info)             │
└──────────────────────────────────────────┘
              ↓
┌──────────────────────────────────────────┐
│   VPS GRATUITA (Oracle Free)             │
│   - Tu asistente personal                │
│   - Investigación + escritura            │
│   - Vídeos automáticos                   │
└──────────────────────────────────────────┘
```

---

## 🛒 PASO 1: COMPRA LA VPS (15 minutos)

### **¿Qué es una VPS?**
Una computadora que está en internet 24/7, que Tcollectively alquilas.

### **¿Dónde comprarla?**
En Hetzner (empresa alemana, muy buena para principiantes).

### **PASO 1.1: Ir a Hetzner**

1. Abre en tu navegador: **https://www.hetzner.com**
2. Busca "Cloud" en el menú superior
3. Haz clic en "Cloud Server"

### **PASO 1.2: Elegir el plan**

Busca: **CPX31**
```
RAM: 8GB (memoria)
CPU: 2 cores (procesador)
Disco: 80GB (almacenamiento)
Precio: €14/mes (aproximadamente $15 USD)
```

### **PASO 1.3: Elegir Sistema Operativo**

Cuando te pida OS (sistema operativo), elige:
```
✓ Ubuntu 24.04 LTS
```

(Es Linux, es GRATIS, todos usan esto)

### **PASO 1.4: Crear cuenta**

- Email: usa tu email
- Contraseña: fuerte (mayús, números, símbolos)
- Pagar: tarjeta de crédito/débito

**Esperas ~5 minutos a que se cree la VPS.**

### **PASO 1.5: Obtener acceso**

Te llega email con:
```
IP: algo como 123.45.67.89
Contraseña: alguien_random
Usuario: root
```

**¡GUARDA ESTO! Lo necesitarás.**

---

## 🖥️ PASO 2: ACCEDER A TU VPS (5 minutos)

### **¿Qué es SSH?**
Una forma segura de hablar con tu computadora remota desde internet.

### **PASO 2.1: Abrir Terminal según tu Sistema Operativo**

**Si usas Windows 10 o Windows 11 (moderno):**
- Presiona la tecla **Windows** (⊞) 
- Escribe: **"terminal"** o **"powershell"**
- Haz click en **"Windows Terminal"** (recomendado) o **"Windows PowerShell"**
- *Ambos ya incluyen SSH - NO necesitas descargar PuTTY*

**Si usas Windows antiguo (7/8):**
- Descarga **PuTTY** desde: https://www.putty.org
- Descarga solo `putty.exe` (el primero de la lista)
- O instala **Windows Terminal** desde Microsoft Store (gratis)

**Si usas Mac:**
- Presiona **Cmd + Espacio**
- Escribe: **"terminal"**
- Haz click en la aplicación Terminal

**Si usas Linux (Ubuntu, Fedora, Mint, etc.):**
- Presiona **Ctrl + Alt + T** (abre terminal en la mayoría de distribuciones)
- O busca "Terminal" en el menú de aplicaciones
- O presiona **Super** (tecla Windows) y escribe "terminal"
- *Todos los Linux ya tienen SSH instalado*

### **PASO 2.2: Conectar a tu VPS**

**En Windows Terminal / PowerShell / Linux / Mac Terminal:**
```bash
ssh root@123.45.67.89

(Reemplaza 123.45.67.89 con TU IP de Hetzner)

Te pide contraseña:
```
password: (pega la contraseña del email)
```

**¡Listo! Estás adentro de tu VPS.**

Verás algo como:
```
root@vps-123~#
```

---

## 📦 PASO 3: INSTALAR TODO AUTOMÁTICAMENTE (20 minutos)

Aquí es donde MAGIA pasa. Un script hace todo por ti.

### **PASO 3.1: Descargar el script**

En la terminal (donde estás adentro del VPS), escribe:

```bash
cd /root
git clone https://github.com/tu-usuario/mvp-setup.git
cd mvp-setup
```

(Te proporciono los links correctos en TOMO II)

### **PASO 3.2: Ejecutar el script**

```bash
chmod +x install-noobie.sh
./install-noobie.sh
```

**¿Qué pasa ahora?**

El script:
- Actualiza Linux
- Instala Docker (contenedores)
- Descarga n8n (tu máquina de automatización)
- Descarga PostgreSQL (base de datos)
- Descarga Chroma (búsqueda inteligente)
- Descarga Ollama (IA local)
- Descarga Nginx (control de acceso)

**Esto toma ~15-20 minutos.**

Mientras esperas, puedes:
- Tomar café ☕
- Prepararte un sándwich 🥪
- Respirar profundo 😌

### **PASO 3.3: Verificar que funciona**

Cuando termina, escribe:

```bash
docker ps
```

Deberías ver algo como:
```
CONTAINER ID   IMAGE              STATUS
abc123def456   n8nio/n8n:latest   Up 2 minutes
xyz789...      postgres:15        Up 2 minutes
...
```

**¡Si ves eso, TODO ESTÁ FUNCIONANDO!** ✅

---

## 🌐 PASO 4: CONFIGURAR DOMINIO GRATUITO (10 minutos)

### **¿Qué es un dominio?**
La dirección de tu VPS en internet (ej: google.com).

El nuestro será GRATIS usando DuckDNS.

### **PASO 4.1: Registrar en DuckDNS**

1. Abre: **https://www.duckdns.org**
2. Haz clic: "Sign up" (registrarse)
3. Email + contraseña
4. Verifica email

### **PASO 4.2: Crear tu dominio**

Dentro de DuckDNS:
1. Haz clic: "Add Domain"
2. Escribe: `tuapellido` (ej: "perez")
3. Clic: "Add Domain"

**Te da:** `tuapellido.duckdns.org`

(Ej: `perez.duckdns.org`)

### **PASO 4.3: Copiar el TOKEN**

En la página de DuckDNS, ves un botón "Token".

Cópialo (lo necesitarás).

### **PASO 4.4: Conectar en tu VPS**

De vuelta en la terminal (dentro del VPS):

```bash
cd /root/mvp-setup
nano update-duckdns.sh
```

Reemplaza:
```bash
# ANTES
TOKEN="pega_tu_token_aqui"
DOMINIO="tuapellido"

# DESPUÉS (ejemplo)
TOKEN="abc123xyz789def456"
DOMINIO="perez"
```

Guarda con: `Ctrl + X`, luego `Y`, luego `Enter`

Ejecuta:
```bash
chmod +x update-duckdns.sh
./update-duckdns.sh
```

**¡Ahora tu VPS está en:** `tuapellido.duckdns.org`

---

## 🔐 PASO 5: CERTIFICADO SEGURO (SSL) - AUTOMÁTICO (5 minutos)

### **¿Qué es SSL?**
Hace que tu conexión sea segura (el candadito verde 🔒).

### **PASO 5.1: Instalar Let's Encrypt**

En la terminal:

```bash
cd /root/mvp-setup
./install-ssl.sh
```

Te pregunta:
```
Email: (tu email)
Dominio: (tuapellido.duckdns.org)
```

**¡Listo! Tu VPS tiene HTTPS seguro.**

---

## 🚀 PASO 6: ACCEDER A n8n (2 minutos)

### **PASO 6.1: Abrir en navegador**

En tu navegador, escribe:
```
https://tuapellido.duckdns.org
```

(Reemplaza "tuapellido" con TU dominio)

### **PASO 6.2: Primera vez**

Te pide crear usuario:
- Email: tu email
- Contraseña: fuerte

¡**BIENVENIDO A n8n!** 🎉

Verás una pantalla con:
```
Workflows
Automations
Credentials
...
```

---

## 📥 PASO 7: CONECTAR CLIENTE PILOTO (15 minutos)

### **PASO 7.1: ¿Qué necesitas del cliente?**

Pídele al cliente:
1. **Token Dropbox** (acceso a sus archivos)
2. **Token Notion** (donde escribirás el KG)

### **PASO 7.2: Obtener Token Dropbox (cliente lo hace)**

Cliente va a:
```
https://www.dropbox.com/developers/apps
```

1. "Create app"
2. Elige "Scoped access"
3. Elige "Full Dropbox"
4. Dale nombre: "MI_APP"
5. En "Permissions", marca: "files.content.read"
6. Genera "Access token"

**Cópialo y dáselo.**

### **PASO 7.3: Obtener Token Notion (cliente lo hace)**

Cliente va a:
```
https://www.notion.so/my-integrations
```

1. "Create new integration"
2. Dale nombre: "MI_APP"
3. Copia "Internal Integration Token"

**Dáselo.**

### **PASO 7.4: Agregar en n8n**

En n8n (https://tuapellido.duckdns.org):

1. Clic: "Credentials"
2. Clic: "+ New"
3. Tipo: "Dropbox"
4. Pega: Token Dropbox
5. Clic: "Save"

Repite con Notion.

**¡Ahora n8n puede acceder a datos del cliente!**

---

## ⚙️ PASO 8: CREAR PRIMER WORKFLOW (30 minutos)

### **¿Qué es un workflow?**
Una "receta" que le dices a n8n:
1. Lee de Dropbox
2. Analiza documentos
3. Crea KG en Notion
4. Guarda en base de datos

### **PASO 8.1: Crear workflow**

En n8n:
1. Clic: "+ New" (workflow)
2. Dale nombre: "Indexar Cliente Piloto"
3. Clic: "Create"

### **PASO 8.2: Agregar primer nodo**

1. En la pantalla blanca, clic derecho
2. Busca: "Dropbox"
3. Selecciona: "Dropbox - List Files"

Aparece una caja azul.

### **PASO 8.3: Configurar Dropbox**

En la caja azul:
1. "Authentication": Selecciona el credential Dropbox que agregaste
2. "Path": `/` (todos los archivos)
3. "Recursive": ON (busca en carpetas)

### **PASO 8.4: Agregar segundo nodo**

Desde la caja Dropbox, arrastra línea hacia la derecha.

Clic: "+"

Busca: "Notion"
Selecciona: "Notion - Create a database item"

### **PASO 8.5: Configurar Notion**

En la caja Notion:
1. "Authentication": Selecciona el credential Notion
2. "Database ID": (obtenlo de Notion - TOMO II)
3. "Properties":
   - Nombre: (from Dropbox file name)
   - Ruta: (from Dropbox file path)
   - Fecha: (today)

### **PASO 8.6: ACTIVAR Y PROBAR**

1. Arriba, clic: "Save"
2. Clic: "Execute workflow"

Verás:
```
✓ Dropbox: Encontró 5 archivos
✓ Notion: Creó 5 items
✓ Éxito!
```

**¡TU PRIMER WORKFLOW FUNCIONA!** 🎉

---

## ✅ VERIFICACIÓN (2 minutos)

### **¿Está todo funcionando?**

Checklist:

- ✅ VPS Hetzner creada y accesible
- ✅ Docker corriendo (`docker ps`)
- ✅ n8n accesible en https://tuapellido.duckdns.org
- ✅ Credentials Dropbox + Notion agregados
- ✅ Primer workflow ejecutado
- ✅ Notion tiene items creados

Si TODOS están ✅, **¡FELICIDADES!**

---

## ❌ PROBLEMAS COMUNES (Troubleshooting Rápido)

### **"No puedo conectar a la VPS"**

```bash
# Comprueba que tienes la IP correcta
# Debe ser algo como: 123.45.67.89

# Intenta:
ssh -v root@123.45.67.89
# (El -v muestra qué está pasando)
```

### **"Docker dice que no existe"**

```bash
# Reinstala Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### **"No puedo ver n8n en el navegador"**

```bash
# Verifica que está corriendo
docker logs n8n-mvp

# Si dice error, reinicia
docker restart n8n-mvp
```

### **"Dropbox/Notion no funciona"**

Comprueba:
- ✓ Copiaste el token correcto
- ✓ El token no tiene espacios al inicio/fin
- ✓ El cliente dio permisos en su cuenta

---

## 🎯 PRÓXIMOS PASOS

### **Ahora que funciona:**

1. **Lee TOMO II** (explicación detallada)
2. **Agrega Cliente 2** (repite PASO 7 con otro cliente)
3. **Mejora el workflow** (agrega extracción de entidades)
4. **Activa VPS gratuita** (para tu asistente personal)

---

## 📞 SOPORTE

### **Si algo no funciona:**

1. Revisa **Troubleshooting Rápido** (arriba)
2. Lee **TOMO II** (explicación completa)
3. Busca el error en Google: `"n8n " + tu error`

---

## 🏆 ¡LO HICISTE!

Acabas de crear tu primer sistema SaaS multi-cliente.

Eso es **INCREÍBLE** para un noobie.

**Ahora sigue a TOMO II para entender qué hicimos.**

---

**Estado:** ✅ Sistema funcionando  
**Clientes activos:** 1 (cliente piloto)  
**Costo mensual:** €14  
**Tu asistente:** Próximamente (TOMO II)

---

## 📋 HOJA DE REFERENCIA RÁPIDA

```
Mi VPS: https://tuapellido.duckdns.org
IP VPS: 123.45.67.89 (tu IP Hetzner)
SSH: ssh root@123.45.67.89

Cliente Piloto:
├─ Dropbox Token: abc123...
├─ Notion Token: def456...
├─ Dominio: tuapellido.duckdns.org
└─ Viendo en: su Notion personal

Workflows activos:
└─ "Indexar Cliente Piloto"
   ├─ Lee: Dropbox cliente
   └─ Escribe: Notion cliente

Próximos clientes:
├─ Cliente B: empresa-b.duckdns.org
└─ Cliente C: empresa-c.duckdns.org
   (misma VPS, zero costo adicional)
```

---

**¡Felicidades, eres un SaaS builder! 🚀**

