# Etapa 6
Produtividade e Segurança com ORM Moderno (Drizzle)

### Problema

Escrever SQL puro em strings é verboso, propenso a erros de digitação e exige cuidado manual contra SQL Injection.
Dificulta produtividade e manutenção à medida que o projeto cresce.

### Solução

Substituir o SQL puro pelo **Drizzle ORM**, usando um query builder fluente e seguro, e gerenciar o schema do banco via **migrations** automáticas.
O repositório interage com o banco via Drizzle, mantendo controllers e services inalterados.

### Conceito

* **ORM (Object-Relational Mapper):** Abstração sobre o SQL, permitindo escrever queries em JavaScript/TypeScript com segurança e legibilidade.
* **Schema as Code:** Definição do banco diretamente em código.
* **Migrations:** Controle de versão do banco automatizado com drizzle-kit.

### Benefícios

* **Legibilidade:** Queries em JS/TS, sem strings SQL verbosas.
* **Segurança:** SQL Injection tratado automaticamente.
* **Produtividade:** Mapeamento automático de campos e retorno de registros.
* **Manutenção simplificada:** Mudanças de banco ou schema são gerenciadas centralizadamente.
* **Integração limpa:** Controllers e services não precisam mudar.

### Resumo

Antes: SQL puro e manipulação manual de queries.
Agora: Drizzle ORM com migrations automáticas, query builder seguro e código mais limpo e sustentável.
Impacto: aumenta clareza, produtividade, segurança, testabilidade e manutenção.

