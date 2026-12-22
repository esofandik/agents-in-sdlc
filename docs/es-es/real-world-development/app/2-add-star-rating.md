---
title: "Lección 2 - Añade valoraciones con estrellas: una mejora rápida"
description: "Inicia tu primera sesión de agente en la aplicación GitHub Copilot, haz un pequeño cambio en las tarjetas de juegos y fusiónalo como tu primer pull request."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Ya has recorrido el espacio de trabajo y probado un chat rápido. Ahora iniciarás una **sesión de agente** y harás tu primer cambio en el proyecto. Será pequeño: los juegos ya tienen una valoración con estrellas en sus datos, pero aún no se muestra en las tarjetas de la página principal. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primer pull request.

En esta lección:

- iniciarás una sesión de agente y aprenderás cómo se estructura.
- pedirás al agente que haga un cambio pequeño y acotado en el proyecto.
- revisarás el cambio en la vista de diff del espacio de trabajo.
- ejecutarás la aplicación localmente para confirmar el cambio en el navegador.
- abrirás y fusionarás tu primer pull request.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas, que ya aparece en la página de detalles. Sin embargo, las tarjetas de la página principal solo muestran el título, la categoría, el editor y la descripción. Como ejercicio inicial, pedirás al agente que muestre en cada tarjeta la valoración existente. Es un cambio pequeño y autónomo, perfecto para tu primera sesión.

## Anatomía de una sesión

Una **sesión** es una conversación con un agente que se ejecuta en su propio espacio de trabajo aislado. Cada sesión tiene un **worktree y una rama de Git propios**, lo que permite ejecutar varias sesiones a la vez —por ejemplo, una para añadir una funcionalidad y otra para corregir un error— sin que sus cambios entren en conflicto. Las sesiones aparecen en la barra lateral, agrupadas por repositorio. Selecciona una para cambiar a ella.

Dentro de una sesión verás tres elementos: la **conversación** con el agente, la **actividad de las herramientas** mientras explora y edita archivos, y la lista de **archivos modificados** con sus diffs.

## Inicia una sesión y solicita el cambio

Iniciemos una sesión para explorar el proyecto e implementar la funcionalidad. Durante la [configuración de la aplicación][prior-lesson], añadiste el proyecto desde su repositorio de GitHub. Crearemos una sesión para ese repositorio y solicitaremos el cambio.

1. Vuelve a la aplicación GitHub Copilot o ábrela.
2. Selecciona **+** en la parte superior de la barra lateral para iniciar una sesión.
3. Selecciona `tailspin-toys` como repositorio.
4. Debajo del cuadro del prompt, elige un **new working tree** y el modo **Interactive**. Usa el siguiente prompt para solicitar el cambio:

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. Pulsa <kbd>Enter</kbd> para enviar el prompt a Copilot.

La aplicación Copilot empieza por crear un worktree nuevo, una copia aislada del proyecto. Después, explora el proyecto y localiza los archivos que debe actualizar para añadir la funcionalidad. A continuación, crea el código necesario. ¡Ya has añadido una función con la aplicación Copilot!

## Revisa el diff

Todos los cambios generados por IA deben revisarse antes de fusionarlos, aunque sean pequeños. Revisa los cambios aquí mismo, en la aplicación Copilot.

1. En la esquina superior derecha de la aplicación, selecciona **Toggle review panel**. En el panel que se abre, selecciona **Changes** para ver los archivos modificados y sus diffs.

    ![Barra de herramientas superior de la aplicación GitHub Copilot, con una flecha que señala el botón Toggle review panel a la derecha de Create PR](../../../_images/app-2-review-panel.png)

2. Deberías ver código añadido a `GameCard.astro`, el archivo principal que se usa para mostrar los detalles de los juegos. Debería parecerse a este bloque pequeño, que muestra la valoración si existe y, si `starRating` es `null`, muestra `No rating yet`:

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Como Copilot, al igual que todas las herramientas de IA generativa, es probabilístico y no determinista, el código exacto puede variar. Debería ser parecido.

## Comprueba los cambios

Revisa los resultados de las comprobaciones automatizadas del agente antes de abrir un navegador. Confirma que las pruebas cubren tanto un valor numérico de `starRating` como la alternativa para `null`. Un requisito previo ausente o una comprobación omitida no cuentan como superados; revisa cualquier solicitud de instalación antes de aprobarla.

No basta con leer el código y dar por hecho que funciona. Pide a Copilot que abra el sitio web para poder examinar la interfaz actualizada. Para ello, pídele que inicie el sitio y lo abra en un lienzo del navegador.

> [!TIP]
> Un lienzo es un widget interactivo disponible dentro de la aplicación Copilot. Más adelante explorarás lienzos personalizados e incluso crearás uno, pero ahora usarás el lienzo de navegador integrado.

1. Usa el siguiente prompt para pedir a Copilot que inicie la aplicación y abra la página en el lienzo del navegador:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. En unos instantes, se iniciará la aplicación y se abrirá una ventana del navegador dentro de la aplicación Copilot.
3. Confirma que las tarjetas de los juegos con valoración muestran su puntuación sobre cinco.
4. Cuando termines, pide a Copilot que detenga el servidor de desarrollo de la sesión y cierre el lienzo del navegador:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Abre y fusiona tu primer pull request

Ya has creado la funcionalidad. Ahora abre un pull request (PR) para fusionar el nuevo código en el código existente.

1. Selecciona **Create PR** en la esquina superior derecha.
2. Si se te solicita, selecciona **Sign in with your browser** y sigue las instrucciones para autenticarte.
3. Si Copilot indica que la política del repositorio exige vincular una incidencia antes de crear el PR, confirma que debe seguir ese proceso.
4. Copilot empezará a crear el PR.
5. Selecciona la burbuja **PR** justo encima del chat para abrir el PR en el panel de revisión. Puedes revisarlo allí.
6. Cuando esté listo, selecciona **Ready to merge**.
7. En el cuadro de diálogo, selecciona **Merge pull request** para fusionar el pull request.

## Resumen y siguientes pasos

¡Enhorabuena! Has publicado tu primer cambio con la aplicación GitHub Copilot. En concreto:

- iniciaste una sesión de agente y aprendiste cómo se estructuran las sesiones.
- pediste al agente que hiciera un cambio pequeño y acotado en las tarjetas de juegos.
- revisaste el cambio en la vista de diff del espacio de trabajo.
- ejecutaste la aplicación localmente para confirmar la valoración con estrellas en el navegador.
- abriste el PR 1, revisaste sus comprobaciones y lo fusionaste explícitamente.

A continuación, [partirás de la incidencia de filtrado y usarás los modos Plan y Autopilot][next-lesson] para desarrollar una funcionalidad mayor.

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Gestionar incidencias y pull requests con la aplicación GitHub Copilot][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#instala-y-configura-la-aplicacion-github-copilot
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
