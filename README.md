# Muhammad Salman Portfolio

A responsive Flask portfolio prepared for Azure App Service (Linux, Python 3.12) deployment through GitHub Actions.

## Project structure

```text
muhammadsalmanportfolio/
├── app.py
├── requirements.txt
├── runtime.txt
├── .gitignore
├── templates/
│   └── index.html
├── static/
│   └── style.css
└── .github/
    └── workflows/
        └── azure-deploy.yml
```

## Run locally on Windows

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000.

## Azure settings

- App Service name: `muhammadsalmanportfolio`
- Operating system: Linux
- Runtime: Python 3.12
- Startup command: `gunicorn --bind=0.0.0.0 --timeout 600 app:app`

In Azure Portal, open the Web App, go to **Settings > Configuration > General settings**, set the Startup Command above, and save/restart if the field is available in your portal view.

For remote build on deployment, open **Settings > Environment variables** (or **Configuration > Application settings** in some portal layouts), add:
- Name: `SCM_DO_BUILD_DURING_DEPLOYMENT`
- Value: `true`

Save the setting and restart the Web App if Azure requests it.

## GitHub Actions secret

The workflow expects a repository secret named `AZURE_CREDENTIALS` containing the service-principal JSON with these keys:
`clientId`, `clientSecret`, `subscriptionId`, and `tenantId`.

Never commit credentials, client secrets, `.env` files, or publish profiles to this repository.

## Before publishing

Update the sample email, GitHub, LinkedIn, skills, and project descriptions in `templates/index.html` so they accurately represent you.
