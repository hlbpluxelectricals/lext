# HLB Plux Enterprise website

This repository publishes hlbplux.com. The whole website is inside `site.zip`.
GitHub unpacks and publishes it automatically.

## First time (about 5 minutes, no coding)
1. On github.com click **New repository**. Name it `hlbplux`, keep it Public, click **Create**.
2. Click **uploading an existing file**. Drag in `site.zip` and `README.md`, then click **Commit changes**.
3. Click **Add file > Create new file**. In the name box type `.github/workflows/deploy.yml` (typing the slashes makes the folders). Paste the text from `deploy.yml.txt`. Click **Commit changes**.
4. Go to **Settings > Pages**. Under **Source** choose **GitHub Actions**.
5. Open the **Actions** tab and wait for the green tick (1 to 2 minutes). Your site is live at the address shown in **Settings > Pages**.

## Connect hlbplux.com
In **Settings > Pages > Custom domain** type `hlbplux.com`, Save, then tick **Enforce HTTPS**.
At your domain company add these DNS records:
- A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- CNAME for `www`: `YOUR-GITHUB-USERNAME.github.io`
DNS can take up to a few hours.

## Updating the website later
Open the repository, click `site.zip`, then the **...** menu, **Delete file**, commit. Then **Add file > Upload files** with the new `site.zip`. The site republishes by itself.
