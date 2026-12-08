# SQL One

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/sql-one"><img src="docs/covers/sql-one.png" alt="Capa SQL One" width="280"></a>
</p>


Quarenta e oito farmácias da Drogarias Santa Rita, uma planilha de 1,2 milhão de linhas e uma reunião com o banco em 15 de março. SQL de verdade: JOIN que multiplica, NULL que não é zero, o UPDATE sem WHERE, o plano de execução. PostgreSQL na página; MySQL, SQLite, SQL Server e Oracle ao lado, quando a diferença importa.

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/sql-one)
  [![Amazon](https://img.shields.io/badge/Amazon-comprar-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0HQ4YCQMJ)
</p>

## Arquitetura

```mermaid
flowchart LR
  PLAN[Planilha] --> PG[(PostgreSQL)]
  PG --> JOIN[Junções]
  JOIN --> IDX[Índices]
  IDX --> REUNIAO[Reunião com o banco]
```


## Como acompanhar o livro

O e-book ensina; esta pasta deixa o programa rodando. Entre em `pt`, construa a imagem e abra um terminal nela. Cada capítulo do livro tem uma pasta de exemplos — a versão do arquivo **naquele ponto da história**, não a versão final.

```bash
cd pt
docker compose up
# PostgreSQL (e os scripts em dados/) sobem com o compose
```

No PowerShell o volume é `"${PWD}:/projeto"`. O projeto final, quando existe, é o sistema inteiro no estado do último capítulo — útil para ver o desenho completo depois de ter construído as peças.


O código em português está em [`pt/`](pt/). `capitulos/` acompanha o livro; `projeto-final/`, quando existe, é o sistema no último capítulo.

## Com quem este livro conversa

- **[Java One](../java-one/)** — o JPA escreve este SQL — o livro ensina a lê-lo
- **[Python One](../python-one/)** — o SQLAlchemy idem
- **[PHP One](../php-one/)** — PDO e Eloquent apoiam o pé aqui
- **[C# One](../c-sharp-one/)** — EF Core idem
- **[Docker One](../docker-one/)** — o compose que sobe este PostgreSQL

## Licença

O código é MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
