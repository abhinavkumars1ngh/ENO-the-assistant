# eno_core

Inference-free Dart device-v1 models, binary framing and a dedicated TLS-pinned
client. No global HTTP overrides. Sealed message envelopes validate against the
Pydantic-generated schema; payload JSON is deeply immutable.

Run `dart pub get --offline`, `dart test --reporter expanded`, and `dart analyze`.
Tests read the same `../../docs/fixtures/device-v1` files as Python. Regenerate
schema and fixtures from repository root:

```sh
PYTHONPATH=. ~/mlx/.venv/bin/python scripts/generate_device_contract.py
```

The pin bootstrap comes from a private QR/manual Mac fingerprint, never Bonjour.
The client checks the DER leaf SHA-256 and validity before HTTP/WS credentials.
Pairing tokens are not persistent device-token storage; secure storage belongs
to the mobile app in Phase 2. The JPEG check here is structural; Python also
checks actual JPEG decoding. Tool execution and voice playback are not included.
