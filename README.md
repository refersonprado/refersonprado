<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.png" />
    <img alt="Referson Prado — Backend Software Engineer. E-commerce, pedidos e filas assíncronas em escala." src="assets/header-light.png" width="100%" />
  </picture>
</p>

<p align="center">
  <em>Backend Software Engineer · Barueri, SP · E-commerce, Pedidos &amp; Filas</em>
</p>

<p align="center">
  <code>Java</code> • <code>Spring Boot</code> • <code>PHP</code> • <code>Magento 2</code> • <code>RabbitMQ</code><br/>
  <code>MySQL</code> • <code>Redis</code> • <code>Docker</code> • <code>AWS</code> • <code>GraphQL</code> • <code>REST APIs</code>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/refer/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NSAyMC40NWgtMy41NnYtNS41N2MwLTEuMzMtLjAyLTMuMDQtMS44NS0zLjA0LTEuODUgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjczdjIwLjU0QzAgMjMuMjMuNzkgMjQgMS43NyAyNGgyMC40NWMuOTggMCAxLjc4LS43NyAxLjc4LTEuNzNWMS43M0MyNCAuNzcgMjMuMiAwIDIyLjIyIDB6Ii8%2BPC9zdmc%2B&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.instagram.com/refersonprado/"><img src="https://img.shields.io/badge/Instagram-C23B5E?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
  <a href="mailto:prado.referson@gmail.com"><img src="https://img.shields.io/badge/prado.referson@gmail.com-0E7490?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### 🧠 Sobre mim

- ⚙️ **Back-end desde 2023**, construindo e evoluindo **e-commerces de alto volume** em **PHP / Magento 2** e serviços em **Java / Spring Boot**.
- 💳 Experiência prática com **sistemas de pedidos, pagamentos e integrações críticas**, com foco em consistência, observabilidade e estabilidade em produção.
- 🔁 Trabalho com **processamento assíncrono via RabbitMQ**, cache com **Redis**, persistência em **MySQL** e ambientes containerizados com **Docker** e **AWS**.

### 🔁 Fluxo assíncrono de referência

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

### 🛠️ Projetos

- [**order-custom-code**](https://github.com/refersonprado/order-custom-code): módulo para **Magento 2** em PHP que gera códigos identificadores personalizados para pedidos (`{Prefixo}-{AnoMês}-{IncrementId}-{QuantidadeTotal}`), com configuração no Admin, exibição no checkout/grid/detalhes, API e comando CLI retroativo.

<p align="center">
  <em>Sistemas simples para entender, resilientes para dormir tranquilo.</em> ☕
</p>
