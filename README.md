# Palavra GURU

## Descrição e Principais Funcionalidades

**Palavra GURU** é um jogo interativo que desafia os jogadores a encontrarem palavras usando letras disponibilizadas em cada nível. O jogo oferece tanto uma **versão em linha de comando** como uma **interface gráfica**.

### Funcionalidades Principais

- **Modo de Jogo Progressivo**: Múltiplos níveis com dificuldade crescente
- **Sistema de Dicas**: Compre dicas por moedas para descobrir a primeira letra de uma palavra não adivinhada
- **Sistema de Recompensas**: Ganhe moedas ao acertar palavras
  - 10 moedas por palavra correta no nível
  - 10 moedas por palavra válida não listada (descoberta extra)
  - Dica custa 100 moedas
- **Salvamento de Progresso**: Guarde o seu avanço e retome mais tarde
- **Geração Automática de Níveis**: Sistema inteligente que gera novos níveis baseado num dicionário português
- **Validação Inteligente**: 
  - Verifica se palavras podem ser formadas com as letras disponíveis
  - Aceita palavras válidas não listadas (desde que possam ser formadas com as letras)
  - Consulta dicionário completo para validação
- **Interface Gráfica Amigável**: Versão GUI para experiência de jogo melhorada

---

## Tech Stack

- **Linguagem**: Java (JDK 11+)
- **Interface Gráfica**: Swing (javax.swing)
- **Estrutura de Dados**: 
  - `ArrayList` e `HashSet` para gestão dinâmica
  - `HashMap` para contagem de frequências de letras e progresso
- **I/O**: BufferedReader/BufferedWriter para persistência de dados
- **Padrões**: Processamento de ficheiros de configuração, Sistema de ficheiros para salvamento

---

## Estrutura do Projeto e Ficheiros

```
Jogo Guru/
├── src/
│   ├── Guru.java                    # Lógica principal do jogo
│   ├── GuruGUI.java                 # Interface gráfica (Swing)
│   ├── ficheiro_niveis.txt          # Níveis predefinidos para jogar
│   └── portuguese-large.txt         # Dicionário completo em português
└── README.md                        # Este ficheiro
```

### Descrição Detalhada de Cada Ficheiro

#### **Guru.java** (Classe Principal - Lógica do Jogo)
A espinha dorsal da aplicação. Contém toda a lógica de jogo:

- **Classe `Nivel`**: Estrutura que armazena as letras e palavras de cada nível
  - `letras`: String com as letras disponíveis (ex: "A A A L P V R")
  - `palavras`: Array de palavras esperadas para o nível

- **Métodos Principais**:
  - `carregarNiveis(String)`: Lê níveis do ficheiro de configuração
  - `carregarDicionario(String)`: Carrega dicionário completo em memória (Set)
  - `jogarGuru()`: Loop principal do jogo (versão console)
  - `salvarProgresso()`: Persiste estado do jogo em ficheiro
  - `carregarProgresso()`: Recupera progresso anterior
  - `darDica()`: Fornece dica (primeira letra de palavra não encontrada)
  - `gerarNiveisPeloDicionario()`: Cria novos níveis automaticamente
  - `formaPalavra()`: Valida se uma palavra pode ser formada com as letras

#### **GuruGUI.java** (Interface Gráfica)
Implementa a versão visual do jogo usando Swing:

- **Componentes Visuais**:
  - `JFrame`: Janela principal (600x400 pixels)
  - `JTextArea`: Área de saída para mensagens e feedback
  - `JTextField`: Campo de entrada para palavras
  - `JButtons`: Botões para "Submeter", "Dica", "Salvar Progresso"
  - `JLabels`: Exibem nível atual, letras disponíveis, moedas

- **Métodos Principais**:
  - `inicializarGUI()`: Configura todos os componentes gráficos
  - `addEventListeners()`: Adiciona ações aos botões
  - `carregarNivel()`: Prepara o UI para um novo nível
  - `submeterPalavra()`: Processa palavra inserida pelo jogador
  - `darDica()`: Mostra dica na interface
  - `atualizarLabels()`: Atualiza displays de moedas e nível

#### **ficheiro_niveis.txt** (Ficheiro de Configuração)
Contém os níveis predefinidos. Formato:
```
[LETRAS SEPARADAS POR ESPAÇO]
[PALAVRA 1]
[PALAVRA 2]
...
[PALAVRA N]
[LINHA EM BRANCO]
```

Exemplo:
```
A A A L P V R
PALAVRA
PAR
PARA
```

#### **portuguese-large.txt** (Dicionário)
Ficheiro com uma palavra por linha. Utilizado para:
- Validação de palavras inseridas
- Geração automática de níveis
- Descoberta de palavras extras (não no nível, mas válidas)

---

## Lógica da Aplicação

### Fluxo Principal

```
INÍCIO
  ↓
[Menu de Escolha]
  ├─→ Opção 1: Jogar níveis existentes
  ├─→ Opção 2: Gerar novos níveis
  └─→ Opção 3: Jogar níveis gerados
```

### Fluxo do Jogo (Detalhado)

#### 1️⃣ **Carregamento de Dados**
```
Programa Inicia
  ├─ Carrega ficheiro_niveis.txt → Lista de Níveis
  ├─ Carrega portuguese-large.txt → Dicionário em HashSet
  └─ Verifica save_game.txt → Recupera progresso (opcional)
```

#### 2️⃣ **Loop por Nível**
Para cada nível, o jogador deve adivinhar **todas as palavras** do nível:

```
APRESENTA NÍVEL
  ├─ Exibe letras disponíveis
  ├─ Exibe número total de palavras
  └─ Mostra palavras já adivinhadas
      ↓
AGUARDA ENTRADA DO UTILIZADOR
      ↓
PROCESSA ENTRADA
```

#### 3️⃣ **Validação de Palavras**

O sistema valida as palavras em 3 camadas:

```
Palavra Inserida
  ├─ SIM, está no nível?
  │    ├─ Já adivinhada antes? → Mensagem: "Já acertaste"
  │    └─ NÃO → Adiciona +10 moedas, marca como adivinhada
  │
  ├─ NÃO está no nível. Está no dicionário?
  │    ├─ SIM, pode formar com letras disponíveis?
  │    │    └─ SIM → Palavra extra válida +10 moedas
  │    │    └─ NÃO → Aviso: "Não pode ser formada"
  │    └─ NÃO está no dicionário → Palavra inválida
  │
  └─ FIM VALIDAÇÃO
```

#### 4️⃣ **Verificação de Formação de Palavra**

A função `formaPalavra()` valida se uma palavra pode ser formada:

```
Verifica cada letra da palavra:
  ├─ Cria cópia do mapa de frequência de letras disponíveis
  ├─ Para cada caractere da palavra:
  │   ├─ Letra disponível em quantidade suficiente?
  │   │   ├─ SIM → Reduz frequência em 1
  │   │   └─ NÃO → Retorna FALSE
  └─ Todas as letras verificadas? → Retorna TRUE
```

**Exemplo**:
- Letras: "A A A L P V R"
- Frequência: {A:3, L:1, P:1, V:1, R:1}
- Palavra "PARA" requer: {P:1, A:2, R:1} ✅ Possível
- Palavra "ALVA" requer: {A:2, L:1, V:1} ✅ Possível
- Palavra "ATLANTA" requer: {A:3, T:1, L:1, N:1} ❌ Impossível (faltam T e N)

#### 5️⃣ **Sistema de Moedas**

```
Início: 0 moedas
  ├─ Acerta palavra no nível: +10 moedas
  ├─ Descobre palavra extra válida: +10 moedas
  └─ Compra dica: -100 moedas
```

#### 6️⃣ **Progresso e Salvamento**

O progresso é salvo em formato:
```
[NÍVEL_ATUAL]
[MOEDAS_TOTAIS]
[NÍVEL]:[PALAVRA1,PALAVRA2,...PALAVRAN]
[NÍVEL]:[PALAVRA1,PALAVRA2,...]
...
```

Ao carregar um novo jogo:
1. Verifica existência de ficheiro de progresso
2. Oferece opção de recuperar
3. Carrega nível, moedas e palavras já adivinhadas
4. Continua de onde parou

#### 7️⃣ **Geração Automática de Níveis**

Quando escolhe "Gerar novos níveis":

```
Para cada um dos 5 níveis a gerar:
  ├─ Seleciona palavra aleatória do dicionário (≥4 caracteres)
  ├─ Extrai todas as letras dessa palavra
  ├─ Procura outras palavras que usem APENAS essas letras
  ├─ Seleciona até 5 palavras diferentes (máximo)
  ├─ Embaralha as letras aleatoriamente
  └─ Escreve no ficheiro "generated_levels.txt"
```

---

## Como Usar

### Versão Console

```bash
javac src/*.java
java -cp src Guru
```

Siga o menu:
- **Opção 1**: Jogue os níveis predefinidos em `ficheiro_niveis.txt`
- **Opção 2**: Gere 5 novos níveis baseado no dicionário
- **Opção 3**: Jogue os níveis gerados

### Versão GUI

```bash
javac src/*.java
java -cp src GuruGUI
```

Abrir-se-á a janela do jogo com todos os controlos visuais.

---

## Âmbito do Projeto

Este projeto foi desenvolvido como trabalho académico para a disciplina de Programação II na Universidade de Évora.

### Autores
- André Gonçalves
- [André Zhan](https://github.com/andr-zhan)
