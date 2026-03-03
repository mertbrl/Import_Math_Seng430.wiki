
## Base Prefix

`/api/v1`

### System
- GET /health
- GET /healthz

### Data
- GET /data/datasets
- POST /data/upload
- POST /data/validate-mapping
- POST /data/prepare

### Models
- GET /models
- POST /models/train/start
- GET /models/train/status/{task_id}

### Insights
- POST /insights/explain/global
- POST /insights/explain/local
- POST /insights/fairness

### Certificate
- POST /certificate/generate
