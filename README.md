# TED---Algoritmos-e-estrutura-de-dados-II
Projeto Sistema de gerenciamento de biblioteca: Estrutura de dados linear e algoritmos em C#, referente ao Trabalho TED do curso de Engenharia da Computação - 4° Período da matéria de Algoritmos e estrutura de dados II.
Alunos: Gabriel Gonçalves Medeiros; Jefferson Bruno de Sousa Marcondes; Liriel de Morais Paes.
# Sistema de Biblioteca em C#

Aplicação de console desenvolvida em **C#** para gerenciamento de acervo de livros utilizando uma **estrutura de dados linear** (`List<Livro>`), **algoritmos clássicos de ordenação** com dois critérios distintos e **algoritmos de busca e seleção**.

## 📌 Objetivo do Projeto

Demonstrar de forma prática a aplicação de estruturas de dados lineares e algoritmos fundamentais em C#, permitindo cadastrar livros, alterar o status de empréstimo/devolução, ordenar o acervo e filtrar registros com leitura segura de entrada pelo terminal.

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** C#
- **Plataforma / Runtime:** .NET (Console Application)
- **Coleções:** `System.Collections.Generic` (`List<Livro>`)

## ⚙️ Funcionalidades

1. **Listar todo o acervo:** Exibe todos os livros cadastrados com código formatado (`D3`), título, autor, categoria, ano de publicação e status (`Disponível` ou `Emprestado`).
2. **Cadastrar novo livro:** Valida se o código informado já existe antes de inserir na lista linear.
3. **Ordenar por Título (Parâmetro 1 — Bubble Sort):** Ordena os livros em ordem alfabética (`A–Z`, ignorando maiúsculas/minúsculas) com otimização de parada antecipada (`trocou`).
4. **Ordenar por Ano de Publicação (Parâmetro 2 — Selection Sort):** Ordena os livros em ordem cronológica crescente (`AnoPublicacao`).
5. **Buscar livro por Código (Parâmetro 1 — Busca Linear):** Percorre a lista linear sequencialmente para localizar o livro pelo código e informa o índice encontrado.
6. **Selecionar por Categoria e Disponibilidade (Parâmetro 2 — Seleção):** Filtra os livros por categoria (ex.: `Computação`, `Literatura`, `Fantasia`, `Ficção`) e opcionalmente apenas os livros disponíveis.
7. **Registrar Empréstimo / Devolução:** Alterna o estado `Disponivel` de um livro pelo código.

## 🧩 Estrutura de Dados e Algoritmos

- **Estrutura de Dados Linear (`List<Livro>`):** Armazena os objetos `Livro` de forma sequencial, permitindo acesso por índice, inserção e percurso com laços `for`.
- **Bubble Sort (`OrdenarPorTitulo`):** Compara elementos adjacentes e realiza trocas até a lista ficar ordenada alfabeticamente, interrompendo mais cedo caso nenhuma troca ocorra em uma passagem.
- **Selection Sort (`OrdenarPorAno`):** Seleciona repetidamente o livro com menor ano de publicação na porção não ordenada e o posiciona no início daquela faixa.
- **Busca Linear (`BuscarPorCodigo`) e Seleção (`SelecionarPorCategoriaEDisponibilidade`):** Varrem a estrutura linear verificando correspondência exata de código ou combinação de critérios de categoria e disponibilidade.

## 🏗️ Organização das Classes

- **`Livro`:** Modelo da entidade com as propriedades `Codigo`, `Titulo`, `Autor`, `Categoria`, `AnoPublicacao` e `Disponivel`, construtor e sobrescrita de `ToString()`.
- **`AcervoBiblioteca`:** Gerencia a lista de livros, carrega dados iniciais de exemplo e concentra as operações de cadastro, listagem, ordenação, busca, seleção e alteração de disponibilidade.
- **`Program`:** Responsável pela interface de menu no console, leitura validada de inteiros (`LerInteiro`) e textos obrigatórios (`LerTextoObrigatorio`), e direcionamento das opções no loop principal.

## ▶️ Como Executar o Programa

1. Certifique-se de ter o **.NET SDK** instalado na sua máquina.
2. Abra o terminal na pasta do projeto (`SistemaBiblioteca`).
3. Execute o comando:

```bash
dotnet run
