# syntax=docker/dockerfile:1
FROM confluentinc/cp-kafka-connect:8.4.1@sha256:c27a8aff246db5c23b928514b249352e2546ddc0563399e8dfea232aa0dc5002

USER root
# Replace the Jackson 3 JARs shipped with SerDe tools and keep Schema Registry's
# links to those JARs. The separate Jackson 2 libraries are used by other tools.
ADD --checksum=sha256:a0c17e7e665a5e95c82f5fb45c0fec2ae3dc556c80f0016452c9c84cd23f3817 --chmod=0644 \
    https://repo.maven.apache.org/maven2/tools/jackson/core/jackson-core/3.2.3/jackson-core-3.2.3.jar \
    /usr/share/java/kafka-serde-tools/jackson-core-3.2.3.jar
ADD --checksum=sha256:235b72436af983857e44efa42449f4f0a2c571e69d6c5d9dd1253ae7d192dcf2 --chmod=0644 \
    https://repo.maven.apache.org/maven2/tools/jackson/core/jackson-databind/3.2.3/jackson-databind-3.2.3.jar \
    /usr/share/java/kafka-serde-tools/jackson-databind-3.2.3.jar
RUN set -eu; \
    cd /usr/share/java; \
    for artifact in jackson-core jackson-databind; do \
        old_jar="$artifact-3.2.1.jar"; \
        new_jar="$artifact-3.2.3.jar"; \
        test "$(readlink "schema-registry/$old_jar")" = "../kafka-serde-tools/$old_jar"; \
        rm "schema-registry/$old_jar" "kafka-serde-tools/$old_jar"; \
        ln -s "../kafka-serde-tools/$new_jar" "schema-registry/$new_jar"; \
        test -r "schema-registry/$new_jar"; \
    done

USER appuser

# confluent-hub is deprecated; see README image maintenance notes before upgrading.
# MongoDB Kafka Connector
# Docs: https://www.mongodb.com/docs/kafka-connector/current/
RUN confluent-hub install --no-prompt mongodb/kafka-connect-mongodb:1.13.0

# Transforms
# Docs: https://docs.confluent.io/platform/current/connect/transforms/overview.html
RUN confluent-hub install --no-prompt confluentinc/connect-transforms:1.6.4
