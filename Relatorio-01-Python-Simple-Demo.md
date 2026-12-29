# Relatório Técnico — Python: Simple Demo

**Organização:** Nexguard Security  
**Trilha:** Desenvolvimento e Automação para Cibersegurança  
**Plataforma:** TryHackMe  
**Laboratório:** [Python: Simple Demo](https://tryhackme.com/room/pythonsimpledemo)  
**Data de conclusão/publicação informada:** 28/12/2026  
**Status:** Concluído

---

## 1. Visão geral

O laboratório **Python: Simple Demo** apresenta os fundamentos da linguagem Python por meio da construção de um programa interativo de adivinhação de números (*Guess the Number*).

A atividade introduz três conceitos centrais de programação: variáveis, estruturas condicionais e iterações. O exercício utiliza esses elementos em conjunto para receber dados do usuário, avaliar cada tentativa e repetir a interação até que a condição de encerramento seja atingida.

## 2. Objetivo

Compreender a estrutura de um programa básico em Python e observar como elementos fundamentais da linguagem podem ser combinados para implementar uma lógica interativa.

Ao final do laboratório, os principais objetivos de aprendizagem são:

- compreender o uso de variáveis;
- utilizar estruturas condicionais para tomar decisões;
- entender o funcionamento de laços de repetição;
- acompanhar o fluxo de execução de um programa simples.

## 3. Estrutura do laboratório

A sala é organizada nas seguintes etapas:

1. **Introduction** — apresentação da linguagem Python e do exercício prático.
2. **Variables** — armazenamento de valores utilizados pelo programa.
3. **Conditional Statements** — avaliação de condições para comparar a tentativa do usuário com o valor esperado.
4. **Iterations** — repetição das tentativas enquanto o objetivo não for alcançado.
5. **Conclusion** — encerramento e revisão dos conceitos apresentados.

## 4. Atividade prática: Guess the Number

O exercício proposto consiste em um jogo no qual o programa escolhe secretamente um número entre 1 e 20. O usuário informa tentativas até acertar.

A lógica descrita no laboratório pode ser resumida da seguinte forma:

1. O programa define um número secreto.
2. O usuário informa um palpite.
3. O programa compara o palpite com o número secreto.
4. Se o palpite for menor, informa que a tentativa está abaixo do valor.
5. Se o palpite for maior, informa que a tentativa está acima do valor.
6. O processo se repete até o usuário acertar.
7. Ao acertar, o programa encerra a sequência e informa a quantidade de tentativas.

Esse fluxo demonstra como entrada de dados, comparação de valores e repetição trabalham em conjunto.

## 5. Conceitos técnicos

### 5.1 Variáveis

Variáveis permitem armazenar informações que serão utilizadas durante a execução do programa. No contexto do exercício, valores como o número secreto, o palpite informado e a quantidade de tentativas precisam ser representados e atualizados.

### 5.2 Estruturas condicionais

Estruturas como `if`, `elif` e `else` permitem direcionar a execução de acordo com o resultado de uma comparação.

No jogo, as condições determinam se o palpite está abaixo, acima ou corresponde ao número secreto.

### 5.3 Iterações

O laço `while` permite repetir um bloco de instruções enquanto uma condição permanecer verdadeira. No exercício, ele representa a repetição das tentativas até que o usuário encontre o número correto.

### 5.4 Entrada e conversão de dados

O jogo também demonstra a necessidade de receber a entrada do usuário e trabalhar com ela em uma comparação numérica. Em Python, a função `input()` retorna texto; por isso, quando a entrada será comparada como número inteiro, é necessário realizar a conversão apropriada, como com `int()`.

## 6. Relação com cibersegurança

Embora seja um laboratório introdutório de programação, os conceitos apresentados são úteis como base para atividades técnicas de segurança da informação.

- **Automação:** variáveis e estruturas de repetição são componentes comuns em scripts que processam várias entradas ou registros.
- **Análise de dados:** condicionais permitem classificar informações de acordo com critérios definidos.
- **Tratamento de entradas:** compreender como dados são recebidos e convertidos ajuda a desenvolver programas mais previsíveis e a reconhecer a importância da validação de entradas.
- **Fundamentos para scripts:** a lógica aprendida serve de base para estudos posteriores de automação, análise de arquivos e ferramentas de apoio à segurança.

Essas aplicações representam possibilidades de utilização dos fundamentos estudados; não significam que o laboratório tenha implementado ferramentas de segurança.

## 7. Competências trabalhadas

- Fundamentos da linguagem Python.
- Lógica de programação.
- Uso de variáveis.
- Estruturas condicionais.
- Laços de repetição (`while`).
- Entrada e conversão básica de dados.
- Compreensão do fluxo de execução de programas.

## 8. Resultado e evidências

A conclusão do laboratório foi informada pelo participante e divulgada em publicação no LinkedIn em **28/12/2026**.

**Escopo da evidência disponível:** a publicação confirma que o laboratório foi concluído. Não foram fornecidos neste relatório código-fonte próprio, capturas do terminal ou resultados adicionais de execução. Portanto, não são atribuídos ao participante comandos, implementações ou resultados que não estejam documentados.

## 9. Conclusão

O laboratório **Python: Simple Demo** oferece uma introdução prática à programação com Python. Por meio de um exercício simples e interativo, demonstra como variáveis, condicionais e iterações podem ser combinadas para resolver um problema.

Esse conhecimento estabelece uma base importante para avançar em programação e automação, competências que podem ser aplicadas futuramente em atividades de cibersegurança, especialmente na criação de scripts para apoiar tarefas repetitivas e no processamento de informações.

---

## Referência

- TryHackMe — [Python: Simple Demo](https://tryhackme.com/room/pythonsimpledemo)

**Nexguard Security**  
*Defesa estratégica. Segurança ofensiva.*
