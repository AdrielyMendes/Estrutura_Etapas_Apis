# Etapa 5

A Base de Tudo - Comunicação com o Banco via SQL Puro

### Problema

Os dados viviam em memória temporária (array). Ao reiniciar o servidor, os dados desapareciam.
Necessidade de persistência permanente e segura.

### Solução

Conectar a API a um banco PostgreSQL na nuvem e refatorar o `Repository` para executar **CRUD** com SQL puro usando queries parametrizadas.

### Conceito

* **PostgreSQL:** Banco relacional robusto e confiável.
* **SQL (Structured Query Language):** Linguagem padrão para manipular bancos relacionais.
* **Connection String:** URL para conectar a aplicação ao banco.
* **Driver (node-postgres):** Tradutor entre Node.js e PostgreSQL.
* **SQL Injection & Queries Parametrizadas:** Segurança ao separar dados de comandos SQL.

### Benefícios

* Persistência real: dados sobrevivem a reinícios do servidor.
* Código organizado: `Repository` centraliza operações com o banco.
* Segurança: evita SQL Injection usando queries parametrizadas.
* Reutilização: conexão com o banco é compartilhada entre módulos.
* Clareza: controllers e services continuam limpos e desacoplados.

### Resumo

Antes: dados em memória volátil, sem persistência.
Agora: SQL puro com queries parametrizadas, banco PostgreSQL na nuvem, dados persistentes e seguros.
Impacto: aumenta confiabilidade, segurança, manutenção e escalabilidade da aplicação.
