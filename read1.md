


# SBOM Generation & Vulnerability Scanning using Syft, CycloneDX, and Grype

This document describes how to generate a **Software Bill of Materials (SBOM)** using **Syft**, merge multiple SBOMs using **CycloneDX**, and scan the final SBOM for vulnerabilities using **Grype**.

You can generate SBOMs using **either**:

* Source code repositories (all repos must be cloned locally), **or**
* Running Docker images (all target images must be running)

---

## Tool Installation

### 1. Install Syft

```bash
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh
```

Verify installation:

```bash
syft version
```

---

### 2. Install CycloneDX CLI

```bash
curl -sSfL https://github.com/CycloneDX/cyclonedx-cli/releases/latest/download/cyclonedx-linux-x64 \
  -o cyclonedx
chmod +x cyclonedx
sudo mv cyclonedx /usr/local/bin/
```

Verify installation:

```bash
cyclonedx --version
```

---

### 3. Install Grype

```bash
curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sh
```

Verify installation:

```bash
grype version
```

### 4. Install Trivy
```bash
# 1. Add Aqua Security GPG key & repository
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list

# 2. Update & Install
sudo apt-get update
sudo apt-get install -y trivy

```
---

## Option 1: Generate SBOM from Source Code Repositories

### Prerequisites

* All repositories **must be cloned locally**
* Run Syft from the **root directory** containing all repositories

### Generate SBOM for Each Repository

```bash
for repo in ~/repos/*/; do
  repo_name=$(basename "$repo")
  syft "$repo" -o cyclonedx-json > "syft-sbom-${repo_name}.cdx.json"
done
```

This command:

* Iterates over **each cloned repository**
* Generates one SBOM per repository
* Outputs SBOMs in **CycloneDX JSON** format

---
## Customizing Repository Location

If repositories are cloned in a different directory, update the path accordingly.

### Example: Custom Path

```bash
for repo in /opt/source-code/*/; do
  repo_name=$(basename "$repo")
  syft "$repo" -o cyclonedx-json > "syft-sbom-${repo_name}.cdx.json"
done
```

---

## Option 2: Generate SBOM from Running Docker Images

### Prerequisites

* All target Docker images **must be running**
* Docker daemon must be accessible

### Generate SBOM for Each Running Image

```bash
docker ps --format '{{.Image}}' | sort -u | while read image; do
  safe_name=$(echo "$image" | tr '/: ' '_')
  syft "$image" -o cyclonedx-json > "syft-sbom-${safe_name}.cdx.json"
done
```

This command:

* Generates one SBOM per image
* Stores SBOMs in CycloneDX JSON format

---

## Merge Multiple SBOMs into a Single Product SBOM

Once all individual SBOMs are generated, merge them into a single product-level SBOM.

```bash
cyclonedx merge \
  --input-files $(find . -name "syft-sbom-*.cdx.json") \
  --output-file product-sbom.cdx.json
```

---

## Vulnerability Scanning using Grype

Run Grype against the merged SBOM to generate a vulnerability report.

```bash
grype sbom:./product-sbom.cdx.json -o json > grype-report.json
```

### Output

* `product-sbom.cdx.json` → Consolidated SBOM
* `grype-report.json` → Vulnerability report in JSON format

---

## Summary of Generated Artifacts

| File Name               | Description                               |
| ----------------------- | ----------------------------------------- |
| `syft-sbom-*.cdx.json`  | Individual SBOMs per repo or Docker image |
| `product-sbom.cdx.json` | Merged product-level SBOM                 |
| `grype-report.json`     | Vulnerability scan report                 |

---

---

## Generate Customer-Facing Consolidated Report

After generating the merged SBOM and vulnerability scan report, a Python script is used to produce **consolidated JSON and HTML reports** that can be shared with customers.

---

### Prerequisites

* Python 3.x installed
* `product-sbom.cdx.json` generated
* `grype-report.json` generated

Ensure the script and input files are in the same directory.

---

### Input Files

The script expects the following inputs:

```python
SBOM_FILE = "./product-sbom.cdx.json"
GRYPE_FILE = "./grype-report.json"
```

---

### Run the Report Generator

```bash
python3 generate_report.py
```

---

### Output Files

The script generates the following customer-consumable artifacts:

| File Name                  | Description                                       |
| -------------------------- | ------------------------------------------------- |
| `consolidated-report.json` | Combined SBOM + vulnerability data in JSON format |
| `consolidated-report.html` | Human-readable HTML security report               |

---

## Vulnerability Scan

This repository supports two vulnerability scanning workflows:

1. **Local Trivy scan with consolidated HTML report**
2. **Docker Hub vulnerability scanning**

---

### Run Trivy Scan for a Single Image

You can scan an individual Docker image directly using Trivy:

```bash
trivy image <image-name>:<tag>
```

**Example:**

```bash
trivy image alpine:3.15
```

---

### Run Vulnerability Scan for All Images (Bash Script)

To scan the predefined set of Docker images, run:

```bash
bash vulnerability_docker_scan.sh
```

You will be prompted to choose the scan type:

#### Option 1: Trivy Scan

* Pulls the latest versions of all configured Docker images (`main-latest`)
* Runs Trivy vulnerability scans on each image
* Generates:

  * Per-image JSON reports
  * A **single consolidated HTML vulnerability report**

The final HTML report will be available at:

```
trivy-work/trivy-report.html
```

---

#### Option 2: Docker Hub Scan

* Pulls the latest versions of all configured Docker images
* Retags each image as:

  ```
  appsentinelsai/<image-name>:vul-check
  ```
* Pushes the retagged images to Docker Hub

The vulnerability scan results can then be viewed directly in **Docker Hub → Image → Security**.

---

### Prerequisites

Ensure the following tools are installed before running the script:

* `docker`
* `trivy` (required for Trivy scan option)
* `python3` (required for consolidated report generation)

---

### Notes

* The script always pulls the latest image before scanning or tagging
* Trivy scans use **vulnerability scanning only** (secret scanning disabled)
* The script is safe to run locally or in CI/CD pipelines
