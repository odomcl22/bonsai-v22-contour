# Bonsai V22 Contour

An experimental, training-free modification of Ternary Bonsai 2.5 27B by Prism ML. The downloadable language model uses Prism PTQ1_0 GGUF. [Download the release](https://github.com/odomcl22/bonsai-v22-contour/releases/tag/v22.0.0-test.1) · [Upstream model card](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)

## Run locally

Download all four numbered GGUF shards into the same folder as `test-text.sh`. Download `SHA256SUMS` and the image projector as well to verify the complete release. Use the Prism build of llama.cpp with PTQ1_0 and Hadamard support. [Pinned runtime and downloads](https://github.com/PrismML-Eng/llama.cpp/releases/tag/prism-b12368-cefef7c)

```sh
shasum -a 256 -c SHA256SUMS
PRISM_BIN=/path/to/llama-completion bash test-text.sh
```

The smoke test asks for 2 + 3 and expects 5. Pass `Bonsai-V22-Contour-PTQ1_0-00001-of-00004.gguf` to the runtime. It opens the other three shards automatically. For images, use Prism's multimodal client with `--mmproj Bonsai-2.5-V11-mmproj-Q4_1.gguf`.

## Weight changes

Starting from V21 Compass, activation measurements guided changes to 95,316 existing scale headers in the feed-forward down projections of layers 61 and 62. Swaps within two output rows changed 112 ternary entries associated with the Python keyword `def` and the Markdown fence. All 848 other tensors are byte-identical to V21.

The compact research checkpoint contains 26,266,852,864 parameters in 64 layers and occupies 5,450,437,280 bytes. The export expands the scale codes and pads the narrower feed-forward matrices with zeros for the published Prism runtime. Its single-file equivalent occupies 5,946,820,960 bytes. The optional projector is a separate download. [Checkpoint identity](build.json) · [Weight audit](audit.json) · [Conversion script](export_v22.py)

## Evaluation

On 32 fresh local problems, Contour and Compass both scored 7/10 on coding, 4/11 on reasoning and 7/11 on instruction following. Original Bonsai scored 7/10, 4/11 and 4/11. Contour tied Compass on every pass/fail decision.

A separate follow-up used eight new function specifications under two known instruction templates. When plain Python was requested, Contour passed 8/8 and Compass and original Bonsai each passed 0/8 because they added Markdown fences. With fences requested, all three passed 8/8. Passing required correct format and outputs on 225 bounded input pairs per function. This is evidence for a narrow improvement in following a code delivery instruction. The broader 15% target remains unmet.

These scores were measured on the compact research checkpoints. The GGUF distribution uses the expanded representation for portability.

## Attribution

Created using Bonsai by Prism ML. This repository distributes a community modification under the included [Apache 2.0 license](LICENSE) and [upstream notice](NOTICE.txt).
