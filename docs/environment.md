# Environment and Reproduction Notes

## Process separation

| Process | Responsibility | Recorded Python environment |
|---|---|---|
| OpenPI policy server | Load π0.5 checkpoint and serve inference over WebSocket | Python 3.11 |
| LIBERO client | Run MuJoCo/Robosuite, render observations and execute policy actions | Python 3.8 |

Keep them in separate terminals or persistent sessions. Do not start two servers on the same port.

## Policy server template

From the OpenPI checkout:

```bash
python scripts/serve_policy.py \
  --env LIBERO \
  --port 8000 \
  policy:checkpoint \
  --policy.config <POLICY_CONFIG> \
  --policy.dir <CHECKPOINT_ROOT>
```

Use the Base-compatible configuration/checkpoint root for Base and pi05_libero_lora plus the selected fine-tuned checkpoint root for Fine-tuned. The policy directory is the checkpoint root, not the inner params directory; required normalization assets must be present at the expected asset path.

## LIBERO client template (EGL)

The evaluation client uses Tyro arguments prefixed with --args.:

```bash
MUJOCO_GL=egl \
PYOPENGL_PLATFORM=egl \
CUDA_VISIBLE_DEVICES="" \
MUJOCO_EGL_DEVICE_ID=<EGL_DEVICE_INDEX> \
PYTHONPATH="third_party/libero" \
python examples/libero/main.py \
  --args.host 127.0.0.1 \
  --args.port 8000 \
  --args.task-suite-name libero_spatial \
  --args.num-trials-per-task 5 \
  --args.run-name <UNIQUE_RUN_NAME> \
  --args.seed 7
```

Use an EGL device index verified on the current host. It is **not necessarily the same as the CUDA/NVIDIA GPU index**. Query the EGL device's DRM render-node path and map it to the host PCI bus ID first.

## OSMesa fallback

```bash
MUJOCO_GL=osmesa \
PYOPENGL_PLATFORM=osmesa \
CUDA_VISIBLE_DEVICES="" \
PYTHONPATH="third_party/libero" \
python examples/libero/main.py \
  --args.host 127.0.0.1 \
  --args.port 8000 \
  --args.task-suite-name libero_spatial \
  --args.num-trials-per-task 5 \
  --args.run-name <UNIQUE_RUN_NAME> \
  --args.seed 7
```

OSMesa uses CPU software rendering and may be slower than hardware-accelerated EGL.

## EGL troubleshooting

1. Confirm the NVIDIA EGL vendor JSON and libraries.
2. Check dependencies of libEGL_nvidia.so.0.
3. Query EGL devices and use eglQueryDeviceStringEXT to identify DRM paths where supported.
4. Map the DRM node to physical GPU through PCI bus IDs.
5. Confirm permission to access the selected DRM node.
6. Test a minimal EGL context before starting a LIBERO episode.
7. Test both Scene and Wrist camera rendering.

Do not grant broad access to every /dev/dri node when one render device is sufficient. Follow the compute lab's policy. Device ACLs may be reset when device nodes are recreated or the host reboots.

## Versions in the recorded setup

The client setup used Python 3.8.20, PyTorch 1.11.0+cu113, MuJoCo 3.2.3 and Robosuite 1.4.1. The server used a separate Python 3.11 environment. These are records of this setup, not a guarantee that all other versions are interchangeable.

## Do not publish

Never commit SSH hostnames, private IPs, credentials, tokens, private keys, .env files, full checkpoints, large model caches, raw private datasets or unreviewed third-party code.