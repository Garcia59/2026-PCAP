# Fliperama em Java (MeuApp v5.0)

## O que é
[O programa permite cadastrar jogadores, listar seus dados e jogar dois jogos. Foi desenvolvido em Java a partir de uma versão em C++, para praticar programação e armazenamento de dados.]

## Como compilar e rodar
javac Fliperama.java
java Fliperama

## Arquivos
- Fliperama.java: [contém o código principal do programa, incluindo o menu, cadastro de jogadores, jogos e controle das partidas.]
- jogadores.csv: [armazena os dados dos jogadores. A primeira coluna guarda o apelido e a segunda guarda a quantidade de partidas jogadas.]

## C++ x Java: o que mudou
| O que | No Fliperama.cpp (linha) | No Fliperama.java (linha) |
|---|---|---|
| guardar um jogador | apelidos.push_back(novo) (l. 108) | jogadores.add(novo) (l. 108) |
| comparar apelidos | == (l. 62) | .equals(...) (l. 62) |
| a função que cadastra | void cadastrar(..., &apelidos, ...) (l. 99) | static void cadastrar(ArrayList<Jogadores> jogadores) (l. 99) |

## O que o Java decidiu por mim
[Em C++, era necessário gerenciar mais diretamente a memória e o tamanho das estruturas de dados.
Em Java, o ArrayList aumenta de tamanho automaticamente e o gerenciamento de memória é feito pela própria linguagem.]

## Autoavaliação
| Critério | Conceito que espero | Onde se prova (arquivo e linha) |
|---|B|---|
| 1. Estrutura, compilação e Git | |B |Fliperama.java: classe principal, imports e método main.
| 2. Cadastro: fichas e lista | |B |Fliperama.java: classe Jogador, métodos cadastrar, buscar e listar.
| 3. Jogos e partidas | |B |Fliperama.java: métodos jogarAdivinhe, jogarPedraPapel e atualização de partidas.
| 4. Persistência | |B |Fliperama.java: métodos salvar e carregar; arquivo jogadores.csv.
| 5. Documentação e comparação | |B |Cabeçalho de Fliperama.java e documentação deste relatório.