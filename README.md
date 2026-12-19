# Rastreador de Preços

![.NET 8](https://img.shields.io/badge/.NET-8-512bd4?logo=dotnet&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-ff6600?logo=rabbitmq&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?logo=docker&logoColor=white)
![Kong](https://img.shields.io/badge/Kong-API_Gateway-003459?logo=kong&logoColor=white)

> Cadastre um produto e o preço que você quer pagar. O sistema acompanha o valor e avisa quando ele chegar lá.

![Quadro branco com o fluxo numerado entre Principal, RabbitMQ, Scraper e Notificações](docs/images/fluxo-microsservicos.jpg)

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Como funciona](#como-funciona)
- [Como executar](#como-executar)
- [Endpoints](#endpoints)
- [Como foi o projeto](#como-foi-o-projeto)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Testes](#testes)
- [Próximos passos](#próximos-passos)
- [Autor](#autor)

## Sobre o projeto

Criei este sistema porque queria um projeto com **microsserviços** e um **API Gateway**, para colocar em prática o que estudo na pós-graduação. A ideia é simples de propósito: o foco está na arquitetura.

- Cadastro de produtos com URL, preço atual e preço-alvo
- Rastreamento automático de tempos em tempos, ou na hora, por um endpoint
- Coleta do preço pelos dados estruturados da página da loja
- Alerta quando o preço-alvo é atingido
- Três serviços independentes, que só conversam por filas

O alerta ainda é simulado: em vez de enviar um e-mail de verdade, o serviço de Notificações o escreve no log.

## Como funciona

```mermaid
flowchart LR
    U([Usuário]) --> K[Kong]
    K --> P[Principal]
    P <--> DB[(PostgreSQL)]
    P -- produtos-para-rastrear --> S[Scraper]
    S -- precos-coletados --> P
    P -- produto-notificado --> N[Notificações]
```

As setas com nome são filas do RabbitMQ.

1. Um agendador no **Principal** coloca todos os produtos cadastrados na fila.
2. O **Scraper** recebe cada produto e busca o preço na página.
3. O Scraper devolve o preço pela fila.
4. O **Principal** salva o preço e verifica se ele atingiu o alvo.
5. Se atingiu, o **Notificações** recebe o alerta e avisa o usuário.

## Como executar

**Pré-requisito:** [Docker](https://www.docker.com/). API, banco, filas e gateway sobem juntos.

```bash
git clone https://github.com/CarlosEM007/Rastreador-De-Precos-Hexagonal.git
cd Rastreador-De-Precos-Hexagonal
cp .env.example .env
docker compose up --build
```

| Serviço | Endereço |
| --- | --- |
| API, pelo gateway | http://localhost:8000/api/ManageProduct |
| Swagger | http://localhost:8000/swagger |
| Painel do RabbitMQ | http://localhost:15672 |

Cadastre um produto. O preço atual precisa ser maior que o preço-alvo:

```bash
curl -X POST http://localhost:8000/api/ManageProduct \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teclado","url":"https://exemplo.com/teclado","precoAtual":300,"precoAlvo":200}'
```

Depois, acompanhe os alertas:

```bash
docker compose logs -f notificador
```

### Preço simulado e preço real

| Modo | Comando | Preço | Intervalo |
| --- | --- | --- | --- |
| Desenvolvimento | `docker compose up --build` | Sorteado, sem acessar nenhuma loja | 1 minuto |
| Produção | `docker compose -f docker-compose.yml up --build` | Lido da página do produto | 5 minutos |

## Endpoints

| Método | Rota | O que faz |
| --- | --- | --- |
| `POST` | `/api/ManageProduct` | Cadastra um produto |
| `GET` | `/api/ManageProduct` | Lista todos |
| `GET` | `/api/ManageProduct/{id}` | Mostra um produto |
| `PUT` | `/api/ManageProduct/{id}` | Atualiza nome, URL e preço-alvo |
| `DELETE` | `/api/ManageProduct/{id}` | Remove |
| `POST` | `/api/ManageProduct/{id}/rastrear` | Rastreia agora. Responde `202`, porque o preço chega depois, pela fila |

## Como foi o projeto

Dividi o desenvolvimento em fases e só comecei cada uma quando a anterior funcionava de ponta a ponta:

1. **Monolito com Arquitetura Hexagonal:** uma base organizada antes de separar qualquer coisa.
2. **Docker e RabbitMQ:** tudo em containers, com a mensageria pronta para a divisão.
3. **Microsserviços:** Scraper e Notificações saíram do sistema principal.
4. **API Gateway:** o Kong virou a porta de entrada da API.

**Desafios**

- **RabbitMQ dentro da hexagonal:** o mais difícil foi controlar o fluxo das filas sem quebrar o isolamento da arquitetura.
- **Mensagens com falha:** uma mensagem ruim podia voltar para a fila para sempre. Agora, erros permanentes são descartados e as outras falhas têm só mais uma tentativa.
- **Saúde dos workers:** Scraper e Notificações não têm endpoint HTTP. Por isso, cada um atualiza um arquivo enquanto está conectado ao RabbitMQ, e o Docker verifica se ele é recente.

A história completa, com as decisões de cada fase, está em [Evolução do projeto](docs/evolucao-do-projeto.md).

## Tecnologias

- **C#** e **.NET 8** (Web API e Worker Services)
- **RabbitMQ**
- **PostgreSQL** com **Entity Framework Core**
- **Docker** e **Docker Compose**
- **Kong**, como API Gateway
- **xUnit** e **Moq**

## Arquitetura

Cada serviço tem a própria estrutura hexagonal. O núcleo define as portas, e os adaptadores cuidam do que está fora: HTTP, banco, filas e páginas das lojas.

<img src="docs/images/arquitetura-hexagonal.png" alt="Quadro branco com o núcleo no centro, as portas ao redor e os adaptadores ligados a API REST, persistência, RabbitMQ e Scraper" width="560">

| Parte | Projetos |
| --- | --- |
| **Principal** | `Bootstrap`, `Domain`, `Application` e os `Adapters` de REST, persistência, mensageria e agendamento |
| **Scraper** | `RastreadorDePreco.Scraper`, `Scraper.Application`, `Scraper.Adapters.Messaging` e `Adapters.Coletor` |
| **Notificações** | `RastreadorDePreco.Notificador` e os projetos `Notificador.*` |
| **Compartilhado** | `Contracts`, `Rastreador.Queues` e `Rastreador.Health` |

Alguns pontos do código:

- **`Produto.AtingiuPrecoAlvo`:** a regra principal fica no domínio, sem saber que existe fila ou banco.
- **`IColetorDePreco`:** o coletor real e o simulado usam a mesma porta, e uma configuração escolhe qual entra.
- **`ColetorHttp`:** lê o preço de JSON-LD e meta tags, que mudam menos que o visual da página.
- **`PrecoColetadoConsumer`:** mostra como as falhas de mensagem são tratadas.
- **`kong/kong.yml`:** as rotas do gateway ficam versionadas com o código.

## Testes

```bash
dotnet test RastreadorDePrecos.sln
```

São 41 testes unitários, que cobrem os três serviços e não precisam do Docker.

## Próximos passos

- Fila separada (*dead-letter queue*) para analisar mensagens descartadas
- Autenticação no gateway
- Histórico de preços
- Envio de e-mail de verdade

## Autor

**Carlos Eduardo Menegassi**

[GitHub](https://github.com/CarlosEM007) · [LinkedIn](https://www.linkedin.com/in/carlosemenegassi/)
