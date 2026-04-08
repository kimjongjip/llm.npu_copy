<h1>
LLM.NPU
</h1>


## Check prerequisites

Building mllm requires following tools:

- gcc(11.4+) / clang (11.0+)
- CMake >= 3.18
- Android NDK Toolchains >= 26
- Build mllm is more recommended on Linux.
- Redmi K70 Pro 24G

### We use Qwen1.5-1.8B with Hexagon NPU as an example to illustrate how to run llm.npu.

llm.npu runs Qwen-1.5-1.8B-Chat using [Qualcomm QNN](https://www.qualcomm.com/developer/software/qualcomm-ai-engine-direct-sdk) to get Hexagon NPU acceleration on devices with Snapdragon 8 Gen3 (Redmi K70 Pro 24G). The details of QNN environment set up and design is [here](./src/backends/qnn/README.md).

**Notably, we have already directly provided all the compiled file, and directly run the skipping step 1.**

1. Build llm.npu. 

```bash
cd ../script
./build_qnn_android.sh
```

2. Download the model from [here](https://huggingface.co/mllmTeam/qwen-1.5-1.8b-chat-mllm/tree/main), or using the following instructions

```bash
mkdir ../models && cd ../models
# Download int8 model used by npu & q4k model used by cpu
wget https://huggingface.co/mllmTeam/qwen-1.5-1.8b-chat-mllm/resolve/main/qwen-1.5-1.8b-chat-int8.mllm?download=true  -O qwen-1.5-1.8b-chat-int8.mllm
wget https://huggingface.co/mllmTeam/qwen-1.5-1.8b-chat-mllm/resolve/main/qwen-1.5-1.8b-chat-q4k.mllm?download=true  -O qwen-1.5-1.8b-chat-q4k.mllm
```



3. Run on an android phone with at least 24GB of memory.

```bash
cd ../script
./run_qwen_npu.sh
```

Result are as followed:

* seq = 64 (prefill speed: 1000 / (198.06) = 323 tokens/s)
```
prompt_length: 64
Load model: 0.66019 s
Load model: 2.85238 s
prompt_length: 64
[Q] <|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
Give me a short introduction to large language model.<|im_end|>
<|im_start|>assistant

[A] 
load and setup begin.
load and setup finish.
Begin inference.
prefill time: 198.06ms
A large language model is a type of artificial intelligence that is designed to generate human-like text based on the input it receives These models are typically trained on large datasets of text data, such as books, articles, and web pages, and use a combination of natural language processing (NLP) techniques to analyze the text and generate coherent and contextually appropriate responses.
```

* seq = 256 (prefill speed: 1000 / (198.06) = 575 tokens/s)
```
prompt_length: 256
Load model: 1.06092 s
Load model: 16.302 s
prompt_length: 256
[Q] <|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
Give me a short introduction to large language model.<|im_end|>
<|im_start|>assistant

[A] 
load and setup begin.
load and setup finish.
Begin inference.
prefill time: 444.569ms
A large language model is a type of artificial intelligence that is designed to generate human-like text based on the input it receives These models are typically trained on large datasets of text data, such as books, articles, and web pages, and use a combination of natural language processing (NLP) techniques to analyze the text and generate coherent and contextually appropriate responses.
```

* seq = 1024 (prefill speed: 1000 / (970.685) = 1054 tokens/s)
```
prompt_length: 1024
Load model: 1.09528 s
Load model: 2.63313 s
prompt_length: 1024
[Q] <|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
Give me a short introduction to large language model.<|im_end|>
<|im_start|>assistant

[A] 
load and setup finish.
Begin inference.
prefill time: 970.685ms
A large language model is a type of artificial intelligence that is designed to generate human-like text based on the input it receives These models are typically trained on large datasets of text data, such as books, articles, and web pages, and use a combination of natural language processing (NLP) techniques to analyze the text and generate coherent and contextually appropriate responses.
```

**Results illustration**
1. ```prompt_length 1024```: This indicates the length of the prompt processed during the prefill phase of llm.npu.
2. ```[Q] and [A]```: These are the valid segments within the prompt, used to demonstrate the accuracy of the demo.
3. ```prefill time```: This refers to the execution latency during the prefill process.

**More models**
1. Users can quantize and generate other ```.mllm``` models by following the instructions in accuracy_results/llm.npu.
2. Modify the model structure code in ```examples/main_qwen_npu.hpp```.
3. Change the model name in ```examples/main_qwen_npu.cpp```.

**Prefill performance gap reasons**
1. Cold start with low CPU frequency. You may run prompt = 64 twice for correct results.
2. Due to CPU throttling and resource competition among multiple applications on mobile phones, it is advisable to wait for 10 minutes and then retry if a sudden increase in prefill latency is observed.