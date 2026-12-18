# API de Desarrolladores de MrTurno (MrTurno 5)

Esta documentación describe la API-DEV de **MrTurno 5** orientada a desarrolladores. Incluye autenticación por **JWT RS256**, estructura de respuesta estándar, manejo de errores y la referencia de endpoints por módulo.

## Módulos de la API
- **Seguridad**
- **Institución**
- **Pacientes**
- **Turnos**
- **Notificaciones**

---
## Conceptos clave
- API **REST** con **request/response JSON**.
- **JWT RS256** firmado por el integrador. MrTurno valida firma, ventana de tiempo y `institution_id`.
- Todas las llamadas (salvo `security/status`) requieren enviar el **Bearer token** en `Authorization`.
- El **usuario paciente** inicia sesión vía flujo de verificación por **email/Whatsapp**.
- Las respuestas utilizan un **formato estándar** con `success`, `message`, `code` y `results`.
---

## Ambientes y URLs

- **Sandbox/Alpha**: `https://alpha-api.mrturno.com/dev/`
- **Producción**: `https://api.mrturno.com/dev/`

> Todas las rutas documentadas asumen un prefijo `{API_URL}/dev/` (reemplazar por el ambiente correspondiente).

**Teléfonos de prueba (solo Alpha).** Para probar sin un celular real, en Alpha estos teléfonos reciben siempre el código de verificación **`246810`** y no se les manda Whatsapp: `+5499990000001`, `+5499990000002`, `+5499990000003`, `+5499990000004` y `+5499990000005`. Sirven para `security/sign-up`, `security/prelogin` + `security/login` y la asociación del teléfono a una cuenta existente (el código que llega después de abrir el link del mail). Podés repetir el alta las veces que quieras: si el número ya tenía un usuario, `security/sign-up` lo libera y arranca uno nuevo, sin pedirnos que borremos nada; la asociación a una cuenta existente también lo libera, siempre que el email sea de una cuenta con el email validado. El usuario anterior queda sin ese teléfono y sus sesiones se cierran. Los comparten todos los integradores: un alta nueva tuya cierra la prueba de quien lo estaba usando. Con una cuenta de teléfono de prueba sólo podés reservar en los centros de prueba (`master`, `beta`, `hotfixes` y `demo4`); en cualquier otro centro la reserva responde «Con un teléfono de prueba sólo se puede reservar en los centros de prueba (master, beta, hotfixes y demo4).». En Producción no existen.

---

## Autenticación y autorización (JWT RS256)

### Generación de claves

Genere un par RSA en **PEM** y comparta **la pública** con RAS para habilitar su integrador:

```bash
ssh-keygen -t rsa -b 4096 -m PEM -f jwtRS256.key   # sin passphrase
openssl rsa -in jwtRS256.key -pubout -outform PEM -out jwtRS256.key.pub
```

### Token JWT

Para todas las peticiones de la API (excepto el método "status") se debe enviar el token JWT con los siguientes parámetros:

```json
{
  "iss": "MRTURNO_<SERVICIO>",
  "sub": "nombre-servicio/referencia-cliente",
  "iat": 1699999999,
  "nbf": 1699999879,
  "exp": 1700000299,
  "institution_id": "4aa8ccd2-3d22-11ea-bb33-963e62249b4a",
  "username": "+5492615792211",
  "developer_channel_name": "servicio_whatsapp"
}
```

- **`iss`**: nombre de usuario asignado por RAS
- **`sub`**: nombre del servicio y una referencia del cliente. Ej: "servicio/demo5"
- **`iat`**: timestamp en el cual fue armado el token. Los tokens son válidos por 5 minutos
- **`nbf`**: timestamp a partir del cual el token es válido. Esto es para reducir el leeway entre servidores. Recomendamos 2 minutos antes del IAT
- **`exp`**: timestamp a partir del cual el token expira. Recomendamos 5 minutos desde el IAT. MrTurno solo toma tokens válidos por 5 minutos
- **`institution_id`**: id de la institución en MrTurno (coordinar con RAS)
- **`username`** (OPCIONAL): número de teléfono o email del usuario registrado en MrTurno5. Es obligatorio para funciones que requieren sesión de usuario y login.
- **`developer_channel_name`**: id del canal utilizado para la sesión. 
  - **Restricciones del canal**: máximo 50 caracteres, sólo caracteres alfanuméricos sin espacio y en minúsculas. Regla PCRE: `[a-z0-9_-]*`. Debe incluir el nombre del developer
  - Ej: "servicio_whatsapp", "servicio_web"
  - Es obligatorio para funciones que requieren sesión de usuario y login

El algoritmo para encriptar el JWT es "RS256". Recordar enviar la clave pública a RAS.


> **Algoritmo:** RS256. Enviar JWT en encabezado `Authorization: Bearer <token>`.

### Encabezados HTTP

```
Authorization: Bearer <jwt>
Content-Type: application/json
Accept: application/json
```
---

## Formato de respuesta estándar

```json
{
  "success": true,
  "message": "OK",
  "count": 0,
  "results": null,
  "code": 0
}
```

- `success`: indica si la operación fue válida.
- `code`: código lógico de la aplicación (ver tabla de códigos).
- `results`: puede ser objeto, array o valor primitivo.

---

## Códigos de respuesta de la aplicación

| Code | OK | Mensaje (resumen)                                               | Acción sugerida                        |
|-----:|:-------:|------------------------------------------------------------------|----------------------------------------|
|   10 |  true   | Usuario y sesión válidos                                         | —                                      |
|  100 |  false  | No hay una cuenta de MrTurno con ese teléfono o email            | `security/sign-up` (si el paciente ya tiene cuenta con su email, el sign-up con ese email asocia el teléfono: código 160) |
|  110 |  false  | Sesión no iniciada. Código de verificación enviado por **email** | `security/login`                       |
|  111 |  false  | Sesión no iniciada. Código de verificación enviado por **Whatsapp**   | `security/login`                       |
|  120 |  false  | Código de verificación incorrecto                                | Reintentar `security/login`            |
|  130 |  false  | Token expirado                                                   | Reemitir JWT                           |
|  140 |  false  | El paciente no está en el grupo familiar de la cuenta (en las búsquedas por DNI o id) / Paciente inexistente | `patients/add-kinship`                 |
|  150 |  false  | Sesión no iniciada                                               | `security/login`                       |
|  160 |  false  | El paciente ya tiene cuenta con ese email: se envió el mail para asociar el teléfono | Pedirle al paciente que abra el link del mail y después `security/login` con el código que le llega por Whatsapp |
|  170 |  false  | Usuario ya existe                                                | `security/login`                       |
|  180 |  true   | Usuario creado, código enviado por **email**                     | `security/login`                       |
|  181 |  true   | Usuario creado, código enviado por **Whatsapp**                       | `security/login`                       |
|  190 |  false  | No autorizado para asociar teléfono                               | Revisar alta / soporte                 |
|  200 |  true   | No posee turnos pendientes emitidos por este medio               | —                                      |
|  210 |  false  | Email en blacklist                                               | Contactar soporte                      |

> Los endpoints también retornan **HTTP 200** con `success=false` en ciertos casos lógicos. Use **`code`** para el manejo fino de errores: el texto de `message` puede cambiar, el código no.

Textos actuales de los códigos que más aparecen:

| Code | `message` |
|-----:|-----------|
|  100 | No hay una cuenta de MrTurno con ese teléfono o email. Si el paciente ya tiene cuenta con su email, el sign-up con ese email le asocia el teléfono; si no, registralo con sign-up. |
|  140 | El paciente no está en el grupo familiar de esta cuenta. Agregalo con add-kinship. *(en `patients/{id}`, `patients/document_number/{dni}` y los turnos por paciente)* |
|  140 | Paciente no encontrado *(otros casos)* |
|  160 | El email indicado ya fue utilizado, revisa tu casilla de email para verificar |

### Errores de autenticación (HTTP 401)

| `message` | Causa |
|-----------|-------|
| El username del token no es un teléfono con código de país ni un email válido. | El claim `username` (el paciente) no tiene formato de teléfono ni de email, por ejemplo un DNI o un teléfono sin código de país. **No es un problema de la credencial del integrador**: depende del paciente. |
| Credenciales inválidas o usuario sin permisos para API-DEV. | La clave que firmó el token no tiene un usuario desarrollador asociado. |
| Token JWT expirado (exp vencido)… / (iat fuera de ventana)… | El token superó su vigencia (5 minutos). Reemitir el JWT. |
| Token JWT fuera de ventana temporal válida (iat/nbf). | `iat` o `nbf` todavía no son válidos (revisar el reloj del servidor). |
| Token JWT inválido o mal formado. | Firma, issuer o formato del token. |
| Falta el header Authorization con esquema Bearer. | No se envió el header. |

---

## Entidades Usuario y Paciente
Es fundamental comprender esta relación para entender cómo funcionan la autenticación, la gestión de sesiones y el manejo del grupo familiar.

### Conceptos Clave

- **Usuario**: Entidad que representa una cuenta con credenciales de acceso (login/sesión)
- **Paciente**: Entidad que representa una persona que puede recibir atención médica
- **Paciente Titular**: El paciente principal asociado directamente con un usuario
- **Grupo Familiar**: Conjunto de pacientes adicionales que el usuario puede gestionar


### Relación 1:1 entre Usuario y Paciente Titular
Cada **Usuario** tiene asociado **exactamente un Paciente Titular**, pero un **Paciente puede existir sin Usuario** (en el caso de familiares).
```
Usuario (1) ─────► (1) Paciente Titular
   │
   └─────► (0..N) Pacientes Familiares
```

### Separación de Responsabilidades

| Entidad | Responsabilidad |
|---------|----------------|
| **Usuario** | - Autenticación y autorización<br>- Gestión de sesión<br>- Credenciales (email, teléfono, contraseña)<br>- Tokens de validación<br>- Roles y permisos |
| **Paciente** | - Datos demográficos<br>- Información médica<br>- Documentos de identidad<br>- Obras sociales/Planes de salud<br>- Turnos médicos |

### Paciente Titular

El **Paciente Titular** es el paciente principal asociado con la cuenta del usuario. Es quien:

- Posee la cuenta de acceso (usuario)
- Tiene control sobre su grupo familiar
- Puede gestionar turnos propios y de sus familiares
- Es el "holder" de la familia


### Grupo Familiar
El **Grupo Familiar** son pacientes adicionales que el usuario puede gestionar, además de su paciente titular. Estos pacientes:

- **NO tienen usuario propio**
- **NO pueden iniciar sesión**
- Son gestionados por el usuario titular
- Pueden tener turnos médicos
- Tienen su propia información médica
- Los pacientes de un grupo familiar no pueden repetir el DNI entre sí

### Preguntas Frecuentes

#### ¿Puede un paciente existir sin usuario específico?
**Sí**, los pacientes del grupo familiar existen sin usuario propio. Solo el paciente titular tiene un usuario asociado.

#### ¿Puede un usuario tener múltiples pacientes titulares?
**No**, un usuario tiene exactamente un paciente titular.  Los demás pacientes son familiares gestionados por el paciente titular.

#### ¿Cómo se identifica quién es el titular en un grupo familiar?
En las APIs, el campo `is_holder` indica si el paciente es titular.

#### ¿Los familiares pueden iniciar sesión?
**No**, los familiares no tienen credenciales propias. Solo el usuario titular puede iniciar sesión y gestionar a sus familiares.

#### ¿Se puede transferir un familiar a otro usuario?
No, los familiares están vinculados permanentemente al paciente titular que los creó. Sin embargo, se puede crear un nuevo paciente con la misma información bajo otro usuario.

---

## Buenas prácticas

- **JWT corto:** expírelos a los 5 min. Recalcule `nbf` ~2 min antes de `iat` para tolerancia de reloj.
- **Idempotencia** al guardar turnos: evite dobles reservas reutilizando `free_turn_slot_id`.
- **Canales**: mantenga un `developer_channel_name` consistente por canal (ej.: `acme_whatsapp`, `acme_web`).

### Organización de API

![Tipos de endpoints](docs/mt_api_dev/api_dev_categorias.png)

## Flujos de sesión de usuario
![Flujos de sesión](docs/mt_api_dev/flujo_sesion.png)

--- 
## Recetas rápidas

### Flujo de Nuevo Usuario
El proceso de registro de un nuevo usuario sigue estos pasos:

#### 1. Pre-validación (Prelogin)
Verificar si el usuario ya existe en el sistema antes de proceder con el registro.

**Endpoint:** `GET /dev/security/prelogin`

#### 2. Registro de Usuario (Sign-Up)
Crear el nuevo usuario en el sistema.

**Endpoint:** `POST /dev/security/sign-up`

#### 3. Iniciar Sesión después del Registro
Una vez registrado, automaticamente se inicia el flujo de login enviando el token de 6 digitos al usuario. Cuando el usuario lo proporciona, se completa el login con:

**Endpoint:** `POST /dev/security/login`

--- 

## Referencia de API

### Módulo Seguridad

#### `GET /security/status`
**Descripción:** Verifica que el servicio esté operativo. **No requiere JWT.**  
**Respuesta (`results`):**
```json
"OK - 2025-11-12 10:00:00"
```

---

#### `POST /security/ping`
**Descripción:** Verifica servicio **y** autenticación de institución + usuario desarrollador.  
**Body:**
```json
{ "value": "12345" }
```
**Respuesta (`results`):**
```json
{ "value": "12345" }
```
**cURL:**
```bash
curl -sS -X POST "${API_URL}/dev/security/ping" \
  -H "Authorization: Bearer ${JWT}" \
  -H "Content-Type: application/json" \
  -d '{"value":"12345"}'
```

---

#### `GET /security/user-status`
**Descripción:** Estado del **usuario paciente** y su sesión (también indica si el titular está federado).  
**Headers:** `Authorization: Bearer <jwt>`

---

#### `GET /security/prelogin`
**Descripción:** Inicia login del paciente. Envía código de verificación (email/Whatsapp).  
**Requiere:** JWT **con `username` y `developer_channel_name`**.  
**Respuestas:** utilizar tabla de **códigos** (110/111, etc.).

---

#### `POST /security/login`
**Descripción:** Finaliza login del paciente con el código enviado por `prelogin`.  
**Body:**
```json
{ "token": "123456" }
```
**Respuesta (`results`):**
```json
{ "holder_patient_id":"123456-2034-11ea-b4d0-782bcbab05d7" }
```
**Errores:** 100, 120, 130, 190.

**Vigencia del código:** 10 minutos desde que se envía. Conviene avisarle al paciente que lo mande enseguida; si vence, `security/prelogin` envía uno nuevo.

---

#### `POST /security/logout`
**Descripción:** Cierra la sesión activa del usuario en el **canal** especificado por el JWT.  
**Respuesta:** estándar.

---

#### `POST /security/associate-to-account`
**Descripción:** Vincula un teléfono todavía no asociado con una cuenta existente cuyo email ya fue validado. Asocia un **email** verificado a un usuario para su número de teléfono actual.  

**Validaciones:** Para que esta operación sea exitosa, el email debe existir en el sistema y no estar asociado a otro teléfono. Para esto se realizan dos pruebas de control:
- Control del email: se manda un link al email de la cuenta destino.
- Control del teléfono: luego de hacer click en ese link, se envía un código al teléfono y ese código debe validarse.

**Proceso de asociación:**
1. El usuario inicia el proceso desde este endpoint.
2. Se envía un email a la dirección proporcionada con un link de validación.
3. El usuario hace click en el link, lo que activa el envío de un código al teléfono del JWT (via whatsapp).
4. El usuario recibe el código en su teléfono y lo ingresa para completar la asociación.
5. El codigo se usa en el endpoint `POST /security/login` para finalizar la asociación del email con el teléfono y al mismo tiempo obtener la sesion iniciada para continuar.

**Body:**
```json
{ "email": "user@example.com" }
```

---

#### `POST /security/sign-up`
**Descripción:** Alta de **usuario-paciente titular**. Luego se debe llamar a **`/security/login`**.  

**Paciente que ya tiene cuenta con su email** (se registró en la web o en la App y ahora entra con el teléfono): si el `username` del JWT es un teléfono y el `email` del body es el de una cuenta existente **del mismo paciente** (mismo nombre, apellido y DNI) con el email validado, el sign-up no crea otra cuenta: inicia la asociación del teléfono y responde el **código 160**. Le llega un mail a la cuenta con un link; al abrirlo, el paciente recibe un código por Whatsapp, que se usa en `POST /security/login` con el teléfono en el JWT. Desde ahí el paciente opera con el teléfono sobre su misma cuenta y su grupo familiar. Si los datos no coinciden con los de la cuenta, o el email no está validado, la respuesta es *"El email ingresado ya fue utilizado"*. El mismo circuito se puede iniciar con `POST /security/associate-to-account`.  
**Body (ejemplo):**
```json
{
  "first_name":"Agustin",
  "last_name":"Giorlando",
  "document_number":"12345478",
  "phone_number":"+5492612246571",
  "email":"giorlandoagustin@gmail.com.ar",
  "gender":10,
  "birthdate":"1994-10-27",
  "social_security_plan_id":"139711e8-f150-11e9-99ff-180373c4d4c1",
  "affiliate_number":"987654321"
}
```

**Catálogos:**
- `gender`:
    - 0=Otro
    - 10=Masculino
    - 20=Femenino

**Respuesta (éxito):**
```json
{
  "success": true,
  "code": null,
  "message": "Usuario creado correctamente, codigo de verificación enviado",
  "count": 1,
  "results": true
}
```
**Códigos asociados:** 160, 170, 180, 181.

---

### Módulo Institución

#### `GET /institution`
**Descripción:** Información general de la institución.  
**Respuesta (`results`):**
```json
{
  "institution_id": "4aa8ccd2-3d22-11ea-bb33-963e62249b4a",
  "name": "RAS Salud 5",
  "policy_html": ""
}
```

---

#### `GET /institution/subsidiaries`
**Descripción:** Sucursales de la institución.  
**Respuesta (`results`):**
```json
[{
  "institution_subsidiary_id": "94da2333-11fd-11ea-aa4e-782bcbab05d7",
  "name": "Calle Peru",
  "phone_number": "+5492612345678",
  "address": "Calle Peru 590",
  "email": "calleperu590@example.com",
  "subsidiary_patient_comment": "comentario de sucursal"
}]
```

---

#### `GET /institution/social-security-plans`
**Descripción:** Obras sociales disponibles en la institución.  
**Respuesta (`results`):**
```json
[{
  "social_security_plan_id":"139711e8-f150-11e9-99ff-180373c4d4c1",
  "name":"ANDES SALUD - BLACK"
}]
```

---

#### `GET /institution/social-security-plans/subsidiary/{subsidiary_id}`
**Descripción:** Obras sociales por sucursal.  
**Respuesta:** igual formato que el endpoint anterior.

---

#### `GET /institution/social-security-plans/professional/{professional_id}/subsidiary/{subsidiary_id}`
**Descripción:** Obras sociales por **profesional** dentro de una sucursal.  
**Respuesta:** igual formato que el endpoint de obras sociales.

---

#### `GET /institution/professionals/subsidiary/{subsidiary_id}`
**Descripción:** Profesionales que atienden en una sucursal. Por defecto devuelve solo los profesionales con turno online habilitado.

**Query params opcionales:**

| Parámetro | Tipo | Default | Descripción |
|---|---|---|---|
| `include_without_online` | entero (`0` o `1`) | `0` | Si se envía `1`, incluye también los profesionales sin turno online (agenda publicada como «Solo información sin turnos online»). Sólo acepta `1` o `0`: con `true` o `false` la API responde un error de validación. |

**cURL (sin el parámetro — comportamiento por defecto):**
```bash
curl -sS -X GET "${API_URL}/dev/institution/professionals/subsidiary/{subsidiary_id}" \
  -H "Authorization: Bearer ${JWT}"
```

**cURL (incluyendo profesionales sin turno online):**
```bash
curl -sS -X GET "${API_URL}/dev/institution/professionals/subsidiary/{subsidiary_id}?include_without_online=1" \
  -H "Authorization: Bearer ${JWT}"
```

**Respuesta (`results`)** con `include_without_online=1`: el primero tiene turno online y el segundo no.
```json
[{
  "professional_id": "bc7ad116-a53a-11ea-a720-de31932e4d21",
  "salutation": "Dr.",
  "first_name": "NO TOCAR",
  "last_name": "MRTURNO PRUEBAS",
  "enrolment_number": "1",
  "specialty_name": "clínica médica",
  "calendar_description": "lunes a domingo 08:00–12:00",
  "professional_patient_comment": "comentario del profesional",
  "has_turn_online_enabled": true
},
{
  "professional_id": "5c2d8e10-a53a-11ea-a720-de31932e4d21",
  "salutation": null,
  "first_name": "NO TOCAR",
  "last_name": "MRTURNO SIN TURNO ONLINE",
  "enrolment_number": "2",
  "specialty_name": "nutrición",
  "calendar_description": "martes de 09:00 a 13:30",
  "professional_patient_comment": "comentario del profesional",
  "has_turn_online_enabled": false
}]
```

> Los profesionales devueltos con `include_without_online=1` no tienen turnos online disponibles. Este flag es útil para mostrar el plantel completo de profesionales de la institución (por ejemplo, en un directorio o listado informativo), pero **no deben usarse para solicitar turnos** — el módulo de Turnos solo opera con profesionales que tienen turno online habilitado.
>
> **Cómo reconocerlos y qué ofrecer.** Vienen con `has_turn_online_enabled: false`. Para el paciente, el turno con ellos se pide por teléfono: el número es el `phone_number` de la sucursal (`GET /institution/subsidiaries`) y los días y horarios de atención están en `calendar_description`. No llames a la búsqueda de turnos libres ni a la reserva con esos profesionales. Un profesional que tiene al menos una agenda con turnos online viene con `has_turn_online_enabled: true`, aunque otras de sus agendas sean sólo informativas.

---

### Módulo Pacientes

> Todos los endpoints requieren **sesión de usuario** iniciada en el canal del JWT.

#### `GET /patients/{patient_id}`
**Descripción:** Obtiene un paciente por ID.  
**Respuesta (`results`):**
```json
{
  "patient_id": "2ec098c3-2034-11ea-b4d0-782bcbab05d7",
  "patient_first_name": "Pablo",
  "patient_last_name": "Pizarro",
  "patient_document_number": "12345678",
  "patient_birthdate": "1995-01-01",
  "social_security_plan_id": "1399bc0d-f150-11e9-99ff-180373c4d4c1",
  "social_security_plan_name": "OSDE - 210",
  "affiliate_type": "obligatorio",
  "affiliate_number": "123",
  "is_holder": true,
  "gender": "Masculino"
}

```
**is_holder** indica si el paciente es titular o familiar.  
**gender** es el sexo del paciente en texto (`Masculino`, `Femenino`, `Otro`, o `null` si no tiene sexo cargado). A diferencia del campo `gender` que se envía como **código numérico** en el body de `POST /patients/add-kinship` (ver catálogo más abajo), en las respuestas siempre viaja como **texto**.

---

#### `GET /patients/document_number/{document_number}`
**Descripción:** Obtiene un paciente por DNI.  
**Respuesta (`results`):**
```json
{
  "patient_id": "2ec098c3-2034-11ea-b4d0-782bcbab05d7",
  "patient_first_name": "Pablo",
  "patient_last_name": "Pizarro",
  "patient_document_number": "12345678",
  "patient_birthdate": "1995-01-01",
  "social_security_plan_id": "1399bc0d-f150-11e9-99ff-180373c4d4c1",
  "social_security_plan_name": "OSDE - 210",
  "affiliate_type": "obligatorio",
  "affiliate_number": "123",
  "is_holder": true,
  "gender": "Masculino"
}
```

---

#### `GET /patients`
**Descripción:** Lista grupo familiar del usuario.  
**Respuesta (`results`):**
```json
[{
  "id": "bc7ad116-a53a-11ea-a720-de31932e4d21",
  "text": "Pizarro Pablo"
}]
```

---

#### `POST /patients/add-kinship`
**Descripción:** Agrega un familiar al grupo del usuario titular. Es la forma de vincular a un paciente que no está en el grupo familiar de la cuenta (código 140 en las búsquedas).  

- `affiliate_number`: obligatorio, salvo que `social_security_plan_id` sea el plan **PARTICULAR**: en ese caso se puede omitir y se guarda el DNI del familiar.
- `affiliate_type`: opcional.

**Body:**
```json
{
  "first_name":"Pepe",
  "last_name":"Hongo",
  "gender":"20",
  "document_number":"34314338",
  "phone_number":"5492618153252",
  "birthdate":"1991-02-25",
  "kinship_type":"30",
  "social_security_plan_id":"1399bc0d-f150-11e9-99ff-180373c4d4c1",
  "affiliate_number":"215896447"
}
```
**Catálogos:**
- `gender`:
    - 0=Otro
    - 10=Masculino
    - 20=Femenino

- `kinship_type`: 
    - 0= Otro
    - 10= Esposo/a
    - 20= Hijo/a
    - 30= Amigo/a
    - 40= Padre/Madre
    - 50= Sobrino/a
    - 60= Nieto/a
    - 70= Abuelo/a
    - 80= Hermano/a
    - 90= Tio/a

**Respuesta (`results`):** igual estructura que `GET /patients/{id}` (el nuevo paciente).

---

### Módulo Turnos

#### `POST /turns/free-turn-slots`
**Descripción:** Consulta **turnos libres** disponibles.  
**Body:**
```json
{
  "institution_subsidiary_id":"505abddd-3d22-11ea-bb33-963e62249b4a",
  "professional_id":"bc7ad116-a53a-11ea-a720-de31932e4d21",
  "social_security_plan_id":"1399bc0d-f150-11e9-99ff-180373c4d4c1",
  "practice_id":"15bb0c18-f1b8-11e9-ba9c-080027ca08d9",
  "start_date":"2020-07-29",
  "end_date":"2020-08-02"
}
```
**Respuesta (`results`):**
```json
{
  "institution_subsidiary_id": "505abddd-3d22-11ea-bb33-963e62249b4a",
  "professional_id": "bc7ad116-a53a-11ea-a720-de31932e4d21",
  "social_security_plan_id": "1399bc0d-f150-11e9-99ff-180373c4d4c1",
  "practice_id": "15bb0c18-f1b8-11e9-ba9c-080027ca08d9",
  "comment_to_patient": ".",
  "institution_policy_url": "https://alpha.mrturno.com/site/view-policy?id=ef6b6074-8a57-11ea-a720-de31932e4d21",
  "institution_policy_id": "ef6b6074-8a57-11ea-a720-de31932e4d21",
  "require_institution_policy_flag": true,
  "free_turn_slot_dtos": [
    {
      "slot_id": "e5e7035a-d67d-11ea-a5b2-0a13a22a5c5d",
      "slot_description": "jueves 06/08 - 8:00 hs (PRESENCIAL)",
      "slot_hour": "8:00",
      "slot_date": "jueves 06/08",
      "slot_modality": "PRESENCIAL",
      "slot_minutes_duration": "15"
    }
  ]
}
```

---

#### `POST /turns`
**Descripción:** **Guarda** (reserva) un turno utilizando un `free_turn_slot_id`.  
**Body:**
```json
{
  "institution_subsidiary_id":"505abddd-3d22-11ea-bb33-963e62249b4a",
  "professional_id":"bc7ad116-a53a-11ea-a720-de31932e4d21",
  "practice_id":"15bb0c18-f1b8-11e9-ba9c-080027ca08d9",
  "social_security_plan_id":"1399bc0d-f150-11e9-99ff-180373c4d4c1",
  "patient_id":"7b689ff3-3b8e-11ea-a922-1a9e6db94361",
  "affiliate_type":"obligatorio",
  "affiliate_number":"0001",
  "free_turn_slot_id":"ccefbb1c-d67d-11ea-b764-782bcbab05d7",
  "turn_comment":"API turn",
  "institution_policy_id":"ee7e5225-9b6d-11ea-82cb-782bcbab05d7",
  "accept_institution_policy_flag": true
}
```
**Respuesta (`results`):**
```json
{
  "turn_id": "0ad07e2a-d73d-11ea-8e5e-0a82e1494d1b",
  "institution_subsidiary_id": "505abddd-3d22-11ea-bb33-963e62249b4a",
  "professional_id": "bc7ad116-a53a-11ea-a720-de31932e4d21",
  "patient_id": "7b689ff3-3b8e-11ea-a922-1a9e6db94361",
  "social_security_plan_id": "1399bc0d-f150-11e9-99ff-180373c4d4c1",
  "institution_name": "RAS Salud 5",
  "institution_subsidiary_name": "Calle Peru",
  "institution_subsidiary_address": "Calle Peru 590",
  "institution_subsidiary_phone_number": "",
  "professional_first_name": "NO TOCAR",
  "professional_last_name": "MRTURNO PRUEBAS",
  "professional_specialty_name": "clínica médica",
  "professional_enrolment_number": "1",
  "patient_first_name": "Pablo Daniel",
  "patient_last_name": "Pizarro",
  "patient_document_number": "27497002",
  "social_security_plan_name": "PARTICULAR - PARTICULAR",
  "turn_date": "2020-08-06",
  "turn_hour": "08:00:00",
  "turn_status_description": "Pendiente",
  "turn_comment": "API turn"
}
```

---

#### `GET /turns/{turn_id}`
**Descripción:** Obtiene un turno por ID.  
**Respuesta:** igual a la de creación.

---

#### `GET /turns/patient_dni/{dni}` y `GET /turns/patient_id/{patient_id}`
**Descripción:** Lista **turnos pendientes** del paciente (por DNI o por ID).  
**Respuesta (`results`):** array de turnos (mismo formato que `GET /turns/{turn_id}`).

---

#### `POST /turns/confirm-or-cancel`
**Descripción:** Confirmar o cancelar un turno específico.  
**Body:**
```json
{
  "turn_id":"44b5dce4-3ed4-11eb-972c-080027471948",
  "comment":"API cancel",
  "method":"cancel"      // "confirm" | "cancel"
}
```
**Respuesta:** `message: "true" | "false"` según resultado.


### Módulo Notificaciones

Recordatorios de turnos para enviar por tu canal (por ejemplo, Whatsapp) y registro de la respuesta del paciente. Se usa con un servicio de notificaciones (`MRTURNO_<SERVICIO>_NOTIFICATIONS`) y no requiere que el paciente inicie sesión.

- `POST /notifications/get-turn-notifications-by-institution`: recordatorios para enviar en una fecha.
- `POST /notifications/respond-notification`: registra si el paciente confirma, cancela o pide no recibir más avisos.

Los pedidos, respuestas, errores y ejemplos completos están en [API Notificaciones Múltiples](documentacion.html?doc=mrturno-notificaciones-multiples).

#### Campos extra del recordatorio

Son opcionales y los habilita RAS para cada servicio: si tu integración los necesita, pedilos a soporte. Sin habilitar, la respuesta trae sólo los campos de siempre. Habilitados, cada recordatorio suma estas claves, en `/dev` y en `/dev/v2`. Las claves llegan siempre, con `null` cuando el centro no tiene el dato cargado:

| Campo | Tipo | Descripción |
|---|---|---|
| `patient_email` | string o null | Correo del paciente. |
| `patient_document_number` | string o null | Número de documento del paciente. |
| `social_security_name` | string o null | Obra social o prepaga del turno. |
| `social_security_plan_name` | string o null | Plan de la obra social o prepaga. |
| `practice_name` | string o null | Práctica del turno. Si el turno tiene varias, llega una sola. |
| `turn_create_datetime` | string o null | Fecha y hora en que se cargó el turno, `YYYY-MM-DD HH:MM:SS`. |
| `turn_created_by_name` | string o null | Usuario que cargó el turno. Si se reservó en línea, es el nombre de la cuenta del sistema que lo cargó. |
| `turn_status` | int o null | Código del estado del turno (ver abajo). |
| `turn_status_name` | string o null | Nombre del estado en español, por ejemplo `Pendiente`. |
| `turn_end_hour` | string o null | Hora de fin, `HH:MM:SS`. Hoy llega sólo en las sesiones de terapia. |

Valores de `turn_status`: `10` pendiente, `15` confirmado, `20` presente, `40` atendiendo, `50` atendido, `110` cancelado, `120` ausente, `130` conflicto, `150` borrado.

Incluyen datos personales y de cobertura del paciente: guardalos cifrados y sólo el tiempo necesario.

---

## Glosario

- **Canal**: Origen de la sesión (ej.: `whatsapp`, `web`). Se representa en `developer_channel_name`.
- **Plan de obra social**: Cobertura médica con `social_security_plan_id`.
- **Titular**: Paciente dueño de la cuenta (holder).

---
