---
title: "Lição 8 - Criar e fazer merge do PR da funcionalidade"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes em conjunto; depois crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora é hora de revisar tudo em conjunto e abrir um pull request. Você fez o merge do pull request (PR) de avaliação por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos a funcionalidade, as atualizações das instruções, a atualização da skill e o agente de QA em alguns PRs separados. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma sessão e branch, e incluiremos todo o trabalho neste PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- inspecionar todo o PR da funcionalidade e as evidências de verificação;
- autorizar o Agent Merge somente depois da revisão e confirmar que o PR foi integrado.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização do merge sob o controle de quem desenvolve.

## Conhecer o Agent Merge

O **Agent Merge** automatiza o trabalho restante para integrar um pull request no aplicativo GitHub Copilot. Quando você o habilita, a sessão do aplicativo lê seu pull request e resolve o que estiver bloqueando a integração — corrige verificações de integração contínua (CI) com falha, responde aos comentários da revisão e atualiza a base quando necessário — e faz o merge assim que o GitHub permitir. Ele funciona em segundo plano, continua após reinicializações do aplicativo e é desativado quando o pull request é integrado.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade, mas ainda exige sua autorização explícita para editar código e fazer merge. Revise as ações permitidas e o trabalho antes de conceder permissão para fazer merge.

## Usar o Agent Merge para gerenciar o PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo do PR.

1. Use o seletor de agente para escolher **Default agent**.
2. Selecione a seta ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Escolher a opção no menu suspenso, por si só, não inicia o processo.

O processo do Agent Merge começará. Ele:

- criará o pull request com título e descrição;
- se a sessão tiver começado a partir de uma issue, fará referência à issue correspondente no corpo da descrição;
- fará rebase quando necessário ou resolverá possíveis conflitos de merge com a branch de destino;
- acompanhará o processo de CI para garantir que todas as verificações sejam aprovadas;
- monitorará o PR em busca de comentários de outras pessoas desenvolvedoras ou da revisão de código do Copilot e fará atualizações para resolvê-los;
- poderá fazer merge do PR automaticamente quando tudo for aprovado.

Vamos permitir que o Agent Merge também faça o merge do PR quando todas as verificações forem aprovadas!

5. Revise o diff do PR e as evidências de verificação antes de conceder permissão para fazer merge.
6. Selecione a seta ao lado de **Agent Merge**.
7. Confirme que há uma marca de seleção ao lado de **Merge pull request**.
8. Peça explicitamente ao agente que faça o merge:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Acompanhe o progresso e resolva qualquer impedimento relatado. Confirme que o status do PR é **Merged** antes de continuar; habilitar a permissão de merge ou ter um agente em execução não confirma que o merge foi concluído.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem a falta de permissões. Resolva esses impedimentos antes de continuar.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo a geração, os testes e a validação do código e, agora, o processo do pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge;
- inspecionou todo o PR da funcionalidade e as evidências de verificação;
- autorizou o Agent Merge somente depois da revisão e confirmou que o PR foi integrado.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma maneira mais rica de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
