# 🛡️ Ransomware-Resistant Database Backup Strategy

## 📖 Overview
This project implements a **3-2-1 Backup Strategy** for PostgreSQL databases, utilizing **MinIO Object Storage** with **Object Locking (WORM)** technology to ensure data immutability against Ransomware attacks.

## 🏗️ Architecture
- **Source:** PostgreSQL Database (Production).
- **Storage:** MinIO Object Storage (Docker Container).
- **Mechanism:** 1. Automated Bash script dumps database via `pg_dump`.
  2. Encrypts the backup file using GPG (simulated).
  3. Uploads to MinIO bucket with `Compliance Mode` retention (cannot be deleted/overwritten for X days).

## 🛠️ Tech Stack
- **Database:** PostgreSQL 16
- **Storage:** MinIO
- **Containerization:** Docker & Docker Compose
- **Scripting:** Bash Shell

## 🚀 Usage (Work in Progress)
```bash
# Clone the repository
git clone [https://github.com/ATishere/secure-db-backup-strategy.git](https://github.com/ATishere/secure-db-backup-strategy.git)

# Start services
docker-compose up -d
