---
title: "¿De quién es el login que usa tu IA?"
description: "La IA que conectaste va montada en el login de alguien. Este es el recibo de accesos de una página que le damos al dueño antes de conectar cualquier cosa."
date: 2026-12-16
image: "/images/blog/ai-generated/whose-login-is-your-ai-using.jpg"
tags: ["Birky Studio", "Agentes de IA", "Pequeños Negocios"]
lang: "es"
author: "Luna Jerney"
---

El 8 de diciembre, OpenAI sacó al mercado una versión inmobiliaria de su asistente, con conectores hacia las bases de clientes que los agentes ya usan. Una semana después, según el hilo citado más abajo, un multiple listing service se movió para cerrarlo cuando supo que los agentes les estaban entregando sus logins de listing directamente a asistentes de IA.

Las dos historias se están leyendo como una advertencia sobre la exactitud, y la exactitud es el problema menor. Una respuesta equivocada se ve. El cliente la ve, tú la corriges y todos siguen. La pregunta más silenciosa es la que nadie puso en la diapositiva del lanzamiento: de quién es el login que está usando el asistente, y quién decidió que podía usar ese.

Así lo planteó el agente que levantó el tema:

> "A login handed to a tool is access the MLS never licensed. Brokerages are also being told to review connected-app permissions and data retention before rolling any of this out. If your team uses AI with CRM or MLS data, who set up the connection, and can you see what it accessed?"

Esa es una pregunta de permisos, y te toca a ti, hayas comprado el asistente la semana pasada o hace dos años.

## Dos fallos distintos

Un fallo es una respuesta equivocada. El otro es un acceso que nadie otorgó a propósito.

El primero molesta y se puede recuperar. El segundo es invisible. Llega en una conexión que se hizo una vez, por alguien que no ha vuelto a pensarlo, y después corre todas las noches a las dos de la mañana, leyendo todo lo que alcanza. Te enteras el día en que un bróker, una aseguradora o un auditor te hace una pregunta que no puedes contestar, y la respuesta honesta en ese momento suele ser "tendría que revisarlo".

Los problemas de exactitud se anuncian solos. Los problemas de acceso esperan.

## El asiento es la credencial

Casi todo equipo pequeño instala un asistente igual: sobre el login que ya estaba abierto en el navegador. De ahí salen tres cosas, y ninguna tiene que ver con el modelo que elegiste.

**El alcance es todo lo que ese asiento podía ver.** Si la conexión se hizo con tu propio login de dueño, le entregaste al asistente todos los registros que un dueño puede abrir, incluidos los que la tarea nunca toca. Casi todas las plataformas ofrecen una credencial más angosta que la que usaste. Casi nadie la pide, porque la amplia ya tenía la sesión abierta.

**El acceso es de una persona, no del negocio.** Cuando el asistente va montado en el asiento del agente más nuevo, la automatización es la configuración de una sola persona. Funciona bien hasta que esa persona cambia su contraseña, y entonces una secuencia de seguimiento que llevaba ocho meses corriendo se detiene sin avisarle a nadie.

**El día que alguien se va es el día en que tus registros quedan huérfanos.** O el acceso se va con esa persona y el trabajo automatizado se detiene, o el login sigue encendido dentro de una cuenta que ya no es tuya. La mayoría de los dueños con los que hablo no saben decir cuál de las dos cosas pasó la última vez.

## La única página que entregamos

El acceso es un problema de documentos antes que un problema técnico. Si no puedes escribir qué alcanza el asistente, en realidad no sabes qué alcanza.

Así que esto es lo que le llega al dueño después de cualquier conexión. Una página, cuatro columnas, sin necesidad de abrir un ticket de soporte para leerla.

```
SISTEMA                  QUÉ PUEDE HACER              DE QUIÉN ES LA CUENTA    CÓMO SE REVOCA
Formularios del sitio    leer consultas nuevas        tu dominio               apagar la llave
Correo                   leer y enviar respuestas     tu buzón                 quitarlo en ajustes
WhatsApp                 leer y enviar mensajes       tu número                cerrar la sesión
Notion CRM               leer y escribir registros    tu espacio de trabajo    quitar al miembro
Calendario               leer y crear reservas        tu calendario            revocar el permiso
MLS / IDX                nada, no está conectado      no conectado             no conectado
```

Ese ejemplo es un compuesto para una correduría pequeña, no el documento de un cliente, pero la forma es lo importante: cada fila contesta las mismas tres preguntas que un bróker hace en los primeros cinco minutos de una auditoría. Qué sistema, en la cuenta de quién y cómo lo recupero.

La última fila es a propósito. No nos conectamos a tu MLS. El Agente Base corre en su propio servidor pequeño, siempre encendido y a tu nombre, conectado a tu sitio web, tu correo y un CRM en Notion hecho para tu negocio, y la búsqueda de propiedades queda fuera de lo que hace. Eso te cuesta algo real: cuando un cliente pide el historial de un listing, una persona todavía lo busca a mano. Prefiero decirlo así de claro que dibujar una flecha hacia un sistema que no tenemos licencia para tocar.

Si el recorrido es la parte en la que quieres ayuda antes de que se conecte algo, el primer paso es simplemente [decirnos qué usas hoy](https://birkystudio.com/es/contacto/), y repasamos a qué alcanza cada herramienta, así te vas sabiendo cuál conexión entregarías después.

## El día en que cambia la contraseña

Cuidado y Mantenimiento es el plan que nadie quiere, justo hasta que una persona se va.

Por eso hay un simulacro, y toma unos veinte minutos. Desactiva a propósito el login con el que se hizo la conexión y mira tres cosas: qué sigue corriendo, qué se detiene y qué dice el registro que leyó la conexión en los últimos treinta días. Si nada se detiene, nunca supiste qué estaba leyendo. Si todo se detiene, acabas de encontrar el punto único de falla que estabas llamando automatización.

Ese simulacro es la razón de ser del plan mensual. El acceso se desvía solo. La gente se va, alguien comparte una contraseña con prisa, alguien conecta una herramienta nueva porque era quien tenía la laptop esa tarde. Nada de eso es malicia. Pasa porque el acceso nunca es el trabajo con nombre de nadie.

Una versión de lo mismo pasa después de la venta, cuando el registro tiene que viajar y nadie escribió qué sabía en realidad el asistente: [¿Quién puede abrir el archivo de tu cliente?](/es/blog/who-can-open-your-client-file/) es la mitad de custodia de este argumento, y [Lo que de verdad cuesta salir de tu CRM](/es/blog/what-leaving-your-crm-actually-costs/) es la mitad de salida. Los límites sobre lo que el asistente puede decidir por su cuenta están en [5 preguntas que tu IA nunca debe contestar](/es/blog/the-five-questions-your-ai-must-never-answer/).

## Lo que no va a hacer

Cinco cosas que vale decir así de claras, porque una historia sobre quién es dueño de los datos que se vende sola es otra presentación de proveedor.

- No va a auditar conexiones que hiciste antes de nosotros. Podemos decirte lo que encontramos. No puedo prometer que en 2023 no se haya otorgado nada.
- No va a ampliar una plataforma que ofrece una sola llave de admin y nada más. Algunos sistemas te dan acceso completo o nada. Cuando eso pasa, la respuesta honesta es conectarlo y escribir por qué, o dejarlo en paz.
- No va a convertir en licenciada una integración que no lo está. Un recibo ordenado no es un acuerdo de datos, y yo no soy tu abogada.
- No se revoca solo. El simulacro es un punto en el calendario, no una función. Alguien tiene que correrlo, y ese alguien suele ser una persona con un recordatorio.
- No le queda a toda firma. Construimos sobre Notion, en un servidor a tu nombre. Si tu correduría exige un CRM específico, esa es otra conversación y prefiero tenerla temprano que tarde.

## Cuánto cuesta

El Agente Base cuesta $1,297 una sola vez para un dueño que trabaja solo, y desde $2,997 para un negocio con personal, incluido el CRM en Notion y 30 días de soporte. La auditoría de arriba cuesta $0. El mantenimiento continuo es $97 al mes, y el plan de socio que suma una llamada mensual de optimización y soporte prioritario es $197 al mes, mes a mes y sin contrato. Los precios están congelados desde finales de 2026 y están escritos en USD.

## Pruébalo

Empieza aquí, es gratis. La [plantilla de Quick Log](https://birkystudio.com/quick-log-template/) es la única página que uso para escribir lo que importa después de una llamada, antes de que se me borre. Dos minutos, sin cuenta.

Si prefieres escuchar a un asistente en vivo en vez de leer sobre uno, llama a la [demo de voz](https://birkystudio.com/voice-demo/) y pregúntale a Elliot lo que sea sobre una propiedad. Sin login, sin llamada de ventas, solo contesta.

El [asistente de WhatsApp](https://wa.me/50234775110) muestra la otra mitad de una configuración con límites: atiende lo que puede y le pasa el resto a una persona en vez de adivinar.

Si quieres que alguien mantenga la página de accesos al día cada mes, ese es el [Socio de IA para Negocios](/es/products/business-ai-partner/) a $197 al mes.

Y si la pregunta de la conexión es la que lleva tiempo sin respuesta en tu negocio, [agenda la llamada aquí](/es/contacto/) y revisamos primero las cuentas, antes de conectar cualquier cosa.
