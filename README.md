# Self-Labs DNS - Perfil iOS para AdGuard Home

Página pública de instalação do perfil DNS-over-HTTPS (`.mobileconfig`) do AdGuard Home para iPhone e iPad, publicada via GitHub Pages em `https://cateim.github.io/adguard/`.

Extraído do repositório `DIY` para manter o serviço público de entrega do perfil separado da documentação privada da infraestrutura.

## O que este repositório entrega

1. **`index.html`**: página mobile-first com instruções de instalação no Safari do iOS.
2. **`adguard_doh_ios.mobileconfig`**: template do perfil Apple com `OnDemandRules` (usa o DNS filtrado local na rede de casa e ativa DoH em redes externas).
3. **[`.github/workflows/static.yml`](./.github/workflows/static.yml)**: preenche `__ADGUARD_LAN_IP__`, assina o perfil via S/MIME com `openssl` e publica apenas `_site/` no GitHub Pages.

## Configuração no GitHub (uma vez)

1. Em **Settings > Pages**, selecione **Source: GitHub Actions**.
2. Em **Settings > Secrets and variables > Actions**:
   - **Variable** (no environment `github-pages` ou no repositório): `ADGUARD_LAN_IP` com o IPv4 local do servidor AdGuard Home.
   - **Secrets**: `SIGN_KEY` (chave privada PEM) e `SIGN_CRT` (certificado X.509 PEM) usados para assinar o `.mobileconfig`.
3. Dispare o workflow **Deploy static content to Pages** pela aba **Actions** (ou faça um push em `master`).

## Documentação relacionada

- [CLAUDE.md](./CLAUDE.md) - convenções do repositório para agentes.
- [CHANGELOG.md](./CHANGELOG.md) - histórico de alterações.
