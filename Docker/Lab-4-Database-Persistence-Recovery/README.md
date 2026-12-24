# Docker Lab 4: Database Persistence & Disaster Recovery

A hands-on Docker project demonstrating PostgreSQL deployment, persistent storage, database backups, and disaster recovery using Docker volumes and networks.


## Requirement 1: Create network labnet and volume labdata

**Command:**
sudo docker network create labnet

**Answer:**
Network labnet successfully created.

**Command:**
sudo docker volume create labdata

**Answer:**
Volume labdata successfully created.

## Requirement 2: Run PostgreSQL with no published port

**Command:**
sudo docker run -d --name db --network labnet -e POSTGRES_PASSWORD=bootcamp -v labdata:/var/lib/postgresql postgres:18-alpine

**Answer:**
PostgreSQL 18 Alpine container created. Container ID returned successfully. No host port was published.

**Verification command:**
sudo docker ps --filter name=db

**Answer:**
PostgreSQL container status is Up. Container port 5432 is available, but no host port is published.

## Requirement 3: Connect using a temporary client container

**Command:**
sudo docker run -it --rm --network labnet postgres:18-alpine psql -h db -U postgres

**Answer:**
Successfully connected to PostgreSQL using the container name db through Docker network DNS. The psql prompt postgres=# appeared. Exited using \q.

## Requirement 4: Create cities table and insert three cities

**SQL commands:**
CREATE TABLE cities (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO cities (name)
VALUES ('Peshawar'), ('Islamabad'), ('Lahore');

SELECT * FROM cities;

**Answer:**
Created cities table and inserted three records: Peshawar, Islamabad, Lahore. Verified using SELECT * FROM cities. Exited using \q.

## Requirement 5: Delete and recreate database container

**Delete command:**
sudo docker rm -f db

**New container command:**
sudo docker run -d --name db --network labnet -e POSTGRES_PASSWORD=bootcamp -v labdata:/var/lib/postgresql postgres:18-alpine

**Verification command:**
sudo docker run -it --rm --network labnet postgres:18-alpine psql -h db -U postgres

SELECT * FROM cities;

**Answer:**
Successfully deleted the old db container and created a new one using the same labdata volume. All three records (Peshawar, Islamabad, Lahore) survived. Docker volume preserved the database data.

## Requirement 6: PostgreSQL SQL backup

**Command:**
sudo docker run --rm --network labnet -e PGPASSWORD=bootcamp -v "$HOME/bootcamp/docker/backups":/backup postgres:18-alpine pg_dump -h db -U postgres -d postgres -f /backup/cities.sql

**Verification:**
ls -lh ~/bootcamp/docker/backups/cities.sql

**Answer:**
SQL backup successfully created at ~/bootcamp/docker/backups/cities.sql. File size: 2.0 KB.

**Volume backup command:**
sudo docker run --rm -v labdata:/source:ro -v "$HOME/bootcamp/docker/backups":/backup alpine:3 tar -czvf /backup/labdata.tar.gz -C /source .

**Verification:**
ls -lh ~/bootcamp/docker/backups/labdata.tar.gz

**Answer:**
Complete labdata volume backup created successfully. Archive size: 4.8 MB.

**Database restart:**
sudo docker start db

**Answer:**
Database container successfully restarted after the volume backup. Both SQL and full volume backups were created successfully.

## Requirement 8: Test without labnet

**Command:**
sudo docker run -it --rm postgres:18-alpine psql -h db -U postgres

**Error:**
could not translate host name "db" to address: Name does not resolve

**Answer:**
The temporary client used Docker's default bridge network while db was connected to labnet. The hostname db could not be resolved because automatic container-name DNS resolution is available on user-defined networks such as labnet. Both containers must use the same network.

## Requirement 7: Disaster Recovery — Restore database from volume backup

**Step 1: Delete database container**
sudo docker rm -f db

**Step 2: Delete original volume**
sudo docker volume rm labdata

**Step 3: Create a new volume**
sudo docker volume create labdata

**Step 4: Restore backup into new volume**
sudo docker run --rm \
-v labdata:/target \
-v "$HOME/bootcamp/docker/backups":/backup:ro \
alpine:3 \
tar -xzf /backup/labdata.tar.gz -C /target

**Step 5: Start PostgreSQL with restored volume**
sudo docker run -d --name db --network labnet \
-e POSTGRES_PASSWORD=bootcamp \
-v labdata:/var/lib/postgresql \
postgres:18-alpine

**Step 6: Verify recovered data**
sudo docker run -it --rm --network labnet postgres:18-alpine psql -h db -U postgres

SELECT * FROM cities;

**Answer:**
Successfully deleted the original database container and volume. Created a new volume and restored the physical backup labdata.tar.gz. Started PostgreSQL using the restored volume. Verified that all three records (Peshawar, Islamabad, Lahore) were recovered successfully.

