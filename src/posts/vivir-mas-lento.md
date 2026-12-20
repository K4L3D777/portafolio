---
title: "Vivir más lento: cómo utilicé la ciencia de datos para entender mi tiempo"
author: "Kaled Sandoval"
description: "Cómo construí un dashboard de registro de tiempo para analizar mis hábitos, entender las variaciones en mi sueño y construir una rutina sostenible."
date: "2026-12-20"
---

## Introducción

Durante mi etapa como estudiante universitario, comencé a notar que dormía menos de lo que me gustaría, sentía que los días duraban demasiado poco y que, por más cosas que hiciera, nunca terminaba de atender todas mis responsabilidades. Con el tiempo, esto comenzó a afectar negativamente mi rendimiento académico y mi bienestar.

Entonces surgieron algunas preguntas: ¿estaba desperdiciando mi tiempo? ¿Tenía problemas para organizarme? ¿O simplemente mis responsabilidades me sobrepasaban?

Lo curioso es que tenía muchas teorías, pero ningún dato que las respaldara. Fue tanta mi incertidumbre que decidí realizar un pequeño estudio personal: registrar cada una de mis actividades a lo largo del día para entender en qué estaba invirtiendo mi tiempo y, principalmente, por qué sentía que nunca descansaba lo suficiente.

Así nació este proyecto.

## Desarrollo

### La construcción del proyecto

El primer paso fue definir el stack tecnológico. Necesitaba un sistema que me permitiera registrar mis actividades de forma sencilla, automatizar la recopilación de datos y consultar los resultados sin demasiado esfuerzo.

Para el registro de tiempo utilicé Simple Time Tracker, una aplicación para Android que permite medir la duración de distintas actividades y exportar automáticamente los registros a Google Drive.

De esta forma, conseguí una fuente de datos centralizada: un archivo CSV que se actualiza diariamente sin necesidad de intervenir manualmente.

Para el procesamiento y la visualización de los datos utilicé Python junto con las siguientes herramientas:

- **Pandas:** limpieza, transformación y análisis de los datos.
- **Plotly:** creación de visualizaciones interactivas.
- **Streamlit:** desarrollo y despliegue del dashboard.

Finalmente, alojé el proyecto de forma gratuita en Streamlit Community Cloud, lo que me permite consultar mis estadísticas desde cualquier dispositivo con acceso a internet.

El resultado fue un dashboard dinámico y automatizado, capaz de transformar mis registros diarios en información que pudiera utilizar para tomar decisiones sobre mi rutina.

![Vista general de TimeDashboard con la evolución diaria de las categorías y los indicadores de sueño y transporte.](/images/vivir-mas-lento/dashboard-vista-general.png)

**Figura 1.** Vista general del dashboard y sus indicadores principales. Elaboración propia.

### El primer hallazgo: tenía tiempo libre, pero no lo disfrutaba

Después de desarrollar las primeras visualizaciones y definir varios indicadores, encontré algo que no había considerado: mi ocio estaba fragmentado.

Aunque mi promedio de tiempo libre no era necesariamente malo, gran parte de este se encontraba distribuido en pequeñas sesiones a lo largo del día. Además, durante los fines de semana mi ocio aumentaba considerablemente, mientras que entre semana llegaba a ser prácticamente inexistente.

![Distribución de los bloques de ocio y sueño a lo largo de varios días.](/images/vivir-mas-lento/ocio-fragmentado.png)

**Figura 2.** Distribución de los periodos de ocio y sueño a lo largo del día. Elaboración propia.

En mi caso, una sesión de ocio continuo de una hora y media resultaba mucho más satisfactoria que cinco sesiones de veinte minutos distribuidas durante el día, incluso cuando estas últimas sumaban más tiempo.

![Línea temporal de las actividades por categoría, con indicadores de ocio continuo, promedio de ocio entre semana y desviación estándar.](/images/vivir-mas-lento/dashboard-linea-temporal.png)

**Figura 3.** Línea temporal de las actividades diarias e indicadores para evaluar el tiempo libre. Elaboración propia.

A partir de este hallazgo, mi nuevo objetivo fue generar bloques de ocio continuo. Para conseguirlo, decidí atender todas mis responsabilidades primero y dejar mi descanso para el final del día.

Parecía una solución bastante lógica, pero ocurrió exactamente lo contrario.

Después de varios días intentando seguir esta estrategia, lo único que conseguí fue desplazar mi tiempo libre hasta el punto de eliminarlo. Siempre había alguna responsabilidad adicional, alguna tarea pendiente o algo que podía adelantar.

Había convertido mi descanso en una recompensa que únicamente podía obtener después de terminar todas mis obligaciones.

El ocio no debería ser un privilegio condicionado a nuestra productividad. Las actividades recreativas también forman parte de nuestro bienestar y son importantes para desconectarnos de nuestras responsabilidades y reducir el agotamiento.

### Entender las variaciones en mi sueño

Durante varias semanas intenté encontrar un equilibrio entre mis responsabilidades, mis estudios, mi vida social y mi descanso. Resultó ser mucho más complicado de lo que esperaba.

También noté que mi promedio de sueño fluctuaba considerablemente. Había periodos en los que conseguía dormir lo suficiente y otros en los que mi descanso empeoraba de forma notable.

Para observar mejor los cambios recientes en mi rutina, decidí crear una nueva sección dentro del dashboard: **los últimos 8 días**.

Analizar únicamente el historial completo hacía que los cambios recientes fueran cada vez menos visibles. En cambio, utilizar un periodo más corto me permitía evaluar cómo estaban evolucionando mis hábitos.

Sin embargo, conocer las variaciones en mi promedio de sueño no era suficiente. Necesitaba responder una pregunta más interesante:

**¿Qué actividades cambiaron en mi rutina para que mi promedio de sueño también cambiara?**

Para ello, desarrollé una visualización que compara el tiempo promedio dedicado a cada actividad durante los últimos ocho días con el periodo anterior.

Por ejemplo, durante mi última semana de exámenes finales, registré un promedio de sueño de 7 horas y 49 minutos, lo que representó un aumento de 39 minutos respecto al periodo anterior.

![Variación en minutos del promedio diario dedicado a cada actividad respecto al periodo anterior.](/images/vivir-mas-lento/variaciones-actividades.png)

**Figura 4.** Cambios del promedio diario de tiempo dedicado a cada actividad respecto al periodo anterior. Elaboración propia.

La visualización permite observar qué actividades aumentaron y cuáles disminuyeron durante ese mismo periodo. En este caso, refleja cómo prioricé el descanso y el estudio por encima de otras actividades.

Esta herramienta resulta especialmente útil cuando mi promedio de sueño disminuye.

Normalmente, cuando dormimos poco, es fácil atribuirlo a la última actividad que realizamos antes de acostarnos. Sin embargo, esto puede llevarnos a ignorar todo lo que ocurrió durante el resto del día.

En varias ocasiones encontré que una disminución en mi promedio de sueño coincidía con tres cambios importantes: un aumento en mis responsabilidades universitarias, en mi vida social y en el tiempo dedicado a los trayectos.

Aunque estas comparaciones no demuestran por sí solas una relación causal, me permiten identificar cambios relevantes en mi rutina que difícilmente habría detectado de otra manera.

El dashboard dejó de ser únicamente una herramienta para visualizar cuánto tiempo dedicaba a cada actividad y se convirtió en una herramienta para entender cómo estaba viviendo.

## Conclusiones: vivir más lento

Durante gran parte de mi vida he crecido con la mentalidad de no ser mediocre, de hacer las cosas hoy y de evitar dejar pendientes para mañana. Siempre he considerado la disciplina y la responsabilidad como cualidades importantes.

Sin embargo, ahora que soy adulto, he comenzado a entender que no todas las responsabilidades caben dentro de un mismo día.

Veinticuatro horas pueden parecer muy pocas cuando tenemos que estudiar, trabajar, trasladarnos, comer, atender nuestras necesidades básicas, socializar y descansar.

Durante el desarrollo de este proyecto descubrí que mi problema no era exclusivamente la falta de tiempo, sino también la manera en la que intentaba administrarlo.

Constantemente buscaba terminar todas mis responsabilidades lo antes posible, incluso cuando hacerlo significaba sacrificar mi descanso. Irónicamente, en mi intento por aprovechar mejor el tiempo, estaba perjudicando mi bienestar.

Por eso, mi nuevo objetivo es algo que he decidido llamar **vivir más lento**.

No significa abandonar mis responsabilidades, ser menos disciplinado o dejar de perseguir mis objetivos. Significa distribuir mejor mis obligaciones a lo largo de la semana, respetar mis horas de sueño, proteger mi tiempo libre y aceptar que algunas cosas pueden esperar hasta mañana.

No todo lo que podemos hacer hoy necesita hacerse hoy.

Comencé este proyecto buscando una manera de aprovechar mejor mi tiempo, pero terminé cuestionando lo que realmente significa aprovecharlo.

Ahora no busco maximizar mi productividad ni llenar cada minuto del día con alguna actividad. Busco construir una rutina sostenible, en la que pueda cumplir con mis responsabilidades sin dejar de disfrutar mi vida.

Al final, no quiero encontrar la manera de hacer más cosas en menos tiempo.

**Quiero aprender a vivir mejor con el tiempo que tengo.**
