# SiKreator – Deployment Lab Prerequisites

Dokumen ini berisi prasyarat untuk menjalankan pipeline CI/CD, melakukan pemeriksaan keamanan aplikasi SiKreator, dan melakukan deployment ke Kubernetes. Dokumen ini hanya mencantumkan kebutuhan awal dan tidak berisi instruksi pengerjaan.

## 1. Initial Instructions

Sebelum memulai proses deployment, lakukan persiapan repository berikut:

1. Buat project baru di GitLab dengan nama `SiKreator-Username` (ganti `Username` dengan username masing-masing).
2. Saat membuat project, **uncheck** opsi `Initialize repository with a README.md`.
3. Clone repository SiKreator ke lingkungan kerja lokal.
4. Hapus remote `origin` bawaan repository SiKreator:

   ```bash
   git remote remove origin
   ```

5. Tambahkan remote `origin` yang mengarah ke project GitLab yang sudah dibuat:

   ```bash
   git remote add origin <URL_PROJECT_GITLAB>
   ```

6. Ketentuan dan konfigurasi selanjutnya dapat dilihat pada README.md yang tersedia di repository.

## 2. Application Overview

SiKreator merupakan aplikasi berbasis web dengan komponen utama berikut:

| Component | Technology | Purpose |
| --- | --- | --- |
| Frontend | React + Vite | Web application interface |
| Backend | Node.js + Express | REST API and application logic |
| ORM | Sequelize | Database access and management |
| Database | MySQL/MariaDB | Application data storage |

Deployment target: Kubernetes cluster.

## 3. Required Accounts and Access

| Service | Requirement |
| --- | --- |
| GitLab | Account with permission to access the project repository and manage CI/CD settings |
| GitLab Shell Runner | Active runner for source validation, SAST, SBOM, and container image build/push jobs |
| GitLab Kubernetes Runner | Active runner with network access to the Kubernetes API and permission to run deployment and runtime-security jobs |
| Container Registry | Account and credentials to push and pull SiKreator container images |
| DefectDojo | Instance URL, API token, and access to the designated Organization and Asset |
| Kubernetes | Access to the target cluster and deployment namespace |

## 4. Development and Build Requirements

| Requirement | Purpose |
| --- | --- |
| Git | Source code version control |
| Node.js | Runtime and build environment for the frontend/backend projects |
| npm | Dependency installation and application scripts |
| Jest | Automated testing and code coverage, if configured in the application repository |
| Docker Engine / Docker CLI | Building and validating container images |
| Container build tool | Build and package application images for the registry |
| Trivy | Container image vulnerability and misconfiguration scanning before registry publishing |

The frontend and backend must have their dependency manifests and lockfiles available in the repository. Required build and test scripts must also be defined in the relevant `package.json` files.

## 5. CI/CD Runner Requirements

| Runner | Required Capability | Intended Workloads |
| --- | --- | --- |
| Shell Runner | Access to source repository, required build tools, scanner tools, and container registry | Application checks, SAST, SBOM generation, image build, Trivy image scan, image security gate, and image push |
| Kubernetes Runner | Kubernetes executor or equivalent Kubernetes-capable execution environment; access to the target cluster | Kubernetes deployment, deployment verification, DAST execution, and runtime security validation |

Both runners must be registered with the GitLab project or group and available to the pipeline. Runner tags must be configured consistently with the jobs that use them.

## 6. Security Testing Requirements

| Tool / Service | Purpose | Required Output |
| --- | --- | --- |
| SAST scanner (e.g. Semgrep) | Static Application Security Testing against application source code | Machine-readable SAST report |
| SBOM generator (e.g. Syft) | Software Bill of Materials generation | SBOM file in a supported format |
| Trivy | Container image vulnerability scanning before the image is pushed to the registry | Machine-readable vulnerability scan report |
| OWASP ZAP | Dynamic Application Security Testing against the application deployed in Kubernetes | Machine-readable DAST report |
| DefectDojo | Centralized storage of SAST and DAST findings | Imported scan results associated with the designated Asset |
| Security Gate | Evaluate security findings and control whether the release may continue | PASS/FAIL result |

SAST, Trivy, and DAST reports, along with the SBOM, must be retained as GitLab CI/CD artifacts and made available to the relevant downstream jobs.

## 7. Kubernetes Environment Requirements

| Requirement | Description |
| --- | --- |
| Kubernetes cluster | Reachable target cluster for SiKreator deployment |
| Namespace | Dedicated namespace for the application and its related workloads |
| Kubernetes credentials | Kubeconfig or ServiceAccount-based access supplied securely to the deployment workload |
| RBAC | Permissions required to create, update, inspect, and manage the application's Kubernetes resources in the target namespace |
| Container Registry access | Kubernetes cluster must be able to pull private application images |
| Image pull secret | Required when the target cluster cannot authenticate to the private registry by another configured mechanism |
| Service | Internal or external application service endpoint for application access and DAST targeting |
| Ingress / Gateway | Required when the application must be reachable through an HTTP(S) hostname |
| Persistent storage | StorageClass/PersistentVolumeClaim when database or other stateful components require persistent data |
| ConfigMap and Secret | Runtime configuration and sensitive values must be supplied outside the container image |

The DAST scanner must be able to reach the candidate application deployed in the cluster. The scan target must be the running Kubernetes deployment, not a local development server.

## 8. Application Runtime Configuration

The following configuration categories must be available to the application at runtime. Exact variable names and values must follow the application's configuration and deployment manifests.

| Configuration | Requirement |
| --- | --- |
| Frontend API endpoint | Backend API URL reachable from the browser/client |
| Backend port and bind address | Application listening port and network binding |
| Database host, port, name, and credentials | Connection details for MySQL/MariaDB |
| Session configuration | Session secret and cookie-related settings where applicable |
| External integration credentials | API keys, OAuth credentials, and other integration secrets required by enabled features |
| Application environment | Production runtime mode and other required application settings |

Sensitive values must be stored in GitLab CI/CD variables and/or Kubernetes Secrets. They must not be committed to the repository or embedded in container images.

## 9. GitLab CI/CD Variables and Secrets

The following are configuration categories. Variable names should match the names referenced by the pipeline configuration.

| Variable / Secret | Purpose | Handling |
| --- | --- | --- |
| `REGISTRY_URL` | Private container registry endpoint | Visible |
| `REGISTRY_USER` | Registry authentication username | Masked where supported |
| `REGISTRY_PASSWORD` | Registry authentication password | Masked and protected |
| `DEFECTDOJO_URL` | DefectDojo instance URL | Visible |
| `DEFECTDOJO_TOKEN` | DefectDojo API authentication token | Masked and protected |
| `DEFECTDOJO_PRODUCT_ID` | ID of the designated DefectDojo Asset | Visible |


Do not place actual credentials, tokens, private keys, or passwords in this README or in the source repository.

## 10. DefectDojo Requirements

| Requirement | Description |
| --- | --- |
| DefectDojo instance | Reachable from the runner that performs scan imports |
| API token | Valid token with permission to create engagements and import scan results |
| Organization | Create an Organization named `SiKreator` in DefectDojo |
| Asset / Product | Create an Asset named `SiKreator-Dev` under the `SiKreator` Organization to receive SAST and DAST findings |
| SAST import | SAST report imported before the SAST Security Gate decision |
| DAST import | DAST report imported before the DAST Security Gate decision |

SAST and DAST results must be retained in DefectDojo even when the corresponding Security Gate fails.

## 11. Security Gate Policy

The pipeline must apply the security threshold defined for the lab:

| Critical Findings | Gate Result | Release / Deployment |
| ---: | --- | --- |
| `0` | PASS | May continue |
| `1` | PASS | May continue |
| More than `1` | FAIL | Must be blocked |

The SAST Security Gate must prevent the image build and registry publishing stages from continuing when the result is `FAIL`. After the image is built, Trivy must scan that exact image before it is pushed to the registry. A Trivy Security Gate must evaluate the scan result and block the registry push when the result is `FAIL`. The DAST Security Gate must prevent the candidate release from being promoted to the approved deployment when the result is `FAIL`.

The applicable vulnerability threshold for the Trivy Security Gate must follow the lab security policy. The Trivy scan report must remain available as a CI/CD artifact, including when the gate fails.

## 12. Network Connectivity

The environment must allow the required communication between:

- GitLab and both registered runners.
- Shell Runner and the source repository, package registries, scanner services, and container registry.
- Shell Runner and DefectDojo API.
- Kubernetes Runner and the Kubernetes API server.
- Kubernetes cluster nodes and the private container registry.
- DAST scanner and the candidate SiKreator application endpoint in Kubernetes.
- Application workloads and the database, n8n, and other required integration endpoints.
- Kubernetes Runner and DefectDojo API when DAST results are imported from that runner.

## 13. Expected Pipeline Scope

The deployment workflow is expected to cover the following capabilities:

1. Application testing and build validation.
2. SAST scanning and report generation.
3. SBOM generation.
4. SAST report import to DefectDojo.
5. SAST Security Gate evaluation.
6. Container image build after the SAST gate passes.
7. Trivy scan against the built container image.
8. Trivy Security Gate evaluation before registry publishing.
9. Push the image to the registry only when the Trivy Security Gate passes.
10. Candidate deployment to Kubernetes using the approved registry image.
11. DAST scanning against the running candidate deployment.
12. DAST report import to DefectDojo.
13. DAST Security Gate evaluation.
14. Promotion or retention of the approved deployment only when the DAST gate passes.

This README defines prerequisites only; it does not prescribe the implementation steps or the exact GitLab CI/CD job configuration.
