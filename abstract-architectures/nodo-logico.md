🌐 **Español** · [English](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/en/abstract-architectures/nodo-logico.md) · [Deutsch](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/de/abstract-architectures/nodo-logico.md)

# Patrón: Nodo lógico

> **En una frase:** muchas máquinas físicas, un solo árbol de trabajo con la misma ruta absoluta en todas, para que personas y agentes no tengan que saber en cuál están.

| | |
| --- | --- |
| **Problema** | Cada máquina guarda el trabajo en un sitio distinto. Las instrucciones de un agente valen en una y fallan en otra, hay tres copias del mismo repo y nadie sabe cuál es la buena, y dos agentes se pisan en la misma carpeta. |
| **Solución** | Un árbol único, declarado en la configuración del sistema e idéntico en cada máquina, que separa la fuente de verdad, lo canónico y lo efímero, con un contrato escrito que el agente encuentra en la raíz. |
| **Úsalo para** | Dos o más máquinas donde trabajan varios agentes de IA, solos o en paralelo, sobre los mismos repositorios. |
| **No lo uses para** | Compartir ficheros en caliente entre máquinas: el nodo lógico iguala las rutas, no sincroniza el contenido. |
| **Se mide por** | Rutas que solo existen en una máquina (deben ser cero), trabajo perdido al vaciar lo efímero (cero) y checkouts canónicos sucios (cero). |

## La idea

Un agente trabaja con rutas. Las lee en sus instrucciones, las escribe en sus scripts y las repite en cada orden. Si el mismo repositorio está en `~/gits/web` en el portátil y en `/srv/code/web` en el servidor, todo lo que el agente aprende en una máquina deja de valer en la otra.

El nodo lógico le da la vuelta: **la ruta es la identidad y la máquina es un detalle**. Todo el material de trabajo cuelga de una sola raíz, `/logical-node`, con el mismo árbol en todas partes. Una instrucción, un script o una nota escritos en una máquina valen en cualquiera.

La raíz no está bajo `/home` a propósito. El directorio personal cambia con el usuario y con el sistema; una ruta propia, no.

La segunda mitad de la idea es que **cada zona dice cuánto vale lo que hay dentro**. Hay una fuente de verdad que no se toca, una copia canónica que siempre está limpia y una zona de trabajo que se puede vaciar sin avisar. Con eso, el agente sabe dónde puede ensuciar sin preguntarlo.

El nodo lógico es solo la estructura. Los nombres los pone encima [Propósito sobre personalidad](proposito-sobre-personalidad.md): qué se llama cómo, qué se ve al llegar y qué va oculto. Si cambia el propósito, cambian los nombres y las zonas siguen siendo las mismas.

## Un ejemplo rápido

Tienes un portátil, una torre y un servidor. Dos agentes trabajan a la vez en el repo `tienda`:

1. El primero clona en `/logical-node/work/tienda--claude-pagos`. El segundo, en `/logical-node/work/tienda--claude-buscador`. Cada uno ensucia lo suyo.
2. Mientras tanto, `/logical-node/src/tienda` sigue limpio y en la rama principal: es donde miras tú, y donde mira cualquier otro agente que solo necesite leer.
3. El primero termina, integra los commits que el otro ya ha subido y empuja los suyos.
4. Al día siguiente, un agente en el servidor recibe la instrucción «lee `/logical-node/src/tienda/README.md`». La ruta es la misma, aunque la máquina sea otra.
5. Alguien vacía `work/`. No se pierde nada, porque nada vivía solo ahí.

## Cuándo aplicarlo (y cuándo no)

Aplícalo cuando el trabajo se reparta entre máquinas o entre agentes, y sobre todo cuando ocurran las dos cosas. Cuantos más agentes en paralelo, más vale la separación entre lo canónico y lo efímero.

**No** lo apliques si tienes una sola máquina y trabajas solo: te basta con una carpeta ordenada. Tampoco esperes de él lo que no da. No es un sistema de ficheros distribuido, ni un clúster, ni una copia de seguridad. Dos máquinas comparten la forma del árbol; el contenido viaja por git.

## Cómo funciona

```mermaid
flowchart LR
    D["📐 Declaración<br/><i>un módulo, en git</i>"] -->|"se aplica"| M1["💻 Portátil<br/>/logical-node"]
    D -->|"se aplica"| M2["🖥️ Torre<br/>/logical-node"]
    D -->|"se aplica"| M3["☁️ Servidor<br/>/logical-node"]
    P["🧑 Persona o 🤖 agente"] -->|"la misma ruta"| M1
    P -->|"la misma ruta"| M2
    P -->|"la misma ruta"| M3
```

### El árbol

Este es el árbol de un nodo con el propósito `logical`: razonar, construir y operar.

```
/logical-node/
├── AGENTS.md     el contrato: qué es cada carpeta y qué se puede hacer
├── src/          lo canónico: un checkout limpio por repo, src/<repo>
├── work/         lo efímero: <repo>--<agente>[-<tarea>]
├── .bare/        la verdad: repos bare
└── .archive/     lo retirado, de solo lectura
```

### Dos capas: la estructura y el propósito

La estructura fija las zonas. El propósito les pone nombre:

| Zona (la estructura) | Qué vale | En un nodo `logical` | En un nodo `winner` |
| --- | --- | --- | --- |
| **La verdad** | No se toca a mano. | `.bare/` | `.bare/` |
| **Lo canónico** | Siempre limpio. | `src/` | `strategies/` |
| **Lo efímero** | Se vacía sin avisar. | `work/` | `work/` |

El propósito puede añadir carpetas suyas, como `docs/` o `results/`, pero no cambia lo que vale cada zona. **Si un nombre o un nivel de la ruta choca con el propósito, manda el propósito.** Por eso la ruta no lleva la licencia, ni el cliente, ni el año: son datos del repo, no zonas, y viven en sus metadatos.

### Cuatro componentes

| Componente | Qué hace | Por qué |
| --- | --- | --- |
| **La ruta única** | La misma raíz absoluta en todas las máquinas, fuera del directorio personal. | Las instrucciones, los scripts y las notas de un agente valen en cualquier máquina sin traducirlos. |
| **La declaración** | El árbol lo crea la configuración del sistema, versionada en git. Nadie lo crea a mano. | Una máquina nueva nace con el árbol completo, y las que ya existen no se van separando. |
| **Las tres zonas** | Separan la verdad, lo canónico y lo efímero. En un nodo `logical` son `.bare/`, `src/` y `work/`. | El valor de un fichero se sabe por dónde está, y varios agentes trabajan a la vez sin pisarse. |
| **El contrato** | Un `AGENTS.md` en la raíz, el mismo fichero en todas las máquinas y también declarado. | El agente lo lee al llegar. Si una regla cambia, cambia en todas partes con un commit. |

### Las reglas del contrato

- **Lo canónico es sagrado.** En `src/` solo hay checkouts limpios de la rama principal. Ni experimentos ni worktrees.
- **Se trabaja en `work/`,** en una carpeta con el nombre del repo y el del agente. Se puede vaciar sin avisar: **nada que solo exista ahí es un resultado.**
- **Commitea pronto e integra.** Los commits de otros agentes se integran, no se pelean.
- **La licencia se verifica, nunca se adivina.** Se lee del fichero `LICENSE` del repo antes de copiar una línea. Si no se puede leer, se pregunta. Para verlas todas de un vistazo, genera un índice a partir de esos ficheros; no lo escribas a mano.
- **Se archiva, no se borra.** Un repo muerto sale de lo canónico, conserva su bare y deja escrito qué era, cuándo se retiró y por qué.

## Cómo implementarlo

1. **Elige la raíz** y no la cambies: corta, absoluta, fuera de `/home` y con el nombre del propósito, no el tuyo.
2. **Declárala.** En NixOS bastan unas reglas de `systemd.tmpfiles` en un módulo común a todas las máquinas:

   ```nix
   systemd.tmpfiles.rules = map (d: "d /logical-node${d} 0755 logical users -") [
     ""
     "/.bare"
     "/src"
     "/.archive"
     "/work"
   ] ++ [
     "L+ /logical-node/AGENTS.md - - - - ${./AGENTS.md}"
   ];
   ```

   Sin NixOS, cualquier herramienta que aplique el mismo estado en todas las máquinas sirve igual.
3. **Escribe el contrato** en `AGENTS.md`: el árbol, las reglas y nada más. Que quepa en una pantalla.
4. **Migra por partes.** Primero lo canónico, repo a repo. Deja un enlace simbólico desde la ruta antigua y quítalo cuando nadie lo use.
5. **Pon la copia de seguridad aparte.** Que empuje instantáneas de los repos hacia fuera. No pongas el árbol de trabajo encima de un montaje remoto.

## Riesgos y salvaguardas

| Riesgo | Qué pasa | Salvaguarda |
| --- | --- | --- |
| **Creer que sincroniza** | Buscas en el servidor un fichero que solo está en el portátil. | El contrato lo dice: lo que no se ha empujado a git no existe para las demás. |
| **Trabajo que vive en lo efímero** | Alguien vacía `work/` y se lleva dos días sin commitear. | Commitear y empujar pronto. Antes de vaciar, comprobar que no quede nada sin subir. |
| **Un agente ensucia lo canónico** | Los demás leen un estado a medias creyendo que es el bueno. | La regla en el contrato y una comprobación que avise de los checkouts sucios. |
| **`work/` crece sin fin** | Cada tarea deja un clon y nadie los retira. | Vaciarlo es parte del diseño: hazlo de forma periódica. |
| **Un montaje remoto debajo** | Un corte de red deja procesos colgados o corrompe la base de objetos de git. | El árbol, siempre en disco local. Lo remoto se copia, no se monta. |
| **La raíz como punto único** | Un error en la declaración llega a todas las máquinas. | Aplicarla máquina a máquina, empezando por la menos crítica. |
| **Dos repos con el mismo nombre** | En un árbol plano no caben los dos. | Renombrar uno por lo que hace. De dónde viene lo sigue diciendo su remoto de git. |

## La tensión de fondo

Igualar las máquinas cuesta algo: renuncias a que cada una esté organizada a su manera. A cambio, dejas de pensar en ellas. El nodo lógico no esconde que hay varias, porque el contenido sigue viajando por git y conviene saberlo. Lo que quita es la parte que no aportaba nada: recordar dónde está cada cosa en cada sitio.

Sacar la licencia de la ruta también cuesta: ya no ves el permiso antes de abrir el repo. A cambio, las rutas son cortas y no se mueven si un repo cambia de licencia. Es el precio de que mande el propósito, y lo paga la regla de leer el `LICENSE` antes de copiar.

## Ver también

- [Propósito sobre personalidad](proposito-sobre-personalidad.md): la capa de encima. Pone nombre al usuario, a la máquina y a las zonas de este árbol, y decide qué va oculto.
- [Secretario de guerra](secretario-de-guerra.md): el nodo lógico dice dónde trabaja el agente; los niveles, hasta dónde llega.
- [Seguimiento de costes](seguimiento-de-costes.md): con varios agentes sobre los mismos repos, cada commit dice cuál lo escribió y cuánto costó.

---

© 2026 Silvio Macías Sánchez. Todos los derechos reservados. Libre para investigación y docencia sin ánimo de lucro, citando al autor; para uso comercial, escríbeme a silvio.macias.sanchez@abstract.bike o info@abstractarchitectures.ltd. Ver [COPYRIGHT.md](../COPYRIGHT.md).
