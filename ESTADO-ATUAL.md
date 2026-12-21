# Estado atual — The Bridge

## Módulos ativos (`plugins/Skript/scripts/`)
19 scripts ativos:
- **Núcleo e Gameplay:** `Bridge-Config.sk`, `Bridge-Core.sk`, `Bridge-Gameplay.sk`, `Bridge-Loadout.sk`, `Bridge-Rounds.sk`, `Bridge-Cages.sk`
- **Participação, Suspensão e Votações:** `Bridge-Participation.sk`, `Bridge-Suspension.sk`, `Bridge-Voting.sk`
- **Multijogador e Party:** `Bridge-Party.sk`, `Bridge-Duos.sk`
- **Arenas, UI e Suporte:** `Bridge-Setup.sk`, `Bridge-Instances.sk`, `Bridge-Scoreboard.sk`, `Bridge-Stats.sk`, `Bridge-GUI.sk`, `Bridge-Guardian.sk`, `Bridge-Commands.sk`, `Bridge-Environment.sk`

## Implementado (aguardando validação em jogo)
- 1v1 (`/jogar`), divulgação de fila (`/bridgefila`), 2v2 solo (`/jogar2v2`).
- Cages dinâmicas 3/5/7 por eixo (`Bridge-Cages.sk`), kit fixo, maçã manual, flecha 3,5s com actionbar.
- Presença, `/l`, `/retornar` clicável (ausente volta no spawn com kit, presentes ficam no local), congelamento por ausência, cota compartilhada de 3 pausas.
- Votações de `PAUSA` e `GOL DE OURO` com conclusão antecipada obrigatória e pedido de pausa sem congelar o relógio.
- `/party` completo (até 3 líderes, sucessão 30s, convites 60s, público/privado, expulsão, revolução, eleição em 2 turnos), ainda isolado de filas/partidas.
- Sidebar sem flicker (`Bridge-Scoreboard.sk`, com indicador de Gol de Ouro), setup e GUIs (`Bridge-Setup.sk`, `Bridge-GUI.sk`), stats (`Bridge-Stats.sk`), proteção de clima (`Bridge-Environment.sk`).
- Atravessamento físico de flechas por aliados (`Bridge-Gameplay.sk`, `T09`), Guardian monitorando 19/19 módulos (`Bridge-Guardian.sk`), e correções pontuais de reload/cage/setup/party.

## Pendências principais
- Integração `Bridge-Party.sk` ↔ filas/partidas (2v2, party vs party, split, equilíbrio inicial).
- Redistribuição de crise e curinga (incluindo destravar timeout parcial em 3v3+).
- Espectador (`/spec`) e layout individual de hotbar.
- Validação em jogo do roteiro `T01`–`T19` ([TESTES.md](TESTES.md)).
