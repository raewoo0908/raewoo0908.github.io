---
title: ":ai: LoRA PEFT"
date: 2026-12-07T23:19:00+09:00
description: "Full Fine-Tuning이 비효율적인 이유와 기존 PEFT(Adapter·Prefix/Prompt Tuning)의 한계에서 출발해, 가중치 변화량 ΔW를 저랭크 행렬 BA로 분해하는 LoRA의 아이디어와 실험 결과, peft 코드 사용법까지 살펴봅니다."
tags: [AI, DeepLearning, NLP, LLM, FineTuning, PEFT, LoRA, Adapter, PrefixTuning, PromptTuning]
draft: false
---

## 1. 들어가며

NLP에서는 보통 사전학습된 대규모의 언어모델, 즉 <u>**LLM(Large Language Model)**</u>을 사용해서 우리가 원하는 특정한 작업(<u>**Downstream Task**</u>)에 <u>**적응(Adaptation)**</u>시키는 패러다임이 지배적입니다.

이를 실현하는 아주 간단한 방법은 바로 <u>**프롬프트 엔지니어링(Prompt Engineering)**</u>입니다. 사전학습된 LLM에 프롬프트를 통해서 우리가 원하는 작업을 지시하면 되는 거죠.

GPT-3 175B에게 <u>**자연어 추론(NLI, Natural Language Inference)**</u> 과제를, 특히 텍스트의 <u>**함의(entailment)**</u>를 판단하는 과제를 수행하도록 지시해보겠습니다. 예를 들어, 다음 사진처럼 *Context*를 주고 모델에게는 *answer*를 맞추도록 하는 거죠.

![GPT-3 논문의 RTE 프롬프트 예시: 전제 문장, question, answer:로 이루어진 Context와 정답 False](./image/rte-formatted-example.png)

이렇게 *{전제 문장, question, answer: True/False}* 쌍을 <u>**K개(ex. 32개)**</u> 이어붙인 뒤, 마지막에는 *answer:* 까지만 있는 평가 문제를 이어붙여서 프롬프트를 구성하는 <u>**Few-shot 방식**</u>으로 접근해볼게요.

> 📌 **RTE(Recognizing Textual Entailment)**
>
> **자연어 추론(NLI, Natural Language Inference)**, 즉 텍스트 함의(entailment) 판단을 평가하는 데이터셋입니다.
>
> 문장 두 개(전제 premise, 가설 hypothesis)를 주고 <u>**전제를 바탕으로 가설이 참인 지 판별**</u>하는 게 목적입니다.
>
> **예시:**
>
> - **Premise:** *A place of sorrow, after Pope John Paul II died, became a place of celebration, as Roman Catholic faithful gathered in downtown Chicago to mark the installation of new Pope Benedict XVI.* (교황 요한 바오로 2세의 선종 이후 슬픔의 장소였던 곳은, 로마 가톨릭 신자들이 새 교황 베네딕토 16세의 즉위를 기념하기 위해 시카고 시내에 모이면서 축제의 장소가 되었다.)
> - **Hypothesis (Entailment):** *Pope Benedict XVI is the new leader of the Roman Catholic Church.* (교황 베네딕토 16세는 로마 가톨릭 교회의 새로운 지도자이다.)
> - **Hypothesis (Not Entailment):** *Pope John Paul II attended the installation in Chicago.* (교황 요한 바오로 2세가 시카고 즉위식에 참석했다.) -> 이미 선종했으므로 사실과 모순

위에서 진행한 RTE는 <u>**함의(Entailment)**</u>와 <u>**비함의(Not Entailment)**</u> 이진분류 문제입니다. 비슷한 방식이지만 여기에 클래스를 조금 변형해서 <u>**함의(Entailment)**</u>, <u>**모순(Contradiction)**</u>, <u>**판단 불가(Neutral)**</u>, 총 세 개의 클래스 중에서 하나를 맞추는 과제도 한 번 수행해보겠습니다.

> 📌 **MNLI(Multi-Genre Natural Language Inference)**
>
> RTE와 마찬가지로 두 문장의 논리적 관계를 판별하는 **자연어 추론(NLI)용 대규모 데이터셋**입니다. 연설문, 소설 등 다양한 장르의 문장을 바탕으로 전제와 가설이 서로 함의·모순·중립 중 어떤 관계인지 학습하고 평가할 때 쓰입니다.
>
> **예시: 소설(Fiction)**
>
> - **Premise:** *The old man sat on the porch, staring blankly at the rain-soaked street as the clock struck midnight.* (노인은 시계가 자정을 알리는 동안 빗물에 젖은 거리를 멍하니 바라보며 현관에 앉아 있었다.)
> - **Hypothesis (Entailment):** *It was raining outside at night.* (밤에 밖에 비가 내리고 있었다.) -> '자정'과 '빗물에 젖은 거리'를 통해 추론 가능
> - **Hypothesis (Contradiction):** *The sun was shining brightly in the clear sky.* (맑은 하늘에 태양이 밝게 빛나고 있었다.)
> - **Hypothesis (Neutral):** *The old man was waiting for his son to return.* (노인은 아들이 돌아오기를 기다리고 있었다.) -> 멍하니 바라본 이유까지는 알 수 없음
>
> **예시: 연설문 / 정부 기록 (Government / Speeches)**
>
> - **Premise:** *In accordance with the new environmental regulations, all manufacturing plants must reduce carbon emissions by twenty percent before the end of the fiscal year.* (새로운 환경 규제에 따라 모든 제조 공장은 회계연도가 끝나기 전에 탄소 배출량을 20% 줄여야 한다.)
> - **Hypothesis (Entailment):** *Factories are required to lower their carbon output.* (공장들은 탄소 배출량을 줄여야 하는 의무를 가진다.)
> - **Hypothesis (Contradiction):** *Manufacturing plants are allowed to increase their emissions freely.* (제조 공장들은 배출량을 자유롭게 늘리는 것이 허용된다.)
> - **Hypothesis (Neutral):** *Most factories will fail to meet the new deadline.* (대부분의 공장이 새로운 기한을 맞추지 못할 것이다.) -> 미래의 결과는 전제에 없음

MNLI도 마찬가지로 Few-shot(3개 클래스마다 예시 2개씩, 총 6개 예시)으로 사전학습 모델에게 그대로 물어봤다고 해봅시다. 그 결과 아래 표와 같이 결과가 나왔다고 합니다.

![GPT-3 Few-Shot과 Fine-Tuned의 MNLI-m·RTE 검증 정확도 비교 표](./image/gpt3-fewshot-vs-finetune.png)

MNLI의 few-shot의 정확도는 40.6%로, <u>**무작위로 3개 중 하나 찍는 것(33.3%)보다 겨우 7%p 높은 수준**</u>입니다. 즉, Few-Shot으로는 이 문제는 거의 못 푸는 문제라고 볼 수 있겠습니다. 그 반면, Fine-Tuned 결과를 봐볼게요. MNLI는 거의 두 배 올랐고, RTE도 아주 많이 올라왔네요. 즉, 단순히 <u>**NLI 과제**</u>만 놓고 봤을 때 <u>**프롬프트 엔지니어링으로 접근하는 것 보다, Fine-Tuning으로 접근하는 게 훨씬 성능이 좋았다**</u>는 걸 알 수 있습니다.

그러면 LLM을 Fine-Tuning 해야겠네요? 아니, <u>**Fine-Tuning, 할 수는 있을까요?**</u>

## 2. Full-Finetuning이 비효율적인 이유

> 수치 기준은 <u>**GPT-3 175B**</u>, 학습 파라미터 수는 <u>**175,255.8M**</u> 입니다.<br>파라미터 하나를 FP16으로 저장하고, Optimizer로는 Adam을 쓴다고 가정하겠습니다.

결과 표에서 확인했듯, fine-tuning은 few-shot보다 성능을 크게 올려줍니다. 하지만 진짜 문제는 <u>**비용**</u>입니다. 이 비용에는 여러가지가 포함되는데, 대표적으로 학습에 필요한 <u>**메모리 용량(VRAM)**</u>, <u>**모델 자체의 용량**</u>, 그리고 <u>**배포 효율성**</u> 등이 있습니다.

### 2.1. 추론 중

학습 파라미터 하나를 FP16으로 저장하면, 숫자 하나는 <u>**16bit**</u>의 공간을 사용하여 표현되고, 이는 곧 <u>**2byte(1byte = 8bit)**</u>를 차지하게 됩니다.

![FP16의 비트 구성: 부호 1비트, 지수 5비트, 가수 10비트](./image/fp16-bit-layout.png)

GPT-3 175B로 본다면 $175{,}255.8\text{M} \times 2\,\text{B} \approx 350.5\,\text{GB}$, 즉 모델 하나를 올려서 추론하는 데 <u>**350.5GB의 메모리(VRAM)**</u>이 필요한 겁니다. 실제로는 여기에 activation(추론 시 KV cache 포함)이 더해져서 더 많은 용량의 VRAM을 요구하게 됩니다.

단일 칩으로 350GB 이상을 감당할 수 있는 GPU는 현 시점 AMD Instinct MI455X(432GB HBM4)가 유일하며, 이는 수천만원 대 이상이며, 클라우드 임대로 사용한다고 해도 시간당 약 \$10\~\$14 수준으로 매우 비쌉니다. 멀티 GPU를 병렬로 구성한다고 해도 <u>**수억원을 투자**</u>해야 합니다.

| **GPU 모델 및 수량** | **총 VRAM** | **GPU 단품 예산 (국내 시세 기준)** |
| --- | --- | --- |
| **RTX PRO 6000 Blackwell** (96GB) × **4장** | **384GB** | **약 1억 \~ 1억 1,200만 원** (장당 약 2,500\~2,800만 원) |
| **RTX 6000 Ada** (48GB) × **8장** | **384GB** | **약 1억 \~ 1억 1,200만 원** (장당 약 1,245\~1,400만 원) |
| **NVIDIA H200** (141GB) × **3장** | **423GB** | **약 1억 5,000만 \~ 2억 5,000만 원** (장당 약 5,000\~8,300만 원) |

### 2.2. 학습 중

추론에는 가중치를 담을 수 있는 메모리만 있으면 되지만, Full Fine-Tuning에서는 모든 <u>**파라미터**</u>와, 그 파라미터들의 <u>**gradient**</u>, <u>**optimizer state**</u> 등 훨씬 더 많은 정보를 메모리에 담을 수 있어야 합니다.

1. **Forward Pass**

   순전파에 쓸 가중치 전부와 역전파에 다시 쓸 activation 계산값들을 전부 들고있어야 합니다. 심지어 activation은 batch size와 sequence length에 비례해서 많아집니다.

2. **Back Propagation (`loss.backward`)**

   파라미터마다 gradient 1개씩 들고있어야 합니다.

3. **가중치 업데이트 (`optimizer.step`)**

   Adam이 파라미터마다 1차, 2차 모멘트 2개를 기억하고, 혼합 정밀도 학습에서는 작은 갱신이 반올림으로 사라지지 않게 FP32 원본 가중치도 따로 보관합니다.

합산해보면, 파라미터당 16B를 필요로 하며, 학습에 필요한 총 메모리(VRAM)은 <u>**약 2.8TB + $\alpha$**</u>를 요구하는 걸 확인할 수 있습니다.

| 파라미터마다 필요한 것 | 자료형 | 파라미터당 | GPT-3 175B |
| --- | --- | --- | --- |
| 가중치 | FP16 | 2B | 350.5GB |
| 그래디언트 | FP16 | 2B | 350.5GB |
| Adam 1차, 2차 모멘트 | FP32 × 2 | 8B | 1,402.0GB |
| 정밀 원본 가중치 | FP32 | 4B | 701.0GB |
| **합계** |  | **16B** | **약 2,804GB (≈ 2.8TB)** |
| activation cache | FP16 | 2B | $+\, \alpha$ |

> 🤔 LoRA 논문에서는 GPT-3 175B Full FT의 학습 VRAM을 **1.2TB**로 보고했습니다. 위에서 계산한 값(2.8TB)보다 작은데, 논문이 내역을 밝히지 않아 정밀도나 optimizer state 저장 방식이 다른 것으로 보입니다.

### 2.3. 모델 저장 / 배포

Full Fine tuning은 down stream task마다 학습하는 가중치 변화량($\Delta\Phi$)의 크기가 원래 모델과 같습니다.

$$
|\Delta\Phi| = |\Phi_0|
$$

따라서 down stream task 하나에 가중치 체크포인트만 **350GB**, 작업 100개면 **약 35TB**이며, 작업을 바꿀 때마다 350GB 모델을 통째로 갈아 끼워야 하므로 작업 전환 비용도 큽니다.

즉, Full-FineTuning은 현실적으로 진행할 수 없으니, 효율적으로 Fine Tuning하는 방법이 필요해졌습니다. 그래서 등장한 것이 <u>**PEFT(Parameter Efficient Fine Tuning)**</u>입니다.

## 3. 기존 PEFT의 문제

PEFT는 down stream task마다 작은 양의 파라미터만 학습 및 저장하고, <u>**사전학습 가중치는 얼려두자**</u>라는 공통적인 접근 방법을 취하고 있습니다.

![Adapter Tuning, Prefix Tuning, Prompt Tuning에서 동결되는 부분과 학습되는 부분을 비교한 트랜스포머 블록 그림](./image/peft-methods-overview.png)

대표적으로 **Adapter layer를 추가하는 방식(Adapter Tuning)**, <strong>입력층 activation을 최적화하는 방식(Prefix/Prompt tuning)</strong>이 있습니다. 안타깝게도 이 두 방식 모두 각자의 문제를 가지고 있습니다.

### 3.1. Adapter Layers Introduce Inference Latency

> 🤔 Adapter Tuning에도 여러 가지 방식이 있지만, 최초에 제안되었던 Transformer block 각각에 두 개의 adapter layer를 추가하는 방식(Houlsby et al. (2019))과 하나의 adapter layer와 layer norm을 추가한 방식(Lin et al. (2020))만 놓고 보겠습니다.

Adapter 방식은 Transformer 블록 사이에 작은 Bottleneck 층을 끼워넣는 형태로 구현됩니다.

![트랜스포머 층마다 Adapter 두 개가 끼워진 구조와, down-project → 비선형 → up-project로 이루어진 Adapter 층 내부](./image/adapter-layer-architecture.png)

이렇게 하면 <u>**파라미터가 원본의 1% 미만**</u>이라 가볍고, 이에 따라 <u>**FLOPs도 적어**</u>서 문제가 없어보입니다.

하지만, LLM은 하드웨어 병렬성에 의존해서 latency를 낮추는데, adapter를 추가하면, 층마다 <u>**순서대로(sequentially)**</u> 통과해야 하는 작은 층이 두 개씩 더 생기므로, 그만큼 계산을 기다려야 하는 단점이 생깁니다. 또한, 이 문제는 특히 실전과 같은 batch size가 1인 상황에서 훨씬 더 두드러집니다.

![GPT-2 medium에서 Fine-Tune/LoRA와 AdapterL, AdapterH의 순전파 추론 지연(ms)을 batch size와 sequence length별로 비교한 표](./image/adapter-inference-latency-table.png)

위 표는 첫번째 열부터 <u>**큰 batch size와 긴 입력**</u> → <u>**중간 batch size와 중간 입력**</u> → <u>**작은 batch size와 작은 입력**</u> 순으로 이어지고, 각 열마다 Full Fine-tuning 및 LoRA의 추론시간과 Adapter 방식의 추론시간을 비교한 수치를 보여주고 있습니다.

배치가 작아질 수록 <u>**Full Fine-Tuning과 LoRA에 비해서 추론시간이 +20.7%, +30.3% 증가**</u>하는 것을 확인할 수 있습니다.

> 🤔 **왜 Full Fine-Tuning과 LoRA의 추론시간이 같나요?**
>
> 아직 LoRA에 대해서 언급하지는 않았지만, LoRA는 배포할 때 학습된 가중치를 원래 사전학습 가중치에 병합하는 과정($W = W_0 + BA$)을 거칠 수 있는데, 이러면 원래 모델과 구조가 같아지기 때문입니다.
>
> 층이 추가된 게 없으니 Full Fine-Tuning과 LoRA는 같은 추론 시간을 가질 수밖에 없는 거죠.

![AdapterH와 AdapterL의 bottleneck 크기 r, batch size, sequence length별 추론 지연 증가율 히트맵](./image/adapter-latency-heatmap.png)

위 히트맵은 batch size(1\~32), sequence length(128/256/512), bottleneck 크기 $r$(0/10/100/250)을 GridSearch로 따로따로 추론 시간을 측정한 결과입니다. 그 결과, <u>**on-line 상황처럼 batch\_size=1 및 짧은 시퀀스 상황에서는 30% 넘게 느려질 수 있었다고 합니다.**</u>

이는 batch가 크면 큰 행렬곱이 시간 대부분을 차지해서 adapter의 작은 연산이 묻히지만, batch가 1이면 GPU가 놀고 있어서 **층이 하나 더 있다는 것 자체**가 시간에 그대로 드러나기 때문입니다.

이런 문제는 특히 모델을 여러 GPU에 나눠 올리는 샤딩(Sharding) 기법을 사용하면 더 드러났습니다. 모델에 층이 추가된 것이므로, 모델이 더 깊어진 거고, 그만큼 `AllReduce`, `Broadcast` 같은 GPU 동기화 연산이 더 필요해지기 때문입니다.

### 3.2. Directly Optimizing the Prompt is Hard

<u>**Prefix/Prompt tuning**</u>도 Adapter tuning과 비슷하게 사전학습 가중치는 동결하되, 시퀀스 앞쪽 위치에 <u>**학습 가능한 벡터**</u>를 두어 self-attention 과정에서 실제 입력 토큰들이 이 <u>**학습 가능한 가상의 토큰**</u>을 참조하도록 하는 설계입니다.

![Prefix Tuning은 층마다 Key와 Value 앞에 P_k, P_v를 붙이고, Prompt Tuning은 입력 토큰 앞에 P_1, P_2, P_3를 붙이는 구조](./image/prefix-prompt-tuning-architecture.png)

1. **문제 1: 최적화가 어렵다.**

   학습 가능한 파라미터 수를 늘려도 성능이 안 오르고 오히려 떨어집니다.

   ![GPT-3에서 PrefixEmbed와 PrefixLayer의 하이퍼파라미터(l_p, l_i)별 학습 파라미터 수와 WikiSQL, MNLI-m 성능 표](./image/prefix-tuning-param-scaling.png)

   > 📌 **PrefixEmbed는 Prompt Tuning을, PrefixLayer는 Prefix Tuning을 의미합니다.**

   - PrefixEmbed는 WikiSQL 데이터셋에서 $l_p = 256$일 때 <u>**63.1**</u> → $l_p = 512$일 때 <u>**55.9**</u>로 성능이 떨어지고,
   - PrefixLayer는 $l_p=8,\ l_i=8$일 때 <u>**70.1**</u> → $l_p=64,\ l_i=0$일 때 <u>**64.9**</u>로 떨어집니다.

2. **문제 2: 실제 작업에 쓸 수 있는 시퀀스 길이가 줄어든다.**

   prefix/prompt tuning의 학습 벡터는 attention 안에서 실제 토큰처럼 시퀀스 앞쪽 자리를 차지합니다. 그리고 모델이 다룰 수 있는 위치 수에는 상한이 있어서, 학습 벡터가 자리를 쓰는 만큼 실제 입력으로 쓸 수 있는 자리가 줄어들 수 있습니다.

   - **핵심 개념: Positional Embedding**

     GPT-2와 GPT-3는 <strong>학습된 절대 위치 임베딩(learned absolute positional embedding)</strong>을 사용해서 self-attention의 병렬처리로 생기는 위치정보 소실 문제를 해결합니다. 이 위치 임베딩의 크기, 즉 시퀀스의 길이는 사전학습때 정해지며, GPT-2는 <u>**1,024개**</u>, GPT-3는 <u>**2,048개**</u>로 학습됩니다.

   1. **Prompt tuning: 학습 벡터가 입력 토큰으로 취급된다**

      prompt tuning의 soft prompt $P_1, \dots, P_{l_p}$는 입력 임베딩 앞에 붙어서 **실제 토큰과 똑같이 첫 층부터 마지막 층까지 통과합니다.** 따라서 Positional Embedding도 당연히 입력 임베딩과 똑같이 할당받습니다.

      $$
      \underbrace{P_1, \dots, P_{l_p}}_{\text{위치 } 0 \sim l_p-1}, \ \underbrace{x_1, \dots, x_n}_{\text{위치 } l_p \sim l_p+n-1}
      $$

      실제 입력은 $l_p$번 위치부터 시작하니, 쓸 수 있는 길이는 최대 $L_{max} - l_p$입니다.

   2. **Prefix tuning: 학습 벡터가 입력은 아니지만 attention에서는 자리를 차지한다**

      prefix tuning은 입력에 아무것도 붙이지 않아요. 대신 **층마다 Key/Value 목록 앞에** $P_k$, $P_v$를 이어 붙이는 식으로 동작합니다.

      $$
      K' = \begin{bmatrix} P_k \\ XW_k \end{bmatrix} \in \mathbb{R}^{(l_p+n) \times d}, \qquad V' = \begin{bmatrix} P_v \\ XW_v \end{bmatrix} \in \mathbb{R}^{(l_p+n) \times d}
      $$

      즉, $Q$와 유사도를 계산하는 토큰, 즉 $K$의 개수가 이 $l_p$개만큼 더 생기는 셈이 되고, attention weight와 곱해지는 토큰, 즉 $V$의 개수도 $l_p$개만큼 더 생기는 셈이 됩니다. 즉, prefix는 “입력 토큰” 자체는 아니지만, self-attention 구조 상 <u>**입력 토큰과 똑같이 한 자리씩 차지하는 셈**</u>이 됩니다. 이게 바로 원 논문이 prefix를 <u>**“가상 토큰(virtual tokens)”**</u>이라고 부르는 이유입니다.

      ![일반 생성에서는 캐시 길이가 다음 토큰의 위치 번호가 되고, prefix tuning에서는 prefix 캐시 길이만큼 입력 토큰의 position_ids가 밀려 시작되는 과정 비교](./image/kv-cache-vs-prefix-position-ids.png)

      - 실제로 많이 쓰이는 huggingface의 `peft` 구현에서는 모든 층의 prefix, 즉 $P_k$, $P_v$를 forward가 시작되기 전에 미리 꺼내서 <u>**이미 처리된 앞부분의 Key/Value 캐시**</u>라는 형태로 출력으로 전달(`outputs.past_key_values`)합니다.
      - 그리고 GPT-2는 입력을 임베딩 하기 전에 캐시 길이부터 확인하도록 구현되어있습니다. `modeling_gpt2.py` 에는 다음과 같은 코드가 있습니다.

        ```py
        past_seen_tokens = cache.get_seq_length() if cache is not None else 0   # = l_p
        position_ids = torch.arange(inputs_embeds.shape[1]) + past_seen_tokens  # l_p, l_p+1, ...
        position_embeds = self.wpe(position_ids)
        hidden_states = inputs_embeds + position_embeds
        ```

        peft가 아닌, 일반적인 생성 흐름에서는, 앞에서 처리한 토큰들이 K, V로 계산될 테니, <strong>“캐시 길이 = 다음 토큰의 위치 번호”</strong>라는 규칙이 완전히 정당합니다. 캐시에 든 값 하나하나가 실제로 앞자리를 차지했던 토큰일 테니깐요.

        하지만 `peft`가 모든 층의 prefix를 캐시에 저장하고, gpt-2 구현은 이 캐시가 진짜 앞자리 토큰이 만든 캐시인 지, prefix로 만들어진 캐시인 지 모르고 그저 캐시에 길이 $l_p$개가 들어 있으니 실제 토큰의 위치 번호를 $0$이 아니라 $l_p$부터 시작하게 만드는 겁니다. 입력에 **위치 임베딩을 더하는 바로 그 시점에 이미 입력이 밀린 채로 번호가 쓰이는 거죠.**

      > 🤔 **그러면 코드 구현에 따라 시퀀스 길이 손해를 안 볼수도 있는 건가요?**
      >
      > 네 맞습니다. prefix는 위치가 없는 벡터이니, KV cache 길이를 입력에 미리 더하지 않도록 구현을 수정해서 실제 토큰의 위치를 0부터 매기도록 직접 구현하면 시퀀스 길이 손해를 보지 않을 수 있습니다.

정리하면, Adapter tuning PEFT는 <u>**추론 지연(Inference Latency)**</u>이라는 문제가 있었고, Prefix/Prompt tuning PEFT는 <u>**최적화가 어렵다**</u>는 문제와 <u>**실질 입력 시퀀스가 짧아진다**</u>는 문제가 있었습니다.

그리고 무엇보다 이 방법들은 down stream task에 따라 Full Fine-Tuning의 성능을 따라가지 못해서 <u>**효율과 품질 사이의 trade-off**</u>를 만드는 문제가 보였습니다.

![GPT-3 175B에서 Fine-Tune, BitFit, PreEmbed, PreLayer, Adapter, LoRA의 WikiSQL, MNLI-m, SAMSum 성능 표](./image/peft-tradeoff-gpt3-table.png)

앞서 언급된 문제를 모두 해결하려면 다음 조건을 만족해야 합니다.

- <u>**Sequential하게 추가되는 층**</u>이 없어야 하며,
- Full Fine-Tuning과 <u>**추론 비용**</u>이 똑같아야 하며,
- <u>**파라미터가 커짐에 따라 성능도 올라가야**</u> 하며,
- <u>**입력 시퀀스 길이**</u>에 영향을 주지 않아야 합니다.

## 4. LoRA의 접근

Full fine-tuning에서는 다음 식과 같이 입력 $x$가 주어졌을 때 정답 $y$를 출력하는 확률이 극대화되도록 초기 가중치 $\Phi_0$를 갱신해나가는 방향으로 진행합니다.

$$
\max_{\Phi} \sum_{(x,y)\in Z} \sum_{t=1}^{|y|} \log P_{\Phi}(y_t \mid x, y_{<t})
$$

하지만 이 작업은 2절에서 봤듯이 효율성이 매우 떨어집니다. 그래서 연구진들은 fine-tuning이 완료된 가중치를, 사전학습 가중치 $\Phi_0$와 그 변화량 $\Delta\Phi$로 나눌 수 있다면, 그리고 그 $\Delta\Phi$를 훨씬 작은 파라미터 $\Theta$로 인코딩 ($|\Theta| \ll |\Phi_0|$)할 수 있다면 어떨까?라는 발상으로 접근합니다.

$$
\max_{\Theta} \sum_{(x,y)\in Z} \sum_{t=1}^{|y|} \log p_{\Phi_0 + \Delta\Phi(\Theta)}(y_t \mid x, y_{<t})
$$

그 결과 GPT-3 175B에서 $\Theta$의 크기 $|\Theta|$는 초기 가중치의 크기 $|\Phi_0|$의 <strong>0.01%</strong>까지 작아질 수 있음을 확인했습니다. 이제부터 그게 어떻게 가능한 지 살펴보겠습니다.

### 4.1. Low-Rank-Parameterized Update Matrices

신경망은 한 층의 모든 입력 노드가 다음 층의 모든 출력 노드에 빠짐없이 연결되는 dense layer로 구성되어있죠. 그런데 Aghajanyan 박사가 이전에 한 연구([Aghajanyan et al. (2020)](https://arxiv.org/pdf/2012.13255))에서, <u>**fine-tuning에서 모델의 성능을 끌어올리는 데 실질적으로 관여하는 차원은 $D$차원 전체가 아니라 그 중 몇개에 해당한다**</u>는 사실을 발견했습니다.

예를 들어, full fine-tuning을 했을 때 얻는 정확도가 85%라면, 이 정확도의 90%, 즉 76.5%의 정확도를 달성하기 위해 full fine-tuning을 한다면, 이 때 <u>**전체 파라미터를 쭉 나열한 $D$차원 중 꼭 필요한 부분공간 $d$(내재 차원, intrinsic dimension)**</u>는 어느정도일까?를 알아보기 위한 실험을 했던 거죠.

![BERT와 RoBERTa 모델별 MRPC, QQP의 d90 intrinsic dimension 추정값 표(SAID, DID)](./image/intrinsic-dimension-table.png)

RoBERTa-Large의 파라미터는 약 3.55억 개인데, <u>**약 200개의 자유도만으로 full FT 성능의 90%**</u>에 도달한 겁니다.

이에 더해, <u>**사전학습이 진행될 수록**</u>, 즉, 한 번의 사전학습에서 파라미터 업데이트가 일어날 수록 <u>**intrinsic dimension은 줄어드는 경향**</u>이 보였고, 크기가 다른 여러 모델을 같은 step만큼 파라미터를 업데이트 시켰을 때 intrinsic dimension을 측정해보니, <u>**모델의 크기가 클 수록 intrinsic dimension은 더 낮은 경향**</u>이 보였다고 주장했습니다.

![RoBERTa-Base 사전학습 업데이트가 진행될수록 데이터셋별 d90 intrinsic dimension이 줄어드는 그래프](./image/intrinsic-dimension-pretraining-trajectory.png)

![사전학습 모델의 파라미터 수가 클수록 MRPC의 d90 intrinsic dimension이 낮아지는 그래프](./image/intrinsic-dimension-vs-model-size.png)

즉 Aghajanyan et al.은 <u>**적응(adaptation)에 필요한 자유도가 매우 적다**</u>는 것을 보였고(intrinsic dimension), LoRA는 여기서 영감을 받아 각 가중치 행렬의 변화량 $\Delta W$도 <u>**소수의 방향에 정보가 몰려 있다(낮은 intrinsic rank)**</u>고 가정하고 가중치 행렬의 변화량 $\Delta W$를 low-rank로 분해했습니다.

$$
W_0 + \Delta W = W_0 + BA, \quad W_0 \in \mathbb{R}^{d \times k},\ B \in \mathbb{R}^{d \times r},\ A \in \mathbb{R}^{r \times k},\ r \ll \min(d, k)
$$

> 🤔 **소수의 방향에 정보가 있다는 게 뭔가요? 이게 뭐길래 분해할 수 있는 건가요?**
>
> 행렬은 입력 벡터를 출력 벡터로 바꾸는 일종의 함수라고 생각해보겠습니다. 예를 들어 다음 행렬과 벡터가 있다고 해보겠습니다.
>
> $$
> M = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 3 & 6 & 9 \end{bmatrix} \qquad  x = (x_1, x_2, x_3)
> $$
>
> 1. 행렬 × 벡터
>
>    행렬 $M$에 벡터 $x$를 곱하면, 출력의 각 성분은 $M$의 각 행과 $x$를 내적한 값입니다.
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
>    여기서 공통된 $x_1 + 2x_2 + 3x_3$를 $s$로 치환하면 출력은 이렇게 다시 쓸 수 있습니다.
>
>    $$
>    Mx = \begin{bmatrix} s \\ 2s \\ 3s \end{bmatrix}
>    $$
>
> 2. 세 성분이 모두 $s$를 공유할 수 있으니 밖으로 꺼낼 수 있습니다.
>
>    $$
>    \begin{bmatrix} s \\ 2s \\ 3s \end{bmatrix} = s \times \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix} = (x_1 + 2x_2 + 3x_3) \times \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}
>    $$
>
> 3. 식을 다시 보면 어떤 입력이 오든 $(1,2,3)$의 배수입니다.
>
>    | 입력 $x$ | $s = x_1 + 2x_2 + 3x_3$ | 출력 $Mx$ |
>    | --- | --- | --- |
>    | $(1, 0, 0)$ | 1 | $(1, 2, 3) = 1 \times (1, 2, 3)$ |
>    | $(0, 1, 0)$ | 2 | $(2, 4, 6) = 2 \times (1, 2, 3)$ |
>    | $(1, 1, 1)$ | 6 | $(6, 12, 18) = 6 \times (1, 2, 3)$ |
>    | $(3, 0, -1)$ | 0 | $(0, 0, 0) = 0 \times (1, 2, 3)$ |
>
>    즉, 입력이 3차원 공간의 어느 점이든, 출력은 **$(1, 2, 3)$을 지나는 <u>직선</u> 위**에만 놓입니다. 마치 $y = 2x$에서 어떤 입력 $x$가 들어오든 그 출력은 $(0,0)$과 $(1,2)$를 지나는 직선 위에 놓이는 것과 마찬가지죠.
>
> 즉, 이 행렬 $M$은 $3 \times 3$ 행렬인데 실질적으로는 <u>**입력을 1가지 방향으로밖에 안 보내는 행렬**</u>이고, 그 정도는 <u>**입력의 크기**</u>에 따라 달린다고 할 수 있죠. 즉, 방향이 1개뿐인 행렬이라는 겁니다. 그리고 이 방향의 개수를 <u>**rank**</u>라고 부릅니다. 그리고 이런 행렬은 다음과 같이 분해(decomposition)할 수 있습니다.
>
> $$
> M = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix} \begin{bmatrix} 1 & 2 & 3 \end{bmatrix}
> $$
>
> 즉, $\Delta W$가 <u>**rank-deficient**</u>하다면, 그걸 크기가 <u>**작은 두 개의 행렬로 분해(decomposition)**</u>할 수 있지 않을까? 그러면 파라미터 효율적인 fine-tuning이 가능하지 않을까? 라고 접근한 거죠.

그리고 학습 중 $W_0$는 동결하고 $A$와 $B$만 학습시키는 식으로 PEFT를 실현했죠.

$$
h = W_0 x + \Delta W x = W_0 x + BAx
$$

![사전학습 가중치 W는 동결하고, 가우시안으로 초기화한 A와 0으로 초기화한 B(rank r)를 거친 출력을 더해 h를 만드는 LoRA 구조](./image/lora-reparameterization.png)

> 📌 **NOTE**
>
> - **초기화:** $A$는 랜덤 가우시안, $B$는 0으로 초기화.
>
>   → 학습 시작 시 $\Delta W = BA = 0$ 로, <u>**원래 모델과 동일하게 출발**</u>할 수 있습니다.
>
> - **스케일링:** $\Delta W x$에 $\frac{\alpha}{r}$를 곱함.
>
>   - **랭크 변화에 따른 업데이트 크기 보정:** 랭크($r$)를 키우면 저랭크 행렬($B$, $A$)의 합이나 내적 과정에서 값의 규모가 커질 수 있는데, $\frac{1}{r}$로 곱해줘서 $r$ 변경에 따른 출력 스케일 변동을 완화할 수 있습니다.
>   - **하이퍼파라미터 튜닝 부담 감소:** Adam을 사용할 때, $α$를 고정해 두고 $r$만 조절할 때, 기존에 맞춰둔 학습률(learning rate)을 크게 바꾸지 않고도 실험을 이어갈 수 있습니다.
>   - **적응 강도(기여도) 조절:** $α$는 원래 가중치($W_0$)에 더하는 변화량($\Delta W$)의 상대적 세기를 결정하는 상수로 작용, $α$를 키우면 LoRA 어댑터의 영향력이 커지고, 줄이면 약해집니다.
>
>   보통 실험에서는 $\alpha$를 고정값(`16`이나 `32`)으로 두고 $r$ 값만 바꿔 가며 성능을 비교한다고 합니다.

이전에 살펴봤던 Adapter tuning과 Prefix/Prompt tuning은 학습 가능한 파라미터를 키우면 키울 수록 각각 MLP로 수렴하고, 긴 입력을 못 받는 모델로 수렴하는 결과가 생겼습니다.

하지만 LoRA는 다릅니다. 모든 가중치 행렬에 <u>**LoRA 어댑터**</u>를 적용하고 모든 bias도 함께 fine-tuning한다면, $r$을 사전학습 가중치 행렬의 rank로 두면, <u>**full fine-tuning의 표현력을 대략 근사**</u>할 수 있습니다.

> 📌 **NOTE**
>
> $B \in \mathbb{R}^{d \times r}$, $A \in \mathbb{R}^{r \times k}$에서 $r = \min(d, k)$이면, $BA$는 어떤 $d \times k$ 행렬이든 표현할 수 있으니, 모든 가중치 행렬과 bias에 적용하면 <u>**LoRA가 탐색할 수 있는 범위는 Full Fine-Tuning과 같아**</u>집니다.
>
> 다만 초기화와 $\frac{\alpha}{r}$ 스케일링이 달라 학습 결과와 성능까지 같다는 보장은 아닙니다!
>
> ![GPT-2 Medium에서 LoRA rank r을 1부터 1024까지 바꿨을 때의 E2E NLG 검증 손실과 지표 표](./image/lora-rank-gpt2-e2e.png)
>
> 위 표는, rank $r$을 GPT-2 Medium의 $d_{model} = 1024$까지 키워가면서 성능을 잰 겁니다. 물론 $W_q$, $W_v$에만 LoRA를 붙여서 Full FT와 같은 표현력을 갖지는 않지만, 그래도 $r$을 높인다고 해서 성능이 높아지지는 않는다는 사실을 보여주기에는 충분합니다!

그리고 무엇보다 <u>**추론 지연(Inference Latency)이 없다**</u>는 게 큰 장점입니다. LoRA fine-tuning을 한 후 low-rank 행렬 $A$와 $B$를 곱한 걸 원래 가중치 행렬 $W_0$에 더해서 배포하면, 추가적인 층이 생기지 않고 원래 모델로 추론하던 것 처럼 추론할 수 있습니다.

$$
W = W_0 + BA
$$

심지어 다른 downstream task를 써야한다면, 단순히 $W$에서 $BA$를 빼고, 미리 학습해놓은 $B', A'$를 더해서 사용하면 됩니다.

$$
W' = W - BA + B'A'
$$

### 4.2. Applying LoRA to Transformer

- **그러면 LoRA를 <u>어디에</u> 붙여야 할까요?**

  LoRA는 사실 신경망의 모든 가중치 행렬에 붙일 수 있습니다. 특히 트랜스포머에서는 Self-attention에 **4개**($W_q, W_k, W_v, W_o$), FFN에 **2개**의 가중치 행렬이 있는데, 논문에서는 이 중 FFN에는 LoRA를 붙이지 않았고 self-attention에만 붙이는 식으로 실험했다고 합니다.

  ![GPT-3에서 학습 파라미터를 18M으로 고정하고 LoRA를 붙이는 가중치 종류(W_q, W_k, W_v, W_o)를 바꿨을 때의 WikiSQL, MultiNLI 정확도 표](./image/lora-weight-type-ablation.png)

  GPT-3 175B에서 학습 가능한 파라미터 예산을 18M로 한정하고 실험을 해봤을 때, $W_q$나 $W_k$ 하나에 몰아주면 성능이 크게 떨어지고, **$W_q, W_v$ 둘 다**에 LoRA를 붙이는 게 가장 좋다고 나왔습니다. 즉, **rank 4만으로도 $\Delta W$의 정보를 충분히 담으므로, 한 종류에 큰 rank를 주기보다 여러 종류에 작은 rank를 주는 게 낫다**고 결론내릴 수 있겠네요.

- **그러면 <u>rank</u>는 얼마로 할당하는 게 좋을까요?**

  ![GPT-3에서 가중치 종류와 rank r(1, 2, 4, 8, 64)에 따른 WikiSQL, MultiNLI 정확도 표](./image/lora-rank-ablation.png)

  위 표를 보면, 놀랍게도 $W_q, W_v$나 $W_q, W_k, W_v, W_o$에 $r=1$로 줘도 충분히 경쟁력있는 성능을 보이는 것을 확인할 수 있었습니다. 즉, **$\Delta W$는** <u>**아주 작은 intrinsic rank**</u>를 갖고있다는 거죠.

  > 📌 **하지만 작은 $r$이 모든 downstream task에 맞는 것은 아닙니다.**
  >
  > 논문 저자들은 사전학습된 언어가 downstream task의 언어와 다르다면, 모델 전체를 재학습하는 게 나을 수 있다고($r = d_{model}$) 주장합니다.

- **왜 rank가 적어도 점수가 유지되는 건가요?**

  4절을 시작할 때, LoRA 저자들은 이런 가설을 세웠다고 했어요.

  > ***“Inspired by this, we hypothesize the updates to the weights also have a low “intrinsic rank” during adaptation.”***

  이를 다시 풀어보면, ***$\Delta W$가 낮은 intrinsic rank를 갖는다고 가정했고, 이는 즉 실제 모델의 fine-tuning에 관여하는 그 변화량의 방향은 $d_{model}$만큼의 방향이 아니라, 그것보다 더 적은 수의 방향일 것이다.*** 라는 겁니다.

  > 🤔 비유하자면,
  >
  > Full FT는 <u>**12,288개**</u>짜리 이퀄라이저 슬라이더를 **모든 조합으로 자유롭게** 움직이는 거고, LoRA는 슬라이더 여러 개를 한꺼번에 움직이는 **프리셋 손잡이 $r$개만** 돌리는 접근입니다.
  >
  > ![음향 엔지니어가 공연장 조정실에서 믹싱 콘솔의 슬라이더를 조작하는 사진](./image/mixing-console-equalizer.png)
  >
  > 그러면 **fine-tuning에 필요한 변화는 손잡이 몇 개로 충분할까요?**

  이 가설을 확인하기 위해서는 작은 rank로 fine-tuning된 LoRA와, 큰 rank로 fine-tuning된 LoRA의 A 또는 B 행렬이 어느정도의 방향에서 서로 겹치는지를 계산해보면 되겠죠. 이를 위해 저자들은 이런 질문을 던졌습니다.

  > ***“how much of the subspace spanned by the top $i$ singular vectors in $U_{A_{r=8}}$ (for $1 ≤i≤8$) is contained in the subspace spanned by top $j$ singular vectors of $U_{A_{r=64}}$ (for $1 ≤j ≤64$)?”***
  >
  > ***"$r=8$의 상위 $i$개 방향이 만드는 공간이, $r=64$의 상위 $j$개 방향이 만드는 공간 안에 얼마나 들어 있는가?"***

  그리고 이 질문에 답을 하기 위해 다음 식을 통과시켜 정량적인 수치를 뽑아냈습니다. 이 식은 $r=8$의 상위 $i$개 방향이 $r=64$의 상위 $j$개 방향이 만드는 공간에 얼마나 포함되어 있는가를 하나의 수치로 뽑아내는 역할을 합니다.

  $$
  \phi(A_{r=8}, A_{r=64}, i, j) = \frac{\lVert U_{A_{r=8}}^{i\top} U_{A_{r=64}}^{j} \rVert_F^2}{\min(i, j)} \in [0, 1]
  $$

  즉, $\phi(1, j)$는 $r=8$의 1위 방향이 $j$차원 **공간 전체 안에** 얼마나 들어 있는지를 재는 값인 겁니다.

  ![ΔW_q와 ΔW_v에서 A_r=8과 A_r=64의 상위 특이벡터 부분공간 유사도 φ를 나타낸 히트맵](./image/subspace-similarity-heatmap.png)

  - ‘$r=8$ LoRA의 A행렬에서 입력에 가장 큰 변화를 주는 방향($i=1$)’과 ‘$r=64$ LoRA의 A행렬의 상위 $j$개 방향이 만드는 모든 공간’의 겹치는 정도가 항상 0.5 이상인 것을 볼 수 있습니다.

    - 이는 곧 $r=8$ LoRA fine-tuning에 가장 큰 영향을 끼치는 방향 1개가 $r=64$ LoRA fine-tuning으로 만들어진 공간 안에서 겹친다는 거고, 방향을 늘려도 그 겹친 정도는 더 늘어나지 않는다는 의미입니다.

  - 반대로, ‘$r=64$ LoRA의 A행렬에서 입력에 가장 큰 변화를 주는 방향($j=1$)’과 ‘$r=8$ LoRA의 A행렬의 상위 $i$개 방향이 만드는 모든 공간’의 겹치는 정도가 항상 0.5 이상입니다.

    - 이는 곧 $r=64$ fine-tuning에 가장 큰 영향을 끼치는 방향을 $r=8$ fine-tuning도 찾았다는 겁니다.

  - 그리고 아래쪽 오른쪽으로 갈 수록 어두워집니다. $\Delta W$가 높은 rank를 갖도록 하더라도, 겹치는 방향이 늘지 않는다는 겁니다.

  따라서 저자들은 rank를 적게 두든 높게 두든, 두 학습에서 똑같이 찾아지는 <u>**상위 방향 하나**</u>가 downstream task에 정말 필요한 것이고, 나머지 방향은 학습 중에 쌓인 노이즈일 가능성이 크다고 정리합니다. 그러니 $r=1$로도 full fine-tuning에 근접한 성능을 낼 수 있었던 거죠.

### 4.3. 학습 파라미터는 얼마나 줄어드는가?

**GPT-3 175B**($d_{model} = 12288$, 96개 층) 모델의 <strong>$W_q, W_v$</strong>에 <strong>$r=4$</strong>로 LoRA를 적용하는 예시로 학습 파라미터가 얼마나 줄어들고 메모리 요구량이 얼마나 줄어드는 지 계산해보겠습니다.

1. **사전학습 행렬 하나의 크기**

   - $W_q$는 $d_{model}$차원 입력을 $d_{model}$차원 query로 바꾸는 행렬입니다.
   - multi-head로 나뉘지만 논문은 하나의 $d_{model} \times d_{model}$ 행렬로 취급했습니다.
   - $d = k = 12{,}288$ → $150{,}994{,}944$개

2. **$W_q$, $W_v$에 붙는 LoRA의 크기**

   - $B \in \mathbb{R}^{12{,}288 \times 4}$: $49{,}152$개
   - $A \in \mathbb{R}^{4 \times 12{,}288}$: $49{,}152$개
   - 합: $r(d + k) = 4 \times (12{,}288 + 12{,}288) =$ <u>**98,304개**</u> → 원래 행렬의 $\frac{1}{1,536}$ 배.

3. **층 하나의 크기**

   - 동결: $W_q + W_v =$ 약 **3억 개** ($301{,}989{,}888$)
   - 학습: LoRA 2쌍 = 약 **20만 개**(**$196{,}608$**)

     ![GPT-3 175B 층 하나에서 동결된 W_q, W_v(각 150,994,944개)와 학습되는 LoRA의 B, A(각 98,304개)의 크기 비교](./image/lora-params-per-layer.png)

4. **모델 전체**

   - $\hat{L}_{LoRA}$: LoRA를 붙인 가중치 행렬 수

     $$
     \hat{L}_{LoRA} = 96 \text{층} \times 2 (W_q, W_v) = 192개
     $$

   - $\Theta$: LoRA를 붙인 모든 행렬의 $A$와 $B$.
   - $|\Theta|$: $\Theta$의 파라미터 개수.

     $$
     \Theta = \{A_1, B_1, A_2, B_2, \dots, A_{\hat{L}}, B_{\hat{L}}\}
     $$

     $$
     |\Theta| = 2 \times \hat{L}_{LoRA} \times d_{model} \times r\\
     2 \times 192 \times 12{,}288 \times 4 = 18{,}874{,}368
     $$

   - LoRA로 학습하는 파라미터 수 약 <u>**1900만**</u>개.

5. **전체 모델 대비**

   - GPT-3 175B 전체 학습 파라미터 175,255.8M 대비 약 **0.011%** → 약 **9,300분의 1.**
   - FP16(2바이트)으로 저장하면 $18{,}874{,}368 \times 2 \approx 37.7\text{MB}$ → downstream task마다 이 가중치 파일만 저장해놓고 쓰면 됨.

## 5. 실험 결과

### 5.1. Full fine-tuning과 같거나 더 좋음

1. **NLU: GLUE 평균**

   ![RoBERTa base와 large, DeBERTa XXL에서 Fine-Tune, BitFit, Adapter, LoRA의 GLUE 과제별 성능 표](./image/glue-results.png)

   - RoBERTa base: FT 125M → **86.4** / LoRA 0.3M → **87.2**
   - RoBERTa large: FT 355M → **88.9** / LoRA 0.8M → **89.0**
   - DeBERTa XXL: FT 1.5B → **91.1** / LoRA 4.7M → **91.3**

   > 🤔 **GLUE (General Language Understanding Evaluation)**
   >
   > 모델의 **자연어 이해(NLU)** 능력을 종합적으로 평가하기 위해 여러 데이터셋을 모아 둔 벤치마크입니다. 원래 9개 과제로 구성되어 있는데, LoRA 논문은 그중 8개를 사용했습니다. 1절에서 본 **MNLI**와 **RTE**도 GLUE에 포함된 과제입니다.
   >
   > | 과제 | 평가 항목 | 출력 | 지표 |
   > | --- | --- | --- | --- |
   > | MNLI | 두 문장의 관계 (함의/모순/중립) | 3-클래스 분류 | 정확도 |
   > | SST-2 | 영화 리뷰 문장의 감성 (긍정/부정) | 2-클래스 분류 | 정확도 |
   > | MRPC | 두 문장이 같은 의미인지 (paraphrase) | 2-클래스 분류 | 정확도 |
   > | CoLA | 문장이 문법적으로 자연스러운지 | 2-클래스 분류 | Matthew's correlation |
   > | QNLI | 문장 안에 질문의 답이 들어 있는지 | 2-클래스 분류 | 정확도 |
   > | QQP | 두 질문이 같은 질문인지 (Quora) | 2-클래스 분류 | 정확도 |
   > | RTE | 전제가 가설을 함의하는지 | 2-클래스 분류 | 정확도 |
   > | STS-B | 두 문장이 의미상 얼마나 비슷한지 (점수) | 회귀 | Pearson correlation |
   >
   > - **GLUE 평균(Avg.)**: 8개 과제 점수의 단순 평균입니다. 지표가 과제마다 다르지만 모두 높을수록 좋습니다.
   > - 대부분 **분류** 과제라서, BERT 계열 인코더 모델(RoBERTa, DeBERTa)을 평가할 때 주로 씁니다.

2. **NLG: GPT-2 Medium, E2E BLEU**

   ![GPT-2 Medium과 Large에서 Fine-Tune, Adapter, PreLayer, LoRA의 E2E NLG Challenge 성능 표](./image/e2e-nlg-results.png)

   - GPT-2 M: FT 354.92M → **68.2** / LoRA 0.35M → **70.4**
   - GPT-2 L: FT 774.03M → **68.5** / LoRA 0.77M → **70.4**

   > 🤔 **E2E NLG Challenge (End-to-End Natural Language Generation)**
   >
   > **구조화된 데이터를 자연어 문장으로 바꾸는 생성(NLG) 능력**을 평가하는 데이터셋입니다(data-to-text). 식당 도메인으로 구성되어 있으며, train 약 42,000개, val 약 4,600개, test 약 4,600개입니다.
   >
   > 입력은 식당 정보를 `속성[값]` 쌍으로 나열한 것이고, 출력은 이를 자연스럽게 서술한 문장입니다.
   >
   > **예시:**
   >
   > - **Input:** `name[The Mill], eatType[pub], food[Italian], area[riverside], familyFriendly[yes]`
   > - **Output:** *The Mill is a family-friendly pub by the riverside that serves Italian food.*
   >
   > 같은 입력에 대해 **정답 문장(reference)이 여러 개**일 수 있어서, 생성 문장을 여러 정답과 비교하는 지표 5개로 평가합니다(모두 높을수록 좋음).
   >
   > - **BLEU**: 생성 문장의 n-gram이 정답 문장에 얼마나 들어 있는지 (정밀도 중심)
   > - **NIST**: BLEU의 변형. 흔한 n-gram보다 **드물고 정보가 많은 n-gram**에 가중치를 줌
   > - **METEOR**: 단어 정렬 기반. 어간·동의어 일치도 인정하고 재현율도 반영
   > - **ROUGE-L**: 정답과의 **가장 긴 공통 부분 수열(LCS)** 기준
   > - **CIDEr**: 여러 정답 문장들과의 n-gram 일치도를 TF-IDF로 가중해 측정
   >
   > LoRA 논문은 Prefix-Tuning 논문(Li & Liang, 2021)의 실험 설정을 그대로 따라 GPT-2로 이 데이터셋을 평가했습니다.

3. **GPT-3 175B**

   ![GPT-3 175B에서 여러 적응 방법의 WikiSQL, MNLI-m, SAMSum 성능 표](./image/gpt3-175b-results.png)

   - WikiSQL: FT **73.8** / LoRA 4.7M **73.4**, 37.7M **74.0**
   - MNLI-m: FT **89.5** / LoRA 4.7M **91.7**
   - SAMSum (R1/R2/RL): FT 52.0/28.0/44.5 / LoRA 4.7M **53.8/29.8/45.9**

### 5.2. 학습 효율 비교

| 항목 | Full FT | LoRA |
| --- | --- | --- |
| 학습 파라미터 | 175B | 4.7M \~ 37.7M (최대 10,000배 ↓) |
| 학습 VRAM | 1.2TB | 350GB (3배 ↓) |
| 체크포인트 | 350GB | 35MB |
| 학습 속도 (V100당) | 32.5 tokens/s | 43.1 tokens/s (25% ↑) |
| 추론 지연 | 기준 | **추가 없음** |

## 6. 그래서 코드에서는 어떻게 씀?

1. **학습 설정**

   ```py
   CONFIG = {
       # 데이터와 모델
       'model_name': 'beomi/KcELECTRA-base',
       'max_length': MAX_IN,  # 최대 입력 토큰 수 ([CLS], [SEP] 포함)
       'seed': SEED,  # 분류 헤드·LoRA 행렬의 초기값, train을 섞는 순서, dropout을 고정한다
       # None은 transformers 기본값(SDPA). MPS의 SDPA는 학습 중 dropout을 지원하지 않아 오류가 나므로, MPS에서만 eager로 바꾼다
       'attn_implementation': 'eager' if DEVICE.type == 'mps' else None,
       # 학습 설정
       'epochs': 3,
       'train_batch_size': 32,
       'eval_batch_size': 128,  # val, test를 예측할 때 한 번에 넣는 리뷰 수
       'group_by_length': True,  # 학습 batch를 길이가 비슷한 리뷰끼리 묶어 [PAD]를 줄인다 (2-2)
       'warmup_ratio': 0.1,  # 전체 스텝 중 학습률을 0에서 최댓값까지 올리는 비율. 그 뒤 0까지 선형으로 줄인다
       'weight_decay': 0.01,
       'logging_steps': 100,  # train loss를 기록하는 간격 (스텝)
       'best_metric': 'macro_f1',  # epoch마다 val에서 재고, 가장 높은 epoch의 모델을 남긴다
       'learning_rate': 5e-4,  # 최대 학습률
       # LoRA PEFT에서 쓰는 설정만 쓴다
       'lora': {'r': 8, 'lora_alpha': 16, 'lora_dropout': 0.1, 'target_modules': ['query', 'value']},
   }
   ```

2. **모델 정의하기:** `from_pretrained()`, `get_peft_model()`, `LoraConfig()`

   ```py
   def build_model(method: str, config: dict, id2label: dict[int, str]):
       """사전학습 모델을 분류 모델로 불러온다"""
       transformers.set_seed(config['seed'])  # 분류 헤드와 LoRA 행렬의 무작위 초기값을 세 방식에서 같게 한다
       verbosity, show_bar = transformers.logging.get_verbosity(), transformers.logging.is_progress_bar_enabled()
       transformers.logging.set_verbosity_error()  # 분류 헤드를 새로 만들었다는 불러오기 경고와 진행 막대를 숨긴다
       transformers.logging.disable_progress_bar()

       try:
           # 모델 불러오기
           model = AutoModelForSequenceClassification.from_pretrained(
               config['model_name'], num_labels=len(id2label), id2label=id2label,
               label2id={name: label for label, name in id2label.items()}, attn_implementation=config['attn_implementation'])
       finally:
           transformers.logging.set_verbosity(verbosity)
           if show_bar:
               transformers.logging.enable_progress_bar()

       # SEQ_CLS: peft가 원래 가중치를 얼리고, 분류 헤드(classifier)는 modules_to_save로 함께 학습한다
       # CONFIG를 LoraConfig로 재정의
       model = get_peft_model(model, LoraConfig(task_type=TaskType.SEQ_CLS, **config['lora']))

       return model
   ```

3. **학습하기**: `Trainer()`, `Trainer.train()`, **저장하기:** `model.save_pretrained()`

   ```py
   def save_trainable(model, save_dir: Path) -> float:
       """학습한 파라미터만 save_dir에 저장하고, 저장한 가중치 파일(.safetensors) 크기의 합(MB)을 돌려준다."""
       save_dir.mkdir(parents=True, exist_ok=True)
       if isinstance(model, peft.PeftModel):
           model.save_pretrained(save_dir)  # LoRA 행렬, 분류 헤드(modules_to_save), adapter 설정만 저장한다

       return sum(path.stat().st_size for path in save_dir.glob('*.safetensors')) / 1024**2

   def train_model(model, train_data: list[dict], val_data: list[dict], tokenizer, args: TrainingArguments,
                   save_dir: Path) -> dict:
       """Trainer로 학습하고, val macro F1이 가장 높은 epoch의 모델과 학습 비용, 학습 기록을 돌려준다.
       모델을 뺀 결과는 save_dir/train_result.json에도 저장한다."""
       trainable, total = count_parameters(model)

       # Trainer 정의
       trainer = Trainer(model=model, args=args, train_dataset=train_data, eval_dataset=val_data,
                         data_collator=DataCollatorWithPadding(tokenizer), compute_metrics=compute_metrics)
       on_cuda = args.device.type == 'cuda'

       if on_cuda:
           torch.cuda.reset_peak_memory_stats()  # Trainer가 모델을 GPU로 옮긴 뒤이므로, 최댓값에 모델 가중치도 들어간다

       # 학습
       output = trainer.train()

       result = {
           'trainable_params': trainable,
           'total_params': total,
           'train_runtime': output.metrics['train_runtime'],  # 초
           'peak_memory_gb': torch.cuda.max_memory_allocated() / 1024**3 if on_cuda else None,
           'saved_mb': save_trainable(trainer.model, save_dir),
           'best_val_macro_f1': trainer.state.best_metric,
           'history': trainer.state.log_history,  # 스텝별 train loss와 epoch별 val 지표
       }

       (save_dir / 'train_result.json').write_text(json.dumps(result, ensure_ascii=False, indent=1), encoding='utf-8')

       # 다음 방식의 GPU 메모리 측정에 섞이지 않도록 모델을 CPU로 옮기고, optimizer 상태를 가진 trainer를 지운다
       model = trainer.model.cpu()
       model.zero_grad(set_to_none=True)
       shutil.rmtree(args.output_dir, ignore_errors=True)  # checkpoint 폴더
       del trainer
       gc.collect()
       if on_cuda:
           torch.cuda.empty_cache()
       return {**result, 'model': model}
   ```

4. **가중치 불러오기, 병합하기:** `PeftModel.from_pretrained()`, `merge_and_unload()`

   ```py
   from peft import PeftModel

   base = AutoModelForSequenceClassification.from_pretrained(model_name, num_labels=2)

   # 사전학습 모델 + 어댑터
   model = PeftModel.from_pretrained(base, "rte-lora-adapter")

   # W = W0 + (alpha/r)BA 로 병합
   merged = model.merge_and_unload()
   ```

5. **추론하기**: `Trainer()` 평가용 데이터로 재정의, `Trainer.predict()`

   ```py
   def evaluate_model(model, data: list[dict], tokenizer, args: TrainingArguments, label_ids: list[int]) -> dict:
       """data(보통 test)를 예측해 성능 지표, 혼동 행렬, 리뷰별 예측 label, 추론 속도를 돌려준다.
       label_ids는 라벨별 지표와 혼동 행렬의 순서이다."""
       # args에 epoch마다 평가하는 설정이 있어 eval_dataset이 필요하다. 학습은 하지 않으므로 predict에만 쓰인다
       # group_by_length를 켜 두면 예측 batch도 길이별로 묶여, preds가 data 순서와 달라진다. 그래서 예측에서는 끈다
       args = dataclasses.replace(args, **length_grouping_args(False))
       trainer = Trainer(model=model, args=args, eval_dataset=data, data_collator=DataCollatorWithPadding(tokenizer))
       # 첫 예측에는 처음 쓰는 계산과 처음 보는 텐서 모양을 준비하는 시간이 섞인다. 그래서 한 번 먼저 예측하고, 두 번째 예측의 속도를 잰다
       trainer.predict(data)
       output = trainer.predict(data)
       labels, preds = output.label_ids, output.predictions.argmax(axis=-1)
       assert (labels == np.array([row['labels'] for row in data])).all(), 'preds가 data 순서와 다르다'
       precision, recall, f1, support = precision_recall_fscore_support(labels, preds, labels=label_ids, zero_division=0)
       return {
           'accuracy': float(accuracy_score(labels, preds)),
           'macro_precision': float(precision.mean()),  # 세 라벨 값의 단순 평균
           'macro_recall': float(recall.mean()),
           'macro_f1': float(f1.mean()),
           'per_label': pd.DataFrame({'precision': precision, 'recall': recall, 'f1': f1, 'support': support}, index=label_ids),
           'confusion_matrix': confusion_matrix(labels, preds, labels=label_ids),  # 행은 정답, 열은 예측 label
           'preds': preds,  # data 순서대로의 예측 label
           'samples_per_second': output.metrics['test_samples_per_second'],  # 추론 속도: 1초에 예측한 리뷰 수
       }
   ```

## 📚 참고자료

- [arxiv.org](https://arxiv.org/pdf/2312.12148): Parameter-Efficient Fine-Tuning Methods for Pretrained Language Models: A Critical Review and Assessment
- [Prompt Engineering, PEFT, RAG - LLM이 외부 정보를 사용하는 세 가지 방법](https://ffighting.net/deep-learning-paper-review/language-model/prompt-engineering-peft-rag/)
- [arxiv.org](https://arxiv.org/pdf/2106.09685): LORA: LOW-RANK ADAPTATION OF LARGE LANGUAGE MODELS
- [github.com/microsoft/LoRA](https://github.com/microsoft/LoRA)
- [arxiv.org](https://arxiv.org/pdf/2005.14165): GPT-3, Brown et al.
- [Fig. 4 \| Schematic overview of four parameter-efficient fine-tuning...](https://www.researchgate.net/figure/Schematic-overview-of-four-parameter-efficient-fine-tuning-PEFT-methods-A-Adapter_fig3_413886792)
- [arxiv.org](https://arxiv.org/pdf/1902.00751) : Parameter-Efficient Transfer Learning for NLP
- [https://arxiv.org/pdf/2101.00190](https://arxiv.org/pdf/2101.00190): Prefix-Tuning: Optimizing Continuous Prompts for Generation
- [(PDF) Parameter-Efficient Fine-Tuning Method for Task-Oriented Dialogue Systems](https://www.researchgate.net/publication/372296173_Parameter-Efficient_Fine-Tuning_Method_for_Task-Oriented_Dialogue_Systems)
- [https://arxiv.org/pdf/2012.13255](https://arxiv.org/pdf/2012.13255): INTRINSIC DIMENSIONALITY EXPLAINS THE EFFECTIVENESS OF LANGUAGE MODEL FINE-TUNING
- [이퀄라이저 EQ란 무엇인가 — 현장 음향 기초 완전 가이드 \| SYM Consulting](https://blog.symconsulting.co.kr/equalizer-eq-audio-basics-complete-guide/)
