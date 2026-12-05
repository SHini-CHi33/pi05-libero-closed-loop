# Environment and Reproduction Notes

## Process separation

The policy server and LIBERO simulator client run in separate Python environments and processes.

| Process | Responsibility | Recorded environment |
|---|---|---|
| OpenPI policy server | Load π0.5 checkpoint and serve inference over WebSocket | Python 3.11 |
| LIBERO client | Run MuJoCo/Robosuite, render observations and execute policy actions | Python 3.8 |

Keep them in separate terminals or persistent sessions. Do not start two servers on the same port.

## Policy server template

From the OpenPI checkout:

~~~bash
unset LD_LIBRARY_PATH CUDA_HOME
export CUDA_VISIBLE_DEVICES=<GPU_INDEX>
export XLA_FLAGS=--xla_gpu_autotune_level=0
export XLA_PYTHON_CLIENT_PREALLOCATE=false

uv run scripts/serve_policy.py \
  --env LIBERO \
  --port 8000 \
  policy:checkpoint \
  --policy.config pi05_libero_lora \
  --policy.dir <CHECKPOINT_ROOT>
~~~

The recorded host required XLA GPU autotune to be disabled to avoid a JAX GPU autotune/GEMM runtime crash. Treat this as a host-specific workaround, not a universal OpenPI requirement. The policy directory is the checkpoint root, not the inner params directory; required normalization assets must be present at the expected asset path.

## LIBERO client template (OSMesa, recorded fallback)

The completed evaluation used CPU software rendering with OSMesa because the host's EGL render-node permissions were not available to the client.

~~~bash
export MUJOCO_GL=osmesa
export PYOPENGL_PLATFORM=osmesa
export CUDA_VISIBLE_DEVICES=""
export PYTHONPATH="third_party/libero"

examples/libero/.venv/bin/python examples/libero/main.py \
  --args.host 127.0.0.1 \
  --args.port 8000 \
  --args.task-suite-name libero_spatial \
  --args.num-trials-per-task 5 \
  --args.resize-size 224 \
  --args.replan-steps 5 \
  --args.num-steps-wait 10 \
  --args.seed 7 \
  --args.run-name <UNIQUE_RUN_NAME> \
  --args.video-out-path <VIDEO_OUTPUT_DIR> \
  --args.results-out-path <RESULTS_OUTPUT_DIR>
~~~

Use a unique run name and output directory for each suite and checkpoint. Verify the installed client CLI with its help output before adapting commands to another revision.

## EGL notes

EGL can provide hardware-accelerated rendering, but a successful EGL device query does not guarantee permission to open its DRM render node. On a shared host:

1. Confirm the NVIDIA EGL vendor JSON and libraries.
2. Query EGL devices and identify their DRM paths where supported.
3. Map the DRM node to the physical GPU through PCI bus IDs.
4. Confirm access permissions for the selected render node.
5. Test a minimal EGL context before starting a LIBERO episode.
6. Test both Scene and Wrist camera rendering.

Do not grant broad access to every /dev/dri node. Follow the compute lab's policy. Device ACLs may be reset when device nodes are recreated or the host reboots.

## Versions in the recorded setup

The client setup used Python 3.8.20, PyTorch 1.11.0+cu113, MuJoCo 3.2.3 and Robosuite 1.4.1. The server used a separate Python 3.11 environment with JAX 0.5.3 / jaxlib 0.5.3 in the recorded setup. These are records of this experiment, not a guarantee that all other versions are interchangeable.

## Do not publish

Never commit SSH hostnames, private IPs, credentials, tokens, private keys, .env files, full checkpoints, large model caches, raw private datasets, full simulator state dumps or unreviewed third-party code.
