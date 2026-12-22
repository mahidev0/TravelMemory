# TravelMemory | MERN Stack Deployment on AWS EC2

A hands-on DevOps project deploying a travel-experience management application on AWS using Linux, Nginx, Node.js, React and MongoDB Atlas.

- **Repository:** [mahidev0/TravelMemory](https://github.com/mahidev0/TravelMemory)
- **Original application:** [UnpredictablePrashant/TravelMemory](https://github.com/UnpredictablePrashant/TravelMemory) — application source credited to its original contributors; this fork adds deployment configuration and dependency remediation.
- **Deployment region:** Asia Pacific (Mumbai), `ap-south-1`
- **Verified deployment commit:** `395a370`
- **Deployment evidence recorded:** 15–22 December 2026
- **Current scope:** Working single-instance demonstration, with an associated Elastic IP. The multi-instance ALB and custom-domain phases are planned, not yet implemented.

> The live demonstration uses HTTP and permits unauthenticated trip creation. Do not publish the raw origin IP as a public portfolio link until HTTPS, authorization and abuse controls are implemented. The IP is intentionally represented by a placeholder in this public README.

## Table of contents

1. [Objectives and status](#1-objectives-and-status)
2. [Architecture](#2-architecture)
3. [Prerequisites and versions](#3-prerequisites-and-versions)
4. [AWS EC2 and networking](#4-aws-ec2-and-networking)
5. [Linux packages and Node.js](#5-linux-packages-and-nodejs)
6. [Repository and backend dependencies](#6-repository-and-backend-dependencies)
7. [MongoDB Atlas and environment variables](#7-mongodb-atlas-and-environment-variables)
8. [Backend deployment and systemd](#8-backend-deployment-and-systemd)
9. [API testing](#9-api-testing)
10. [React frontend build](#10-react-frontend-build)
11. [Nginx deployment](#11-nginx-deployment)
12. [End-to-end verification](#12-end-to-end-verification)
13. [Elastic IP configuration](#13-elastic-ip-configuration)
14. [Scaling and ALB — pending](#14-scaling-and-alb--pending)
15. [Cloudflare and HTTPS — pending](#15-cloudflare-and-https--pending)
16. [Security assessment](#16-security-assessment)
17. [Troubleshooting](#17-troubleshooting)
18. [GitHub workflow](#18-github-workflow)
19. [Evidence and architecture deliverables](#19-evidence-and-architecture-deliverables)
20. [Cost management and cleanup](#20-cost-management-and-cleanup)
21. [References](#21-references)

## 1. Objectives and status

| Requirement | Status | Evidence |
|---|---|---|
| EC2 Linux server, VPC, security groups | Completed | SSH session, public HTTP access |
| Node.js backend on port 3000 | Completed | systemd logs, listening socket, health response |
| MongoDB Atlas integration | Completed | dedicated database user, restricted IP list, read/write tests |
| React frontend and backend communication | Completed | production build, same-origin API requests |
| Nginx static hosting and reverse proxy | Completed | five local integration tests |
| Public application and database persistence | Completed | Manali and Goa trips, Atlas documents |
| Static Elastic IP | Completed | allocation/association, EC2 egress IP, API health and CORS |
| Source and configuration pushed to GitHub | Completed | commit `395a370`, remote synchronization |
| Browser deep-link rendering | Completed | details page screenshot; hard refresh confirmation not separately recorded |
| Image upload and reboot recovery | Not yet verified | test instructions below |
| Multiple frontend and backend instances, ALB | Pending | proposed steps in section 14 |
| Cloudflare A/CNAME records, custom domain and HTTPS | Pending | proposed steps in section 15 |
| Draw.io diagram and screenshot publication | Pending | evidence checklist in section 19 |
| Final Vlearn submission | Pending | repository URL after completing required tasks |

## 2. Architecture

### 2.1 Implemented architecture

```mermaid
flowchart TD
    U["User browser"] -->|"HTTP :80"| EIP["AWS Elastic IP"]
    EIP --> SG["EC2 security group"]
    subgraph EC2["Ubuntu EC2 · Mumbai"]
        NG["Nginx :80"]
        RE["React static build<br/>/var/www/travelmemory"]
        API["Node.js + Express :3000<br/>systemd service"]
        UP["Local uploaded images"]
        NG -->|"UI routes and static assets"| RE
        NG -->|"/trip, /health, /hello, /uploads"| API
        API --> UP
    end
    SG --> NG
    API -->|"TLS · Atlas IP allowlist"| DB["MongoDB Atlas Cluster0<br/>travelmemory / tripdetails"]
```

React runs in the browser, Nginx serves its compiled files and forwards API requests to the backend. The backend connects to Atlas using Mongoose. The frontend uses the current browser origin, so the IP/domain need not be hardcoded in the build.

### 2.2 Repository layout

```text
TravelMemory/
├── backend/
│   ├── index.js
│   ├── config.js
│   ├── conn.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── .env.example
│   ├── package.json
│   └── package-lock.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── url.js
│   │   ├── api.js
│   │   └── App.js
│   ├── .env.example
│   ├── package.json
│   └── package-lock.json
├── deployment/
│   ├── nginx/travelmemory.conf
│   └── systemd/travelmemory-backend.service
├── architecture/     # add actual draw.io file and export
├── screenshots/      # add sanitized evidence
├── docs/             # optional detailed reports
├── LICENSE
├── .gitignore
└── README.md
```

The actual source is in the fork; the last three directories are intended deliverable locations. Git does not track empty directories. Never commit `.env`, SSH private keys, tokens, `node_modules` or personal uploads.

## 3. Prerequisites and versions

- AWS account with EC2, networking and later ALB/EFS permissions.
- MongoDB Atlas project and database credentials.
- GitHub account and repository write access.
- SSH key pair or authorized EC2 Instance Connect session.
- A registered domain and Cloudflare account for the pending domain phase.

| Component | Observed version/configuration |
|---|---|
| Ubuntu | 26.04 (observed resolute package logs) |
| EC2 | Ubuntu x86; approximately 1.9 GiB RAM observed |
| Git | 2.53.0 |
| Node.js | 22.24.0 |
| npm | 10.9.9 |
| Nginx | 1.28.3 |
| React / React DOM | 18.2.0 |
| react-scripts | 5.0.1 |
| React Router DOM | 7.18.8 |
| Express | 4.22.3 |
| Mongoose / MongoDB driver | 9.13.5 / 7.9.1 |
| Atlas | Free cluster, MongoDB 8.0.40 observed |
| Process manager | systemd |

Exact versions may differ on a new server; retain the committed lockfiles and use a compatible Node.js LTS release. For a new lab, Ubuntu LTS and a t3.small with 20 GiB gp3 are reasonable starting choices; check pricing and quota before provisioning.

**Command conventions:** AWS/Atlas/GitHub/Cloudflare steps are performed in the browser. Bash commands run on EC2 unless explicitly marked laptop. Replace placeholders such as `YOUR_EC2_PUBLIC_IP` with your own values. Do not execute example source code directly in Bash.

## 4. AWS EC2 and networking

### 4.1 Create or verify the VPC

In AWS console, select Mumbai. Create or use an authorized VPC with DNS resolution and DNS hostnames enabled. For a dedicated new lab, the following are example ranges, not a claim about every deployed subnet:

| Resource | Example |
|---|---|
| VPC | 10.0.0.0/16 |
| Public subnet A | 10.0.1.0/24 |
| Public subnet B | 10.0.2.0/24, different AZ (needed for ALB later) |
| Internet Gateway | attached to the VPC |
| Public route table | local VPC route + `0.0.0.0/0 → igw-...` |
| Subnet association | public subnet(s) explicitly associated |

Console path: VPC → Your VPCs → Subnets → Internet gateways → Route tables. Verify the exact subnet and route table before changing shared infrastructure. A public IP alone does not make a private subnet internet-reachable.

### 4.2 Launch EC2

EC2 → Instances → Launch instances:

- Name: TravelMemory-Server-01
- Ubuntu x86_64 AMI; instance size based on budget and build RAM.
- Select the intended VPC and public subnet **at launch** (primary placement cannot simply be edited afterward).
- Enable public IPv4 assignment or associate an Elastic IP afterward.
- Select an existing SSH key pair or create one and keep the private key offline.
- Use an appropriate temporary security group; after launch create and attach a dedicated one using Actions → Security → Change security groups.

### 4.3 Security group

| Direction | Protocol/port | Source/destination |
|---|---|---|
| Inbound | TCP 22 | Your current public IP /32 for direct SSH, or the AWS EC2 Instance Connect service range/prefix list for the region when using browser SSH |
| Inbound | TCP 80 | Public IPv4 for the temporary HTTP demonstration; restrict to reviewers if not sharing publicly |
| Inbound | TCP 443 | Enable only once HTTPS is configured |
| Inbound | TCP 3000 | No public rule |
| Outbound | Required DNS, HTTPS and Atlas traffic | Default outbound for lab, or carefully scoped rules |

For custom network ACLs, ensure required traffic and return/ephemeral traffic are allowed. Security group rules are stateful. Do not open SSH to everyone. Verify the actual attached security group, not merely a separately created group.

### 4.4 Connect

EC2 → Instances → Connect → EC2 Instance Connect, username `ubuntu`, or from the **laptop**:

```bash
chmod 400 travelmemory-key.pem # Linux/macOS/WSL; on Windows set restrictive key ACL if needed
ssh -i travelmemory-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

On EC2:

```bash
whoami
hostname
pwd
cat /etc/os-release
free -h
df -h /
curl -4 -sS --max-time 10 https://checkip.amazonaws.com
```

## 5. Linux packages and Node.js

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git nginx curl unzip build-essential ca-certificates
git --version
nginx -v
curl --version
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
sudo ss -ltnp 'sport = :80'
curl -I http://localhost
```

Open `http://YOUR_EC2_PUBLIC_IP` in the browser. Initially the Nginx welcome page should appear.

Install Node.js 22 if not already installed. Download the setup script from NodeSource, review its contents before executing it with elevated privileges, and verify the resulting package repository.

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x -o /tmp/nodesource_setup.sh
less /tmp/nodesource_setup.sh
# Exit less with q, then run the reviewed script:
sudo bash /tmp/nodesource_setup.sh
sudo apt install -y nodejs
node -v
npm -v
which node
which npm
```

## 6. Repository and backend dependencies

Fork the original project on GitHub if starting from scratch. This fork already exists.

```bash
cd /home/ubuntu
git clone https://github.com/mahidev0/TravelMemory.git
cd TravelMemory
git remote -v
git branch --show-current
git log -1 --oneline
cd backend
ls -la
cat package.json
npm ci --omit=dev
npm list --depth=0 --omit=dev
npm audit --omit=dev
test ! -d node_modules/nodemon && echo "PASS: nodemon not installed"
cat .env.example
cat config.js
cat conn.js
cat index.js
cat routes/trip.routes.js
```

### Historical dependency remediation (already committed)

The original backend audit flagged critical MongoDB driver issues and moderate nodemon/minimatch issues. The following sequence was used on the original dependency set. **Do not repeat upgrades on the already updated fork unless a new audit requires them.**

```bash
npm ci
npm audit
npm audit --omit=dev
npm audit fix
npm list mongoose mongodb nodemon minimatch
npm view mongoose@9.13.5 engines dependencies
cp package.json /tmp/travelmemory-package.json.bak
cp package-lock.json /tmp/travelmemory-package-lock.json.bak
npm install mongoose@9.13.5 --save-exact
npm list mongoose mongodb
npm audit --omit=dev
npm ci --omit=dev
npm audit --omit=dev
```

The observed production audit reported zero known vulnerabilities. This is a point-in-time result, not a security certification.

## 7. MongoDB Atlas and environment variables

### 7.1 Atlas console

1. Log in at [MongoDB Atlas](https://cloud.mongodb.com/).
2. Create a project named TravelMemory.
3. Create a Free cluster (Cluster0 in the implemented environment), provider AWS and Mumbai when available.
4. Database & Network Access → Database Users → Add user.
5. Use a dedicated account, e.g. `travelmemory_user`, with a strong generated password and `readWrite` only on database `travelmemory`. Leave the collection field blank for database-wide access.
6. IP Access List → add the **EC2 outbound public address** as `IP/32` and wait for Active. Never allow all IPs for convenience.
7. Cluster0 → Connect → Drivers → Node.js. Copy the SRV URI privately. Include the database name `travelmemory`, keeping Atlas-provided options. Percent-encode reserved characters in the username/password.

### 7.2 Secure environment file

From EC2:

```bash
cd ~/TravelMemory/backend
git check-ignore -v .env
git ls-files -- .env
umask 077
nano .env
```

Paste into the editor, not the shell. Replace the placeholder values using your own Atlas connection string and public origin:

```dotenv
MONGO_URI=mongodb+srv://travelmemory_user:ENCODED_PASSWORD@YOUR_CLUSTER_HOST/travelmemory?retryWrites=true&w=majority
PORT=3000
CORS_ORIGIN=http://YOUR_EC2_PUBLIC_IP
UPLOAD_DIR=uploads
MAX_UPLOAD_MB=5
TRUST_PROXY=0
NODE_ENV=production
```

The above reflects the observed lab configuration. `TRUST_PROXY=0` needs hardening (see section 16). For URL encoding of a password without storing it in shell history, use a password manager or the optional Python prompt below; keep its output private.

```bash
python3 -c 'import getpass,urllib.parse; print(urllib.parse.quote(getpass.getpass("DB password: "),safe=""))'
```

Save Nano with Ctrl+O, Enter, Ctrl+X. Then verify without revealing secrets:

```bash
chmod 600 .env
ls -l .env
git check-ignore -v .env
node -e 'require("dotenv").config(); console.log("MongoDB URI configured:", Boolean(process.env.MONGO_URI)); console.log("Backend Port:",process.env.PORT); console.log("CORS:",process.env.CORS_ORIGIN); console.log("Environment:",process.env.NODE_ENV)'
sudo ss -ltnp 'sport = :3000'
```

Do not run or screenshot `cat .env`. Rotate exposed credentials immediately. Never put backend secrets in React environment variables; the frontend bundle is public.

## 8. Backend deployment and systemd

### 8.1 Initial foreground startup

```bash
cd ~/TravelMemory/backend
npm start
```

Expected logs:

```text
Connected to MongoDB
Server started at http://localhost:3000
```

Use Ctrl+C to stop the foreground service before configuring systemd. On an already deployed instance do not start a second process on port 3000.

### 8.2 Install persistent service

The fork contains `deployment/systemd/travelmemory-backend.service`. For reference, the deployed service was:

```ini
[Unit]
Description=TravelMemory Node.js Backend Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/TravelMemory/backend
ExecStart=/usr/bin/node /home/ubuntu/TravelMemory/backend/index.js
Restart=on-failure
RestartSec=5
Environment=NODE_ENV=production
UMask=0077

[Install]
WantedBy=multi-user.target
```

Install the versioned file:

```bash
cd ~/TravelMemory
sudo install -m 644 deployment/systemd/travelmemory-backend.service /etc/systemd/system/travelmemory-backend.service
sudo systemctl daemon-reload
sudo systemctl enable --now travelmemory-backend
sudo systemctl status travelmemory-backend --no-pager
sudo systemctl is-enabled travelmemory-backend
sudo systemctl is-active travelmemory-backend
sudo journalctl -u travelmemory-backend -n 30 --no-pager
sudo ss -ltnp 'sport = :3000'
```

The service runs as the unprivileged ubuntu user and loads the protected .env in its working directory. Confirm the Node path if using a different installation method.

## 9. API testing

| Method | Endpoint | Expected |
|---|---|---|
| GET | /health | HTTP 200, database connected |
| GET | /hello | HTTP 200, Hello World! |
| GET | /trip | HTTP 200, JSON array |
| POST | /trip | HTTP 201, created trip |
| GET | /trip/:id | HTTP 200, selected trip |

```bash
curl -i http://localhost:3000/health
curl -i http://localhost:3000/hello
curl -i http://localhost:3000/trip
```

Observed health response:

```json
{"status":"ok","db":"connected"}
```

Create a dummy record (run only once per intended test; repeated requests create more documents):

```bash
curl -i -X POST http://localhost:3000/trip \
  -H 'Content-Type: application/json' \
  -d '{
    "tripName":"Manali Trip",
    "startDateOfJourney":"2026-12-25",
    "endDateOfJourney":"2026-12-28",
    "nameOfHotels":"Mountain View Hotel",
    "placesVisited":"Manali, Solang Valley",
    "totalCost":15000,
    "tripType":"leisure",
    "experience":"Deployment verification",
    "shortDescription":"Sample trip for backend API testing",
    "featured":true
  }'
curl -sS http://localhost:3000/trip | python3 -m json.tool
```

Copy the returned document ID. Replace `TRIP_ID` below:

```bash
curl -sS -w '\nHTTP Status: %{http_code}\n' http://localhost:3000/trip/TRIP_ID
```

Actual observed results: Manali was created with HTTP 201; list and details returned HTTP 200. Goa was subsequently inserted through the React UI and both records were visible in Atlas.

## 10. React frontend build

The actual file is `frontend/src/url.js` (singular), not urls.js. It already implements a deployment-safe default:

```javascript
export const baseUrl = process.env.REACT_APP_BACKEND_URL || window.location.origin;
```

`src/api.js` creates an Axios client using this base URL and resolves local upload URLs. Since Nginx routes the API paths and UI paths on the same origin, no hardcoded IP or extra frontend development server is required.

```bash
cd ~/TravelMemory/frontend
cat src/url.js
cat src/api.js
cat src/App.js
cat .env.example
find . -maxdepth 1 -name '.env*' -type f
printenv REACT_APP_BACKEND_URL
free -h
df -h /
npm ci
npm list --depth=0
npm audit
```

Keep `REACT_APP_BACKEND_URL` unset/empty in the production build. Do not copy the example localhost URL into an active CRA environment file. If there is an active frontend .env override, review it privately before building.

### Historical frontend remediation (already committed)

```bash
npm audit --audit-level=high
cp package.json /tmp/travelmemory-frontend-package.json.bak
cp package-lock.json /tmp/travelmemory-frontend-package-lock.json.bak
npm audit fix
npm explain websocket-driver
npm explain react-router
npm view react-router-dom@7.18.8 engines peerDependencies
grep -RInE 'react-router-dom|BrowserRouter|<Route|useNavigate|useParams|useLocation|useHistory' src/
npm install react-router-dom@7.18.8 --save-exact
npm list react-router-dom react-router
npm audit
```

The compatible fixes and Router upgrade reduced reported vulnerabilities from 80 to 34. The remaining legacy CRA issues are documented in section 16.

### Production build

```bash
# From frontend/
REACT_APP_BACKEND_URL= npm run build
ls -lah build/
du -sh build/
test -f build/index.html && echo 'PASS: index.html exists'
ls -lh build/static/js/
ls -lh build/static/css/
```

The observed build compiled successfully. Main JavaScript was 101.81 kB after gzip; total measured build directory was 1.6 MB including source maps.

A Babel dependency declaration warning was present but did not prevent compilation. Document the warning and plan migration to maintained tooling. Do not run `npm start` publicly or blindly use `npm audit fix --force`.

## 11. Nginx deployment

### 11.1 Publish static assets

```bash
cd ~/TravelMemory/frontend
sudo mkdir -p /var/www/travelmemory
sudo cp -r build/. /var/www/travelmemory/
sudo chown -R root:root /var/www/travelmemory
sudo find /var/www/travelmemory -type d -exec chmod 755 {} \;
sudo find /var/www/travelmemory -type f -exec chmod 644 {} \;
sudo find /var/www/travelmemory -type f -name '*.map' -delete
sudo -u www-data test -r /var/www/travelmemory/index.html && echo 'PASS: Nginx can read index.html'
sudo du -sh /var/www/travelmemory/
```

The deployed directory was approximately 380 KB after map removal. For future releases, use a clean release directory and atomic switch to avoid stale assets.

### 11.2 Nginx configuration

The following versioned server block is stored in `deployment/nginx/travelmemory.conf` and reflects the tested single-instance configuration.

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    root /var/www/travelmemory;
    index index.html;
    server_tokens off;
    access_log /var/log/nginx/travelmemory-access.log;
    error_log /var/log/nginx/travelmemory-error.log;
    client_max_body_size 6M;

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    gzip on;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;

    location ~ ^/(trip|uploads|health|hello)(/|$) {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 10s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;
    }

    location ~ /\. { deny all; }
    location ~ \.map$ { deny all; }

    location /static/ {
        expires 1y;
        try_files $uri =404;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

This serves React routes at /, /addexperience and /experiencedetails/:id, while preserving API paths. The 6 MB Nginx request limit allows multipart overhead for the application's 5 MB image limit.

### 11.3 Enable the site

```bash
cd ~/TravelMemory
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak
sudo install -m 644 deployment/nginx/travelmemory.conf /etc/nginx/sites-available/travelmemory
# Run only if the default symlink exists:
sudo unlink /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/travelmemory /etc/nginx/sites-enabled/travelmemory
sudo nginx -t
# Continue only if the test passed:
sudo systemctl reload nginx
sudo systemctl is-active nginx
sudo systemctl is-active travelmemory-backend
ls -lah /etc/nginx/sites-enabled/
sudo ss -ltnp 'sport = :80'
```

If already enabled, do not repeat the unlink/ln steps; validate and reload instead. If validation fails, restore the original links/configuration before reloading.

## 12. End-to-end verification

### 12.1 Five local checks

```bash
curl -I http://localhost/
curl -i http://localhost/health
curl -sS http://localhost/trip | python3 -m json.tool
curl -I http://localhost/addexperience
# Use the actual hashed JavaScript filename from the deployed folder:
JS_FILE=$(find /var/www/travelmemory/static/js -maxdepth 1 -name 'main.*.js' -printf '%f\n' | head -n 1)
curl -I "http://localhost/static/js/$JS_FILE"
```

| Test | Observed outcome |
|---|---|
| Frontend HTML | 200 OK |
| Backend proxy health | 200 OK, db connected |
| Trip list through proxy | Manali and Goa records |
| SPA fallback | 200 OK, same index.html |
| JavaScript bundle | 200 OK, application/javascript, one-year cache |

### 12.2 Browser and Atlas checks

1. On laptop, open `http://YOUR_EC2_PUBLIC_IP` (not in Bash).
2. Confirm TravelMemory home page and existing trips.
3. Add a dummy trip through the UI without private/personal information.
4. Verify the details page and reload the direct link.
5. In Atlas → Data Explorer → Cluster0 → travelmemory → tripdetails, verify documents.
6. Recheck with `curl -sS http://localhost/trip | python3 -m json.tool`.

### 12.3 Pending upload and recovery tests

- Submit an image file under 5 MB through Add Experience or use a non-personal image on EC2:

```bash
# Replace /path/to/sample.jpg with an actual small test file.
curl -i -X POST http://localhost/trip \
  -F 'tripName=Upload test' \
  -F 'startDateOfJourney=2026-12-15' \
  -F 'endDateOfJourney=2026-12-18' \
  -F 'shortDescription=Image upload validation' \
  -F 'tripType=leisure' \
  -F 'image=@/path/to/sample.jpg'
ls -lah ~/TravelMemory/backend/uploads/
# Substitute the returned image filename:
curl -I http://localhost/uploads/IMAGE_FILENAME
```

- Verify image rendering after refresh.
- In an approved maintenance window, test service restart; reboot is a separate test requiring reconnection.

```bash
sudo systemctl restart travelmemory-backend
sudo systemctl is-active travelmemory-backend
curl -fsS http://localhost/health
# Optional planned reboot with downtime:
# sudo reboot
# Reconnect, then run:
sudo systemctl is-enabled nginx travelmemory-backend
sudo systemctl is-active nginx travelmemory-backend
curl -fsS http://localhost/health
```

These tests are instructions, not evidence of execution.

## 13. Elastic IP configuration

The static IP was allocated and associated with the EC2 instance, and MongoDB health, CORS and existing trip retrieval were successfully checked afterward.

1. EC2 → Network & Security → Elastic IPs → Allocate Elastic IP address.
2. Select Mumbai network border group and Amazon IPv4 pool; name it TravelMemory-EIP.
3. Actions → Associate Elastic IP address → Instance → select the existing server and its primary private IP.
4. In Atlas, add the new public IP /32 and wait for Active. After verifying the new connection, remove the obsolete IP entry.
5. Reconnect using the new IP. Update CORS, restart and test.

```bash
hostname
curl -4 -sS --max-time 10 https://checkip.amazonaws.com
sudo systemctl is-active nginx
sudo systemctl is-active travelmemory-backend
cd ~/TravelMemory/backend
# Replace this placeholder with your actual Elastic IP:
EIP=YOUR_ELASTIC_IP
sed -i "s|^CORS_ORIGIN=.*|CORS_ORIGIN=http://$EIP|" .env
chmod 600 .env
grep -E '^(PORT|CORS_ORIGIN|NODE_ENV|TRUST_PROXY)=' .env
sudo systemctl restart travelmemory-backend
sudo systemctl status travelmemory-backend --no-pager
curl -i http://localhost:3000/health
curl -i http://localhost/health
curl -i -H "Origin: http://$EIP" http://localhost/trip
```

Expected: HTTP 200, `{"status":"ok","db":"connected"}`, CORS response header matching the new IP, and existing records. Verify the new URL in the laptop browser. Frontend rebuild is unnecessary when same-origin routing is preserved.

An Elastic IP stays allocated until released, but it does not guarantee the application remains online if the instance or service is stopped. Public IPv4 addresses incur charges; see section 20.

## 14. Scaling and ALB — pending

**This section is a proposed implementation, not completed evidence.** The assignment requires multiple frontend and backend instances, target groups and load balancing. Obtain cost approval before creating resources.

### 14.1 Proposed target architecture

```mermaid
flowchart TD
    U["Browser"] --> CF["Cloudflare DNS / HTTPS"]
    CF --> ALB["Public Application Load Balancer :443"]
    ALB -->|"Default UI routes"| FT["Frontend target group :80"]
    ALB -->|"/trip, /uploads, /health, /hello"| BT["Backend target group :80"]
    subgraph A["Availability Zone A"]
        F1["EC2 frontend A · Nginx"]
        B1["EC2 backend A · Nginx → Node :3000"]
    end
    subgraph B["Availability Zone B"]
        F2["EC2 frontend B · Nginx"]
        B2["EC2 backend B · Nginx → Node :3000"]
    end
    FT --> F1 & F2
    BT --> B1 & B2
    B1 & B2 --> DB["Shared MongoDB Atlas"]
    B1 & B2 --> EFS["Shared EFS uploads"]
    CF -. "Separate restricted direct A-record endpoint" .-> F1
```

For the training deployment, public subnets with tightly restricted security groups and stable backend egress IPs can simplify setup. For production, use private application subnets, secure administration (e.g. SSM), controlled outbound NAT/static egress or an appropriately configured Atlas private connection, and managed secrets. The public ALB needs two suitable subnets in different AZs.

### 14.2 Create instances and security groups

1. Provision two frontend and two backend instances across two AZs in the same VPC. Reuse the existing instance only after deciding how its role changes; do not copy a disk image containing live .env secrets.
2. On frontend nodes install Nginx, clone the fork, build and publish static files using sections 4–6, 10–11. No Node application service needs to run after static files are built.
3. On backend nodes install Node.js/Nginx, clone the fork, install production dependencies, configure secrets separately, install systemd service and use the same Atlas database.
4. Give backend instances stable outbound IPs and add each to Atlas as /32 (or use approved NAT egress IPs). Do not allow all IPs.
5. Create the following SGs and attach them to the appropriate resources.

| SG | Inbound | Outbound |
|---|---|---|
| ALB-SG | Public 80/443 as needed; restrict to Cloudflare origin traffic when possible | TCP 80 to frontend/backend SGs |
| Frontend-SG | TCP 80 from ALB-SG; admin SSH only from approved source | Required update/build access |
| Backend-SG | TCP 80 from ALB-SG; admin SSH only from approved source | Atlas/DNS/HTTPS and EFS as needed |
| EFS-SG | TCP 2049 from Backend-SG | Required return traffic |

Port 3000 should not accept public traffic. Keep the backend's Nginx proxy local to each Node instance. A direct-access frontend demonstration needs its own restricted SG rule, hostname and TLS plan; do not expose an unrestricted bypass of the ALB.

### 14.3 Frontend and backend Nginx roles

For **frontend-only targets**, adapt the tested site configuration: keep static hosting, SPA fallback, cache and security directives; remove the local backend proxy block. Add an exact frontend health endpoint:

```nginx
location = /frontend-health {
    default_type text/plain;
    return 200 "ok";
}
```

For **backend-only targets**, use a server on port 80 that forwards the API paths to `127.0.0.1:3000` and returns 404 for unrelated paths. Example:

```nginx
server {
    listen 80 default_server;
    server_name _;
    client_max_body_size 6M;
    server_tokens off;

    location ~ ^/(trip|uploads|health|hello)(/|$) {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
        proxy_connect_timeout 10s;
        proxy_read_timeout 30s;
    }

    location / { return 404; }
}
```

The above assumes instances accept traffic only from the trusted ALB. Do not apply hop-count trust blindly. Verify and sanitize forwarded headers, configure Express trust for the actual proxy chain including Cloudflare if applicable, and test rate limiting by real client IP. Update `CORS_ORIGIN` to the final HTTPS origin.

Install your role-specific Nginx config as in section 11, validate, then reload.

```bash
sudo nginx -t
sudo systemctl reload nginx
# On frontend nodes:
curl -i http://localhost/frontend-health
# On backend nodes:
curl -i http://localhost/health
```

For an alternate direct frontend DNS name, the frontend-only node cannot serve APIs by itself. Either restrict the A-record endpoint to a static/health demonstration or configure dedicated, secure API forwarding to the ALB without creating routing loops. The full application must be tested via the ALB domain.

### 14.4 Shared uploads with EFS

Local uploads are not consistent across backend instances. Before testing multi-node uploads:

1. Create a regional EFS filesystem with encryption at rest.
2. Create mount targets in both AZs; attach EFS-SG.
3. Create an access point for uploads with permissions matching the unprivileged application UID/GID (verify with `id ubuntu`).
4. Install the EFS mount helper using AWS's documented method for the Ubuntu release. Confirm `mount.efs` is available; do not assume it is installed.
5. Create mount point, mount with TLS, and configure persistent mounting on **each backend node**.

```bash
id ubuntu
command -v mount.efs
sudo mkdir -p /mnt/travelmemory-uploads
# Replace placeholders with actual EFS filesystem/access point IDs:
sudo mount -t efs -o tls,accesspoint=fsap-REPLACE fs-REPLACE:/ /mnt/travelmemory-uploads
findmnt /mnt/travelmemory-uploads
sudo -u ubuntu test -w /mnt/travelmemory-uploads && echo 'PASS: uploads writable'
sudo nano /etc/fstab
```

Add one validated fstab entry (replace IDs; do not duplicate):

```fstab
fs-REPLACE:/ /mnt/travelmemory-uploads efs _netdev,tls,accesspoint=fsap-REPLACE 0 0
```

For a migration, back up existing uploads and copy them to the shared volume while writes are paused. Change `UPLOAD_DIR=/mnt/travelmemory-uploads` in each backend .env. Add a systemd drop-in so backend startup requires the shared mount:

```bash
sudo systemctl edit travelmemory-backend
```

In the editor:

```ini
[Unit]
RequiresMountsFor=/mnt/travelmemory-uploads
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart travelmemory-backend
curl -fsS http://localhost/health
```

Use IAM authorization and an EFS file-system policy if implemented (then mount with `iam` and appropriate instance roles). Test uploading via one backend, fetching the same path from the other, and restarting both. Do not claim shared storage is working without those tests. S3 is an alternative but would require code changes and object-access design.

### 14.5 Create target groups and ALB (AWS console)

EC2 → Target Groups → Create target group.

| Setting | Frontend target group | Backend target group |
|---|---|---|
| Name | TravelMemory-FE-TG | TravelMemory-BE-TG |
| Target type | Instances | Instances |
| Protocol/port | HTTP/80 | HTTP/80 |
| VPC | same VPC | same VPC |
| Health check path | /frontend-health | /health |
| Success matcher | 200 | 200 |
| Registered targets | frontend A and B | backend A and B |

EC2 → Load Balancers → Create Application Load Balancer:

- Name: TravelMemory-ALB
- Scheme: Internet-facing
- IP address type: IPv4
- Select two public subnets in different AZs
- ALB-SG
- Temporary HTTP listener 80 (for restricted lab testing); final HTTPS listener 443 with ACM certificate as described next.
- Default action: forward to TravelMemory-FE-TG.
- Add higher-priority path rule for `/trip`, `/trip/*`, `/uploads`, `/uploads/*`, `/health`, `/hello` forwarding to TravelMemory-BE-TG. If the console limits conditions, split into several rules.

Wait for all targets to be healthy. Do not hardcode IPs of load balancer nodes.

```bash
# Test from an approved client after replacing the hostname:
ALB_DNS=YOUR_ALB_DNS_NAME
curl -I "http://$ALB_DNS/"
curl -i "http://$ALB_DNS/health"
curl -fsS "http://$ALB_DNS/trip" | python3 -m json.tool
```

Set the backend CORS allowlist for any authorized temporary ALB browser origin before POST testing. Test frontend navigation, API reads/writes and image retrieval from both target nodes. In a controlled window, stop/deregister one target at a time, verify the remaining healthy target serves requests, restore it and re-check health. Record node-specific logs or a harmless instance identifier to show distribution. Do not claim high availability or automatic scaling until tests and Auto Scaling configuration (if used) are complete.

## 15. Cloudflare and HTTPS — pending

Use an owned domain. Example names below use `example.com` solely as a placeholder. Domain registration, certificates and DNS have not yet been configured.

### 15.1 ACM and ALB TLS

1. In AWS Certificate Manager (same region as ALB), request a public certificate for `travelmemory.example.com`.
2. Copy ACM-provided DNS validation CNAME records into the authoritative DNS zone (DNS-only). Wait for certificate Issued.
3. Add an HTTPS listener on the ALB, port 443, using the ACM certificate.
4. Copy the application forwarding rules onto HTTPS. Change HTTP listener to redirect to HTTPS after confirming certificate and routing.
5. Configure backend CORS to `https://travelmemory.example.com`, restart each backend and verify.

```bash
cd ~/TravelMemory/backend
sed -i 's|^CORS_ORIGIN=.*|CORS_ORIGIN=https://travelmemory.example.com|' .env
sudo systemctl restart travelmemory-backend
curl -fsS http://localhost/health
```

Use your real domain rather than example.com. Multiple allowed origins can be comma-separated.

### 15.2 Cloudflare DNS

1. Add your domain to Cloudflare and update registrar nameservers as directed.
2. Wait for the zone to activate.
3. DNS → Records → Add record.

| Type | Name | Target | Purpose |
|---|---|---|---|
| CNAME | travelmemory | Actual ALB DNS hostname (no URL scheme) | Main application |
| A | direct | Elastic IP of designated frontend instance | Required direct endpoint demonstration |

Use DNS-only during validation as appropriate; enable proxying for the main hostname after origin TLS works. The A record must be on a separate hostname, not on the same hostname as a CNAME. Restrict the direct endpoint and configure a valid certificate if exposing it over HTTPS. Do not publish it as a public bypass.

Cloudflare SSL/TLS encryption mode: **Full (strict)** with a valid origin certificate. Do not use Flexible mode. Restrict the ALB origin to Cloudflare traffic using maintained IP ranges and appropriate additional origin-authentication controls where feasible. Configure HTTPS redirects and test with an approved origin.

### 15.3 Verification after setup

```bash
# Run from laptop/approved client; use your actual domains:
nslookup travelmemory.example.com
nslookup direct.example.com
curl -I https://travelmemory.example.com/
curl -i https://travelmemory.example.com/health
curl -fsS https://travelmemory.example.com/trip | python3 -m json.tool
curl -I http://travelmemory.example.com/
```

Check trusted TLS certificate, HTTP-to-HTTPS redirect, SPA deep links, database read/write, target health and uploads across instances. Cloudflare-proxied DNS may show Cloudflare addresses instead of the origin; use the console to verify CNAME/A record values.

## 16. Security assessment

| Area | Observed outcome |
|---|---|
| Backend initial audit | 4 vulnerabilities: 2 moderate, 2 critical |
| Backend production audit after Mongoose upgrade | 0 reported at test time |
| Backend development dependencies | 2 moderate reported before exclusion; nodemon not installed in production |
| Frontend initial audit | 80 total |
| Frontend after compatible audit fix | 36 total |
| Frontend after Router upgrade | 34 total (9 low, 10 moderate, 14 high, 1 critical) |
| React Router packages | No known vulnerability reported by final audit |
| Remaining critical frontend issue | websocket-driver via CRA development server chain |
| Frontend reduction | (80 − 34) / 80 = 57.5% |
| Git secret scan | No matches for tested patterns before initial push |

Implemented: restricted environment permissions, Git exclusion, scoped Atlas user, IP allowlisting, non-root Node service, Nginx security headers, build assets only, removed deployed source maps, request-size limits and application rate-limit headers.

**Outstanding risks / recommended actions before public showcase:**

- HTTPS and authenticated/authorized writes: CORS is not authentication. Protect POST /trip (including uploads) with authorization or restrict writes during a public read-only demo.
- Bind the single-instance backend to loopback (modify the listen host in index.js deliberately, verify syntax, restart, test) or ensure network rules prohibit direct access.
- The observed single-instance `TRUST_PROXY=0` means client requests may share the Nginx proxy IP for rate limiting. Once Express is reachable only through local Nginx and Nginx overwrites client forwarding headers, set trust to one hop and test. Reassess for ALB/Cloudflare rather than reusing the same hop count.
- Rationalize duplicate security headers observed from Helmet and Nginx. Add a tested frontend Content Security Policy compatible with the application; preserve safe upload response types.
- Audit dependencies regularly; migrate unsupported CRA tooling to maintained tooling after compatibility testing. Do not claim all vulnerabilities fixed. Build-time packages still have risks despite no public dev server.
- Rotate any previously exposed credentials/tokens; review Atlas IP entries, use least privilege and redact sensitive screenshots. Use a managed secret store in a stronger production setup.
- Add logging/monitoring, alarms and backups. Free Atlas backups/auto-scaling were not enabled. Do not store sensitive real travel information in this lab.

Optional repeatable audit summary:

```bash
cd ~/TravelMemory/backend
npm audit --omit=dev
cd ../frontend
npm audit --json | node -e 'const a=JSON.parse(require("fs").readFileSync(0,"utf8")); console.log(a.metadata.vulnerabilities)'
```

## 17. Troubleshooting

| Symptom | Checks / solution |
|---|---|
| SSH timeout or browser connect failure | Verify public IP, internet gateway, subnet routes, security group source, status checks and authorized username/key. |
| Browser uses private IP | Use the EC2 public IPv4/Elastic IP or domain. |
| Local commands show Windows/MINGW | Connect to EC2; Ubuntu prompt is different. |
| curl -version fails | Use curl --version. |
| Bash rejects export const ... | This is JavaScript in src/url.js, not a shell command. |
| MongoDB bad auth | Reset dedicated DB user password if needed, URL-encode reserved characters, update .env privately and restart. |
| MongoDB timeout | Check current egress IP in Atlas, DNS, cluster status, TLS and outbound rules. |
| Port 3000 not listening | Check service logs; use systemd, not foreground npm start alone. |
| 403 viewing React build | Ensure Nginx worker can traverse directories and read deployed files. |
| 502 from Nginx | Check Node service and local port 3000; inspect proxy target. |
| 404 on direct React route | Configure SPA try_files fallback. |
| Invalid Nginx config / duplicate default server | Disable only obsolete default site link and validate before reload. |
| CORS rejected after IP change | Update allowed origin and restart backend; verify response header. |
| npm audit fix suggests react-scripts@0.0.0 | Do not force; evaluate targeted fixes/migration and test build. |
| Babel warning with successful build | Document legacy dependency warning, plan maintained tooling migration. |
| Images missing after scaling | Use shared storage, verify mounting and file permissions on all nodes. |
| ALB targets unhealthy | Verify listener/target ports, SGs, service readiness and correct health path. |
| HTTPS/domain failure | Check authoritative DNS, ACM validation, origin certificate, SNI and Cloudflare SSL mode. |

Common diagnostic commands:

```bash
sudo systemctl status nginx travelmemory-backend --no-pager
sudo journalctl -u travelmemory-backend -n 50 --no-pager
sudo nginx -t
sudo tail -n 50 /var/log/nginx/travelmemory-error.log
sudo ss -ltnp
curl -i http://localhost:3000/health
curl -i http://localhost/health
curl -4 -sS --max-time 10 https://checkip.amazonaws.com
free -h
df -h /
```

On Windows PowerShell, verify the actual EC2 address:

```powershell
Test-NetConnection -ComputerName YOUR_EC2_PUBLIC_IP -Port 22
Test-NetConnection -ComputerName YOUR_EC2_PUBLIC_IP -Port 80
```

Avoid displaying logs that contain credentials publicly.

## 18. GitHub workflow

### 18.1 Deployment configuration preservation (already completed)

```bash
cd ~/TravelMemory
mkdir -p deployment/nginx deployment/systemd docs architecture screenshots
sudo install -o ubuntu -g ubuntu -m 644 /etc/nginx/sites-available/travelmemory deployment/nginx/travelmemory.conf
sudo install -o ubuntu -g ubuntu -m 644 /etc/systemd/system/travelmemory-backend.service deployment/systemd/travelmemory-backend.service
git remote -v
git status --short
git diff --stat
git check-ignore -v backend/.env
git ls-files -- backend/.env frontend/.env
git add backend/package.json backend/package-lock.json frontend/package.json frontend/package-lock.json deployment/nginx/travelmemory.conf deployment/systemd/travelmemory-backend.service
git diff --cached --name-status
git diff --cached --check
git grep --cached -lI -E 'BEGIN .*PRIVATE KEY|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]+|github_pat_|mongodb(\+srv)?://[^[:space:]]+:[^[:space:]]+@|aws_secret_access_key'
```

The grep command reports matching filenames, not a comprehensive secret scan. An exit code of 1 means no match. Review matches privately and use a dedicated secret scanner before publication; image contents cannot be checked with text grep.

```bash
git config --local user.name "mahidev0"
git config --local user.email "YOUR_GITHUB_NOREPLY_OR_VERIFIED_EMAIL"
git commit -m "Deploy TravelMemory on AWS EC2 with Nginx, systemd and dependency security upgrades"
git -c credential.helper= push origin main
git status
git log -1 --oneline
git ls-remote origin refs/heads/main
```

The recorded commit is `395a3708a85bde4f941a45d8fde031eee53ae29d`. It was pushed successfully. Do not repeat the same commit if there are no changes.

For HTTPS Git authentication, use a short-lived fine-grained PAT scoped to this repository with Contents read/write, or an authorized SSH key. Paste PAT only at the password prompt. Never put it in a remote URL, command history, screenshot or README.

### 18.2 Upload this README and evidence from laptop

Use a fresh clone in a dedicated folder to avoid accidentally staging unrelated assignments. Run in Windows Git Bash:

```bash
cd ~/Documents
git clone https://github.com/mahidev0/TravelMemory.git TravelMemory-submission
cd TravelMemory-submission
git rev-parse --show-toplevel
git remote -v
git branch --show-current
git status --short
git pull --ff-only origin main
mkdir -p screenshots architecture docs
```

Copy the downloaded README.md to the root of this clone (replace the existing README intentionally). Copy only selected, sanitized screenshots into screenshots/ and your exported diagram into architecture/. Preserve the original LICENSE and source attribution. Do not copy screenshots containing passwords or tokens.

```bash
# Verify filenames after copying:
ls -l README.md
find screenshots architecture docs -type f
git status --short
git add README.md
# After checking their contents, stage exact evidence files or dedicated folders:
git add screenshots/ architecture/ docs/
git diff --cached --stat
git diff --cached --name-status
git diff --cached --check
git ls-files -- backend/.env frontend/.env
git grep --cached -lI -E 'BEGIN .*PRIVATE KEY|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]+|github_pat_|aws_secret_access_key'
git commit -m "Document AWS deployment, testing and architecture evidence"
git -c credential.helper= push origin main
git status
```

The evidence folder command may report nothing to add if those folders are empty; stage only existing files. If a secret scan flags the documentation because it describes a secret pattern, inspect and distinguish placeholders from real credentials. Never bypass GitHub secret-protection warnings.

## 19. Evidence and architecture deliverables

The evidence below is an index of recommended names corresponding to the recorded deployment activities. The screenshots themselves are **not embedded or bundled in this README**. Upload actual sanitized files with these names (or edit the index to match actual filenames); do not manufacture evidence.

| Suggested file in screenshots/ | Evidence | Status of underlying activity |
|---|---|---|
| 01-EC2-Instance-Creation.png | EC2 instance and status checks | Completed |
| 02-Security-Group-Configuration.png | Inbound rules | Completed |
| 03-EC2-SSH-Connectivity.png | Ubuntu login | Completed |
| 04-Required-Packages-Installation.png | Git, Nginx, curl | Completed |
| 08-Nginx-External-Connectivity.png | Welcome page | Completed |
| 09-GitHub-Repository-Cloning.png | Clone and remote | Completed |
| 10-NodeJS-NPM-Installation.png | Version checks | Completed |
| 11-Backend-Dependencies-Installation.png | npm ci and dependencies | Completed |
| 12-Critical-Vulnerability-Detection.png | Original backend audit | Completed |
| 13-Backend-Security-Remediation.png | Mongoose/driver update | Completed |
| 14-Production-Dependencies-Verification.png | Zero reported production vulnerabilities | Completed |
| 15-MongoDB-Atlas-Project-Creation.png | Atlas project | Completed |
| 16-MongoDB-Atlas-Free-Cluster-Deployment.png | Cluster0 | Completed |
| 17-MongoDB-Atlas-IP-Access-Configuration.png | IP restrictions | Completed |
| 18-MongoDB-Database-User-RBAC.png | Database role | Completed |
| 20-Environment-File-Security-Verification.png | Git ignore and permission checks, no secrets | Completed |
| 23-Backend-Deployment-MongoDB-Connection-Success.png | Startup logs | Completed |
| 24-Backend-Systemd-Service-Configuration.png | Persistent service | Completed |
| 25-Backend-Health-Check-Success.png | Health HTTP 200 | Completed |
| 26-Backend-Hello-API-Verification.png | Hello endpoint | Completed |
| 27-Backend-Trip-API-Read-Success.png | GET /trip | Completed |
| 28-Backend-Trip-API-Write-Success.png | POST 201 | Completed |
| 30-Backend-Get-Trip-By-ID-Success.png | Details HTTP 200 | Completed |
| 33-Frontend-Dependencies-Installation-and-Vulnerability-Detection.png | Initial audit | Completed |
| 36-Frontend-Security-Remediation-Result.png | Compatible fixes | Completed |
| 41-React-Router-Security-Remediation-Verification.png | Router upgrade audit | Completed |
| 44-React-Production-Build-Success.png | Build compilation | Completed |
| 46-Frontend-Static-Files-Deployment-and-Permissions.png | Web root access | Completed |
| 47-Nginx-Virtual-Host-and-Reverse-Proxy-Configuration.png | Proxy config | Completed |
| 48-Nginx-Site-Activation-and-Service-Verification.png | Services and syntax | Completed |
| 50-Nginx-Reverse-Proxy-Backend-Health-Check.png | Health through Nginx | Completed |
| 51-Nginx-Reverse-Proxy-Trip-API-Success.png | Trip data through Nginx | Completed |
| 52-React-SPA-Routing-Verification.png | SPA fallback | Completed |
| 53-Nginx-Static-Assets-and-Cache-Verification.png | JavaScript HTTP 200 | Completed |
| 54-TravelMemory-Public-Application-Deployment-Success.png | Live homepage | Completed |
| 55-Frontend-New-Trip-Creation-and-Details-Verification.png | Goa created through UI | Completed |
| 57-MongoDB-Atlas-Collection-and-Documents-Verification.png | Two persisted records | Completed |
| 58-React-Deep-Link-and-Browser-Refresh-Verification.png | Details URL (hard refresh separately unconfirmed) | Partial |
| 64-GitHub-Pre-Commit-Security-Verification.png | Basic scan | Completed |
| 66-GitHub-Push-and-Remote-Synchronization-Success.png | Push commit | Completed |
| 67-AWS-Elastic-IP-Allocation-and-Association-Success.png | Static IP association | Completed |
| 68-MongoDB-Atlas-Elastic-IP-Access-Configuration.png | Updated network list | Completed |
| 71-Elastic-IP-Backend-Health-and-CORS-Verification.png | Health and allowed origin | Completed |


### Draw.io deliverable

Open [diagrams.net](https://app.diagrams.net/) and recreate the implemented architecture in section 2, then the planned/implemented multi-AZ architecture in section 14 on a second page. Clearly mark planned infrastructure as such until actually deployed. Use labeled arrows for HTTP/HTTPS, Nginx → Node port 3000, Atlas TLS, EFS and ALB target rules. Export both the editable `.drawio` and PNG/PDF versions. Save as `architecture/TravelMemory-Architecture.drawio` and `architecture/TravelMemory-Architecture.png`. Mermaid previews in this README supplement, but do not replace, the requested Draw.io file.

### Submission

Repository URL: https://github.com/mahidev0/TravelMemory

After completing the remaining mandatory requirements and uploading the actual evidence, put this URL in the requested text, Word or PDF submission document and upload it to Vlearn. Verify repository access for the evaluator in advance.

## 20. Cost management and cleanup

For learning, check AWS billing and budgets before provisioning extra resources. EC2, EBS, public IPv4/Elastic IP, ALB usage, NAT and EFS can incur separate charges. An allocated Elastic IP may incur charges even when EC2 is stopped. Domain registration and renewal may cost extra. Do not promise free hosting.

When the evaluator no longer needs the demo:

1. Back up needed data, evidence and source; verify submission requirements first.
2. Remove public DNS records and retire the ALB/target groups if created.
3. Stop or terminate only dedicated EC2 instances, after backup; termination can destroy attached data.
4. Release unused Elastic IPs, remove unused EBS/EFS/NAT and associated dedicated networking only after checking dependencies.
5. Remove obsolete Atlas access list entries, revoke unused PATs and rotate credentials.
6. Retain/close the Atlas cluster according to assessment needs. Do not delete shared resources.
7. Verify billing and resource inventory. A stopped instance is not an online demo.

## 21. References

- [Original TravelMemory project](https://github.com/UnpredictablePrashant/TravelMemory)
- [AWS Elastic IP documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)
- [AWS EC2 documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [AWS ALB security groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html)
- [AWS ALB target group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [AWS EFS access point mounts](https://docs.aws.amazon.com/efs/latest/ug/mounting-access-points.html)
- [MongoDB Atlas driver connection](https://www.mongodb.com/docs/atlas/driver-connection/)
- [MongoDB Atlas access and connectivity](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)
- [npm clean installation](https://docs.npmjs.com/cli/commands/npm-ci/)
- [npm configuration and force behavior](https://docs.npmjs.com/using-npm/config/)
- [Nginx documentation](https://nginx.org/en/docs/)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Cloudflare SSL/TLS documentation](https://developers.cloudflare.com/ssl/)
- [AWS pricing](https://aws.amazon.com/vpc/pricing/)

---

**Learning outcomes:** EC2 networking, Linux administration, reverse proxy design, MERN deployment, service persistence, dependency remediation, secure configuration, database connectivity, Git workflows and troubleshooting. This project is a learning demonstration; the multi-instance, ALB, custom domain and security improvements remain the next milestones.
