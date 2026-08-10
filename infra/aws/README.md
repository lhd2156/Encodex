# Encodex AWS replica

This stack reproduces the current Encodex runtime at essentially the same cost:

- one `t3.small` Ubuntu 22.04 EC2 instance in `us-east-2`
- one 8 GiB root volume
- single-node k3s with the existing Kubernetes manifests
- Caddy in front of the k3s NodePort
- one private ECR repository
- one public IPv4 address

The replica deliberately replaces long-lived AWS/SSH keys with GitHub OIDC and
AWS Systems Manager. It also closes public SSH and NodePort access, encrypts the
disk, uses `gp3`, and gives the server a stable Elastic IP. These changes do not
materially increase cost or change application behavior.

## Deploy the infrastructure

The target account must have a default VPC and public subnet in `us-east-2`.

```powershell
aws cloudformation deploy `
  --profile encodex-new `
  --region us-east-2 `
  --stack-name encodex `
  --template-file infra/aws/encodex-replica.yml `
  --capabilities CAPABILITY_NAMED_IAM `
  --parameter-overrides `
    VpcId=vpc-06c498b1a5b641dfb `
    PublicSubnetId=subnet-0d53064c3df4bdd1c
```

CloudFormation installs k3s, Caddy, AWS CLI, and the SSM agent. The initial
Caddy configuration serves plain HTTP through the Elastic IP so the replica can
be tested before DNS changes.

## Configure GitHub

Set these repository variables from the CloudFormation outputs:

- `AWS_DEPLOY_ROLE_ARN`
- `EC2_INSTANCE_ID`

Configure these repository secrets:

- `DATABASE_URL`
- `JWT_SECRET`

The workflow combines those two secrets into the encrypted runtime parameter;
the legacy `ENV_FILE` secret is no longer used. `DATABASE_URL` must be Railway's
public PostgreSQL TCP-proxy URL, for example:

```dotenv
DATABASE_URL=<Railway public PostgreSQL TCP proxy URL>
```

A `postgres.railway.internal` hostname cannot be reached from AWS. If the
current GitHub secrets still deploy the working demo, reuse them without reading
or replacing their values.

## Deploy and validate before DNS

The workflow builds the image, applies the checked-in Prisma migrations, pushes
to the new ECR repository, stores the two runtime secrets as the Standard
SecureString `/encodex/env`, and deploys through SSM.

Before changing DNS, validate:

```text
http://<ElasticIp>/login
```

## Namecheap cutover

After the HTTP replica is healthy:

1. Change the Namecheap root `A` record (`@`) to the stack's `ElasticIp` output.
2. Change the Namecheap `www` `A` record to the same `ElasticIp` output.
3. Wait until both domains resolve to the new address.
4. Through SSM, switch Caddy to its production configuration:

```bash
sudo ln -sfn /etc/caddy/Caddyfile.production /etc/caddy/Caddyfile
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

5. Verify both HTTPS hostnames and an authenticated database-backed
   API request.
6. Keep the old EC2 instance running for a rollback window.

The old AWS credentials and SSH GitHub secrets should only be removed after the
new deployment and DNS cutover have been stable.
