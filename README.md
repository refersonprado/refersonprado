<p align="center">
  <img src="assets/header.png" alt="Referson Prado — Backend Software Engineer · Java, PHP, Magento 2, RabbitMQ, AWS" width="100%" />
</p>

<p align="center">
  <em>Backend Software Engineer · Barueri, SP · E-commerce, Pedidos &amp; Filas Assíncronas</em>
</p>

<p align="center">
  <code>Java</code> • <code>Spring Boot</code> • <code>PHP</code> • <code>Magento 2</code> • <code>RabbitMQ</code><br/>
  <code>MySQL</code> • <code>Redis</code> • <code>Docker</code> • <code>AWS</code> • <code>GraphQL</code> • <code>REST APIs</code>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/refer/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NSAyMC40NWgtMy41NnYtNS41N2MwLTEuMzMtLjAyLTMuMDQtMS44NS0zLjA0LTEuODUgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjczdjIwLjU0QzAgMjMuMjMuNzkgMjQgMS43NyAyNGgyMC40NWMuOTggMCAxLjc4LS43NyAxLjc4LTEuNzNWMS43M0MyNCAuNzcgMjMuMiAwIDIyLjIyIDB6Ii8%2BPC9zdmc%2B&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.instagram.com/refersonprado/"><img src="https://img.shields.io/badge/Instagram-C23B5E?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
  <a href="mailto:prado.referson@gmail.com"><img src="https://img.shields.io/badge/prado.referson@gmail.com-1B2632?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### `01.` Spec do engenheiro

```yaml
role:       Backend Software Engineer
since:      2023
location:   Barueri - SP, Brazil
focus:
  - e-commerce de alto volume (Magento 2 / PHP)
  - sistemas de pedidos e pagamentos
  - integrações e processamento assíncrono (RabbitMQ)
  - APIs REST & GraphQL com foco em confiabilidade
stack:
  core:     [Java, Spring Boot, PHP, Magento 2]
  async:    [RabbitMQ, Redis]
  data:     [MySQL]
  infra:    [Docker, AWS]
```

### `02.` Arquitetura que eu vivo no dia a dia

- **E-commerce em escala:** módulos customizados e integrações críticas em **Magento 2 / PHP**, cuidando de performance, checkout e estabilidade em operação real.
- **Pedidos & pagamentos:** modelagem de fluxos sensíveis a estado, consistência de dados e rastreabilidade ponta a ponta.
- **Desacoplamento com filas:** processamento assíncrono com **RabbitMQ**, retries e isolamento de falhas para que integrações externas não travem o fluxo principal do usuário.
- **Ecossistema Java:** construção de serviços e APIs com **Java & Spring Boot**, containerizados com **Docker** e apoiados em **MySQL**, **Redis** e **AWS**.

### `03.` Fluxo assíncrono de referência

```mermaid
flowchart LR
    C[Checkout / API] -->|REST · GraphQL| S[Order Service]
    S --> Q{{RabbitMQ}}
    S --> R[(Redis Cache)]
    Q --> P[Payment Worker]
    Q --> I[Integration Worker]
    P --> DB[(MySQL)]
    I --> DB
```

### `04.` Projeto público

- [**order-custom-code**](https://github.com/refersonprado/order-custom-code) — módulo para **Magento 2** em PHP que gera automaticamente códigos identificadores personalizados para pedidos (`{Prefixo}-{AnoMês}-{IncrementId}-{QuantidadeTotal}`), com configuração no Admin, exibição no checkout/grid/detalhes, suporte a API e comando CLI retroativo.

<p align="center">
  <em>Desenhando sistemas simples o suficiente para entender e resilientes o suficiente para dormir tranquilo.</em> ☕
</p>
