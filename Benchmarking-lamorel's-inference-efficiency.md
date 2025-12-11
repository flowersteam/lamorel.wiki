We benchmarked `lamorel`'s inference efficiency against [transformers](https://huggingface.co/docs/transformers/index) and [vLLM](https://docs.vllm.ai/en/latest/).

We compared the time efficiency of `lamorel`'s two inference methods
- `generate`
- `score`

Overall, our results indicate that `lamorel` is particularly efficient for scoring. Its efficiency is then on par with `transformers` when it comes to generating, which remains less efficient than `vLLM`, especially when generating multiple sequences given a single prompt.

## Score
We compared the time required by the three methods to score a varying number of candidates (`a sentence`) given the same context (`This is an example prompt, continue it with `). We used the following configuration: 
- LLM: Mistral 7B
- Loading config: float16  
- GPU: NVIDIA QUADRO RTX 8000

![alt](url)

## Generate
We compared the time required by the three methods when asked to generate text following a context.

### Varying the number of contexts (with a single sequence generated)
We began by generating a single output sequence (of 25 tokens) using temperature-based sampling and studying the impact of varying the number of contexts.

We used the following configuration: 
- LLM: Mistral 7B
- Loading config: float16  
- GPU: NVIDIA QUADRO RTX 8000

![alt](url)

### Varying the number of sequences to generate
We then studied how varying the number of output sequences (given a single context) affects the time efficiency.

We used the following configuration: 
- LLM: Mistral 7B
- Loading config: float16  
- GPU: NVIDIA QUADRO RTX 8000

![alt](url)

