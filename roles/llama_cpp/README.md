# Ansible Role: llama_cpp

An Ansible Role that runs the [llama.cpp](https://github.com/ggml-org/llama.cpp) server in router mode behind nginx, with prebuilt release builds, model presets, API keys and an IP allowlist.

## Role Variables

Available variables can be found in [defaults/main.yml](defaults/main.yml)

## Example Playbook

```yaml
    - hosts: all

      vars:
        llama_cpp_variant: cuda-12.8
        llama_cpp_api_keys:
          - name: redmine
            key: '{{ vault_llama_cpp_redmine_key }}'
        llama_cpp_allowed_sources:
          - 192.0.2.10
        llama_cpp_models:
          - name: qwen3-reranker-0.6b
            file: qwen3-reranker-0.6b-q8_0.gguf
            url: https://huggingface.co/ggml-org/Qwen3-Reranker-0.6B-Q8_0-GGUF/resolve/main/qwen3-reranker-0.6b-q8_0.gguf
            sha256: 22c9979ce4fbcdc5acdc310c6641c32797eff1aa980b8f7a2db8a8ea23429a48
            settings:
              reranking: true

      roles:
        - alphanodes.setup.nvidia_driver
        - alphanodes.setup.llama_cpp
```

## Models without download

A model without `url` (e.g. a GGUF converted by hand) has to be copied to `llama_cpp_models_dir` before the rollout. The role only checks its sha256 and stops with a hint if the file is missing or differs.

## Embedding models

Set `kv-unified: true` for an embedding model with `parallel` above 1. Without it, concurrent and batched requests can get other vectors than a single request of the same text, without any error: the index and the search queries of the clients then no longer match. The Zabbix template below detects this, so watch it after every update of `llama_cpp_version`.

## GPU memory

The router starts one process per loaded model. Their memory adds up on the GPU, so set `ctx-size` per model and load rarely used models on demand (`load-on-startup: false`, `sleep-idle-seconds`). Clients see a short gap while the service restarts after a change of models, presets, keys or the release.

## Model processes without API key

The router starts one `llama-server` per loaded model on a random port of `127.0.0.1` and strips the API key from it (upstream behaviour). Clients outside the host only reach the router through nginx, but every local process can use a model process without a key. Run the role on hosts where all local services are trusted.

## Zabbix

`files/zabbix/template_app_llama_cpp_http.yaml` checks the server from the Zabbix server through nginx, like a client: all models loaded, embeddings neither empty nor different between a single and a batch request. Add a key for the Zabbix server to `llama_cpp_api_keys` and its address to `llama_cpp_allowed_sources`, then set the macros described in the template on the host, the key as secret macro. For GPU values use `zabbix_agent_with_nvidia_gpu` of the zabbix_agent role.
