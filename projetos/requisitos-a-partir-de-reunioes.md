# Requisitos a partir de reuniões

Ferramenta que transforma a transcrição de uma reunião em um documento de levantamento de requisitos, para o analista revisar sem precisar assistir à gravação de novo.

Código: [github.com/reprateze/skill-v4](https://github.com/reprateze/skill-v4)

## O problema

Escrever requisitos depois de uma reunião longa toma tempo, e detalhes ditos de passagem se perdem. Pedir o resumo direto a uma IA é rápido, mas fica difícil saber o que foi dito e o que ela inventou.

## Como funciona

1. Um script numera as falas e retira ruídos, como cumprimentos e testes de áudio.
2. Outro troca nomes, termos sigilosos e dados de contato por marcadores antes do envio à IA.
3. O Gemini lê a reunião e responde em três etapas: requisitos e pendências, critérios de aceite, e escopo.
4. A cada etapa, scripts conferem se os trechos citados existem na transcrição. O que falha volta para correção.
5. O documento final, em Markdown e Word, é montado por script, sem IA.
6. O analista revisa. Ele também pode pedir uma segunda leitura, em uma conversa nova, que só aponta problemas e não altera o documento.

Cada requisito leva à fala que o originou, com o horário aproximado. A IA copia o trecho e o script localiza a fala, o que impede uma citação inexistente de passar.

## Como testei

Escrevi uma reunião fictícia com um gabarito dos itens que deveriam aparecer e das armadilhas que poderiam induzir a IA ao erro. Em uma rodada com uma versão anterior do fluxo, os 46 itens esperados foram recuperados, sem nenhuma informação inventada. Um item saiu com o status errado.

## Limites

- Os scripts conferem se a citação existe. Se a interpretação está certa, quem decide é o analista.
- A anonimização depende da lista de nomes e termos preenchida antes do envio.
- A segunda leitura independente foi testada localmente, mas ainda falta medi-la com o Gemini.
- O resultado dos 46 itens vem de uma única rodada.

## Tecnologias

Python (só biblioteca padrão), Google Gemini e skills de IA.
