# NetControl

Plataforma modular para gerenciamento de equipamentos de rede. O primeiro módulo é o ACS.

## Backend local

Requisitos: Docker com Compose.

```bash
docker compose up --build
```

As variáveis ficam separadas por serviço em `env/*.env`. Esses arquivos contêm credenciais e são ignorados pelo Git; em uma nova instalação, copie os arquivos `env/*.env.example`, ajuste os valores e execute o Compose.

O `docker-compose.yml` define limites e reservas de CPU/memória para cada container. Ajuste `cpus`, `mem_limit` e `mem_reservation` conforme a capacidade do servidor.

`POSTGRES_USER` em `env/postgres.env` é o usuário administrador/dono do PostgreSQL. `POSTGRES_APP_USER` e `POSTGRES_APP_PASSWORD` são as credenciais limitadas usadas pelo backend e worker. O serviço `database-access-init` cria/atualiza esse usuário a partir do ambiente, sem senha fixa no SQL. O nome do banco também fica nesse arquivo.

Se uma migration falhar e o banco ficar marcado como `dirty`, corrija a causa primeiro e force a última versão concluída. Para uma falha na migration `000005`, por exemplo:

```bash
docker compose run --rm --entrypoint migrate migrate \
  -path=/migrations \
  -database='postgres://USUARIO:SENHA@netcontrol-postgres:5432/NOME_DO_BANCO?sslmode=disable' \
  force 4
docker compose up migrate
```

A API fica disponível através do frontend em `http://localhost:3000`:

```bash
curl -H 'Host: localhost' http://localhost:3000/health
curl -H 'Host: localhost' http://localhost:3000/ready
```

O painel web fica disponível em `http://localhost:3000`. Ele inclui login, dashboard e as áreas de roteadores, descoberta, comandos, catálogo e firmwares. Os itens de navegação são exibidos conforme as permissões retornadas pela API.

Para desenvolver somente o frontend (requer Node.js 22+):

```bash
cd frontend
npm install
npm run dev
```

O servidor de desenvolvimento abre em `http://localhost:5173` e encaminha chamadas `/api` para o frontend publicado, que repassa as requisições ao backend pela rede Docker.

Para executar os testes Go diretamente:

```bash
cd backend
go test ./...
```

As migrations em `postgres/migrations` são aplicadas automaticamente pelo serviço `migrate` antes da API e do worker iniciarem.

No Compose, migrations, bootstrap, API e worker usam o mesmo usuário configurado em `env/*.env`. Em produção, use um usuário dedicado com as permissões necessárias e uma senha forte.

## Primeiro administrador

Após subir o ambiente, crie o primeiro tenant e administrador:

```bash
BOOTSTRAP_ADMIN_PASSWORD='uma-senha-segura' docker compose --profile tools run --rm bootstrap
```

O comando falha se o tenant já existir e nunca possui senha padrão persistida no projeto. Nome, slug e dados do administrador podem ser personalizados pelas variáveis `BOOTSTRAP_*` do Compose.

Autenticação:

```bash
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"tenant":"netcontrol","email":"admin@netcontrol.local","password":"uma-senha-segura"}'
```

Use o `access_token` retornado como `Authorization: Bearer <token>`. O endpoint `GET /api/v1/auth/me` retorna a identidade e as permissões do usuário autenticado.

## FQDNs

O mesmo processo atende dois hosts lógicos, configurados sem protocolo ou caminho:

```text
APPLICATION_FQDN=net-control.dominio.com
ACS_FQDN=acs.dominio.com
ACS_DEFAULT_TENANT_SLUG=netcontrol
ACS_COOKIE_SECURE=true
```

O host da aplicação expõe a API administrativa autenticada. O host ACS será exclusivo para sessões iniciadas pelos equipamentos. Requisições para hosts desconhecidos recebem `421`, e rotas administrativas não existem no host ACS.

`ACS_COOKIE_SECURE` deve permanecer `true` quando o ACS usa HTTPS. Somente para testes locais por HTTP, defina `false`; isso permite que o CPE devolva o cookie usado para continuar a sessão CWMP e buscar comandos.

O endpoint inicial dos equipamentos é `POST /cwmp`. O slug padrão associa essa URL fixa ao tenant responsável pelos equipamentos descobertos. Um `Inform` válido cria ou atualiza a entrada em `acs.unknown_routers`; se a identidade já existir em `acs.routers`, atualiza o equipamento configurado. Cada `Inform` também abre um registro em `acs.router_sessions`.

Rotas administrativas de descoberta:

```text
GET  /api/v1/acs/unknown-routers?limit=50&offset=0
POST /api/v1/acs/unknown-routers/{id}/configure
```

Payload da configuração inicial:

```json
{
  "name": "Roteador do cliente",
  "router_model_id": "uuid-do-modelo",
  "hardware_version_id": "uuid-da-versao-opcional"
}
```

A promoção move a identidade para `acs.routers` e preserva as sessões recebidas enquanto o equipamento ainda era desconhecido. O modelo é obrigatório; a versão de hardware é opcional. O backend rejeita associações cujo OUI, Product Class ou versão de hardware não correspondam aos dados reportados pelo CPE.

Configuração desejada e ativação:

```text
PUT  /api/v1/acs/routers/{id}/configuration
POST /api/v1/acs/routers/{id}/commands
```

Exemplo de configuração:

```json
{
  "wifi": [
    {
      "band": "2.4GHZ",
      "ssid": "Cliente",
      "password": "senha-segura",
      "security_mode": "WPA2_PSK",
      "channel_mode": "AUTO",
      "enabled": true
    }
  ],
  "network": {
    "dhcp_enabled": true,
    "dhcp_start": "192.168.1.100",
    "dhcp_end": "192.168.1.200",
    "dhcp_lease_seconds": 86400,
    "dns_primary": "1.1.1.1",
    "dns_secondary": "1.0.0.1"
  }
}
```

Para enfileirar a ativação:

```json
{
  "type": "ACTIVATE"
}
```

O campo opcional `scope` limita o `SetParameterValues` a um grupo e aceita `ALL` (padrão), `WIFI_24`, `WIFI_5`, `DHCP` ou `DNS`. Os escopos são úteis para diagnosticar profiles de equipamentos sem misturar falhas de parâmetros distintos.

Com `scope: DNS`, os campos opcionais `dns_primary` e `dns_secondary` atualizam a configuração desejada e são incluídos no snapshot do comando. Ao menos um DNS precisa existir na configuração ou no pedido.

Com `scope: DHCP`, `dhcp_gateway` e `dhcp_subnet_mask` podem ser enviados no próprio comando. O RPC usa `SubnetMask`, `IPRouters`, `MinAddress` e `MaxAddress`; o DNS distribuído aos clientes usa `Device.DHCPv4.Server.Pool.1.DNSServers`.

O header opcional `Idempotency-Key` evita comandos duplicados. `WIFI_ENCRYPTION_KEY` deve conter uma chave aleatória de 32 bytes codificada em Base64; o valor padrão do Compose serve somente para desenvolvimento.

Na sessão CWMP de um roteador conhecido, o fluxo de ativação é:

```text
Inform → InformResponse → POST vazio → SetParameterValues
       → SetParameterValuesResponse → comando COMPLETED
```

O claim do comando usa `FOR UPDATE SKIP LOCKED`, cria uma entrada em `router_command_attempts` e registra transições em `router_command_events`. Um `SOAP Fault` marca tentativa e comando como `FAILED`, preservando código e mensagem retornados pelo CPE. O profile inicial gera parâmetros TR-181 (`Device.*`); mappings específicos por fabricante/modelo serão adicionados separadamente.

## Manutenção da fila

O worker percorre os tenants ativos e executa a manutenção da fila dentro de transações com RLS:

- move comandos novos para `WAITING_DEVICE`;
- marca prazos vencidos como `EXPIRED`;
- recupera comandos presos em `PROCESSING`;
- agenda `RETRY_SCHEDULED` com backoff;
- marca `FAILED` quando `max_attempts` é atingido;
- encerra a tentativa travada e registra cada transição.

Configuração:

```env
WORKER_INTERVAL=1s
COMMAND_PROCESSING_TIMEOUT=5m
COMMAND_RETRY_INTERVALS=30s,2m,10m
```

## API da fila

```text
GET  /api/v1/acs/commands?status=WAITING_DEVICE&router_id={uuid}&limit=50&offset=0
GET  /api/v1/acs/commands/{id}
POST /api/v1/acs/commands/{id}/cancel
```

O detalhe inclui tentativas e eventos em ordem cronológica. O snapshot sensível da configuração não é exposto. Apenas comandos em `PENDING`, `WAITING_DEVICE` ou `RETRY_SCHEDULED` podem ser cancelados; estados em execução ou finais retornam conflito.

## API de roteadores

```text
GET /api/v1/acs/routers
GET /api/v1/acs/routers/{id}
```

A listagem aceita `search`, `connectivity_status`, `desired_status`, `limit` e `offset`. O detalhe reúne configuração Wi-Fi mascarada, rede, as 20 sessões mais recentes e os 20 comandos mais recentes.

A conectividade é calculada a partir de `last_seen_at`, sem boolean persistido:

```env
ACS_ONLINE_TIMEOUT=10m
ACS_OFFLINE_TIMEOUT=24h
```

Os estados possíveis são `ONLINE`, `STALE`, `OFFLINE` e `NEVER_CONNECTED`.

## Dashboard ACS

```text
GET /api/v1/acs/dashboard
```

Retorna, em um snapshot consistente por tenant:

- totais de roteadores por conectividade e bloqueio;
- comandos pendentes, aguardando dispositivo, processando, em retentativa, falhos e expirados;
- comandos concluídos nas últimas 24 horas;
- dez conexões recentes;
- dez atividades recentes da fila;
- dez falhas recentes.

A rota exige a permissão `acs.dashboard.read`.

## Catálogo ACS

```text
GET|POST /api/v1/acs/manufacturers
PUT      /api/v1/acs/manufacturers/{id}

GET|POST /api/v1/acs/router-models
GET|PUT  /api/v1/acs/router-models/{id}

POST /api/v1/acs/router-models/{id}/hardware-versions
PUT  /api/v1/acs/router-models/{id}/hardware-versions/{version_id}
```

O catálogo suporta capacidades Wi-Fi, modos de autenticação, Product Class, OUI normalizado, protocolo e múltiplas versões de hardware. Nomes são únicos sem diferenciar maiúsculas e minúsculas dentro do tenant.

Permissões:

```text
acs.catalog.read
acs.catalog.manage
```

## Catálogo de firmware

O firmware é criado primeiro como metadado e fica com status `NO_FILE`. O arquivo é enviado depois por `multipart/form-data`; após o armazenamento e cálculo do SHA-256, o status passa para `READY`.

```text
GET  /api/v1/acs/firmwares?router_model_id={uuid}
GET  /api/v1/acs/firmwares/{id}
POST /api/v1/acs/firmwares
POST /api/v1/acs/firmwares/{id}/file
```

Exemplo de cadastro:

```json
{
  "router_model_id": "uuid-do-modelo",
  "hardware_version_id": "uuid-da-versao-opcional",
  "name": "Firmware estável",
  "version": "1.2.0",
  "release_notes": "Correções de estabilidade",
  "is_default": true
}
```

Upload do campo `file`:

```bash
curl -X POST http://localhost:3000/api/v1/acs/firmwares/{id}/file \
  -H 'Host: localhost' \
  -H 'Authorization: Bearer <token>' \
  -F 'file=@firmware.bin'
```

Os arquivos recebem um nome interno baseado no UUID do firmware; o nome enviado pelo cliente é apenas metadado. O upload é transmitido diretamente ao armazenamento, sem carregar o binário inteiro na memória, e registra tamanho e checksum SHA-256.

```env
FIRMWARE_STORAGE_PATH=/var/lib/netcontrol/firmwares
FIRMWARE_MAX_FILE_SIZE=67108864
```

No Compose, o diretório é persistido no volume `firmware_data` e compartilhado com o worker. As permissões usadas pelas rotas são `acs.firmware.read`, `acs.firmware.create` e `acs.firmware.upload`.

## Atualização de firmware via CWMP

Um firmware com status `READY` e compatível com o modelo e a versão de hardware do roteador pode ser enfileirado pela rota existente de comandos:

```json
{
  "type": "UPDATE_FIRMWARE",
  "firmware_id": "uuid-do-firmware"
}
```

A rota exige `acs.router.command.update_firmware`. O comando recebe prioridade `HIGH` e também aceita `Idempotency-Key`.

Durante a próxima sessão do equipamento, o ACS entrega um RPC `Download` com uma URL temporária no domínio configurado por `ACS_FQDN`. Essa URL usa a tentativa do comando como credencial bearer, só permite o firmware associado e deixa de funcionar quando o comando sai de `PROCESSING`.

O ciclo de estados é:

```text
Inform → Download → DownloadResponse → transferência do arquivo
       → TransferComplete → COMPLETED ou FAILED
```

`DownloadResponse` confirma apenas que o pedido foi aceito. O comando só é concluído após `TransferComplete`; em caso de sucesso, `software_version` do roteador é atualizado com a versão cadastrada no firmware. O download retorna `Content-Length` e `X-Checksum-SHA256` para permitir validação da imagem.
