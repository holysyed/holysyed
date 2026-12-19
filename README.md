<p align="center"><img src="./assets/inscription.svg" width="50%" alt="Syed Aquib Osman · Machine learning and interactive software"><img src="./assets/portrait.svg" width="50%" alt="Kratos with the crossed Blades of Chaos"></p>

<p align="center"><a href="#project-codex"><img src="./assets/projects.svg" width="32%" alt="Projects"></a> <a href="#skills"><img src="./assets/skills.svg" width="32%" alt="Skills"></a> <a href="#contact"><img src="./assets/contact.svg" width="32%" alt="Contact"></a></p>

I'm **Syed Aquib Osman**. I build safeguards for language models, test how fast they run on a laptop, and turn 3D objects into working interfaces.

<p align="center"><a href="https://holysyed.github.io/holysyed/"><strong>Open the interactive portfolio ↗</strong></a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/aquibosmansyed/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://github.com/holysyed?tab=repositories">All repositories</a></p>

## Project codex

<a href="https://github.com/holysyed/Cerberus-LLM"><img src="./assets/guard.svg" width="100%" alt="01 · Cerberus-LLM — model safety"></a>

[**Cerberus-LLM**](https://github.com/holysyed/Cerberus-LLM) checks what goes into a language model and what comes back. The Python library and FastAPI gateway inspect prompts and retrieved documents, redact sensitive details and validate the structure of replies.

<details>
<summary><strong>What can a reply keep after redaction?</strong></summary>

A contact address can disappear while the rest of the message stays useful.

| Stage | Sample reply |
| --- | --- |
| Model | Write to `archive@example.invalid` for access. |
| Filtered | Write to `[EMAIL]` for access. |

[Read the output checks](https://github.com/holysyed/Cerberus-LLM/blob/main/docs/output.md) · [Try the SDK](https://github.com/holysyed/Cerberus-LLM/blob/main/docs/sdk.md)

</details>

<a href="https://github.com/holysyed/Syntony"><img src="./assets/bench.svg" width="100%" alt="02 · Syntony — inference benchmarks"></a>

[**Syntony**](https://github.com/holysyed/Syntony) started with a question. Does a smaller model footprint mean faster generation? My teammates and I compared three precision levels with KV caching on and off. **FP16 was fastest on our laptop. INT4 used the least memory.**

<details>
<summary><strong>Compare all six benchmark runs</strong></summary>

We used Qwen2.5-0.5B-Instruct on a GeForce RTX 5050 Laptop GPU. Each run generated 128 tokens.

| Precision | KV cache | Tokens per second | Peak GPU memory |
| --- | --- | ---: | ---: |
| FP16 | On | 28.76 | 0.954 GB |
| FP16 | Off | 12.85 | 0.992 GB |
| INT8 | On | 3.48 | 0.622 GB |
| INT8 | Off | 3.03 | 0.660 GB |
| INT4 | On | 10.86 | 0.460 GB |
| INT4 | Off | 8.01 | 0.499 GB |

With caching on, INT4 used about 52% less peak GPU memory than FP16. I'd measure again before making the same trade-off on another GPU.

A team project with Mohammed Mubashshir Ali Adeeb and Syed Muzammil Quadri.

[Raw measurements](https://github.com/holysyed/Syntony/blob/main/results/results.csv) · [Benchmark code](https://github.com/holysyed/Syntony/tree/main/syntony)

</details>

<a href="https://github.com/holysyed/threadpod"><img src="./assets/pod.svg" width="100%" alt="03 · threadPod — interactive 3D"></a>

[**threadPod**](https://github.com/holysyed/threadpod) puts coding conversations on a monochrome display inside a 3D music player. I built the model in Blender and used JavaScript to make the click wheel work.

<details>
<summary><strong>How do you browse a conversation with a wheel?</strong></summary>

Drag around the ring to move through the list. Press the center to open a thread, then use **Menu** to go back. The arrow keys, Enter and Escape do the same jobs.

[Device controls](https://github.com/holysyed/threadpod/blob/main/src/device.js) · [Thread search](https://github.com/holysyed/threadpod/blob/main/src/search-core.js)

</details>

### More projects

<p align="center"><a href="https://github.com/holysyed/AlienX"><img src="./assets/cost.svg" width="32%" alt="AlienX"></a> <a href="https://github.com/holysyed/Adv-Spam-detection-"><img src="./assets/sms.svg" width="32%" alt="Vibecheck"></a> <a href="https://github.com/holysyed/plant-leaf-disease-classifier"><img src="./assets/plant.svg" width="32%" alt="Leaf classifier"></a></p>

- [**AlienX**](https://github.com/holysyed/AlienX) estimates time and space complexity from loops, recursion and other code patterns. Its estimates are heuristic.
- [**Vibecheck**](https://github.com/holysyed/Adv-Spam-detection-) flags potential SMS spam and highlights the words behind a prediction.
- [**Leaf classifier**](https://github.com/holysyed/plant-leaf-disease-classifier) uses MobileNetV2 to classify leaf photos, with a Streamlit demo and a command-line predictor.

## Skills

<img src="./assets/tree.svg" width="100%" alt="Skill tree connecting model safety, inference and interactive software">

**Model safety** · Python, FastAPI, retrieval checks, sensitive data filtering and schema validation  
**Machine learning** · PyTorch, Hugging Face Transformers, quantization, KV caching and transfer learning  
**Interfaces** · JavaScript, Node.js, Blender, Flask, Streamlit and CustomTkinter

## Contact

<a href="https://www.linkedin.com/in/aquibosmansyed/"><img src="./assets/contact-scene.svg" width="100%" alt="Connect with Syed Aquib Osman on LinkedIn"></a>

Working on model safety, laptop inference or unusual interfaces? [I'd love to hear about it.](https://www.linkedin.com/in/aquibosmansyed/)

<p align="center"><a href="https://github.com/holysyed/holysyed/tree/main/assets">Art credits</a> &nbsp; · &nbsp; <a href="#project-codex">Back to projects ↑</a></p>
