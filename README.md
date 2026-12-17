<div align="center">

# 🧩 Odoo Modules — Celia Hernández

**Módulos personalizados de Odoo desarrollados para procesos reales de negocio**
Inventario · Compras · Ventas · Proyectos · Helpdesk · RR. HH. · Integraciones

![Odoo](https://img.shields.io/badge/Odoo-16%20%7C%2018%20%7C%2019-714B67?logo=odoo&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-LGPL--3-blue)

</div>

---

## 👩‍💻 Sobre mí

Ingeniera en Sistemas Computacionales y desarrolladora de Odoo ERP. Diseño, desarrollo y mantengo módulos a la medida, migro versiones y administro instancias en producción para usuarios en varios países.

- 🔧 Desarrollo de módulos (modelos, vistas, seguridad, reportes QWeb, wizards, controladores)
- 🔄 Migraciones entre versiones de Odoo
- 🎨 Conversión de personalizaciones hechas con Studio a módulos propios
- 🔗 Integraciones con APIs externas (WhatsApp, Meta, servicios REST)
- 🐳 Entornos de desarrollo con Docker y despliegue en Odoo.sh

---

## 🌿 Ramas

Cada versión de Odoo tiene su propia rama. **Los módulos están en la rama de su versión**, no en `main`.

| Rama | Versión de Odoo | Estado |
|------|-----------------|--------|
| [`16.0`](../../tree/16.0) | Odoo 16 | 🟢 Disponible |
| `18.0` | Odoo 18 | 🔜 Próximamente |
| `19.0` | Odoo 19 | 🔜 Próximamente |

---

## 📦 Módulos

> Haz clic en el nombre para ver el código y el README de cada módulo.

### ⭐ Destacados

| Módulo | Área | Problema que resuelve | Qué hace |
|--------|------|-----------------------|----------|
| [`almx_stock_extends`](../../tree/16.0/almx_stock_extends) | Inventario | En las entregas de varios pasos, los PICK y OUT creados a mano quedaban sueltos y no se sabía qué salida correspondía a qué preparación. | Relaciona automáticamente los PICK con sus OUT: el campo es de solo lectura cuando el sistema crea los movimientos y se puede elegir a mano cuando se crean manualmente. Detecta el tipo de movimiento (PICK, OUT, IN), lo liga con la orden de venta de refacciones y agrega botones para crear el OUT o la transferencia interna relacionados. |
| [`almx_lab`](../../tree/16.0/almx_lab) | Inventario · Laboratorio | No había forma de saber qué productos debía programar el laboratorio antes de surtirlos, ni cuánto tiempo tomaba hacerlo. | Marca productos como *programables*. Al preparar una transferencia, carga esos productos en tareas de laboratorio con botones de **Iniciar** y **Terminar** que registran la fecha de inicio, la de fin y la duración total. |
| [`almx_report_templates`](../../tree/16.0/almx_report_templates) | Aprobaciones · TI | Los préstamos de equipo de cómputo se aprobaban sin registrar qué equipo se entregaba. | Agrega a las solicitudes de aprobación líneas de préstamo con categoría, modelo y número de serie. Clasifica los productos como equipo de TI, laptop o cargador y asigna una ubicación de inventario a cada empleado para saber qué tiene en resguardo. |
| [`almx_process_op`](../../tree/16.0/almx_process_op) | Aprobaciones · Finanzas | Finanzas no podía distinguir las solicitudes que siguieron el proceso de Operaciones de las que se saltaron pasos. | Agrega a las aprobaciones las marcas *dentro de proceso* y *fuera de proceso*, más el motivo cuando una solicitud salió del flujo, con grupos de seguridad para quién puede verlas y editarlas. |
| [`almx_pricelock`](../../tree/16.0/almx_pricelock) | Ventas · Inventario | Cualquier usuario podía cambiar el precio de venta de un producto, lo que generaba errores en las cotizaciones. | Crea el grupo **"Editar precio de venta"**: solo sus miembros pueden modificar el precio. La regla se valida en el servidor, no solo en la vista. |
| [`almx_wati_whatsapp`](../../tree/16.0/almx_wati_whatsapp) 🧪 | Integración | Los clientes no recibían aviso cuando se confirmaba su pedido. | *Prueba de concepto:* al confirmar una orden de venta envía un mensaje de WhatsApp por API REST y registra la respuesta en el log. |

<details>
<summary><b>Ver todos los módulos</b></summary>

| Módulo | Área | Problema que resuelve | Qué hace |
|--------|------|-----------------------|----------|
| [`almx_purchases`](../../tree/16.0/almx_purchases) | Compras | El número de pedimento de importación no se capturaba, o se capturaba en documentos que no correspondían. | Agrega el campo **Pedimento** solo en las recepciones (IN) y lo valida, incluso cuando la recepción viene de una entrega parcial. |
| [`almx_barcode`](../../tree/16.0/almx_barcode) | Inventario | Desde la app de Código de barras se validaban transferencias sin el control de inventario. | Oculta el botón **Validar** en la interfaz de Código de barras, controlado por un grupo de seguridad. |
| [`almx_csf`](../../tree/16.0/almx_csf) | Contactos · Facturación | La Constancia de Situación Fiscal de cada cliente estaba repartida en correos y carpetas, lo que causaba errores al facturar. | Agrega al contacto el campo para adjuntar la **CSF** y deja en el chatter el registro de cada vez que se sube o se cambia. |
| [`almx_guiasm`](../../tree/16.0/almx_guiasm) | Proyectos | Los formatos terminados de las guías mecánicas no quedaban ligados a su tarea. | Agrega a las tareas de proyecto el adjunto **Formatos acabados**, con registro de cambios en el chatter. |
| [`almx_structural_elev`](../../tree/16.0/almx_structural_elev) | Helpdesk | Los tickets de elevación estructural no tenían fechas para comparar lo planeado con lo real. | Agrega a los tickets la fecha de inicio programada, la fecha de fin y la fecha efectiva de término. |
| [`almx_hr_leave`](../../tree/16.0/almx_hr_leave) | RR. HH. | La descripción de una ausencia se podía editar después de confirmarla. | Bloquea la descripción de las ausencias una vez confirmadas. |
| [`almx_rewards`](../../tree/16.0/almx_rewards) | Ventas | No había forma de premiar a los clientes frecuentes. | Sistema básico de lealtad: acumula puntos en el cliente y permite aplicarlos al confirmar una venta. |
| [`almx_action_approvals`](../../tree/16.0/almx_action_approvals) 🚧 | Aprobaciones · TI | Las solicitudes de equipo de cómputo no indicaban qué equipo exacto se pedía. | *En desarrollo:* agrega a la aprobación una lista de equipos con producto, número de serie y cantidad, y una acción al aprobar. |

</details>

<sub>🧪 Prueba de concepto · 🚧 En desarrollo</sub>

---

## 🗂️ Estructura de cada módulo

Los módulos siguen esta estructura, sin importar su prefijo. Los que aún no la tienen completa se van actualizando.

```text
<prefijo>_<tema>/
├── __init__.py
├── __manifest__.py
├── README.md              # Qué hace, cómo se usa, capturas
├── models/
├── views/
├── security/
│   ├── ir.model.access.csv
│   └── security.xml
├── data/
├── report/
├── wizard/
├── i18n/                  # es_MX.po
├── tests/
└── static/description/
    ├── icon.png
    └── index.html         # Página que muestra Odoo en Apps
```

---

## 🚀 Instalación

```bash
# 1. Clonar la rama de la versión que necesitas
git clone -b 16.0 https://github.com/btrisgood7/odoo-portafolio.git

# 2. Agregar la carpeta al addons_path en odoo.conf
addons_path = /opt/odoo/addons,/ruta/al/repo

# 3. Reiniciar Odoo, actualizar la lista de aplicaciones e instalar el módulo
```

---

## 📐 Convenciones

- **Nombres:** `<prefijo>_<tema>` en minúsculas y con guion bajo. El prefijo indica el origen del módulo:

  | Prefijo | Origen |
  |---------|--------|
  | `almx_` | Desarrollos para una empresa del sector de elevadores |
  | `dask_` | Proyectos freelance (DaskTech) |
  | _sin prefijo_ | Prácticas y módulos de aprendizaje |
- **Versión:** `<odoo>.<mayor>.<menor>.<parche>`, por ejemplo `16.0.1.0.0`.
- **Commits:** `[ADD]`, `[FIX]`, `[IMP]`, `[REF]`, `[MIG]` + módulo + descripción.
  Ejemplo: `[ADD] almx_pricelock: bloqueo de precios en cotizaciones`
- **Secretos:** nunca en código. Las API keys se guardan en `ir.config_parameter` o en Ajustes.

---

## 📄 Licencia

Los módulos se distribuyen bajo [LGPL-3](LICENSE), salvo que el `__manifest__.py` indique otra.

---

<div align="center">

📧 **[celiahdza0709@gmail.com](mailto:celiahdza0709@gmail.com)** · 💼 **[LinkedIn](https://www.linkedin.com/in/celia-hern%C3%A1ndez-501b2a30a)**

</div>