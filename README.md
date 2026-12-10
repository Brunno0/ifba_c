# Linguagem de Programação C — IFBA

Repositório de apoio às aulas do componente curricular de **Linguagem de Programação**, com exemplos e pequenos projetos desenvolvidos em C. Os arquivos estão organizados abaixo por assunto; clique no nome para abrir o código correspondente.

## Conteúdos e exemplos

### 1. Estruturas condicionais

Exemplos de decisões com `if`, `else`, `else if`, operadores lógicos (`&&` e `||`) e seleção múltipla com `switch`.

| Conteúdo | Exemplo |
|---|---|
| Condicional simples | [condicional_simples.c](./condicional_simples.c) |
| Condicional composta (`if` / `else`) | [condicional_I.c](./condicional_I.c) |
| Modelo de condicional encadeada | [condicional_composta.c](./condicional_composta.c) |
| Condicional encadeada com entrada de idade | [condicional_encadeada.c](./condicional_encadeada.c) |
| Operador lógico E (`&&`) | [operadores_logicos](./operadores_logicos) |
| Operador lógico OU (`\|\|`) | [operadores_logicos_OU](./operadores_logicos_OU) |
| `switch` em um exemplo de jogo | [condicional_switchCase](./condicional_switchCase) |
| `switch` em um exemplo de atendimento | [condicional_switchCase_exemplo](./condicional_switchCase_exemplo) |

### 2. Laços de repetição

O exemplo de `while` apresenta repetição controlada por condição, soma de valores positivos até a entrada de um número negativo, validação de entrada, contagem e repetição até a senha correta. O mesmo arquivo inclui funções com questões complementares.

- [while_part_I.c](./while_part_I.c)

### 3. Vetores e arrays

Os exemplos armazenam notas em vetores, calculam a média e percorrem as posições com `for` para ler e exibir os dados.

- [vetores_I.c](./vetores_I.c) — leitura das notas por posição e cálculo da média.
- [vetores_II.c](./vetores_II.c) — leitura e exibição das notas com laço de repetição.

### 4. Números aleatórios e desafio de programação

Exemplos de geração de valores com `rand()` e inicialização da semente com `srand()` e `time()`. O desafio combina sorteio, condicionais e tentativas em um jogo de adivinhação.

- [rand](./rand) — geração de número pseudoaleatório.
- [srand.c](./srand.c) — sorteio de número entre 1 e 10 com semente baseada no horário.
- [desafio_palpite](./desafio_palpite) — jogo de adivinhação com tentativas limitadas.

### 5. Projeto integrador: chatbot de atendimento

O projeto simula o atendimento de uma pizzaria por menus. A primeira versão concentra o fluxo principal em `main`; a segunda organiza partes do programa em funções, utiliza arrays para armazenar itens do cardápio e inclui cadastro de clientes.

- [projeto_chatbot.c](./projeto_chatbot.c) — versão inicial com menus, opções de atendimento e pedidos.
- [projeto_chatbot_func.c](./projeto_chatbot_func.c) — versão organizada em funções, com cardápio, pedido e cadastro de clientes.

### 6. Projeto complementar: sensor ultrassônico com Arduino

Os arquivos mostram a leitura da distância com sensor ultrassônico e, no segundo exemplo, o acionamento de um LED conforme a distância medida.

- [ultrasonicSensor.c](./ultrasonicSensor.c) — leitura e exibição da distância no monitor serial.
- [ultrasonicSensorLed.c](./ultrasonicSensorLed.c) — leitura da distância e controle de LED.

> Esses dois arquivos usam funções e estrutura do ambiente Arduino (`setup()`, `loop()`, `pinMode()`), apesar da extensão `.c`. Para compilá-los, use a IDE do Arduino ou ambiente compatível, com a placa e as conexões correspondentes.

Os exemplos representam materiais de estudo e podem exigir ajustes conforme o sistema operacional, o compilador ou a placa utilizada. Alguns códigos usam `system("cls")`, comando específico do Windows, ou funções próprias do Arduino.
