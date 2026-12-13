# Tokyo Ghoul: Rebirth — 0.1.0

Base inicial de um mod RPG inspirado em Tokyo Ghoul para Minecraft Java 1.20.1 / Forge 47.2.0 / Java 17.

## O que já está implementado
- Perfil persistente por jogador (NBT).
- Raças: HUMAN, GHOUL e HYBRID.
- Facções: NONE, GHOUL e CCG.
- Tipos de Kagune: UKAKU, KOUKAKU, RIKAKU e BIKAKU.
- Despertar de Kagune com requisito de 100 RC.
- XP e níveis com curva simples (100 XP por nível inicial, aumentando com o nível).
- Comandos para testar o sistema.

## Comandos
- `/tg status`
- `/tg race <human|ghoul|hybrid>`
- `/tg faction <none|ghoul|ccg>`
- `/tg kagune <ukaku|koukaku|rikaku|bikaku>`
- `/tg awaken`
- `/tg train <1-1000>`
- `/tg rc <1-100000>`

Os comandos de treinamento e RC são ferramentas provisórias de desenvolvimento; serão substituídos por atividades, missões e recompensas no jogo.

## Como abrir no ambiente de desenvolvimento
1. Instale o Java JDK 17.
2. Extraia o projeto.
3. Abra a pasta no IntelliJ IDEA ou Eclipse como projeto Gradle.
4. Aguarde o Gradle baixar as dependências do Forge.
5. Execute a configuração `runClient` ou a tarefa `genIntellijRuns`/`genEclipseRuns`, conforme sua IDE.
6. Para gerar o JAR, execute `gradlew build` (Windows: `gradlew.bat build`).
7. O JAR ficará em `build/libs/`.

## Próximas etapas
1. Capabilities e sincronização de dados para HUD multiplayer.
2. Itens e modelos de Kagune com animações.
3. Missões, NPCs, distritos e reputação.
4. Progressão CCG e sistema de investigador.
5. Kakuja e evoluções de raça.
6. Interface, sons, partículas e balanceamento.

## Observações
Este é o primeiro esqueleto do projeto. A compilação ainda precisa ser verificada no seu ambiente Gradle/Forge; a dependência do Forge é baixada pelo Gradle na primeira execução.
