# Documentação do SchoolSync

Diagramas e modelo de dados do SchoolSync. Tudo aqui foi conferido contra o código da API (entidades JPA, controllers e services).

## Diagrama de casos de uso

Quem usa o sistema e o que cada um pode fazer. Líder da sala, Líder do grupo e Administrador são alunos e herdam os casos de uso do Aluno.

![Diagrama de casos de uso](diagrama-casos-de-uso-schoolsync.png)

## Diagrama de classes

As entidades JPA da API, com atributos, métodos, composições (◆) e associações (→).

![Diagrama de classes](diagrama-classes-schoolsync.png)

## Modelo de dados

As 17 tabelas do PostgreSQL com tipos, chaves e restrições. As linhas usam a notação pé de galinha:

| Símbolo | Significa |
| --- | --- |
| `‖` | exatamente um |
| `o\|` | zero ou um |
| `o<` | zero ou muitos |
| `\|<` | um ou muitos |

![Modelo de dados](modelo-dados-schoolsync.png)

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `schoolsync.dbml` | Modelo do banco em DBML, com uma nota em cada coluna. Abre no [dbdiagram.io](https://dbdiagram.io). |
| `schoolsync.sql` | O mesmo modelo em SQL do PostgreSQL, gerado a partir do DBML. |
| `*.drawio` | Os diagramas editáveis no draw.io: abra o arquivo em [app.diagrams.net](https://app.diagrams.net) ou na extensão Draw.io Integration do VS Code. Depois de editar, exporte o PNG de novo. |
| `*.svg` | Os diagramas em SVG, que geram os `.png` desta página. |

O banco da API é criado e atualizado pelo Hibernate (`ddl-auto: update`), então o `schoolsync.sql` serve de referência e para montar um banco igual do zero. Se o DBML mudar, gere o SQL de novo a partir dele (pelo dbdiagram.io, em *Export > PostgreSQL*, ou com `npx @dbml/cli dbml2sql schoolsync.dbml --postgres`).
