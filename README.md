# Programação de Computadores

Este repositório reúne os exercícios, trabalhos práticos e atividades desenvolvidos na disciplina de **Programação de Computadores** do curso de **Tecnologia em Análise e Desenvolvimento de Sistemas** do Campus Pau dos Ferros - IFRN.

A disciplina foi a base para entender como transformar problemas em instruções, dados e algoritmos utilizando a linguagem **C++**.

## O que aprendi

### 1. Lógica de programação

- Interpretar problemas e dividir soluções em etapas.
- Construir algoritmos com entrada, processamento e saída.
- Representar decisões e repetições em blocos de comandos.
- Desenvolver raciocínio para resolver situações diferentes com uma mesma lógica.

### 2. Algoritmos e linguagem C++

- Criar programas com `main()`.
- Usar `iostream` para entrada e saída com `cin` e `cout`.
- Organizar instruções e compreender o fluxo de execução.
- Compilar e executar códigos no terminal ou em um compilador C++.

### 3. Dados e tipos

- Usar variáveis para armazenar informações durante a execução.
- Trabalhar com tipos como `int`, `float`, `double`, `bool`, `char` e `string`.
- Realizar operações aritméticas.
- Comparar valores com operadores relacionais.
- Compor condições com operadores lógicos como `&&`, `||` e `!`.

### 4. Estruturas de decisão

- Utilizar `if`, `else if` e `else`.
- Trabalhar com testes encadeados.
- Escolher alternativas com `switch`.
- Aplicar regras de negócio em categorias, validações e menus.

### 5. Estruturas de repetição

- Usar `for` para percorrer intervalos e coleções.
- Usar `while` para repetir comandos até alcançar uma condição.
- Validar entradas repetidamente.
- Controlar tentativas de acesso e bloquear ações após limites.
- Iterar sobre vetores e matrizes.

### 6. Estruturas de dados homogêneas

- Armazenar conjuntos de valores em vetores unidimensionais.
- Utilizar matrizes como vetores bidimensionais.
- Percorrer linhas e colunas com repetições aninhadas.
- Calcular somas, médias, máximos e mínimos.
- Pesquisar valores em coleções.
- Remover elementos consecutivos repetidos.
- Aplicar filtros e processar dados em lotes.

### 7. Funções e modularização

- Separar algoritmos em funções de responsabilidade específica.
- Criar funções para leitura, cálculo, validação e apresentação.
- Entender o uso de parâmetros.
- Passar valores por referência para permitir que uma função altere variáveis externas.
- Compreender a organização e o escopo das variáveis.

### 8. Manipulação de arquivos

- Ler dados externos com `ifstream`.
- Criar e atualizar arquivos com `ofstream`.
- Converter informações armazenadas em arquivos em matrizes.
- Gerar relatórios em arquivos de texto.
- Validar a abertura e criação de arquivos.
- Filtrar, limpar e corrigir dados antes de gravá-los novamente.

## Projetos e atividades realizadas

| Exercício | Conteúdo principal | Exemplos de práticas |
|---|---|---|
| Exercicio 1 | Entrada, saída e operadores | Soma, operações matemáticas e cálculos básicos |
| Exercicio 2 | Apresentação de dados | Nome, idade e informações pessoais |
| Exercicio 3 | Condições simples e operadores relacionais | Comparação de valores e seleção do maior número |
| Exercicio 4 | Estruturas condicionais | Categorias por idade e peso |
| Exercicio 5 | Estruturas de repetição | Sequências numéricas e repetições com `for` |
| Exercicio 6 | Fluxograma e controle de acesso | Validação de senha e controle de tentativas |
| Exercicio 7 | Funções matemáticas | Caixa e cálculo de raiz quadrada |
| Exercicio 8 | Problemas aplicados | CEP, qualidade e classificação de triângulos |
| Exercicio 9 | Matrizes | Soma de matrizes e processamento por linhas e colunas |
| Exercicio 10 | Funções com vetores | Média ponderada e filtro de brilho |
| Exercicio 11 | Vetores e fluxos práticos | Manipulação de dados conforme exercícios avaliativos |
| Exercicio 12 | Certificação de conhecimento | Autenticação, busca em vetor, fatorial e manipulação de matrizes |
| Exercicio 13 | Vetores e modularização | Exercícios práticos com organização em funções |
| Exercicio 14 | Matrizes e arquivos | Mapa térmico e análise meteorológica |
| Exercicio 15 | Matrizes e análise de dados | Cálculo da média de valores de uma imagem |
| Exercicio 16 | Projeto prático com matrizes e arquivos | Processamento de dados ambientais, médias, anomalias e limpeza de ruídos |
| Exercicio 17 | Vetores e matrizes aplicados | Estoque, mapeamento de grade e avaliação de filmes |

## Trabalhos práticos em destaque

### Sistema de dados ambientais

No [Exercicio 16](./Exercicio%2016/) desenvolvi um programa em C++ que:

- Lê uma matriz de dados ambientais de um arquivo.
- Calcula a média de cada região.
- Gera relatórios em arquivos de texto.
- Detecta valores anômalos.
- Corrige valores negativos.
- Atualiza uma matriz limpa em novos arquivos.

Este exercício integra matrizes, arquivos, funções, passagem de parâmetros e processamento de dados.

### Trabalho com imagens e matrizes

Nos exercícios que manipulam arquivos como [imagem.txt](./Exercicio%2015/imagem.txt), foram praticadas:

- Leitura do tamanho da matriz.
- Percurso de cada posição.
- Soma dos valores.
- Cálculo da média dos pixels ou elementos.

### Certificação de conhecimento

Na [atividade de certificação](./Exercicio%2012/) foram usados vetores, matrizes, funções e validações em um único programa, incluindo:

- Login por código e senha.
- Busca de um valor em vetor.
- Cálculo de fatorial.
- Geração de matrizes aleatórias.
- Soma da diagonal principal.

## Tecnologias utilizadas

- C++
- Biblioteca padrão `iostream`
- Biblioteca `fstream` para leitura e escrita de arquivos
- Biblioteca `string`
- Compiladores compatíveis com C++ e IDEs de terminal

## Como compilar e executar

Dentro da pasta de um exercício:

```bash
g++ arquivo.cpp -o programa
./programa
```

No Windows, com o ambiente configurado:

```powershell
g++ arquivo.cpp -o programa.exe
.\programa.exe
```

Alguns exercícios devem ser executados dentro da própria pasta porque usam arquivos como `atividade.txt`, `imagem.txt`, `dados_ambientais.txt` ou `prova.txt`.

## Competências desenvolvidas

Ao concluir a disciplina, desenvolvi uma base prática em:

- Decomposição de problemas.
- Construção de algoritmos.
- Programação estruturada em C++.
- Entrada e saída de dados.
- Operadores aritméticos, relacionais e lógicos.
- Condicionais e repetições.
- Vetores e matrizes.
- Funções e passagem de parâmetros por referência.
- Manipulação de arquivos.
- Validação de dados.
- Organização de soluções em módulos.

## Considerações finais

Esta disciplina foi importante para compreender o funcionamento básico de um programa e desenvolver a capacidade de transformar requisitos em código. Os exercícios avançaram de conceitos simples até integrações de vetores, matrizes, funções e arquivos, formando a base para estudos posteriores de estruturas de dados, banco de dados e desenvolvimento de sistemas.
