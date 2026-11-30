# PedidoDireto (DeliveryFácil) — Projeto Integrador

Sistema de delivery próprio para restaurantes de pequeno e médio porte: controla pedidos, clientes, cardápio e entregas, reduzindo a dependência de marketplaces (ex.: iFood) e do controle manual por WhatsApp/telefone.

**Disciplinas integradas:** Banco de Dados Aplicado · Estrutura de Dados · Programação Orientada a Objetos · Arquitetura de Software e IHM
**Professor:** Fred

## Equipe

| Disciplina | Integrantes |
|---|---|
| Estrutura de Dados | Matheus Alves |
| Banco de Dados | Caio Cardoso, Thayanne Fernanda |
| POO | Thayanne Fernanda, Fernando Alves |
| Arquitetura de Software e IHM | Bruno Nicácio de Lima, Ana Paula Lemos |

## Estrutura do repositório

| Pasta | Conteúdo |
|---|---|
| [`estrutura-de-dados/`](estrutura-de-dados/) | Cadastro em C: fila encadeada com struct, CRUD, Insertion Sort, busca binária e persistência em `.txt` |
| [`api-e-banco-de-dados/`](api-e-banco-de-dados/) | API REST em Java 21 + Spring Boot com SQL Server (Docker). Scripts SQL e dicionário de dados em `database/` |
| [`documentacao/`](documentacao/) | Documento de Visão, Ficha Técnica, Modelo de Negócio, roteiro e fluxos de telas, guia de estilo |

## Links

- **Protótipo navegável (Figma):** https://www.figma.com/proto/OcGAN1xlMjN4ytvkyPDboh/PedidoDireto?node-id=0-1&t=1q87L2RWA4CSNyo0-1
- **Documento de Banco de Dados (Google Docs):** https://docs.google.com/document/d/1DmZTy7hVqVBwiTsElMh1glrjl13a86JHIbCW8ybXJGE/edit?usp=sharing
- **Apresentação (Google Slides):** https://docs.google.com/presentation/d/12Uqrt2ARXRqOSG_pPO8JOnhEYyWYvEyCSCRL3mvM11c/edit?usp=drivesdk
- Repositórios de origem: [bruno-nicacio/PedidoDireto---Projeto-Integrador](https://github.com/bruno-nicacio/PedidoDireto---Projeto-Integrador) (Estrutura de Dados) · [thayanneregoo/pi](https://github.com/thayanneregoo/pi) (API e Banco de Dados)

## Como executar

**Estrutura de Dados (C):**

```
cd estrutura-de-dados
make
./cadastro
```

**API e Banco de Dados (Java + SQL Server):** veja o [README da API](api-e-banco-de-dados/README.md). Com Docker instalado:

```
cd api-e-banco-de-dados
docker compose up --build
```
