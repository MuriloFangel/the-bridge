# Registro de testes

| Data | Commit testado | Caso/roteiro | Resultado | Evidência/observação |
|---|---|---|---|---|

## Roteiro de aceitação de gameplay (T01–T19)

| ID | Ação | Critério esperado |
|---|---|---|
| T01 | Carregar scripts no servidor e abrir fluxo de partida | 0 erros de parser/runtime no reload e `/bridgeguardian` OK. |
| T02 | Abrir menus (`/bridge menu`, `/arenas`); clicar, shift-clicar, teclas numéricas, arrastar e fechar/reabrir | Sem duplicar/perder itens ou retirar itens da interface. |
| T03 | Iniciar 1v1 e observar kit, cores, cages, contagem e liberação | Times/bases corretos; cage inicial de 5s; kit completo sem acúmulo. |
| T04 | Cair no void e repetir o respawn | Retorno ao próprio time, vida/kit renovados, sem tela de morte ou kit acumulado; proteção de respawn de 2s. |
| T05 | Construir/quebrar na ponte, testar limites e tentar alterar cenário/base | Somente ponte original e argilas da sessão quebráveis; limites respeitados; cenário/base protegidos. |
| T06 | Entrar no portal adversário e repetir contato; depois entrar no próprio | Um ponto por gol válido; portal próprio apenas respawna, sem ponto ou viagem ao End. |
| T07 | Colocar/quebrar argila, marcar ponto e observar o próximo round | Ponte e alterações permanecem entre pontos; cages e kits renovados; sem reset intermediário. |
| T08 | Testar fome, queda, dano permitido e proteção após respawn | Sem fome/fall damage; dano/feedback somente para ataque permitido, respeitando proteção e instância. |
| T09 | Em 2v2, atacar aliado e atirar com aliado entre atirador e adversário | Sem fogo amigo; flecha atravessa fisicamente o aliado e pode atingir adversário válido. |
| T10 | Atirar, aguardar reposição de 3,5s e repetir incluindo respawn no intervalo | Uma flecha, sem acúmulo; tarefa de vida/sessão anterior não altera novo kit. |
| T11 | Com dano, consumir 1ª e 2ª maçã na mesma vida; repetir após respawn | Cura completa, sem regeneração; 1ª dá 2 corações de absorção, seguintes não adicionam nem removem restante; respawn renova direito. |
| T12 | Em 1v1, pedir pausa sem voto adversário; repetir com SIM adversário | Pedido sozinho não congela nem para relógio. SIM de ambos inicia pausa imediatamente, respeitando fase/cota. |
| T13 | Rejeitar/deixar expirar pedido; repetir pedidos permitidos | Sem consumo de cota por pedido rejeitado/expirado/cancelado; fim do tempo segue fluxo normal mesmo com pedido pendente. |
| T14 | Em 2v2, testar pausa/gol de ouro e retorno da pausa com metade exata | Pausa/gol de ouro: >= metade dos presentes de CADA time e SIM dos dois times. Retorno: > metade dos presentes do time solicitante. |
| T15 | Testar votos digitados/clicáveis, presença alterada e conclusão definida | Ausentes por `/l` e offline não contam; qualquer votação conclui ao ficar matematicamente definida. Equilíbrio/redistribuição: mais SIM que NÃO entre votantes. |
| T16 | Tornar jogador ausente e retornar via `/retornar` ou botão clicável | Retorno no spawn do time com kit; presentes congelados ficam no local e aguardam 3s sem cages/respawn. |
| T17 | Deixar relógio chegar a zero com líder; repetir empatado (aprovando/rejeitando gol de ouro) | Líder vence no tempo; empate abre votação por time. Aprovado: 0:00 e próximo gol vence; rejeitado: empate final. |
| T18 | Encerrar partida e iniciar outra na instância reutilizada | Resultado/stats uma vez; reset apenas no fim (restaurando quebrados e removendo colocados); tarefas antigas não afetam nova sessão. |
| T19 | Executar duas partidas simultâneas | Pontos, dano, projéteis, timers, blocos e reset isolados entre instâncias. |
