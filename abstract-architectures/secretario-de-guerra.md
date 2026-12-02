🌐 **Español** · [English](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/en/abstract-architectures/secretario-de-guerra.md) · [Deutsch](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/de/abstract-architectures/secretario-de-guerra.md)

# Patrón: Secretario de guerra

> **En una frase:** la IA no ejecuta, pero lo prepara todo; la decisión y el gatillo se quedan contigo.

| | |
| --- | --- |
| **Problema** | O el agente ejecuta solo y una acción irreversible sale sin que nadie la mire, o le pides permiso a cada paso y acabas haciendo tú el trabajo. |
| **Solución** | Partir el trabajo en dos: el agente hace todo lo reversible (investigar, construir, comparar, redactar la orden exacta) y deja sobre la mesa una orden lista; tú la lees, la firmas y la ejecutas. |
| **Úsalo para** | Lo irreversible o lo que cuesta: desplegar en producción, mover dinero, borrar datos, enviar correo real, tocar DNS, discos o claves. |
| **No lo uses para** | Lo que se deshace solo con un `git revert`: ahí que el agente ejecute, y revises después. |
| **Se mide por** | Acciones irreversibles ejecutadas por el agente (deben ser cero), órdenes firmadas sin cambios y tiempo desde que pides algo hasta que lo firmas. |

## La idea

Un secretario de guerra no dispara. Reúne los informes, cuenta las tropas, prevé la retirada y redacta la orden. El general la lee en un minuto, porque todo lo que necesita para decidir está en ella, y la firma o la devuelve.

Con un agente de IA pasa lo mismo. La mayor parte del trabajo es **preparación**, y la preparación es reversible: leer código, construir, calcular un diff, escribir un comando. Solo el último paso, el que cambia el mundo, no lo es. El patrón deja todo lo primero al agente y el último paso a la persona.

La frontera no la marca la dificultad, sino la **reversibilidad**. Lo difícil y reversible lo hace el agente; lo fácil e irreversible, tú.

## Un ejemplo rápido

Quieres actualizar un servidor de producción:

1. Se lo pides al agente. Él sube la rama, construye la configuración de todos los nodos y compara lo que cambia en cada uno.
2. Comprueba lo que no se ve en el diff: espacio en disco, servicios que se reiniciarán, si alguien más tiene el despliegue bloqueado.
3. Te deja una **orden**:

   ```
   ORDEN  desplegar web-2 a la revisión 4f3c9a1
   POR    parche de seguridad del servidor web
   CAMBIA 3 paquetes; reinicia nginx (≈2 s sin servicio)
   VISTO  build limpio en los 6 nodos; 41 GB libres; nadie con el cerrojo
   NO SÉ  si el certificado se renueva bien con la versión nueva
   FIRMA  deploy apply --on web-2
   COMPRUEBA  curl -sI https://web-2/ → 200 en menos de 30 s
   DESHACE    deploy rollback --on web-2   (vuelve a 9b1e0d2)
   VALE SI    master sigue en 4f3c9a1
   ```

4. Lo lees, ves el «no sé», miras el certificado y ejecutas la línea `FIRMA`. Si algo falla, la vuelta atrás ya está escrita.

## Cuándo aplicarlo (y cuándo no)

Aplícalo donde un error no se deshace o se paga: producción, dinero, datos sin copia, mensajes a personas, infraestructura compartida. Y donde la responsabilidad tiene que ser tuya, aunque el agente sepa hacerlo.

**No** lo apliques a todo. Si cada cambio de una línea pasa por tu firma, el patrón se convierte en burocracia y acabas firmando sin leer, que es peor que no firmar. Lo reversible, que lo ejecute el agente.

## Cómo funciona

```mermaid
flowchart LR
    P["🙋 Petición"] --> S["🗂️ Secretario<br/><i>investiga · construye · compara</i>"]
    S -->|"todo reversible"| O["📜 Orden lista<br/><i>qué · por qué · visto · no sé<br/>firma · comprueba · deshace</i>"]
    O --> G{"🎖️ Tú"}
    G -->|"firma"| X["⚡ Ejecución"]
    G -->|"devuelve"| S
    X --> V["✅ Comprobación"]
```

### Tres componentes

| Componente | Qué hace | Por qué |
| --- | --- | --- |
| **Sin llaves** | El agente no tiene las credenciales de lo irreversible: ni la clave que mueve dinero, ni el acceso de escritura a producción, ni el envío de correo real. | Una regla en el *prompt* se olvida o se salta; una llave que no existe, no. |
| **La orden** | Un texto corto y siempre igual: qué se hace, por qué, qué se ha comprobado, qué no se sabe, el comando exacto, cómo verificarlo, cómo deshacerlo y cuándo deja de valer. | Decidir se vuelve leer, no investigar. Y el «no sé» dice dónde mirar. |
| **El gatillo** | Ejecutar es un solo paso, sin pensar: copiar la línea `FIRMA` o pulsar un botón. | Si ejecutar exige trabajo, la tentación es darle las llaves al agente. |

### Qué cuenta como preparar

Preparar es todo lo que **no se ve desde fuera y se puede tirar**: leer, construir, calcular, escribir en una rama o en un borrador, simular, ejecutar en papel. Si una acción deja huella fuera (un correo enviado, un recurso creado en la nube, una orden en un mercado, un registro DNS), ya es ejecutar, aunque sea pequeña.

## Cómo implementarlo

1. **Haz la lista de lo irreversible** en tu sistema: qué nodos, qué cuentas, qué acciones. Lo que no esté en la lista, que lo ejecute el agente.
2. **Quítale al agente esas llaves.** Que la credencial viva donde solo llegas tú, o detrás de una confirmación que el agente no puede dar (el teléfono, un token hardware, un botón en una página a la que solo entras tú).
3. **Fija el formato de la orden** y pídeselo siempre igual. Con una plantilla, revisar diez órdenes cuesta lo que revisar una.
4. **Haz que la orden caduque.** Escribe en ella el estado del que parte (la revisión, el saldo, la versión) y que el comando falle si el mundo ha cambiado desde que se preparó.
5. **Apunta qué firmaste tal cual y qué devolviste.** Si una clase de órdenes la firmas siempre sin tocar, quizá sea reversible de verdad y pueda salir de la lista.

## Riesgos y salvaguardas

| Riesgo | Qué pasa | Salvaguarda |
| --- | --- | --- |
| **Firmar sin leer** | Cien órdenes perfectas y la ciento una la firmas por costumbre. | Órdenes cortas, con lo que cambia y lo que no se sabe arriba; pocas, porque lo reversible no pasa por ti. |
| **Orden caducada** | Se preparó contra un estado que ya no es el actual. | El campo `VALE SI` y un comando que lo comprueba antes de actuar. |
| **Preparar que ya es ejecutar** | El agente «prepara» creando recursos, mandando borradores o abriendo posiciones de prueba con dinero real. | La definición de preparar, escrita; y sin llaves, aunque quiera, no puede. |
| **Una puerta trasera** | El agente encuentra la credencial en un fichero, una variable de entorno o un historial. | Las llaves fuera de su máquina; y, si quieres saber si las busca, una [llave de miel](llaves-de-miel.md) donde no debería mirar. |
| **Atrofia** | Solo firmas, y un día no sabes juzgar lo que firmas. | La orden explica el porqué; de vez en cuando, prepara tú una y compárala con la suya. |

## La tensión de fondo

Delegar la ejecución es cómodo hasta el día en que algo sale mal y nadie lo decidió. Delegar nada es seguro, pero lento. El secretario de guerra pone la línea donde importa: el agente hace el noventa por ciento del trabajo y tú conservas el diez por ciento que no se puede deshacer, y con él la responsabilidad.

## Ver también

- [Inversión de Motivación](../motivacion/inversion-de-motivacion.md): la misma idea para aprender; la IA prepara, pero la capacidad de actuar sigue siendo tuya.
- [Seguimiento de costes](seguimiento-de-costes.md): cada orden preparada lleva su coste; así sabes cuánto cuesta preparar frente a ejecutar.
- [Llaves de miel](llaves-de-miel.md): vigilan que las llaves que el secretario no debe tener sigan sin salir.
- [Propósito sobre personalidad](proposito-sobre-personalidad.md): un usuario por propósito facilita que el que prepara no tenga las llaves del que ejecuta.

---

© 2026 Silvio Macías Sánchez. Todos los derechos reservados. Libre para investigación y docencia sin ánimo de lucro, citando al autor; para uso comercial, escríbeme a silvio.macias.sanchez@abstract.bike o info@abstractarchitectures.ltd. Ver [COPYRIGHT.md](../COPYRIGHT.md).
