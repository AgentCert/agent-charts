# k8s-agent chart

This is a Helm **template** for a Kubernetes fault detection and remediation agent.
Its default container image is `nginx:latest`, so it will not run an agent until you
provide your own image and compatible configuration.

From the `agent-charts` directory, install it with:

```bash
helm upgrade --install k8s-agent ./charts/k8s-agent \
  --namespace k8s-agent --create-namespace \
  --set agent.containerImage.repository=<your-agent-image>
```

The chart currently renders both a `Deployment` and a `CronJob` (scheduled every
five minutes by default). `agent.mode` only sets an environment variable; it does
not disable either workload. Review both templates before using the chart in a
long-running experiment.

The chart's defaults, including the LiteLLM URL, master key placeholder, and
ChaosCenter endpoint, are in [`values.yaml`](values.yaml). Override them for your
cluster. See the [agent-charts guide](../../README.md) for installer-image usage.
