# ARENA Survival

Jogo de sobrevivência arcade para Roblox. O jogador entra numa arena industrial vista de cima e tenta ficar vivo o máximo de tempo possível desviando de lâminas, discos e máquinas. A sensação que eu busco é a de jogos como Disc Room: regras fáceis de entender, partida rápida, morte frequente e vontade de tentar mais uma vez.

Este repositório é uma apresentação do projeto (visão, decisões de design e arquitetura). O código do jogo fica num repositório privado porque o jogo ainda está em desenvolvimento. Também não há prints aqui por enquanto, porque o jogo só roda dentro do Roblox Studio.

## A ideia

- **Fácil de entender, difícil de dominar.** Um botão de movimento e algumas habilidades. O desafio vem das ameaças, não dos controles.
- **Lâminas que nunca somem.** Elas nascem no centro da arena, quicam para sempre e vão se acumulando. A partida fica mais difícil só porque o tempo passa.
- **Sozinho ou com amigos.** Modo solo e modo multiplayer com salas, onde a física é compartilhada e dá para ver quem sobreviveu mais.
- **Competição justa.** Ranking separado por modo, recorde pessoal e regras que impedem o cliente de inventar o próprio tempo.

## Ameaças

Quatro famílias, cada uma com aviso visual e regra clara:

1. **Previsíveis:** lâminas, discos giratórios, obstáculos com trajetória legível.
2. **Perseguidoras:** orbes e criaturas que tentam alcançar o jogador.
3. **De área:** zonas perigosas que avisam antes de ativar.
4. **Especiais:** padrões combinados que aparecem em fases mais avançadas.

## Habilidades e progressão

Algumas lâminas concedem uma habilidade quando você morre para elas (ideia vinda do Disc Room, adaptada). A primeira implementada é a **Investida**, um dash curto em que o jogador atravessa lâminas sem morrer. Dá para equipar a habilidade antes da partida. O servidor é quem decide duração, velocidade e imunidade; o cliente só pede para usar.

O jogo é dividido em **fases**, cada uma com tema visual próprio, dificuldade e objetivo. Uma fase só abre depois de cumprir a anterior.

## Arquitetura

Luau, com o código no computador e sincronizado com o Roblox Studio pelo **Rojo**. Ferramentas instaladas com **Rokit**.

```
src/
  ReplicatedStorage/Shared          configuração e contratos compartilhados
  ServerScriptService/Server        serviços do servidor
  StarterPlayerScripts/Client       controladores do cliente (HUD, câmera, efeitos)
```

Regras que guiam o código:

- **O servidor é a autoridade** sobre colisão, tempo de sobrevivência, ranking, desbloqueios e compras. Tudo que vem do cliente é tratado como possivelmente inválido.
- **Módulos pequenos e com uma responsabilidade.** Nenhum script gigante misturando gameplay, interface e persistência.
- **Balanceamento em configuração.** Valores de lâminas, fases e habilidades ficam em módulos de config (`HazardConfig`, `PhaseConfig`, `AbilityConfig`), não espalhados pelo código.
- **Identificadores estáveis** para habilidades, produtos e dados salvos, para não quebrar o progresso de quem já jogou.
- **Comunicação cliente-servidor centralizada** num módulo de remotes, com limite de pedidos por jogador.

Serviços do servidor, por área:

| Área | Serviços |
|---|---|
| Partida | `MatchService`, `SurvivalService`, `RoomService` |
| Arena e ameaças | `ArenaService`, `BladePhysicsService`, `HazardService`, `BossService` |
| Progressão | `PhaseProgressService`, `AbilityService`, `SkinService` |
| Competição | `RankingService`, `RecordService` |
| Dados e loja | `PersistenceService`, `MonetizationService` |

## Monetização

Planejada para o fim, e com uma regra firme: nada que dê vantagem de sobrevivência por dinheiro. Cosméticos e conveniência, não poder.

## Estado

Em desenvolvimento. Já existem o loop de partida, física das lâminas, sistema de fases, a habilidade de Investida, menu, ranking e tela de resultados. Falta principalmente arte própria, testes com jogadores e persistência completa.

## Stack

Roblox Studio, Luau, Rojo, Rokit, Python (scripts de apoio para subir áudio).
