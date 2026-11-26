# Task 5: Database Persistence and Backup Strategy
**Full Name:** Felix Emeka Nwobodo

## 1. Database Persistence
MySQL uses the named Docker volume db_data mounted at /var/lib/mysql. This preserves database records when containers are recreated.

## 2. Backup Plan
The bookstore database backup includes Author, Book, Cart, Cartbook and Checkout.
Backups are stored on the EC2 host in backups/, outside the database container. The directory is excluded from Git.
Recommended schedule: daily backups, additional backups before deployments, and retention of 7 daily, 4 weekly and 6 monthly copies. Keep encrypted off-host copies for disaster recovery.

Verified backup: bookstore-20261125T133438Z-verified.sql
Backup timestamp: 25 November 2026, 13:34:38 UTC.

## 3. Backup Procedure
Use mysqldump with --single-transaction, --no-tablespaces, --routines and --triggers. Write the SQL output to the host backups/ directory.

## 4. Restore Procedure
Restore the SQL file by piping it into mysql in the database container. Use the application database credentials from .env without displaying them.
Verify the restore with: SELECT id, title FROM Book WHERE id = 1;

## 5. Restore Test
A verified full backup was created. Book ID 1 was selected for a controlled deletion after confirming it had zero Cartbook references. The backup was then used to restore the database. The expected record is 28 Summers by Elin Hildebrand.

## 6. Persistence Test
Use docker compose down followed by docker compose up -d. Do not use docker compose down -v. Verify that db_data still exists and the restored Book ID 1 record remains available after restart.

## 7. Operational Safety
Never commit .env or database credentials. Keep backups outside the database container, test restoration regularly, and preserve the named volume during routine maintenance.
