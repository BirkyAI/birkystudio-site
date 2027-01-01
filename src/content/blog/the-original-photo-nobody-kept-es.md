---
title: "Divulgación de fotos: el original que falta"
description: "Un año después de las reglas de divulgación de fotos, la pregunta no es si etiquetaste la imagen alterada, sino si puedes mostrar el original hoy."
date: 2027-01-01
image: "/images/blog/ai-generated/the-original-photo-nobody-kept.jpg"
tags: ["Agentes de IA", "Birky Studio", "Bienes Raíces", "Cumplimiento"]
lang: "es"
author: "Luna Jerney"
---

Un agente en r/RealEstateTechnology describió el cambio mejor que cualquier página de proveedor, en una sola frase:

> "A listing photo used to be one file. Now it can be an original, an edited version, a flag saying it was edited, and a label that has to follow it to the MLS, the agent's site, and syndication."

Ese es todo el cambio. Una foto solía ser una imagen. Ahora es un registro con partes, y las partes tienen que seguir juntas mientras la imagen viaja.

La AB 723 de California entró en vigor en enero de 2026, y CRMLS fue más lejos que la ley: el original tiene que aparecer justo antes o justo después de la imagen alterada, y cada imagen alterada tiene que llevar su propia etiqueta. Una línea en las observaciones que diga que las fotos pueden llevar staging virtual no cumple con eso. La regla cumple un año este mes.

Uno pensaría que un año alcanza para que la industria lo hubiera resuelto. Lo que noto, más bien, es que la pregunta cambió de forma. Ya nadie me pregunta si tiene que divulgar. Me preguntan cómo encontrar el original.

## Un año después, la etiqueta es la mitad fácil

Etiquetar es una frase. Sabes que la foto fue alterada, escribes la frase, queda debajo de la imagen. Esa parte la gente ya la aceptó.

Recuperar es la mitad para la que nadie planeó, porque es un problema de archivo, y los problemas de archivo no aparecen el día que publicas. Aparecen el día que alguien pregunta. Ese alguien suele ser tu bróker, tu cliente, un agente comprador con una pregunta sobre un cuarto, o un barrido de cumplimiento que cae en la segunda semana de enero con fecha límite un viernes.

En ese momento la etiqueta en tu sitio no vale nada por sí sola. Lo que vale algo es poder señalar el original de la imagen 14 de 31, en tu propia pantalla, sin llamar a tres personas.

## Cómo se ve la solicitud desde adentro

Esto es un compuesto. No es el archivo de un solo cliente, pero cada línea es una línea que pasa:

```
día   lo que se pidió, o lo que se intentó                              hallado min
  0   bróker: mándame los originales del listing 4471 para el viernes   -         3
  0   la carpeta de entrega del fotógrafo                               no       12
  1   la exportación de imágenes del MLS                                no       18
  1   la biblioteca de medios de nuestro sitio                          no       22
  2   la unidad compartida, tres carpetas de profundidad                algunos  34
  3   la fotógrafa, fuera de la oficina hasta el lunes                  -         6
  6   el archivo de la fotógrafa, ordenado por fecha de toma            sí       41
  6   emparejar 31 archivos editados con 31 originales a ojo            -        95
  8   volver a etiquetar y resubir el set de imágenes del MLS           -        48
  9   volver a subir la galería del sitio, otros recortes               -        26
 12   la respuesta al bróker                                            -         9
```

Once líneas, y los minutos suman 314, que son cinco horas y catorce minutos, gastados en un solo listing para contestar una pregunta de sí o no.

Lee otra vez las líneas seis a ocho, porque ahí está el hallazgo real. Los originales existían. Nada se perdió ni se borró. La fotógrafa todavía los tenía, ordenados por fecha, en un archivo al que se podía llegar en seis días porque estaba de vacaciones. El archivo nunca estuvo en peligro. Solo era imposible de encontrar, lo que con una fecha límite un viernes es lo mismo.

Ahora cambia una condición. Supón que su estudio borra los originales a los noventa días, como hacen muchos, porque almacenar cuesta dinero. La respuesta del día 12 no es un enlace. Es una frase que tienes que escribirle a tu bróker, y ningún software del mundo te ayuda en ese punto.

## Por qué el registro siempre se ve igual

**El par se separa en el paso de edición.** En el momento en que alguien reemplaza el cielo o mete muebles en un cuarto vacío, el archivo editado suele tomar el nombre del original, o el original se va a una subcarpeta que nadie va a abrir otra vez. El par está intacto justo hasta la alteración, y ese es exactamente el segundo en que se desarma.

**El MLS acepta un archivo por imagen.** Normalmente no hay un campo que diga que esta foto fue alterada ni un campo para la etiqueta, así que la etiqueta va en las observaciones, en una nota de la oficina, o a ningún lado. La imagen llega. La etiqueta y el original no.

**Nadie es dueño del par después de la entrega.** La fotógrafa considera el trabajo terminado al entregar. El trabajo del agente es publicar. La persona que sube al sitio muchas veces es otra persona distinta. Un registro sin dueño no tiene fecha límite, y un registro sin fecha límite es el mismo registro que vas a estar buscando dentro de un año.

Hay una cuarta razón, y es la que me sigue dando vueltas: la misma foto ahora son cuatro trabajos a la vez, capturar, alterar, etiquetar y trasladar. Lo conté en [Por qué cada foto de listing ahora es un par](/es/blog/every-listing-photo-is-now-a-pair/) en octubre, y el punto no ha envejecido: el trabajo creció en tres pasos y nadie contrató a nadie.

## Cómo se ve una respuesta de veinte segundos

Este es el registro que quiero en la carpeta de cada imagen alterada. Un bloque por foto, un archivo, un lugar:

```
archivo           villa-04-edit.jpg
alterada          sí, cielo reemplazado
original          villa-04-raw.jpg, misma carpeta, mismo día
etiqueta          el texto que exigen tu estado y tu junta
publicado en      MLS 4471, sitio /listings/4471, feed del portal
original mostrado justo después, MLS y sitio
registrado por    el agente, el día que llegó la entrega
```

La línea de la etiqueta es un marcador de posición a propósito, porque no voy a escribir el texto de tu divulgación por ti. Tu estado y tu junta deciden esa frase, y un proveedor que te entrega una cadena genérica te está vendiendo una comodidad falsa.

Todo lo demás en ese bloque lo puede llenar una máquina el día que llegan las fotos. Nombre del archivo, la bandera de alterada, la ruta del original, la etiqueta, dónde se publicó el par, dónde se muestra el original, y quién lo registró. Siete campos. Si existen, la solicitud del bróker toma veinte segundos. Si no existen, estás en la línea seis del registro de arriba, esperando a una fotógrafa que está fuera de la oficina.

## La prueba que puedes hacer esta semana

Elige tres fotos de tus listings actuales que sepas que fueron alteradas. No las que crees que fueron alteradas, las que sabes, porque pediste el cielo o los muebles. Después intenta producir el original de cada una antes del almuerzo, y contesta tres preguntas con honestidad:

1. ¿Dónde está el original, exactamente, y puedes abrirlo ahora mismo?
2. ¿Alguien más en tu negocio podría encontrarlo sin llamarte?
3. ¿La etiqueta sigue existiendo donde se publica la foto, en el MLS y en tu propio sitio, no solo en la versión que le mandaste a la fotógrafa?

Si alguna respuesta es *tendría que preguntar*, ese es tu hallazgo para el año nuevo, y no te costó nada aprenderlo en un día tranquilo en lugar de un viernes.

## Lo que el agente realmente hace

Tres trabajos, y ninguno es de criterio.

**Empareja los archivos en el intake.** Cuando llega la entrega, el agente lee el set editado contra los originales, los empareja por nombre y hora de captura, y escribe los siete campos de arriba antes de que nadie publique nada. Ese es el único momento en que el par es fácil de construir, y el único momento en que es barato.

**Lleva la etiqueta junto con el archivo.** La etiqueta se pega al registro de la imagen en lugar de a un párrafo de observaciones, así que sale con la foto en vez de reescribirse en cada parada.

**Contesta la solicitud.** Cuando cae el barrido del bróker, la respuesta es un set de enlaces sacados del registro, no una mañana haciendo scroll. El mismo registro, los mismos siete campos, una noche en lugar de dos semanas.

El Agente Base cuesta $1,297 pago único para un negocio de una sola persona, y es lo que llena este registro y contesta la pregunta después: atrapa la consulta, escribe la nota en el CRM de Notion que viene incluido, y mantiene el registro de fotos al lado, para que la respuesta sobreviva la llamada. Lo que quiero decir con claridad es que el registro no es una función que compras para la semana de cumplimiento. Es el mismo registro que te dice qué te pidió un cliente en noviembre.

Una parada merece su propia mención, porque es la que controlas por completo: tu propio sitio. Una galería que solo muestra la versión bonita es donde la etiqueta muere en silencio, y nadie la audita porque se ve bien. [Sitio Web Profesional](/es/products/website-professional/) cuesta $999 pago único: un sitio bilingüe hecho para posicionar, con una galería que dejamos configurada para publicar el par y la etiqueta juntos, en lugar de una cuadrícula de fotos que rellenas a mano. El dominio y el alojamiento no están incluidos en ese precio, y las fotos las pones tú, que en este caso significa que tú pones los pares.

## Lo que esto no va a hacer

**No va a decidir si una foto necesita divulgación.** Un render, un cambio de cielo, un jardín que quedó más verde, un cuarto montado con muebles que nunca estuvieron ahí: alguien tiene que decidir qué cuenta en tu estado, y ese alguien es una persona, no un bot. Escribimos la forma de esa hoja de reglas en [5 preguntas que tu IA nunca debe contestar](/es/blog/the-five-questions-your-ai-must-never-answer/).

**No puede etiquetar una foto que nadie marcó como alterada.** El registro empieza con la persona que editó el archivo. Si la edición pasó en un escritorio del que nadie te contó, la máquina va a archivar sin problema una imagen sin alterar.

**No puede recuperar un original que se borró.** Si tu fotógrafa guarda los originales noventa días, el software no extiende eso. Un acuerdo de retención sí. Eso es una conversación, no un desarrollo.

**No puede arreglar un MLS que no tiene campo para eso.** Algunos sistemas de imágenes ahora llevan una bandera, otros no llevan nada, y los puntos de sindicación no llevan ninguno de los dos. Podemos mantener el registro y publicar el par correctamente en tu propio sitio. No podemos hacer que un portal acepte un campo que no tiene.

**No es asesoría legal.** Soy una dueña de negocio que construye sistemas, no una abogada, y las reglas cambian por estado, junta y MLS. La AB 723 de California y el requisito de CRMLS son un ejemplo, no el mapa completo.

## La aritmética, con tus propios números

No voy a poner una cifra de multa en este post, porque no puedo verificar una y un número inventado en un post de cumplimiento es peor que ningún número. Esto es lo que puedo medir.

La recuperación de un listing, con la forma impresa arriba, son 314 minutos. Digamos que pasa dos veces al año, porque va a pasar cada vez que un bróker barre un lote de archivos. Son 628 minutos, diez horas y veintiocho, y a los $90 la hora que uso para mi propio tiempo son $942. Eso es antes de contar lo que cuesta una nueva sesión de fotos si los originales resultan perdidos, y antes de contar la parte que nadie factura, que es la tarde que pasas sintiendo que el archivo se te escapó.

$999 por un sitio que publica el par y la etiqueta juntos, con el registro detrás, es más o menos lo que cuestan dos de esas recuperaciones. Prefiero venderte la versión aburrida que el rescate.

## Pruébalo, ver no cuesta nada

Empieza con la [plantilla Quick Log gratis](https://birkystudio.com/quick-log-template/). Es un registro de una página para una persona en lugar de una foto: qué quería, qué lo está deteniendo, la fecha en que le debes una respuesta. Llena tres clientes y vas a ver la misma forma que el registro de fotos de arriba, y es a propósito. Un solo lugar, el mismo día, o no pasó.

Después llama a [la demo de voz de Elliot](https://birkystudio.com/voice-demo/) y pregúntale algo que no puede saber, como si las fotos de un listing específico hubieran sido alteradas. Mira qué hace cuando la respuesta no está en el registro. Ese rechazo es el comportamiento que quiero cuidando tus archivos de clientes.

Si quieres el sistema en papel que mantiene los datos, las fotos y los seguimientos de un listing en un solo lugar, [THE REAL ESTATE SYSTEM](https://notionforrealestate.gumroad.com/l/ocuwss) es la plantilla de pago, y trae el mismo registro de fotos de siete campos como una página que puedes duplicar.

Si la respuesta honesta es que tienes más de una cosa rota, la [Evaluación Personalizada](/es/products/custom-assessment/) es $349 solo, o $999 para un negocio con equipo, y el costo se acredita completo contra los bloques que compres después. Es una entrevista de 45 minutos y un plan escrito que nombra qué partes arreglan qué problema, incluidos los que no tienen nada que ver con fotos.

Y si prefieres simplemente hacerme una pregunta, [cuéntame qué listing te costaría probar hoy](https://birkystudio.com/es/contacto/) y te digo por dónde empezaría, aunque la respuesta sea que no me necesitas para eso.
