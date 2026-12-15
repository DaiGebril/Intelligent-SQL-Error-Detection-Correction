# member-2_Jana_kafka-infra (73 files)

1. Copy everything in this folder (except this COMMIT.md) into the root of your clone of the new repo. Keep the folders as they are.
2. Run these commands from the repo root, in order:

```powershell
git pull
```

```powershell
git add -f -- ".gitattributes" "Dockerfile" "airflow/dags/__init__.py" "airflow/dags/pipeline_dag.py" "data/.gitkeep" "data/logs/.gitkeep" "data/samples/.gitkeep" "data/samples/events.jsonl" "docs/airflow_dags.md" "docs/architecture.md" "docs/decisions/README.md" "docs/reports/README.md" "docs/reports/integration_test.md" "docs/reports/kafka_performance.md" "docs/reports/noloss_output.txt" "docs/team/README.md" "docs/team/member_2_guide.md" "docs/team/member_2_kafka.md" "docs/windows_run.md" "infra/kafka/create_topics.sh" "infra/kafka/topics.yaml" "infra/postgres/init/01_databases_and_roles.sh" "monitoring/grafana/dashboards/kafka_ops.json" "monitoring/grafana/provisioning/dashboards/dashboards.yml" "monitoring/grafana/provisioning/datasources/postgres.yml" "monitoring/grafana/provisioning/datasources/prometheus.yml" "monitoring/prometheus/prometheus.yml" "schemas/dlq_record.schema.json" "schemas/feedback_event.schema.json" "schemas/query_event.schema.json" "scripts/.gitkeep" "scripts/kafka_bench.py" "scripts/replay_dlq.py" "scripts/run_local_pipeline.py" "src/.gitkeep" "src/sql_agent/.gitkeep" "src/sql_agent/__init__.py" "src/sql_agent/api/history_routes.py" "src/sql_agent/api/routes.py" "src/sql_agent/api/schema_routes.py" "src/sql_agent/api/schemas.py" "src/sql_agent/config.py" "src/sql_agent/events/.gitkeep" "src/sql_agent/events/__init__.py" "src/sql_agent/events/consumer.py" "src/sql_agent/events/consumers/.gitkeep" "src/sql_agent/events/consumers/__init__.py" "src/sql_agent/events/dlq.py" "src/sql_agent/events/metrics.py" "src/sql_agent/events/producer.py" "src/sql_agent/events/publish.py" "src/sql_agent/events/retry.py" "src/sql_agent/events/settings.py" "src/sql_agent/events/validation.py" "src/sql_agent/events/validator.py" "src/sql_agent/monitoring/__init__.py" "src/sql_agent/monitoring/push.py" "tests/.gitkeep" "tests/__init__.py" "tests/integration/.gitkeep" "tests/integration/__init__.py" "tests/integration/test_api_postgres.py" "tests/integration/test_no_message_loss.py" "tests/test_api.py" "tests/unit/.gitkeep" "tests/unit/__init__.py" "tests/unit/test_dags.py" "tests/unit/test_e2e_script.py" "tests/unit/test_events.py" "tests/unit/test_publish.py" ".github/workflows/ci.yml" "Dockerfile.pipeline" "docker-compose.yml" 
```

```powershell
git commit -m "Add Kafka topics, event validation, DLQ, Docker Compose, CI and monitoring"
```

```powershell
git push
```

3. If the push is rejected (someone pushed first): run `git pull --rebase`, then `git push` again.

Do not use `git add .`. `git status` before the commit should show exactly 73 new files.

## Files

- .gitattributes
- Dockerfile
- airflow/dags/__init__.py
- airflow/dags/pipeline_dag.py
- data/.gitkeep
- data/logs/.gitkeep
- data/samples/.gitkeep
- data/samples/events.jsonl
- docs/airflow_dags.md
- docs/architecture.md
- docs/decisions/README.md
- docs/reports/README.md
- docs/reports/integration_test.md
- docs/reports/kafka_performance.md
- docs/reports/noloss_output.txt
- docs/team/README.md
- docs/team/member_2_guide.md
- docs/team/member_2_kafka.md
- docs/windows_run.md
- infra/kafka/create_topics.sh
- infra/kafka/topics.yaml
- infra/postgres/init/01_databases_and_roles.sh
- monitoring/grafana/dashboards/kafka_ops.json
- monitoring/grafana/provisioning/dashboards/dashboards.yml
- monitoring/grafana/provisioning/datasources/postgres.yml
- monitoring/grafana/provisioning/datasources/prometheus.yml
- monitoring/prometheus/prometheus.yml
- schemas/dlq_record.schema.json
- schemas/feedback_event.schema.json
- schemas/query_event.schema.json
- scripts/.gitkeep
- scripts/kafka_bench.py
- scripts/replay_dlq.py
- scripts/run_local_pipeline.py
- src/.gitkeep
- src/sql_agent/.gitkeep
- src/sql_agent/__init__.py
- src/sql_agent/api/history_routes.py
- src/sql_agent/api/routes.py
- src/sql_agent/api/schema_routes.py
- src/sql_agent/api/schemas.py
- src/sql_agent/config.py
- src/sql_agent/events/.gitkeep
- src/sql_agent/events/__init__.py
- src/sql_agent/events/consumer.py
- src/sql_agent/events/consumers/.gitkeep
- src/sql_agent/events/consumers/__init__.py
- src/sql_agent/events/dlq.py
- src/sql_agent/events/metrics.py
- src/sql_agent/events/producer.py
- src/sql_agent/events/publish.py
- src/sql_agent/events/retry.py
- src/sql_agent/events/settings.py
- src/sql_agent/events/validation.py
- src/sql_agent/events/validator.py
- src/sql_agent/monitoring/__init__.py
- src/sql_agent/monitoring/push.py
- tests/.gitkeep
- tests/__init__.py
- tests/integration/.gitkeep
- tests/integration/__init__.py
- tests/integration/test_api_postgres.py
- tests/integration/test_no_message_loss.py
- tests/test_api.py
- tests/unit/.gitkeep
- tests/unit/__init__.py
- tests/unit/test_dags.py
- tests/unit/test_e2e_script.py
- tests/unit/test_events.py
- tests/unit/test_publish.py
- .github/workflows/ci.yml
- Dockerfile.pipeline
- docker-compose.yml
