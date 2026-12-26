# Awesome Basalt [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A community directory for [Basalt](https://github.com/jesdga95/basalt), the local inference engine. Find a launcher, tune a model pack, or connect a coding agent to a running server.

## Contents

- [Desktop & terminal](#desktop--terminal)
- [Tuning](#tuning)
- [Coding agents](#coding-agents)
- [Client setup](#client-setup)

## Desktop & terminal

- [Basalt Desktop](https://github.com/jesdga95/basalt-desktop) - Install and configure Basalt, then chat with a local or remote engine from macOS, Windows or Linux.
- [Basalt Launcher](https://github.com/cdsama/BasaltLauncher) - Manage engine releases, download models and test launch settings on Windows.
- [bexe](https://github.com/PierpaoloPernici/bexe) - Start and monitor Basalt servers from a terminal on Linux or Windows.
- [BibuLM](https://github.com/Capybaraclette/BibuLM) - Run and benchmark Basalt alongside other engines, including llama.cpp and vLLM, in one desktop app.

## Tuning

- [Basalt Forge](https://github.com/giveen/Basalt.Forge) - Estimate a profile for your hardware or benchmark several configurations for the same pack on Linux or Windows.
- [GPU planning guide](https://github.com/jesdga95/basalt/blob/main/docs/configuration/gpus.md) - Check what fits with `--gpu-plan` before loading weights. Use the same GPU order, context and KV format you intend to serve.
- [Community runs](https://github.com/jesdga95/basalt/tree/main/docs/community/runs) - Compare published results. Match the pack, quantization and engine version before comparing throughput.

## Coding agents

Two projects use the name **pi-basalt**. Check the owner before installing.

- [PierpaoloPernici/pi-basalt](https://github.com/PierpaoloPernici/pi-basalt) - Discovers models across one or more local or remote Basalt servers and keeps Pi's model list up to date.
- [aimenux/pi-basalt](https://github.com/aimenux/pi-basalt) - Keeps a single model alias in Pi or Oh My Pi in sync when the serving model changes, including its context and image support.
- [pi-gpu-handoff](https://github.com/bilbo290/pi-gpu-handoff) - Lets a Pi session release Basalt's GPU for ComfyUI or another job on single-GPU Linux machines. It can unload the model; avoid shared servers.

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

## Contributing

See [contributing.md](contributing.md) for the full contribution guidelines.

Open a **Suggest a Basalt tool** issue or send a PR adding one entry in the appropriate section. Include the canonical project link, supported platforms and a public example showing how it works with Basalt. Mention any affiliation. For client recipes, give the tested versions, discovery steps and what worked. Leave out keys, private URLs and raw logs.

Listings describe the linked projects' documentation, not a security review or an endorsement by Basalt. Report broken links and changed names here; report tool bugs to their own maintainers.

This work is released under [Creative Commons Zero v1.0 Universal](LICENSE).
