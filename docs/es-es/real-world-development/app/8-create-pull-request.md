---
title: "Lección 8 - Crea y fusiona el PR de la funcionalidad"
description: "Revisa en conjunto el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas; después, crea un PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones, la habilidad actualizada, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlo todo junto y abrir un pull request. Fusionaste por tu cuenta el PR de las valoraciones con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las actualizaciones de instrucciones, la habilidad y el agente de QA en varios PR. Para agilizar el taller, has mantenido todo el flujo de filtrado y calidad en una sesión y una rama, y lo incluirás en este PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionarás el PR completo de la funcionalidad y las evidencias de verificación.
- autorizarás Agent Merge solo después de la revisión y confirmarás que el PR se ha fusionado.

## Escenario

Durante el flujo de trabajo de filtrado, has usado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere automatizar el trabajo restante del PR y mantener la autorización de fusión bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar un pull request en la aplicación GitHub Copilot. Al activarlo, la sesión lee el pull request y resuelve los bloqueos: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y vuelve a basar los cambios cuando sea necesario. Después, fusiona el pull request en cuanto GitHub lo permite. Se ejecuta en segundo plano, sigue funcionando después de reiniciar la aplicación y se desactiva cuando el pull request se ha fusionado.

Hasta ahora has seleccionado personalmente **Merge pull request**. Agent Merge puede encargarse de esa responsabilidad, pero su capacidad para editar código y fusionar sigue necesitando tu autorización explícita. Revisa las acciones permitidas y el trabajo antes de conceder permiso para fusionar.

## Usa Agent Merge para gestionar el PR

Ya has creado y revisado el código. Ahora deja que Agent Merge gestione el proceso del PR.

1. Usa el selector de agentes para seleccionar **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción del menú desplegable no lo inicia por sí solo.

Se iniciará el proceso de Agent Merge. El agente:

- creará el pull request con un título y una descripción.
- si has iniciado la sesión desde una incidencia, la mencionará en el cuerpo de la descripción.
- volverá a basar los cambios o resolverá posibles conflictos de fusión con la rama de destino.
- supervisará CI para asegurarse de que se superen todas las comprobaciones.
- supervisará el PR para detectar comentarios de otros desarrolladores o de la revisión de código de Copilot, y realizará cambios para responder a ellos.
- puede fusionar automáticamente el PR cuando todo se haya completado correctamente.

Vamos a permitir que Agent Merge fusione el PR cuando todo esté listo.

5. Revisa el diff del PR y las evidencias de verificación antes de conceder permiso para fusionar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que **Merge pull request** está marcado.
8. Pide explícitamente al agente que fusione:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el progreso y resuelve los bloqueos que indique. Antes de continuar, confirma que el estado del PR es **Merged**. Tener habilitado el permiso de fusión o un agente en ejecución no confirma que la fusión haya terminado.

> [!IMPORTANT]
> Agent Merge no omite las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación y, ahora, gestión del pull request. En esta lección:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionaste el PR completo de la funcionalidad y las evidencias de verificación.
- autorizaste Agent Merge después de la revisión y confirmaste que el PR se había fusionado.

A continuación, [usarás un lienzo existente y crearás uno de clasificación][next-lesson] para explorar una forma más completa de examinar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y pull requests con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
