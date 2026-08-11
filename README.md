# Projeto 1 — Site Estático em S3 + CloudFront

[![Deploy](https://github.com/lucaspenhoela-personal/static-site-s3-cloudfront/actions/workflows/deploy.yml/badge.svg)](https://github.com/lucaspenhoela-personal/static-site-s3-cloudfront/actions/workflows/deploy.yml)

Hospedagem de site estático na AWS com distribuição global via CDN, HTTPS automático e custo zero.

**Status:** Concluído · **Cloud:** AWS · **Custo:** $0

🔗 **Demo ao vivo:** https://ddwy83wd54lne.cloudfront.net/

## Arquitetura
[Usuário] → HTTPS → [CloudFront CDN] → [S3 Bucket] (arquivos estáticos)

## Tecnologias

- **AWS S3** — armazenamento dos arquivos do site
- **CloudFront** — CDN global com HTTPS e cache
- **IAM Bucket Policy** — controle de acesso público granular
- **AWS CLI** — deploy automatizado via `s3 sync`

## Como reproduzir

```bash
# 1. Criar bucket
aws s3 mb s3://portfolio-SEUNOME-2026 --region us-east-1

# 2. Habilitar website hosting
aws s3 website s3://portfolio-SEUNOME-2026 \
  --index-document index.html --error-document index.html

# 3. Liberar acesso público
aws s3api put-public-access-block --bucket portfolio-SEUNOME-2026 \
  --public-access-block-configuration \
  "BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false"

# 4. Aplicar bucket policy
aws s3api put-bucket-policy --bucket portfolio-SEUNOME-2026 \
  --policy file://bucket-policy.json

# 5. Sincronizar arquivos
aws s3 sync ./site s3://portfolio-SEUNOME-2026 --delete
```

Distribuição CloudFront criada via console apontando pro endpoint de website do bucket.

## Decisões técnicas

**Por que CloudFront e não só S3?** S3 sozinho só serve HTTP no endpoint padrão. CloudFront adiciona HTTPS gratuito, cache global e proteção básica contra DDoS — tudo dentro do Free Tier.

**Por que `us-east-1`?** Região mais barata, com todos os serviços disponíveis. Como CloudFront distribui globalmente, a região da origem importa pouco.

**Por que website endpoint em vez do REST endpoint?** O REST endpoint não roteia rotas amigáveis — `/sobre` precisaria ser `/sobre.html`. O website endpoint cuida disso e respeita o `index.html` configurado.

## Problemas que enfrentei

**Bucket policy rejeitada pelo console.** O "Block Public Access" estava ativo e sobrescreve qualquer policy permissiva. Solução: desativar essa configuração no bucket antes de aplicar a policy. Mostrou na prática como a AWS usa defense in depth.

**CloudFront recusou criar com erro "must be a domain name".** Tinha colado o origin com `/` no final. Solução: remover a barra — o campo exige apenas o domínio, sem path.

**Atualizações não apareciam no site.** Cache do CloudFront (TTL 24h). Solução: criar invalidation com `aws cloudfront create-invalidation --distribution-id E2GWKNOYLCBV60 --paths "/*"`.

## Como atualizar o site

```bash
aws s3 sync ./site s3://portfolio-lucaspenhoela-2026 --delete
aws cloudfront create-invalidation --distribution-id E2GWKNOYLCBV60 --paths "/*"
```

## Custo

**$0,00/mês** — Always Free Tier do CloudFront (1 TB de transferência permanente) + Free Tier do S3 (5 GB).

## Próximas iterações

- Configurar domínio customizado via Route 53 + certificado ACM
- Adicionar GitHub Actions pra deploy automático em push na main
- Implementar Response Headers Policy (CSP, HSTS) pra segurança

---

**Lucas Ribeiro Penhoela** · [LinkedIn](https://www.linkedin.com/in/lucas-ribeiro-penhoela-a4b429258) · [GitHub](https://github.com/lucaspenhoela-personal)