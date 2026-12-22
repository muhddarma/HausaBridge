# HausaBridge — Translation Application

## Experimental Hausa–English Neural Machine Translation System

**Researcher:** Darma  
**Project:** HausaBridge  
**Research Programme:** Days 1–30  
**Application Development:** Day 28  
**Primary Model:** NLLB-200 Distilled 600M  
**Adaptation Method:** Low-Rank Adaptation (LoRA)  
**User Interface:** Gradio  
**Application Status:** Experimental Research Prototype  

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Hugging%20Face-Transformers-yellow)
![NLLB](https://img.shields.io/badge/Model-NLLB--200-blue)
![LoRA](https://img.shields.io/badge/Adaptation-LoRA-green)
![Gradio](https://img.shields.io/badge/Interface-Gradio-orange)
![Language](https://img.shields.io/badge/Language-Hausa%20to%20English-darkgreen)
![Status](https://img.shields.io/badge/Status-Research%20Prototype-purple)

---

## 1. Application Overview

The HausaBridge translation application is an experimental artificial intelligence system developed to investigate low-resource Hausa–English neural machine translation.

The application integrates the principal model research conducted throughout the HausaBridge 30-day research programme into an interactive translation interface.

It combines a pretrained multilingual transformer model with a historically trained Low-Rank Adaptation adapter, allowing users to investigate differences between pretrained and adapted translation behaviour.

The application emphasizes:

- Accessible Hausa–English translation experimentation.
- Parameter-efficient model adaptation.
- Historical model restoration.
- Controlled model comparison.
- Input validation.
- Reproducible inference.
- Model artifact integrity.
- Computational performance investigation.
- Transparent research limitations.
- Responsible artificial intelligence development.

HausaBridge is an independent research prototype rather than a commercially deployed or independently validated translation service.

---

## 2. Research Motivation

Hausa is one of the most widely spoken languages in Africa.

However, Hausa remains comparatively underrepresented in many natural language processing resources and multilingual artificial intelligence research environments.

The HausaBridge application was developed to investigate how pretrained multilingual translation models and parameter-efficient adaptation can support Hausa language technologies.

As a native Hausa speaker, the researcher is particularly interested in:

- Language accessibility.
- Cultural meaning preservation.
- Hausa linguistic representation.
- Translation of proverbs and idiomatic expressions.
- Low-resource machine translation.
- Computationally accessible artificial intelligence.
- Responsible African language technology development.

The application represents the practical integration of these research interests.

---

## 3. Application Objectives

The principal application objectives are to:

1. Provide an interactive Hausa–English translation interface.
2. Restore the recorded pretrained NLLB model.
3. Restore the historical HausaBridge LoRA adapter.
4. Verify model and adapter identity.
5. Support pretrained model inference.
6. Support adapted model inference.
7. Enable side-by-side translation comparison.
8. Validate user input.
9. Preserve Hausa-specific orthographic characters.
10. Investigate translation generation time.
11. Handle invalid inputs and execution errors.
12. Investigate same-runtime output repeatability.
13. Preserve historical model weights during inference.
14. Support reproducible research demonstrations.
15. Document application capabilities and limitations.

---

## 4. Application Features

| Feature | Description |
|---|---|
| Hausa text input | Accepts Hausa source-language text |
| English translation | Generates English target-language output |
| Pretrained mode | Uses the original NLLB translation behaviour |
| Adapted mode | Uses the historical Day 12 LoRA adapter |
| Comparison mode | Displays pretrained and adapted translations |
| Input validation | Rejects unsupported or invalid inputs |
| Character limit | Restricts excessively long input |
| Token limit | Protects the configured model input length |
| Unicode handling | Preserves meaningful Hausa characters |
| Generation timing | Records translation generation duration |
| Adapter verification | Checks recorded adapter fingerprints |
| Error handling | Provides understandable execution feedback |
| Request protection | Helps prevent conflicting adapter operations |
| CPU compatibility | Supports inference with sufficient memory |
| GPU compatibility | Supports accelerated inference where available |
| Local interface | Provides an interactive Gradio application |

The actual availability of these features depends on successful restoration of the required model artifacts and compatible software environment.

---

## 5. Relationship to the Research Programme

The application represents the integration of research conducted throughout Days 1–30.

| Research Stage | Application Contribution |
|---|---|
| Days 1–3 | Translation foundations, tokenization and transformer architecture |
| Days 4–9 | Intermediate research and experimental preparation |
| Day 10 | Dataset integrity and leakage prevention |
| Day 11 | Parameter-efficient adaptation preparation |
| Day 12 | Historical controlled LoRA training |
| Days 13–18 | Post-training research and evaluation preparation |
| Day 19 | Exploratory evaluation resource preparation |
| Day 20 | Pretrained baseline evaluation |
| Day 21 | Protected evaluation overlap auditing |
| Day 22 | Historical adapted model evaluation |
| Day 23 | Comparative translation evaluation |
| Day 24 | Semantic robustness analysis |
| Day 25 | Generalization and linguistic screening |
| Day 26 | Statistical uncertainty analysis |
| Day 27 | Computational efficiency benchmarking |
| Day 28 | Functional application development |
| Day 29 | Historical reproducibility audit |
| Day 30 | Final research synthesis and documentation |

The application does not introduce additional model training.

It uses the historical research model and adapter for inference.

---

## 6. Application Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application programming |
| PyTorch | Model inference and tensor computation |
| Hugging Face Transformers | Pretrained transformer implementation |
| NLLB-200 | Multilingual neural machine translation |
| Hugging Face PEFT | Historical adapter restoration |
| LoRA | Parameter-efficient model adaptation |
| SentencePiece | Subword tokenization |
| Tokenizers | Tokenization implementation |
| Accelerate | Model loading and execution support |
| Safetensors | Historical adapter weight serialization |
| Gradio | Interactive application interface |
| Threading | Concurrent request protection |
| Unicode normalization | Text representation consistency |
| SHA-256 | Model artifact integrity verification |
| JSON | Application configuration |
| Google Colab | Research execution environment |
| GitHub | Source code and documentation preservation |

---

## 7. Application Architecture

```mermaid
flowchart TD
    A[User Enters Hausa Text] --> B[Gradio Interface]
    B --> C[Input Validation]
    C --> D{Valid Input?}

    D -->|No| E[Validation Error]
    D -->|Yes| F[Unicode Normalization]
    F --> G[NLLB Tokenizer]
    G --> H[Model Selection]

    H --> I[Pretrained NLLB]
    H --> J[LoRA-Adapted NLLB]
    H --> K[Comparison Mode]

    K --> I
    K --> J

    I --> L[English Token Generation]
    J --> L

    L --> M[English Text Decoding]
    M --> N[Generation Timing]
    N --> O[Translation Output]
    O --> P[Gradio Interface]
```

The architecture describes the intended experimental application workflow.

The authoritative implementation remains the exported `app.py` source code.

### Research Architecture Figure

![HausaBridge System Architecture](../figures/day28_system_architecture.png)

---

## 8. Application Directory Structure

```text
app/
│
├── app.py
├── requirements.txt
├── system_configuration.json
└── README.md
```

### File Descriptions

| File | Purpose |
|---|---|
| `app.py` | Main translation application implementation |
| `requirements.txt` | Recorded application dependencies |
| `system_configuration.json` | Model, adapter and inference configuration |
| `README.md` | Installation, usage and troubleshooting documentation |

The historical trained adapter may be stored separately in an authorized model directory.

The complete pretrained NLLB model is not required to be duplicated inside this application directory.

---

## 9. Supported Translation Direction

| Property | Configuration |
|---|---|
| Source language | Hausa |
| Target language | English |
| Source language code | `hau_Latn` |
| Target language code | `eng_Latn` |
| Hausa writing system | Latin script |
| Translation direction | Hausa to English |
| Bidirectional translation | Not currently implemented |

The application currently focuses on Hausa-to-English translation.

English-to-Hausa translation remains a future research direction.

---

## 10. Principal Translation Model

The principal application model is:

`facebook/nllb-200-distilled-600M`

NLLB stands for No Language Left Behind.

The model was developed as part of Meta AI's multilingual machine translation research initiative.

### Model Properties

| Property | Description |
|---|---|
| Architecture | Encoder-decoder transformer |
| Model family | NLLB-200 |
| Model variant | Distilled 600M |
| Translation task | Neural machine translation |
| Source language | Hausa |
| Target language | English |
| Adaptation method | LoRA |
| Inference framework | PyTorch |

Original model documentation:

https://huggingface.co/facebook/nllb-200-distilled-600M

The exact model revision is obtained from the recorded application configuration.

---

## 11. Historical LoRA Adapter

The adapted translation condition uses the historical adapter produced during the controlled Day 12 fine-tuning experiment.

The adapter introduces parameter-efficient modifications to selected pretrained model layers.

### Historical Adaptation Configuration

| Hyperparameter | Historical Value |
|---|---|
| Adaptation method | LoRA |
| Rank | 8 |
| Alpha | 16 |
| Dropout | 0.05 |
| Target modules | `q_proj`, `v_proj` |
| Optimizer | AdamW |
| Learning rate | 0.0001 |
| Random seed | 42 |
| Checkpoint selection | Minimum validation loss |

The authoritative final Day 12 configuration determines the exact historical adapter.

Different historical training runs must not be combined without verifying their experimental lineage.

---

## 12. Translation Modes

### Mode 1 — Pretrained NLLB

Uses the original pretrained translation model without the active historical LoRA adaptation.

This mode provides the baseline translation condition.

### Mode 2 — LoRA-Adapted NLLB

Uses the pretrained model with the historical HausaBridge LoRA adapter enabled.

This mode investigates translation behaviour after controlled parameter-efficient adaptation.

### Mode 3 — Side-by-Side Comparison

Generates translations using both model conditions.

The comparison mode allows users to investigate:

- Differences in wording.
- Differences in sentence structure.
- Potential changes in meaning preservation.
- Translation output variation.
- Generation time differences.

A changed translation is not automatically an improved translation.

Human linguistic assessment remains necessary.

---

## 13. System Requirements

### Recommended Environment

| Component | Recommendation |
|---|---|
| Operating system | Windows, Linux or macOS |
| Python | Version compatible with `requirements.txt` |
| System RAM | 16 GB recommended |
| GPU | Optional |
| GPU memory | 8 GB or more recommended for FP32 inference |
| Available storage | Approximately 8–10 GB recommended |
| Internet connection | Required for initial pretrained model download |
| Model adapter | Authorized historical HausaBridge adapter |

These hardware recommendations are practical estimates rather than experimentally established minimum requirements.

Actual memory and storage requirements depend on:

- Model precision.
- Software environment.
- Model cache.
- Input sequence length.
- Output sequence length.
- Decoding configuration.
- Concurrent application activity.

CPU inference may be considerably slower than GPU inference.

---

## 14. Installation Overview

Application installation requires:

1. Access to the HausaBridge repository.
2. A compatible Python environment.
3. Installation of the recorded dependencies.
4. Access to the pretrained NLLB model.
5. Access to the historical trained adapter.
6. Verification of the adapter artifacts.
7. Successful application configuration.
8. Application startup.

No additional fine-tuning is required.

---

## 15. Clone the Repository

Obtain the repository clone URL from the GitHub repository's Code menu.

```bash
git clone YOUR_HAUSABRIDGE_REPOSITORY_URL
```

Replace `YOUR_HAUSABRIDGE_REPOSITORY_URL` with the actual repository URL.

Navigate into the repository:

```bash
cd HausaBridge
```

Navigate into the application directory:

```bash
cd app
```

If the repository has already been downloaded, cloning is unnecessary.

---

## 16. Create a Virtual Environment

Using a separate Python environment reduces dependency conflicts.

### Windows

```powershell
python -m venv .venv
```

Activate the environment:

```powershell
.venv\Scripts\Activate.ps1
```

For Windows Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

### Linux and macOS

```bash
python3 -m venv .venv
```

Activate the environment:

```bash
source .venv/bin/activate
```

### Upgrade Package Management Tools

```bash
python -m pip install --upgrade pip setuptools wheel
```

---

## 17. Install Application Dependencies

From the application directory, run:

```bash
python -m pip install -r requirements.txt
```

The recorded `requirements.txt` remains the authoritative dependency specification.

Avoid automatically upgrading core model dependencies to their latest versions without checking compatibility.

Historical research encountered tokenizer compatibility issues when incompatible Transformers versions were used.

---

## 18. Historical Dependency Compatibility

A documented HausaBridge compatibility environment used the following core model dependencies.

| Package | Historical Version |
|---|---|
| Transformers | 4.48.3 |
| Tokenizers | 0.21.0 |
| PEFT | 0.14.0 |
| Accelerate | 1.3.0 |

Other required libraries include:

```text
torch
sentencepiece
safetensors
gradio
```

These historical versions should not automatically replace the final exported application requirements.

If the recorded application environment differs, use its authoritative dependency configuration.

### Environment Verification

```bash
python -m pip check
```

Inspect installed packages:

```bash
python -m pip show transformers tokenizers peft accelerate torch gradio
```

---

## 19. CPU and GPU Environment Verification

The available PyTorch execution device can be inspected using:

```python
import torch

print("PyTorch version:", torch.__version__)
print("CUDA available:", torch.cuda.is_available())

if torch.cuda.is_available():

    print(
        "GPU:",
        torch.cuda.get_device_name(0)
    )

else:

    print("CPU execution available.")
```

GPU acceleration requires:

- Compatible NVIDIA hardware.
- Appropriate GPU drivers.
- A CUDA-compatible PyTorch installation.

A CPU-only PyTorch installation cannot use CUDA even when a compatible GPU is physically available.

Consult the official PyTorch installation instructions when selecting a GPU-compatible build:

https://pytorch.org/get-started/locally/

---

## 20. Obtain the Historical Adapter

The application requires access to the authorized historical HausaBridge adapter.

The required adapter files are:

```text
adapter_config.json
adapter_model.safetensors
```

These files should originate from the selected historical Day 12 training run.

The adapter may be recovered from:

- An authorized repository model directory.
- A preserved Google Drive research backup.
- A verified historical research archive.
- The selected historical adapter checkpoint.

Do not substitute an untrained adapter or an adapter from a different experimental run.

The adapter identity must agree with the recorded application configuration.

---

## 21. Adapter Directory Organization

An illustrative local repository structure is:

```text
HausaBridge/
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── system_configuration.json
│
├── models/
│   └── selected_trained_adapter/
│       ├── adapter_config.json
│       └── adapter_model.safetensors
│
└── README.md
```

The adapter directory name above is illustrative.

Use the actual directory containing the verified historical adapter.

Only model artifacts with appropriate distribution permissions should be published publicly.

---

## 22. Adapter Integrity Verification

The historical adapter should be verified before model restoration.

The application configuration records expected SHA-256 fingerprints.

### Manual Verification Example

Run the following Python code from the repository root after adjusting the adapter path.

```python
import hashlib
import json

from pathlib import Path


CONFIG_PATH = Path(
    "app/system_configuration.json"
)

ADAPTER_DIR = Path(
    "models/selected_trained_adapter"
)

CONFIG = json.loads(
    CONFIG_PATH.read_text(
        encoding="utf-8"
    )
)


def sha256_file(path):

    digest = hashlib.sha256()

    with open(path, "rb") as file:

        for block in iter(
            lambda: file.read(1024 * 1024),
            b""
        ):

            digest.update(block)

    return digest.hexdigest()


required_files = {
    "adapter_model.safetensors": (
        CONFIG["adapter_sha256"]
    ),
    "adapter_config.json": (
        CONFIG["adapter_config_sha256"]
    )
}


for filename, expected_hash in required_files.items():

    path = ADAPTER_DIR / filename

    if not path.is_file():

        raise FileNotFoundError(
            f"Missing adapter artifact: {filename}"
        )

    actual_hash = sha256_file(path)

    if actual_hash != expected_hash:

        raise RuntimeError(
            f"SHA-256 mismatch: {filename}"
        )

    print(
        filename,
        "— VERIFIED"
    )


print("Historical adapter integrity: PASS")
```

A matching fingerprint establishes consistency with the recorded reference artifact.

It does not independently establish translation accuracy or scientific validity.

---

## 23. Application Configuration

The application uses:

`system_configuration.json`

This file preserves the recorded model and inference configuration.

Typical configuration fields include:

| Configuration Field | Purpose |
|---|---|
| `model_id` | Pretrained model repository identifier |
| `model_revision` | Exact pretrained model revision |
| `source_language` | Source language token |
| `target_language` | Target language token |
| `adapter_sha256` | Expected adapter weight fingerprint |
| `adapter_config_sha256` | Expected adapter configuration fingerprint |
| `max_source_length` | Maximum accepted source token length |
| `max_input_characters` | Maximum accepted input character count |
| `max_new_tokens` | Maximum generated token count |
| `num_beams` | Beam search configuration |

Additional fields may exist in the original exported configuration.

The actual `system_configuration.json` remains authoritative.

Do not replace historical model revisions or adapter fingerprints merely to bypass failed verification.

---

## 24. Configuration Inspection

The application configuration can be inspected using:

```python
import json

from pathlib import Path


config_path = Path(
    "system_configuration.json"
)

configuration = json.loads(
    config_path.read_text(
        encoding="utf-8"
    )
)

print(
    json.dumps(
        configuration,
        indent=2,
        ensure_ascii=False
    )
)
```

Run this example from the application directory.

### Configuration Management Principles

- Preserve the original model revision.
- Preserve the historical adapter fingerprints.
- Preserve the intended source and target languages.
- Document changes to generation settings.
- Avoid silently replacing experimental configurations.
- Distinguish modified inference conditions from historical conditions.

---

## 25. Launch the Application

Navigate to the application directory:

```bash
cd HausaBridge/app
```

If already inside the application directory, skip this step.

Inspect the available command-line arguments:

```bash
python app.py --help
```

The exported application source determines the supported arguments.

For the documented application interface, the intended launch command is:

### Linux and macOS

```bash
python app.py \
  --config system_configuration.json \
  --adapter-dir ../models/selected_trained_adapter
```

### Windows PowerShell

```powershell
python app.py --config system_configuration.json --adapter-dir "../models/selected_trained_adapter"
```

Replace the adapter directory with the actual verified adapter location.

If the exported application uses different argument names, follow the output of `python app.py --help`.

---

## 26. First Application Startup

During the first startup, the application may need to:

1. Read the application configuration.
2. Verify the adapter files.
3. Download the pretrained tokenizer.
4. Download the pretrained model.
5. Restore the recorded model revision.
6. Load the historical LoRA adapter.
7. Configure the execution device.
8. Freeze model parameters.
9. Initialize the translation interface.
10. Launch the local Gradio server.

The first startup may take longer because the pretrained model must be downloaded and loaded into memory.

Subsequent startups may use the local Hugging Face cache.

---

## 27. Access the Translation Interface

After successful application startup, Gradio normally displays a local URL similar to:

```text
http://127.0.0.1:7860
```

Open the actual URL displayed in the terminal using a web browser.

The port may differ depending on the application configuration and availability.

The application is intended for local research use.

Public sharing should remain disabled unless the deployment environment has been appropriately reviewed.

---

## 28. Application Usage

### Pretrained Translation

1. Enter Hausa text.
2. Select the pretrained model condition.
3. Submit the translation request.
4. Review the generated English translation.
5. Review generation timing if displayed.

### Adapted Translation

1. Enter Hausa text.
2. Select the LoRA-adapted model condition.
3. Submit the translation request.
4. Review the generated English translation.
5. Review generation timing if displayed.

### Comparative Translation

1. Enter the same Hausa source text.
2. Select comparison mode.
3. Submit the translation request.
4. Examine both English outputs.
5. Compare wording and meaning.
6. Review any displayed generation timing.

Translation comparison should be interpreted as exploratory research rather than a definitive linguistic assessment.

---

## 29. Example Hausa Inputs

The following examples illustrate supported translation inputs.

| Hausa Input | Intended English Meaning |
|---|---|
| Ina son karatu. | I like reading or studying. |
| Yaya kake? | How are you? |
| Ina lafiya. | I am fine. |
| Ba na son wannan. | I do not like this. |
| Za mu tafi makaranta gobe. | We will go to school tomorrow. |
| Ɗalibai suna karatu. | The students are studying. |
| Ina son koyon ilimin kwamfuta. | I want to learn computer science. |
| Na sayi littattafai uku. | I bought three books. |
| Ƙofar gidan a buɗe take. | The door of the house is open. |
| Muna koyon sabon harshe. | We are learning a new language. |

These are illustrative intended meanings, not guaranteed application outputs.

Alternative English translations may also be linguistically valid.

---

## 30. Input Validation

Input validation is an important component of the application.

The validation framework investigates:

- Empty input.
- Whitespace-only input.
- Unsupported data types.
- Numeric-only input.
- Punctuation-only input.
- Excessive character length.
- Excessive token length.
- Hausa orthography.
- Multiline text.
- Extra whitespace.
- Negation.

Input validation helps prevent unsupported requests and excessively long model inputs.

It does not independently determine whether a sentence is linguistically correct Hausa.

---

## 31. Character and Token Limits

Character length and token length represent different properties.

### Character Length

Measures the number of text characters.

### Token Length

Measures the number of numerical tokens produced by the tokenizer.

A relatively short text may produce many tokens depending on its characters and subword segmentation.

The application uses the configured limits to protect the intended inference conditions.

### Token Limit Testing

During Day 28, a historical token-limit test initially failed because its repeated-word input did not actually exceed the configured token limit.

The corrected testing procedure dynamically constructs an input that:

- Remains within the character limit.
- Exceeds the token limit.
- Is rejected specifically because of its token length.

This correction preserves the original validation requirements rather than weakening them.

---

## 32. Hausa Unicode Support

The application is intended to preserve meaningful Hausa-specific Latin characters.

Examples include:

| Lowercase | Uppercase |
|---|---|
| ɓ | Ɓ |
| ɗ | Ɗ |
| ƙ | Ƙ |

Unicode normalization should preserve meaningful linguistic distinctions.

An illustrative normalization procedure is:

```python
import unicodedata


def normalize_input(text):

    text = unicodedata.normalize(
        "NFC",
        text
    )

    return " ".join(
        text.split()
    )
```

The original application implementation remains authoritative for its actual normalization procedure.

---

## 33. Model Restoration Methodology

The application restores the historical research model by combining:

1. The recorded pretrained NLLB revision.
2. The compatible multilingual tokenizer.
3. The historical trained LoRA adapter.
4. The recorded adapter configuration.
5. The recorded inference configuration.

The adapter is not a complete standalone translation model.

It requires the compatible pretrained NLLB model.

Model restoration is distinct from independently reproducing the historical training experiment.

---

## 34. Manual Model Restoration

The following example illustrates historical model restoration outside the Gradio interface.

Run this example from the repository root after installing the recorded dependencies and adjusting the adapter path.

```python
import hashlib
import json

from pathlib import Path

import torch

from transformers import (
    NllbTokenizerFast,
    AutoModelForSeq2SeqLM
)

from peft import PeftModel


CONFIG_PATH = Path(
    "app/system_configuration.json"
)

ADAPTER_DIR = Path(
    "models/selected_trained_adapter"
)


CONFIG = json.loads(
    CONFIG_PATH.read_text(
        encoding="utf-8"
    )
)


def sha256_file(path):

    digest = hashlib.sha256()

    with open(path, "rb") as file:

        for block in iter(
            lambda: file.read(1024 * 1024),
            b""
        ):

            digest.update(block)

    return digest.hexdigest()


weights_path = (
    ADAPTER_DIR /
    "adapter_model.safetensors"
)

adapter_config_path = (
    ADAPTER_DIR /
    "adapter_config.json"
)


if not weights_path.is_file():

    raise FileNotFoundError(
        "Historical adapter weights unavailable."
    )


if not adapter_config_path.is_file():

    raise FileNotFoundError(
        "Historical adapter configuration unavailable."
    )


if (
    sha256_file(weights_path)
    != CONFIG["adapter_sha256"]
):

    raise RuntimeError(
        "Adapter weight fingerprint mismatch."
    )


if (
    sha256_file(adapter_config_path)
    != CONFIG["adapter_config_sha256"]
):

    raise RuntimeError(
        "Adapter configuration fingerprint mismatch."
    )


DEVICE = torch.device(
    "cuda"
    if torch.cuda.is_available()
    else "cpu"
)


tokenizer = NllbTokenizerFast.from_pretrained(
    CONFIG["model_id"],
    revision=CONFIG["model_revision"],
    src_lang=CONFIG["source_language"],
    tgt_lang=CONFIG["target_language"]
)


base_model = AutoModelForSeq2SeqLM.from_pretrained(
    CONFIG["model_id"],
    revision=CONFIG["model_revision"],
    torch_dtype=torch.float32,
    low_cpu_mem_usage=True
)


model = PeftModel.from_pretrained(
    base_model,
    str(ADAPTER_DIR),
    is_trainable=False
)


model = model.to(DEVICE)

model.eval()


for parameter in model.parameters():

    parameter.requires_grad_(False)

    parameter.grad = None


print("Historical model restored.")
print("Execution device:", DEVICE)
print("Model ready for inference.")
```

This example requires the expected configuration fields and compatible dependency versions.

The exported application source should be preferred when reproducing the original application implementation.

---

## 35. Manual Translation Example

After successful model restoration:

```python
text = "Ina son koyon ilimin kwamfuta."


target_language_id = (
    tokenizer.convert_tokens_to_ids(
        CONFIG["target_language"]
    )
)


if target_language_id == tokenizer.unk_token_id:

    raise RuntimeError(
        "Invalid target language token."
    )


inputs = tokenizer(
    text,
    return_tensors="pt",
    truncation=False
)


if (
    inputs["input_ids"].shape[-1]
    > CONFIG["max_source_length"]
):

    raise ValueError(
        "Input exceeds the configured token limit."
    )


inputs = {
    key: value.to(DEVICE)
    for key, value in inputs.items()
}


with torch.inference_mode():

    generated = model.generate(
        **inputs,
        forced_bos_token_id=target_language_id,
        max_new_tokens=CONFIG["max_new_tokens"],
        num_beams=CONFIG["num_beams"],
        do_sample=False
    )


translation = tokenizer.batch_decode(
    generated,
    skip_special_tokens=True
)[0]


print("Hausa:", text)
print("English:", translation)
```

The actual translation depends on the restored model and generation configuration.

---

## 36. Manual Model Comparison

The historical model can support pretrained and adapted inference through temporary adapter disabling.

```python
def freeze_model():

    model.eval()

    for parameter in model.parameters():

        parameter.requires_grad_(False)

        parameter.grad = None


def generate_translation():

    with torch.inference_mode():

        generated = model.generate(
            **inputs,
            forced_bos_token_id=target_language_id,
            max_new_tokens=CONFIG["max_new_tokens"],
            num_beams=CONFIG["num_beams"],
            do_sample=False
        )

    return tokenizer.batch_decode(
        generated,
        skip_special_tokens=True
    )[0]


freeze_model()


try:

    with model.disable_adapter():

        freeze_model()

        pretrained_translation = (
            generate_translation()
        )

finally:

    freeze_model()


adapted_translation = generate_translation()


print("Hausa:", text)

print(
    "Pretrained:",
    pretrained_translation
)

print(
    "Adapted:",
    adapted_translation
)
```

This example is intended for sequential research inference.

The interactive application additionally uses concurrent request protection.

---

## 37. Inference Integrity

The application is designed for inference rather than model training.

### Evaluation Mode

```python
model.eval()
```

Configures the model for evaluation behaviour.

### Parameter Freezing

```python
for parameter in model.parameters():

    parameter.requires_grad_(False)
```

Disables parameter gradient requirements.

### Inference Mode

```python
with torch.inference_mode():

    generated = model.generate(**inputs)
```

Disables autograd recording during the enclosed inference operations.

### Historical Research Consideration

Some PEFT adapter context operations may restore trainability flags after the adapter is re-enabled.

The historical research therefore incorporates explicit parameter freezing after adapter selection operations.

Trainability flags alone do not establish whether optimizer updates occurred.

Adapter tensor verification provides additional evidence concerning weight preservation.

---

## 38. Concurrent Request Protection

The application uses a shared model for pretrained and adapted inference.

Changing the active adapter condition can affect shared model state.

The application therefore incorporates a request lock to help prevent conflicting model operations.

An illustrative approach is:

```python
import threading


model_lock = threading.RLock()


def protected_inference():

    with model_lock:

        with torch.inference_mode():

            output = model.generate(
                **inputs
            )

    return output
```

The actual implementation must protect the complete model selection and generation operation.

A request lock does not independently establish production-level concurrency or security.

---

## 39. Translation Generation Timing

The application investigates generation time as part of its functional research.

An illustrative timing procedure is:

```python
import time
import torch


if DEVICE.type == "cuda":

    torch.cuda.synchronize()


start = time.perf_counter()


with torch.inference_mode():

    generated = model.generate(
        **inputs
    )


if DEVICE.type == "cuda":

    torch.cuda.synchronize()


elapsed = time.perf_counter() - start


print(
    "Generation time:",
    round(elapsed, 4),
    "seconds"
)
```

Generation-only timing is distinct from complete application response time.

Observed timing depends on:

- Execution hardware.
- Input sequence length.
- Generated sequence length.
- Decoding configuration.
- Adapter computation.
- Runtime variability.
- Model loading and cache behaviour.

---

## 40. Computational Efficiency Research

The application builds upon the Day 27 computational benchmarking research.

The research investigates:

- Base-model parameters.
- Adapter parameters.
- Adapter storage overhead.
- Generation latency.
- Sentence throughput.
- Generated token throughput.
- Batch-size scaling.
- Runtime memory.
- Theoretical weight storage.

The application should not be assumed to reproduce the exact historical benchmark timing on different hardware.

### Final Computational Findings

[Computational Efficiency Findings](../experiments/final_research_synthesis/final_computational_efficiency_findings.csv)

![Computational Efficiency](../figures/day30_computational_efficiency.png)

---

## 41. Functional Testing Framework

The Day 28 application research defines seven functional test suites.

| Test Suite | Planned Checks |
|---|---:|
| Input validation | 12 |
| Model integration | 20 |
| Comparison mode | 3 |
| Same-runtime repeatability | 2 |
| Error handling | 4 |
| Application handler | 5 |
| Exported application logic | 2 |
| **Total** | **48** |

Actual completed test outcomes remain authoritative in the exported Day 28 and Day 30 research artifacts.

Planned test counts should not be interpreted as proof that every test passed.

---

## 42. Input Validation Testing

The validation testing framework investigates expected acceptance and rejection behaviour.

| Test Case | Expected Behaviour |
|---|---|
| Valid Hausa | Accept |
| Empty input | Reject |
| Whitespace-only input | Reject |
| Numeric-only input | Reject |
| Punctuation-only input | Reject |
| Invalid data type | Reject |
| Excessive character length | Reject |
| Excessive token length | Reject |
| Hausa orthography | Accept |
| Multiline text | Accept |
| Extra whitespace | Accept |
| Negative sentence | Accept |

Successful validation testing establishes behaviour for the tested conditions.

It does not establish complete protection against all possible invalid or malicious inputs.

---

## 43. Model Integration Testing

Model integration tests investigate whether the pretrained and adapted model conditions can process selected functional inputs.

The testing framework examines:

- Successful tokenization.
- Successful generation.
- Nonempty translation output.
- Model selection behaviour.
- Adapter restoration.
- Generation timing.
- Execution errors.

Successful model execution does not independently establish linguistic correctness.

---

## 44. Comparison Mode Testing

Comparison mode testing investigates whether both model conditions can generate outputs for the same source input.

The testing framework examines:

- Pretrained output availability.
- Adapted output availability.
- Shared input consistency.
- Successful adapter selection.
- Output comparison behaviour.

Different translations should not automatically be interpreted as evidence of improvement.

---

## 45. Repeatability Testing

The application investigates whether repeated inference requests produce identical outputs under the same runtime and decoding configuration.

Repeatability may depend on:

- Model revision.
- Adapter identity.
- Hardware.
- Software versions.
- Decoding configuration.
- Numerical precision.
- Deterministic execution settings.

Same-runtime repeatability does not establish identical outputs across every hardware and software environment.

---

## 46. Error Handling Testing

The application testing framework investigates expected handling of:

- Invalid input.
- Unsupported model selection.
- Missing configuration.
- Missing model artifacts.
- Invalid token length.
- Translation execution failures.

Actual test cases remain documented in the historical application testing artifacts.

Error messages should provide useful feedback without exposing confidential information.

---

## 47. Exported Application Consistency

The Day 28 research includes a framework for comparing notebook-based translation logic with the exported application implementation.

This investigation supports continuity between:

- Historical model research.
- Notebook inference procedures.
- Exported application source.
- Interactive application behaviour.

Consistency checks do not independently establish successful standalone deployment.

Independent startup and browser-based end-to-end testing remain important future validation requirements.

---

## 48. Application Research Results

The application research results are maintained in the corresponding experimental artifacts.

### Historical Application Evidence

[System Integration Experiments](../experiments/system_integration/)

### Final Functional Evidence

[Final Application Functional Findings](../experiments/final_research_synthesis/final_application_functional_findings.csv)

### Final Experiment Summary

[Day 30 Experiment Summary](../experiments/final_research_synthesis/day30_experiment_summary.csv)

### Functional Research Visualization

![Application Functional Results](../figures/day30_application_functional_results.png)

The actual numerical results should be obtained from these artifacts rather than inferred from the planned test inventory.

---

## 49. Application Research Figures

The Day 28 application visualization framework defines the following figures.

| Figure | Purpose |
|---|---|
| `day28_functional_test_results.png` | Functional test accounting |
| `day28_test_suite_pass_rates.png` | Test suite pass rates |
| `day28_system_generation_latency.png` | Generation latency comparison |
| `day28_per_input_generation_time.png` | Input-specific timing |
| `day28_translation_change_distribution.png` | Translation output variation |
| `day28_system_architecture.png` | Application architecture |

The Day 30 final synthesis additionally includes:

`day30_application_functional_results.png`

Actual figure availability depends on the corresponding completed research exports.

---

## 50. Google Colab Research Execution

The application may also be investigated in Google Colab.

The original Day 28 notebook preserves the application development and testing workflow.

### Mount Persistent Storage

```python
from google.colab import drive

drive.mount("/content/drive")
```

### Locate the Historical Adapter

```python
from pathlib import Path


project_root = Path(
    "/content/drive/MyDrive/HausaBridge"
)


for path in project_root.rglob(
    "adapter_model.safetensors"
):

    print(path.parent)
```

Multiple historical adapters may be present.

Select the adapter using the recorded SHA-256 fingerprint rather than its directory name alone.

### Colab Considerations

- GPU availability is not guaranteed.
- Runtime interruptions may remove in-memory variables.
- Local runtime files may disappear after disconnection.
- Persistent research backups should remain in Google Drive.
- Public Gradio sharing should not be enabled merely to bypass local access limitations.

The local application is best evaluated in a normal desktop Python environment when browser access to a Colab-hosted local server is unavailable.

---

## 51. Troubleshooting Overview

| Problem | Possible Cause |
|---|---|
| `ModuleNotFoundError` | Missing dependency |
| Tokenizer initialization error | Incompatible library versions |
| CUDA unavailable | CPU-only runtime or PyTorch installation |
| CUDA out of memory | Insufficient GPU memory |
| Adapter file missing | Incorrect adapter directory |
| Adapter hash mismatch | Incorrect or modified adapter |
| Configuration file missing | Incorrect working directory |
| Model download failure | Network or repository access problem |
| Invalid language token | Incorrect tokenizer configuration |
| Gradio port unavailable | Another application using the port |
| Slow translation | CPU execution or long generation |
| Application interface unavailable | Startup or browser access issue |
| Unexpected translation | Model or linguistic limitation |

Troubleshooting should preserve the historical research configuration wherever possible.

---

## 52. Troubleshooting — Missing Python Dependencies

### Example Error

```text
ModuleNotFoundError: No module named 'transformers'
```

### Resolution

Activate the intended virtual environment.

Then install the recorded application requirements:

```bash
python -m pip install -r requirements.txt
```

Verify the active Python interpreter:

```bash
python -c "import sys; print(sys.executable)"
```

Check dependency consistency:

```bash
python -m pip check
```

Avoid installing packages into an unrelated Python environment.

---

## 53. Troubleshooting — NLLB Tokenizer Compatibility

### Historical Error

```text
AttributeError:
NllbTokenizer has no attribute
all_special_tokens_extended
```

This issue was encountered during historical model restoration when incompatible tokenizer and Transformers implementations were used.

### Resolution

First inspect the installed versions:

```bash
python -m pip show transformers tokenizers peft accelerate
```

Restore the recorded application dependencies.

If the original environment requires the historical compatibility configuration, the following versions may be used in a clean environment:

```bash
python -m pip install transformers==4.48.3 tokenizers==0.21.0 peft==0.14.0 accelerate==1.3.0
```

Restart the Python process or notebook runtime after changing core dependencies.

Use the tokenizer implementation specified by the original application.

Do not mix imported modules from an old runtime with newly installed package versions.

---

## 54. Troubleshooting — CUDA Unavailable

### Example Error

```text
AssertionError: Enable GPU in Colab before continuing.
```

### Explanation

The current runtime does not provide an accessible CUDA-compatible GPU.

Possible causes include:

- CPU-only Colab runtime.
- Exhausted GPU allocation.
- CPU-only PyTorch installation.
- Incompatible GPU drivers.
- Unsupported hardware.

### Resolution

Check GPU availability:

```python
import torch

print(torch.cuda.is_available())
```

If GPU access is unavailable, CPU inference may be used where the application supports it and sufficient system memory is available.

No additional model training is required for the application.

Do not attempt to force CUDA execution when CUDA is unavailable.

---

## 55. Troubleshooting — GPU Out of Memory

### Example Error

```text
torch.OutOfMemoryError
```

### Possible Causes

- Insufficient GPU memory.
- Multiple loaded model instances.
- Long input sequences.
- Long generated sequences.
- Excessive concurrent inference.
- Memory retained from earlier experiments.

### Resolution

- Close unnecessary GPU processes.
- Restart the application.
- Avoid loading duplicate model instances.
- Use the recorded input limits.
- Reduce concurrent application activity.
- Use CPU inference if sufficient system memory is available.

Changing precision or decoding settings may alter the experimental condition.

Such changes should be documented rather than presented as an exact reproduction of the historical benchmark.

---

## 56. Troubleshooting — Missing Adapter Files

### Example Error

```text
FileNotFoundError:
Historical adapter weights unavailable.
```

### Resolution

Verify that the selected adapter directory contains:

```text
adapter_config.json
adapter_model.safetensors
```

Check the directory path supplied during application startup.

Recover the selected historical adapter from its authorized persistent backup if necessary.

Do not initialize a new random adapter as a substitute for the historical trained adapter.

---

## 57. Troubleshooting — Adapter Fingerprint Mismatch

### Example Error

```text
RuntimeError:
Adapter weight fingerprint mismatch.
```

### Explanation

The selected adapter file does not match the expected historical fingerprint.

Possible causes include:

- Incorrect adapter directory.
- Different training run.
- Incorrect checkpoint.
- Modified adapter file.
- Incomplete download.
- Corrupted artifact.
- Configuration associated with another adapter.

### Resolution

1. Preserve the existing files.
2. Identify the authoritative application configuration.
3. Locate the selected historical adapter.
4. Recalculate its SHA-256 fingerprint.
5. Compare it with the recorded expected fingerprint.
6. Restore the correct verified artifact.

Do not replace the expected fingerprint simply to force the application to start.

---

## 58. Troubleshooting — Configuration File Missing

### Example Error

```text
FileNotFoundError:
system_configuration.json
```

### Resolution

Verify the current working directory.

On Windows PowerShell:

```powershell
Get-Location
Get-ChildItem
```

On Linux or macOS:

```bash
pwd
ls
```

Confirm that the configuration file exists.

Supply the correct configuration path using the application command-line interface.

---

## 59. Troubleshooting — Pretrained Model Download Failure

### Possible Causes

- Unstable internet connection.
- Insufficient storage.
- Incorrect model identifier.
- Incorrect model revision.
- Repository access restrictions.
- Incomplete model cache.

### Resolution

Verify the model identifier and recorded revision.

Confirm internet connectivity and available disk space.

Restart the download if necessary.

The original model repository is:

https://huggingface.co/facebook/nllb-200-distilled-600M

Do not substitute another model revision without documenting the change.

---

## 60. Troubleshooting — Invalid Target Language Token

### Example Error

```text
RuntimeError:
Invalid target language token.
```

### Resolution

Verify the configured target language:

```text
eng_Latn
```

Verify the configured source language:

```text
hau_Latn
```

Confirm that the tokenizer belongs to the recorded NLLB model revision.

Inspect the target token:

```python
target_id = tokenizer.convert_tokens_to_ids(
    "eng_Latn"
)

print(target_id)
print(tokenizer.unk_token_id)
```

The target language token should not resolve to the unknown token identifier.

---

## 61. Troubleshooting — Input Exceeds Token Limit

### Explanation

The input contains more tokens than permitted by the recorded application configuration.

### Resolution

- Shorten the Hausa input.
- Divide long paragraphs into smaller sentences.
- Remove unnecessary repeated content.
- Preserve the intended meaning.

Do not silently increase the token limit if the objective is to reproduce the original application configuration.

Longer input support should be treated as a separately tested application modification.

---

## 62. Troubleshooting — Gradio Port Unavailable

### Possible Cause

Another process may already be using the configured local port.

### Resolution

Close the previous application process.

If the application supports a port argument, select another available local port.

Inspect supported arguments:

```bash
python app.py --help
```

If no port argument is implemented, consult the Gradio launch configuration in `app.py`.

Use the actual local URL displayed during successful startup.

---

## 63. Troubleshooting — Slow Translation

Translation generation may be slow because of:

- CPU-only inference.
- Limited system memory.
- Long source sequences.
- Long generated sequences.
- Beam search configuration.
- Model loading overhead.
- Concurrent application activity.

### Recommendations

- Allow the model to finish its initial loading process.
- Use shorter input sentences.
- Avoid launching multiple application instances.
- Use a compatible GPU where available.
- Preserve the recorded decoding settings when conducting controlled comparisons.

Parameter-efficient fine-tuning does not automatically guarantee faster inference.

---

## 64. Troubleshooting — Incorrect or Unexpected Translation

An unexpected translation does not necessarily indicate an application implementation error.

Potential causes include:

- Pretrained model limitations.
- Limited adaptation data.
- Ambiguous Hausa expressions.
- Figurative language.
- Dialect variation.
- Context-dependent meanings.
- Reference translation differences.
- Negation or numerical inconsistencies.

### Recommended Response

- Compare pretrained and adapted outputs.
- Examine the original Hausa sentence.
- Consult a qualified native speaker.
- Record the example for future linguistic investigation.
- Avoid treating automatic model output as authoritative.

The application is designed for exploratory research.

---

## 65. Troubleshooting — Runtime Variables Missing

Historical Colab experiments encountered missing runtime variables after interruptions.

Examples include:

```text
NameError: tokenizer is not defined
NameError: lora_model is not defined
NameError: test_df is not defined
```

### Explanation

Notebook variables exist only within the active Python runtime.

Restarting or disconnecting the runtime may remove these variables.

### Resolution

Restore the required environment and model artifacts from persistent storage.

Run the appropriate initialization and restoration cells before executing dependent cells.

The standalone application is intended to initialize its required runtime state through its own startup procedure.

Missing runtime variables should not be resolved by fabricating experimental values.

---

## 66. Application Security

HausaBridge is designed as a local experimental application.

The current research does not establish production-grade application security.

### Security Recommendations

- Keep public sharing disabled by default.
- Avoid exposing the application directly to the public internet.
- Use trusted model and adapter artifacts.
- Verify historical adapter fingerprints.
- Preserve compatible dependency versions.
- Review third-party software security updates.
- Avoid loading untrusted Python checkpoint files.
- Restrict access to confidential research artifacts.
- Avoid exposing authentication credentials.
- Avoid publishing private file paths or environment secrets.

A successful functional test does not independently establish application security.

---

## 67. User Privacy

The application processes user-provided Hausa text.

Users should avoid entering:

- Confidential personal information.
- Passwords.
- Authentication credentials.
- Private medical records.
- Sensitive financial information.
- Confidential legal documents.
- Restricted research data.

Local execution does not automatically establish that every dependency, logging mechanism or deployment environment is privacy-preserving.

No independently verified privacy guarantee is asserted by this documentation.

---

## 68. Responsible Application Usage

HausaBridge is intended for:

- Educational demonstrations.
- Independent AI research.
- Hausa–English translation experimentation.
- Multilingual transformer investigation.
- Parameter-efficient adaptation research.
- Comparative model evaluation.
- Linguistic research.
- Low-resource language technology exploration.

The application should not be used as the sole translation authority for:

- Medical communication.
- Legal documentation.
- Financial decisions.
- Emergency communication.
- Safety-critical instructions.
- Official translation requirements.

Important translations should be independently reviewed by qualified human translators.

---

## 69. Application Licensing

The principal pretrained model is:

`facebook/nllb-200-distilled-600M`

Its model card identifies its license as:

**Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0).**

Original model documentation:

https://huggingface.co/facebook/nllb-200-distilled-600M

License information:

https://creativecommons.org/licenses/by-nc/4.0/

Users must review and comply with:

- The original pretrained model license.
- Applicable adapter distribution requirements.
- Training data permissions.
- Dataset licenses.
- Third-party software licenses.
- Applicable attribution requirements.

The availability of application source code does not automatically grant unrestricted commercial rights to the underlying model or historical adapter.

No blanket license covering every project artifact is asserted by this documentation.

---

## 70. Application Research Reproducibility

Reproducing the historical application may require:

1. The original application source.
2. The recorded dependency specification.
3. The recorded system configuration.
4. The exact pretrained model revision.
5. The compatible tokenizer.
6. The historical trained adapter.
7. The expected adapter fingerprints.
8. The original generation configuration.
9. Compatible execution hardware.
10. The historical functional testing evidence.
11. Documented application limitations.

Restoring the application is distinct from independently reproducing the original model training experiment.

---

## 71. Historical Reproducibility Audit

The Day 29 research framework investigates:

- Historical model identity.
- Adapter fingerprint continuity.
- Application source fingerprints.
- Historical functional test accounting.
- Static application source inspection.
- Cross-day research continuity.

The initial comprehensive audit encountered an incomplete Day 10 archive containing research figures but not the required CSV files and integrity manifest.

This outstanding evidence limitation should remain disclosed unless subsequently resolved.

The final audit status is maintained in:

[Final Reproducibility Audit Status](../experiments/final_research_synthesis/final_reproducibility_audit_status.csv)

---

## 72. Application Source Verification

The application source can be checked for valid Python syntax using:

```bash
python -m py_compile app.py
```

Successful compilation establishes that the Python source is syntactically valid.

It does not establish:

- Successful model loading.
- Successful adapter restoration.
- Correct translation behaviour.
- Browser accessibility.
- Runtime security.
- Production readiness.

The original Day 29 audit framework additionally investigates static implementation characteristics and source fingerprints.

---

## 73. Application Startup Verification Checklist

Before presenting the application as a working demonstration, verify the following:

- [ ] Application source is available.
- [ ] Recorded requirements are installed.
- [ ] Dependency consistency checks pass.
- [ ] Application configuration is available.
- [ ] Historical adapter files are available.
- [ ] Adapter weight fingerprint matches.
- [ ] Adapter configuration fingerprint matches.
- [ ] Recorded pretrained model revision loads.
- [ ] Compatible tokenizer loads.
- [ ] Application starts successfully.
- [ ] Local Gradio interface opens.
- [ ] Valid Hausa input is accepted.
- [ ] Invalid input is rejected.
- [ ] Pretrained mode generates output.
- [ ] Adapted mode generates output.
- [ ] Comparison mode generates both outputs.
- [ ] Generation timing is displayed where implemented.
- [ ] Application closes cleanly.
- [ ] Research limitations remain visible.

These checks should be marked complete only after actual verification.

---

## 74. Application Research Limitations

| Limitation | Implication |
|---|---|
| Limited pilot training corpus | Restricted adaptation coverage |
| Limited evaluation resource | Restricted linguistic evidence |
| AI-assisted reference translations | Potential reference errors |
| Limited independent human validation | Translation accuracy not fully established |
| Unknown pretraining exposure | Potential historical contamination |
| Limited dialect representation | Restricted linguistic generalization |
| Single translation direction | English-to-Hausa not implemented |
| Hardware-dependent inference | Computational results vary |
| Shared model residency | Limited isolated deployment interpretation |
| Incomplete independent startup testing | Standalone reliability not fully established |
| Incomplete browser end-to-end testing | Interface reliability requires further verification |
| Incomplete security testing | Production security not established |
| Incomplete historical archive coverage | Restricted research verification |
| Model licensing restrictions | Commercial usage limitations |

The application remains an experimental research prototype.

---

## 75. Claims Not Established

The available application research does not independently establish that:

- Every Hausa sentence is translated correctly.
- LoRA improves every translation.
- The application supports all Hausa dialects.
- Figurative meanings are consistently preserved.
- Automatic metrics establish human translation correctness.
- The application is free from linguistic bias.
- Every historical experiment has been independently replicated.
- All historical training permissions were independently verified.
- The application is secure against all malicious inputs.
- The application supports unrestricted commercial deployment.
- The application is production-ready.

These limitations remain essential components of the research documentation.

---

## 76. Future Application Development

Future HausaBridge application development may investigate:

1. English-to-Hausa translation.
2. Bidirectional translation interfaces.
3. Larger human-validated training corpora.
4. Improved Hausa proverb translation.
5. Improved idiomatic expression translation.
6. Hausa dialect support.
7. Orthographic variation handling.
8. Native-speaker translation feedback.
9. Human correction interfaces.
10. Translation quality annotation.
11. Alternative multilingual translation models.
12. Multiple trained adapter conditions.
13. Actual quantized inference.
14. Resource-constrained hardware support.
15. Mobile-friendly interfaces.
16. Independent browser-based testing.
17. Application security testing.
18. Improved concurrent request handling.
19. Offline inference where technically feasible.
20. Speech-based Hausa translation research.
21. Independent evaluation benchmark integration.
22. Responsible deployment research.

Future development should remain grounded in authorized data, controlled experiments and transparent research evidence.

---

## 77. Related Research Artifacts

| Artifact | Research Purpose |
|---|---|
| `final_model_lineage.csv` | Model and adapter identity |
| `final_model_training_summary.csv` | Historical training evidence |
| `final_parameter_efficiency_summary.csv` | Model parameter accounting |
| `final_translation_metric_comparison.csv` | Comparative translation evaluation |
| `final_computational_efficiency_findings.csv` | Inference efficiency |
| `final_application_functional_findings.csv` | Functional testing evidence |
| `final_reproducibility_audit_status.csv` | Historical audit status |
| `final_research_claim_matrix.csv` | Evidence-based claim assessment |
| `final_research_limitations.csv` | Research limitations |
| `final_research_evidence_gaps.csv` | Outstanding evidence limitations |
| `future_research_roadmap.csv` | Future research directions |
| `day30_experiment_summary.csv` | Final consolidated research results |

Location:

[Final Research Synthesis](../experiments/final_research_synthesis/)

---

## 78. Technical References

### Transformer Architecture

Vaswani, A., et al. (2017).

Attention Is All You Need.

https://arxiv.org/abs/1706.03762

### No Language Left Behind

Costa-jussà, M. R., et al. (2022).

No Language Left Behind: Scaling Human-Centered Machine Translation.

https://arxiv.org/abs/2207.04672

### Low-Rank Adaptation

Hu, E. J., et al. (2021).

LoRA: Low-Rank Adaptation of Large Language Models.

https://arxiv.org/abs/2106.09685

### SentencePiece

Kudo, T., and Richardson, J. (2018).

SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing.

https://arxiv.org/abs/1808.06226

### BLEU

Papineni, K., Roukos, S., Ward, T., and Zhu, W. J. (2002).

BLEU: A Method for Automatic Evaluation of Machine Translation.

https://aclanthology.org/P02-1040/

### chrF

Popović, M. (2015).

chrF: Character n-gram F-score for Automatic MT Evaluation.

https://aclanthology.org/W15-3049/

### Technical Documentation

- Python: https://www.python.org/
- PyTorch: https://pytorch.org/
- Hugging Face Transformers: https://huggingface.co/docs/transformers/
- Hugging Face PEFT: https://huggingface.co/docs/peft/
- Hugging Face Accelerate: https://huggingface.co/docs/accelerate/
- Safetensors: https://huggingface.co/docs/safetensors/
- NLLB Model: https://huggingface.co/facebook/nllb-200-distilled-600M
- Gradio: https://www.gradio.app/
- SentencePiece: https://github.com/google/sentencepiece

---

## 79. Related Repository Documentation

- [Main HausaBridge README](../README.md)
- [Dataset Documentation](../data/README.md)
- [Experimental Research Documentation](../experiments/README.md)
- [Research Figure Documentation](../figures/README.md)
- [Model Documentation](../models/README.md)
- [Research Notebooks](../notebooks/)
- [Final Research Synthesis](../experiments/final_research_synthesis/)
- [Final Research Report](../reports/HausaBridge_Final_Research_Report.md)

---

## 80. Citation

If referencing the HausaBridge application research, the following citation format may be used:

```bibtex
@misc{darma2026hausabridgeapplication,
  author = {Darma},
  title = {HausaBridge: An Experimental Hausa-English
           Neural Machine Translation Application
           Using Parameter-Efficient Adaptation},
  year = {2026},
  note = {Independent exploratory AI research project}
}
```

The original NLLB and LoRA publications should also be cited when referencing their respective model architecture and adaptation methodology.

HausaBridge is an independent exploratory research project rather than a peer-reviewed academic publication.

---

## 81. About the Researcher

**Darma**

I am an aspiring artificial intelligence researcher interested in natural language processing, machine learning, multilingual artificial intelligence and low-resource language technologies.

As a native Hausa speaker, I developed HausaBridge to investigate how artificial intelligence can contribute to language accessibility and improve the representation of African languages in modern AI systems.

The HausaBridge application represents the practical integration of research conducted throughout a structured 30-day artificial intelligence research programme.

The project combines:

- Python research programming.
- Neural machine translation.
- Transformer architecture.
- Dataset integrity research.
- Parameter-efficient fine-tuning.
- Comparative model evaluation.
- Statistical analysis.
- Computational benchmarking.
- Application development.
- Research reproducibility.
- Responsible artificial intelligence.

My long-term research interests include developing accessible and responsible AI technologies for underrepresented languages and communities.

---

## 82. Acknowledgements

The HausaBridge application acknowledges the contributions of:

- The No Language Left Behind research team.
- The researchers behind transformer architectures.
- The researchers behind Low-Rank Adaptation.
- The Hugging Face open-source community.
- The PyTorch development community.
- The PEFT development community.
- The Gradio development community.
- The Safetensors development community.
- Researchers working on African and low-resource languages.
- The Hausa-speaking community.

AI-assisted learning and programming tools were used throughout the development of HausaBridge.

Experimental findings remain subject to the available evidence and documented verification procedures.

---

## 83. Final Application Research Statement

The HausaBridge translation application integrates multilingual transformer research, controlled parameter-efficient adaptation, comparative translation evaluation, computational efficiency investigation and functional application development into an experimental Hausa–English translation system.

The application demonstrates how historical artificial intelligence research models can be restored and integrated into an interactive translation interface while preserving model identity, research configurations and experimental limitations.

HausaBridge recognizes that responsible machine translation development requires more than successful text generation.

Linguistic quality, cultural meaning, dataset integrity, legal permission, computational efficiency, reproducibility, application security and transparent scientific interpretation remain essential.

Although further human linguistic evaluation, larger datasets, independent experimental replication and deployment testing remain necessary, HausaBridge provides an exploratory foundation for continued research into Hausa language technologies and multilingual artificial intelligence.

---

<div align="center">

# HausaBridge

### Bridging Language Gaps Through Artificial Intelligence

**Developed by Darma**

*Advancing Accessible, Responsible and Reproducible Artificial Intelligence for Low-Resource Languages.*

</div>
