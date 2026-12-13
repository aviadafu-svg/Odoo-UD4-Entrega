# SGE Odoo 19 — Construcciones Vértice & Obra S.L.

Proyecto de Sistema de Gestión Empresarial (SGE) basado en **Odoo 19** y **PostgreSQL 15** desplegado con **Docker Compose**, adaptado a una **empresa de construcción y reformas**.

---

## 1. Problema organizativo y propuesta de valor
En una empresa de construcción conviven tres áreas que suelen estar desconectadas (hojas de cálculo, partes en papel y facturación manual):
1. **Planificación y control de obras:** seguimiento por fases de cada obra, asignación de tareas a operarios y control real de horas invertidas.
2. **Abastecimiento y maquinaria:** control de stock de materiales (cemento, acero, ladrillo), compras a proveedores y mantenimiento preventivo/correctivo de maquinaria pesada.
3. **Captación y atención al cliente (Sitio Web + CRM):** portal web corporativo conectado directamente con el ERP para convertir solicitudes de presupuesto en registros reales dentro de Odoo.

---

## 2. Estructura del repositorio

```text
.
├── docker-compose.yml            # Orquestación Odoo 19 + PostgreSQL 15 + volúmenes persistentes
├── .env / .env.example           # Variables de entorno del proyecto
├── config/odoo.conf              # Configuración de Odoo
├── assets/                       # Logotipo e imágenes corporativas y de catálogo
├── backups/construccion_erp.zip  # Copia completa (BD PostgreSQL + filestore con imágenes)
├── Presentacion_12_min.pptx      # Presentación de 12 minutos (Dual Presencial)
└── README.md
```

---

## 3. Despliegue rápido con Docker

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

### Paso 2: Restaurar la copia completa en Odoo
1. Abre en el navegador: **http://localhost:8069/web/database/manager**
2. Pulsa **Restore Database**, introduce la Master Password **`admin1234`**, selecciona el archivo `backups/construccion_erp.zip` y escribe `construccion_erp` como nombre de base de datos.
3. Accede al ERP y al Sitio Web en: **http://localhost:8069**

### Paso 3: Verificar persistencia tras reiniciar
```powershell
docker compose down
docker compose up -d
```
Al volver a entrar en `http://localhost:8069`, la base de datos `construccion_erp`, los usuarios, obras, stock, facturas y páginas web siguen intactos gracias a los volúmenes persistentes `odoo-db-data` y `odoo-web-data`.

---

## 4. Trabajo colaborativo en red local (Aleix + Luis)
1. En el PC Host (donde corre Docker), abre **Panel de control → Sistema y seguridad → Firewall de Windows Defender → Configuración avanzada → Reglas de entrada → Nueva regla…**:
   - **Tipo de regla:** Puerto (`TCP`, puerto específico `8069`).
   - **Acción:** Permitir la conexión.
   - **Perfil:** Dominio y Privado (asegúrate de que el perfil de red Wi-Fi en Windows esté en **Privado**).
2. Comprueba la IP local del portátil con `ipconfig` y pásale al compañero la dirección `http://IP_DEL_HOST:8069`.

---

## 5. Módulos estándar instalados en Odoo 19

| Módulo | Tipo | Uso en la empresa de construcción | Responsable |
| :--- | :--- | :--- | :--- |
| **Proyecto (`project`)** | Principal | Gestión de obras por fases y tareas | Aleix |
| **Ventas (`sale_management`)** | Complementario | Presupuestos y pedidos de obra | Aleix |
| **Facturación (`account`)** | Complementario | Certificaciones de obra, facturas y cobros | Aleix |
| **Compras (`purchase`)** | Complementario | Pedidos de áridos, cemento y acero a proveedores | Aleix |
| **Inventario (`stock`)** | Complementario | Almacén de materiales y recepciones | Aleix |
| **Partes de horas (`hr_timesheet`)** | Adicional | Imputación de horas reales de operarios en obra | Aleix |
| **Mantenimiento (`maintenance`)** | Adicional (avanzado) | Control de maquinaria pesada y revisiones | Aleix |
| **CRM (`crm`)** | Complementario | Embudo de solicitudes de presupuesto | Luis |
| **Sitio Web (`website`, `website_crm`, `website_sale`)** | Apartado Adicional (Presencial) | Web corporativa nativa + catálogo real + formulario conectado a CRM | Luis |

---

## 6. Usuarios y roles creados

| Rol | Usuario (login) | Contraseña | Permisos principales |
| :--- | :--- | :--- | :--- |
| **Gerente / Admin** | `gerente@vertice.es` | `vertice123` | Administración completa del sistema |
| **Jefe de Obra** | `jefeobra@vertice.es` | `vertice123` | Proyectos, partes de horas, compras, inventario y maquinaria |
| **Operario de Obra** | `operario@vertice.es` | `vertice123` | Tareas asignadas e imputación de horas |
| **Cliente Promotor (Portal)** | `cliente@promotoralevante.es` | `vertice123` | Acceso portal para consultar sus obras, pedidos y facturas |
| **Administrador técnico** | `admin` | `admin1234` | Cuenta maestra inicial de Odoo |

---

## 7. Flujo completo para la demostración (Aleix)
1. **Abastecimiento (`Compras → Inventario`):** mostrar el pedido de cemento y ladrillos a *Materiales y Áridos del Turia S.L.* y su stock en almacén.
2. **Maquinaria (`Mantenimiento`):** enseñar el inventario de maquinaria (*Miniexcavadora CAT-303*, *Grúa GT-28*, *Hormigonera H350*) y la petición de revisión preventiva abierta.
3. **Ejecución (`Ventas → Proyecto → Partes de horas → Facturación`):**
   - Presupuesto confirmado para *Promotora Residencial Levante S.A.* (`OBRA-MIRADOR-2026`).
   - Tablero Kanban de la obra *Obra Edificio Mirador - Fase I* con sus 4 etapas y tareas.
   - Registro de horas imputadas por el operario (`6,5 h`).
   - Factura contabilizada lista para registrar el cobro en directo (`Registrar pago`).

---

## 8. Sitio Web nativo, CRM y Presentación (Luis)
El Sitio Web utiliza imágenes almacenadas en el propio `filestore`:

- **Inicio (`/`):** nombre de la empresa (*Construcciones Vértice & Obra S.L.*), propuesta de valor, 3 bloques del reto organizativo y enlaces directos a `/servicios` y `/contacto`.
- **Productos y servicios (`/servicios`):** 3 líneas principales de servicio y catálogo dinámico conectado a los **6 productos reales publicados en Odoo** (también accesibles en `/shop`).
- **Contacto (`/contacto`):** dirección (*Av. de la Arquitectura 42, Pol. Ind. Norte, 46015 Valencia*), teléfono (`+34 960 123 456`), correo (`contacto@construccionesvertice.es`), horario (*Lunes a viernes, 08:00–14:00 y 15:30–18:30*) y formulario conectado directamente a **`CRM → Oportunidades`** (con página de confirmación `/contacto/gracias`).
- **Presentación:** [Presentacion_12_min.pptx](./Presentacion_12_min.pptx) con 10 diapositivas, tiempos repartidos al 50 % y notas del presentador para clavar los 12 minutos de la modalidad **Dual Presencial**.
