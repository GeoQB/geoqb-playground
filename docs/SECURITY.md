# GeoQB Playground - Security Analysis & Recommendations

## Table of Contents
- [Executive Summary](#executive-summary)
- [Security Context](#security-context)
- [OWASP Top 10 Analysis](#owasp-top-10-analysis)
- [Data Security](#data-security)
- [Infrastructure Security](#infrastructure-security)
- [API Security Recommendations](#api-security-recommendations)
- [Privacy & Compliance](#privacy--compliance)
- [Security Best Practices](#security-best-practices)
- [Incident Response](#incident-response)
- [Security Checklist](#security-checklist)

## Executive Summary

**Project Type:** Data repository with geographic research data from OpenStreetMap
**Current Risk Level:** 🟢 **LOW** (Static data repository)
**Future Risk Level:** 🟡 **MEDIUM** (If processing pipeline deployed)

### Current Security Posture

✅ **Strengths:**
- Read-only data repository
- No sensitive personal information
- Public data sources (OpenStreetMap)
- Open-source license (Apache 2.0)
- No authentication/authorization needed for data access

⚠️ **Concerns:**
- Local-only Git server (127.0.0.1:47597)
- No deployment security controls
- Lacks CI/CD security scanning
- No dependency vulnerability monitoring
- Missing security documentation

### Key Recommendations

1. **Immediate:** Migrate to public Git hosting (GitHub/GitLab)
2. **Short-term:** Add dependency scanning and SAST tools
3. **Medium-term:** Implement API security controls
4. **Long-term:** Establish security monitoring and incident response

---

## Security Context

### Threat Model

#### Assets
- **Geographic Data** - OSM-derived feature locations (PUBLIC)
- **Population Data** - German census statistics (PUBLIC)
- **Processing Scripts** - Analysis and visualization code (FUTURE)
- **API Endpoints** - Data access services (FUTURE)
- **Infrastructure** - Servers, containers, databases (FUTURE)

#### Threat Actors
- **Low Skill Attackers** - Automated bots, script kiddies
- **Data Scrapers** - Unauthorized bulk data extraction
- **Malicious Users** - API abuse, resource exhaustion
- **Supply Chain Attacks** - Compromised dependencies

#### Attack Vectors
- **Git Repository** - Malicious commits, branch manipulation
- **Dependencies** - Vulnerable Python packages
- **API Endpoints** - Injection attacks, DDoS (if deployed)
- **Data Poisoning** - Malicious OSM data (upstream)
- **Infrastructure** - Container escapes, privilege escalation (if deployed)

### Data Classification

| Data Type | Classification | PII | Sensitivity |
|-----------|---------------|-----|-------------|
| OSM Feature Locations | PUBLIC | No | Low |
| SPARQL Queries | PUBLIC | No | Low |
| Graph Networks | PUBLIC | No | Low |
| Population Statistics | PUBLIC | Maybe | Low-Medium |
| City Coordinates | PUBLIC | No | Low |
| H3 Indexes | PUBLIC | No | Low |
| Visualizations | PUBLIC | No | Low |

**Note:** Population data is aggregated and anonymized (no individual records).

---

## OWASP Top 10 Analysis

### A01:2021 – Broken Access Control

**Current Status:** 🟢 **LOW RISK** (No access controls exist - data is public)

**Future Considerations (if API deployed):**

**Risks:**
- Unauthorized data access
- Resource exhaustion
- Bulk data extraction

**Recommendations:**

#### Rate Limiting
```python
# Using FastAPI with slowapi
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.get("/city/{city_name}/features")
@limiter.limit("100/minute")
async def get_features(request: Request, city_name: str):
    # ... implementation
```

#### API Authentication (Optional)
```python
from fastapi import Security, HTTPException
from fastapi.security.api_key import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key")

async def verify_api_key(api_key: str = Security(api_key_header)):
    if api_key not in valid_api_keys:
        raise HTTPException(status_code=403, detail="Invalid API key")
    return api_key

@app.get("/city/{city_name}/features")
async def get_features(city_name: str, api_key: str = Depends(verify_api_key)):
    # ... implementation
```

#### CORS Configuration
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],  # Specific origins only
    allow_credentials=True,
    allow_methods=["GET"],  # Read-only
    allow_headers=["*"],
)
```

### A02:2021 – Cryptographic Failures

**Current Status:** 🟢 **LOW RISK** (No sensitive data requiring encryption)

**Considerations:**
- All data is public (OpenStreetMap, census)
- No user credentials
- No payment information

**Recommendations:**

#### HTTPS Enforcement (if API deployed)
```python
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

# Force HTTPS
app.add_middleware(HTTPSRedirectMiddleware)
```

#### Secure Configuration Storage
```python
# Use environment variables, not hardcoded secrets
import os
from dotenv import load_dotenv

load_dotenv()

SOPHOX_API_KEY = os.getenv('SOPHOX_API_KEY')  # If needed
DATABASE_URL = os.getenv('DATABASE_URL')
```

#### .env.example
```bash
# Copy to .env and fill in values
SOPHOX_ENDPOINT=https://sophox.org/sparql
DATABASE_URL=postgresql://user:password@localhost/geoqb
API_SECRET_KEY=generate-random-secret-here
LOG_LEVEL=INFO
```

**Never commit .env to Git:**
```gitignore
# .gitignore
.env
.env.local
.env.*.local
*.key
*.pem
secrets/
```

### A03:2021 – Injection

**Current Status:** 🟡 **MEDIUM RISK** (SPARQL queries, future SQL)

**Risks:**
- **SPARQL Injection** - Malicious query modification
- **SQL Injection** - If database used for metadata
- **Command Injection** - If executing shell commands
- **CSV Injection** - Malicious formulas in CSV exports

**Recommendations:**

#### SPARQL Query Parameterization
```python
from SPARQLWrapper import SPARQLWrapper, JSON

def safe_sparql_query(tag_values: List[str], center: Tuple[float, float], radius: float):
    """Safely construct SPARQL query with validation"""

    # Validate inputs
    if not all(isinstance(tag, str) and tag.isalnum() for tag in tag_values):
        raise ValueError("Invalid tag values")

    if not (-90 <= center[0] <= 90) or not (-180 <= center[1] <= 180):
        raise ValueError("Invalid coordinates")

    if radius <= 0 or radius > 100:
        raise ValueError("Invalid radius")

    # Use parameterized query (if supported) or escape values
    from html import escape
    safe_tags = [escape(tag) for tag in tag_values]

    query = f"""
    SELECT ?osmid ?distance ?loc ?tag WHERE {{
      VALUES ?tag {{ {' '.join(f'"{tag}"' for tag in safe_tags)} }}
      ?osmid osmt:amenity ?tag .
      SERVICE wikibase:around {{
        ?osmid osmm:loc ?loc .
        bd:serviceParam wikibase:center "Point({center[1]} {center[0]})"^^geo:wktLiteral .
        bd:serviceParam wikibase:radius "{radius}" .
        bd:serviceParam wikibase:distance ?distance .
      }}
      FILTER(?distance < {radius})
    }}
    """
    return query
```

#### SQL Injection Prevention
```python
from sqlalchemy import create_engine, text
from sqlalchemy.orm import sessionmaker

# Use parameterized queries with SQLAlchemy
def get_metadata(location_name: str):
    """Safely query metadata with parameters"""
    query = text("SELECT * FROM metadata WHERE location_name = :name")
    result = session.execute(query, {"name": location_name})
    return result.fetchall()

# NEVER concatenate user input:
# query = f"SELECT * FROM metadata WHERE location_name = '{location_name}'"  ❌ VULNERABLE
```

#### Command Injection Prevention
```python
import subprocess
import shlex

def safe_shell_command(city_name: str):
    """Safely execute shell commands"""

    # Whitelist validation
    allowed_cities = ['Aue', 'Chemnitz', 'Stollberg', 'Stralsund', 'Wismar', 'Zwickau']
    if city_name not in allowed_cities:
        raise ValueError(f"Invalid city: {city_name}")

    # Use subprocess with list (no shell=True)
    result = subprocess.run(
        ['ls', f'KGC-2022/md/{city_name}_*.json'],
        capture_output=True,
        text=True,
        check=True
    )
    return result.stdout

# NEVER use shell=True with user input:
# subprocess.run(f"ls KGC-2022/md/{city_name}_*.json", shell=True)  ❌ VULNERABLE
```

#### CSV Injection Prevention
```python
import csv

def safe_csv_export(data: List[dict], filename: str):
    """Export CSV with formula injection prevention"""
    with open(filename, 'w', newline='') as f:
        writer = csv.DictWriter(f, fieldnames=data[0].keys())
        writer.writeheader()

        for row in data:
            # Sanitize formula-like content
            sanitized_row = {}
            for key, value in row.items():
                if isinstance(value, str) and value.startswith(('=', '+', '-', '@')):
                    # Prefix with single quote to escape formula
                    sanitized_row[key] = "'" + value
                else:
                    sanitized_row[key] = value

            writer.writerow(sanitized_row)
```

### A04:2021 – Insecure Design

**Current Status:** 🟢 **GOOD** (Simple, read-only data repository)

**Design Principles Applied:**
✅ Separation of concerns (modular data stages)
✅ Principle of least privilege (read-only data)
✅ Defense in depth (multiple validation layers recommended)
✅ Fail securely (return empty results, not errors)

**Future Recommendations:**

#### Input Validation Framework
```python
from pydantic import BaseModel, validator, Field

class CityQuery(BaseModel):
    """Validated city query parameters"""
    city_name: str = Field(..., min_length=2, max_length=50)
    category: str = Field(..., regex='^(Environment|Leisure|Lifestyle|Services|Transport)$')
    polarity: str = Field(..., regex='^(POS|NEG)$')
    radius: float = Field(default=15.0, ge=1.0, le=50.0)

    @validator('city_name')
    def validate_city(cls, v):
        allowed_cities = ['Aue', 'Chemnitz', 'Stollberg', 'Stralsund', 'Wismar', 'Zwickau']
        if v not in allowed_cities:
            raise ValueError(f'City must be one of {allowed_cities}')
        return v

# Usage in API
@app.get("/query")
async def query_features(query: CityQuery):
    # query is automatically validated
    return get_features(query)
```

#### Security-by-Default Configuration
```python
# config/security.py
class SecurityConfig:
    # Rate limiting
    RATE_LIMIT_PER_MINUTE = 100
    RATE_LIMIT_PER_HOUR = 1000

    # Request size limits
    MAX_REQUEST_SIZE = 1024 * 1024  # 1 MB
    MAX_QUERY_RESULTS = 10000

    # Timeouts
    SOPHOX_TIMEOUT = 30  # seconds
    DATABASE_TIMEOUT = 10

    # CORS
    ALLOWED_ORIGINS = ['https://geoqb.example.com']

    # Security headers
    SECURITY_HEADERS = {
        'X-Content-Type-Options': 'nosniff',
        'X-Frame-Options': 'DENY',
        'X-XSS-Protection': '1; mode=block',
        'Strict-Transport-Security': 'max-age=31536000; includeSubDomains',
        'Content-Security-Policy': "default-src 'self'"
    }
```

### A05:2021 – Security Misconfiguration

**Current Status:** 🟡 **MEDIUM RISK** (No security configuration exists)

**Risks:**
- Default credentials (if databases added)
- Verbose error messages leaking info
- Missing security headers
- Unnecessary services enabled

**Recommendations:**

#### Secure Docker Configuration
```dockerfile
FROM python:3.11-slim

# Create non-root user
RUN groupadd -r geoqb && useradd -r -g geoqb geoqb

WORKDIR /app

# Install dependencies as root
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY --chown=geoqb:geoqb src/ ./src/
COPY --chown=geoqb:geoqb data/ ./data/

# Switch to non-root user
USER geoqb

# Expose only necessary port
EXPOSE 8000

# Use exec form for proper signal handling
CMD ["uvicorn", "src.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### Security Headers Middleware
```python
from fastapi import FastAPI
from starlette.middleware.base import BaseHTTPMiddleware

class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        response = await call_next(request)
        response.headers['X-Content-Type-Options'] = 'nosniff'
        response.headers['X-Frame-Options'] = 'DENY'
        response.headers['X-XSS-Protection'] = '1; mode=block'
        response.headers['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains'
        response.headers['Content-Security-Policy'] = "default-src 'self'"
        response.headers['Referrer-Policy'] = 'strict-origin-when-cross-origin'
        return response

app.add_middleware(SecurityHeadersMiddleware)
```

#### Error Handling (Don't Leak Info)
```python
from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse
import logging

logger = logging.getLogger(__name__)

@app.exception_handler(Exception)
async def generic_exception_handler(request: Request, exc: Exception):
    """Handle all exceptions without leaking details"""

    # Log full error for debugging
    logger.error(f"Unhandled exception: {exc}", exc_info=True)

    # Return generic error to user
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={"detail": "An internal error occurred"}  # Don't expose traceback
    )
```

#### Configuration Hardening Checklist
```yaml
# docker-compose.yml
services:
  api:
    image: geoqb-api:latest
    read_only: true  # Filesystem read-only
    cap_drop:  # Drop unnecessary Linux capabilities
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # Only if binding to port <1024
    security_opt:
      - no-new-privileges:true  # Prevent privilege escalation
    tmpfs:  # Writable tmpfs for temporary files
      - /tmp
    ulimits:  # Resource limits
      nproc: 65535
      nofile:
        soft: 65535
        hard: 65535
```

### A06:2021 – Vulnerable and Outdated Components

**Current Status:** 🟡 **MEDIUM RISK** (Dependencies not documented/scanned)

**Risks:**
- Outdated Python packages with CVEs
- Vulnerable transitive dependencies
- Unpatched system libraries in Docker images

**Recommendations:**

#### Dependency Scanning

##### GitHub Dependabot
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10

  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
```

##### Safety Check (Python)
```bash
# Install safety
pip install safety

# Check for vulnerabilities
safety check --json

# Add to CI/CD
safety check --exit-code 1  # Fail build if vulnerabilities found
```

##### Snyk Scanning
```yaml
# .github/workflows/security.yml
name: Security Scan

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 0'  # Weekly

jobs:
  snyk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Run Snyk to check for vulnerabilities
        uses: snyk/actions/python@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
```

#### Pin Dependencies with Hashes
```txt
# requirements.txt with hashes for integrity
pandas==1.5.3 \
    --hash=sha256:1234abcd...
numpy==1.23.5 \
    --hash=sha256:5678efgh...
```

Generate with:
```bash
pip-compile --generate-hashes requirements.in -o requirements.txt
```

#### Regular Update Schedule
- **Weekly:** Check for security updates
- **Monthly:** Update dependencies
- **Quarterly:** Major version upgrades (with testing)

### A07:2021 – Identification and Authentication Failures

**Current Status:** 🟢 **NOT APPLICABLE** (No authentication currently)

**Future Considerations (if user accounts added):**

**Recommendations:**
- Use OAuth 2.0 / OpenID Connect (don't roll your own)
- Implement MFA for administrative access
- Strong password requirements (zxcvbn library)
- Account lockout after failed attempts
- Session management with secure cookies
- JWT tokens with short expiration

**Example (if needed):**
```python
from passlib.context import CryptContext
from jose import JWTError, jwt
from datetime import datetime, timedelta

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password: str) -> str:
    return pwd_context.hash(password)

def create_access_token(data: dict, expires_delta: timedelta = timedelta(minutes=15)):
    to_encode = data.copy()
    expire = datetime.utcnow() + expires_delta
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm="HS256")
```

### A08:2021 – Software and Data Integrity Failures

**Current Status:** 🟡 **MEDIUM RISK** (No integrity checks)

**Risks:**
- Malicious commits to repository
- Tampered data files
- Compromised CI/CD pipeline
- Supply chain attacks

**Recommendations:**

#### Git Commit Signing
```bash
# Generate GPG key
gpg --full-generate-key

# Configure Git to sign commits
git config --global user.signingkey <KEY_ID>
git config --global commit.gpgsign true

# Sign commits
git commit -S -m "Signed commit message"

# Verify signatures
git log --show-signature
```

#### Branch Protection
```yaml
# GitHub branch protection rules
main:
  required_reviews: 2
  require_signed_commits: true
  require_status_checks:
    - "CI / test"
    - "Security / scan"
  restrict_push: true  # Only allow through PRs
  no_force_push: true
  no_deletions: true
```

#### File Integrity Monitoring
```python
import hashlib
import json

def generate_manifest():
    """Generate SHA256 hashes for all data files"""
    manifest = {}

    for file_path in Path('KGC-2022').rglob('*'):
        if file_path.is_file():
            with open(file_path, 'rb') as f:
                file_hash = hashlib.sha256(f.read()).hexdigest()
            manifest[str(file_path)] = file_hash

    with open('MANIFEST.json', 'w') as f:
        json.dump(manifest, f, indent=2)

def verify_integrity():
    """Verify files match manifest hashes"""
    with open('MANIFEST.json') as f:
        manifest = json.load(f)

    errors = []
    for file_path, expected_hash in manifest.items():
        if not Path(file_path).exists():
            errors.append(f"Missing: {file_path}")
            continue

        with open(file_path, 'rb') as f:
            actual_hash = hashlib.sha256(f.read()).hexdigest()

        if actual_hash != expected_hash:
            errors.append(f"Modified: {file_path}")

    return errors
```

#### Supply Chain Security
```yaml
# .github/workflows/ci.yml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      # Verify action hashes (not just tags)
      - name: Setup Python
        uses: actions/setup-python@13ae5bb136fac2878aff31522b9efb785519f984  # v4.3.0

      # Use SLSA provenance
      - name: SLSA Provenance
        uses: slsa-framework/slsa-github-generator/.github/workflows/generator_generic_slsa3.yml@v1.2.0
```

### A09:2021 – Security Logging and Monitoring Failures

**Current Status:** ❌ **HIGH RISK** (No logging/monitoring)

**Risks:**
- Attacks go undetected
- No audit trail
- Cannot investigate incidents
- Compliance violations

**Recommendations:**

#### Structured Logging
```python
import logging
import json
from datetime import datetime

class StructuredLogger:
    def __init__(self, name: str):
        self.logger = logging.getLogger(name)
        handler = logging.StreamHandler()
        handler.setFormatter(self.JSONFormatter())
        self.logger.addHandler(handler)
        self.logger.setLevel(logging.INFO)

    class JSONFormatter(logging.Formatter):
        def format(self, record):
            log_data = {
                'timestamp': datetime.utcnow().isoformat(),
                'level': record.levelname,
                'logger': record.name,
                'message': record.getMessage(),
                'module': record.module,
                'function': record.funcName,
                'line': record.lineno
            }
            if record.exc_info:
                log_data['exception'] = self.formatException(record.exc_info)
            return json.dumps(log_data)

logger = StructuredLogger('geoqb')
```

#### Security Event Logging
```python
from enum import Enum

class SecurityEvent(Enum):
    LOGIN_SUCCESS = "login_success"
    LOGIN_FAILURE = "login_failure"
    UNAUTHORIZED_ACCESS = "unauthorized_access"
    RATE_LIMIT_EXCEEDED = "rate_limit_exceeded"
    SUSPICIOUS_QUERY = "suspicious_query"
    DATA_EXPORT = "data_export"

def log_security_event(event: SecurityEvent, user_id: str, ip_address: str, details: dict):
    """Log security-relevant events"""
    logger.warning({
        'event_type': 'security',
        'event': event.value,
        'user_id': user_id,
        'ip_address': ip_address,
        'timestamp': datetime.utcnow().isoformat(),
        'details': details
    })

# Usage
@app.get("/city/{city_name}")
async def get_city_data(city_name: str, request: Request):
    # Check for suspicious patterns
    if len(city_name) > 100 or any(c in city_name for c in ['<', '>', ';', '|']):
        log_security_event(
            SecurityEvent.SUSPICIOUS_QUERY,
            user_id='anonymous',
            ip_address=request.client.host,
            details={'city_name': city_name}
        )
        raise HTTPException(status_code=400, detail="Invalid city name")

    return get_data(city_name)
```

#### Monitoring Setup (Prometheus + Grafana)
```python
from prometheus_client import Counter, Histogram, Gauge

# Metrics
http_requests_total = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint', 'status'])
http_request_duration = Histogram('http_request_duration_seconds', 'HTTP request duration')
active_connections = Gauge('active_connections', 'Number of active connections')

# Middleware
@app.middleware("http")
async def monitor_requests(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    duration = time.time() - start_time

    http_requests_total.labels(
        method=request.method,
        endpoint=request.url.path,
        status=response.status_code
    ).inc()

    http_request_duration.observe(duration)

    return response
```

### A10:2021 – Server-Side Request Forgery (SSRF)

**Current Status:** 🟡 **MEDIUM RISK** (Sophox API calls)

**Risks:**
- Attacker controls SPARQL endpoint URL
- Internal network scanning via Sophox
- Cloud metadata service access (AWS, GCP)

**Recommendations:**

#### URL Validation
```python
from urllib.parse import urlparse
import ipaddress

ALLOWED_HOSTS = ['sophox.org', 'query.wikidata.org']
BLOCKED_IP_RANGES = [
    ipaddress.ip_network('127.0.0.0/8'),    # Localhost
    ipaddress.ip_network('10.0.0.0/8'),     # Private
    ipaddress.ip_network('172.16.0.0/12'),  # Private
    ipaddress.ip_network('192.168.0.0/16'), # Private
    ipaddress.ip_network('169.254.0.0/16'), # Link-local (AWS metadata)
]

def validate_url(url: str) -> bool:
    """Validate URL to prevent SSRF"""
    parsed = urlparse(url)

    # Check scheme
    if parsed.scheme not in ['http', 'https']:
        raise ValueError("Only HTTP(S) allowed")

    # Check host whitelist
    if parsed.hostname not in ALLOWED_HOSTS:
        raise ValueError(f"Host not allowed: {parsed.hostname}")

    # Check for IP address (resolve and check ranges)
    try:
        ip = ipaddress.ip_address(parsed.hostname)
        for blocked_range in BLOCKED_IP_RANGES:
            if ip in blocked_range:
                raise ValueError(f"Blocked IP range: {ip}")
    except ValueError:
        pass  # Not an IP, that's OK

    return True

def query_sophox(query: str):
    """Safely query Sophox endpoint"""
    endpoint = "https://sophox.org/sparql"  # Hardcoded, not user-provided

    validate_url(endpoint)

    response = requests.post(
        endpoint,
        data={'query': query},
        timeout=30,  # Prevent hanging
        allow_redirects=False  # Prevent redirect-based SSRF
    )

    return response.json()
```

---

## Data Security

### Data Classification & Handling

#### Public Data (OSM Features)
- **Classification:** PUBLIC
- **Encryption:** Not required (but use HTTPS in transit)
- **Access Control:** Public read access
- **Retention:** Indefinite

#### Population Statistics
- **Classification:** PUBLIC (aggregated)
- **Aggregation Level:** H3 cells (no individuals)
- **PII Risk:** LOW (no personal identifiers)
- **Compliance:** Check German data protection laws

### Data Privacy

#### OSM Data Attribution
```markdown
# Required attribution for OSM data
© OpenStreetMap contributors
Data licensed under ODbL: https://opendatacommons.org/licenses/odbl/

# Include in API responses
{
  "data": [...],
  "attribution": "© OpenStreetMap contributors",
  "license": "ODbL",
  "license_url": "https://opendatacommons.org/licenses/odbl/"
}
```

#### Population Data Privacy
- **Aggregation:** Cell-level (no individuals)
- **Minimum Cell Size:** Ensure >10 people per cell
- **Re-identification Risk:** Assess with k-anonymity
- **GDPR Compliance:** Review if EU residents included

### Data Retention & Deletion

**Current:** No deletion policy (static dataset)

**Recommendations:**
- Define retention periods for logs (90 days)
- Implement data archival for old snapshots
- Document deletion procedures
- Right to erasure (GDPR) - not applicable for aggregated data

---

## Infrastructure Security

### Container Security

#### Best Practices Checklist
- [ ] Use minimal base images (alpine, distroless)
- [ ] Run as non-root user
- [ ] Read-only filesystem where possible
- [ ] Drop unnecessary capabilities
- [ ] Scan images for vulnerabilities (Trivy, Clair)
- [ ] Sign and verify images
- [ ] Use specific image tags (not `:latest`)
- [ ] Implement resource limits

#### Image Scanning
```yaml
# .github/workflows/container-scan.yml
name: Container Security Scan

on:
  push:
    branches: [main]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build image
        run: docker build -t geoqb:${{ github.sha }} .

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: geoqb:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'

      - name: Upload results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
```

### Kubernetes Security

#### Pod Security Standards
```yaml
# k8s/pod-security-policy.yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: geoqb-restricted
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  runAsUser:
    rule: MustRunAsNonRoot
  seLinux:
    rule: RunAsAny
  fsGroup:
    rule: RunAsAny
  readOnlyRootFilesystem: true
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'secret'
    - 'persistentVolumeClaim'
```

#### Network Policies
```yaml
# k8s/network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: geoqb-api-policy
  namespace: geoqb
spec:
  podSelector:
    matchLabels:
      app: geoqb-api
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8000
  egress:
    - to:
        - namespaceSelector: {}
      ports:
        - protocol: TCP
          port: 443  # HTTPS only
```

---

## API Security Recommendations

### Input Validation

```python
from pydantic import BaseModel, validator, Field
from typing import Optional, List

class QueryRequest(BaseModel):
    """Validated API request"""
    city: str = Field(..., min_length=2, max_length=50, regex='^[A-Za-z]+$')
    category: str = Field(..., regex='^(Environment|Leisure|Lifestyle|Services|Transport)$')
    radius: Optional[float] = Field(15.0, ge=1.0, le=50.0)
    tags: Optional[List[str]] = Field(None, max_items=20)

    @validator('tags', each_item=True)
    def validate_tags(cls, v):
        if len(v) > 100 or any(c in v for c in ['<', '>', ';', '|', '&']):
            raise ValueError('Invalid tag value')
        return v
```

### Output Encoding

```python
from fastapi.responses import JSONResponse
import html

@app.get("/search")
async def search(query: str):
    """Search with XSS prevention"""
    results = perform_search(query)

    # Encode output
    safe_results = [
        {
            'name': html.escape(r['name']),
            'description': html.escape(r['description']),
            'url': r['url']  # URLs separately validated
        }
        for r in results
    ]

    return JSONResponse(content=safe_results)
```

### API Rate Limiting

```python
from slowapi import Limiter
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter

@app.exception_handler(RateLimitExceeded)
async def rate_limit_handler(request, exc):
    return JSONResponse(
        status_code=429,
        content={"detail": "Rate limit exceeded. Try again later."},
        headers={"Retry-After": "60"}
    )

@app.get("/api/data")
@limiter.limit("100/minute")
async def get_data(request: Request):
    return {"data": [...]}
```

---

## Privacy & Compliance

### GDPR Considerations

**Applicability:** LOW (public aggregated data)

**Requirements:**
- ✅ Lawful basis: Legitimate interest (public research)
- ✅ Data minimization: Only necessary data collected
- ✅ Purpose limitation: Clear research purpose
- ✅ Accuracy: OSM data quality checks
- ⚠️ Storage limitation: Define retention policy
- ✅ Integrity: Implement integrity checks
- ⚠️ Accountability: Document processing activities

**Not Applicable:**
- Right to erasure (aggregated data)
- Right to data portability (public data)
- Consent requirements (public sources)

### License Compliance

#### OpenStreetMap ODbL
**Requirements:**
- ✅ Attribution: Include "© OpenStreetMap contributors"
- ✅ Share-alike: Derivative works under ODbL
- ✅ Keep open: Don't apply DRM or technical restrictions

**Implementation:**
```python
OSM_ATTRIBUTION = {
    'copyright': '© OpenStreetMap contributors',
    'license': 'Open Database License (ODbL)',
    'license_url': 'https://opendatacommons.org/licenses/odbl/',
    'source': 'https://www.openstreetmap.org'
}

@app.get("/api/features")
async def get_features():
    return {
        'data': [...],
        'attribution': OSM_ATTRIBUTION
    }
```

---

## Security Best Practices

### Secure Development Lifecycle

1. **Design Phase**
   - Threat modeling
   - Security requirements
   - Privacy impact assessment

2. **Development Phase**
   - Secure coding guidelines
   - Code review checklist
   - Static analysis (SAST)

3. **Testing Phase**
   - Security testing
   - Penetration testing
   - Dynamic analysis (DAST)

4. **Deployment Phase**
   - Security configuration
   - Vulnerability scanning
   - Infrastructure hardening

5. **Operations Phase**
   - Monitoring and logging
   - Incident response
   - Patch management

### Code Review Security Checklist

- [ ] Input validation on all user-controlled data
- [ ] Output encoding for XSS prevention
- [ ] Parameterized queries for injection prevention
- [ ] Authentication and authorization checks
- [ ] Secure session management
- [ ] Error handling without information leakage
- [ ] Logging of security events
- [ ] No hardcoded secrets or credentials
- [ ] Dependencies up-to-date and scanned
- [ ] Security headers configured

### Secret Management

```bash
# Use environment variables
export SOPHOX_API_KEY="secret_key_here"
export DATABASE_PASSWORD="db_pass_here"

# Or use secret management tools
# AWS Secrets Manager
aws secretsmanager get-secret-value --secret-id geoqb/prod/db-password

# Kubernetes Secrets
kubectl create secret generic geoqb-secrets \
  --from-literal=db-password='secret' \
  --from-literal=api-key='secret'
```

**Never commit secrets:**
```bash
# Use git-secrets to prevent accidental commits
git secrets --install
git secrets --register-aws
git secrets --add 'password\s*=\s*.+'
```

---

## Incident Response

### Security Incident Response Plan

#### 1. Preparation
- Define incident response team
- Establish communication channels
- Document procedures
- Set up logging and monitoring

#### 2. Detection
- Monitor security logs
- Set up alerts for suspicious activity
- Regular security audits
- Bug bounty program (optional)

#### 3. Containment
- Isolate affected systems
- Block malicious IPs/users
- Preserve evidence (logs, snapshots)
- Notify stakeholders

#### 4. Eradication
- Remove malware/backdoors
- Patch vulnerabilities
- Update credentials
- Strengthen security controls

#### 5. Recovery
- Restore from clean backups
- Verify system integrity
- Monitor for recurrence
- Document lessons learned

#### 6. Post-Incident
- Root cause analysis
- Update security controls
- Improve detection
- Security awareness training

### Incident Classification

| Severity | Examples | Response Time |
|----------|----------|---------------|
| **Critical** | Data breach, ransomware | Immediate |
| **High** | Exploited vulnerability, DDoS | < 1 hour |
| **Medium** | Failed login attempts, malware detection | < 4 hours |
| **Low** | Policy violation, suspicious activity | < 24 hours |

### Contact Information

```markdown
# SECURITY.md
## Security Contact

If you discover a security vulnerability, please email:
security@geoqb.example.com

Please include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

We aim to respond within 48 hours.

## Responsible Disclosure

We appreciate responsible disclosure:
1. Report vulnerabilities privately
2. Allow 90 days for patching before public disclosure
3. Do not access or modify data without permission

## Security Acknowledgments

We recognize security researchers who help improve our security:
[List of contributors]
```

---

## Security Checklist

### Immediate Actions (Critical)

- [ ] Create `.gitignore` for secrets (`.env`, `*.key`, etc.)
- [ ] Scan dependencies with `safety check`
- [ ] Review repository for accidentally committed secrets
- [ ] Document security contact information
- [ ] Add security policy (`SECURITY.md`)

### Short-Term (High Priority)

- [ ] Migrate to GitHub with branch protection
- [ ] Set up GitHub Dependabot
- [ ] Add CI/CD security scanning (Snyk, Trivy)
- [ ] Implement structured logging
- [ ] Create `requirements.txt` with pinned versions
- [ ] Add Dockerfile with non-root user
- [ ] Configure security headers
- [ ] Input validation framework (Pydantic)
- [ ] HTTPS enforcement
- [ ] Rate limiting implementation

### Medium-Term

- [ ] Implement file integrity monitoring
- [ ] Set up monitoring (Prometheus/Grafana)
- [ ] Create incident response plan
- [ ] Perform threat modeling
- [ ] Code signing for releases
- [ ] Container image scanning
- [ ] Security testing (SAST/DAST)
- [ ] Privacy impact assessment
- [ ] Penetration testing
- [ ] Security awareness training

### Long-Term (Best Practices)

- [ ] Bug bounty program
- [ ] Regular security audits (annual)
- [ ] Compliance certifications (if needed)
- [ ] Advanced threat detection (SIEM)
- [ ] DDoS protection (Cloudflare)
- [ ] Web Application Firewall (WAF)
- [ ] Intrusion Detection System (IDS)
- [ ] Security Operations Center (SOC)

---

## Security Tools & Resources

### Recommended Tools

**Static Analysis:**
- Bandit (Python security linter)
- Semgrep (multi-language SAST)
- SonarQube (code quality + security)

**Dependency Scanning:**
- Safety (Python)
- Snyk (multi-language)
- Dependabot (GitHub)
- Renovate (automated updates)

**Container Security:**
- Trivy (vulnerability scanner)
- Clair (static analysis)
- Anchore (policy enforcement)

**Dynamic Analysis:**
- OWASP ZAP (web app scanner)
- Burp Suite (penetration testing)
- Nikto (web server scanner)

**Secret Detection:**
- git-secrets (AWS)
- gitleaks (generic)
- TruffleHog (history scanning)

### Learning Resources

- **OWASP Top 10:** https://owasp.org/www-project-top-ten/
- **CWE Top 25:** https://cwe.mitre.org/top25/
- **NIST Cybersecurity Framework:** https://www.nist.gov/cyberframework
- **SANS Security Guides:** https://www.sans.org/security-resources/

---

## Related Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) - System architecture
- [DEPLOYMENT.md](DEPLOYMENT.md) - Deployment guide
- [README.md](../README.md) - Project overview

---

**Last Updated:** 2025-11-13
**Version:** 1.0
**Security Status:** Data Repository (Low Risk) → Pipeline Deployment (Medium Risk)
**Next Review:** Q2 2025
