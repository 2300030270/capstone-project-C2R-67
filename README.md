# Application-Level Kubernetes Backup, Restore and Migration

**Capstone Project | B.Tech Computer Science and Engineering | Cluster A: Software Systems Engineering**
Koneru Lakshmaiah Education Foundation (Deemed to be University), Department of CSE | Academic Year 2026-2027

## About the Project

Kubernetes is widely used to run stateful applications, but a backup or restore that reports "Completed" does not prove that the application actually recovered. A restored workload may still have lost data, drifted in configuration, or stopped serving requests.

This project builds a Velero-based backup, restore and migration workflow for a stateful application (WordPress + MySQL) and adds an **independent verification layer** on top of it. After every restore, the layer compares the recovered application with its healthy baseline and classifies the result as **PASS**, **PARTIAL** or **FAIL**.

### How it works

1. **Capture baseline:** record functionality, persistent data (row count and SHA-256 checksum) and configuration of the healthy application.
2. **Backup:** create a Velero backup, stored in MinIO.
3. **Simulate failure:** break the application in the source cluster.
4. **Restore / migrate:** restore into the target cluster (`kind-recovery-target`).
5. **Verify:** run functionality, data-integrity and configuration checks and compare them with the baseline.
6. **Assess:** show the overall result, with the reason for each dimension, on the dashboard.

### Verification dimensions

| Dimension | What is checked |
|---|---|
| Functionality | HTTP probes of the restored application |
| Data integrity | Record count and SHA-256 checksum of the 30 seeded rows |
| Configuration | Kubernetes objects and settings compared with the baseline (Secrets by fingerprint only) |

The overall result is the least favourable of the three dimensions.

## Technology Stack

- **Frontend:** React (Vite)
- **Backend:** Spring Boot (Java 17, Maven)
- **Database:** MySQL
- **Kubernetes:** kind (two local clusters: `kind-recovery-demo` source, `kind-recovery-target` target)
- **Backup tools:** Velero, MinIO (S3-compatible storage)
- **Test application:** WordPress + MySQL
- **Other:** Docker, kubectl, shell scripts, GitHub Actions

## Repository Structure

```
.
├── code/            Complete project implementation
│   ├── .github/       CI workflows
│   ├── backend/       Spring Boot backend
│   ├── frontend/      React (Vite) frontend
│   ├── dashboard/     Recovery dashboard
│   ├── recovery-app/  Recovery application
│   ├── k8s/           Kubernetes manifests and seed.sql
│   └── scripts/       setup.sh, teardown.sh
├── report/          Final project report (PDF)
├── publications/    Paper manuscript and submission acknowledgement
└── README.md
```

## How to Run

**Prerequisites:** Docker, kind, kubectl, Velero CLI, Java 17, Maven, Node.js 18+

Open a terminal inside the `code` folder, then:

1. Set up the two kind clusters, MinIO, Velero, WordPress + MySQL, the 30 seeded rows and the dashboard MySQL:
   ```bash
   ./scripts/setup.sh
   ```
2. Start the backend:
   ```bash
   cd backend
   mvn spring-boot:run
   ```
3. In a new terminal, start the frontend:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
4. Open http://localhost:5173

### Demo order

Capture baseline, create backup, simulate failure, restore application, then read the verification results.

### Clean up

```bash
./scripts/teardown.sh
```

The 30 sample records are in the table `recovery_records` (see `code/k8s/seed.sql`). All test data is synthetic.

## Results (local prototype)

| Measure | Observed |
|---|---|
| Healthy baseline | 30 database rows |
| Velero backup | 22 of 22 items saved |
| Verification after restore | 3 of 3 checks passed (PASS) |
| Failure case | FAIL shown (application not responding, database not queryable, configuration mismatch) |
| Metrics view | 6 successful runs; latest run 8.2 s total (restore 2.0 s, verification 2.0 s) |

These are observations from the demonstrated prototype runs. They are **not** a statistically validated benchmark.