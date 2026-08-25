# switchlist

This project demonstrates a few modern technologies involved in building complex apps: Kafka, Temporal, Kubernetes, Bazel, and a few different programming languages.

Webhooks for CI failures land on Kafka. Temporal runs the investigation. An LLM writes a brief. Kubernetes runs the processes. Bazel builds the Go, Python, and TypeScript that share one protobuf contract.

The function is to classify CI failures.

The solution is over-engineered for the scale, but the purpose is for learning and demonstration.
