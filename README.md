<h1 align="center">Fúria Botânica</h1>

<p align="center">Desvie dos espinhos e derrote uma flor gigante que fica mais rápida a cada fase.</p>

<p align="center"><samp><a href="#gameplay">Gameplay</a> · <a href="#controles">Controles</a> · <a href="#como-executar">Como executar</a> · <a href="#arquitetura">Arquitetura</a></samp></p>

![Batalha contra a flor gigante em Fúria Botânica](docs/screenshots/battle.png)

## Gameplay

https://github.com/user-attachments/assets/0798e6e3-3911-4118-8fe1-a1ccaabd6469

Em **Fúria Botânica: O Jardim Maldito**, a flor dá sinais antes de atacar. Observe as marcas no chão, pule ou use o dash para escapar e continue atirando. Cada acerto carrega o ataque especial.

<details>
<summary>Como a luta muda a cada fase (contém spoilers)</summary>

- **Início** — A flor alterna espinhos em diferentes alturas, rajadas na sua direção e chuva de pólen. As marcas na arena indicam onde o pólen vai cair.
- **Metade da vida** — A arena muda e a flor começa a encadear ataques. Prepare-se para corredores de esporos, vinhas verticais e projéteis em arco.
- **Últimos 20% de vida** — A pausa entre ataques fica ainda mais curta. Aproveite cada brecha para disparar o especial.

</details>

## Controles

| Ação | Controle |
| --- | --- |
| Mover | `A` / `D` |
| Pular | `Espaço` |
| Dash | `Shift esquerdo` |
| Atirar | Segure o botão esquerdo do mouse |
| Ataque especial | Botão direito do mouse |
| Voltar ao menu | `Esc` |
| Alternar tela cheia | `F11` |

<details>
<summary>Controles dos menus e da revanche</summary>

| Ação | Controle |
| --- | --- |
| Navegar | `W` / `S` ou `↑` / `↓` |
| Confirmar | `Enter` ou `Espaço` |
| Jogar novamente | `R` na tela final |
| Voltar ao menu | `Esc` ou `Enter` na tela final |

</details>

## Como executar

Você precisa de Git, [JDK 21](https://adoptium.net/temurin/releases/?version=21) configurado em `JAVA_HOME` e suporte a OpenGL compatível com LWJGL3. O projeto inclui o Gradle Wrapper.

### Clone o projeto

```bash
git clone https://github.com/matrodrigs/java-bossfight.git
cd java-bossfight
```

### Inicie o jogo

**Windows**

```powershell
.\gradlew.bat run
```

**Linux ou macOS**

```bash
chmod +x gradlew
./gradlew run
```

Na primeira execução, o Gradle baixa as dependências automaticamente. O jogo abre em tela cheia com resolução interna de `1280 × 720`.

<details>
<summary>Abrir no IntelliJ IDEA</summary>

1. Abra a pasta do repositório como um projeto Gradle.
2. Selecione o JDK 21 para o projeto.
3. Execute a tarefa `run` do Gradle ou a classe `com.bossfight.desktop.DesktopLauncher`.

</details>

<details>
<summary>Compilar sem iniciar o jogo</summary>

Na raiz do projeto, execute `.\gradlew.bat build` no Windows ou `./gradlew build` no Linux e no macOS.

</details>

## Arquitetura

O jogo foi desenvolvido em **Java 21** com **libGDX** para a disciplina de **Programação Orientada a Objetos**. O comportamento da flor é um exemplo do padrão **State**.

Cada ataque implementa [`BossState`](src/main/java/com/bossfight/boss/BossState.java) e controla o aviso visual, o golpe e o fim do movimento. A classe [`Boss`](src/main/java/com/bossfight/boss/Boss.java) escolhe o próximo ataque sem repetir o anterior, encadeia golpes e muda de fase conforme a flor perde vida.

<details>
<summary>Combate, arte e som</summary>

O jogo guarda o comando de pulo por um breve intervalo e combina tiro contínuo, dash e ataque especial. Quando um golpe acerta o alvo, o recuo, as partículas e uma breve pausa na ação reforçam o impacto.

O cenário em camadas, a textura de película e as transições em íris remetem aos desenhos animados clássicos. As locuções e a trilha acompanham a luta, da abertura ao resultado. Na tela final, pressione `R` para jogar de novo.

</details>

<details>
<summary>Tecnologias e versões</summary>

| Tecnologia | Uso no projeto |
| --- | --- |
| **Java 21** | Regras de combate e comportamento dos personagens |
| **libGDX 1.14.1** | Loop principal, controles, áudio, câmera e renderização 2D |
| **LWJGL3** | Janela do jogo e integração com OpenGL |
| **Gradle 8.14.3** | Compilação, dependências e execução |
| **Java2D** | Renderização de texto com as fontes do projeto |

</details>

<details>
<summary>Mapa do código e dos assets</summary>

```text
src/main/java/com/bossfight/
├── audio/       # Música, locuções e efeitos sonoros
├── boss/        # Boss, fases, ataques e telegraphs
├── config/      # Constantes de gameplay e da arena
├── desktop/     # Launcher LWJGL3
├── effects/     # Partículas, câmera, filme antigo e transições
├── entities/    # Jogador, projéteis e hitboxes
├── gameplay/    # Colisões e ciclo de vida dos projéteis
├── input/       # Leitura e buffer dos controles
├── rendering/   # Cenário, sprites, textos e HUD
└── screens/     # Menu, batalha e telas finais

assets/
├── audio/       # Músicas, ambiência, efeitos e locuções
├── fonts/       # Fontes empacotadas e suas licenças
└── sprites/     # Cenário, personagens, projéteis e interface
```

</details>

## Créditos

Desenvolvido por [Mateus Rodrigues](https://github.com/matrodrigs).

O [guia de recursos](docs/ASSETS_LICENSES.md) reúne as origens e licenças das imagens, dos áudios e das fontes. O projeto não utiliza arquivos oficiais de *Cuphead*.

## Licença

A [licença MIT](LICENSE) se aplica ao código-fonte. Os recursos de terceiros mantêm suas licenças originais.
