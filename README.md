# SGE Odoo 19 — Construcciones Vértice & Obra S.L.

Proyecto de Sistema de Gestión Empresarial (SGE) basado en **Odoo 19** y **PostgreSQL 15** desplegado con **Docker Compose**, adaptado a una **empresa de construcción y reformas**.

---

## 1. Problema organizativo y propuesta de valor
En una empresa de construcción conviven tres áreas que suelen estar desconectadas (hojas de cálculo, partes en papel y facturación manual):
1. **Planificación y control de obras:** seguimiento por fases de cada obra, asignación de tareas a operarios y control real de horas invertidas.
2. **Abastecimiento y maquinaria:** control de stock de materiales (cemento, acero, ladrillo), compras a proveedores y mantenimiento preventivo/correctivo de maquinaria pesada.
3. **Captación y atención al cliente (Sitio Web + CRM):** portal web corporativo conectado directamente con el ERP para convertir solicitudes de presupuesto en registros reales dentro de Odoo.

---

## 2. Despliegue base con Docker (Persona A — PC Host)

### Requisitos previos
- **Docker Desktop** instalado y abierto.

### Paso 1: Arrancar los contenedores
```powershell
docker compose up -d
```
Comprobar que ambos contenedores están activos (`construccion_postgres` en estado `healthy` y `construccion_odoo` en `Up`):
```powershell
docker compose ps
```
Accede en el navegador a: **http://localhost:8069**

### Paso 2: Verificar persistencia tras reiniciar
```powershell
docker compose down
docker compose up -d
```
La base de datos y los archivos subidos se conservan intactos gracias a los volúmenes persistentes `odoo-db-data` y `odoo-web-data`.

---

## 3. Trabajo colaborativo en red local (Persona A + Persona B)
1. En el PC Host (donde corre Docker), abre **Panel de control → Sistema y seguridad → Firewall de Windows Defender → Configuración avanzada → Reglas de entrada → Nueva regla…**:
   - **Tipo de regla:** Puerto (`TCP`, puerto específico `8069`).
   - **Acción:** Permitir la conexión.
   - **Perfil:** Dominio y Privado (asegúrate de que el perfil de red Wi-Fi en Windows esté en **Privado**).
2. Comprueba la IP local del portátil con `ipconfig` y pásale al compañero la dirección `http://IP_DEL_HOST:8069`.

---

## 4. Módulos del núcleo ERP (Persona A)

| Módulo | Tipo | Uso en la empresa de construcción |
| :--- | :--- | :--- |
| **Proyecto (`project`)** | Principal | Gestión de obras por fases y tareas |
| **Ventas (`sale_management`)** | Complementario | Presupuestos y pedidos de obra |
| **Facturación (`account`)** | Complementario | Certificaciones de obra, facturas y cobros |
| **Compras (`purchase`)** | Complementario | Pedidos de áridos, cemento y acero a proveedores |
| **Inventario (`stock`)** | Complementario | Almacén de materiales y recepciones |
| **Partes de horas (`hr_timesheet`)** | Adicional | Imputación de horas reales de operarios en obra |
| **Mantenimiento (`maintenance`)** | Adicional (avanzado) | Control de maquinaria pesada y revisiones |

---

## 5. Usuarios y roles configurados

| Rol | Usuario (login) | Contraseña | Permisos principales |
| :--- | :--- | :--- | :--- |
| **Gerente / Admin** | `gerente@vertice.es` | `vertice123` | Administración completa del sistema |
| **Jefe de Obra** | `jefeobra@vertice.es` | `vertice123` | Proyectos, partes de horas, compras, inventario y maquinaria |
| **Operario de Obra** | `operario@vertice.es` | `vertice123` | Tareas asignadas e imputación de horas |
| **Cliente Promotor (Portal)** | `cliente@promotoralevante.es` | `vertice123` | Acceso portal para consultar sus obras, pedidos y facturas |
| **Administrador técnico** | `admin` | `admin1234` | Cuenta maestra inicial de Odoo |

---

## 6. Flujo de trabajo principal (Persona A)
1. **Abastecimiento (`Compras → Inventario`):** pedido confirmado a *Materiales y Áridos del Turia S.L.* y recepción validada en almacén.
2. **Maquinaria (`Mantenimiento`):** inventario de 3 máquinas (*Miniexcavadora CAT-303*, *Grúa GT-28*, *Hormigonera H350*) y petición preventiva abierta.
3. **Ejecución (`Ventas → Proyecto → Partes de horas → Facturación`):**
   - Presupuesto confirmado para *Promotora Residencial Levante S.A.* (`OBRA-MIRADOR-2026`).
   - Proyecto *Obra Edificio Mirador - Fase I* con 4 etapas y 3 tareas.
   - Imputación de `6,5 h` en partes de horas.
   - Factura contabilizada lista para registrar el cobro en directo (`Registrar pago`).
