# World Cup Database

A PostgreSQL database project containing information about World Cup teams, goals, rounds, and years.

## Features

- Relational database design
- Primary and foreign keys
- Unique constraints
- Sequences and SERIAL behavior
- Inserting data with bash scripting
- Reads file and pipes output to a while loop
- Prints data to the terminal about teams and the games
- Uses Aggregate functions and union
- PostgreSQL schema export with pg_dump

## Tables

### Teams
Stores information about team names.

### Games
Stores information about games played in the World Cups.

## Relationships

Each winner or opponent in the games table corresponds to a team in the teams table.

## Technologies Used

- PostgreSQL
- psql
- SQL

## Importing the Database

```bash
psql -U postgres -d worldcup -f worldcup.sql
```

---

# Author
- Shijie Dong
- June 14 2026
