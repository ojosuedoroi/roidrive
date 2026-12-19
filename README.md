<h1 align="center">RoiDrive</h1>

<p align="center">
  <b>Todo o espaço gratuito das suas contas do Google, num só lugar.</b><br />
  Conecte várias contas do Google Drive (e buckets S3) e use tudo como um único gerenciador de arquivos, hospedado no seu próprio servidor.
</p>

<p align="center">
  <a href="LICENSE"><img alt="Licença: Apache 2.0" src="https://img.shields.io/badge/licen%C3%A7a-Apache%202.0-4f46e5" /></a>
  <img alt="Node.js 20+" src="https://img.shields.io/badge/node-20%2B-339933?logo=node.js&logoColor=white" />
  <img alt="MySQL 8+" src="https://img.shields.io/badge/mysql-8%2B-4479A1?logo=mysql&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/docker-pronto-2496ED?logo=docker&logoColor=white" />
</p>

---

## O que é

Cada conta do Google vem com 15 GB grátis (ou mais, se tiver plano). Com várias contas, o espaço existe, mas fica espalhado, e uma conta sempre enche primeiro.

O RoiDrive junta essas contas num painel só:

- **Um Drive só:** você vê e organiza pastas e arquivos de todas as contas no mesmo lugar.
- **Envio inteligente:** cada arquivo vai automaticamente para a conta com mais espaço livre.
- **Compartilhamento:** gera links públicos dos arquivos, sem exigir login no Google.
- **Lixeira, histórico e atividade:** tudo que é apagado pode ser restaurado, e cada ação fica registrada.
- **Também em S3:** dá para conectar buckets compatíveis com S3, além do Google Drive.
- **Instalável:** funciona no navegador e pode ser instalado como app (PWA).

## Privacidade e segurança

O código é público, mas **os dados de quem usa não estão aqui e não passam por aqui**:

- Os arquivos ficam nas contas do Google (ou nos buckets) de quem instala.
- Senhas, chaves e tokens ficam só no arquivo `.env` do servidor, que **nunca** vai para o Git (veja `.gitignore`). Os tokens do Google são guardados criptografados no banco.
- O cadastro de novos usuários pode ser desligado (`ALLOW_REGISTRATION=false`), deixando o acesso só para o dono.
- O app só pede ao Google a permissão de gerenciar o Drive da própria conta conectada.

Política de privacidade: https://ojosuedoroi.github.io/roidrive/privacidade.html

## Como instalar (Docker)

Precisa de um servidor com Docker e Docker Compose.

```bash
git clone https://github.com/ojosuedoroi/roidrive.git
cd roidrive
cp .env.docker.example .env
```

Edite o `.env` e troque **todos** os valores de exemplo (senhas do banco, `JWT_ACCESS_SECRET`, `TOKEN_ENCRYPTION_KEY`, domínio e credenciais do Google). Depois:

```bash
docker compose up -d --build
```

O painel abre na porta configurada em `FRONTEND_URL`. Crie a primeira conta e, se for uso pessoal, desligue o cadastro com `ALLOW_REGISTRATION=false`.

### Conectar o Google Drive

1. No [Google Cloud Console](https://console.cloud.google.com/), crie um projeto e ative a **Google Drive API**.
2. Em **Google Auth Platform → Clientes**, crie um cliente OAuth do tipo **Aplicativo da Web**.
3. Em **URIs de redirecionamento autorizados**, coloque `https://SEU-DOMINIO-DA-API/connected-accounts/google/callback`.
4. Copie o ID e a chave secreta do cliente para o `.env` (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`).
5. No RoiDrive, vá em **Settings** (Configurações), na parte de armazenamento, e conecte suas contas.

Para rodar sem Docker, use `setup.sh` (Linux/macOS) ou `setup.ps1` (Windows).

## Tecnologias

- **Backend:** Node.js, Express, TypeScript, Prisma e MySQL
- **Frontend:** React, Vite, TypeScript e Tailwind CSS
- **Armazenamento:** Google Drive API e S3

## Créditos e licença

O RoiDrive é uma versão modificada do **[9Drive](https://github.com/zenhosta/9drive)**, de Zenhosta, distribuído sob a **Licença Apache 2.0**. As mudanças estão descritas em [NOTICE](NOTICE), e o README original está em [docs/README-original-9drive.md](docs/README-original-9drive.md).

Licença: [Apache 2.0](LICENSE).

Feito por **Josué do Roi** · [josuedoroi.tech](https://josuedoroi.tech)
