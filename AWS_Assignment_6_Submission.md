# Assignment 6: AWS Deployment of Flask Backend and Express Frontend

## Important Note

For this assignment, I used AWS EC2, ECR, ECS, and VPC services. After testing the deployed app and collecting screenshots, I stopped the EC2 instances and unused services to avoid extra cost.

---

## 1. Deploy Flask Backend and Express Frontend on a Single EC2 Instance

### Commands

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv nodejs npm git

git clone https://github.com/YOUR_USERNAME/aws-assignment-6.git
cd aws-assignment-6

cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
nohup gunicorn -b 0.0.0.0:5000 app:app > backend.log 2>&1 &
cd ..

cd frontend
npm install
BACKEND_URL=http://YOUR_EC2_PUBLIC_IP:5000 nohup npm start > frontend.log 2>&1 &
```

### Explanation

I launched one EC2 instance and installed Python, Node.js, npm, and Git. I cloned my GitHub repository into the instance. Then I started the Flask backend on port `5000` and the Express frontend on port `3000`. Both applications run on the same EC2 instance.

Frontend URL:

```text
http://YOUR_SINGLE_EC2_PUBLIC_IP:3000
```

Backend API URL:

```text
http://YOUR_SINGLE_EC2_PUBLIC_IP:5000/api
```

Screenshot: `screenshots/01_single_ec2.png`

---

## 2. Deploy Flask Backend and Express Frontend on Separate EC2 Instances

### Backend EC2 Commands

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv git
git clone https://github.com/YOUR_USERNAME/aws-assignment-6.git
cd aws-assignment-6/backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
nohup gunicorn -b 0.0.0.0:5000 app:app > backend.log 2>&1 &
```

### Frontend EC2 Commands

```bash
sudo apt update
sudo apt install -y nodejs npm git
git clone https://github.com/YOUR_USERNAME/aws-assignment-6.git
cd aws-assignment-6/frontend
npm install
BACKEND_URL=http://BACKEND_EC2_PUBLIC_IP:5000 nohup npm start > frontend.log 2>&1 &
```

### Explanation

I launched two EC2 instances. The backend EC2 instance runs the Flask backend on port `5000`. The frontend EC2 instance runs the Express frontend on port `3000`. The frontend sends requests to the backend EC2 public IP.

Frontend URL:

```text
http://YOUR_FRONTEND_EC2_PUBLIC_IP:3000
```

Backend API URL:

```text
http://YOUR_BACKEND_EC2_PUBLIC_IP:5000/api
```

Screenshot: `screenshots/02_separate_ec2.png`

---

## 3. Deploy Docker Containers Using AWS ECR, ECS, and VPC

### Commands

```bash
AWS_REGION=ap-south-1
AWS_ACCOUNT_ID=YOUR_AWS_ACCOUNT_ID
FRONTEND_REPO=assignment6-frontend
BACKEND_REPO=assignment6-backend

aws ecr create-repository --repository-name $FRONTEND_REPO --region $AWS_REGION
aws ecr create-repository --repository-name $BACKEND_REPO --region $AWS_REGION

aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

docker build -t $BACKEND_REPO ./backend
docker tag $BACKEND_REPO:latest $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$BACKEND_REPO:latest
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$BACKEND_REPO:latest

docker build -t $FRONTEND_REPO ./frontend
docker tag $FRONTEND_REPO:latest $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$FRONTEND_REPO:latest
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$FRONTEND_REPO:latest
```

### Explanation

I created ECR repositories for the frontend and backend Docker images. I built both Docker images locally, tagged them with the ECR repository URLs, and pushed them to AWS ECR. Then I created an ECS cluster inside a VPC and deployed both containers as ECS services. The security group allows traffic on ports `3000` and `5000`.

ECS App URL:

```text
http://YOUR_ECS_PUBLIC_URL
```

Screenshot: `screenshots/03_ecr_ecs_vpc.png`

---

## 4. GitHub Repository

### Commands

```bash
git init
git add .
git commit -m "Add AWS deployment assignment"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/aws-assignment-6.git
git push -u origin main
```

### GitHub Repository Link

```text
https://github.com/YOUR_USERNAME/aws-assignment-6
```

Screenshot: `screenshots/04_github_repo.png`

---

## Final Submission

GitHub Repo Link:

```text
https://github.com/YOUR_USERNAME/aws-assignment-6
```

Deployed App URL:

```text
http://YOUR_DEPLOYED_APP_URL
```

## Conclusion

In this assignment, I deployed a Flask backend and Express frontend in three ways: on a single EC2 instance, on separate EC2 instances, and as Docker containers using AWS ECR, ECS, and VPC services.
