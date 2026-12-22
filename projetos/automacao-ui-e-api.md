# Automação de testes de UI e API

Projeto de portfólio com testes automatizados para o [automationexercise.com](https://www.automationexercise.com/), um e-commerce feito para praticar automação.

Código: [github.com/reprateze/QA-e2e-automation](https://github.com/reprateze/QA-e2e-automation)

## O que é testado

| Camada | Cobertura |
|---|---|
| Interface | navegação, cadastro, login, produtos, carrinho, checkout e pagamento |
| API | marcas, produtos e usuários, com cenários válidos e inválidos |

## Como foi organizado

- **Page Object Model:** cada página tem uma classe com seus seletores e ações. Se um botão muda, a correção fica em um arquivo.
- **Um cliente por recurso da API:** os testes não precisam conhecer os detalhes das requisições.
- **Validação de contrato:** o Pydantic confere o formato inteiro da resposta. Se um campo muda de tipo, o teste acusa.
- **Testes isolados:** cada teste de interface abre um contexto novo no navegador, sem herdar a sessão do anterior.
- **Dois grupos de execução:** `smoke` roda os fluxos críticos em pouco tempo e `regression` faz a cobertura ampla, com casos de borda e negativos.

Cada execução gera um relatório HTML. Para investigar uma falha, também é possível gravar vídeo, captura de tela e trace do Playwright.

## Próximos passos

Falta executar os testes de API e a verificação de código no GitHub Actions a cada alteração e melhorar a geração de e-mails únicos nos testes de API.

## Tecnologias

Python, Playwright, Pytest, requests, Pydantic e ruff.
