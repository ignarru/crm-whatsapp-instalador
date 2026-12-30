# Lo que de verdad cuesta

Leé esto **antes** de prometerle a nadie —a un cliente o a vos mismo— que esto
es gratis.

El software es gratis y es tuyo. Eso es verdad y no es poco. Pero hay tres
costos que los tutoriales no mencionan, y uno de ellos es nuevo: arrancó en
octubre de 2026.

---

## 1. ⚠️ Desde el 1 de octubre de 2026, Meta cobra las respuestas

Este es el grande.

**Cómo era antes:** si un cliente te escribía, se abría una ventana de 24
horas y todo lo que le respondieras adentro de esa ventana era **gratis**. Solo
pagabas las plantillas que iniciabas vos.

**Cómo es ahora:** desde el **1/10/2026** los mensajes de servicio —las
respuestas dentro de esa ventana de 24 horas— **se cobran por mensaje**, a la
tarifa *utility* de tu país, sin descuentos por volumen.

**Pero hay una cuota gratis:** cada número tiene **1.000 mensajes de servicio sin
cargo por mes**. Se paga recién desde el mensaje 1.001, y lo que no usás no se
acumula para el mes siguiente. Cita textual de Meta:

> *"Each business phone number has one free tier of 1,000 delivered service
> messages per month."*
>
> — [Precios de la plataforma de WhatsApp](https://developers.facebook.com/docs/whatsapp/pricing)

⚠️ **Cargá una tarjeta en Meta aunque pienses quedarte dentro de los 1.000.** Sin
medio de pago, cuando se termina la cuota Meta deja de entregar tus respuestas.

**Qué significa en plata.** Se cuentan las respuestas que **mandás vos**, no los
mensajes que recibís. Con la tarifa de Argentina de la tabla de abajo:

| Respuestas por día | Al mes | Gratis | Se pagan | Costo por mes |
|---|---|---|---|---|
| 30 | 900 | 900 | 0 | **USD 0** |
| 50 | 1.500 | 1.000 | 500 | **USD 13** |
| 200 | 6.000 | 1.000 | 5.000 | **USD 130** |

Es plata que le llega a la tarjeta del dueño del número, no a la tuya. Y se cobra
**por mensaje**: contestar en uno en vez de en tres baja la cuenta a un tercio.

**Tarifas de referencia para Argentina** *(último dato confirmado en julio de
2026 — el rate card oficial es interactivo y cambia: verificalo en tu propio
Business Manager antes de poner un número en una propuesta o en un video)*:

| Categoría | Precio aprox. por mensaje |
|---|---|
| Marketing | USD 0,0618 |
| Utility | USD 0,0260 |
| Authentication | USD 0,0260 |

**Qué sigue siendo gratis:** la ventana que se abre cuando alguien te escribe
desde un anuncio *click-to-WhatsApp*, que puede durar hasta 7 días.

> **Si vendés esto como servicio:** metelo en el presupuesto desde la primera
> conversación. Que el cliente se entere por el resumen de la tarjeta de que su
> WhatsApp ahora le cuesta plata es la peor forma de arrancar una relación.

---

## 2. "Con la API oficial no te banean" es falso

Lo dicen todos los tutoriales y no es cierto.

La API oficial te salva de **un** tipo de baneo: el de usar APIs no oficiales
(ese sí es permanente y automático). **No te salva de nada más.**

Te pueden suspender igual por:

- **Categoría de producto prohibida.** Hay rubros enteros que Meta no acepta.
  *Caso real: un negocio de productos médicos regulados perdió todas sus cuentas
  usando la API oficial, sin haber mandado un solo spam. El rubro estaba
  prohibido y listo.*
- **Calidad baja.** Meta mide con un semáforo. En verde escalás; en amarillo te
  están reportando; **en rojo tenés siete días** para mejorar o te bajan el
  límite de envío. Acumulado, suspensión.
- **Escribir primero sin permiso.** Necesitás opt-in antes del primer mensaje.
  Nunca compres listas.
- **Ignorar un "STOP".**

**Si la cuenta es nueva, hacé warm-up:** la primera semana, 10–20 mensajes por
día a gente que efectivamente te responde. Subí como mucho 20% por día. Meta
mira que las conversaciones sean de ida y vuelta, no solo de salida.

`npm run check` te muestra el `quality_rating` del número. Miralo seguido.

---

## 3. Infraestructura

| Qué | Cuánto |
|---|---|
| Supabase | Gratis hasta cierto punto. Se pausa por inactividad y tiene techo de base y de storage. El CRM guarda los adjuntos de WhatsApp: si tenés volumen, medilo. |
| Hosting del CRM | Desde ~5 USD/mes en un VPS chico. Gratis en las capas de prueba de Vercel o Railway. |
| Dominio | ~10–15 USD al año. |
| Asistente de IA | Aparte y opcional. El CRM lo trae, pero usa **tu** clave de OpenAI o Anthropic: pagás tu consumo. |

---

## El total honesto

Para un negocio chico, arrancando hoy:

- **Software:** 0. Es tuyo y es MIT.
- **Infra:** 0 a 15 USD/mes según dónde lo pongas.
- **WhatsApp:** 0 si mandás hasta 1.000 respuestas por mes. De ahí para arriba,
  del orden de **13 USD/mes con 50 respuestas por día** y **130 USD/mes con 200**.

Comparado con las plataformas que cobran por asiento y por mes, sigue siendo
mucho más barato — y la base de datos es tuya. Pero no siempre es cero, y decirlo
de entrada te ahorra un problema después.
