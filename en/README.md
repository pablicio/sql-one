# SQL One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/sql-one"><img src="../docs/covers/sql-one-en.png" alt="Capa SQL One" width="280"></a>
</p>


Forty-eight Drogarias Santa Rita pharmacies, a 1.2-million-row spreadsheet and a bank meeting on 15 March. Real SQL: the JOIN that multiplies, NULL that is not zero, the UPDATE without WHERE, the execution plan.

<p align="center">
  [![Preview](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/sql-one)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HQ4YCQMJ)
</p>

## Architecture

```mermaid
flowchart LR
  PLAN[Planilha] --> PG[(PostgreSQL)]
  PG --> JOIN[Junções]
  JOIN --> IDX[Índices]
  IDX --> REUNIAO[Reunião com o banco]
```


## How to follow the book

The e-book teaches; this folder lets the program run. Open `../pt`, build the image and start a shell. Each chapter has an examples folder — the file **as it stood at that point in the story**, not the finished system.

```bash
cd ../pt
docker compose up
# PostgreSQL (and the scripts in dados/) start with compose
```

In PowerShell the volume is `"${PWD}:/projeto"`. The final project, when present, is the whole system at the last chapter — useful once you have built the pieces.


Portuguese sources live in [`pt/`](../pt/). Chapter folders follow the book; `projeto-final/`, when present, is the system at the last chapter.

## How this book connects

- **[Java One](../../java-one/en/README.md)** — JPA writes this SQL — the book teaches you to read it
- **[Python One](../../python-one/en/README.md)** — SQLAlchemy does the same
- **[PHP One](../../php-one/en/README.md)** — PDO and Eloquent rest on this
- **[C# One](../../c-sharp-one/en/README.md)** — EF Core does the same
- **[Docker One](../../docker-one/en/README.md)** — the compose file that starts this PostgreSQL

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
