# Marketplace USC — documentación técnica, contratos API e integración

**Servicio:** API de Órdenes y Envíos (Equipo 1)  
**Versión declarada por la aplicación:** 3.0.0  

## 1. Propósito y alcance

Este servicio FastAPI gestiona órdenes de compra y capacidades logísticas: cobertura municipal, opciones y tarifas de envío, transportadoras, direcciones y datos logísticos de productos. Persiste la información del módulo en Supabase/PostgreSQL y se integra por HTTP con los servicios de inventario, notificaciones, contabilidad, seguimiento y autenticación central.

El repositorio no incluye una interfaz web. Las pantallas, su navegación y la experiencia visual corresponden al cliente consumidor del API; por ello, esta documentación no presenta esos criterios como funcionalidades implementadas por este servicio.

### Fuentes revisadas

- Aplicación HTTP y casos de uso: [`main.py`](../main.py), [`shipping.py`](../shipping.py).
- Modelos y reglas: [`schemas.py`](../schemas.py), [`domain.py`](../domain.py).
- Persistencia, autenticación e integraciones: [`database.py`](../database.py), [`auth.py`](../auth.py), [`integrations.py`](../integrations.py).
- Persistencia relacional y funciones transaccionales: [`sql/schema.sql`](../sql/schema.sql).
- Despliegue: [`render.yaml`](../render.yaml).
- Pruebas existentes: [`tests/test_api_contract.py`](../tests/test_api_contract.py), [`tests/test_domain.py`](../tests/test_domain.py), [`tests/test_integrations.py`](../tests/test_integrations.py).

## 2. Arquitectura hexagonal

### Vista lógica

```mermaid
flowchart LR
    Cliente[Cliente web o móvil]
    Admin[Cliente administrativo]
    Auth[Autenticación central<br/>JWT / JWKS]

    subgraph API[Adaptadores de entrada — FastAPI]
        Orders[main.py<br/>rutas de órdenes]
        Shipping[shipping.py<br/>rutas de logística]
    end

    subgraph Core[Aplicación y dominio]
        UseCases[Casos de uso<br/>crear orden, cotizar,<br/>cambiar estado]
        Rules[domain.py<br/>finanzas y transiciones]
        Contracts[schemas.py<br/>validación de entrada]
    end

    subgraph Out[Adaptadores de salida]
        DB[database.py<br/>cliente Supabase]
        HTTP[integrations.py<br/>clientes HTTP]
        SQL[(PostgreSQL / Supabase<br/>tablas y RPC transaccionales)]
    end

    Inventory[Inventario / Catálogo]
    Notify[Notificaciones]
    Accounting[Contabilidad]
    Tracking[Seguimiento]

    Cliente --> Orders
    Cliente --> Shipping
    Admin --> Shipping
    Orders -. valida .-> Auth
    Shipping -. valida .-> Auth
    Orders --> UseCases
    Shipping --> UseCases
    UseCases --> Rules
    UseCases --> Contracts
    UseCases --> DB
    DB --> SQL
    UseCases --> HTTP
    HTTP --> Inventory
    HTTP --> Notify
    HTTP --> Accounting
    HTTP --> Tracking
```

### Mapeo al código y nivel de cumplimiento

| Elemento hexagonal | Implementación actual | Observación |
|---|---|---|
| Adaptadores de entrada | Rutas FastAPI en `main.py` y router en `shipping.py` | Contratos HTTP documentados por OpenAPI. |
| Aplicación / casos de uso | Orquestación de órdenes y envíos en los controladores de ambos módulos | Las rutas también coordinan persistencia e integraciones; no hay una capa de casos de uso independiente. |
| Dominio | `domain.py` y validaciones Pydantic en `schemas.py` | Reglas monetarias y de transición están separadas; las reglas de logística siguen en el router de envíos. |
| Puertos de salida | No hay interfaces/Protocol explícitos | Los puntos de integración se identifican por las funciones utilizadas, pero no se inyectan contratos formales. |
| Adaptador de persistencia | `database.py` y `supabase-py` | Los repositorios consultan tablas y ejecutan RPC de PostgreSQL. |
| Adaptador HTTP | `integrations.py` y `httpx` | Encapsula llamadas a servicios externos; algunos detalles del flujo se ensamblan en `main.py`. |

**Evaluación arquitectónica honesta:** hay separación parcial por módulos y un dominio de reglas reutilizable, pero no es una arquitectura hexagonal estricta. Los controladores dependen directamente de Supabase y funciones de integración; no existen puertos intercambiables explícitos ni pruebas que reemplacen todos los adaptadores. Para cerrar esa brecha, extraer casos de uso y definir puertos pequeños para órdenes, catálogo, inventario, notificaciones, contabilidad y seguimiento antes de ampliar el acoplamiento.

### Flujos principales

1. **Crear orden:** validar JWT y rol → validar dirección/consentimiento y municipio DIVIPOLA → consultar producto en Catálogo/Inventario → cotizar envío y calcular totales → reservar inventario → ejecutar `crear_orden_transaccional` para guardar orden, ítems e historial.
2. **Cambiar estado:** autorizar al comprador/vendedor/administrador → validar la transición → ejecutar `actualizar_estado_orden_transaccional` → notificar a las partes y, según el estado, confirmar inventario, retener fondos, crear seguimiento o solicitar compensación/reembolso.
3. **Cotizar envío:** validar municipio → buscar zona y configuración logística activa por producto → aplicar tarifa del rango de peso o tarifa base documentada → devolver costo, desglose y advertencias.

## 3. Tecnologías y datos

- Python, FastAPI, Pydantic 2, Uvicorn y `httpx`.
- Supabase/PostgreSQL como almacenamiento; SQL define constraints, índices, RLS y RPC.
- JWT validado con issuer, audience y JWKS (RS256/ES256); HS256 solo si se configura el secreto correspondiente.
- Render como destino declarado en `render.yaml`.

### Entidades persistentes principales

| Tabla | Responsabilidad |
|---|---|
| `ord_pedidos` | Cabecera, estado, totales, direcciones, consentimiento y metadatos de despacho. |
| `ord_items_pedido` | Productos, cantidades, precios y desglose logístico de cada orden. |
| `ord_historial_estados` | Auditoría cronológica de las transiciones. |
| `env_municipios_oficiales` | Catálogo DIVIPOLA de departamentos y municipios. |
| `env_zonas`, `env_opciones_envio`, `env_zonas_opciones` | Cobertura y opciones activas por zona. |
| `env_tarifas`, `env_tarifas_historial` | Rangos de peso, valores y registro auditable de cambios. |
| `env_transportadoras` | Transportadoras configuradas. |
| `env_productos` | Peso, dimensiones, opción de envío y vendedor por producto. |
| `env_direcciones` | Direcciones del usuario y constancia de consentimiento. |

Las operaciones de creación de orden, cambio de estado, actualización de dirección y guardado de tarifa utilizan funciones transaccionales declaradas en `sql/schema.sql`. La restricción de rangos de tarifa usa intervalos semiabiertos `[peso_min_kg, peso_max_kg)`.

## 4. Contrato HTTP

### Convenciones

- Base local: `http://localhost:8000`; despliegue según URL del Web Service de Render.
- Documentación interactiva generada: `/docs`; contrato OpenAPI: `/openapi.json`.
- Los recursos de negocio requieren `Authorization: Bearer <JWT>`. `/`, `/api/health` y `/api/health/ready` son rutas operativas.
- Los identificadores son UUID salvo que se especifique lo contrario. Importes se expresan en COP; los campos monetarios se validan como decimales.
- JSON UTF-8. FastAPI devuelve errores de validación normalmente con HTTP 422 y objeto `detail`.
- Respuestas de error relevantes: 401 token inválido/ausente, 403 rol o propiedad insuficiente, 404 recurso inexistente, 409 transición/conflicto de negocio, 422 entrada inválida y 502 error bloqueante de un servicio externo.
- Las operaciones con creación explícita responden HTTP 201. Las eliminaciones con `204` no tienen cuerpo.

### Rutas implementadas

Todas las rutas de envíos se exponen bajo el prefijo `/api`.

| Método | Ruta | Entrada / parámetros principales | Acceso y comportamiento |
|---|---|---|---|
| `GET` | `/` | — | Metadatos del servicio y enlaces operativos. |
| `GET` | `/api/health` | — | Liveness. |
| `GET` | `/api/health/ready` | — | Comprueba conectividad/consulta a Supabase. |
| `POST` | `/api/ordenes` | `CrearOrdenInput` | Comprador o administrador; crea orden y reserva inventario. HTTP 201. |
| `GET` | `/api/ordenes` | `usuario_id` opcional, `rol` opcional | Comprador/vendedor consulta sus órdenes; administrador indica ambos filtros. |
| `GET` | `/api/ordenes/{orden_id}` | UUID | Comprador, vendedor asociado o admin; comprobante, ítems, historial y aviso de privacidad. |
| `GET` | `/api/ordenes/{orden_id}/rastreo` | UUID | Parte autorizada; estado, direcciones, logística y línea de tiempo. |
| `PUT` | `/api/ordenes/{orden_id}/direccion` | `DireccionOrdenInput` | Comprador o admin; solo antes de confirmar el pago. |
| `PUT` | `/api/ordenes/{orden_id}/estado` | `ActualizarEstadoInput` | Comprador solo cancela su orden; vendedor modifica órdenes propias; admin. |
| `GET` | `/api/envios/zonas` | `incluir_inactivas` opcional | Requiere JWT; inactivas solo admin. |
| `POST` | `/api/envios/zonas` | `ZonaInput` | Admin; municipio/departamento/código deben coincidir con DIVIPOLA. HTTP 201. |
| `PUT` | `/api/envios/zonas/{zona_id}` | `ZonaInput` | Admin; actualiza o desactiva zona. |
| `GET` | `/api/envios/municipios` | `departamento`, `buscar`, `limite` (1–500), `desde` | Requiere JWT; consulta catálogo oficial. |
| `GET` | `/api/envios/opciones` | `incluir_inactivas` opcional | Requiere JWT; inactivas solo admin. |
| `POST` | `/api/envios/opciones` | `OpcionEnvioInput` | Admin. HTTP 201. |
| `PUT` | `/api/envios/opciones/{opcion_id}` | `OpcionEnvioInput` | Admin; no desactiva la única opción de una zona activa. |
| `PUT` | `/api/envios/zonas/{zona_id}/opciones/{opcion_id}` | `AsociarOpcionInput` (`activa`) | Admin; asocia/desactiva opción sin dejar la zona sin opción activa. |
| `GET` | `/api/envios/tarifas` | Requeridos: `zona_id`, `opcion_envio_id` | Admin; lista tarifas ordenadas por peso. |
| `POST` | `/api/envios/tarifas` | Query: `zona_id`, `opcion_envio_id`; cuerpo `TarifaInput` | Admin; crea tarifa y auditoría. HTTP 201. |
| `PUT` | `/api/envios/tarifas/{tarifa_id}` | `TarifaInput` | Admin; modifica tarifa y registra auditoría. |
| `GET` | `/api/envios/tarifas/{tarifa_id}/historial` | UUID | Admin; historial de cambios de la tarifa. |
| `GET` | `/api/envios/transportadoras` | `incluir_inactivas` opcional | Requiere JWT; inactivas solo admin. |
| `POST` | `/api/envios/transportadoras` | `TransportadoraInput` | Admin. HTTP 201. |
| `PUT` | `/api/envios/transportadoras/{transportadora_id}` | `TransportadoraInput` | Admin. |
| `GET` | `/api/productos/{producto_id}/envio` | UUID | Vendedor propietario o admin. |
| `PUT` | `/api/productos/{producto_id}/envio` | `ProductoEnvioInput` | Vendedor o admin; registra peso/dimensiones y opción activa. |
| `DELETE` | `/api/productos/{producto_id}/envio` | UUID | Vendedor propietario o admin; desactiva ficha. HTTP 204. |
| `GET` | `/api/direcciones` | — | Usuario autenticado; lista sus direcciones. |
| `POST` | `/api/direcciones` | `DireccionInput` | Usuario autenticado; requiere consentimiento y municipio oficial. HTTP 201. |
| `PUT` | `/api/direcciones/{direccion_id}` | `DireccionInput` | Propietario; requiere consentimiento y municipio oficial. |
| `DELETE` | `/api/direcciones/{direccion_id}` | UUID | Propietario; conflicto si una orden ya la utiliza. HTTP 204. |
| `POST` | `/api/envios/cotizaciones` | `CotizacionInput` | Usuario autenticado; valida destino y devuelve desglose de envío. |

### Modelos de entrada

Los nombres y reglas siguientes corresponden a Pydantic; los campos opcionales pueden omitirse salvo que una regla de negocio específica los haga obligatorios.

| Modelo | Campos y validaciones destacadas |
|---|---|
| `CrearOrdenInput` | `vendedor_id` UUID, `items` (1–100), opcional `direccion_id` o datos de origen/destino/destinatario; aceptación explícita de tratamiento de datos para dirección nueva. `comprador_id` opcional no sustituye al usuario del JWT. Productos únicos. El cliente no puede enviar un descuento confiable. |
| `ItemInput` | `producto_id` UUID, `nombre_producto` 1–255, `cantidad > 0`, `precio_unitario >= 0` con hasta 2 decimales. |
| `ActualizarEstadoInput` | `nuevo_estado`, `observaciones` opcional, `requiere_reembolso` (por defecto false), `transportadora_id`, `numero_guia`, `fecha_estimada_entrega` opcionales. Para `ENVIADA` se requieren transportadora activa y guía. |
| `ZonaInput` | `nombre`, `departamento`, `municipio`, `municipio_codigo` de 5 dígitos y `activa`; los datos deben corresponder al catálogo DIVIPOLA. |
| `OpcionEnvioInput` | `nombre`, `modalidad`, `tiempo_minimo_dias` entre 0 y 365, `activa`. |
| `AsociarOpcionInput` | `activa` booleano. |
| `TarifaInput` | `peso_min_kg >= 0`, `peso_max_kg > peso_min_kg`, `valor >= 0` sin fracción de peso colombiano. |
| `TransportadoraInput` | `nombre`, `nit`, `contacto`, `activa`; el NIT se normaliza a dígitos y requiere al menos 5. |
| `ProductoEnvioInput` | Peso, largo, ancho y alto mayores que cero; `opcion_envio_id` UUID. |
| `DireccionInput` | Destinatario, teléfono, dirección, municipio/código/departamento, consentimiento obligatorio y `predeterminada` opcional. |
| `DireccionOrdenInput` | `direccion_id` o datos de una dirección nueva; la dirección nueva requiere consentimiento. |
| `CotizacionInput` | Municipio/código/departamento y 1–100 ítems; productos únicos. Cada ítem tiene UUID, cantidad positiva y precio no negativo. |

### Contratos de ejemplo

**Crear una orden** — ejemplo abreviado; se requiere token y datos de catálogo/logística válidos:

```http
POST /api/ordenes
Authorization: Bearer <JWT>
Content-Type: application/json
```

```json
{
  "vendedor_id": "22222222-2222-2222-2222-222222222222",
  "direccion_origen": "Calle 5 # 62-00",
  "ciudad_origen": "Cali",
  "direccion_entrega": "Avenida 6N # 28-10",
  "ciudad_entrega": "Cali",
  "ciudad_entrega_codigo": "76001",
  "destinatario_departamento": "VALLE DEL CAUCA",
  "destinatario_nombre": "Nombre del destinatario",
  "destinatario_telefono": "3001234567",
  "acepta_tratamiento_datos": true,
  "items": [
    {
      "producto_id": "33333333-3333-3333-3333-333333333333",
      "nombre_producto": "Producto",
      "cantidad": 1,
      "precio_unitario": 180000
    }
  ]
}
```

También se puede usar `direccion_id` para una dirección guardada propia y omitir los campos de destino/destinatario. `comprador_id` se deriva del `sub` del JWT. Antes de persistir, el servicio consulta el producto y valida estado, vendedor, precio, stock y peso contra el servicio externo.

**Cotizar envío:**

```json
{
  "ciudad_destino": "Cali",
  "municipio_codigo": "76001",
  "departamento_destino": "VALLE DEL CAUCA",
  "items": [
    {
      "producto_id": "33333333-3333-3333-3333-333333333333",
      "cantidad": 1,
      "precio_unitario": 180000
    }
  ]
}
```

**Cambiar estado:**

```json
{
  "nuevo_estado": "ENVIADA",
  "observaciones": "Despacho preparado",
  "transportadora_id": "44444444-4444-4444-4444-444444444444",
  "numero_guia": "GUIA-123",
  "fecha_estimada_entrega": "2026-12-01"
}
```

### Reglas de negocio relevantes

- La secuencia permitida es `PENDIENTE_PAGO → CONFIRMADA → EN_PREPARACION → LISTA_DESPACHO → ENVIADA → ENTREGADA → DEVOLUCION_SOLICITADA`. `CANCELADA` solo se permite antes del despacho; devolución solo desde `ENTREGADA`.
- Impuestos: 19 % del subtotal. El envío es gratis solo si subtotal **mayor** a COP 200.000; al alcanzar exactamente COP 200.000 no es gratis.
- Si no existe tarifa para el peso, la cotización aplica COP 15.000 como tarifa base y devuelve advertencia. La cotización requiere ficha logística activa y cobertura configurada.
- Una orden solo puede agrupar productos del vendedor indicado. El precio y stock se contrastan con el servicio de catálogo/inventario; el total se calcula en servidor.
- Las direcciones nuevas y guardadas utilizadas deben tener consentimiento de tratamiento. El código DIVIPOLA, municipio y departamento se validan contra el catálogo cargado.
- Los errores de notificación/contabilidad/seguimiento tras un cambio guardado se devuelven en `advertencias`; no revierten la transición. Un fallo de reserva de inventario impide crear la orden.

## 5. Matriz de integración entre microservicios

Los contratos de esta tabla son los que consume el código de este repositorio. Salvo las pruebas mock citadas, no se verificó aquí la disponibilidad ni el esquema real del servidor remoto. Las rutas, autenticación, idempotencia y semántica de compensación deben acordarse y probarse entre equipos.

| Sistema / equipo | Dirección y momento | Contrato consumido por Equipo 1 | Efecto si falla | Evidencia actual / pendiente |
|---|---|---|---|---|
| Autenticación central / Supabase Auth | Entrada; en cada solicitud protegida | JWT Bearer; firma HS256 con secreto configurado o RS256/ES256 mediante JWKS; valida `exp`, `sub`, issuer y audience. Rol de admin en `app_metadata.role`. | 401 para token inválido; 503 si JWKS no está disponible. | Implementación en `auth.py`. Pruebas cubren token de desarrollo deshabilitado; falta evidencia de token real de cada rol y rotación de claves. |
| Catálogo / Inventario — Equipo 4 | Saliente al crear orden | `GET {URL_INVENTARIO}/api/productos/{producto_id}`; lee `activo`/`active`, vendedor, precio, stock y peso. | Producto inaccesible o respuesta inválida impide crear orden (502); datos comerciales discrepantes generan 409. | Código implementado; contratos simulados de reserva/confirmación en `test_integrations.py`. Falta prueba contra servicio integrado y confirmar formato de respuesta de producto. |
| Inventario — Equipo 4 | Saliente al crear orden | `POST {URL_INVENTARIO}{INVENTARIO_RESERVE_PATH}` con `{"referencia_id": "<numero_orden>", "items": [{"producto_id": "<uuid>", "cantidad": 1}]}`. Timeout HTTP configurado: 8 s. | Fallo impide crear orden (502). Confirmar la semántica de reserva/cancelación y comportamiento ante timeout ambiguo. | Dos pruebas con `httpx.post` mock verifican ruta/cuerpo de reserva y confirmación; no son evidencia de ejecución remota. |
| Inventario — Equipo 4 | Saliente al confirmar | `POST {URL_INVENTARIO}{INVENTARIO_CONFIRM_PATH}/{referencia_id}` sin cuerpo JSON. | Se conserva el estado y se agrega advertencia. | Contrato cubierto con mock; falta confirmar ruta, respuesta e idempotencia con Equipo 4. |
| Inventario — Equipo 4 | Saliente al cancelar antes del despacho | `POST {INVENTARIO_ADJUSTMENT_PATH con producto_id}/` con `{"tipo":"AJUSTE","cantidad":N,"nota":"Compensación por cancelación de orden ..."}`. | Se conserva la cancelación y se advierte por producto. | Payload visible en código; Equipo 4 debe confirmar si `cantidad` positiva devuelve unidades al stock o si el contrato requiere otra convención. |
| Notificaciones — Equipo 3 | Saliente tras cada transición | `POST {URL_NOTIFICACIONES}/api/notificaciones` por comprador y vendedor: `usuario_id`, `tipo`, `titulo`, `mensaje`, `referencia_id`, `referencia_tipo`. | La transición ya guardada no revierte; se agrega advertencia y log. | Adaptador con timeout de 8 s y gestión de error en `integrations.py`; faltan confirmación de esquema, autenticación y evidencia E2E. |
| Contabilidad — Equipo 6 | Saliente al confirmar | `POST {URL_CONTABILIDAD}/api/contabilidad/escrow/retener` con `pedido_id`, `vendedor_id`, `comprador_id`, `monto_subtotal`. | No revierte la transición; agrega advertencia. | Payload implementado; falta confirmar moneda/unidades, autenticación, clave de idempotencia y resultado real. |
| Contabilidad — Equipo 6 | Saliente al cancelar con reembolso solicitado | `POST {URL_CONTABILIDAD}/api/contabilidad/escrow/bloquear/{pedido_id}` con `razon_pqr`. | No revierte la cancelación; agrega advertencia. | Payload implementado; falta aceptación formal del contrato con el Equipo 6 y prueba integrada. |
| Seguimiento — Equipo 5 | Saliente al confirmar | `POST {URL_SEGUIMIENTO}/api/seguimiento/crear` con `pedido_id`, vendedor/comprador, guía/transportadora, origen, destino, dirección, peso, valor declarado y observaciones. | Se conserva el estado y se agrega advertencia. | La llamada se construye en `main.py`; falta confirmar si el servicio ofrece exactamente esta ruta y estructura, además de autenticación e idempotencia. |
| Supabase / PostgreSQL | Saliente en operaciones de negocio | Consultas por tablas `ord_*`, `env_*`; RPC de creación/estado/dirección/tarifa declaradas en `sql/schema.sql`. | Error de datos mapeado a 409 para conflictos conocidos o 502 en error de base de datos. | Esquema y llamadas disponibles en el repositorio; no se adjunta evidencia de migración aplicada en un proyecto Supabase. |

**Configuración no secreta relevante:** `SUPABASE_URL`, `SUPABASE_KEY`, `URL_INVENTARIO`, `INVENTARIO_RESERVE_PATH`, `INVENTARIO_CONFIRM_PATH`, `INVENTARIO_ADJUSTMENT_PATH`, `URL_NOTIFICACIONES`, `URL_CONTABILIDAD`, `URL_SEGUIMIENTO`, `AUTH_URL`, `JWKS_URL`, `JWT_ISSUER`, `JWT_AUDIENCE`, `ALLOW_DEV_TOKEN`. Los valores sensibles deben residir en el gestor de secretos del entorno y nunca en esta documentación. `ALLOW_DEV_TOKEN` debe permanecer desactivado en despliegues.

## 6. Matriz de evidencias y verificación

La columna “estado” diferencia evidencia reproducible en el repositorio de evidencia que todavía se debe recopilar. No se declaran como ejecutadas integraciones remotas, despliegues, ceremonias ágiles ni pruebas de usuario que no aparecen en los artefactos revisados.

| ID | Criterio / resultado esperado | Evidencia disponible | Estado | Evidencia adicional para la entrega |
|---|---|---|---|---|
| EV-01 | Contrato OpenAPI contiene rutas principales y documentación navegable | `test_required_order_and_shipping_paths_are_documented`, `test_swagger_documentation_uses_expected_service_title`; rutas FastAPI y `/docs` | Implementado; suite local aprobada | Captura o exportación del `/openapi.json` del entorno desplegado. |
| EV-02 | Reglas de dominio verifican estados, cálculos, impuestos y umbral de envío | Pruebas de subtotal umbral, envío gratis, descuento y transiciones en `test_domain.py` | Cubierto por pruebas unitarias | Adjuntar salida de CI o reporte fechado de ejecución. |
| EV-03 | Validaciones de entrada rechazan códigos DIVIPOLA/rangos inválidos y descuentos no confiables | Pruebas de esquema en `test_api_contract.py` | Cubierto por pruebas de contrato/esquema | Añadir pruebas API HTTP para códigos 401/403/409/422. |
| EV-04 | Reserva y confirmación de inventario respetan la forma del payload | Pruebas de `httpx.post` mock en `test_integrations.py` | Mock aprobado; integración real pendiente | Evidencia E2E con respuestas de Equipo 4 y correlación por referencia de orden. |
| EV-05 | Notificaciones, contabilidad y seguimiento funcionan con sus equipos | Implementación de payloads y gestión de advertencias | Implementado en código; sin evidencia remota | Prueba de sandbox por evento, respuesta/correlation ID y captura de logs sin datos personales. |
| EV-06 | Esquema asegura integridad y persistencia transaccional | `sql/schema.sql`: constraints, claves, RLS e RPC | Código SQL disponible; aplicación real no verificada | Evidencia de ejecución/versionado de migración y transacciones en entorno de prueba. |
| EV-07 | Autorización central, roles y protección de datos personales | Verificación JWT en `auth.py`; ownership en rutas; consentimiento en dirección y pedido | Implementado; faltan pruebas integradas de roles | Casos para comprador, vendedor, admin y usuario ajeno; verificar que secretos no se envían al cliente. |
| EV-08 | Arquitectura hexagonal distingue dominio y adaptadores | `domain.py`, `database.py`, `integrations.py`, routers | Separación parcial; puertos/casos de uso independientes pendientes | Diagrama actualizado después de formalizar puertos y mover orquestación fuera de controladores. |
| EV-09 | Gestión ágil mantiene backlog, sprint y trazabilidad real | Este documento propone backlog/criterios; no se hallaron registros de sprint, tablero o revisión | Pendiente de evidencia del equipo | Enlazar tablero, HU aceptadas, incrementos, actas/revisión y trazabilidad a pruebas. |
| EV-10 | Interfaz y experiencia cumplen la rúbrica | No existe frontend en este repositorio | Fuera del alcance de este backend | Aportar evidencia del cliente web/móvil: recorrido extremo a extremo, validaciones, mensajes y pruebas con usuarios. |
| EV-11 | Pruebas V&V son trazables y con resultados verificables | 12 pruebas automatizadas existentes | Ejecutadas localmente: `python -m unittest discover -s tests -v` — **12 OK** | Mantener ejecución CI, agregar cobertura de rutas/permisos, persistencia y flujos reales. |

**Alcance de las pruebas aprobadas:** las 12 pruebas corresponden a validación de esquemas/OpenAPI, reglas de dominio y dos contratos de inventario simulados. No prueban el despliegue, Supabase real, permisos HTTP de punta a punta ni sistemas externos en vivo.

## 7. Gestión ágil del producto

No se encontraron artefactos históricos del tablero o sprints en los archivos revisados. El backlog siguiente es una **propuesta priorizada**, no un reporte de trabajo ya realizado. Las historias usan los contratos y brechas observados.

| Prioridad | Historia de usuario | Criterios de aceptación verificables | Evidencia asociada |
|---|---|---|---|
| P0 | Como comprador, quiero crear y consultar mis órdenes para completar una compra con costos transparentes. | JWT válido; comprador derivado del `sub`; producto/precio/stock validados; costo total calculado por backend; operación de creación e historial atómicos; usuario ajeno recibe 403. | EV-01, EV-02, EV-03, EV-06, EV-07. |
| P0 | Como administrador, quiero mantener cobertura, opciones, tarifas y transportadoras para definir una oferta de envío coherente. | Acceso admin desde `app_metadata.role`; código DIVIPOLA válido; no hay rangos solapados; auditoría de tarifa; zona mantiene al menos una opción activa. | EV-01, EV-03, EV-06, EV-07. |
| P0 | Como comprador/vendedor, quiero consultar el estado de mi pedido y aplicar transiciones permitidas para conocer su progreso. | Reglas de transición aplicadas; historial persistido en la misma transacción; solo actores autorizados modifican; despacho requiere transportadora activa y guía. | EV-02, EV-06, EV-07. |
| P1 | Como comprador, quiero guardar una dirección con consentimiento para usarla en futuras compras. | Municipio/código coinciden con catálogo; solo el propietario lee/modifica; solo una dirección predeterminada; no se elimina una dirección asociada a una orden. | EV-03, EV-06, EV-07. |
| P1 | Como equipo de integración, quiero contratos acordados y comprobados con los servicios dependientes para desplegar sin mocks. | Contrato de request/response, autenticación, timeouts e idempotencia aprobados por cada equipo; pruebas de sandbox y errores documentadas. | EV-04, EV-05. |
| P1 | Como evaluador, quiero evidencia reproducible de calidad y operación para verificar el incremento. | CI ejecuta pruebas; se archivan resultados; readiness, errores y advertencias se observan en entorno de prueba; no se exponen credenciales ni datos personales. | EV-05, EV-07, EV-11. |
| P2 | Como usuario, quiero una experiencia de compra clara en una interfaz para completar el flujo sin confusión. | Diseños, estados de carga/error/éxito, mensajes y recorrido validados con usuarios; accesibilidad/usabilidad acordadas. | EV-10; requiere repositorio/equipo de interfaz. |
| P2 | Como equipo, quiero formalizar puertos y casos de uso para sustituir adaptadores sin alterar el dominio. | Casos de uso independientes de FastAPI/Supabase/HTTP; pruebas unitarias con adaptadores falsos; diagrama actualizado. | EV-08. |

### Plan sugerido de incrementos

1. **Sprint A — contratos y calidad de datos:** acordar esquemas remotos con equipos 3/4/5/6; mantener OpenAPI como contrato; agregar pruebas de respuestas y errores externos.
2. **Sprint B — persistencia y seguridad:** comprobar SQL en un entorno de prueba; cubrir autorización por rol/propiedad, consentimiento, transacciones y despliegue de migraciones.
3. **Sprint C — demostración y evidencia:** probar los flujos con servicios integrados; recopilar trazas sanitizadas, resultados CI y capturas del API; vincular cada HU a criterios y pruebas.
4. **Trabajo paralelo del cliente:** el equipo responsable de frontend debe cubrir UI/UX y proporcionar su propia evidencia; este plan no afirma que exista una interfaz en este repositorio.

### Definition of Ready / Definition of Done propuesta

- **Ready:** historia con actor y valor, criterios medibles, contrato de entrada/salida, dependencias externas confirmadas, datos de prueba y riesgos de privacidad/seguridad identificados.
- **Done:** criterios aceptados, pruebas relevantes aprobadas, contrato OpenAPI/SQL actualizado, errores y permisos verificados, integración o mock identificado claramente, sin secretos ni datos reales en evidencias, y documentación/enlaces actualizados.

## 8. Seguridad y operación

- JWT valida firma, issuer, audience, expiración y UUID de sujeto; los roles de administrador se leen de `app_metadata.role`.
- Las rutas verifican rol y propiedad del recurso. La clave Supabase usada por el servidor no debe exponerse a aplicaciones cliente.
- Direcciones y datos de destinatario son datos personales: se exige consentimiento y se aplica la política informativa devuelta por la API.
- `ALLOW_DEV_TOKEN` debe estar desactivado fuera de pruebas locales aisladas.
- CORS está configurado con `allow_origins=["*"]` y sin credenciales; para una publicación con frontend, limitar orígenes permitidos a los dominios autorizados.
- Las llamadas HTTP establecen timeout de 8 s. Los fallos no transaccionales de notificación/contabilidad/seguimiento producen advertencias; no hay evidencia en este código de cola de reintentos o patrón outbox.
- `GET /api/health` valida vida del proceso y `/api/health/ready` consulta Supabase. Render declara `uvicorn main:app --host 0.0.0.0 --port $PORT`.
- Antes de ejecutar la aplicación se deben provisionar las variables de entorno y desplegar el SQL requerido. README menciona una guía SQL adicional; si esa guía forma parte de la instalación, validar que esté disponible para el equipo y en el repositorio correspondiente.

## 9. Correspondencia con la rúbrica de evaluación

La rúbrica fotografiada enumera los siguientes pesos; los valores visibles suman **110** (no 100), por lo que se recomienda confirmar si son ponderaciones o puntos.

| Criterio visible | Valor | Estado basado en esta evidencia |
|---|---:|---|
| Arquitectura hexagonal | 10 | Separación parcial; faltan puertos/casos de uso desacoplados. |
| Integración entre microservicios | 20 | Flujos y contratos de salida en código; pruebas mock de inventario, integraciones E2E pendientes. |
| Gestión ágil del producto | 10 | Backlog propuesto; no hay trazabilidad real de sprints/tablero adjunta. |
| Diseño de interfaz (UI) | 5 | No está en este repositorio. |
| Experiencia de usuario (UX) | 10 | No está en este repositorio; requiere evidencia de observación/pruebas del cliente. |
| Diseño de datos y persistencia | 10 | Esquema SQL, constraints, RLS y RPC disponibles; falta evidencia de aplicación en entorno. |
| Contratos API y documentación técnica | 15 | OpenAPI, rutas, modelos y reglas documentados aquí. |
| Patrones de diseño y buenas prácticas | 5 | Módulos especializados y funciones transaccionales; desacoplamiento hexagonal aún incompleto. |
| Autenticación centralizada y seguridad | 10 | JWT, roles, ownership y consentimiento implementados; faltan pruebas integradas y revisión de CORS por entorno. |
| Pruebas V&V | 15 | 12 pruebas locales aprobadas; cobertura de integración remota, permisos y persistencia pendiente. |

## 10. Cómo verificar localmente

Con dependencias instaladas y variables de entorno configuradas:

```powershell
python -m unittest discover -s tests -v
uvicorn main:app --reload
```

Luego consultar `http://localhost:8000/docs`, `http://localhost:8000/openapi.json`, `http://localhost:8000/api/health` y, con Supabase disponible, `http://localhost:8000/api/health/ready`.
