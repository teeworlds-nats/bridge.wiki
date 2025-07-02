# Running NATS with JetStream in Kubernetes using Helm

## Prerequisites

- Kubernetes cluster
- Helm installed

## 1. Install NATS with JetStream and NACK

```bash
# Add NATS Helm repository
helm repo add nats https://nats-io.github.io/k8s/helm/charts/
helm repo update

# Install NATS with JetStream enabled
helm upgrade --install nats nats/nats \
  --set config.jetstream.enabled=true \
  --set config.jetstream.memoryStore.enabled=true \
  --set config.cluster.enabled=true --wait \
  --set config.jetstream.fileStore.pvc.enabled=false \
  --namespace=nats --create-namespace

# Install NACK (NATS Controller for Kubernetes)
helm upgrade --install nack nats/nack \
  --set jetstream.nats.url=nats://nats:4222 --wait \
  --namespace=nats --create-namespace
```

## 2. Create Stream Definition

```yaml
apiVersion: jetstream.nats.io/v1beta2
kind: Stream
metadata:
  name: tw
spec:
  name: tw
  subjects: [ "tw.>" ]
  storage: memory
  maxBytes: 1GB
  maxAge: 24h
  discard: old
```

## 3. Deploy Bridge Components

### Create Namespace

```bash
kubectl create namespace bridge
```

### Bridge ECON Configuration (bridge-econ.yaml)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: econ
  namespace: bridge
type: Opaque
stringData:
  config.yaml: |
    nats:
      server:
        - nats://nats.nats:4222
    econ:
      host: 127.0.0.1:8303
      password: econ_password # Replace with actual Econ password
      first_commands:
        - "say [SYSTEM] ECON Bridge connected!"
      tasks:
        - command: 
            - "bans_save bans"
          delay: 300
          # attempt to send a message to the server to re-establish the connection if it fails to send it
        - command: 
            - ""
          delay: 5

    args:
      server_name: ddnet
      message_thread_id: 0
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: econ
  namespace: bridge
  labels:
    type: econ
spec:
  replicas: 1
  selector:
    matchLabels:
      type: econ
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        type: econ
    spec:
      containers:
        - name: econ
          image: <IMAGE_HERE>
          command:
            - /tw/bridge
            - econ
          volumeMounts:
            - name: config
              mountPath: /tw/config.yaml
              subPath: config.yaml
      volumes:
        - name: config
          secret:
            secretName: econ
```

### Bridge Handler Configuration (bridge-handler.yaml)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: handler
  namespace: bridge
type: Opaque
stringData:
  config.yaml: |
    nats:
      server:
        - nats://nats.nats:4222
    paths:
      - from: tw.econ.read.*
        regex:
          - "^(\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}) (I|E) ([a-z]+): (.*)"
        to:
          - tw.DDnet.{{2}}.{{3}}  # {{0}} - Original full message text
        args:
          message_text: "{{3}}"    # {{0}} - Corresponds to paths[?].to's {{1}}
          message_regex: "^\\d+:-?\\d+:([^:]+: .+)$"
          not_starts_with: "***"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: handler
  namespace: bridge
  labels:
    type: handler
spec:
  replicas: 1
  selector:
    matchLabels:
      type: handler
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        type: handler
    spec:
      containers:
        - name: handler
          image: <IMAGE_HERE>
          command:
            - /tw/bridge
            - handler
          volumeMounts:
            - name: config
              mountPath: /tw/config.yaml
              subPath: config.yaml
      volumes:
        - name: config
          secret:
            secretName: handler
```

## 4. Apply Configurations

```bash
kubectl apply -f bridge-econ.yaml
kubectl apply -f bridge-handler.yaml
```

