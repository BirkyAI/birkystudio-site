---
title: "Agente de IA para títulos y escrow"
description: "La recepción de una compañía de títulos y escrow no puede contestar las dos llamadas que importan. Qué hace un agente de IA ahí y qué nunca debe tocar."
date: 2026-12-08
image: "/images/blog/ai-generated/ai-agent-for-title-companies.jpg"
tags: ["Birky Studio", "Compañías de Títulos", "Escrow", "Agentes de IA", "Pequeños Negocios"]
lang: "es"
author: "Luna Jerney"
---

En la mañana de un cierre, el teléfono de la recepción de una compañía de títulos empieza a sonar antes de que nadie haya terminado su café. El encargado del cierre está en la impresora. La recepcionista ya está en otra línea. Y quien llama es un comprador que hace una de dos preguntas: dónde está mi expediente, o dónde está el dinero.

Las dos preguntas suenan simples. Ninguna la puede contestar la persona que levantó el teléfono. Ese es el trabajo real en ese escritorio. Contestar, ordenar, escribirlo, entregárselo a la única persona que sabe, y volver a hacerlo antes del siguiente timbre.

Llevo un tiempo construyendo sistemas que contestan el teléfono de pequeños negocios, y una compañía de títulos es la versión más difícil, porque dos de esas llamadas le pueden costar la casa a alguien si se manejan en el orden equivocado.

En algunos lugares la compañía de escrow y la de títulos son dos empresas distintas, y en otros una sola oficina hace las dos cosas. Eso cambia quién prepara los documentos. No cambia el teléfono. Las mismas dos llamadas llegan al mismo escritorio, de los mismos compradores, prestamistas y agentes, en el mismo orden, toda la mañana.

## Lo que dice el hilo, y lo que deja fuera

Hay un hilo en r/RealEstateTechnology sobre exactamente esto, y una línea se me quedó grabada:

> *"Wire fraud barely comes up, despite losses running into the hundreds of millions annually"*

Casi no sale. Esa es la parte que vale la pena pensar despacio, y no se trata realmente del fraude. Se trata de la conversación. Nadie quiere hablar de eso, así que se queda como tema de una diapositiva de cumplimiento en lugar de una regla en la recepción.

Mientras tanto, la instrucción falsa no llega como algo dramático. Llega un martes a las 8:12am, dirigida a alguien servicial, apurado y al que le está preguntando algo que suena completamente razonable una persona que sabe la dirección, la fecha de cierre y el nombre del encargado del cierre. Los datos son correctos porque se copiaron de un hilo de correo que quien escribió ya había leído antes de responder dentro de él.

El arreglo es viejo y de baja tecnología, y es lo único que de verdad funciona: hablar con un humano en un número que ya tenías, y nunca en un número que llegó con el mensaje.

## La regla que sobrevive a un martes ocupado

Esta es la versión que yo escribiría en la pared, y es lo bastante corta para recordarla a las 8:12 de la mañana.

**Ninguna información de transferencias en un contacto entrante.** Ni el monto. Ni la cuenta. Ni una confirmación. Ni una corrección. Ni un sí o un no sobre si el dinero se movió. Si quien llama necesita algo que tenga que ver con mover dinero, la persona que contesta lo anota y un humano marca un número que la compañía ya tenía, sacado del expediente, nunca del correo que llegó hace diez minutos.

Esa regla es aburrida, y por eso aguanta. Una regla que depende de que alguien note algo raro en un correo bien escrito falla el primer día ocupado, porque no hay nada que notar. Una regla que depende de un hábito aguanta incluso cuando la persona está cansada.

## La ficha que nadie guarda

Todas las compañías de títulos con las que he hablado dicen que llaman de vuelta antes de mover dinero. Casi ninguna guarda un registro de esa llamada, y eso significa que la llamada es una sensación, no un control. Cuando alguien revisa el expediente tres meses después, nadie puede decir quién marcó, qué número se usó o qué se dijo en realidad.

Así que este es el artefacto que yo pondría en cada expediente de cierre. Una ficha, llenada por quien tome la llamada:

```
Ficha de devolución de llamada, guardada con el expediente del cierre (ejemplo compuesto)

hora                                8 dic, 8:12am
quien llama                         comprador, 14 Aldo Lane, nombre David
identificador de llamada            oculto
lo que preguntó                     "¿ya salió la transferencia?"
número que marcamos                 555-0142
de dónde salió ese número           el contrato de compraventa, página 4
quién contestó                      el oficial de escrow nombrado en el expediente
la pregunta que hicimos             "¿qué te dije que era el saldo al firmar?"
su respuesta                        $84,410.22, correcto
lo que se dijo de la transferencia  "tu encargado del cierre te llama antes de las 10"
lo que no se dijo                   monto, cuenta, banco, ni un sí o un no sobre la transferencia
escrito en el expediente            8:14am, por el agente, visible para el encargado del cierre
```

Ahora la misma ficha, en una llamada que no era lo que decía ser:

```
La misma ficha, en una llamada falsificada (ejemplo compuesto)

hora                                8 dic, 10:26am
quien llama                         "el encargado del cierre, de la compañía de títulos"
número que marcamos                 el celular de la firma del correo
de dónde salió ese número           el correo, no el expediente
quién contestó                      alguien que dio el nombre correcto de la compañía
la pregunta que hicimos             "¿qué te dije que era el saldo al firmar?"
su respuesta                        silencio, y después se cortó la línea
lo que no se dijo                   todo, porque nunca pasaron de esa pregunta
escrito en el expediente            "intento de cambio de instrucciones, sin verificar, reportado"
```

La diferencia entre esas dos fichas no es la vigilancia. Es un solo campo: de dónde salió el número. Ese campo es la razón por la que la segunda llamada termina en una nota y no en una pérdida, y llenarlo toma unos segundos.

## La otra pregunta en la misma llamada

El comprador de esa llamada también quiere saber en qué va el expediente, y eso es un lío aparte. Un contrato carga cuatro fechas que importan: la ventana del avalúo, la salida de los documentos del préstamo, el fondeo y el registro. Cada una le pertenece a una parte distinta. El comprador no puede ver ninguna, así que llama a quien le conteste el teléfono, y la respuesta es un estado que podría haber leído si alguien lo hubiera puesto en un lugar donde se vea.

Esto no es una falla de la compañía de títulos. Es el mismo problema de información atrapada del que escribí en [Las fechas de escrow atrapadas en el PDF](/es/blog/escrow-dates-trapped-in-the-pdf/), y cae en tu escritorio porque tú eres la parte que suena como el banco.

El resultado es una recepción que se pasa la mañana traduciendo, en voz de teléfono, información que ya existe en un sistema. Y la persona que hace esa traducción también está imprimiendo documentos para una firma de las 10 de la mañana.

## Lo que el agente le quita a la recepción

Esto es lo que hace una [Recepcionista de Voz](/es/products/voice-receptionist/) en una oficina de títulos, y cuesta $550 dejarla lista:

- Contesta cada llamada, de día o de noche, en inglés y español, antes del tercer timbre.
- Escribe la nota mientras quien llama todavía está hablando: quién llamó, qué expediente, qué preguntó, qué le dijeron.
- Cualquier pregunta que toque dinero produce la ficha de devolución de llamada, pegada al expediente y enviada a una persona con nombre, así que el marcado lo sigue haciendo un humano.
- Contesta las preguntas de estado que tú la autorices a contestar desde el expediente, como qué documentos ya llegaron o cuándo está programado el registro.
- Pasa las urgentes al encargado del cierre en lugar de dejarlas en un buzón de voz que nadie vacía.
- Registra cada llamada en un solo registro corrido por expediente, para que el encargado del cierre lea una nota y no cinco mensajes a medias.

Puedes escuchar la voz antes de hablar conmigo, y deberías, porque esto es un producto de teléfono y una descripción no es lo mismo: [llama a la demo de voz](https://birkystudio.com/voice-demo/) y deja que Elliot tome tu mensaje. Sin login, sin formulario, solo contesta. Pregúntale por un cierre y mira lo que se niega a adivinar.

## Lo que no hará, a propósito

- No dará instrucciones de transferencia, no las confirmará y no aceptará un cambio en ellas. Nunca, ni siquiera cuando quien llama tiene razón.
- No cotizará honorarios, no interpretará un compromiso de título ni dará una opinión de suscripción o legal.
- No hará llamadas salientes en frío, que la ley restringe.
- No reemplaza al encargado del cierre ni al oficial de escrow. Los alimenta, y el registro es con lo que los alimenta.

Esos límites no son un hueco en el producto. Son la razón por la que se le puede confiar un teléfono que carga este nivel de riesgo.

## Cinco cosas que no voy a fingir

**No te voy a dar una cifra de pérdidas por fraude.** Hay estimaciones que se citan en conferencias y en la prensa del sector, y todas harían esta página más escalofriante. Tomar prestado el número de otro para venderte un servicio de contestación de llamadas no es un argumento, es una táctica.

**El teléfono es la parte más pequeña del problema.** Si las cuentas de correo están comprometidas, un guion de teléfono excelente no te salva. La ficha atrapa la llamada. No arregla la bandeja de entrada.

**La ficha solo funciona si un humano marca.** El agente puede prepararla, enviarla y registrarla. No puede verificar nada, y un producto que dijera que verifica transferencias por su cuenta sería peligroso.

**Contesta lo que tú conectas.** Si tu sistema de cierres no está conectado, puede tomar un mensaje y nada más, y "lo paso" es una respuesta peor que la de una persona tomando el recado a mano.

**Si tomas cuatro llamadas al día, no necesitas esto.** Lo diré en la auditoría y lo diré en serio. Esto es para la recepción donde el teléfono suena toda la mañana y la persona que contesta también está haciendo otros tres trabajos.

## Cuánto cuesta, sin rodeos

La Recepcionista de Voz cuesta $550 de configuración. Pagas entre $30 y $50 al mes directamente al servicio de llamadas por el uso, a costo, sin margen de nuestra parte. Cuidado y Mantenimiento cuesta $97 al mes y el Socio de IA para Negocios cuesta $197 al mes si quieres los registros por expediente ajustados y revisados en lugar de instalados una sola vez. El Agente Base, que sostiene el registro por expediente y persigue lo que hay que perseguir, cuesta $1,297 para un negocio solo y desde $2,997 con personal, y eso incluye 30 días de soporte.

Si el lado del riesgo te preocupa más que el teléfono, [Fraude de transferencias: la regla de los 5 minutos](/es/blog/wire-fraud-five-minute-closing-rule/) es el protocolo con el que yo empezaría, y no cuesta nada adoptarlo esta semana.

## Pruébalo

Empieza con la [plantilla de Quick Log](https://birkystudio.com/quick-log-template/) gratis. Una línea por conversación es lo que hace posible una ficha de devolución de llamada, y no cuesta nada.

Después [llama a la demo de voz](https://birkystudio.com/voice-demo/) y escucha cómo suena una recepción cuando nadie está imprimiendo un paquete de cierre. Si prefieres escribir en lugar de hablar, el [agente de WhatsApp](https://wa.me/50234775110) contesta igual, a cualquier hora, en cualquiera de los dos idiomas.

El trabajo de títulos vive de las referencias de los agentes, y el [Motor de Reseñas](/es/products/review-engine/) cuesta $497 más $97 al mes por pedirles a tus clientes anteriores una reseña de Google como se debe, dentro de las reglas, con una oferta aparte para recuperar a los que se quedaron callados. Nunca compra reseñas y nunca promete una cifra.

Cuando quieras que esto se revise como se debe, [agenda la auditoría gratis de 15 minutos](/es/contacto/) y trae el registro de llamadas de una semana de cierres. Las llamadas mismas nos dirán dónde está tu fuga.
