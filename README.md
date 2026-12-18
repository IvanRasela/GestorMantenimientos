# 🛠️ Gestión de Mantenimientos, Flota y Stock

Aplicación web interna desarrollada con **FastAPI** y **React** para centralizar y automatizar la gestión de **vehículos, maquinaria pesada, utillaje, mantenimientos, stock de almacén y vencimientos de ITV** en entorno multiusuario.

> **Nota:** Este repositorio contiene únicamente la documentación y capturas de pantalla del proyecto con fines de muestra; el código fuente permanece privado.

---

## ✨ Funcionalidades principales

- **Gestión de Flota y Equipamiento:** Registro organizado de **Vehículos**, **Maquinaria / Vehículos Pesados** y **Utillaje**, con seguimiento de kilómetros u horas de trabajo, referencia interna, fotografía principal y expediente documental.
- **Historial de Mantenimientos:** Registro detallado de intervenciones con descuento automático de repuestos del almacén, buscador instantáneo, filtros por **tipo de equipo** y **rango de fechas (`Desde` – `Hasta`)**.
- **Almacén y Trazabilidad de Consumo:** Control de inventario con compatibilidad de repuestos por equipo e **historial de consumo** en cada artículo (muestra fecha, unidades descontadas, descripción y enlace directo a la ficha del equipo donde se utilizó).
- **Calendario Interactivo y Alertas de ITV:** Vista de calendario con código de colores por estado (**Al día**, **Próxima ≤ 30 días**, **Caducada**), iconos por tipo de equipo, previsualización rápida con acceso directo a la ficha técnica y **notificaciones automáticas por correo electrónico**.
- **Ordenación y Exportación Profesional:**
  - Ordenación rápida haciendo clic en los encabezados de cualquier tabla (`↑` / `↓`).
  - Filtros rápidos por estado de ITV con contadores en tiempo real.
  - Exportación a **Excel (`.xls`) formateado y listo para imprimir** en horizontal, respetando filtros y ordenación activa.
  - Generación de **informes de ficha técnica e historial en PDF** por equipo y exportación del calendario a PDF.
- **Visor Integrado (Lightbox):** Previsualización directa de fotografías (con controles de zoom) y documentos PDF adjuntos sin necesidad de descargarlos.
- **Control de Acceso por Roles:** Autenticación multiusuario con perfiles diferenciados (`admin` y `user`) y gestión de usuarios desde el propio panel.

---

## 🧰 Tecnologías utilizadas

| Capa | Tecnologías |
| :--- | :--- |
| **Backend** | Python, FastAPI, SQLAlchemy, SQLite, tareas programadas para alertas SMTP |
| **Frontend** | React, React Router, React Big Calendar, React Icons, jsPDF |

---

## 📸 Capturas de pantalla

### 🔧 Panel de Mantenimientos
![Panel de Mantenimientos](images/mantenimientos.png)

Vista central del historial de mantenimientos. Permite buscar por texto, filtrar por tipo de equipo (**Vehículos**, **Maquinaria**, **Utillaje**) y por **rango de fechas**, ordenar columnas, exportar a Excel y registrar nuevas intervenciones descontando automáticamente los repuestos compatibles del almacén.

---

### 🚗 Gestión de Vehículos (Maquinaria y Utillaje)
![Gestión de Vehículos](images/vehiculos.png)

Listado completo con buscador, **filtros rápidos por estado de ITV** (*Todos*, *Al día*, *Próximos*, *Caducados*), ordenación por columnas y exportación directa a Excel. Cada fila se expande para consultar kilómetros/horas, materiales compatibles, fotografía principal y archivos adjuntos con visor Lightbox, además de generar la ficha técnica en PDF.

---

### 📦 Control de Almacén y Stock
![Control de Almacén](images/almacen.png)

Inventario centralizado de repuestos y consumibles con referencia, stock disponible y compatibilidad con vehículos, maquinaria y utillaje. Al desplegar cada artículo se muestra su **historial de consumo** con total de unidades utilizadas, fechas y enlace directo a los equipos donde se instaló.

---

### 📅 Calendario Interactivo de ITV
![Calendario de ITV](images/calendario.png)

Calendario mensual/semanal con semáforo visual de vencimientos (**Al día**, **Próxima**, **Caducada**), distinción por tipo de equipo, tarjeta emergente de vista rápida al hacer clic en cualquier evento y exportación directa a PDF.

---

## 🎯 Beneficios operativos

- **Cero olvidos de ITV:** Control visual inmediato en tablas y calendario, reforzado con avisos automáticos por correo.
- **Trazabilidad total:** Historial completo por vehículo, máquina y repuesto disponible en segundos.
- **Ahorro de tiempo en oficina y taller:** Informes listos para imprimir en Excel y PDF sin maquetación manual.
- **Control real del inventario:** Descuento automático de stock en cada mantenimiento y visibilidad de dónde se consume cada pieza.
