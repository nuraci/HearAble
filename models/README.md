# The model goes here

HearAble needs one GGUF, which is not in this repository because it is 707 MB
and not ours to redistribute.

```
nemotron-3.5-asr-streaming-0.6b.q8_0.gguf
741548352 bytes
sha256  a5c435f294eea8f88ce68dd27b8c3bfea7f777cb2fbba04fcd30eaa555f429ae
```

Download it from NVIDIA's own repository on Hugging Face: [model card](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b) · [the exact file, at revision `1c8deae`](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b/blob/1c8deaecc64b91f034d73e08dd8b64625eb3395d/nemotron-3.5-asr-streaming-0.6b.q8_0.gguf) · [direct download, 707 MB](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b/resolve/1c8deaecc64b91f034d73e08dd8b64625eb3395d/nemotron-3.5-asr-streaming-0.6b.q8_0.gguf).

The revision in those links matters: the file of the same name on that
repository's `main` branch is a later conversion by NVIDIA, 742090464 bytes,
with a different checksum.

Use of the model is governed by the licence on its model card.

Put it in this directory, or symlink it here. Check the size and the checksum
before building anything: a truncated copy fails much later and much less
clearly than it should.

Any streaming ASR model with a cache-aware encoder will slot into the same
pipeline; this is the one every measurement in `docs/` and `benchmark/` was
taken with, so changing it invalidates the numbers rather than improving them.
