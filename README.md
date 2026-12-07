# Hearth & Honey Bakery website

Static marketing site for a (fictional) neighbourhood bakery.

## How it is hosted

- **Amazon S3** stores the files in the `site/` folder. The bucket is private.
- **Amazon CloudFront** serves the site to visitors and reads from the bucket using Origin Access Control (OAC).
- **GitHub Actions** (`.github/workflows/deploy.yml`) deploys on every push to `main`:
  1. Signs in to AWS with OIDC by assuming the deploy role (no stored access keys)
  2. Syncs `site/` to the S3 bucket
  3. Invalidates the CloudFront cache so visitors get the new version

## Repository variables the workflow needs

Set these under **Settings → Secrets and variables → Actions → Variables**:

| Variable | Example |
|---|---|
| `AWS_DEPLOY_ROLE_ARN` | `arn:aws:iam::123456789012:role/hearth-honey-github-deploy` |
| `AWS_REGION` | `us-east-1` |
| `S3_BUCKET` | `hearth-honey-site-yourname` |
| `CLOUDFRONT_DISTRIBUTION_ID` | `E2ABCDEF123456` |

## Editing the site

Edit the HTML files in `site/`, commit and push to `main`. The seasonal banner is at the top of `site/index.html`.
