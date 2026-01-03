\# Kubernetes Deployment Strategies



\## Overview

This repo demonstrates two common Kubernetes deployment strategies used to achieve zero-downtime releases:

\- Rolling Updates

\- Blue/Green Deployments



---



\## 1) Rolling Update

\*\*Location:\*\* `manifests/rolling-update/`



\### What it shows

\- RollingUpdate strategy with `maxSurge` and `maxUnavailable`

\- Readiness and liveness probes for safer deployments

\- Supports rollout history and rollback



---



\## 2) Blue/Green Deployment

\*\*Location:\*\* `manifests/blue-green/`



\### What it shows

\- Two deployments: `blue` and `green`

\- One service routes traffic based on labels

\- Instant cutover and rollback by changing the Service selector



\### How traffic switch works

In `manifests/blue-green/service.yaml`, change:

```yaml

version: green



