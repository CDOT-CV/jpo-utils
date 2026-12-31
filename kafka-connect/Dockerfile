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

# Amazon S3 Sink Connector (Confluent Community License)
# Docs: https://docs.confluent.io/kafka-connectors/s3-sink/current/overview.html
# NOTE: Versions 12.1.14+, 12.0.12+ and 11.0.22+ include a preCommit offset fallback (CC-43920) that can commit
# offsets for records that failed to upload after a retriable S3 error. Re-run the S3 outage test in
# docs/S3_Archive.md before upgrading.
RUN confluent-hub install --no-prompt confluentinc/kafka-connect-s3:12.1.13

# Prometheus JMX exporter java agent (Apache 2.0), serves the worker metrics on port 9404
# Docs: https://prometheus.github.io/jmx_exporter/
# The runtime image has no curl, so BuildKit downloads the jar and verifies its SHA-256 checksum.
# The directory is created first because ADD and COPY would apply --chmod=644 to a directory they create,
# leaving it unreadable for appuser.
USER root
RUN mkdir -m 755 /usr/share/jmx-exporter
USER appuser
ADD --checksum=sha256:0ad843261c567d1924a017d542e14c40f2afff523d940c25ee000742fde4b3a9 --chmod=644 \
    https://github.com/prometheus/jmx_exporter/releases/download/1.7.0/jmx_prometheus_javaagent-1.7.0.jar \
    /usr/share/jmx-exporter/jmx_prometheus_javaagent.jar
COPY --chmod=644 jmx-exporter.yml /usr/share/jmx-exporter/jmx-exporter.yml

# The agent is loaded through EXTRA_ARGS, which only the connect-distributed start script passes to java,
# and not through KAFKA_OPTS, which every Kafka CLI tool in the container also reads. A CLI tool run with
# docker exec would otherwise start a second agent on port 9404 and exit. Keeping the setting in the image
# also means an older image without the agent jar still starts. Set EXTRA_ARGS to "-name connectDistributed"
# on the container to disable the agent.
ENV EXTRA_ARGS="-name connectDistributed -javaagent:/usr/share/jmx-exporter/jmx_prometheus_javaagent.jar=9404:/usr/share/jmx-exporter/jmx-exporter.yml"
