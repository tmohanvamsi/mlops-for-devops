# mlops-for-devops

# 8 stages in MLOPS

- Problem Definition
- Data Collection --> Gather Data or Iris DataSet
- Data Cleaning --> to remove duplication etc
- Feature Engineering --> Dimensions of models (Features)/ Adding new features to existing dataset
- Model Selection --> Algorithm selection
- Model Training --> Algorithm is trianed with dataset, obviously creates mathematical function
- Model Evaluation --> Evaluate the model accuarcy in %
- Hyperparameter Tuning
- Deployment --> Deploying the model(APIs, Mobile Apps, Websites, Recommendation API)
- Model Monitoring / Maintanence --> Observability of models

Just like SDLC this is needed for MLOPS which is also called as Machine Learning Lifecycle
Lot of similarities involved

# Package the models as .pkl or .joblib or .onnx and ship it as an API

# MLOPS is DEVOPS for ML

# IAC

- Build Training Pipelines (CT)
- CI/CD
- Observability
- Model Registry
- IAC (Terraform)
- k8s or GPU based k8s

# Pipelines

- GIT
- RBAC/BRANCH/AUDIT
- CI/CD

# Useful Repos:

- https://github.com/iam-veeramalla/hello-world-mlops
- https://github.com/iam-veeramalla/mlops-zero-to-hero

# CICD

- Github actions ci.yml to help Data Scienets train a model and generate model.pkl and ci.yml is placed under .github folder in this repo.
- Docker Build and Deploy using Dockerfile and run the same scenario inside the docker repo via local.

# DVC: Data Version Control

- Cannot use GIT ? --> KB to TB size (Git is not for GB or TB data)
- GIT becomes extremely slow/ Cost ineffective / Large files not tolerated
- Answer: DVC(VC).---> save models AWS S3 or Azure Blob or GCS (verison control happens there) (Also more durable 99.9999999999%)
- dvc add/dvc push/dvc config for version control
- Even to pull we need this config and run dvc pull.(Push DVC config to GIT. this is where GIT comes into play)

# DVC Useful Repos:

- https://github.com/iam-veeramalla/Wine-Prediction-Model

# Experiment Tracking

# MLFlow

- Used for Experiment Tracking
- MLOps Engineer will setup MLflow for org (VM, Fargate, Kube)
- Data Scientist (Connect to MLflow instance and log info)
- So All tracking of experiment is at one place

```
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 7006
```

- https://community-charts.github.io/docs/charts/mlflow/basic-installation


# Local Kubernetes Using Kind or MiniKube

```
fc -l 1 | grep helm
```

- brew install mlflow kubectl helm
- kind create cluster --name=mlflow-cluster
- KIND is simply Kubernetes in Docker
- MLFlow setup in Kubernetes
- helm repo add community-charts https://community-charts.github.io/helm-charts
- helm repo update
- helm install mlflow-community community-charts/mlflow
- helm list
- helm uninstall mlflow-community
- kind delete cluster --name mlflow-cluster


# MLflow production setup using Postgres doc

- Please refer to the below document for the next lecture:  https://community-charts.github.io/docs/charts/mlflow/postgresql-backend-installation


# postgres db creation

CREATE DATABASE mlflow;
CREATE USER mlflow_user WITH PASSWORD 'mlflow_pass';
GRANT ALL PRIVILEGES ON DATABASE mlflow TO mlflow_user;
GRANT ALL PRIVILEGES ON SCHEMA public TO mlflow_user;

kubectl create ns mlflow

helm install mlflow community-charts/mlflow \
  --namespace mlflow \
  --set backendStore.databaseMigration=true \
  --set backendStore.postgres.enabled=true \
  --set backendStore.postgres.host=mlflow-db.c0t8iqkuot4s.us-east-1.rds.amazonaws.com \
  --set backendStore.postgres.port=5432 \
  --set backendStore.postgres.database=mlflow \
  --set backendStore.postgres.user=mlflow_user \
  --set backendStore.postgres.password=mlflow_pass



  psql "host=mlflow-db.c0t8iqkuot4s.us-east-1.rds.amazonaws.com port=5432 user=postgres dbname=mlflow" -c "GRANT ALL ON SCHEMA public TO mlflow_user;"
psql "host=mlflow-db.c0t8iqkuot4s.us-east-1.rds.amazonaws.com port=5432 user=postgres dbname=mlflow" -c "ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO mlflow_user;"


# Intent Classifier VM

# Important Note
 
Please refer to the Virtual Machines branch of Intent Classifier repo for this section.
- Link:
- https://github.com/iam-veeramalla/Intent-classifier-model/tree/virtual-machines