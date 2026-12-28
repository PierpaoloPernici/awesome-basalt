# Awesome Basalt [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
  <a href="https://basaltllm.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jesdga95/basalt/main/assets/basalt-lockup-dark.png">
      <img src="https://raw.githubusercontent.com/jesdga95/basalt/main/assets/basalt-lockup-light.png" alt="Basalt" width="360">
    </picture>
  </a>
</p>

Tools, tuning guides, and client integrations for [Basalt](https://github.com/jesdga95/basalt), a local inference engine optimized for NVIDIA Blackwell. Find a launcher, tune a model pack, or connect a coding agent to a running server.

Entries marked **Official** are maintained by the Basalt project.

## Contents

- [Desktop & terminal](#desktop--terminal)
- [Tuning](#tuning)
- [Coding agents](#coding-agents)
- [Client setup](#client-setup)
- [Other GPUs](#other-gpus)

## Desktop & terminal

- [Basalt Desktop](https://github.com/jesdga95/basalt-desktop) - **Official.** Install and configure Basalt, then chat with a local or remote engine from macOS, Windows or Linux.

Two projects use the name **Basalt Launcher**. Check the owner before installing.

- [cdsama/BasaltLauncher](https://github.com/cdsama/BasaltLauncher) - Windows launcher with a Chinese, English or Japanese UI for engine releases, Hugging Face model downloads and conversion, launch profiles and model tests.
- [Hjialiang/basalt-launcher](https://github.com/Hjialiang/basalt-launcher) - Single-file Windows launcher for engine versions, models, launch parameters, hardware metrics and LAN access.
- [Basalt Control Panel](https://github.com/Autoramurp/basalt-control-panel) - Windows launcher and control panel with hardware-aware tuning, benchmarks, model management and live monitoring.
- [bexe](https://github.com/PierpaoloPernici/bexe) - Start and monitor Basalt servers from a terminal on Linux or Windows.
- [BibuLM](https://github.com/Capybaraclette/BibuLM) - Run and benchmark Basalt alongside other engines, including llama.cpp and vLLM, in one desktop app for Windows, Linux or macOS on Apple silicon.

## Tuning

- [Basalt Forge](https://github.com/giveen/Basalt.Forge) - Estimate a profile for your hardware or benchmark several configurations for the same pack on Linux or Windows.
- [GPU planning guide](https://github.com/jesdga95/basalt/blob/main/docs/configuration/gpus.md) - **Official.** Check what fits with `--gpu-plan` before loading weights. Use the same GPU order, context and KV format you intend to serve.
- [Qwen4-35B-A3B NVFP4 recipes](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) - Benchmarked recipes and pinned engine builds for running Qwen4-35B-A3B NVFP4 on Blackwell GPUs from 16 GB cards to a DGX Spark.
- [Qwen4 language fix](https://github.com/yi-sudo/qwen4-langfix-basalt) - Patch for Basalt v0.7.0 that reduces cross-language token leakage in Qwen4-35B-A3B answers, with measured leak and accuracy results.
- [DGX Spark Qwen4 recipe](https://github.com/Blackwellboy/qwen4-be-spark) - Benchmarked single-DGX Spark setup for Qwen4-35B-A3B with Basalt patches, a DFlash2 drafter pack and tuning notes.
- [Community runs](https://basaltllm.com/community/) - **Official.** Compare benchmark runs from other users and submit your own with `basalt-bench --community`.

## Coding agents

Two projects use the name **pi-basalt**. Check the owner before installing.

- [PierpaoloPernici/pi-basalt](https://github.com/PierpaoloPernici/pi-basalt) - Discovers models across one or more local or remote Basalt servers and keeps Pi's model list up to date.
- [aimenux/pi-basalt](https://github.com/aimenux/pi-basalt) - Keeps a single model alias in Pi or Oh My Pi in sync when the serving model changes, including its context and image support.
- [pi-gpu-handoff](https://github.com/bilbo290/pi-gpu-handoff) - Lets a Pi session release Basalt's GPU for ComfyUI or another job on single-GPU Linux machines. It can unload the model; avoid shared servers.
- [llama-sync](https://github.com/mattzink/llama-sync) - OpenCode V2 plugin that keeps a live Basalt model inventory with limits, capabilities and reasoning variants, without editing opencode.jsonc.
- [opencode-basalt](https://github.com/indicozy/opencode-basalt) - OpenCode V2 plugin for Linux and Windows that finds a running Basalt server and adds its models, with context limits, thinking levels and image support. Requires OpenCode 2.2.6 or newer.

## Client setup

For a Basalt server on the same machine, check the model list first. Substitute your server's port if needed.

```sh
curl -fsS http://127.0.0.1:8080/v1/models
```

For OpenAI-compatible chat clients, use `http://127.0.0.1:8080/v1` as the base URL and an exact `data[].id` from the response. For authenticated servers, use the client's secret store. Don't put keys in a shared config. Check the [Basalt API reference](https://github.com/jesdga95/basalt/blob/main/docs/api.md) or your server's `/docs` for supported routes.

### OpenCode: discover models automatically

Merge the `providers.basalt` entry from [the example config](examples/opencode.json) into your `opencode.json` or `opencode.jsonc`. Keep other providers and your default model. Adjust `settings.baseURL` to match the URL you checked above. In OpenCode, use `/models` to select a model under Basalt.

This uses [OpenCode's gateway discovery](https://opencode.ai/docs/providers/#gateway-model-discovery), not a plugin. It discovers **IDs**. Check the served context, tool calling and vision separately; discovery alone doesn't verify them.

### Moving a client from LM Studio or vLLM

[LM Studio](https://lmstudio.ai/docs/developer/openai-compat) and [vLLM](https://docs.vllm.ai/en/latest/serving/online_serving/) also provide OpenAI-compatible servers. Add Basalt as a separate connection **in the client**, using its own URL, credentials and model ID. Test a short chat before enabling tools. This does not make either engine a Basalt model loader or imply a native integration.

## Other GPUs

- [Basalt Ada](https://github.com/ilfarpro/basalt-ada) - Fork adding NVIDIA Ada Lovelace support (RTX 40 series) on Linux and Windows; experimental, requires a source build and currently limited to Qwen3.8 Flash Next.
- [Basalt Ampere Next](https://github.com/Nevern1y/Basalt-Ampere-Next) - Independent fork for NVIDIA Ampere GPUs (RTX 30 series) on Windows and Linux; Qwen4 and Inkling 2 are verified locally, other models are experimental.
- [basalt-3060-12gb](https://github.com/ildargiv/basalt-3060-12gb) - Turnkey fork and Qwen4-35B-A3B pack for a single RTX 3060 12 GB on Windows and Linux; self-built binaries are slower than official releases.
- [Caldera](https://github.com/yassinsolim/caldera) - Independent AMD Radeon port of Basalt for supported RDNA 2 to RDNA 4 GPUs using native ROCm/HIP on Linux and Windows.

## Contributing

See [contributing.md](contributing.md) for the full contribution guidelines.

Open a **Suggest a Basalt tool** issue or send a PR adding one entry in the appropriate section. Include the canonical project link, supported platforms and a public example showing how it works with Basalt. Mention any affiliation. For client recipes, give the tested versions, discovery steps and what worked. Leave out keys, private URLs and raw logs.

Listings describe the linked projects' documentation, not a security review or an endorsement by Basalt. Report broken links and changed names here; report tool bugs to their own maintainers.
