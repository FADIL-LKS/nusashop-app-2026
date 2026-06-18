# NusaShop – LKS Cloud Computing 2026

> Repositori resmi proyek LKS Nasional XXXIV 2026 – Bidang Cloud Computing  
> Platform: **Amazon Web Services (AWS)** | Region: **us-east-1**

---

## Struktur Repositori

```
nusashop-app-2026/
├── app/                        # Kode aplikasi Node.js
│   ├── server.js               # Entry point Express
│   ├── server.test.js          # Unit test (Jest)
│   └── package.json
├── docker/
│   └── Dockerfile              # Multi-stage Docker build
├── terraform/                  # Infrastructure as Code
│   ├── main.tf                 # Resource VPC, Subnet, IGW, NAT GW
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars        # Ganti participant_id !
├── scripts/
│   ├── kinesis_simulator.py    # Kirim 1000 event ke Kinesis
│   ├── seed_products.py        # Load 20 produk ke DynamoDB
│   ├── lambda-kinesis-consumer/
│   │   └── index.js            # Lambda consumer Kinesis → DynamoDB
│   └── lambda-recommend-api/
│       └── lambda_function.py  # Lambda API rekomendasi produk
└── .github/
    └── workflows/
        └── ci-cd.yml           # Pipeline CI/CD 4 stage
```

---

## Modul A – Infrastructure Services

### Prerequisite
- AWS CLI v2 sudah dikonfigurasi (`aws configure`)
- Terraform >= 1.5.0 terinstall

### Langkah Setup Terraform

```bash
cd terraform

# 1. Edit participant_id di terraform.tfvars
vim terraform.tfvars

# 2. Inisialisasi (remote state di S3)
terraform init

# 3. Validasi konfigurasi
terraform validate

# 4. Preview perubahan - SIMPAN OUTPUT INI
terraform plan -out=tfplan.out 2>&1 | tee plan-output.txt

# 5. Apply
terraform apply tfplan.out
```

---

## Modul B – DevOps & Cloud Automation

### Setup GitHub Secrets

Tambahkan secrets berikut di repository Settings → Secrets → Actions:

| Secret | Nilai |
|--------|-------|
| `AWS_ACCESS_KEY_ID` | Access key dari AWS Academy |
| `AWS_SECRET_ACCESS_KEY` | Secret key dari AWS Academy |

### Jalankan Pipeline

Pipeline terpicu otomatis saat push ke branch `main`:
```bash
git add .
git commit -m "feat: deploy NusaShop ke AWS"
git push origin main
```

### Build Docker Lokal (Opsional)

```bash
cd app
docker build -f ../docker/Dockerfile -t nusashop:local .
docker run -p 3000:3000 nusashop:local
curl http://localhost:3000/health
```

---

## Modul C – Cloud AI, Data & Analytics

### Kirim Event ke Kinesis

```bash
pip install boto3
python3 scripts/kinesis_simulator.py \
  --stream kds-nusashop-events-2026 \
  --count 1000 \
  --region us-east-1
```

### Load Data Produk ke DynamoDB

```bash
python3 scripts/seed_products.py \
  --table ddb-nusashop-products-2026 \
  --region us-east-1
```

### Deploy Lambda Kinesis Consumer

```bash
cd scripts/lambda-kinesis-consumer
npm install
zip -r lambda-kinesis-consumer.zip .
aws lambda update-function-code \
  --function-name lambda-kinesis-consumer-2026 \
  --zip-file fileb://lambda-kinesis-consumer.zip
```

### Deploy Lambda Recommend API

```bash
cd scripts/lambda-recommend-api
zip lambda-recommend-api.zip lambda_function.py
aws lambda update-function-code \
  --function-name lambda-recommend-api-2026 \
  --zip-file fileb://lambda-recommend-api.zip
```

### Test API Rekomendasi

```bash
# Ganti API_URL dengan endpoint API Gateway Anda
API_URL="https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/v1"
curl "${API_URL}/recommend?user_id=USR001"
```

---

## Cara Test Deployment

```bash
# 1. Test Health Check
curl https://YOUR_DOMAIN/health

# 2. Test Auto Scaling (hentikan 1 instance di EC2 console)
# Aplikasi harus tetap berjalan

# 3. Cek notifikasi SNS di email saat instance terminated/launched

# 4. Test API Rekomendasi
curl "https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/v1/recommend?user_id=USR001"
```

---

## Penamaan Resource (Wajib Sesuai)

| Resource | Nama |
|----------|------|
| VPC | `vpc-lks-cc-2026-nusashop` |
| ALB | `alb-nusashop-2026` |
| ASG | `asg-nusashop-2026` |
| ECS Cluster | `cluster-nusashop-2026` |
| ECR | `nusashop-app` |
| S3 | `s3-nusashop-assets-2026-[participant-id]` |
| DynamoDB | `ddb-nusashop-events-2026` |
| Kinesis | `kds-nusashop-events-2026` |

**Tag wajib semua resource:** `KEY=LKS-CC-2026`

---

## Informasi Lomba

- **Event:** LKS Nasional XXXIV 2026
- **Bidang:** Cloud Computing
- **Platform:** Amazon Web Services (AWS)
- **Region:** us-east-1 (US N. Virginia)
# LKS-CC-2026
