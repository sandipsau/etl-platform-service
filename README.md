# etl-platform-service
etl-platform/
  libs/
    etl-core/                      # shared validation/transform/load
    mongo/                         # bulk upsert helpers + retry
    observability/                 # otel/log helpers

  services/
    file-ingestor/
      src/
      Dockerfile
      tests/
    kafka-ingestor/
      src/
      Dockerfile
      tests/

  contracts/                       # dataset contracts (schema + expectations + mapping)
    s3/<source>/<dataset>/v1/...
    kafka/<source>/<dataset>/v1/...

  pipelines/
    dev/
      upstream1_orders.yaml
      upstream2_pricing.yaml
    qa/
    prod/

  deploy/
    helm/
      charts/
        file-ingestor/
        kafka-ingestor/
        common/                    # shared templates (optional)
    k8s/
      externalsecrets/             # ExternalSecret manifests per env
      otel/                        # otel collector manifests (optional)

  infra/
    terraform/
      modules/
        s3_eventbridge_sqs_fifo/
        irsa_role/
        secrets_manager/           # optional: create secret placeholders
      envs/
        dev/
        qa/
        prod/

  .github/workflows/
    ci-file-ingestor.yml
    ci-kafka-ingestor.yml
    build-file-ingestor.yml
    build-kafka-ingestor.yml
    deploy-file-ingestor.yml
    deploy-kafka-ingestor.yml
    deploy-config.yml
    terraform-envs.yml

