### Updating Tasks

When updating celery tasks (which includes [evaluating proposals](https://github.com/amyxzhang/policykit/blob/master/policykit/policyengine/tasks.py)) you'll need to reload celery with: `systemctl restart celery celerybeat`. On dev servers created before the refactor which turned Metagov into a Django app, the process may be called `celerybeat-policykit`.