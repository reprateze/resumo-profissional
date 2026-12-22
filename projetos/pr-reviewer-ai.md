# PR Reviewer AI (TCC)

Ferramenta que revisa pull requests de projetos em Python com apoio de IA, com foco em encontrar defeitos. Foi meu trabalho de conclusão de curso em Ciência da Computação na UNIFENAS, feito em grupo com três colegas.

Código: [github.com/reprateze/Pr-reviewer](https://github.com/reprateze/Pr-reviewer)

## O problema

A revisão de código costuma parar em questões superficiais, como nome de variável e formatação, e deixa defeitos passarem. Queríamos saber se um modelo de linguagem consegue apontar defeitos que existem de fato ou se só escreve um texto convincente sobre o código.

## Como funciona

1. Quando um pull request é aberto ou atualizado, o GitHub Actions chama a API da ferramenta, feita em FastAPI.
2. A API busca os arquivos alterados no GitHub e usa a árvore sintática do Python (AST) para separar as funções modificadas.
3. A ferramenta reúne o contexto de cada função: dependências, testes existentes e trechos parecidos do repositório, encontrados por busca vetorial (RAG).
4. O Google Gemini recebe esse material e devolve riscos, casos de borda e cenários de teste.
5. O resultado vira um comentário de revisão no pull request, preso à linha alterada quando possível.
6. O desenvolvedor avalia a sugestão com `/rate bom` ou `/rate ruim`. As bem avaliadas servem de exemplo nas análises seguintes.

Enviar só as funções alteradas, e não o repositório inteiro, mantém o pedido curto e concentrado no que mudou.

## Como avaliamos

Comparamos as respostas da ferramenta com defeitos conhecidos. Dois integrantes do grupo julgaram cada resposta separadamente, às cegas, e resolveram as divergências por consenso.

| Cenário | Análises julgadas | Resultado |
|---|---|---|
| Dois repositórios do grupo, com defeitos simples | 34 | apontou 27 dos 28 casos com defeito |
| Scrapy, projeto de código aberto, com defeitos reais | 11 | apontou 1 dos 6 defeitos |

O primeiro número precisa de contexto. Muitos dos 28 casos repetem o mesmo defeito, e parte das análises pode ter recebido como exemplo uma resposta anterior sobre ele. No Scrapy, 7 das 11 respostas foram classificadas como enganosas.

## O que aprendemos

- A ferramenta foi bem em defeitos simples e localizados e teve dificuldade com os defeitos reais do Scrapy, que envolvem concorrência e código espalhado em vários arquivos.
- Avaliar só nos próprios repositórios faz a ferramenta parecer melhor do que é.
- Depender de um provedor gratuito de IA custa caro em disponibilidade: em um dos repositórios, 56% das análises não produziram resultado.
- As amostras são pequenas e nós mesmos participamos do julgamento, então os números indicam uma direção e não uma taxa geral de acerto.

## Tecnologias

Python, FastAPI, Pytest, Google Gemini, API do GitHub, GitHub Actions, SQLModel, PostgreSQL (Supabase) e Render. Os principais módulos são cobertos por testes automatizados.
