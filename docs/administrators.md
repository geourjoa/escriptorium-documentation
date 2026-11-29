---
title: Administration of eScriptorium
summary: About the back end of eScriptorium and other administrator-related features.
authors:
    - Alix Chagué
date: 2023-01-31
---

# Administration of eScriptorium

## Back-end

The back-end of the application can be accessed via the user's menu, under "Site administration", which redirects to `{base_url}/admin`.  

> For example : `escriptorium.example/admin/`.

Only administrators can access the back-end.  

In the back-end, the "Instance settings" page also holds instance-wide settings: the number of pages per segmentation and transcription task, and the [default user permissions](#default-user-permissions).

## Leaderboard  

Another page only accessible to administrators is the leaderboard. It can be accessed via the user's menu, under "Leaderboard", which redirects to `{base_url}/quotas/instance/`.  

> For example : `escriptorium.example/quotas/instance/`.

The page lists the users, ranked by total task runtime. For each user, it displays the disk usage, the CPU and GPU usage (over the last week, with the all-time total), the number of tasks and their runtime (in total, over the last week and over the last day). When [quotas](#quotas) are enforced, the limits are displayed next to the usage and exceeded limits appear in red.

## Default user permissions

In the back-end, "Instance settings" has a "Default user permissions" field. The permissions selected there are automatically granted to every user created from then on (existing users are not modified). For example, select "Can train models" to allow all new users to train models; otherwise, this permission has to be granted to each user individually (superusers can always train models).

## Configuration

The following settings are set by the person who installs the application, through environment variables (for example in the `variables.env` file of a Docker installation). The values below are the defaults. Boolean variables are considered false when set to `false` or `0`, and true with any other value.

### Quotas

| Variable | Default | Meaning |
|---|---|---|
| `DISABLE_QUOTAS` | `True` | Quotas are not enforced unless set to `False`. |
| `QUOTA_DISK_STORAGE` | none (unlimited) | Disk storage allowed per user, in MB. |
| `QUOTA_CPU_MINUTES` | none (unlimited) | CPU minutes allowed per user over a week. |
| `QUOTA_GPU_MINUTES` | none (unlimited) | GPU minutes allowed per user over a week. |
| `QUOTA_NOTIFICATIONS_TIMEOUT` | `3` | Number of days to wait before sending a new email to a user who reached a quota. |

These values apply to all users. They can be overridden for a given user in the back-end (disk storage, CPU and GPU quotas of the user; 0 blocks the user).

### Optional features

| Variable | Default | Meaning |
|---|---|---|
| `DISABLE_ELASTICSEARCH` | `True` | Search with Elasticsearch is disabled unless set to `False`. `ELASTICSEARCH_URL` (default `http://localhost:9200`) and `ELASTICSEARCH_COMMON_INDEX` (default `es-transcriptions`) tell where and how it is stored. |
| `TEXT_ALIGNMENT` | `False` | Enables the text alignment feature (based on Passim). |
| `EXPORT_OPENITI_MARKDOWN` | `False` | Adds the "OpenITI Markdown" [export format](export.md#select-the-output-format). |
| `EXPORT_TEI_XML` | `False` | Adds the "OpenITI TEI XML" [export format](export.md#select-the-output-format). |

### Models and training

| Variable | Default | Meaning |
|---|---|---|
| `MODELS_VERSION_RETENTION` | `30` | Number of days the intermediate versions (epochs) of a model are kept before the `cleanup_models_versioning` command can remove them. 0 means nothing is deleted. |
| `KRAKEN_TRAINING_BATCH_SIZE` | unset | Batch size used for training, for all architectures. |
| `KRAKEN_TRAINING_BATCH_SIZE_VGSL` | unset | Batch size for VGSL recognition models; takes precedence over `KRAKEN_TRAINING_BATCH_SIZE` for this architecture. |
| `KRAKEN_TRAINING_BATCH_SIZE_PPOCR` | unset | Same, for PPOCR recognition models. |
| `KRAKEN_TRAINING_BATCH_SIZE_DFINE` | unset | Same, for D-FINE segmentation models. |

## Management commands

These Django commands are run from the `app/` directory (`python manage.py <command>`, or inside the application container). They are usually scheduled with cron.

- `index`: (re)builds the Elasticsearch search index of the transcriptions; options select projects, documents or parts, and drop the existing index first.
- `cleanup_models_versioning`: removes the model versions older than `MODELS_VERSION_RETENTION` days (`--dry-run` only reports).
- `cleanup_expired_downloads`: deletes the exports and archives whose expiration date has passed (`--dry-run` only reports).
- `cleanup_ghost_tasks`: marks as crashed the task reports still "running" whose process no longer exists.
- `check_quotas`: sends quota alerts to users by email.
- `qualify_models`: (re)computes the architecture of the models, in case it could not be done during an upgrade.
- `calculate_avg_confidences`: computes the average character confidence of existing transcribed lines.

## Health checks

Two URLs allow monitoring tools to check the application, without being logged in:

- `{base_url}/health`: replies `{"status": "ok"}` as long as the application is serving requests.
- `{base_url}/health/ready`: checks the database, the cache and the Celery broker, and replies with the status of each one. The HTTP status is 200 if all are working and 503 otherwise.

## Task monitoring and task reports

!!! Warning  
    The documentation on these features is not complete.

See in [User-related features](users.md):

- [Task reports](users.md#task-reports)
- [Task monitoring](users.md#task-monitoring)