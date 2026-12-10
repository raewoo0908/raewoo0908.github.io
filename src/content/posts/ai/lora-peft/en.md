---
title: ":ai: LoRA PEFT"
date: 2026-12-07T23:19:00+09:00
description: "Starting from why full fine-tuning is inefficient and where earlier PEFT methods (Adapter, Prefix/Prompt Tuning) fall short, we walk through LoRA's idea of factoring the weight update ΔW into a low-rank product BA, its experimental results, and how to use it in code with peft."
tags: [AI, DeepLearning, NLP, LLM, FineTuning, PEFT, LoRA, Adapter, PrefixTuning, PromptTuning]
draft: false
---

## 1. Introduction

In NLP, the dominant paradigm is to take a large pretrained language model, an <u>**LLM (Large Language Model)**</u>, and <u>**adapt**</u> it to the specific job we care about (the <u>**downstream task**</u>).

The simplest way to do this is <u>**prompt engineering**</u>. You just tell the pretrained LLM what you want it to do through the prompt.

Let's ask GPT-3 175B to perform a <u>**natural language inference (NLI)**</u> task, specifically one that judges textual <u>**entailment**</u>. For example, as in the figure below, we give it a *Context* and have the model predict the *answer*.

![RTE prompt example from the GPT-3 paper: a Context made of a premise sentence, a question and "answer:", with the target completion False](./image/rte-formatted-example.png)

We'll take a <u>**few-shot approach**</u>: concatenate <u>**K (e.g. 32)**</u> *{premise sentence, question, answer: True/False}* triples like this, then append an evaluation item that stops at *answer:* to form the prompt.

> 📌 **RTE (Recognizing Textual Entailment)**
>
> A dataset for evaluating **natural language inference (NLI)**, i.e. judging textual entailment.
>
> Given two sentences (a premise and a hypothesis), the goal is to <u>**decide whether the hypothesis is true based on the premise**</u>.
>
> **Example:**
>
> - **Premise:** *A place of sorrow, after Pope John Paul II died, became a place of celebration, as Roman Catholic faithful gathered in downtown Chicago to mark the installation of new Pope Benedict XVI.*
> - **Hypothesis (Entailment):** *Pope Benedict XVI is the new leader of the Roman Catholic Church.*
> - **Hypothesis (Not Entailment):** *Pope John Paul II attended the installation in Chicago.* -> He had already passed away, so this contradicts the facts

The RTE task above is a binary classification between <u>**entailment**</u> and <u>**not entailment**</u>. Let's also try a similar task with slightly different classes, where the model picks one of three: <u>**entailment**</u>, <u>**contradiction**</u>, and <u>**neutral (undecidable)**</u>.

> 📌 **MNLI (Multi-Genre Natural Language Inference)**
>
> Like RTE, it is a **large-scale natural language inference (NLI) dataset** for judging the logical relationship between two sentences. Built from sentences across many genres such as speeches and fiction, it is used to train and evaluate whether a premise and a hypothesis stand in an entailment, contradiction, or neutral relationship.
>
> **Example: Fiction**
>
> - **Premise:** *The old man sat on the porch, staring blankly at the rain-soaked street as the clock struck midnight.*
> - **Hypothesis (Entailment):** *It was raining outside at night.* -> Inferable from "midnight" and "rain-soaked street"
> - **Hypothesis (Contradiction):** *The sun was shining brightly in the clear sky.*
> - **Hypothesis (Neutral):** *The old man was waiting for his son to return.* -> We can't know why he was staring blankly
>
> **Example: Government / Speeches**
>
> - **Premise:** *In accordance with the new environmental regulations, all manufacturing plants must reduce carbon emissions by twenty percent before the end of the fiscal year.*
> - **Hypothesis (Entailment):** *Factories are required to lower their carbon output.*
> - **Hypothesis (Contradiction):** *Manufacturing plants are allowed to increase their emissions freely.*
> - **Hypothesis (Neutral):** *Most factories will fail to meet the new deadline.* -> Future outcomes are not in the premise

Suppose we asked the pretrained model about MNLI the same way, few-shot (2 examples per class across 3 classes, 6 examples in total). The results came out as in the table below.

![Table comparing MNLI-m and RTE validation accuracy for GPT-3 few-shot versus fine-tuned](./image/gpt3-fewshot-vs-finetune.png)

The few-shot accuracy on MNLI is 40.6%, <u>**only 7 percentage points above guessing one of three at random (33.3%)**</u>. In other words, few-shot can barely solve this problem at all. Now look at the fine-tuned results. MNLI nearly doubled, and RTE went up a lot too. So, at least for <u>**NLI tasks**</u>, <u>**fine-tuning performed far better than prompt engineering**</u>.

So we should fine-tune the LLM, right? But wait — <u>**can we even fine-tune it?**</u>

## 2. Why Full Fine-Tuning Is Inefficient

> The numbers are based on <u>**GPT-3 175B**</u>, with <u>**175,255.8M**</u> trainable parameters.<br>We assume each parameter is stored in FP16 and that Adam is the optimizer.

As the results table showed, fine-tuning improves performance far beyond few-shot. The real problem is <u>**cost**</u>. That cost covers several things, chiefly the <u>**memory needed for training (VRAM)**</u>, <u>**the size of the model itself**</u>, and <u>**deployment efficiency**</u>.

### 2.1. During Inference

If you store a parameter in FP16, each number is represented using <u>**16 bits**</u> of space, which means it takes up <u>**2 bytes (1 byte = 8 bits)**</u>.

![FP16 bit layout: 1 sign bit, 5 exponent bits, 10 fraction bits](./image/fp16-bit-layout.png)

For GPT-3 175B, that's $175{,}255.8\text{M} \times 2\,\text{B} \approx 350.5\,\text{GB}$, so just loading one model for inference needs <u>**350.5GB of memory (VRAM)**</u>. In practice, activations (including the KV cache during inference) come on top of that, so it demands even more VRAM.

Right now the only GPU that can handle more than 350GB on a single chip is the AMD Instinct MI455X (432GB HBM4). It costs tens of millions of won or more, and even renting it in the cloud runs about \$10\~\$14 per hour, which is very expensive. Even with several GPUs in parallel, you'd have to <u>**invest hundreds of millions of won**</u>.

| **GPU model and count** | **Total VRAM** | **GPU-only budget (Korean market prices)** |
| --- | --- | --- |
| **RTX PRO 6000 Blackwell** (96GB) × **4** | **384GB** | **About ₩100M \~ ₩112M** (about ₩25M\~₩28M each) |
| **RTX 6000 Ada** (48GB) × **8** | **384GB** | **About ₩100M \~ ₩112M** (about ₩12.45M\~₩14M each) |
| **NVIDIA H200** (141GB) × **3** | **423GB** | **About ₩150M \~ ₩250M** (about ₩50M\~₩83M each) |

### 2.2. During Training

Inference only needs enough memory to hold the weights, but full fine-tuning has to fit far more in memory: every <u>**parameter**</u>, plus each parameter's <u>**gradient**</u>, the <u>**optimizer state**</u>, and so on.

1. **Forward Pass**

   You have to hold all the weights used in the forward pass and every activation value that the backward pass will reuse. On top of that, activations grow in proportion to batch size and sequence length.

2. **Back Propagation (`loss.backward`)**

   You have to hold one gradient per parameter.

3. **Weight update (`optimizer.step`)**

   Adam keeps two moments (first and second) per parameter, and mixed-precision training also stores a separate FP32 master copy of the weights so that small updates aren't lost to rounding.

Adding it up, each parameter needs 16B, and the total memory (VRAM) required for training comes to <u>**about 2.8TB + $\alpha$**</u>.

| What each parameter needs | Dtype | Per parameter | GPT-3 175B |
| --- | --- | --- | --- |
| Weights | FP16 | 2B | 350.5GB |
| Gradients | FP16 | 2B | 350.5GB |
| Adam first and second moments | FP32 × 2 | 8B | 1,402.0GB |
| FP32 master weights | FP32 | 4B | 701.0GB |
| **Total** |  | **16B** | **About 2,804GB (≈ 2.8TB)** |
| activation cache | FP16 | 2B | $+\, \alpha$ |

> 🤔 The LoRA paper reports the training VRAM for full fine-tuning of GPT-3 175B as **1.2TB**. That's smaller than our calculation above (2.8TB); since the paper doesn't give a breakdown, it probably uses a different precision or way of storing the optimizer state.

### 2.3. Model Storage / Deployment

With full fine-tuning, the weight update learned for each downstream task ($\Delta\Phi$) is as large as the original model.

$$
|\Delta\Phi| = |\Phi_0|
$$

So a single downstream task needs a **350GB** checkpoint just for the weights, and 100 tasks need **about 35TB**. Switching tasks also means swapping out the entire 350GB model each time, so the cost of switching is high too.

In short, full fine-tuning isn't realistically feasible, so we needed a way to fine-tune efficiently. That's where <u>**PEFT (Parameter Efficient Fine Tuning)**</u> came in.

## 3. Problems With Earlier PEFT Methods

PEFT methods share a common approach: for each downstream task, train and store only a small number of parameters, and <u>**keep the pretrained weights frozen**</u>.

![Transformer block diagrams comparing which parts are frozen and which are trained in Adapter Tuning, Prefix Tuning, and Prompt Tuning](./image/peft-methods-overview.png)

The representative ones are **adding adapter layers (Adapter Tuning)** and **optimizing the input-layer activations (Prefix/Prompt Tuning)**. Unfortunately, both have their own problems.

### 3.1. Adapter Layers Introduce Inference Latency

> 🤔 There are several kinds of adapter tuning, but we'll only look at the originally proposed design that adds two adapter layers to each Transformer block (Houlsby et al. (2019)) and the one that adds a single adapter layer plus a layer norm (Lin et al. (2020)).

The adapter approach inserts a small bottleneck layer between Transformer blocks.

![A Transformer layer with two adapters inserted, and the inside of an adapter layer made of down-project → nonlinearity → up-project](./image/adapter-layer-architecture.png)

This makes it lightweight, with <u>**less than 1% of the original parameters**</u>, and accordingly <u>**few FLOPs**</u>, so it looks problem-free.

However, LLMs rely on hardware parallelism to keep latency low, and adding adapters gives each layer two more small layers that must be passed through <u>**sequentially**</u>, so you have to wait for that extra computation. This problem is even more pronounced in a realistic setting where the batch size is 1.

![Table comparing forward-pass inference latency (ms) of Fine-Tune/LoRA versus AdapterL and AdapterH on GPT-2 medium across batch sizes and sequence lengths](./image/adapter-inference-latency-table.png)

From the first column onward, the table goes <u>**large batch size and long input**</u> → <u>**medium batch size and medium input**</u> → <u>**small batch size and short input**</u>, and each column compares the inference time of full fine-tuning and LoRA against the adapter approaches.

You can see that as the batch shrinks, <u>**inference time increases by +20.7% and +30.3% compared with full fine-tuning and LoRA**</u>.

> 🤔 **Why do full fine-tuning and LoRA have the same inference time?**
>
> We haven't covered LoRA yet, but at deployment LoRA can merge the learned weights into the original pretrained weights ($W = W_0 + BA$), which makes its structure identical to the original model.
>
> Since no layers are added, full fine-tuning and LoRA have no choice but to share the same inference time.

![Heatmaps of the inference latency increase for AdapterH and AdapterL by bottleneck size r, batch size, and sequence length](./image/adapter-latency-heatmap.png)

The heatmap above shows inference time measured separately over a grid search of batch size (1\~32), sequence length (128/256/512), and bottleneck size $r$ (0/10/100/250). As a result, <u>**in an online-like setting with batch\_size=1 and short sequences, it reportedly could be more than 30% slower.**</u>

That's because with a large batch, big matrix multiplications take up most of the time and bury the adapter's small operations, but with a batch of 1 the GPU sits idle, so **the mere existence of one more layer** shows up directly in the time.

This problem was even more visible with sharding, which splits a model across multiple GPUs. Adding layers makes the model deeper, which in turn requires more GPU synchronization operations such as `AllReduce` and `Broadcast`.

### 3.2. Directly Optimizing the Prompt is Hard

Like adapter tuning, <u>**prefix/prompt tuning**</u> freezes the pretrained weights, but it places <u>**trainable vectors**</u> at the front of the sequence so that, during self-attention, the real input tokens attend to these <u>**trainable virtual tokens**</u>.

![Prefix Tuning prepends P_k and P_v to the Keys and Values at every layer, while Prompt Tuning prepends P_1, P_2, P_3 to the input tokens](./image/prefix-prompt-tuning-architecture.png)

1. **Problem 1: It's hard to optimize.**

   Increasing the number of trainable parameters doesn't improve performance; it actually makes it worse.

   ![Table of trainable parameter counts and WikiSQL and MNLI-m performance for PrefixEmbed and PrefixLayer on GPT-3 by hyperparameters l_p and l_i](./image/prefix-tuning-param-scaling.png)

   > 📌 **PrefixEmbed refers to prompt tuning, and PrefixLayer refers to prefix tuning.**

   - On the WikiSQL dataset, PrefixEmbed drops from <u>**63.1**</u> at $l_p = 256$ to <u>**55.9**</u> at $l_p = 512$,
   - and PrefixLayer drops from <u>**70.1**</u> at $l_p=8,\ l_i=8$ to <u>**64.9**</u> at $l_p=64,\ l_i=0$.

2. **Problem 2: The sequence length available for the actual task shrinks.**

   In prefix/prompt tuning, the trainable vectors occupy slots at the front of the sequence inside attention, just like real tokens. And since there is an upper limit on how many positions a model can handle, the slots the trainable vectors use can reduce the slots available for real input.

   - **Key concept: Positional Embedding**

     GPT-2 and GPT-3 use a **learned absolute positional embedding** to solve the loss of positional information caused by self-attention's parallel processing. The size of this positional embedding, i.e. the sequence length, is fixed at pretraining time: GPT-2 is trained with <u>**1,024**</u> positions and GPT-3 with <u>**2,048**</u>.

   1. **Prompt tuning: the trainable vectors are treated as input tokens**

      In prompt tuning, the soft prompt $P_1, \dots, P_{l_p}$ is attached in front of the input embeddings and **passes through every layer, from the first to the last, exactly like real tokens.** So naturally it is assigned positional embeddings just like the input embeddings.

      $$
      \underbrace{P_1, \dots, P_{l_p}}_{\text{positions } 0 \sim l_p-1}, \ \underbrace{x_1, \dots, x_n}_{\text{positions } l_p \sim l_p+n-1}
      $$

      Since the real input starts at position $l_p$, the usable length is at most $L_{max} - l_p$.

   2. **Prefix tuning: the trainable vectors aren't input, but they still take up slots in attention**

      Prefix tuning doesn't attach anything to the input. Instead, it works by prepending $P_k$ and $P_v$ **to the Key/Value lists at every layer**.

      $$
      K' = \begin{bmatrix} P_k \\ XW_k \end{bmatrix} \in \mathbb{R}^{(l_p+n) \times d}, \qquad V' = \begin{bmatrix} P_v \\ XW_v \end{bmatrix} \in \mathbb{R}^{(l_p+n) \times d}
      $$

      In other words, the number of tokens whose similarity is computed against $Q$ (i.e. the $K$s) grows by $l_p$, and the number of tokens multiplied by the attention weights (i.e. the $V$s) also grows by $l_p$. So although a prefix isn't an "input token" itself, in the structure of self-attention <u>**it takes up one slot each, exactly like an input token**</u>. This is exactly why the original paper calls the prefix <u>**"virtual tokens"**</u>.

      ![Comparison of how, in normal generation, the cache length becomes the next token's position, while in prefix tuning the prefix cache length shifts the input tokens' position_ids](./image/kv-cache-vs-prefix-position-ids.png)

      - In Hugging Face's widely used `peft` implementation, the prefixes for all layers, i.e. $P_k$ and $P_v$, are pulled out before the forward pass begins and passed along (`outputs.past_key_values`) in the form of <u>**a Key/Value cache for an already-processed leading segment**</u>.
      - And GPT-2 is implemented to check the cache length before embedding the input. `modeling_gpt2.py` contains code like this.

        ```py
        past_seen_tokens = cache.get_seq_length() if cache is not None else 0   # = l_p
        position_ids = torch.arange(inputs_embeds.shape[1]) + past_seen_tokens  # l_p, l_p+1, ...
        position_embeds = self.wpe(position_ids)
        hidden_states = inputs_embeds + position_embeds
        ```

        In the normal generation flow without peft, the previously processed tokens are what get computed into K and V, so the rule **"cache length = position number of the next token"** is entirely justified. Every value in the cache really is a token that occupied an earlier slot.

        But `peft` stores every layer's prefix in the cache, and the GPT-2 implementation can't tell whether the cache was produced by real earlier tokens or by a prefix. It just sees $l_p$ entries in the cache and starts the real tokens' position numbers at $l_p$ instead of $0$. **At the very moment the positional embedding is added to the input, the numbers are already shifted.**

      > 🤔 **So depending on the implementation, could we avoid losing sequence length?**
      >
      > Yes, exactly. Since a prefix is a vector with no position, if you modify the implementation so that the KV cache length isn't added to the input positions, and number the real tokens from 0 yourself, you can avoid losing sequence length.

To sum up, adapter-tuning PEFT had the problem of <u>**inference latency**</u>, and prefix/prompt-tuning PEFT had the problems that it is <u>**hard to optimize**</u> and that <u>**the effective input sequence gets shorter**</u>.

Above all, depending on the downstream task these methods couldn't match full fine-tuning, creating a <u>**trade-off between efficiency and quality**</u>.

![Table of WikiSQL, MNLI-m, and SAMSum performance for Fine-Tune, BitFit, PreEmbed, PreLayer, Adapter, and LoRA on GPT-3 175B](./image/peft-tradeoff-gpt3-table.png)

To solve all of the problems above, a method has to satisfy the following conditions.

- There must be no <u>**layers added sequentially**</u>,
- its <u>**inference cost**</u> must be the same as full fine-tuning,
- <u>**performance must improve as the parameter count grows**</u>,
- and it must not affect the <u>**input sequence length**</u>.

## 4. LoRA's Approach

In full fine-tuning, as in the equation below, we update the initial weights $\Phi_0$ so as to maximize the probability of outputting the correct answer $y$ given the input $x$.

$$
\max_{\Phi} \sum_{(x,y)\in Z} \sum_{t=1}^{|y|} \log P_{\Phi}(y_t \mid x, y_{<t})
$$

But as we saw in Section 2, this is very inefficient. So the researchers approached it with the idea: what if we could split the fine-tuned weights into the pretrained weights $\Phi_0$ and their update $\Delta\Phi$, and then encode that $\Delta\Phi$ with a much smaller set of parameters $\Theta$ ($|\Theta| \ll |\Phi_0|$)?

$$
\max_{\Theta} \sum_{(x,y)\in Z} \sum_{t=1}^{|y|} \log p_{\Phi_0 + \Delta\Phi(\Theta)}(y_t \mid x, y_{<t})
$$

As a result, they showed that for GPT-3 175B the size of $\Theta$, $|\Theta|$, can be as small as **0.01%** of the size of the initial weights $|\Phi_0|$. Let's look at how that's possible.

### 4.1. Low-Rank-Parameterized Update Matrices

A neural network is made of dense layers in which every input node of one layer is connected to every output node of the next. But in earlier work by Dr. Aghajanyan ([Aghajanyan et al. (2020)](https://arxiv.org/pdf/2012.13255)), it was found that <u>**the dimensions that actually matter for boosting a model's performance during fine-tuning are not all $D$ dimensions, but only a few of them**</u>.

For example, if full fine-tuning gives 85% accuracy, the experiment asked: to reach 90% of that, i.e. 76.5% accuracy, <u>**how large is the essential subspace $d$ (the intrinsic dimension) within the $D$-dimensional space of all parameters laid out in a row**</u>?

![Table of estimated d90 intrinsic dimensions on MRPC and QQP for BERT and RoBERTa models (SAID, DID)](./image/intrinsic-dimension-table.png)

RoBERTa-Large has about 355 million parameters, yet it reached <u>**90% of full fine-tuning performance with only about 200 degrees of freedom**</u>.

In addition, they claimed that <u>**as pretraining progresses**</u>, i.e. as more parameter updates happen within a single pretraining run, <u>**the intrinsic dimension tends to decrease**</u>, and that when they measured the intrinsic dimension of models of different sizes after the same number of update steps, <u>**larger models tended to have lower intrinsic dimensions**</u>.

![Graph showing the d90 intrinsic dimension for each dataset decreasing as RoBERTa-Base pretraining updates progress](./image/intrinsic-dimension-pretraining-trajectory.png)

![Graph showing that pretrained models with more parameters have a lower d90 intrinsic dimension on MRPC](./image/intrinsic-dimension-vs-model-size.png)

So Aghajanyan et al. showed that <u>**adaptation requires very few degrees of freedom**</u> (the intrinsic dimension). Inspired by this, LoRA assumes that the update $\Delta W$ of each weight matrix also <u>**has its information concentrated in a small number of directions (a low intrinsic rank)**</u>, and factors the weight update $\Delta W$ into a low-rank form.

$$
W_0 + \Delta W = W_0 + BA, \quad W_0 \in \mathbb{R}^{d \times k},\ B \in \mathbb{R}^{d \times r},\ A \in \mathbb{R}^{r \times k},\ r \ll \min(d, k)
$$

> 🤔 **What does it mean for information to sit in a small number of directions? And why does that let us factor it?**
>
> Let's think of a matrix as a kind of function that turns an input vector into an output vector. For example, suppose we have the following matrix and vector.
>
> $$
> M = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 3 & 6 & 9 \end{bmatrix} \qquad  x = (x_1, x_2, x_3)
> $$
>
> 1. Matrix × vector
>
>    When you multiply the matrix $M$ by the vector $x$, each component of the output is the dot product of a row of $M$ with $x$.
>
>    $$
>    Mx= \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 3 & 6 & 9 \end{bmatrix}
>    \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}
>    =
>    \begin{bmatrix} 1 \cdot x_1 + 2 \cdot x_2 + 3 \cdot x_3 \\ 2 \cdot x_1 + 4 \cdot x_2 + 6 \cdot x_3 \\ 3 \cdot x_1 + 6 \cdot x_2 + 9 \cdot x_3 \end{bmatrix}
>    \\
>    =
>    \begin{bmatrix}
>    1 \times (x_1 + 2x_2 + 3x_3)
>    \\ 2 \times (x_1 + 2x_2 + 3x_3)
>    \\ 3 \times (x_1 + 2x_2 + 3x_3) \end{bmatrix}
>    $$
>
>    If we substitute $s$ for the common term $x_1 + 2x_2 + 3x_3$, the output can be rewritten like this.
>
>    $$
>    Mx = \begin{bmatrix} s \\ 2s \\ 3s \end{bmatrix}
>    $$
>
> 2. Since all three components share $s$, we can pull it out.
>
>    $$
>    \begin{bmatrix} s \\ 2s \\ 3s \end{bmatrix} = s \times \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix} = (x_1 + 2x_2 + 3x_3) \times \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}
>    $$
>
> 3. Looking at the expression again, whatever the input, the output is a multiple of $(1,2,3)$.
>
>    | Input $x$ | $s = x_1 + 2x_2 + 3x_3$ | Output $Mx$ |
>    | --- | --- | --- |
>    | $(1, 0, 0)$ | 1 | $(1, 2, 3) = 1 \times (1, 2, 3)$ |
>    | $(0, 1, 0)$ | 2 | $(2, 4, 6) = 2 \times (1, 2, 3)$ |
>    | $(1, 1, 1)$ | 6 | $(6, 12, 18) = 6 \times (1, 2, 3)$ |
>    | $(3, 0, -1)$ | 0 | $(0, 0, 0) = 0 \times (1, 2, 3)$ |
>
>    In other words, no matter which point in 3D space the input is, the output always lands **on the <u>line</u> through $(1, 2, 3)$**. It's just like $y = 2x$: whatever input $x$ comes in, the output lands on the line through $(0,0)$ and $(1,2)$.
>
> So although $M$ is a $3 \times 3$ matrix, in practice it is <u>**a matrix that sends every input in only one direction**</u>, and how far it goes depends on <u>**the size of the input**</u>. In other words, it's a matrix with only one direction. And the number of such directions is called the <u>**rank**</u>. A matrix like this can be decomposed as follows.
>
> $$
> M = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix} \begin{bmatrix} 1 & 2 & 3 \end{bmatrix}
> $$
>
> So the idea was: if $\Delta W$ is <u>**rank-deficient**</u>, couldn't we <u>**decompose it into two smaller matrices**</u>? And wouldn't that make parameter-efficient fine-tuning possible?

Then, during training, $W_0$ is frozen and only $A$ and $B$ are trained, which realizes PEFT.

$$
h = W_0 x + \Delta W x = W_0 x + BAx
$$

![LoRA structure: the pretrained weights W are frozen, and the output passed through A (Gaussian init) and B (zero init) with rank r is added to produce h](./image/lora-reparameterization.png)

> 📌 **NOTE**
>
> - **Initialization:** $A$ is initialized with random Gaussian values and $B$ with zeros.
>
>   → At the start of training $\Delta W = BA = 0$, so <u>**training starts out identical to the original model**</u>.
>
> - **Scaling:** $\Delta W x$ is multiplied by $\frac{\alpha}{r}$.
>
>   - **Correcting the update size as the rank changes:** Increasing the rank ($r$) can grow the magnitude of values in the sums and dot products of the low-rank matrices ($B$, $A$); multiplying by $\frac{1}{r}$ dampens the change in output scale caused by changing $r$.
>   - **Less hyperparameter tuning:** When using Adam, if you fix $α$ and only adjust $r$, you can keep experimenting without significantly changing the learning rate you had already tuned.
>   - **Controlling adaptation strength (contribution):** $α$ acts as a constant that sets the relative strength of the update ($\Delta W$) added to the original weights ($W_0$); increasing $α$ strengthens the LoRA adapter's influence, and decreasing it weakens it.
>
>   In typical experiments, $\alpha$ is reportedly kept at a fixed value (`16` or `32`) while only $r$ is varied to compare performance.

The adapter tuning and prefix/prompt tuning methods we looked at earlier ended up converging, as you grow the trainable parameters, to an MLP and to a model that can't accept long inputs, respectively.

But LoRA is different. If you apply <u>**LoRA adapters**</u> to every weight matrix and also fine-tune every bias, then by setting $r$ to the rank of the pretrained weight matrices you can <u>**roughly recover the expressiveness of full fine-tuning**</u>.

> 📌 **NOTE**
>
> With $B \in \mathbb{R}^{d \times r}$ and $A \in \mathbb{R}^{r \times k}$, if $r = \min(d, k)$ then $BA$ can represent any $d \times k$ matrix, so applying it to every weight matrix and bias makes <u>**the space LoRA can explore the same as full fine-tuning**</u>.
>
> That said, because the initialization and the $\frac{\alpha}{r}$ scaling differ, there's no guarantee that the training outcome and performance will also be the same!
>
> ![Table of E2E NLG validation loss and metrics for GPT-2 Medium as the LoRA rank r goes from 1 to 1024](./image/lora-rank-gpt2-e2e.png)
>
> The table above measures performance while increasing the rank $r$ up to GPT-2 Medium's $d_{model} = 1024$. Of course, since LoRA is attached only to $W_q$ and $W_v$, it doesn't have the same expressiveness as full fine-tuning, but it's still enough to show that raising $r$ doesn't make performance go up!

And above all, a big advantage is that there's <u>**no inference latency**</u>. After LoRA fine-tuning, if you multiply the low-rank matrices $A$ and $B$, add the result to the original weight matrix $W_0$, and deploy that, no extra layers are created and you can run inference just as you did with the original model.

$$
W = W_0 + BA
$$

Even if you need to switch to another downstream task, you simply subtract $BA$ from $W$ and add a pre-trained $B', A'$.

$$
W' = W - BA + B'A'
$$

### 4.2. Applying LoRA to Transformer

- **So <u>where</u> should we attach LoRA?**

  LoRA can actually be attached to any weight matrix in a neural network. In a Transformer in particular, there are **4** weight matrices in self-attention ($W_q, W_k, W_v, W_o$) and **2** in the FFN; the paper didn't attach LoRA to the FFN and ran its experiments with LoRA on self-attention only.

  ![Table of WikiSQL and MultiNLI accuracy on GPT-3 when the trainable parameter budget is fixed at 18M and the weight types LoRA is attached to (W_q, W_k, W_v, W_o) are varied](./image/lora-weight-type-ablation.png)

  When they limited the trainable parameter budget on GPT-3 175B to 18M and experimented, putting it all on $W_q$ or $W_k$ alone hurt performance badly, while attaching LoRA to **both $W_q$ and $W_v$** worked best. So we can conclude that **since rank 4 alone captures enough of the information in $\Delta W$, it's better to give small ranks to several weight types than a large rank to one**.

- **So what <u>rank</u> should we assign?**

  ![Table of WikiSQL and MultiNLI accuracy on GPT-3 by weight type and rank r (1, 2, 4, 8, 64)](./image/lora-rank-ablation.png)

  Surprisingly, the table shows that even $r=1$ on $W_q, W_v$ or on $W_q, W_k, W_v, W_o$ gives sufficiently competitive performance. In other words, **$\Delta W$ has** <u>**a very small intrinsic rank**</u>.

  > 📌 **But a small $r$ doesn't suit every downstream task.**
  >
  > The authors argue that if the pretraining language differs from the language of the downstream task, it may be better to retrain the whole model ($r = d_{model}$).

- **Why does the score hold up even with a small rank?**

  At the start of Section 4, we said the LoRA authors made this hypothesis.

  > ***"Inspired by this, we hypothesize the updates to the weights also have a low "intrinsic rank" during adaptation."***

  Unpacking that: ***they assumed that $\Delta W$ has a low intrinsic rank, which means the directions of the update actually involved in fine-tuning the model are not as many as $d_{model}$, but far fewer.***

  > 🤔 As an analogy,
  >
  > Full fine-tuning moves <u>**12,288**</u> equalizer sliders **freely in any combination**, while LoRA turns **only $r$ preset knobs**, each of which moves many sliders at once.
  >
  > ![Photo of a sound engineer operating the sliders of a mixing console in a concert hall control room](./image/mixing-console-equalizer.png)
  >
  > So **how many knobs are enough for the changes fine-tuning needs?**

  To test this hypothesis, we can compute how much the A or B matrices of a LoRA fine-tuned with a small rank and one fine-tuned with a large rank overlap in direction. To that end, the authors asked this question.

  > ***"how much of the subspace spanned by the top $i$ singular vectors in $U_{A_{r=8}}$ (for $1 ≤i≤8$) is contained in the subspace spanned by top $j$ singular vectors of $U_{A_{r=64}}$ (for $1 ≤j ≤64$)?"***
  >
  > ***"How much of the space formed by the top $i$ directions of $r=8$ lies inside the space formed by the top $j$ directions of $r=64$?"***

  To answer it, they computed a quantitative score with the formula below. The formula condenses into a single number how much the top $i$ directions of $r=8$ are contained in the space formed by the top $j$ directions of $r=64$.

  $$
  \phi(A_{r=8}, A_{r=64}, i, j) = \frac{\lVert U_{A_{r=8}}^{i\top} U_{A_{r=64}}^{j} \rVert_F^2}{\min(i, j)} \in [0, 1]
  $$

  In other words, $\phi(1, j)$ measures how much the top direction of $r=8$ is contained **within the entire $j$-dimensional space**.

  ![Heatmaps of the subspace similarity φ between the top singular vectors of A_r=8 and A_r=64 for ΔW_q and ΔW_v](./image/subspace-similarity-heatmap.png)

  - The overlap between 'the direction in the $r=8$ LoRA's A matrix that changes the input the most ($i=1$)' and 'every space spanned by the top $j$ directions of the $r=64$ LoRA's A matrix' is always 0.5 or higher.

    - This means the single direction that matters most to the $r=8$ LoRA fine-tuning overlaps with the space built by the $r=64$ LoRA fine-tuning, and that adding more directions doesn't increase that overlap any further.

  - Conversely, the overlap between 'the direction in the $r=64$ LoRA's A matrix that changes the input the most ($j=1$)' and 'every space spanned by the top $i$ directions of the $r=8$ LoRA's A matrix' is always 0.5 or higher.

    - This means the $r=8$ fine-tuning also found the direction that matters most to the $r=64$ fine-tuning.

  - And the plot gets darker toward the bottom right. That means even if you let $\Delta W$ have a higher rank, the number of overlapping directions doesn't grow.

  So the authors conclude that whether the rank is set low or high, the <u>**one top direction**</u> found by both runs is what the downstream task really needs, and the remaining directions are likely noise accumulated during training. That's why even $r=1$ could get close to full fine-tuning performance.

### 4.3. How Much Do the Trainable Parameters Shrink?

Let's calculate how much the trainable parameters and memory requirements shrink, using the example of applying LoRA with **$r=4$** to **$W_q, W_v$** of **GPT-3 175B** ($d_{model} = 12288$, 96 layers).

1. **Size of one pretrained matrix**

   - $W_q$ is the matrix that turns a $d_{model}$-dimensional input into a $d_{model}$-dimensional query.
   - It is split into multiple heads, but the paper treats it as a single $d_{model} \times d_{model}$ matrix.
   - $d = k = 12{,}288$ → $150{,}994{,}944$ parameters

2. **Size of the LoRA attached to $W_q$, $W_v$**

   - $B \in \mathbb{R}^{12{,}288 \times 4}$: $49{,}152$ parameters
   - $A \in \mathbb{R}^{4 \times 12{,}288}$: $49{,}152$ parameters
   - Sum: $r(d + k) = 4 \times (12{,}288 + 12{,}288) =$ <u>**98,304 parameters**</u> → $\frac{1}{1,536}$ of the original matrix.

3. **Size of one layer**

   - Frozen: $W_q + W_v =$ about **300 million** ($301{,}989{,}888$)
   - Trainable: 2 LoRA pairs = about **200 thousand** (**$196{,}608$**)

     ![Size comparison in one GPT-3 175B layer between the frozen W_q and W_v (150,994,944 each) and the trainable LoRA B and A (98,304 each)](./image/lora-params-per-layer.png)

4. **Whole model**

   - $\hat{L}_{LoRA}$: the number of weight matrices with LoRA attached

     $$
     \hat{L}_{LoRA} = 96 \text{ layers} \times 2 (W_q, W_v) = 192
     $$

   - $\Theta$: the $A$ and $B$ of every matrix with LoRA attached.
   - $|\Theta|$: the number of parameters in $\Theta$.

     $$
     \Theta = \{A_1, B_1, A_2, B_2, \dots, A_{\hat{L}}, B_{\hat{L}}\}
     $$

     $$
     |\Theta| = 2 \times \hat{L}_{LoRA} \times d_{model} \times r\\
     2 \times 192 \times 12{,}288 \times 4 = 18{,}874{,}368
     $$

   - LoRA trains about <u>**19 million**</u> parameters.

5. **Relative to the whole model**

   - About **0.011%** of GPT-3 175B's 175,255.8M total trainable parameters → about **1/9,300.**
   - Stored in FP16 (2 bytes), that's $18{,}874{,}368 \times 2 \approx 37.7\text{MB}$ → you only need to store this weight file for each downstream task.

## 5. Experimental Results

### 5.1. Matches or Beats Full Fine-Tuning

1. **NLU: GLUE average**

   ![Table of per-task GLUE performance for Fine-Tune, BitFit, Adapter, and LoRA on RoBERTa base and large and DeBERTa XXL](./image/glue-results.png)

   - RoBERTa base: FT 125M → **86.4** / LoRA 0.3M → **87.2**
   - RoBERTa large: FT 355M → **88.9** / LoRA 0.8M → **89.0**
   - DeBERTa XXL: FT 1.5B → **91.1** / LoRA 4.7M → **91.3**

   > 🤔 **GLUE (General Language Understanding Evaluation)**
   >
   > A benchmark that bundles several datasets to comprehensively evaluate a model's **natural language understanding (NLU)**. It originally has 9 tasks, of which the LoRA paper uses 8. **MNLI** and **RTE**, which we saw in Section 1, are also GLUE tasks.
   >
   > | Task | What it evaluates | Output | Metric |
   > | --- | --- | --- | --- |
   > | MNLI | Relationship between two sentences (entailment/contradiction/neutral) | 3-class classification | Accuracy |
   > | SST-2 | Sentiment of a movie review sentence (positive/negative) | 2-class classification | Accuracy |
   > | MRPC | Whether two sentences mean the same thing (paraphrase) | 2-class classification | Accuracy |
   > | CoLA | Whether a sentence is grammatically acceptable | 2-class classification | Matthew's correlation |
   > | QNLI | Whether a sentence contains the answer to a question | 2-class classification | Accuracy |
   > | QQP | Whether two questions are the same question (Quora) | 2-class classification | Accuracy |
   > | RTE | Whether the premise entails the hypothesis | 2-class classification | Accuracy |
   > | STS-B | How similar two sentences are in meaning (score) | Regression | Pearson correlation |
   >
   > - **GLUE average (Avg.)**: the simple mean of the 8 task scores. The metric differs by task, but higher is better for all of them.
   > - Since most tasks are **classification**, it's mainly used to evaluate BERT-family encoder models (RoBERTa, DeBERTa).

2. **NLG: GPT-2 Medium, E2E BLEU**

   ![Table of E2E NLG Challenge performance for Fine-Tune, Adapter, PreLayer, and LoRA on GPT-2 Medium and Large](./image/e2e-nlg-results.png)

   - GPT-2 M: FT 354.92M → **68.2** / LoRA 0.35M → **70.4**
   - GPT-2 L: FT 774.03M → **68.5** / LoRA 0.77M → **70.4**

   > 🤔 **E2E NLG Challenge (End-to-End Natural Language Generation)**
   >
   > A dataset that evaluates **natural language generation (NLG): turning structured data into natural-language sentences** (data-to-text). It covers the restaurant domain, with about 42,000 train, 4,600 val, and 4,600 test examples.
   >
   > The input lists restaurant information as `attribute[value]` pairs, and the output is a sentence that describes it naturally.
   >
   > **Example:**
   >
   > - **Input:** `name[The Mill], eatType[pub], food[Italian], area[riverside], familyFriendly[yes]`
   > - **Output:** *The Mill is a family-friendly pub by the riverside that serves Italian food.*
   >
   > Because the same input can have **multiple reference sentences**, it is evaluated with 5 metrics that compare the generated sentence against multiple references (higher is better for all).
   >
   > - **BLEU**: how many of the generated sentence's n-grams appear in the references (precision-oriented)
   > - **NIST**: a variant of BLEU that gives more weight to **rare, informative n-grams** than to common ones
   > - **METEOR**: based on word alignment; also credits stem and synonym matches and reflects recall
   > - **ROUGE-L**: based on the **longest common subsequence (LCS)** with the reference
   > - **CIDEr**: measures n-gram agreement with multiple references, weighted by TF-IDF
   >
   > The LoRA paper evaluated this dataset with GPT-2, following the experimental setup of the Prefix-Tuning paper (Li & Liang, 2021) as is.

3. **GPT-3 175B**

   ![Table of WikiSQL, MNLI-m, and SAMSum performance for various adaptation methods on GPT-3 175B](./image/gpt3-175b-results.png)

   - WikiSQL: FT **73.8** / LoRA 4.7M **73.4**, 37.7M **74.0**
   - MNLI-m: FT **89.5** / LoRA 4.7M **91.7**
   - SAMSum (R1/R2/RL): FT 52.0/28.0/44.5 / LoRA 4.7M **53.8/29.8/45.9**

### 5.2. Training Efficiency Comparison

| Item | Full FT | LoRA |
| --- | --- | --- |
| Trainable parameters | 175B | 4.7M \~ 37.7M (up to 10,000× ↓) |
| Training VRAM | 1.2TB | 350GB (3× ↓) |
| Checkpoint | 350GB | 35MB |
| Training throughput (per V100) | 32.5 tokens/s | 43.1 tokens/s (25% ↑) |
| Inference latency | Baseline | **None added** |

## 6. So How Do You Use It in Code?

1. **Training config**

   ```py
   CONFIG = {
       # Data and model
       'model_name': 'beomi/KcELECTRA-base',
       'max_length': MAX_IN,  # Max number of input tokens (including [CLS], [SEP])
       'seed': SEED,  # Fixes the initial values of the classification head and LoRA matrices, the train shuffle order, and dropout
       # None means the transformers default (SDPA). SDPA on MPS doesn't support dropout during training and raises an error, so switch to eager on MPS only
       'attn_implementation': 'eager' if DEVICE.type == 'mps' else None,
       # Training settings
       'epochs': 3,
       'train_batch_size': 32,
       'eval_batch_size': 128,  # Number of reviews fed at once when predicting val and test
       'group_by_length': True,  # Groups reviews of similar length into a training batch to reduce [PAD] (2-2)
       'warmup_ratio': 0.1,  # Fraction of total steps over which the learning rate rises from 0 to its max; afterwards it decays linearly to 0
       'weight_decay': 0.01,
       'logging_steps': 100,  # Interval (in steps) for logging train loss
       'best_metric': 'macro_f1',  # Measured on val every epoch; keeps the model from the best epoch
       'learning_rate': 5e-4,  # Max learning rate
       # Only the settings used by LoRA PEFT
       'lora': {'r': 8, 'lora_alpha': 16, 'lora_dropout': 0.1, 'target_modules': ['query', 'value']},
   }
   ```

2. **Defining the model:** `from_pretrained()`, `get_peft_model()`, `LoraConfig()`

   ```py
   def build_model(method: str, config: dict, id2label: dict[int, str]):
       """Loads the pretrained model as a classification model"""
       transformers.set_seed(config['seed'])  # Makes the random initial values of the classification head and LoRA matrices the same across the three methods
       verbosity, show_bar = transformers.logging.get_verbosity(), transformers.logging.is_progress_bar_enabled()
       transformers.logging.set_verbosity_error()  # Hides the loading warning about a newly created classification head, and the progress bar
       transformers.logging.disable_progress_bar()

       try:
           # Load the model
           model = AutoModelForSequenceClassification.from_pretrained(
               config['model_name'], num_labels=len(id2label), id2label=id2label,
               label2id={name: label for label, name in id2label.items()}, attn_implementation=config['attn_implementation'])
       finally:
           transformers.logging.set_verbosity(verbosity)
           if show_bar:
               transformers.logging.enable_progress_bar()

       # SEQ_CLS: peft freezes the original weights and trains the classification head (classifier) alongside via modules_to_save
       # Turn CONFIG into a LoraConfig
       model = get_peft_model(model, LoraConfig(task_type=TaskType.SEQ_CLS, **config['lora']))

       return model
   ```

3. **Training**: `Trainer()`, `Trainer.train()`, **Saving:** `model.save_pretrained()`

   ```py
   def save_trainable(model, save_dir: Path) -> float:
       """Saves only the trained parameters to save_dir and returns the total size (MB) of the saved weight files (.safetensors)."""
       save_dir.mkdir(parents=True, exist_ok=True)
       if isinstance(model, peft.PeftModel):
           model.save_pretrained(save_dir)  # Saves only the LoRA matrices, the classification head (modules_to_save), and the adapter config

       return sum(path.stat().st_size for path in save_dir.glob('*.safetensors')) / 1024**2

   def train_model(model, train_data: list[dict], val_data: list[dict], tokenizer, args: TrainingArguments,
                   save_dir: Path) -> dict:
       """Trains with Trainer and returns the model from the epoch with the best val macro F1, along with training cost and history.
       The result without the model is also saved to save_dir/train_result.json."""
       trainable, total = count_parameters(model)

       # Define the Trainer
       trainer = Trainer(model=model, args=args, train_dataset=train_data, eval_dataset=val_data,
                         data_collator=DataCollatorWithPadding(tokenizer), compute_metrics=compute_metrics)
       on_cuda = args.device.type == 'cuda'

       if on_cuda:
           torch.cuda.reset_peak_memory_stats()  # Trainer has already moved the model to the GPU, so the peak includes the model weights too

       # Train
       output = trainer.train()

       result = {
           'trainable_params': trainable,
           'total_params': total,
           'train_runtime': output.metrics['train_runtime'],  # seconds
           'peak_memory_gb': torch.cuda.max_memory_allocated() / 1024**3 if on_cuda else None,
           'saved_mb': save_trainable(trainer.model, save_dir),
           'best_val_macro_f1': trainer.state.best_metric,
           'history': trainer.state.log_history,  # Train loss per step and val metrics per epoch
       }

       (save_dir / 'train_result.json').write_text(json.dumps(result, ensure_ascii=False, indent=1), encoding='utf-8')

       # Move the model to the CPU and delete the trainer holding the optimizer state, so they don't leak into the next method's GPU memory measurement
       model = trainer.model.cpu()
       model.zero_grad(set_to_none=True)
       shutil.rmtree(args.output_dir, ignore_errors=True)  # checkpoint folder
       del trainer
       gc.collect()
       if on_cuda:
           torch.cuda.empty_cache()
       return {**result, 'model': model}
   ```

4. **Loading and merging weights:** `PeftModel.from_pretrained()`, `merge_and_unload()`

   ```py
   from peft import PeftModel

   base = AutoModelForSequenceClassification.from_pretrained(model_name, num_labels=2)

   # Pretrained model + adapter
   model = PeftModel.from_pretrained(base, "rte-lora-adapter")

   # Merge as W = W0 + (alpha/r)BA
   merged = model.merge_and_unload()
   ```

5. **Inference**: redefine `Trainer()` with evaluation data, `Trainer.predict()`

   ```py
   def evaluate_model(model, data: list[dict], tokenizer, args: TrainingArguments, label_ids: list[int]) -> dict:
       """Predicts on data (usually test) and returns metrics, the confusion matrix, per-review predicted labels, and inference speed.
       label_ids sets the order of the per-label metrics and the confusion matrix."""
       # args has per-epoch evaluation enabled, so eval_dataset is required. We don't train, so it's only used for predict
       # With group_by_length on, prediction batches are also grouped by length and preds come out in a different order from data, so turn it off for prediction
       args = dataclasses.replace(args, **length_grouping_args(False))
       trainer = Trainer(model=model, args=args, eval_dataset=data, data_collator=DataCollatorWithPadding(tokenizer))
       # The first prediction includes time spent preparing first-time computations and unseen tensor shapes, so predict once first and time the second run
       trainer.predict(data)
       output = trainer.predict(data)
       labels, preds = output.label_ids, output.predictions.argmax(axis=-1)
       assert (labels == np.array([row['labels'] for row in data])).all(), 'preds are not in the same order as data'
       precision, recall, f1, support = precision_recall_fscore_support(labels, preds, labels=label_ids, zero_division=0)
       return {
           'accuracy': float(accuracy_score(labels, preds)),
           'macro_precision': float(precision.mean()),  # Simple mean over the three labels
           'macro_recall': float(recall.mean()),
           'macro_f1': float(f1.mean()),
           'per_label': pd.DataFrame({'precision': precision, 'recall': recall, 'f1': f1, 'support': support}, index=label_ids),
           'confusion_matrix': confusion_matrix(labels, preds, labels=label_ids),  # Rows are true labels, columns are predicted labels
           'preds': preds,  # Predicted labels in data order
           'samples_per_second': output.metrics['test_samples_per_second'],  # Inference speed: reviews predicted per second
       }
   ```

## 📚 References

- [arxiv.org](https://arxiv.org/pdf/2312.12148): Parameter-Efficient Fine-Tuning Methods for Pretrained Language Models: A Critical Review and Assessment
- [Prompt Engineering, PEFT, RAG - Three ways an LLM uses external information (Korean)](https://ffighting.net/deep-learning-paper-review/language-model/prompt-engineering-peft-rag/)
- [arxiv.org](https://arxiv.org/pdf/2106.09685): LORA: LOW-RANK ADAPTATION OF LARGE LANGUAGE MODELS
- [github.com/microsoft/LoRA](https://github.com/microsoft/LoRA)
- [arxiv.org](https://arxiv.org/pdf/2005.14165): GPT-3, Brown et al.
- [Fig. 4 \| Schematic overview of four parameter-efficient fine-tuning...](https://www.researchgate.net/figure/Schematic-overview-of-four-parameter-efficient-fine-tuning-PEFT-methods-A-Adapter_fig3_413886792)
- [arxiv.org](https://arxiv.org/pdf/1902.00751) : Parameter-Efficient Transfer Learning for NLP
- [https://arxiv.org/pdf/2101.00190](https://arxiv.org/pdf/2101.00190): Prefix-Tuning: Optimizing Continuous Prompts for Generation
- [(PDF) Parameter-Efficient Fine-Tuning Method for Task-Oriented Dialogue Systems](https://www.researchgate.net/publication/372296173_Parameter-Efficient_Fine-Tuning_Method_for_Task-Oriented_Dialogue_Systems)
- [https://arxiv.org/pdf/2012.13255](https://arxiv.org/pdf/2012.13255): INTRINSIC DIMENSIONALITY EXPLAINS THE EFFECTIVENESS OF LANGUAGE MODEL FINE-TUNING
- [What is an equalizer (EQ)? — A complete guide to live sound basics \| SYM Consulting (Korean)](https://blog.symconsulting.co.kr/equalizer-eq-audio-basics-complete-guide/)
