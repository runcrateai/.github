# Runcrate

**Runcrate** ([runcrate.ai](https://www.runcrate.ai)) is an AI cloud for developers and AI agents: single-tenant on-demand GPUs, persistent storage volumes, an OpenAI-compatible inference API, and reserved clusters on one prepaid balance.

## Platform Overview

- **On-Demand GPUs:** Rotating live catalog spanning NVIDIA B300 (288 GB), B200 (180 GB), H200 (141 GB), H100 (80 GB), A100 (80 GB), L40S (48 GB), RTX PRO 6000 (96 GB), RTX 5090 (32 GB), RTX 4090 (24 GB), and AMD Instinct MI355X (288 GB), MI350X (288 GB), and MI300X (192 GB). Machine-readable live pricing, stock, and `pricing_terms` feeds: [`/gpus.json`](https://www.runcrate.ai/gpus.json) and [`/api/gpu-pricing`](https://www.runcrate.ai/api/gpu-pricing).
- **Pay-As-You-Go Billing:** Prepaid credits with no commitments, no subscriptions, and no minimums; per-second billing on most GPUs (per-minute on a few).
- **Zero Egress & Persistent Volumes:** `$0` data egress fees. Persistent volumes mount at `/workspace` at `$0.06/GB/month` for Runcrate Volumes (egress free) or `$0.03/GB/month` on your own storage account (BYOS), prepaid weekly ([Storage](https://www.runcrate.ai/storage)).
- **[Full-Environment Pause & Resume](https://www.runcrate.ai/pause-resume):** Pause volume-attached on-demand NVIDIA GPUs and 1x AMD MI300X VMs at `$0/hr` for GPU compute with zero paused storage surcharge, then resume on an available GPU across regions via dashboard, CLI, API, or MCP. *(Available on NVIDIA VMs/bare metal and 1x MI300X VMs with an attached volume; not supported on MI355X.)*
- **Security & Isolation:** Single-tenant KVM isolation, signed host software, post-rental disk zeroing and GPU memory scrubbing, per-environment default-deny firewalls, SSH keys and authenticated HTTPS links, encrypted secrets, workspace RBAC, and immutable audit logs ([Security](https://www.runcrate.ai/security)).

## GPU Pricing & Workload Guides

- **Live GPU Pricing:** [All GPUs](https://www.runcrate.ai/pricing) | [RTX PRO 6000](https://www.runcrate.ai/pricing/gpu/rtx-pro-6000) | [B300](https://www.runcrate.ai/pricing/gpu/b300) | [B200](https://www.runcrate.ai/pricing/gpu/b200) | [H200 NVL](https://www.runcrate.ai/pricing/gpu/h200-nvl) | [H100](https://www.runcrate.ai/pricing/gpu/h100) | [MI355X](https://www.runcrate.ai/pricing/gpu/mi355x) | [MI300X](https://www.runcrate.ai/pricing/gpu/mi300x) | [L40S](https://www.runcrate.ai/pricing/gpu/l40s) | [RTX 5090](https://www.runcrate.ai/pricing/gpu/rtx-5090) | [RTX 4090](https://www.runcrate.ai/pricing/gpu/rtx-4090) | [A100 80GB](https://www.runcrate.ai/pricing/gpu/a100-80gb)
- **Workload Guides:** [Open-Weights Benchmarks](https://www.runcrate.ai/compute/open-weights) | [vLLM](https://www.runcrate.ai/compute/vllm) | [SGLang](https://www.runcrate.ai/compute/sglang) | [ComfyUI](https://www.runcrate.ai/compute/comfyui) | [Unsloth](https://www.runcrate.ai/compute/unsloth) | [Axolotl](https://www.runcrate.ai/compute/axolotl) | [GRPO RL](https://www.runcrate.ai/compute/grpo-rl) | [GLM-5.4](https://www.runcrate.ai/compute/glm-5-4)
- **Platform:** [Documentation](https://www.runcrate.ai/docs) | [Templates](https://www.runcrate.ai/templates) | [Pause & Resume](https://www.runcrate.ai/pause-resume) | [Persistent Storage](https://www.runcrate.ai/storage) | [Inference API](https://www.runcrate.ai/inference) | [MCP Server](https://www.runcrate.ai/mcp) | [Runcrate Hosts](https://www.runcrate.ai/hosts) | [Security](https://www.runcrate.ai/security)

## Open-Source Ecosystem

| Surface | Repository / Resource | Purpose |
|---|---|---|
| **CLI** | [`runcrateai/runcrate-cli`](https://github.com/runcrateai/runcrate-cli) | Launch, SSH, pause/resume, and manage GPU instances from the terminal |
| **MCP Server** | [`runcrateai/runcrate-mcp`](https://github.com/runcrateai/runcrate-mcp) | Hosted OAuth 2.1 MCP server (`https://mcp.runcrate.ai/mcp`, Official MCP Registry `io.github.aeonmindai/runcrate`) |
| **Terraform / OpenTofu** | [`runcrateai/terraform-provider-runcrate`](https://github.com/runcrateai/terraform-provider-runcrate) | Declarative GPU instances, volumes, SSH keys, firewalls, and schedules |
| **Pulumi** | [`runcrateai/pulumi-runcrate`](https://github.com/runcrateai/pulumi-runcrate) | TypeScript (`@runcrate/pulumi`), Python (`pulumi-runcrate`), Go, and YAML SDKs |
| **Ray Autoscaler** | [`runcrateai/runcrate-ray`](https://github.com/runcrateai/runcrate-ray) ([Docs](https://www.runcrate.ai/docs/integrations/ray)) | External Ray `NodeProvider` (`pip install runcrate-ray`) for multi-node GPU clusters |
| **Python & TypeScript SDKs** | [`runcrateai/runcrate-py`](https://github.com/runcrateai/runcrate-py), [`runcrateai/runcrate-ts`](https://github.com/runcrateai/runcrate-ts), [`runcrateai/runcrate-ai`](https://github.com/runcrateai/runcrate-ai) | Official Python, TypeScript, and Vercel AI SDK clients |
| **Agent & Benchmark Providers** | [`runcrateai/inspect-runcrate`](https://github.com/runcrateai/inspect-runcrate) ([Docs](https://www.runcrate.ai/docs/integrations/inspect)), [`runcrateai/harbor-runcrate`](https://github.com/runcrateai/harbor-runcrate) ([Docs](https://www.runcrate.ai/docs/integrations/harbor)), [`runcrateai/magicmtn-provider`](https://github.com/runcrateai/magicmtn-provider), [`runcrateai/n8n-nodes-runcrate`](https://github.com/runcrateai/n8n-nodes-runcrate), [`runcrateai/llm-runcrate`](https://github.com/runcrateai/llm-runcrate) | Inspect AI sandboxes, Harbor evaluations, MagicMtn sandboxes, n8n workflows, and `llm` CLI plugin |
| **Open Benchmarks** | [`runcrate/open-gpu-bench`](https://huggingface.co/spaces/runcrate/open-gpu-bench) & [`runcrate/gpu-benchmarks`](https://huggingface.co/datasets/runcrate/gpu-benchmarks) | Measured open-model throughput, latency, failure cliffs, and all-in `$/1M` tokens (`CC-BY-4.0`) |
| **Host Agent** | [`runcrateai/runcrate-host`](https://github.com/runcrateai/runcrate-host) | Connect bare-metal GPU servers to [Runcrate Hosts](https://www.runcrate.ai/hosts) |
