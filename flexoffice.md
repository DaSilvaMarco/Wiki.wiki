# Flex Office

## Requirements
- [Docker Engine](https://docs.docker.com/engine/install/ubuntu)
- [AWS Cli V2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

## Setup
To setup the project, execute the following command in the project root :

### Initialize DynamoDb Container

Set default region
```
export AWS_DEFAULT_REGION=eu-west-3
```

Add your user to the docker group.
```bash
 sudo usermod -aG docker $USER
```

Create .env.local on root and copy the Azure Credentials.

Create gitlab token on Gitlab
```
1 - In the top-right corner, select your avatar.
2 - Select Edit profile.
3 - On the left sidebar, select Access Tokens.
4 - Select api, read_api, read_registry, write_registry.
```

Connect to git-registry
```
1 - docker login git-registry.golinmo.com -u <username> -p <token>
2 - Choose username.
3 - Password = your Gitlab Token.
```

```bash
sudo setfacl -dR -m u:$(whoami):rwX -m u:"1000":rwX -m u:"9999":rwX .
sudo setfacl -R -m u:$(whoami):rwX -m u:"1000":rwX -m u:"9999":rwX .
```

```bash
docker-compose up -d --build
docker exec -ti sardine-box_php_1 ash
composer install
bin/console doctrine:database:create --env test
bin/console doctrine:migrations:migrate
```

Restart node container
```bash
docker restart sardine-box_node_1
```

Create initial table
```
aws dynamodb create-table \
    --table-name php-sessions \
    --attribute-definitions AttributeName=id,AttributeType=S \
    --key-schema AttributeName=id,KeyType=HASH \
    --provisioned-throughput ReadCapacityUnits=1,WriteCapacityUnits=1 \
    --endpoint-url http://localhost:8000
```

Enable ttl
```
aws dynamodb update-time-to-live  \
    --table-name php-sessions  \
    --time-to-live-specification "Enabled=true, AttributeName=expires" \
    --endpoint-url http://localhost:8000
```

## Fixtures
To load fixtures project, execute the following command in the project root :

```bash
docker exec -ti activity_php_1 ash
bin/console hautelook:fixtures:load
```

## Linter
To start code analysis, execute the following command in the project root :

```bash
docker exec -ti activity_php_1 ash
composer lint
```

## Test
To start functional and unit tests, execute the following command in the project root :

```bash
docker exec -ti activity_php_1 ash
composer test
```

