# OpenAI TTS Synthetic Voice Block for Edge Impulse

An Edge Impulse custom synthetic data block that generates keyword voice samples with OpenAI text-to-speech (TTS) and uploads them to your project. In Studio it appears as **TTS Synthetic Voice Generator**. Use it to build keyword spotting models for any word or phrase without recording each sample yourself.

Custom synthetic data blocks require the Edge Impulse Enterprise plan. They run without input files: Studio passes parameters and environment variables to the container, and the container uploads what it generates through the Ingestion API.

[transform.py](transform.py) calls the OpenAI speech API once per sample, picking a random voice (unless you choose one) and a random speed from your list. It pads each WAV file with silence to the minimum length, then uploads it to Edge Impulse.

## Requirements

- [Edge Impulse CLI](https://docs.edgeimpulse.com/tools/clis/edge-impulse-cli/installation)
- An [OpenAI API key](https://platform.openai.com/api-keys)
- An Edge Impulse project API key, from **Dashboard > Keys**

Check the CLI is installed:

```bash
edge-impulse-blocks --version
```

## Parameters

[parameters.json](parameters.json) defines the fields Studio shows for this block:

| Studio field | Passed as | Default |
| --- | --- | --- |
| OpenAI API Key | `OPENAI_API_KEY` environment variable | none |
| Phrase | `--phrase` | `Edge Impulse` |
| Label | `--label` | `edge_impulse` |
| Number of samples | `--samples` | `3` |
| Voice | `--voice` (`random`, `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`) | `random` |
| Model | `--model` (`tts-1`, `tts-1-hd`) | `tts-1` |
| Speed | `--speed` (comma-separated list, each between `0.25` and `4.0`) | `0.6, 0.7, 0.8, 0.9, 1, 1.1, 1.2` |
| Minimum length (seconds) | `--min-length` | `1` |
| Upload to category | `--upload-category` (`split`, `training`, `testing`) | `split` |

Studio also passes `--synthetic-data-job-id`. The block sends it as the `x-synthetic-data-job-id` header on every upload, which is what makes samples preview on the **Synthetic data** tab. If you build your own synthetic data block, parse this argument and send the header the same way.

Each sample is uploaded with `generated_by`, `phrase`, `voice`, and `speed` metadata.

## Generate Data in Studio

1. In an Enterprise project, open **Data acquisition > Synthetic data**.
2. Select **TTS Synthetic Voice Generator**.
3. Enter your OpenAI API key, the phrase, and the label, then adjust the other parameters if needed.
4. Click **Generate data**. The new samples preview on the right, so you can listen to them before generating a larger batch.

To build a keyword spotting dataset, run the block once per keyword, each with its own label. You still need `noise` and `unknown` classes, which this block doesn't generate.

## Test Locally

Synthetic data blocks don't work with `edge-impulse-blocks runner`, so build and run the container directly with [Docker Desktop](https://www.docker.com/products/docker-desktop/). Set `OPENAI_API_KEY` and `EI_PROJECT_API_KEY` in your shell first. `-e NAME` with no value passes each key through without writing it into the command.

When you run the script outside Studio, every parameter except `--synthetic-data-job-id` is required. The script also exits if `EI_PROJECT_API_KEY` isn't set, even when you skip the upload.

```bash
docker build -t tts-synthetic-voice .
```

Generate one sample without uploading it. It is saved to `output/`, which the script clears at the start of each run:

```bash
docker run --rm \
  -e OPENAI_API_KEY \
  -e EI_PROJECT_API_KEY \
  -v "$PWD/output:/app/output" \
  tts-synthetic-voice \
  --phrase 'Edge Impulse' \
  --label edge_impulse \
  --samples 1 \
  --voice random \
  --model tts-1 \
  --speed '0.8, 1, 1.2' \
  --min-length 1 \
  --upload-category training \
  --skip-upload true
```

Generate three samples and upload them to your project:

```bash
docker run --rm \
  -e OPENAI_API_KEY \
  -e EI_PROJECT_API_KEY \
  tts-synthetic-voice \
  --synthetic-data-job-id 123456789 \
  --phrase 'Edge Impulse' \
  --label edge_impulse \
  --samples 3 \
  --voice random \
  --model tts-1 \
  --speed '0.8, 1, 1.2' \
  --min-length 1 \
  --upload-category split
```

The job ID here is a placeholder, so check the samples in **Data acquisition** rather than the Synthetic data tab.

## Publish

You can modify this repository and push it to your organization as your own synthetic data block.

`.ei-block-config` is gitignored. On a fresh clone, run `edge-impulse-blocks init` first and choose the synthetic data block type. Then push:

```bash
edge-impulse-blocks push
```

In an Enterprise project, open **Data acquisition > Synthetic data**, pick your block, and generate a small batch to check the previews and labels.

## Further Reading

- [Custom synthetic data blocks](https://docs.edgeimpulse.com/studio/organizations/custom-blocks/custom-synthetic-data-blocks)
- [parameters.json reference](https://docs.edgeimpulse.com/tools/specifications/files/parameters-json)
- [Ingestion API](https://docs.edgeimpulse.com/apis/ingestion)
- [OpenAI text-to-speech](https://platform.openai.com/docs/guides/text-to-speech)
