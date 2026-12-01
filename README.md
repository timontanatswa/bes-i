# Good Luck Exam Card & Portal

## Deploying on GitHub Pages

1. Push this folder to a GitHub repository (`main` branch).
2. In **Settings → Pages**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, then save.
3. Your public front page will be at:
   `https://<username>.github.io/<repo>/`
4. Your separate edit portal will be at:
   `https://<username>.github.io/<repo>/p/q1dzlL4A5wI1QvEIupCfHQ/`

### Connecting the Portal on GitHub Pages

Because GitHub Pages is static, the portal uses a **fine-grained GitHub Personal Access Token (PAT)** to save changes to `src/data.json` and upload images into `src/images/`:

1. Go to GitHub **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Under **Repository access**, select **Only select repositories** and pick this repository.
3. Under **Repository permissions**, set **Contents** to **Read and write**.
4. Open your portal URL (`.../p/q1dzlL4A5wI1QvEIupCfHQ/`), paste the token into **GitHub Repository Connection**, and click **Connect & Load** (the token is stored only in your browser's `localStorage`).

## Running Locally

```powershell
npm start
```

- Front page: `http://localhost:3000/`
- Local portal: `http://localhost:3000/p/q1dzlL4A5wI1QvEIupCfHQ/`
