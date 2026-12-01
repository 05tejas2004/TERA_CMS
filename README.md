# TERA CMS

A Flask-based CMS application with templates, static assets, database management scripts, notifications, reporting, and additional integrations visible in the current source.

## Development

1. Create a Python virtual environment.
2. Install the packages listed in `requirements.txt`.
3. Review `app.py` and the database configuration for deployment-specific settings.
4. Configure secrets and service endpoints through secure environment configuration before running.
5. Run the application following the configuration appropriate to your deployment.

## Security — action required before any deployment

The present source requires a **credential audit and rotation**. Credentials and signing secrets must not be hardcoded in source control. Move them to environment variables or a secrets manager and replace any values that may already have been committed to Git history. Do not treat adding `.gitignore` as removal of previously committed files.

Also review access permissions for data exports, database migration tools, Firebase/web push integrations, and public routes.

## Maintenance
See `TODO.md` for existing development notes. This document does not certify the application as production-ready.
