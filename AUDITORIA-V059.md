# Auditoría V0.5.9 candidata

Base V0.5.8; rama desarrollo-v059. Producción main sin cambios.

Correcciones: llamada duplicada de importación, bloqueo de nuevas categorías Todas, confirmación real del fallback de portapapeles.

Pruebas directas de funciones extraídas del HTML de la rama (V8):
- PASS: catálogo 300
- PASS: sembrado
- PASS: no repone borrados
- PASS: conserva edición
- PASS: categoría mayúsculas
- PASS: IDs duplicados
- PASS: estado inválido
- PASS: nombre vacío
- PASS: lista válida
- PASS: lista referencia rota
- PASS: migración v1
- PASS: migración v2
- PASS: sintaxis

Pendiente: pruebas DOM/Chromium, publicación, recuperación de almacenamiento, identificador reservado general y compatibilidad de datos antiguos. No se pudo materializar el archivo de Library en el contenedor. No se han usado datos personales.

## Continuación

Correcciones de navegación, filtros, contexto de exportación y normalización de ID reservado de listas. Prueba de colisión de ID superada.

Pruebas con almacenamiento simulado:
- PASS: guardado normal
- PASS: rechazo inválido
- PASS: cuota agotada
- PASS: rollback de edición
- PASS: modo recuperación
- PASS: sintaxis completa

Pendiente: persistencia inmediata de normalización al cargar, importación real y pruebas DOM/Android. Producción sin cambios.

## Persistencia y privacidad

Normalización de ID reservado persistida al cargar mediante la ruta existente de migración. Pruebas sintéticas:
- PASS: ID corregido y persistido
- PASS: fallo de persistencia conserva original
- PASS: JSON corrupto preservado
- PASS: sin llamadas externas explícitas
Revisión limitada al HTML; no se ha inventariado todo el repositorio ni su historial. Producción sin cambios.

## Pruebas del manejador real de importación con almacenamiento y DOM simulados
- PASS: importación válida
- PASS: cancelación
- PASS: JSON inválido
- PASS: fallo copia previa
- PASS: fallo guardado
No se ha ejecutado en navegador real. Datos sintéticos exclusivamente.

## Finalización de compra: función real con estado sintético
- PASS: finalización por sección
- PASS: finalización general
- PASS: cancelación
- PASS: sección sin comprados
Sin pruebas de interfaz en navegador.

## Gestión de productos: manejador real con DOM y commit simulados
- PASS: alta de producto
- PASS: edición conserva identidad y estado
- PASS: cantidad y unidad
- PASS: marca y nota
No equivale a prueba de navegador ni persistencia integrada.

## Gestión de listas: funciones reales con estado y commit simulados
- PASS: reordenación
- PASS: eliminación conserva otra lista
- PASS: eliminación conserva catálogo
- PASS: retorno a general
Pendiente: creación, renombrado, cambios de estado y pruebas integradas en navegador.

## Creación, renombrado y eliminación
Pruebas de fragmentos reales con estado y commit simulados:
- PASS: crear lista
- PASS: renombrar sin perder contenido
- PASS: eliminar producto y referencias
- PASS: conservar producto ajeno
Sin prueba integrada de navegador.

## Independencia de listas
Pruebas de renderPersonal y sus callbacks con DOM y commit simulados:
- PASS: marcar comprado en lista
- PASS: finalizar lista
- PASS: otra lista intacta
- PASS: general intacta
Primer intento falló por falta de style en el DOM simulado; corregido el entorno de prueba, no el código de aplicación. Sin navegador real.

## Exportación de texto
- PASS: exportación general excluye inactivos
- PASS: exportación personal independiente
- PASS: cantidad personal
Prueba de función real con datos sintéticos; portapapeles y compartir nativos pendientes.
