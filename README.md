# Universe Database

## Overview

This project contains a PostgreSQL database dump for a fictional universe database. The database was built to practice relational database design, foreign key relationships, and SQL data modeling across astronomical entities such as galaxies, stars, planets, moons, and asteroids.

The schema demonstrates how hierarchical relationships can be represented in a relational database, with galaxies containing stars, stars containing planets, and planets containing moons.

## Database Structure

The database includes the following tables:

- `galaxy`
- `star`
- `planet`
- `moon`
- `asteroid`

### Relationships

- Each **star** belongs to one **galaxy**
- Each **planet** belongs to one **star**
- Each **moon** belongs to one **planet**

Asteroids are stored as a separate entity and are not linked through the same hierarchy.

## Features

- PostgreSQL database dump
- Primary key and unique constraints
- Foreign key relationships between celestial objects
- Auto-incrementing ID sequences
- Sample data for galaxies, stars, planets, moons, and asteroids

## Example Data

The database includes sample entries such as:

- Galaxies: Milky Way, Andromeda, Triangulum
- Stars: Sun, Proxima Centauri, Sirius
- Planets: Earth, Mars, Jupiter, Neptune
- Moons: Moon, Europa, Ganymede, Titan
- Asteroids: Ceres, Vesta, Iris

## Technologies Used

- PostgreSQL
- SQL
- pg_dump

## How to Use

### Restore the database from the dump

```bash
psql -U your_username -f universe.sql
