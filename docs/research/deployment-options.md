# Deployment options for rbennett.io (tiny personal Django site)

Researched 2026-11-27. Every price and factual claim below is tagged with a source ID like **[S1]**. The full URLs are in the [Sources](#sources) table at the end, and **all of them were retrieved on 2026-11-27**. Only primary sources were used: vendor pricing pages, vendor docs, first-party announcements and changelogs, the AWS Price List API, and first-party GitHub repos/issue trackers. Sections marked **Judgement** are my opinion, not sourced fact. Anything I could not verify is marked **UNVERIFIED** and collected in [Unverified / open items](#unverified--open-items).

Conventions: a month is 730 hours (AWS's usual convention) unless noted. Prices are USD, before tax. AWS prices are for **us-west-2 (Oregon)** unless noted.

---

## 1. Why the October 2026 bill was only $4.87

### Facts

- **The T4g free trial is still running, and it ends on 2026-12-31.** The EC2 FAQ says: "The T4g free trial is available for a limited time until December 31, 2026", and "Starting January 1, 2027, customers running on t4g.small instances will be automatically switched" to On-Demand pricing unless they have a Reserved Instance or Savings Plan [S1].
- The trial gives "750 free hours per month" of t4g.small. The hours are pooled across Regions, and all existing and new accounts are enrolled automatically [S1].
- **The trial covers only the instance.** "Only the t4g.small infrastructure cost is included and covered under the free trial" [S1]. EBS, public IPv4 and data transfer are not included. Surplus CPU credits are billed [S1].
- While the RI was active, "the RI plan applies first to any usage on an hourly basis" [S1]. So from roughly August 2026 onward, when the RI term ended (2026-08-02), the free trial has been absorbing the instance cost.
- October 2026 had 744 hours, which is under 750, so the t4g.small showed up as a $0 line item [S1].

Remaining October charges (us-west-2 list prices):

| Item | Rate | October (744 h) | Source |
|---|---|---|---|
| t4g.small instance | $0.0168/h on-demand, waived by the trial | $0.00 | [S2], [S1] |
| Public IPv4 address | $0.005/h (in-use or idle) | $3.72 | [S3] |
| gp3 EBS root volume, **assumed 8 GiB** | $0.08/GB-month | $0.64 | [S4] |
| Route 53 hosted zone | $0.50/zone/month, plus $0.40 per million queries | $0.50 | [S5] |
| S3 backups (a few MB, versioned) | $0.023/GB-month; $0.005/1k PUT | ≈ $0.01 | [S6] |
| **Total** | | **≈ $4.87** | |

**Judgement:** The $4.87 is fully explained by IPv4 ($3.72), the root volume ($0.64), the hosted zone ($0.50) and pennies of S3/DNS usage. The 8 GiB root-volume size is my assumption (it is the common AL2023 default, **UNVERIFIED** for this instance). The arithmetic matches the bill to the cent, which supports it. To confirm, look at Cost Explorer grouped by usage type.

### Projected cost of the current setup from January 2027

| Item | Monthly (730 h) | Source |
|---|---|---|
| t4g.small on-demand, $0.0168/h | $12.26 | [S2] |
| Public IPv4, $0.005/h | $3.65 | [S3] |
| gp3 8 GiB | $0.64 | [S4] |
| Route 53 hosted zone | $0.50 | [S5] |
| S3 backups | ≈ $0.01 | [S6] |
| **Total** | **≈ $17.06/mo** (about 3.5x today's bill, and above the $10 ceiling) | |

Other things found in the repo that matter for every option. These come from reading `deployment/` at commit `f4829dd`.

> **Note added at the end of the research:** While I was researching, uncommitted working-tree edits appeared in `deployment/cloud-init.yaml`, `deployment/README.md` and `deployment/django_rbennettio.ini`. I did not make them. They add an `rbennettio-uwsgi` systemd service and a weekly `certbot-renew.timer`. If those edits are committed and applied to the server, the first two bullets below are resolved for new instances. The live server still needs checking.

- **HTTPS renewal is probably not automatic today.** `cloud-init.yaml` installs certbot with pip in `/opt/certbot` but adds no renewal cron or systemd timer, and the README describes renewal as manual. Certbot's pip instructions tell you to add a cron job yourself [S7]. AL2023 does not ship cron (cronie) and recommends systemd timers instead [S8]. **Judgement:** check `/etc/crontab` and `systemctl list-timers` on the box. If neither shows a renewal job, the certificate depends on someone remembering to renew it.
- uWSGI is started by hand with `daemonize=` and is not a systemd unit, so it will not come back after a reboot.
- AL2023 does not install security updates automatically. You choose when to move to a newer repository version with `dnf check-release-update` / `dnf upgrade --releasever=...` [S9]. AL2023 standard support ends 2027-06-30 and maintenance (security fixes only) ends 2029-06-30 [S10].

---

## 2. Options

### A. Stay on EC2, but automated and right-sized

**Pricing facts (us-west-2 on-demand, Linux)** [S2]: t4g.nano $0.0042/h (0.5 GiB), t4g.micro $0.0084/h (1 GiB), t4g.small $0.0168/h (2 GiB). The newer t9g and t8i families cost more at the same size (t9g.nano $0.00521/h, t8i.nano $0.00624/h), so t4g is still the cheapest burstable Arm family [S2]. T4g instances launch in Unlimited mode by default, so sustained CPU above baseline is billed as surplus credits [S11]. The free trial applies only to t4g.small, not nano or micro [S1].

| Variant | Itemized monthly | Total |
|---|---|---|
| A1: keep t4g.small | 12.26 + IPv4 3.65 + EBS 0.64 + R53 0.50 (+ S3 ≈ 0.01) | **$17.06** |
| A2: t4g.micro + public IPv4 | 6.13 + 3.65 + 0.64 + 0.50 | **$10.92** |
| A3: t4g.nano + public IPv4 | 3.07 + 3.65 + 0.64 + 0.50 | **$7.86** |
| A4: t4g.nano, **IPv6-only**, behind CloudFront Free plan | 3.07 + 0.64 + CloudFront $0 (covers the R53 zone) | **$3.71** (micro: $6.77) |

**Avoiding IPv4 (A4), facts:**

- CloudFront supports IPv6-only and dual-stack custom origins (announced 2025-09-08) [S12].
- CloudFront flat-rate plans, launched 2025-11-18, include a **$0 Free plan**: 1M requests and 100 GB per month, no overage charges, a free ACM TLS certificate "with automatic renewal", and coverage of the attached **Route 53 hosted zone fee and DNS queries** [S13][S14].
- The Free plan has limits:
  - Private VPC origins require Business tier or higher [S13].
  - Accounts "using AWS Free Tier" are not eligible [S13].
  - Traffic far above the allowance may be slowed down, but is never billed as overage [S13].

**Avoiding IPv4 (A4), catches:**

- `github.com`, `api.github.com`, `codeload.github.com` and `objects.githubusercontent.com` have **no AAAA (IPv6) records**. I checked this with `dig` on 2026-11-27. PyPI (`pypi.org`, `files.pythonhosted.org`) and `astral.sh` do have AAAA records. So an IPv6-only instance **cannot `git pull` from GitHub**.
- GitHub's own runner-images maintainers said hosted runners can't support IPv6 [S15] (first-party issue, not docs, so **UNVERIFIED** whether this is still true). That means **SSH from Actions to an IPv6-only host is unlikely to work**. Deploys would have to go through AWS APIs instead, for example GitHub Actions uploads an artifact to S3 and then SSM Run Command runs the deploy on the box.
- Whether SSM and S3 are reachable from an IPv6-only subnet without NAT is **UNVERIFIED**.

**SQLite safety:** SQLite stays on the EBS volume, as today. Keep the nightly `sqlite3 .backup` to S3, and optionally add Litestream for continuous replication. Litestream v0.5.x is actively maintained, with v0.5.18 released 2026-11-03 [S16][S17]. Litestream requires WAL mode [S18].

**HTTPS:**

- (a) Keep certbot and add a systemd timer for `certbot renew`. AL2023 has no cron [S8], and certbot's pip install doesn't set up renewal [S7]. Or
- (b) Put CloudFront (Free plan) in front and use its ACM certificate, which renews automatically [S14]. The origin then only needs to accept traffic from CloudFront.

Either way renewal becomes automatic. The CloudFront path also removes certbot entirely.

**GitHub Actions deploy:**

- Use OIDC to assume an IAM role, with `id-token: write` and `aws-actions/configure-aws-credentials` [S19].
- Then either SSH (not possible for A4) or `aws ssm send-command` with `AWS-RunShellScript`. Run Command and Session Manager have "No additional charges for usage on Amazon EC2 instances" [S20].
- Standard GitHub-hosted runners are free for public repos [S21]. The repo appears public, since `cloud-init.yaml` clones it anonymously over HTTPS.

**Maintenance:** You still patch the OS. AL2023 does not auto-apply updates [S9]. Patch Manager is free on EC2 [S20]. You will need to move off AL2023 by mid-2029 [S10].

**Migration effort:** Very low. Same OS and stack. To downsize, stop the instance, change its type, and start it again. Add systemd units for uWSGI and certbot, plus a workflow file.

**Learning value:** Moderate to high. You learn OIDC, IAM, SSM, systemd and GitHub Actions. A4 adds IPv6 and CloudFront.

### B. AWS Lightsail

**Pricing facts** [S22]:

- Linux bundles **with public IPv4**: $5 (0.5 GB RAM, 2 vCPU, 20 GB SSD, 1 TB transfer), $7 (1 GB, 40 GB), $12 (2 GB).
- **IPv6-only** bundles: $3.50 (512 MB), $5 (1 GB), $10 (2 GB).
- "Static IP address" and "DNS management" are included in all plans [S22]. Static IPs cost nothing while attached and are charged when unattached [S23].
- Snapshots cost $0.05/GB-month [S22].
- CDN distributions cost $2.50/mo (50 GB), $10, or $35 [S22].
- Lightsail CDN distributions accept IPv6-only instances as origins (announced 2026-05-18), and serve IPv4 and IPv6 viewers [S24][S25].

| Variant | Itemized monthly | Total |
|---|---|---|
| B1: $5 IPv4 bundle (static IP included), DNS moved to Lightsail DNS | 5.00 | **$5.00** (+$0.50 if DNS stays on Route 53) |
| B2: $7 IPv4 bundle (1 GB) | 7.00 | **$7.00** (+$0.50) |
| B3: $3.50 IPv6-only + $2.50 CDN | 3.50 + 2.50 | **$6.00** (+$0.50). This costs more than B1 and has the same GitHub-IPv6 problem as A4 |
| Optional automatic snapshots | $0.05/GB-month of snapshot | **UNVERIFIED** how snapshot size is measured; up to ≈ $1 for 20 GB |

**SQLite safety:** SQLite lives on the instance's SSD, as on EC2. Back it up with the existing S3 script or Litestream, plus optional snapshots [S22].

**HTTPS:**

- Certbot on the instance, with a systemd timer as in Option A. Or
- A Lightsail CDN distribution with a Lightsail certificate, which is issued by ACM [S26]. The Lightsail docs I read say Lightsail manages renewals for Lightsail *web addresses*, but they **don't explicitly state** auto-renewal for custom-domain distribution certificates [S27]. **UNVERIFIED.**
- A Django app behind a Lightsail CDN needs the "Best for dynamic content" (cache nothing) preset, all HTTP methods allowed, and cookie forwarding [S28].

**GitHub Actions deploy:** Plain `ssh` from a runner, with the key stored as a GitHub secret. There's no official AWS Lightsail deploy action (**UNVERIFIED** that none exists).

**Maintenance:** Same as EC2. You own OS patching.

**Migration effort:** Low. Create the instance, run the cloud-init equivalent, restore the DB from S3, and point DNS at it. Bundles are x86, not Arm. **Judgement:** that doesn't matter for this pure-Python app.

**Learning value:** Low to moderate. Lightsail deliberately hides most of AWS.

### C. AWS containers: App Runner, ECS Fargate (and Lightsail containers)

**App Runner is closed to new customers.**

- AWS: "AWS App Runner will no longer accept new customers starting on April 30, 2026. Your existing App Runner services will remain operational" [S29][S30].
- AWS "do[es] not plan to introduce new features", and recommends **Amazon ECS Express Mode** instead [S29][S31].
- **Judgement:** The owner is presumably not an existing App Runner customer, so App Runner is **not an option**.

**ECS Fargate pricing facts:**

- Fargate Linux/ARM in us-west-2 costs $0.03238 per vCPU-hour and $0.00356 per GB-hour [S32].
- An ALB costs $0.0225/h plus $0.008 per LCU-hour [S33].
- ECS Express Mode itself is free, but it provisions Fargate, an ALB, auto scaling and networking, and you pay for those [S31][S34].

| Item (smallest task: 0.25 vCPU / 0.5 GB ARM) | Monthly | Source |
|---|---|---|
| Fargate compute: 0.25×0.03238 + 0.5×0.00356 = $0.009875/h | $7.21 | [S32] |
| Task public IPv4 (public subnet, no NAT) | $3.65 | [S3] |
| ALB hours | $16.43 | [S33] |
| ALB public IPv4s (at least 2 AZs, $0.005/h each) | ≈ $7.30 | [S3] (that the ALB uses ≥2 IPv4s is **UNVERIFIED** in this research) |
| LCU, ECR storage, Route 53 | ≈ $0.50–$2 | [S33], [S5] |
| **Total** | **≈ $35+/mo** | |

Running without an ALB means the task's public IP changes every time it is replaced, and TLS has to be terminated inside the container. **Judgement:** that's fragile.

**SQLite via Litestream:**

- The container filesystem is ephemeral. The usual pattern is to restore from S3 on start and then run `litestream replicate`, wrapping the app process.
- Litestream warns: "Multiple applications replicating into the same bucket & path can cause situations where you will be unable to restore … It is *your* responsibility to ensure you do not have multiple applications replicating concurrently" [S18]. So deployments must stop the old task before starting the new one (no rolling overlap). That means downtime on every deploy.

**Lightsail containers (cheaper AWS container option):**

- Nano is $7/mo (0.25 vCPU, 512 MB) and Micro is $10/mo [S22].
- They come with an HTTPS endpoint, and you can attach ACM-issued custom-domain certificates [S26].
- The same Litestream single-writer caveat applies. Whether a Lightsail deployment overlaps old and new containers is **UNVERIFIED**.

**HTTPS:** ACM certificates on the ALB or Lightsail. ACM handles renewal [S14].

**GitHub Actions:** The official actions are `aws-actions/amazon-ecr-login` (v2.2.0, 2026-11-17), `aws-actions/amazon-ecs-deploy-task-definition` (v2.6.4) and `aws-actions/amazon-ecs-deploy-express-service` (v1.2.2) [S35]. AWS publishes a full OIDC → ECR → ECS Express workflow in its App Runner migration guide [S31].

**Maintenance:** No OS patching, but you own base-image updates.

**Migration effort:** Medium to high. You need a Dockerfile, static files via WhiteNoise or S3, Litestream wiring, VPC/ALB/IAM setup, and DNS changes.

**Learning value:** High. **Cost:** fails the budget.

### D. Fly.io with a volume

**Pricing facts** [S36]:

- Lowest-priced regions (iad/ewr): shared-cpu-1x 256 MB $2.19/mo, 512 MB $3.69/mo, 1 GB $6.70/mo. "Prices vary by region". I could not load the west-coast (sea/sjc) prices, so those are **UNVERIFIED**.
- Volumes cost $0.15/GB-month. Volume snapshots cost $0.08/GB-month, with the first 10 GB free.
- Shared IPv4 is free, and a dedicated IPv4 is $2/mo.
- The first 10 single-hostname certificates are free.
- North America egress is $0.02/GB.
- **Free plan:** "Your personal organization can use the Free plan, with $5 of usage every month", once a card is added. It covers Machines, volumes and data transfer, with limits such as up to 3 Machines [S36].

| Item | Monthly |
|---|---|
| shared-cpu-1x 512 MB, always on | $3.69 (iad price) |
| 1 GB volume | $0.15 |
| Snapshots (<10 GB), shared IPv4, 2 certs | $0.00 |
| Egress (tiny) | ≈ $0.00 |
| Subtotal | ≈ $3.84, **inside the $5 Free-plan allowance, so ≈ $0** |
| Route 53 zone if DNS stays on AWS | $0.50 |
| S3 for Litestream/backups | ≈ $0.01 |
| **Total** | **≈ $0.50/mo** (≈ $4.35 if the Free-plan allowance didn't apply) |

**SQLite safety:**

- A volume "exists on one server in a single region", and if that drive fails "the data is lost".
- Fly takes daily snapshots, kept for 5 days by default, but says not to rely on them as the main backup.
- A single Machine with a single volume has downtime on every deploy [S37].
- So add Litestream to S3 [S16][S18], or keep the nightly `.backup` to S3.
- LiteFS (Fly's replicated SQLite): Fly says "We are not able to provide support or guidance for it. Use with caution", and that it is "still pre-1.0" [S38]. The last release was v0.5.14 on 2025-04-22 [S39]. **Judgement:** don't use LiteFS here. Plain volume plus Litestream is enough.

**HTTPS:** Fly issues Let's Encrypt certificates for custom domains and validates the domain automatically [S40]. The page implies renewals happen ("certificate renewals don't count against" limits), but **doesn't explicitly say they are automatic**, so that is **UNVERIFIED** in strict terms.

**GitHub Actions:** Official docs use `superfly/flyctl-actions/setup-flyctl@master` and then `flyctl deploy --remote-only`, with a token from `fly tokens create deploy` [S41].

**Maintenance:** No OS patching (you maintain a Dockerfile base image). Fly's platform handles TLS.

**Migration effort:** Medium. You need a Dockerfile, `fly.toml`, a volume mounted at the DB path, static files (WhiteNoise or Fly statics), Litestream (optional), and DNS records. You leave AWS for compute.

**Learning value:** Moderate. You learn containers and a very clean GitHub Actions deploy, but it's Fly-specific.

### E. Cheap non-AWS VPS

**Hetzner Cloud (US: Ashburn ASH1, Hillsboro HIL1)** [S42][S43]:

- The cheapest US plan listed is **CPX11 (2 vCPU, 2 GB, 40 GB, 1 TB) at €17.99/mo**, including IPv4.
- The cheaper Cost-Optimized plans, including the CAX11 **Arm** plan (€6.49), are listed only for EU locations (NBG1/HEL1/FSN).
- On 2026-11-27 every Regular and Cost-Optimized plan showed "This product is currently unavailable."
- **Judgement:** Hetzner fails both the budget and availability for a US deployment right now.

**DigitalOcean Droplets** [S44]:

- Basic Regular: **$4/mo (512 MiB, 1 vCPU, 10 GiB SSD, 500 GiB transfer)** and $6/mo (1 GiB, 25 GiB, 1,000 GiB).
- "For Bundled Plans, a public IPv4 is included at no extra cost".
- Backups cost 20% (weekly) or 30% (daily) of the Droplet price. Snapshots cost $0.06/GB-month.
- US datacenters listed include San Francisco, NYC, Atlanta and others.
- No Arm option is mentioned.

| Variant | Itemized | Total |
|---|---|---|
| E1: DO $4 + weekly backups | 4.00 + 0.80 | **$4.80** (+$0.50 if DNS stays on Route 53) |
| E2: DO $6 + weekly backups | 6.00 + 1.20 | **$7.20** (+$0.50) |

**SQLite safety:** Local disk plus provider backups, plus Litestream or `.backup` to S3 or DO Spaces.

**HTTPS:** Certbot with a systemd timer, as in A. **GitHub Actions:** SSH, or the official `digitalocean/action-doctl` (v2.5.2) [S35].

**Maintenance:** You own the OS. **Migration:** Low; it's the same pattern as EC2 on a different provider.

**Learning value:** Low to moderate. **Judgement:** DO is a fine price fallback, but it moves you off AWS for no capability gain over Lightsail B1.

### F. AWS Elastic Beanstalk (single instance)

**Facts:**

- "There is no additional charge for AWS Elastic Beanstalk" [S45].
- A single-instance environment is "one Amazon EC2 instance with an Elastic IP address" and no load balancer [S46].
- A Python 3.13 on AL2023 platform exists (v4.14.4). The listed package managers are pip and pipenv [S47]; uv is not listed.
- Managed platform updates (on by default in the console) "always perform immutable updates". New instances are launched and then "Elastic Beanstalk terminates the old set of instances" [S48].
- Single-instance HTTPS means terminating TLS on the instance via `.ebextensions` configuration files [S49].

**Cost:** Same as A2/A3 (EC2 + EIP IPv4 + EBS + Route 53): **≈ $7.86 (nano) / $10.92 (micro)**.

**SQLite safety:**

- **Judgement:** This is poor. Any managed update or instance replacement throws away the local disk, so SQLite on the instance gets wiped. You would need Litestream restore-on-boot, which has the same single-writer caveat as C because immutable updates briefly run two instances [S48][S18].
- The alternatives are worse: EFS, which is unsafe for SQLite (see G), or migrating to Postgres (RDS cost not researched, **UNVERIFIED**).

**HTTPS:** You'd have to script certbot inside EB hooks and make it survive instance replacement. Renewal is possible but fiddly.

**GitHub Actions:** No official `aws-actions` EB deploy action was found. Use the AWS/EB CLI after OIDC [S19] (**UNVERIFIED**).

**Maintenance:** AWS patches the platform, which is the main benefit.

**Migration effort:** Medium (Procfile/config, `requirements.txt` from `uv export`, SQLite handling).

**Learning value:** Moderate, but EB is an older abstraction. **Judgement:** not worth it here.

### G. AWS Lambda running Django, with SQLite on EFS

**Pricing facts (us-west-2)** [S50]:

- Arm compute costs $0.0000133334/GB-second and requests $0.20 per million.
- The free tier is **1,000,000 requests and 400,000 GB-seconds per month**.
- EFS Standard costs $0.30/GB-month. Elastic Throughput costs $0.03/GB read and $0.06/GB written [S50].
- API Gateway HTTP API costs $1.00 per million requests [S50].
- Function URLs can't take a custom domain directly. AWS's pattern is to put CloudFront in front [S51].

| Item | Monthly |
|---|---|
| Lambda (well inside free tier at this traffic) | $0.00 |
| EFS, about 1.2 MB | ≈ $0.00 |
| CloudFront Free plan (custom domain, ACM TLS, covers the R53 zone) | $0.00 |
| S3 backups via a free S3 gateway endpoint | ≈ $0.01 |
| **Total** | **≈ $0.01–$0.50/mo** |
| **Trap:** NAT gateway, if the function needs outbound internet | NAT is $0.045/h + $0.045/GB in AWS's (Ohio) example [S3], ≈ $33/mo. The Oregon price is **UNVERIFIED** |

**VPC implications:**

- Using EFS requires the function to be in your VPC, with a mount target in each AZ and NFS port 2049 open [S52].
- A VPC-attached function loses internet access unless the VPC routes through a NAT gateway (IPv4) or an egress-only internet gateway (IPv6) [S53].
- **Judgement:** Django doesn't need outbound internet here, so skip NAT and use the S3 gateway endpoint, which AWS notes is free [S53].

**SQLite on NFS, per SQLite's own docs:**

- File locking "ha[s] been known to operate incorrectly for some network filesystems. This has led to database corruption". Network filesystems "do not support the ability to do simultaneous reads and writes while at the same time keeping the database consistent". "Rely upon it at your … peril" [S54].
- "WAL does not work over a network filesystem" [S55]. **So Litestream, which requires WAL [S18], cannot be used on EFS.** You'd use rollback-journal mode and back up with AWS Backup or a scheduled `.backup`.
- EFS speaks NFSv4.0/4.1 [S56].
- **Judgement:** Capping reserved concurrency at 1 makes a single writer, which reduces the risk. The cost is that concurrent requests get throttled.

**Cold starts:** Django import plus VPC networking plus EFS mount on a cold start. I found no primary-source latency numbers for this combination (**UNVERIFIED**).

**Adapter and newer Lambda options:**

- AWS's Lambda Web Adapter lives at `aws/aws-lambda-web-adapter` (v1.1.0, 2026-09-18) [S57].
- AWS launched **Lambda Web Functions** on 2026-10-12. These run plain HTTP servers and are available in Oregon [S58]. Python support is only a **public preview of Python 3.15** as of 2026-11-20 [S59]. **Judgement:** not ready for this app (3.13, GA expectations). Watch it.

**GitHub Actions:** Official `aws-actions/aws-lambda-deploy` (v1.1.2) or `aws-actions/setup-sam` (v3) after OIDC [S35][S19].

**Maintenance:** No OS patching. You do maintain the packaging and the VPC/EFS plumbing.

**Migration effort:** High. You need a WSGI adapter or container image, VPC/EFS/CloudFront/IAM setup, static files on S3, and a rework of migrations and management commands.

**Learning value:** Very high. **Data-safety risk:** highest of all options.

---

## 3. Comparison table

Costs are steady-state monthly, before tax, from the itemizations above. "R53" means a Route 53 hosted zone at $0.50.

| Option | Est. $/mo | SQLite safety | HTTPS auto-renew | GitHub Actions deploy | OS patching | Migration effort | Learning |
|---|---|---|---|---|---|---|---|
| Current (from Jan 2027) | **17.06** | EBS + nightly S3 | No (manual today) | None | You | none | – |
| A3 EC2 t4g.nano + IPv4 | **7.86** (7.36 with CloudFront Free covering R53) | EBS + S3/Litestream | Yes (certbot timer, or CloudFront/ACM) | OIDC + SSM or SSH | You (Patch Manager free) | Very low | Med–High |
| A2 EC2 t4g.micro + IPv4 | **10.92** | same | same | same | You | Very low | Med–High |
| A4 EC2 nano IPv6-only + CloudFront Free | **3.71** | same | Yes (ACM) | OIDC + SSM only (no GitHub over IPv6) | You | Medium | High |
| B1 Lightsail $5 | **5.00** (+0.50 if R53) | Disk + S3/Litestream, snapshots | Yes (certbot timer) | SSH | You | Low | Low–Med |
| C ECS Fargate + ALB | **≈35+** | Litestream (single writer, deploy downtime) | Yes (ACM) | Official ECR/ECS actions | Image only | High | High |
| C' Lightsail container Nano | **7.00** (+0.50) | Litestream | Yes (ACM-issued) | AWS CLI | Image only | Med–High | Medium |
| C'' App Runner | n/a, **closed to new customers** | – | – | – | – | – | – |
| D Fly.io 512 MB + 1 GB volume | **≈0.50** (≈4.35 without Free plan) | Volume + Litestream/S3 | Yes (Let's Encrypt, managed) | Official flyctl action | Image only | Medium | Medium |
| E1 DigitalOcean $4 + backups | **4.80** (+0.50) | Disk + DO backups + S3 | Yes (certbot timer) | SSH / doctl | You | Low | Low–Med |
| E Hetzner US CPX11 | **€17.99**, currently unavailable | – | – | – | – | – | – |
| F Elastic Beanstalk single | **7.86–10.92** | Poor (instances replaced) | Fiddly | AWS/EB CLI | AWS | Medium | Medium |
| G Lambda + EFS + CloudFront | **≈0.01–0.50** | **Risky** (NFS locking, no WAL/Litestream) | Yes (ACM) | Official Lambda/SAM actions | None | High | Very high |

---

## 4. Ranking against the owner's criteria (Judgement)

Criteria in priority order: simplicity and cost (≤ $10, cheaper is better), keep SQLite, prefer AWS, automatic HTTPS, then GitHub Actions learning value as tie-breaker.

1. **A3: EC2 t4g.nano with public IPv4, automated. ≈ $7.86/mo**, or ≈ $7.36 with CloudFront Free in front.
   - Lowest migration cost: same instance image family, same stack, stays on AWS, SQLite untouched.
   - Fixes the real gaps: systemd units for uWSGI, a certbot renewal timer (or CloudFront/ACM), and a GitHub Actions workflow using OIDC and SSM Run Command (free [S20]).
   - Strong learning value in exactly the area the owner wants.
   - Risk: 0.5 GiB RAM is tight for nginx + uWSGI + `uv sync`. Add a swap file, or fall back to t4g.micro at $10.92, which is just over budget.
   - Do the resize before 2027-01-01 [S1].
2. **B1: Lightsail $5 bundle. ≈ $5.00/mo** (move DNS to Lightsail DNS, or $5.50 keeping Route 53).
   - Cheapest simple AWS option: IPv4 and static IP included, predictable flat price, same VM model and SQLite-on-disk.
   - Same automation work as A (systemd, certbot timer, SSH deploy from Actions).
   - It ranks below A3 only because it's a full migration and teaches less AWS (no IAM/SSM).
   - If cost matters most, this is #1.
3. **D: Fly.io, 512 MB Machine + 1 GB volume + Litestream. ≈ $0.50/mo**, effectively free under the $5 Free-plan allowance [S36]. ≈ $4.35 if that allowance changes.
   - Best GitHub Actions experience (one official action [S41]) and managed TLS. SQLite on a volume is a supported pattern.
   - Downsides: leaves AWS, needs a Dockerfile, downtime on every deploy with a single Machine [S37], and depends on Fly's Free-plan terms, which I can't promise are stable.

Not recommended:
- **A4 (IPv6-only)** is clever and cheap ($3.71), but GitHub has no IPv6, which breaks `git pull` and SSH deploys. That adds complexity the owner said comes after simplicity. It's a good learning project for later.
- **C (Fargate)** is about 3.5x the budget.
- **App Runner** is closed to new customers.
- **F (Beanstalk)** replaces instances, which is hostile to local SQLite.
- **G (Lambda + EFS)** is the cheapest on paper, but SQLite's own docs warn against network filesystems, and it rules out Litestream.
- **Hetzner** is over budget in the US and unavailable.
- **DigitalOcean** ($4.80) is a fine non-AWS fallback but offers nothing over Lightsail B1.

---

## Unverified / open items

- Root EBS volume size is assumed to be 8 GiB. It drives $0.64 of the bill. Confirm in the EC2 console or Cost Explorer.
- Whether a certbot renewal job exists on the live server. The repo doesn't create one.
- Whether GitHub-hosted runners still lack IPv6. Only a first-party issue is cited [S15], not official docs.
- Whether SSM and S3 are reachable from an IPv6-only subnet with no NAT, which A4 depends on.
- NAT gateway price in us-west-2. Only AWS's Ohio example was available [S3].
- That an internet-facing ALB in 2 AZs is billed for at least 2 public IPv4s.
- Lightsail: automatic renewal of custom-domain distribution certificates; how snapshot size is billed; whether container deployments overlap old and new containers.
- Fly.io: west-coast region prices; explicit statement that certificate renewal is automatic; how long the $5/month Free-plan allowance will last.
- Lambda/Django/EFS cold-start latency figures.
- Elastic Beanstalk: no official GitHub Action found; RDS Postgres cost was not researched.
- Taxes are excluded throughout.

---

## Sources

All retrieved 2026-11-27.

| ID | URL | Used for |
|---|---|---|
| S1 | https://aws.amazon.com/ec2/faqs/ | T4g free trial terms, end date 2026-12-31, coverage, RI ordering |
| S2 | https://aws.amazon.com/ec2/pricing/on-demand/ (data file the page loads: https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/US%20West%20(Oregon)/Linux/index.json, published 2026-11-24) | EC2 on-demand prices, us-west-2 |
| S3 | https://aws.amazon.com/vpc/pricing/ | Public IPv4 $0.005/h; NAT gateway example (Ohio) |
| S4 | https://aws.amazon.com/ebs/pricing/ (data file: https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ebs.json, Oregon gp3 $0.08) | gp3 and snapshot prices |
| S5 | https://aws.amazon.com/route53/pricing/ | Hosted zone and query prices; alias queries free |
| S6 | https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/us-west-2/index.json | S3 Standard storage/request prices (AWS Price List API) |
| S7 | https://certbot.eff.org/instructions?ws=nginx&os=pip | Certbot pip install: manual cron for renewal, periodic upgrade |
| S8 | https://docs.aws.amazon.com/linux/al2023/ug/cron.html | AL2023: no cron by default, use systemd timers |
| S9 | https://docs.aws.amazon.com/linux/al2023/ug/deterministic-upgrades.html | AL2023 updates not automatic; `dnf upgrade --releasever` |
| S10 | https://docs.aws.amazon.com/linux/al2023/ug/release-cadence.html | AL2023 support dates |
| S11 | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances-unlimited-mode-concepts.html | T4g Unlimited by default; surplus credit billing |
| S12 | https://aws.amazon.com/about-aws/whats-new/2025/09/amazon-cloudfront-ipv6-origins/ | CloudFront IPv6 origins |
| S13 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html | Flat-rate plans: Free plan allowances, Route 53 coverage, eligibility, VPC origins Business+ |
| S14 | https://aws.amazon.com/cloudfront/pricing/ | Flat-rate plan prices; free auto-renewing TLS cert |
| S15 | https://github.com/actions/runner-images/issues/668 | GitHub-hosted runners and IPv6 (first-party issue tracker) |
| S16 | https://litestream.io/ | Litestream v0.5.x actively maintained |
| S17 | https://github.com/benbjohnson/litestream/releases | Litestream v0.5.18 (2026-11-03) |
| S18 | https://litestream.io/tips/ | WAL required; single replicator; busy_timeout |
| S19 | https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws | GitHub OIDC to AWS |
| S20 | https://aws.amazon.com/systems-manager/pricing/ | Run Command / Session Manager / Patch Manager free on EC2 |
| S21 | https://docs.github.com/en/billing/concepts/product-billing/github-actions | Actions free for public repos |
| S22 | https://aws.amazon.com/lightsail/pricing/ | Lightsail bundles, snapshots, CDN, containers |
| S23 | https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-static-ip-addresses-in-amazon-lightsail.html | Static IP free when attached |
| S24 | https://aws.amazon.com/about-aws/whats-new/2026/05/amazon-lightsail-cdn-ipv6/ | Lightsail CDN supports IPv6-only origins (2026-05-18) |
| S25 | https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-faq-cdn-distributions.html | Lightsail CDN FAQ (IPv4+IPv6 viewers, certs) |
| S26 | https://docs.aws.amazon.com/lightsail/latest/userguide/understanding-tls-ssl-certificates-in-lightsail-https.html | Lightsail certs are ACM-issued |
| S27 | https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-create-a-distribution-certificate.html | Distribution certs; renewals mentioned only for web addresses |
| S28 | https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-changing-default-cache-behavior.html | Lightsail CDN dynamic-content preset, methods, cookies |
| S29 | https://aws.amazon.com/apprunner/ | App Runner closed to new customers from 2026-04-30 |
| S30 | https://docs.aws.amazon.com/apprunner/latest/relnotes/relnotes.html | Same notice in release notes |
| S31 | https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html | Availability change; ECS Express Mode; sample GitHub Actions workflow |
| S32 | https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonECS/current/us-west-2/index.json | Fargate ARM prices (AWS Price List API, published 2026-11-25) |
| S33 | https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSELB/current/us-west-2/index.json | ALB hourly and LCU prices (AWS Price List API) |
| S34 | https://aws.amazon.com/ecs/faqs/ | ECS Express Mode: no extra charge; ALB sharing |
| S35 | https://github.com/aws-actions/amazon-ecr-login, https://github.com/aws-actions/amazon-ecs-deploy-task-definition, https://github.com/aws-actions/amazon-ecs-deploy-express-service, https://github.com/aws-actions/aws-lambda-deploy, https://github.com/aws-actions/setup-sam, https://github.com/digitalocean/action-doctl | Official GitHub Actions and latest release versions |
| S36 | https://docs.fly.io/about/pricing | Fly.io prices and Free plan |
| S37 | https://docs.fly.io/volumes/overview/ | Fly volume durability, snapshots, deploy downtime |
| S38 | https://docs.fly.io/litefs | LiteFS support status |
| S39 | https://github.com/superfly/litefs/releases | LiteFS last release v0.5.14 (2025-04-22) |
| S40 | https://docs.fly.io/networking/custom-domain/ | Fly custom domains and certificates |
| S41 | https://docs.fly.io/launch/continuous-deployment-with-github-actions/ | Fly GitHub Actions deploy |
| S42 | https://www.hetzner.com/cloud/regular-performance/ | Hetzner US plans and prices, availability |
| S43 | https://www.hetzner.com/cloud/cost-optimized/ | Hetzner CX/CAX (Arm) plans, EU-only, availability |
| S44 | https://www.digitalocean.com/pricing/droplets | DigitalOcean Droplet prices, IPv4, backups |
| S45 | https://aws.amazon.com/elasticbeanstalk/pricing/ | EB no additional charge |
| S46 | https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features-managing-env-types.html | EB single-instance environment |
| S47 | https://docs.aws.amazon.com/elasticbeanstalk/latest/platforms/platforms-supported.html | EB Python 3.13 AL2023 platform |
| S48 | https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environment-platform-update-managed.html | EB managed updates are immutable (instance replacement) |
| S49 | https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/https-singleinstance.html | EB single-instance HTTPS |
| S50 | https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/us-west-2/index.json, https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEFS/current/us-west-2/index.json, https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonApiGateway/current/us-west-2/index.json | Lambda, EFS, API Gateway prices (AWS Price List API) |
| S51 | https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html | Lambda function URL behind CloudFront for custom domain |
| S52 | https://docs.aws.amazon.com/lambda/latest/dg/configuration-filesystem-efs.html | Lambda + EFS requirements |
| S53 | https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html | VPC Lambda internet access needs NAT / egress-only IGW; S3 gateway endpoint free |
| S54 | https://www.sqlite.org/useovernet.html | SQLite over network filesystems |
| S55 | https://www.sqlite.org/wal.html | WAL does not work over a network filesystem |
| S56 | https://docs.aws.amazon.com/efs/latest/ug/how-it-works.html | EFS uses NFSv4.0/4.1 |
| S57 | https://github.com/aws/aws-lambda-web-adapter | Lambda Web Adapter (v1.1.0, 2026-09-18) |
| S58 | https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/ | Lambda Web Functions launch (2026-10-12) |
| S59 | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-python-315/ | Python 3.15 preview for Web Functions (2026-11-20) |
