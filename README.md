# dockerhub-cloudformation

**Template AWS CloudFormation per infrastructure legata a Docker / Docker Hub**

Questo repository contiene un template CloudFormation (`dockerhub-cf.yaml`) per il provisioning automatico di risorse AWS correlate a container Docker.

### Contenuti

- `dockerhub-cf.yaml` — Il template CloudFormation principale

### Utilizzo

#### Da AWS Console
1. Vai su CloudFormation > Create stack > With new resources
2. Carica il file `dockerhub-cf.yaml`
3. Configura i parametri richiesti (se presenti)
4. Crea lo stack

#### Da AWS CLI
```bash
git clone https://github.com/jacko95/dockerhub-cloudformation.git
cd dockerhub-cloudformation

aws cloudformation create-stack \
  --stack-name mio-stack-docker \
  --template-body file://dockerhub-cf.yaml \
  --parameters [eventuali parametri] \
  --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
  --region eu-central-1
