# SQL One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


Quarenta e oito farmácias da Drogarias Santa Rita, uma planilha de 1,2 milhão de linhas e uma reunião com o banco em 15 de março. SQL de verdade: JOIN que multiplica, NULL que não é zero, o UPDATE sem WHERE, o plano de execução. PostgreSQL na página; MySQL, SQLite, SQL Server e Oracle ao lado, quando a diferença importa.

```mermaid
flowchart LR
  PLAN[Planilha] --> PG[(PostgreSQL)]
  PG --> JOIN[Junções]
  JOIN --> IDX[Índices]
  IDX --> REUNIAO[Reunião com o banco]
```


## Rodar

O livro está em pensarbem.com.br. Aqui é o laboratório: o código da página, na ordem dos capítulos. Nesta pasta, monte a imagem e abra um terminal.

```bash
cd .
docker compose up
# PostgreSQL (e os scripts em dados/) sobem com o compose
```

No PowerShell o volume fica `"${PWD}:/projeto"`. Quando tem `projeto-final/` (ou `projeto/`), é o sistema no último capítulo.


Documentação completa: [README da série](../README.md).
