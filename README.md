# FactoryPulse AI

Responsive lead-generation landing page and interactive ten-point Production Delay Prevention self-assessment.

## Included
- Industrial SaaS-style landing page
- Interactive 10-question checklist with scoring
- Lead details form and personalised result
- Downloadable assessment report
- GitHub Actions workflow for GitHub Pages

## Publish
Open **Settings → Pages** in this repository and choose **GitHub Actions** as the build and deployment source. The workflow runs on every push to `main`. Once deployed, the expected URL is:

https://ravindraff.github.io/factorypulse-ai/

You can also run the workflow manually from the Actions tab.

## Important lead capture limitation
This version is a static front-end demo. Lead details and answers are held in the visitor's browser session only and are not transmitted to the site owner. Before using this for real campaigns, connect a secure backend/CRM (for example Supabase with server-side validation), publish a privacy notice, and verify consent handling. Do not rely on browser storage as a lead database.
