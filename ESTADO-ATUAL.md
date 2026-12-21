# Estado atual — The Bridge

## Módulos ativos (`plugins/Skript/scripts/`)
20 scripts ativos:
- **Núcleo e Gameplay:** `Bridge-Config.sk`, `Bridge-Core.sk`, `Bridge-Gameplay.sk`, `Bridge-Loadout.sk`, `Bridge-Rounds.sk`, `Bridge-Cages.sk`
- **Participação, Suspensão e Votações:** `Bridge-Participation.sk`, `Bridge-Suspension.sk`, `Bridge-Voting.sk`
- **Multijogador, Party e Espectador:** `Bridge-Party.sk`, `Bridge-Duos.sk`, `Bridge-Spectator.sk`
- **Arenas, UI e Suporte:** `Bridge-Setup.sk`, `Bridge-Instances.sk`, `Bridge-Scoreboard.sk`, `Bridge-Stats.sk`, `Bridge-GUI.sk`, `Bridge-Guardian.sk`, `Bridge-Commands.sk`, `Bridge-Environment.sk`

## Implementado (validado no servidor 1.8.8, aguardando validação em jogo)
- **Filas e Parties:** 1v1 (`/jogar [arena|aleatorio]`), 2v2 solo e com party até 4 (`/jogar2v2 [arena|aleatorio]`), `/party split [arena]`, `/party duelar <líder> [arena]` (party vs party de qualquer tamanho) e votação automática de **Equilíbrio Inicial** (`EQUILIBRIO`) quando diferença >= 2.
- **Combate e Rodadas:** Cages dinâmicas 3/5/7 por eixo (`Bridge-Cages.sk`), kit fixo, maçã manual, flecha 3,5s com actionbar, atravessamento físico de flechas por aliados (`T09`).
- **Ausência, Pausas, Crise e Curinga:** Presença real, `/l`, `/retornar` clicável (inclusive na fase `CAGE`), congelamento por ausência, cota compartilhada de 3 pausas, **Redistribuição de Crise** (`REDISTRIBUICAO` com média de placares e limite de 1 por partida) e retorno **Curinga**.
- **Votações:** `PAUSA`, `GOL DE OURO`, `EQUILIBRIO` e `REDISTRIBUICAO`, todas com conclusão antecipada obrigatória; pedido de pausa não congela o relógio.
- **Espectador e UI:** `/spec [<jogador|sair>]` + menu GUI de partidas ativas, sidebar dedicada para espectador e indicador de Gol de Ouro (`Bridge-Scoreboard.sk`), `/arenas` paginado com 1v1/2v2/aleatório/spec (`Bridge-GUI.sk`), `/bridgeguardian` monitorando 20/20 módulos.

## Pendências principais
- Layout individual de hotbar (personalização de slots por jogador).
- Validação em jogo do roteiro `T01`–`T19` ([TESTES.md](TESTES.md)).
