# Testes E2E com agentes de IA e base de conhecimento

Fluxo de testes de ponta a ponta que estruturei em uma experiência profissional anterior, para um produto usado por vários clientes, cada um com seu ambiente.

O código pertence à empresa. Por isso, este texto descreve a abordagem e não traz nomes de clientes ou sistemas.

## O problema

Muita coisa se repetia: rodar os testes básicos todos os dias, verificar se uma correção tinha entrado para retestar e lembrar o histórico de cada cliente.

## Como funciona

1. Um agente coordenador divide a rodada de testes.
2. Agentes executores testam clientes diferentes em paralelo.
3. Antes de começar, eles consultam a base de conhecimento.
4. O coordenador confere as entregas com um critério de aceite definido antes da rodada.
5. Eu valido os achados no ambiente de homologação antes de qualquer registro de bug.
6. O que foi descoberto volta para a base e fica disponível na rodada seguinte.

Os testes automatizados usam Playwright, Python e Pytest, com Page Object Model: cada tela tem sua própria classe, e uma mudança na tela exige ajuste em um só lugar. O código comum às suítes dos clientes fica em um núcleo compartilhado.

## A base de conhecimento

São documentos em Markdown que os agentes leem e atualizam, com:

- o histórico de cada cliente;
- o catálogo de bugs já encontrados;
- um resumo semanal do que aconteceu.

Com ela, a rodada começa sabendo o que já falhou naquele cliente e o que precisa ser retestado.

## Rotinas e limites

Um teste básico roda diariamente, e outra rotina avisa quando há correção ou versão nova. A IA só é acionada quando existe novidade e não publica nada sozinha. O que ela aponta é hipótese até alguém reproduzir o problema.

## O que aprendi

O ganho veio mais do processo do que do modelo de IA: tarefa bem dividida, critério de aceite claro e histórico acessível. Também ficou evidente que a validação humana precisa fazer parte do fluxo desde o início.

## Tecnologias

Python, Playwright, Pytest, Azure Pipelines, Claude Code, Orca e Obsidian.
