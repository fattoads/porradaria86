# README.md

---

# PORRADARIA86 – Jogo de Luta Retrô em x86 Assembly (8086)

Um jogo de combate 2D competitivo para dois jogadores (*local multiplayer*), desenvolvido inteiramente em **Assembly 8086 (Modo Real / MS-DOS)**, inspirado em clássicos de arcade e jogos pioneiros de artes marciais como *Karateka*. O projeto utiliza manipulação direta de hardware, renderização gráfica no modo **VGA 12h (640x480 com 16 cores)**, controle assíncrono de periféricos via interrupções de hardware (**INT 9h** e **INT 1Ch**) e rotinas de física e colisão de caixas delimitadoras (AABB).

---

## 1. Visão Geral do Jogo

O jogo coloca dois lutadores em uma arena fechada por molduras duplas. A partida segue o formato clássico de combate por rounds:
- **Condição de Vitória:** Disputa em **melhor de três rounds**. O primeiro lutador a acumular 2 vitórias é declarado campeão na tela de *Game Over*.
- **Duração do Round:** Cada round dura no máximo **3 minutos (180 segundos)**, decrementados por interrupção de hardware.
- **Energia / HP:** Cada lutador inicia com **10 unidades de vida**. Cada golpe válido conectado (soco ou chute) consome 1 ponto de energia do adversário.
- **Critério por Tempo:** Caso o tempo termine antes do nocaute, o lutador com mais vida restante é o vencedor do round.
- **Sistema de Choque (*Clash*):** Se ambos os lutadores conectarem golpes ativos exatamente na mesma janela de tempo, ocorre um *clash*: ambos os ataques são anulados sem causar dano, aplicando efeito visual de impacto e repulsão mútua (*knockback*).

---

## 2. Requisitos de Ambiente e Ferramentas

Para montar, ligar e executar o projeto, são necessárias ferramentas de desenvolvimento voltadas ao ecossistema DOS de 16 bits:

### Requisitos de Software:
1. **Emulador DOS:**
   - [DOSBox](https://www.dosbox.com/) (versão 0.74-3 ou superior) ou **DOSBox-X** / **DOSBox-Staging**.
2. **Assembler (Montador):**
   - **NASM** (Netwide Assembler), com suporte a saída no formato de objeto OMF de 16 bits (`-f obj`).
3. **Linker (Ligador):**
   - **FREELINK** (distribuído no ambiente da disciplina) ou **ALINK** / **TLINK** (Turbo Linker).
4. **Automação de Build:**
   - **GNU Make** (nativo no Linux/WSL ou versão para DOS/Windows) ou script em lote `.BAT`.

---

## 3. Estrutura e Modularização do Código-Fonte

O projeto adota uma arquitetura estritamente desacoplada em arquivos `.asm` e cabeçalhos `.inc` para possibilitar desenvolvimento paralelo e manutenção simplificada:

```text
projeto-asm-game/
├── Makefile                # Script de automação de compilação e linkedição
├── README.md               # Documentação técnica do sistema
├── include/
│   ├── action.inc          # Constantes de física, colisões, estados e protótipos de combate
│   ├── game.inc            # Constantes globais do jogo, limites de HP e tempo
│   ├── kbd.inc             # Definições de scancodes de teclado e interface da INT 9h
│   ├── linec.inc           # Interface da biblioteca gráfica (line, circle, full_circle)
│   ├── player.inc          # Estrutura Player (STRUC) e variáveis dos lutadores
│   ├── timer.inc           # Definições da temporização da INT 1Ch
│   ├── ui.inc              # Coordenadas da arena, HUD, caixas de diálogo e menus
│   └── video.inc           # Segmentos de memória e rotinas do modo VGA
└── src/
    ├── action.asm          # Motor de física, detecção AABB, pushbox, hitboxes e clash
    ├── game.asm            # Regras da partida, checagem de rounds, contagem de vitórias
    ├── kbd.asm             # Tratamento assíncrono do teclado (ISR da INT 9h)
    ├── linec.asm           # Algoritmos gráficos de Bresenham para traçado de retas e círculos
    ├── main.asm            # Ponto de entrada, loop de execução e máquina de estados
    ├── player.asm          # Instâncias dos lutadores, processamento de input e desenho
    ├── timer.asm           # Tratamento do temporizador de clock (ISR da INT 1Ch)
    ├── ui.asm              # Desenho de molduras da arena, barras de vida, texto ASCII e telas
    └── video.asm           # Configuração da VGA 12h, double-buffering planar e sincronia VSync
```

---

## 4. Como o Projeto Foi Implementado

### 4.1 Máquina de Estados Global (`main.asm`)
O laço principal do jogo avalia continuamente a variável `game_state`, executando a lógica e a renderização específicas da cena ativa:
1. **`STATE_SELECT` (Seleção de Personagens):** Permite a cada jogador navegar e escolher uma cor exclusiva entre as opções da paleta antes do combate.
2. **`STATE_PLAYING` (Combate Ativo):** Captura entradas, processa física/colisões, atualiza o cronômetro e renderiza os quadros da luta.
3. **`STATE_PAUSED` (Pausa):** Congela o avanço do tempo e a física, sobrepondo uma janela indicativa de pausa (`--- PAUSADO ---`).
4. **`STATE_CONFIRM_QUIT` (Confirmação de Saída):** Interrompe a luta ao pressionar `Q`, abrindo uma confirmação modal (`Y/N`).
5. **`STATE_GAMEOVER` (Fim de Jogo):** Exibida após um lutador vencer 2 rounds; apresenta o vencedor e menu para nova partida (`Y/N`).

### 4.2 Arquitetura Gráfica e Modo VGA 12h (`video.asm` & `linec.asm`)
- **Modo de Vídeo:** VGA 640x480 com 16 cores simultâneas acionada via BIOS (`INT 10h`, `AH=00h`, `AL=12h`).
- **Eliminação de Flicker (*Screen Tearing*):** O jogo implementa um sistema de *software double buffering* em RAM utilizando 4 segmentos dedicados (`plane0` a `plane3`), correspondentes aos quatro planos de cor do modo planar da placa VGA.
- **Cópia em Bloco (RAM → VRAM):** As rotinas desenham primeiro na memória convencional. A cada quadro, a função `video_render` aguarda o sinal de retraço vertical do feixe de elétrons (*Vertical Retrace*) monitorando o bit 3 da porta de I/O `03DAh`. Em seguida, via porta do sequenciador VGA (`03C4h`), seleciona os planos e transfere os 38.400 bytes por plano usando a instrução de alta velocidade `REP MOVSW`.
- **Renderização Geométrica e Caracteres:** Linhas e circunferências são geradas via cálculos de ponto médio/Bresenham em `linec.asm`. Textos são plotados lendo diretamente os glifos da matriz de fontes 8x8 presentes na ROM da BIOS (`INT 10h`, `AX=1130h`).

### 4.3 Tratamento Assíncrono de Teclado (`kbd.asm`)
- O projeto **não utiliza a interrupção bloqueante `INT 21h`** durante a partida.
- A interrupção de hardware **`INT 9h`** é interceptada por uma Rotina de Serviço de Interrupção (ISR) customizada (padrão *Tecbuf*).
- A ISR lê diretamente a porta do controlador de teclado (`060h`), interpreta os códigos de varredura (*Make codes* para tecla pressionada e *Break codes* para tecla solta) e atualiza uma tabela booleana em memória. Isso viabiliza a leitura fluida e simultânea de múltiplos comandos para os dois lutadores ao mesmo tempo.

### 4.4 Física, Colisões e Combate (`action.asm` & `player.asm`)
- **Pushbox (Impenetrável):** Verifica a proximidade dos eixos X dos personagens (`PLAYER_WIDTH = 30px`), impedindo que um lutador atravesse o corpo do outro ao aplicar repulsão mútua.
- **Gravidade de Euler:** Aplica aceleração constante (`GRAVITY = 1`) sobre a velocidade vertical (`vy`) a cada quadro que o lutador estiver no ar até colidir com a linha do chão (`FLOOR_Y`).
- **Hurtbox Dinâmica:** Diminui verticalmente de 70 para 35 pixels caso o jogador esteja agachado (`STATE_CROUCH`), permitindo esquivar-se de socos altos.
- **Hitbox de Golpe & Temporização:** Socos e chutes possuem dimensões distintas (`PUNCH_WIDTH=35px`, `KICK_WIDTH=45px`). O ataque é dividido em três fases controladas por temporizador: *Startup* (preparação), *Active* (janela com dano e detecção AABB) e *Recovery* (recolhimento).
- **Detecção de Colisão AABB:** Implementada em `check_aabb_collision`, verificando sobreposição nos dois eixos entre a caixa de ataque de um jogador e a caixa de dano do adversário.

### 4.5 Restauração Segura do Sistema Operacional (`main.asm` / `video.asm` / `kbd.asm`)
Independentemente da saída ocorrer pelo menu de confirmação (`Q` → `Y`) ou após o término da partida (`Game Over` → `N`), o programa restaura obrigatoriamente:
1. O vetor original da interrupção do teclado `INT 9h`.
2. O vetor original do timer `INT 1Ch`.
3. O modo de vídeo original do DOS salvo na inicialização (`orig_video_mode`), retornando a máquina com segurança para o modo texto padrão.
4. Retorno ao DOS via chamada padrão `INT 21h`, `AH=4Ch`.

---

## 5. Mapeamento de Controles

### Durante o Combate:
| Ação | Jogador 1 (P1) | Jogador 2 (P2) | Efeito Tático |
| :--- | :---: | :---: | :--- |
| **Mover para Esquerda** | <kbd>A</kbd> | <kbd>←</kbd> | Movimenta o lutador horizontalmente |
| **Mover para Direita** | <kbd>D</kbd> | <kbd>→</kbd> | Movimenta o lutador horizontalmente |
| **Pular** | <kbd>W</kbd> | <kbd>↑</kbd> | Salto com impulso inicial e ação da gravidade |
| **Agachar / Defesa Baixa** | <kbd>S</kbd> | <kbd>↓</kbd> | Reduz a hurtbox pela metade para esquiva |
| **Chute** | <kbd>R</kbd> | <kbd>N</kbd> | Golpe baixo/médio com maior alcance (45px) |
| **Soco** | <kbd>T</kbd> | <kbd>M</kbd> | Golpe alto de alcance médio (35px) |

### Menus e Controle Geral do Jogo:
| Tecla | Contexto / Tela | Função |
| :---: | :--- | :--- |
| <kbd>W</kbd> / <kbd>S</kbd> | Tela de Seleção | Alterna as opções de cores do Jogador 1 |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Tela de Seleção | Alterna as opções de cores do Jogador 2 |
| <kbd>Enter</kbd> | Tela de Seleção | Confirma escolha do P1 e, em seguida, inicia o combate |
| <kbd>P</kbd> | Durante a Luta | Alterna entre pausar e despausar a partida |
| <kbd>Q</kbd> | Durante a Luta | Abre a janela de confirmação de saída do jogo |
| <kbd>Y</kbd> | Confirmação / Game Over | Confirma encerramento na tela de saída ou reinicia no Game Over |
| <kbd>N</kbd> | Confirmação / Game Over | Cancela a saída (volta à luta) ou encerra no Game Over |

---

## 6. Como Compilar e Rodar

### Passo 1: Organizar o Ambiente
Certifique-se de que os utilitários de compilação de 16 bits (`nasm`, `freelink`/`alink` ou `tlink`) e o utilitário `make` estejam presentes no caminho do sistema ou montados na pasta do DOSBox.

### Passo 2: Compilação via Makefile
No terminal, execute o comando make para montar cada módulo separadamente em formato de objeto (`.obj`) e vinculá-los no executável final:

```bash
make
```

Caso deseje limpar os arquivos compilados anteriormente e recompilar do zero:
```bash
make clean
make
```

*(O `Makefile` invoca o `nasm -f obj` para os arquivos da pasta `src/` e realiza a ligação com `freelink` gerando `GAME.EXE`).*

### Passo 3: Executar no DOSBox
1. Abra o **DOSBox**.
2. Monte a pasta raiz do projeto como uma unidade virtual (exemplo: unidade `C:`):
   ```text
   Z:\> mount c /caminho/para/o/projeto-asm-game
   Z:\> c:
   ```
3. Inicie o jogo:
   ```text
   C:\> GAME.EXE
   ```

> **Dica de Desempenho no DOSBox:** Para obter a taxa ideal de quadros (60 FPS fluidos sem lentidão na sincronia vertical), ajuste os ciclos de CPU nas configurações do seu `dosbox.conf` ou usando as teclas de atalho do emulador:
> - Pressione <kbd>Ctrl</kbd> + <kbd>F12</kbd> para aumentar os ciclos de CPU (recomendado: fixar entre `20000` e `40000` ciclos).

---

## 7. Autores

Projeto desenvolvido para a disciplina de Programação em Assembly / Arquitetura de Computadores:
- **Enrico Polez**
- **Felipe Bruno**
- **Vitor Tomé**
