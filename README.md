# Smooth Key System

Sistema completo de licencas (keys) com trava por HWID, painel de
administracao web e API para o seu programa validar a key do usuario.

- Formato das keys: `Smooth-ABCDEFGH123456` (prefixo + 14 caracteres)
- Painel web para **criar**, **restaurar HWID**, **banir/desbanir** e
  **excluir** keys
- API `/api/verify` para o SEU sistema validar a key + HWID do usuario
- Log de atividade por key (quem tentou usar, quando, de qual IP)
- Pronto para deploy no Railway com Postgres

---

## 1. Como funciona

1. Voce cria uma key no painel (ex.: `Smooth-ABCDEFGH123456`) e entrega
   ao cliente.
2. O programa do cliente (o "seu sistema") gera um **HWID** (um
   identificador da maquina) e chama `POST /api/verify` com a key e o HWID.
3. Na **primeira** verificacao, o servidor vincula aquele HWID a key
   automaticamente.
4. Nas proximas vezes, so libera acesso se o HWID bater com o que foi
   vinculado. Se o cliente tentar usar a mesma key em outra maquina, a
   API responde `hwid_mismatch` e bloqueia.
5. Se o cliente trocar de PC (formatou, trocou peca, etc.), voce usa o
   botao **"Restaurar HWID"** no painel para desvincular a key e ela
   pode ser ativada de novo em qualquer maquina.

---

## 2. Deploy no Railway (passo a passo)

### Passo 1 — Suba o codigo para o GitHub
Crie um repositorio novo e envie esta pasta inteira (`key-system/`) para ele.

```bash
cd key-system
git init
git add .
git commit -m "Smooth Key System"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPO.git
git push -u origin main
```

### Passo 2 — Crie o projeto no Railway
1. Acesse https://railway.app e faça login.
2. Clique em **New Project → Deploy from GitHub repo** e selecione o
   repositorio que voce acabou de subir.
3. O Railway vai detectar automaticamente que e um projeto Node.js
   (via `package.json`) e usar `npm start` (`node server.js`).

### Passo 3 — Adicione o banco de dados Postgres
1. Dentro do projeto, clique em **New → Database → Add PostgreSQL**.
2. O Railway cria o plugin e disponibiliza a variavel `DATABASE_URL`
   automaticamente dentro dele.

### Passo 4 — Configure as variaveis de ambiente do serviço web
No serviço da sua aplicação (não no Postgres), va em **Variables** e
adicione:

| Variavel        | Valor |
|-----------------|-------|
| `DATABASE_URL`  | Clique em "Add Reference" e selecione `Postgres.DATABASE_URL` (assim ele conecta automaticamente no banco criado no passo 3) |
| `ADMIN_PASSWORD`| Uma senha forte, sera a senha de login do painel |
| `JWT_SECRET`    | Uma string aleatoria longa (ex.: gere com `openssl rand -hex 32`) |
| `KEY_PREFIX`    | `Smooth` (ou o prefixo que voce quiser) |

Você não precisa configurar `PORT` — o Railway define automaticamente.

### Passo 5 — Deploy
O Railway já faz o deploy automaticamente após conectar o repositorio.
A cada `git push`, ele reimplanta sozinho.

Quando terminar, va em **Settings → Networking → Generate Domain**
para gerar uma URL publica tipo:

```
https://seu-projeto.up.railway.app
```

Abra essa URL no navegador — vai aparecer a tela de login do painel.
Use a senha que voce definiu em `ADMIN_PASSWORD`.

---

## 3. Rodando localmente (opcional, para testar antes)

```bash
cd key-system
cp .env.example .env
# edite o .env com um DATABASE_URL de um Postgres local ou na nuvem
npm install
npm start
```

Acesse `http://localhost:3000`.

---

## 4. Integrando com o SEU sistema (o software do cliente)

Seu programa precisa chamar a API de verificação sempre que abrir (ou
periodicamente). Veja os exemplos prontos em `examples/`:

- `examples/client_example.py` — Python
- `examples/ClientExample.cs` — C# / .NET

### Endpoint

```
POST https://seu-projeto.up.railway.app/api/verify
Content-Type: application/json

{
  "key": "Smooth-ABCDEFGH123456",
  "hwid": "identificador-unico-da-maquina"
}
```

### Respostas possíveis

| valid | reason           | Significado |
|-------|------------------|-------------|
| true  | —                | Key valida, libere o acesso |
| false | `key_not_found`  | Key não existe |
| false | `banned`         | Key banida |
| false | `expired`        | Key expirou |
| false | `hwid_mismatch`  | Key já vinculada a outro dispositivo |
| false | `missing_fields` | Faltou enviar `key` ou `hwid` |

**Importante:** gere o HWID a partir de algo estável na máquina (UUID
da placa-mãe, serial do disco, etc.) e, de preferência, aplique um
hash (SHA-256) nele antes de enviar — os exemplos já fazem isso.

---

## 5. Rotas da API (resumo)

Rotas publicas:
- `POST /api/verify` — usada pelo seu software (key + hwid)

Rotas do painel (exigem login / token JWT):
- `POST /api/auth/login` — login do admin, retorna token
- `GET /api/keys?q=` — lista/busca keys
- `POST /api/keys` — cria key `{ note, expires_in_days }`
- `POST /api/keys/:key/reset-hwid` — restaura (desvincula) o HWID
- `POST /api/keys/:key/ban` / `POST /api/keys/:key/unban`
- `DELETE /api/keys/:key` — exclui a key
- `GET /api/keys/:key/log` — histórico de eventos da key

---

## 6. Segurança — recomendações

- Use uma `ADMIN_PASSWORD` forte e um `JWT_SECRET` longo e aleatório.
- O painel é servido via HTTPS automaticamente pelo Railway — não
  compartilhe a URL do painel publicamente, só o endpoint `/api/verify`
  precisa ser conhecido pelo seu software.
- Os limites de requisições (`rate limit`) já estão configurados tanto
  no login quanto na verificação, para dificultar tentativas de força
  bruta.
