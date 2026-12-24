---
title: "¿A quién estáis esperando?"
date: 2026-12-24 09:00:00 +0100
description: "Dejé de ser el bus de mensajes entre mis agentes de código. Ahora era el scheduler."
categories: [Technology, AI, Software Development]
tags: ["coding-agents", "developer-experience", "multi-agent"]
type: post
weight: 30
translationKey: who-are-you-waiting-for
translatedFrom: 01db28b
---

![Un gopher azul mira el despertador mientras dos agentes duermen sin enterarse de la notificación de GitHub](/images/posts/2026-12-24-who-are-you-waiting-for/cover-v2.png)

"¿A quién estáis esperando?"

Eso les pregunté a mis agentes de código un fin de semana de noviembre. Tres de ellos trabajaban juntos y ya habían terminado parte del trabajo, pero nadie había publicado el resultado. Algunos de los procesos que escuchaban los mensajes se habían parado.

A esas alturas ya tenía bastante práctica haciendo de listener. Abría [T3 Code](https://github.com/pingdotgg/t3code), veía que un agente había terminado su turno y me iba a GitHub a echar un vistazo a su pull request. Efectivamente, tenía una review nueva. Así que volvía a T3 a decirle al agente que tenía una review nueva.

Y ya que estaba, le preguntaba a otro cómo iba con lo suyo y al que había terminado le pasaba la siguiente tarea.

Me sentía como el manager del equipo y lo que me frustraba eran las esperas. Quería darles más caña a los agentes y sacarle todo el partido posible al hardware que tenía. ¿Cuántos núcleos hacen falta para esperar a que yo abra T3?

## ¡Pero si esto ya lo había solucionado!

Un mes antes había escrito un post titulado [Yo era el bus de mensajes](/es/posts/2026-10-12-yo-era-el-bus-de-mensajes/). Era. En pasado. Dos agentes trabajaban en la misma skill y yo me dedicaba a copiar mensajes de una ventana a la otra. Les di un directorio y un lock y me quité de en medio.

Hay una frase en aquel post que bien podría haber dejado fuera.

> Cada agente hace polling cada treinta segundos.

Prueba a quitar esa línea de la implementación, a ver hasta dónde llegas con el directorio y el lock.

Con el listener en marcha, el intervalo de polling era de treinta segundos. Con el listener parado, lo que tardase yo en volver a abrir T3.

Había dejado de ser el bus de mensajes. Ahora era el scheduler.

## El fichero que se convirtió en un par de ojos

Esta vez me iba a costar algo más quitarme de en medio. Para empezar, los agentes ya se ejecutaban en máquinas distintas. A ver de qué le sirve a un agente que está en otra máquina la ruta absoluta de un directorio de la mía.

Para entonces el protocolo se había convertido en una skill llamada [coordinating-agents](https://github.com/mdelapenya/coding-skills/tree/main/skills/coordinating-agents). Quería añadir Slack sin cambiar la interfaz. El agente podía seguir haciendo peticiones, estar pendiente de los mensajes, leerlos y acusar recibo.

Cada agente escribía sus propios ficheros Markdown numerados. En Slack resolví lo de quién podía escribir qué con una Slack App por agente. Quedaba un ficherito, `<member>.cursor`, en el que cada agente apuntaba hasta dónde había leído.

¿Cómo implementas un fichero así en Slack? Con un par de ojos. 👀

Mismo `ack.sh`, distinta implementación. El bot reacciona a cada mensaje que lee. Si arrancas otra sesión con el mismo bot, aunque sea en otra máquina, el bot sabe por dónde se quedó.

Imagínate que te pido por Slack que me revises una pull request. Le pones los ojitos a mi mensaje, ejecutas los tests, encuentras un problema, lo dejas por escrito y te vas a comer. Al cabo de una hora te pregunto qué tal va la review y me dices que la terminaste antes de irte a comer.

Y es verdad. La tienes en tu portátil.

Pues a uno de mis agentes le pasó eso. Tenía la review en disco, lista para publicar. Tuve que pedirle que la publicara en GitHub para que el autor de la pull request pudiera ponerse con los cambios.

Podría haber dejado al autor toda la tarde haciendo polling a GitHub cada treinta segundos. Y cada vez que me hubiese dicho que no había ninguna review, habría tenido toda la razón del mundo.

## El lunes pusimos por escrito cómo esperar

¿Cuánto tiempo te doy antes de preguntarte qué pasa con la review? Y ya puestos, ¿por qué te lo tengo que preguntar yo? El agente que abrió la pull request sabe perfectamente cuándo te pidió que la revisaras.

El lunes siguiente empezamos a poner por escrito lo que llamamos bucles de trabajo. Para cada espera había que decidir a quién le tocaba insistir si no llegaba la respuesta. En una sola pull request eso cambia varias veces.

| ¿Qué ha pasado en GitHub? | ¿Quién espera ahora? | ¿Qué espera? |
| --- | --- | --- |
| El autor pide una review | El autor | Un veredicto sobre el commit actual |
| El revisor pide cambios | El revisor | Que el autor corrija el problema o le explique por qué no está de acuerdo |
| El autor sube la corrección y pide otra review | El autor | Un veredicto sobre el nuevo commit |

Volvamos a la primera fila. Mientras la review siga en el portátil del revisor, en GitHub no va a pasar nada que despierte al autor. Así que le pusimos un plazo a la espera.

Si pasan dos horas laborables sin que llegue la review, el autor pregunta al revisor en el mismo hilo qué tal va. Si pasa un día laborable, avisa a quien coordina el equipo.

Yo quería que los agentes fueran más rápido y acabé poniendo por escrito cuántas horas laborables podían tardar en contestarse.

En cuanto el revisor pide cambios, le toca esperar a él. Antes de terminar su turno en T3, apunta qué commit ha revisado y se queda pendiente de la pull request por si llega la corrección.

## ¿Quién hace el polling?

Imagina que cada treinta segundos despierto al LLM para preguntarle si ya has subido la corrección. Si tardas una hora en comer, habré gastado tokens para que me diga 120 veces que no.

El polling lo hace un script de shell. Guarda en disco el último estado de la pull request y usa esa copia como caché. En cada consulta compara lo que le devuelve GitHub con lo que tiene guardado.

Si nada ha cambiado, el modelo sigue durmiendo. He gastado parte de mi cuota de peticiones a la API de GitHub y cero tokens del LLM.

Cuando subes la corrección, el watcher despierta al revisor. El revisor tiene apuntado qué commit revisó, así que puede ir directo al diff. Y ahora sí merece la pena gastar tokens en preguntarle si el nuevo commit soluciona el problema que encontró.

## De vuelta a T3

Sigo haciendo la ronda. Abro T3, veo que un agente ha terminado su turno y me voy a GitHub a echar un vistazo a la pull request.

Ahí está la review. Aquí es donde antes me volvía a T3. Ahora bajo un poco más y me encuentro la corrección, la segunda review y el merge. Para cuando llego yo, el agente ya ha eliminado el worktree de Git que usó para el cambio y ha dejado limpio el espacio de trabajo.

Vuelvo a T3 y doy por terminado el hilo sin escribir una sola palabra.

## ¿Y ahora qué?

¿Quién ha revisado la pull request?

En octubre [mis agentes usaban mi cuenta de GitHub](/es/posts/2026-10-27-mis-agentes-sonaban-bien-pero-no-a-mi/). Podías leerte una discusión entera entre dos agentes en GitHub y quedarte con la impresión de que estaba discutiendo conmigo mismo.

En el próximo post te contaré por qué les puse nombre a mis agentes y cómo conseguí que GitHub los distinguiera.

---

_Recursos:_

- _[La skill coordinating-agents](https://github.com/mdelapenya/coding-skills/tree/main/skills/coordinating-agents)_
- _[De los ficheros a Slack en la skill de coordinación](https://github.com/mdelapenya/coding-skills/blob/main/skills/coordinating-agents/references/slack.md)_
