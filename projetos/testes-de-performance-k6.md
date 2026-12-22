# Testes de performance com k6

Estrutura de testes de performance que montei do zero em uma experiência profissional anterior, cobrindo 137 endpoints de API.

O código pertence à empresa. Por isso, este texto descreve a abordagem e não traz nomes de sistemas, clientes ou resultados medidos.

## O problema

Teste funcional mostra se uma requisição responde certo. Ele não mostra o que acontece quando muita gente usa o sistema ao mesmo tempo ou quando ele fica horas sob uso contínuo.

## Os quatro cenários

| Cenário | Como funciona | Pergunta que responde |
|---|---|---|
| Carga | volume de uso esperado | o sistema aguenta o dia a dia? |
| Estresse | aumento além do limite esperado | em que ponto ele quebra e como se recupera? |
| Pico | subida repentina de usuários | ele suporta uma entrada em massa? |
| Resistência | uso contínuo por muito tempo | há degradação ou vazamento de memória? |

## Como ler os resultados

As métricas mais úteis nesse tipo de teste são o tempo de resposta, a quantidade de requisições por segundo e a taxa de erro.

Para o tempo de resposta, o P95 costuma dizer mais que a média. Um P95 de 800 ms significa que 95% das requisições responderam em até 800 ms. A média pode parecer boa e esconder justamente os usuários que esperaram mais.

## O que aprendi

Performance não fazia parte da minha rotina. Precisei estudar a ferramenta e os tipos de teste antes de organizar os cenários para tantos endpoints.

## Tecnologias

k6 e JavaScript.
