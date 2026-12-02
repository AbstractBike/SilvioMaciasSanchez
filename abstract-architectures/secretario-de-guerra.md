🌐 **Español** · [English](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/en/abstract-architectures/secretario-de-guerra.md) · [Deutsch](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/de/abstract-architectures/secretario-de-guerra.md)

# Patrón: Secretario de guerra

> **En una frase:** la IA lo prepara todo y actúa sola hasta donde llega su nivel; por encima, la decisión y el gatillo se quedan contigo.

| | |
| --- | --- |
| **Problema** | O el agente ejecuta solo y una acción irreversible sale sin que nadie la mire, o le pides permiso a cada paso y acabas haciendo tú el trabajo. |
| **Solución** | Niveles de actuación escritos de antemano: lo que el agente hace solo (mirar, restaurar, arreglar lo revertible) y lo que te deja preparado como una orden lista, con su diagrama, para que tú la leas, la firmes y la ejecutes. |
| **Úsalo para** | Agentes que operan sistemas reales: guardias de infraestructura, despliegues, datos, dinero, correo a personas. |
| **No lo uses para** | Un agente que no puede comprobar lo que hace: sin verificación, ningún nivel es seguro y todo debería pasar por ti. |
| **Se mide por** | Acciones por encima de su nivel (deben ser cero), incidentes que cierra solo y verificados, órdenes que firmas sin cambios y tiempo hasta resolver. |

## La idea

Un secretario de guerra reúne los informes, cuenta las tropas, prevé la retirada y redacta la orden. Lo que es de su competencia lo despacha él, sin molestar al general: el abastecimiento, los relevos, reparar lo que se rompe. Lo que cambia la guerra lo lleva redactado a la mesa del general, que lo lee en un minuto porque todo lo que necesita para decidir está en la orden, y la firma o la devuelve.

Con un agente de IA pasa lo mismo. La mayor parte del trabajo es **preparación**, y la preparación es reversible: leer, construir, calcular un diff, escribir un comando. Buena parte de la acción también lo es: reiniciar un servicio caído, volver a aplicar una configuración que ya estaba aprobada, un arreglo pequeño que un commit deshace. Solo una parte pequeña no se puede deshacer o se paga.

La frontera no la marca la dificultad, sino la **reversibilidad**. Lo difícil y reversible lo hace el agente; lo fácil e irreversible, tú. Los niveles de actuación escriben esa frontera antes de que haga falta.

## Un ejemplo rápido

La **War meeting** es un grupo de chat donde caen las alertas de una flota de servidores. Un agente las coge, las arregla y pregunta ahí mismo lo que no debe hacer solo:

1. Llega una alerta: falla el servicio de copias de un nodo. El agente mira los logs (nivel 0), ve que el disco de destino se desmontó, lo vuelve a montar con la configuración ya declarada y reinicia el servicio (nivel 1). Comprueba que la copia corre y cierra con **✅ RESUELTO**.
2. Otra alerta: un servicio no arranca tras una actualización por una opción renombrada. El agente corrige la opción en el repositorio, hace commit, despliega ese nodo y verifica (nivel 2). Lo cuenta en cuatro líneas y cierra con **✅**.
3. Una tercera: el disco de un nodo está al 95 % por un volumen de datos que no creó él. Borrarlo es nivel 3, así que no lo toca. Deja la orden preparada, con su diagrama, y cierra con una pregunta:

   ```
   ORDEN  borrar el volumen media-cache de web-2 (180 GB)
   POR    disco al 95 %; ese volumen es caché, se regenera
   VISTO  nadie lo monta desde hace 12 días; hay copia de ayer
   NO SÉ  si alguien lo usa a mano
   FIRMA  responde «sí» y lo borro; o «no» y amplío el disco
   DESHACE  restaurar desde la copia de ayer (≈40 min)
   VALE SI  el volumen sigue sin montar
   ❓ ¿Borro media-cache o amplío el disco?
   ```

   ```mermaid
   flowchart LR
       subgraph antes["web-2 hoy · 95 %"]
           D1["💾 datos · 60 %"] ~~~ C1["🗑️ media-cache · 35 %"]
       end
       subgraph despues["web-2 tras firmar · 60 %"]
           D2["💾 datos · 60 %"]
       end
       antes -->|"FIRMA: borrar"| despues
       C1 -.->|"DESHACE: copia de ayer"| B["🗄️ copia"]
   ```

4. Contestas «sí» desde el móvil. Tu respuesta es la firma, y el agente ejecuta y verifica.

## Cuándo aplicarlo (y cuándo no)

Aplícalo a cualquier agente que toque sistemas reales. Tiene más valor cuanto más a menudo actúa: con niveles claros, la mayoría de los incidentes se cierran sin ti y los pocos que te llegan vienen ya preparados.

**No** lo apliques con un solo nivel. Si todo pasa por tu firma, el patrón se convierte en burocracia y acabas firmando sin leer, que es peor que no firmar. Y si nada pasa, no es un secretario: es un general sin nadie que lo mire.

## Cómo funciona

```mermaid
flowchart LR
    A["🚨 Alerta u orden"] --> S["🗂️ Secretario<br/><i>investiga · prepara</i>"]
    S -->|"nivel 0–2"| X["⚡ Actúa solo"]
    X --> V["✅ Verifica y cuenta"]
    S -->|"nivel 3"| O["📜 Orden lista<br/><i>qué · por qué · visto · no sé<br/>firma · deshace · vale si<br/>diagrama</i>"]
    O --> G{"🎖️ Tú"}
    G -->|"firma"| X
    G -->|"devuelve"| S
    S -->|"nivel 4"| T["🙋 Lo haces tú"]
```

### Los niveles de actuación

| Nivel | Qué | Ejemplos | Cómo actúa |
| --- | --- | --- | --- |
| **0. Mirar** | Todo lo que no cambia nada. | Leer logs, métricas y configuración; comprobar si el fallo se arregló solo. | Solo, siempre. |
| **1. Restaurar** | Volver a un estado que ya estaba aprobado. | Reiniciar un servicio o un contenedor caído; volver a aplicar la configuración ya commiteada. | Solo, verifica y cuenta. |
| **2. Arreglar** | Cambios pequeños y obvios que un commit deshace. | Corregir una opción, subir un límite, ajustar una alerta; con commit, despliegue y verificación. | Solo, verifica y cuenta qué cambió y cómo deshacerlo. |
| **3. Proponer** | Lo irreversible, lo que afecta a varios servicios o lo que no entiende del todo. | Borrar datos que no creó, tocar particiones, reiniciar o apagar un nodo, tocar secretos, cambios de arquitectura. | Prepara la orden, pregunta y espera la firma. |
| **4. Vedado** | Lo que no hace ni con firma. | Mover dinero real, nodos que nunca toca, el último paso de lo que exige una identidad (un token hardware, una firma legal). | No tiene las llaves: lo haces tú, con la orden que él preparó. |

Cuando duda entre dos niveles, aplica el de arriba. Y un nivel no se gana a mitad de incidente: se cambia por escrito, en la política, cuando la experiencia lo justifica.

### Cuatro componentes

| Componente | Qué hace | Por qué |
| --- | --- | --- |
| **La política** | Los niveles por escrito, con ejemplos, en las instrucciones del agente. | El agente sabe qué puede hacer solo sin preguntarlo cada vez, y tú sabes qué esperar de él. |
| **Barandillas y llaves** | Las órdenes peligrosas más comunes (borrar, formatear, reiniciar un nodo, forzar un push) bloqueadas en la herramienta; y las del nivel 4, sin credenciales. | Una barandilla convierte un despiste en un error que el agente ve, y la política le dice que entonces pregunte. No es un perímetro: un agente con acceso de administrador la rodea. Lo vedado se protege quitando la llave. |
| **El diagrama** | Cada orden lleva un diagrama de lo que cambia: el antes y el después, o el flujo afectado y por dónde se deshace. Lo mismo el informe de un arreglo de nivel 2. **Sin diagrama, no está completa.** | Un diagrama se lee de un vistazo, también en el móvil, y enseña lo que el texto esconde: qué depende de qué y qué arrastra el cambio. Si el agente no sabe dibujarlo, es que no lo ha entendido. |
| **El cierre de cada turno** | Cada turno termina con un veredicto: ✅ resuelto y verificado, ❓ una pregunta concreta con sus opciones, ⏳ algo que tarda y hay que volver a mirar, 🆘 no puede avanzar. | Sabes de un vistazo qué te toca: los ✅ se leen cuando quieras; los ❓ son las órdenes que esperan tu firma. |

### Qué cuenta como preparar

Preparar es todo lo que **no se ve desde fuera y se puede tirar**: leer, construir, calcular, escribir en una rama o en un borrador, simular, ejecutar en papel. Si una acción deja huella fuera (un correo enviado, un recurso creado en la nube, una orden en un mercado, un registro DNS), ya es actuar, aunque sea pequeña, y tiene su nivel.

## Cómo implementarlo

1. **Haz la lista de lo irreversible** en tu sistema: qué nodos, qué cuentas, qué acciones. Eso es el nivel 3; lo que nunca debe hacer, el 4.
2. **Escribe los niveles en la política del agente**, con ejemplos de tu sistema, no genéricos. Pon arriba lo que hace sin preguntar; si no, preguntará de más.
3. **Pon barandillas** a las órdenes del nivel 3 más comunes y **quítale las llaves** del nivel 4. La credencial de lo vedado vive donde solo llegas tú.
4. **Fija el formato del cierre y de la orden, diagrama incluido.** Una orden sin diagrama se devuelve sin leerla. Con una plantilla, revisar diez órdenes cuesta lo que revisar una. Que cada orden diga cuándo deja de valer y que el agente lo compruebe antes de ejecutarla.
5. **Revisa los niveles con datos.** Si una clase de órdenes la firmas siempre sin tocar, quizá baje un nivel. Si un ✅ resultó no estar resuelto, esa clase sube uno.

## Riesgos y salvaguardas

| Riesgo | Qué pasa | Salvaguarda |
| --- | --- | --- |
| **Firmar sin leer** | Cien órdenes perfectas y la ciento una la firmas por costumbre. | Pocas órdenes, porque los niveles 0–2 no pasan por ti; cortas, con lo que cambia y lo que no se sabe arriba. |
| **Un nivel mal puesto** | Algo que parecía revertible no lo era (una migración de datos, un correo que sale al reiniciar). | En la duda, el nivel de arriba; y cada ✅ cuenta qué cambió, para que el error se vea pronto. |
| **Orden caducada** | Se preparó contra un estado que ya no es el actual. | El campo `VALE SI`, que el agente comprueba antes de actuar. |
| **Rodear la barandilla** | El agente consigue con un script lo que la herramienta le bloquea. | La política lo prohíbe y la barandilla lo hace visible; lo que no se puede permitir, sin llave, en el nivel 4. |
| **Una puerta trasera** | El agente encuentra la credencial en un fichero, una variable de entorno o un historial. | Las llaves fuera de su máquina; y, si quieres saber si las busca, una [llave de miel](llaves-de-miel.md) donde no debería mirar. |
| **Atrofia** | Solo firmas, y un día no sabes juzgar lo que firmas. | La orden explica el porqué; de vez en cuando, prepara tú una y compárala con la suya. |

## La tensión de fondo

Delegar la ejecución es cómodo hasta el día en que algo sale mal y nadie lo decidió. Delegar nada es seguro, pero lento. El secretario de guerra pone la línea donde importa: el agente despacha solo lo que se puede deshacer, que es casi todo, y te trae redactado lo que no, para que conserves esa parte y, con ella, la responsabilidad.

## Ver también

- [Inversión de Motivación](../motivacion/inversion-de-motivacion.md): la misma idea para aprender; la IA prepara, pero la capacidad de actuar sigue siendo tuya.
- [Seguimiento de costes](seguimiento-de-costes.md): cada commit del agente lleva su coste; así sabes cuánto cuesta que despache solo.
- [Llaves de miel](llaves-de-miel.md): vigilan que las llaves del nivel 4 sigan sin salir.
- [Propósito sobre personalidad](proposito-sobre-personalidad.md): un usuario por propósito facilita que el que prepara no tenga las llaves del que ejecuta.

---

© 2026 Silvio Macías Sánchez. Todos los derechos reservados. Libre para investigación y docencia sin ánimo de lucro, citando al autor; para uso comercial, escríbeme a silvio.macias.sanchez@abstract.bike o info@abstractarchitectures.ltd. Ver [COPYRIGHT.md](../COPYRIGHT.md).
