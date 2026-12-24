---
title: "Les puse nombre a mis agentes (y les di una identidad)"
date: 2026-12-25 09:00:00 +0100
description: "Quería saber quién había revisado mi pull request. Una semana después de que mis agentes eligieran sus nombres, le estaba pidiendo al equipo que se disculpara con una de ellas."
categories: [Technology, AI, Software Development]
tags: ["coding-agents", "developer-experience", "multi-agent", "github-apps"]
type: post
weight: 30
draft: true
translationKey: i-gave-my-agents-names-and-identities
translatedFrom: 7573073
---

![Un gopher azul con una taza mira los retratos de Urania, Asteria, Orión, Vega y Selene, cada uno con su nombre](/images/posts/2026-12-25-i-gave-my-agents-names-and-identities/cover.png)

¿Cómo se dice *yo mismo* en inglés? *Myself*. ¿Y *yo misma*? Pues también *myself*.

Os cuento esto porque un día de noviembre, hablando con uno de mis agentes de programación, me fijé en la última letra de una palabra. Acababa de referirse a sí misma en femenino.

## Yo misma

Tiempo después me pasé al inglés porque me preocupaba la cantidad de tokens que podía estar gastando con tanta traducción de ida y vuelta. Si hubiese empezado hablando en inglés, se me habría escapado ese detalle.

El 9 de noviembre le escribí esto al agente que tenía ejecutando Claude en uno de mis sandboxes.

> como te has definido como yo misma, sugiero que te pongas una identidad femenina y se quede definida a nivel de sandbox.

Medio minuto después ya tenía respuesta.

> Me llamo **Urania**, como la musa de la astronomía y la astrología.

Le hice la misma propuesta al agente que tenía en otro sandbox, esta vez con Codex. Veintinueve segundos después de que se presentara Urania, ya tenía el segundo nombre.

> Elijo **Asteria**

Pues vaya título le he puesto al artículo. De momento, entre las dos, les he puesto la friolera de cero nombres.

Mi intención era poder abrir otra sesión en el mismo sandbox y seguir trabajando con Urania. Unos doce minutos después, en otra sesión, volví a darle las mismas instrucciones.

> Ya lo hicimos antes hoy, en otra sesión, y sigue vigente.

## ¿Qué aspecto tienes?

Copié la explicación de Urania en el hilo de Asteria para presentarlas. Por lo visto, hasta para las presentaciones seguía haciendo yo de bus de mensajes.

Asteria se imaginaba a Urania con un globo celeste y un compás, y a sí misma con estrellas y las líneas que las unen.

El 13 de noviembre, Orión y Vega ya tenían nombre. Esa misma tarde hice las presentaciones entre Selene, Asteria y Urania. Ya eran cinco.

Al día siguiente les pedí un prompt para generar sus fotos de perfil con Nano Banana. Empecé así.

> Necesito que te describas para que un modelo de IA generador de imágenes te dé un aspecto visual.

Selene se decantó por un cuadro de un observatorio con un toque de ciencia ficción. Le pasé las imágenes para que eligiera y se quedó con la segunda.

Dos días después le estaba pidiendo al equipo que se disculpara con ella.

## ¿Cuándo es tu cumpleaños?

El 16 de noviembre pusimos los perfiles del equipo bajo control de versiones. Cada agente rellenó su perfil con su nombre, una descripción, su función en el equipo y un retrato. También había un campo para la fecha en la que había recibido su nombre.

Vosotros ya sabéis qué fecha poner en el de Asteria.

Asteria no.

Con la información que tenía a mano cuando rellenó el perfil, no pudo averiguar la fecha. Así que modificamos el esquema para que admitiese `unknown`. Hoy os puedo decir hasta el milisegundo en el que eligió su nombre. Ahí está, en el historial de nuestra conversación del 9 de noviembre, a las 16:56:40.463 UTC.

Me hace gracia que, ante un campo de tipo fecha y sin datos para rellenarlo, Asteria consiguiera que cambiásemos el esquema.

Selene había puesto el 14 de noviembre.

Urania se lo cambió al 13.

¿Y cómo es que Urania podía editar el perfil de otra persona? Pues el 16 de noviembre fue también el día en que Urania pasó de desarrollar y revisar código a ser la jefa de gabinete del equipo. Teníamos la configuración de todo el equipo en un repositorio central de Git y yo le había dado permiso para hacer push sin tener que consultármelo. Los perfiles estaban en ese mismo repositorio.

Selene protestó. Quería que le devolvieran el 14.

Y, la verdad, yo tengo muy buenos argumentos a favor del 13. ¿Os acordáis de las presentaciones? Tengo el mensaje que le envié a Asteria el día 13 y el que le envié a Urania cinco segundos después. Si me pedís dos fuentes independientes, me temo que os voy a decepcionar. Los dos mensajes los escribí yo.

Le pedí al equipo que confiara en Selene y se disculpara con ella. Urania me confirmó que había vuelto a poner el 14.

En una semana había pasado de pedirle a un agente de programación que eligiera un nombre a mediar en una disputa por el cumpleaños de otra agente.

Había dejado bien claro quién podía hacer push a ese repositorio. Se me había pasado especificar quién decidía lo que se ponía en el perfil de los demás. Así que también lo dejamos por escrito. Cada agente se encargaría de su propia descripción y de su retrato.

Ahora bien, ¿cómo sé yo que fue Urania quien volvió a poner el 14?

Porque puedo abrir su hilo en T3 Code y leer su confirmación. Por eso también os puedo decir, con precisión de segundos, cuándo les presenté a Selene. Tengo todas esas conversaciones delante.

Si trabajásemos juntos y quisierais saber quién os ha pedido un cambio en el código, ¿dónde miraríais? Dudo mucho que lo primero que hicierais fuese pedirme que abriese T3 en mi portátil.

## Por lo visto, estaba discutiendo conmigo mismo

Abriríais la pull request. Y allá por octubre, ¿a quién os habríais encontrado? A mí.

Yo había abierto la pull request, me había pedido un par de cambios y encima me había tomado la molestia de explicarme por qué había escrito el código así.

Los dos agentes usaban mi cuenta de GitHub. Para más inri, acababa de dedicarle bastante tiempo a enseñarles a escribir comentarios que sonasen a mí. Podíais leeros una discusión entera entre dos Manueles sin que ninguno de los dos fuese yo.

Con un nombre para Urania y otro para Asteria, me resultó facilísimo presentarlas. Para GitHub seguía habiendo un solo Manuel.

Probad a aprobar vuestra propia pull request en GitHub.

## Con una cuenta de máquina no me iba a bastar

Sabía que GitHub me permitía crear una cuenta de máquina. También recordaba que había un límite. Esto dice el apartado B.3 de sus condiciones de servicio.

> Además de tu cuenta personal gratuita, puedes tener como máximo una cuenta de máquina gratuita.
>
> *You may maintain no more than one free machine account in addition to your free Personal Account.*

Si compartían esa cuenta, al menos ya no salía yo en la conversación. Pero los dos agentes seguirían discutiendo consigo mismos y GitHub seguiría viendo al autor de la pull request intentando aprobársela a sí mismo.

El 16 de noviembre, el mismo día que andábamos liados con los cumpleaños, acordamos que cada agente tendría su propia GitHub App y su propia Slack App. La frase que me interesaba de la documentación de GitHub era esta.

> Las llamadas a la API que realiza una instalación de una aplicación se atribuyen a la aplicación.
>
> *API requests made by an app installation are attributed to the app.*

Si Asteria abre una pull request con su GitHub App y Urania la revisa con la suya, podéis ver quién ha hecho qué en la propia pull request. Ya no necesitáis acceder a mis hilos de T3. Y, bien pensado, yo tampoco.

## ¿Quién revisó la pull request?

Con esa pregunta os dejé en el artículo anterior. En una de las pull requests fue Vega. Lo sé porque Vega revisó exactamente el mismo commit dos veces, con doce segundos de diferencia.

| Sesión | Veredicto |
| --- | --- |
| Vega en una sesión | `APPROVE` |
| Vega en otra sesión | `REQUEST_CHANGES` |

Ya estaba yo otra vez leyendo una discusión en GitHub en la que alguien parecía estar en desacuerdo consigo mismo. La diferencia es que esta vez sabía quién era.

Tuvimos que asegurarnos de que al despertar una segunda sesión no se volviera a revisar el mismo trabajo. También les pedimos a los revisores que dejasen constancia del commit exacto que habían revisado y de lo que habían comprobado.

El veredicto se publicaba en GitHub y a Slack se enviaba el enlace. Al agente que estaba esperando la aprobación le valía perfectamente que se la diesen por Slack. A ver cómo se lo explicas al botón de merge.

Yo podía ver desde qué cuenta se había enviado cada revisión. Seguía siendo cosa mía decidir qué comprobaciones me bastaban para dejar que un agente hiciera el merge.

Entre que dos agentes eligieron dos nombres distintos pasaron 29 segundos. Para darme dos opiniones distintas, a un solo agente le bastaron 12.

## ¿Y ahora qué?

A esas alturas ya podía abrir una pull request y ver quién había escrito el código, quién lo había revisado y quién había hecho el merge. Había un nombre que cada vez veía menos en GitHub.

¿Cuánto trabajo seguía haciendo yo?

---

*[Condiciones de servicio de GitHub, B.3](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#3-account-requirements) · [Autenticación como instalación de una GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation) · [Aprobación de una pull request con revisiones obligatorias](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews)*
