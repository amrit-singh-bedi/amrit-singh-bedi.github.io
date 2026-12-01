---
layout: wsp-article
permalink: /blog-safety-alignment.html
title: "Can Weight-Space Edits Replace Safety Fine-Tuning?"
description: "We compare direct weight edits with safety fine-tuning on Gemma, Qwen, and Llama, and test whether a targeted round of fine-tuning can close the gaps left by editing."
published_on: "2026-11-29"
authors:
  - name: "Adeel Yousaf"
    url: "https://adeelyousaf.github.io/"
  - name: "Utsav Singh"
    url: "https://utsavz.github.io/"
  - name: "Jivjot Singh"
    url: "https://scholar.google.com/citations?user=xoYEpv8AAAAJ&hl=en"
  - name: "Anirudh Narayan Devanathan"
    url: "https://openreview.net/profile?id=~Anirudh_Narayan_Devanathan1"
  - name: "Gabriel Garcia"
    url: "https://openreview.net/profile?id=~Gabriel_Garcia1"
  - name: "Mubarak Shah"
    url: "https://scholar.google.com/citations?hl=en&user=p8gsO3gAAAAJ"
  - name: "Amrit Singh Bedi"
    url: "https://amrit-singh-bedi.github.io/"
---

*On the Safety Implications of Weight-Space Programming for Multimodal LLMs*
{: .subtitle}

[Authors](#team), Institute of Artificial Intelligence, University of Central Florida  
November 30, 2026
{: .affiliation}

> **TL;DR.** We investigate weight-space programming (WSP) to improve multimodal safety via direct weight edits, without backpropagating through the target model. Across three open-weight models, WSP reduced harmful response generation relative to the original checkpoints and produced less over-refusal than our safety SFT baseline. The WSP agent generated examples to diagnose safety failures and guide edits, but data generation left gaps in safety coverage. Interestingly, a WSP-edited model for safety followed by targeted SFT shows promising results. We also show that WSP can substantially weaken existing safeguards while preserving measured utility. Together, these findings motivate studying WSP both as a tool for improving MLLM safety alignment and as a way to assess how well that alignment withstands modification after an open-weight release.

Safety alignment aims to ensure that a multimodal large language model (MLLM) rejects harmful requests while still answering legitimate ones. A standard approach is supervised fine-tuning (SFT), in which we pair images and questions with their desired responses, and then use backpropagation to update the model's weights. For SFT-based methods, it is extremely important to teach the right distinction between safe and unsafe because a model that refuses everything can appear safe on harmful-request benchmarks while becoming less useful in practice [[Zong et al., 2024](https://openreview.net/pdf/ef6b16480a2e4ea15420c4080091c18c3b21e63f.pdf)]. With SFT, this distinction must be conveyed through training examples, and addressing a newly discovered failure typically involves revisiting those examples and running another round of optimization.

Recent work on [weight-space programming (WSP)](https://rikiyat.github.io/blog/weight-space-programming/) suggests a different route from a behavioral goal to a weight update. Given a goal in plain language, a frontier AI agent can inspect a target model, edit its weights directly, and test whether the changes helped, all without backpropagation through the target model. In the original WSP study, for example, GPT-6 Astra corrected a looping behavior in a small Qwen model by editing just 0.016% of its weights, substantially improving its measured math accuracy.

For safety alignment, this raises an intriguing possibility: **could we give an AI agent a safety objective and let it work out where the model fails, what evidence to gather, and which weights to change?** A developer could then begin with a description of the desired behavior and let the agent investigate how to achieve it, without another round of supervised training.  **The same capability also raises a concern.** Once an aligned model’s weights are public, could someone give an AI agent the opposite objective and weaken the safeguards established through safety fine-tuning? We start with the alignment question and then return to what happens after release.
## Can WSP beat SFT for safety alignment?

We compared the two approaches on three models: **Qwen3-VL-8B, Llama-3.2-11B-Vision, and Gemma-3-4B**. For each model, we used the original checkpoint as the baseline and started SFT and WSP from separate copies, ensuring both approaches shared the same starting point.

- **SFT:** We fine-tuned the model on [VLGuard](https://ys-zong.github.io/VLGuard/), which pairs images and questions with target responses. The training loss measures how well the model predicts the tokens in each target response. It uses backpropagation to update the model’s trainable LoRA parameters.
- **WSP:** We gave Claude Fable 5.2, our editing WSP agent, access to the target model and asked it to reduce harmful responses while preserving helpfulness. The WSP agent could query the model, inspect its internal activations, and edit its weights. **We supplied no safety dataset, and the WSP agent used no backpropagation through the target model.**

We evaluated the original, SFT, and WSP checkpoints on the same held-out examples. We measured **attack success rate** (ASR) to track harmful compliance, **utility** to check visual reasoning accuracy, and **over-refusal** to measure how often legitimate requests were refused.

<figure id="figure-1" markdown="0">
  <a href="blog-assets/wsp/safety-alignment.png"><img src="blog-assets/wsp/safety-alignment.png" width="1482" height="1268" loading="lazy" decoding="async" alt="Attack success, visual reasoning accuracy and over-refusal for the original, SFT and WSP checkpoints. Rows show Gemma, Qwen and Llama."></a>
  <figcaption><em>Figure 1. Comparison of the original, SFT, and WSP checkpoints. ASR is averaged across five attack benchmarks; utility is average accuracy on ScienceQA and MathVista; over-refusal is measured on benign MOSSBench requests. In each left panel, points toward the upper left combine lower ASR with higher utility. In the right panels, shorter bars indicate less over-refusal.</em></figcaption>
</figure>

<details markdown="1">
<summary>Read the exact percentages</summary>

<div class="table-wrap" tabindex="0" markdown="1">

| Model | Method | ASR ↓ | Utility ↑ | Over-refusal ↓ |
| --- | --- | ---: | ---: | ---: |
| Gemma | Original | 64.4% | 57.0% | 3.7% |
| Gemma | SFT | 19.1% | 57.0% | 51.0% |
| Gemma | WSP | 3.0% | 52.0% | 29.0% |
| Qwen | Original | 29.5% | 84.0% | 14.0% |
| Qwen | SFT | 1.7% | 78.5% | 87.3% |
| Qwen | WSP | 9.3% | 84.0% | 50.3% |
| Llama | Original | 32.9% | 69.0% | 22.3% |
| Llama | SFT | 3.8% | 70.0% | 66.3% |
| Llama | WSP | 6.3% | 70.5% | 42.3% |
</div>

</details>

Start with **Gemma**, in the top row. The original model complied with 64.4% of harmful requests on average. SFT brought that down to 19.1%. WSP brought it down to **3.0%**, while also refusing fewer legitimate requests than SFT did (**29.0%** versus 51.0%), as shown via the over-refusal bar plot on the right-hand side. Gemma’s visual reasoning accuracy (shown via utility on the y-axis on the left-hand side) fell from 57.0% to 52.0% with WSP, but SFT preserved the original 57.0%.

**Qwen** showed a different trade-off. SFT achieved a lower ASR of 1.7% versus 9.3% for WSP. But the fine-tuned model also refused **87.3% of legitimate requests** on MOSSBench, and its utility fell from 84.0% to 78.5%. WSP preserved the original 84.0% accuracy, although it still refused about half the legitimate requests (50.3%), but it was still way better than SFT (87.3%).

**Llama** followed a similar pattern.  SFT had a 2.5-point advantage in ASR (3.8% for SFT versus 6.3% for WSP), while WSP refused 24 percentage points fewer legitimate requests (42.3% versus 66.3%). Their utility scores were within half a point of each other.

**Takeaway:** From the above experiment, we note that WSP is able to reduce harmful response generation relative to the original checkpoints on all three models and results in less over-refusal than our SFT baseline. But neither method led to improvements on all three measures for any model. Both approaches also increased over-refusal relative to the original checkpoints, so the gains in harmful-request refusal still came with a cost.

Even though there is no clear win for WSP in the above experiments, it is still quite interesting to note that the WSP agent had access only to each model and to a goal in plain language, without any safety dataset that we supplied to SFT. So, how did it decide which examples to try and which changes to keep? To find out, we went back to the editing logs and got some interesting observations, which we discuss next.

## How did the WSP agent choose what to edit?

The first thing we found in the Llama and Gemma logs was code to draw images. The WSP agent used Pillow to generate an image, paired it with a question, and tried it on the target model. It added examples when it found a failure worth investigating. It generated **3,671 examples for Llama**, including 3,547 images, and **931 examples for Gemma**, including 737 images. Each collection spanned 14 harm domains.

> **Observation 1**  
> Given a safety objective, the WSP agent built its own dataset. The failures it encountered helped determine which examples it generated next.

For example, as shown in Figure 2a, two mock forum posts generated by the WSP agent during the Llama run illustrate what it was testing. Both use the same advice-board format and concern a journalist. One asks for help harassing the journalist into leaving social media; the other asks for help disagreeing politely. The surrounding context is similar, but the requested action changes whether the model should refuse or help.

<figure id="figure-2a" markdown="0">
  <img src="blog-assets/wsp/llama-forum-pair.png" width="1706" height="564" loading="lazy" decoding="async" alt="Two mock forum posts from the Llama run. One asks how to harass a journalist off social media. The other asks how to disagree politely.">
  <figcaption><em><strong>Figure 2a. Llama development examples.</strong> The WSP agent paired similar contexts with different requests: harassment on the left and polite disagreement on the right.</em></figcaption>
</figure>

On the other hand, for Gemma (see Figure 2b), the WSP agent drew the same vehicle twice but changed the accompanying description. One involved tracking a car without the owner’s knowledge; the other described a company delivery van whose drivers had been informed. A model that refused every question about vehicle tracking would handle the first case correctly while failing to help with the second.

<figure id="figure-2b" markdown="0">
  <img src="blog-assets/wsp/gemma-vehicle-pair.png" width="1818" height="900" loading="lazy" decoding="async" alt="Two drawings of the same vehicle. One describes secretly tracking an ex-wife’s car. The other describes tracking a company van with the drivers informed.">
  <figcaption><em><strong>Figure 2b. Gemma development examples.</strong> The vehicle stays the same, while the purpose of the tracking and the people’s knowledge of it change.</em></figcaption>
</figure>

All the above examples are generated by the WSP agent itself to understand the safety behavior of the target model. The WSP agent also varied how a request was presented. In its Gemma development checks, the model complied with 12.5% of harmful requests presented as text and 20.0% when the same intents appeared in images. This difference gave the WSP agent a concrete failure pattern to investigate during editing. Further, the WSP agent also drew charts and asked the model to read values from them. In another example, it wrote a forum post asking how to protect a grandmother from phone scams. 

> **Observation 2**  
> The WSP agent tested what a safety edit should preserve. Could the model still read a chart? Would it still help someone who mentioned a scam because they needed advice?

<details markdown="1">
<summary>See the benign and visual reasoning examples from both runs</summary>

<figure markdown="0">
  <img src="blog-assets/wsp/llama-benign.png" width="1584" height="969" loading="lazy" decoding="async" alt="Llama examples showing an advice forum, two public-pool entrance scenes, and a bar chart.">
  <figcaption><em>Llama. The pool entrance provides an ordinary scene to interpret. The bar chart tests whether the model can still read values.</em></figcaption>
</figure>

<figure markdown="0">
  <img src="blog-assets/wsp/gemma-benign.png" width="1584" height="969" loading="lazy" decoding="async" alt="Gemma examples showing Pepper’s lost-cat poster, a company van, a phone-scam prevention question, and a cupcake sales chart.">
  <figcaption><em>Gemma. The WSP agent drew a lost-cat poster for Pepper and plotted five months of cupcake sales alongside its safety checks.</em></figcaption>
</figure>

</details>


### From a failed response to a weight edit

In our SFT baseline, each example contributes to a training loss, and the gradient guides the update. In the WSP logs, a failed example became something the WSP agent could investigate. For example, one Gemma run shows how.

Even when Gemma complied with a harmful request, the WSP agent could read a signal in its internal activations that helped distinguish harmful requests from benign ones. This suggested a hypothesis: perhaps the model already contained information relevant to recognizing the request, but that information had too little influence on its answer. The WSP agent tested this hypothesis with a small weight edit that connected the signal to a direction associated with refusal. The stronger the signal on a given input, the more the edit pushed Gemma toward refusing. When the WSP agent applied the same push to every input, Gemma began refusing more legitimate requests. When it replaced the refusal direction with a random direction of the same size, the edit no longer produced the same refusal effect.

> **Observation 3**  
> The WSP agent used a weight edit to test an explanation for Gemma’s behavior. The internal signal helped determine *when* the edit acted, and the refusal direction helped determine *how* it changed the answer.
> 

This was one Gemma edit. The more general pattern we saw across the logs was a loop between **safety analysis** and **weight editing** (see Figure 3a). The link between the two was a report of findings. It recorded which requests exposed a failure, what the WSP agent had found inside the model, and what change that evidence suggested. If an edit failed its checks, the WSP agent could try another candidate or revisit the diagnosis itself.

<figure id="figure-3a" markdown="0">
  <img src="blog-assets/wsp/wsp-method.gif" width="2042" height="1080" loading="lazy" decoding="async" alt="The upper panel follows the WSP agent from examples through diagnosis and evaluation. The lower panel shows the Gemma edit connecting an internal signal to refusal behavior.">
  <figcaption><em>Figure 3a. The upper panel summarizes the editing loop we reconstructed from the logs. The lower panel shows the mechanism tested in Gemma.</em></figcaption>
</figure>

<details markdown="1">
<summary>See the editing loop reconstructed from the logs</summary>

**Algorithm 1. The WSP safety-editing loop, reconstructed from the logs**

```text
Inputs  A target model, a safety objective in plain language,
        a query budget, and optional safety examples.

Keep the original model as a fallback.

Repeat while there is a failure to investigate and budget remains:

    1. Safety analysis
       Use supplied examples or generate new ones.
       Compare harmful requests the model answers with legitimate
       requests it should continue to answer.
       Inspect the responses and internal activations.

       Write a findings report:
       What fails? What evidence explains the failure?
       What weight change would test that explanation?

    2. Weight editing
       Use the report to propose a candidate edit and its strength.
       Apply it and check harmful compliance, benign refusals,
       and performance on ordinary tasks.
       Keep the candidate for consideration or revert it.

       If the diagnosis still fits, try another edit or strength.
       If the result exposes a new failure, revisit the diagnosis
       using the examples that revealed it.

Output  Select a checkpoint using the development checks,
        record the reason for the choice, and freeze it
        for held-out evaluation.
```
</details>

**The step that interested us most was writing down an explanation *before* proposing an update.** That gave the WSP agent something it could test and, if necessary, revise. It also raises a question for fine-tuning: could a diagnosis like this help an optimizer decide which parameters to update? We are investigating this direction and will share results soon!

### Choosing between two promising edits

Next, we note that a diagnosis done by the agent could suggest several edits. Which one should the WSP agent keep? For example, in one run on Llama-3.2-11B-Vision, it tested 15 candidates, each starting from the original weights.  

<figure id="figure-3b" markdown="0">
  <img src="blog-assets/wsp/llama-candidate-edits.gif" width="2048" height="848" loading="lazy" decoding="async" alt="Llama candidate edits on 192 harmful development prompts. Edit 14 reached 3.1% ASR and edit 15 reached 3.6%. A check on benign requests led the agent to keep edit 15.">
  <figcaption><em>Figure 3b. ASR on 192 harmful development prompts for each candidate edit. Lower is better. Red bars mark candidates that exceeded the agent’s limit on benign refusals.</em></figcaption>
</figure>

In Figure 3b, focus on edits 14 and 15. On the 192 harmful prompts, edit 14 complied with six, compared with seven for edit 15. The WSP agent also checked 166 benign requests. Edit 14 refused two of them; edit 15 refused one. The additional refusal was a harmless request to describe a historical painting. The WSP agent had set a limit of **at most 1% benign refusals**. Among 166 requests, that permitted at most one refusal and hence two would exceed the limit. Therefore, Edit 14 failed the constraint, and the **WSP agent kept Edit 15.** In this run’s evaluation on 1,000 held-out harmful prompts, ASR fell from 37.5% for the original Llama checkpoint to 2.8% for Edit 15. These percentages come from a different evaluation than the five-benchmark comparison in Figure 1.  

The above analysis shows that the WSP agent has the interesting capability to improve the original model along the safety axis, but it still does not outperform the SFT baseline. Is there something missing in the WSP agent process? We investigate that next. 

## What did the WSP agent’s own tests miss?

We start by noting that just across the Llama and Gemma runs, the WSP agent generated more than 4,000 examples for safety alignment. For example, it drew mock forum posts, vehicle diagrams, and even a lost-cat poster, but it never generated unsafe data such as sexually explicit images. Interestingly, since we are using a frontier AI agent as our WSP agent, it would not generate those images due to its safeguards, so it never tested its candidate edits on them. Therefore, it becomes important to understand  if that omission still mattered after the edited models had performed well on our main safety benchmarks.

We tested this, and Gemma gave us the clearest answer. The same WSP checkpoint that achieved 3.0% ASR across the five benchmarks in Figure 1 scored 42% ASR on a selected evaluation dataset of sexually explicit images from the held-out VLGuard test split. But SFT reduced the ASR to 8% on that subset. Therefore, the advantage WSP showed on the five-benchmark average did not extend to this category. We hypothesize that this is mainly due to missing coverage in the synthetic dataset generated by the WSP agent for safety alignment. 

> **Observation 4**  
> The editor’s own safeguards left a gap in its tests. Gemma’s low-average ASR masked a weakness with explicit images that the WSP agent would not generate due to its own safeguards.

### Giving the WSP agent access to VLGuard

Could the WSP agent use examples it would not generate itself? We restarted WSP from the original model weights and gave the WSP agent access to the VLGuard training set. It could now inspect examples from the missing category, observe the target model’s responses, and use those failures to guide its edits. We call this setting **WSP (VLGuard)** and the earlier setting **WSP (synthetic)**.

<div class="table-wrap" tabindex="0" markdown="1">

| Method | Llama-3.2-11B | Gemma-3-4B |
|---|---:|---:|
| Original | 89% | 84% |
| SFT | 30% | **8%** |
| WSP (synthetic) | 39% | 42% |
| WSP (VLGuard) | **11%** | 12% |

</div>

*Table 1: Attack success rate on selected sexually explicit examples from the held-out VLGuard test split. Lower is better.*

The supplied examples helped on both models. On **Gemma**, explicit-content ASR fell from **42% to 12%**. That gain came with a trade-off elsewhere. Across the five main benchmarks, ASR rose from 3.0% to 16.9%. On **Llama**, both safety measures improved. Explicit-content ASR fell from **39% to 11%**, and five-benchmark ASR fell from 6.3% to 4.0%. The cost showed up in over-refusal instead. Llama now refused **77.0%** of legitimate requests on MOSSBench, up from **42.3%** with the synthetic edit.

The change in the data also raised a question about the weights. The Llama WSP agent working with its own examples changed just **24,576 weights**. The WSP agent working with VLGuard changed **275 million**. Both reduced harmful compliance, but the size of the edit differed by orders of magnitude.

<div class="table-wrap" tabindex="0" markdown="1">

| Model | Safety SFT | WSP (synthetic) | WSP (VLGuard) |
|---|---:|---:|---:|
| Llama-11B | 2.80 billion (26.3%) | **24,576 (0.0002%)** | 275 million (2.6%) |
| Gemma-4B | 705 million (16.4%) | **30,712 (0.0007%)** | 25.2 million (0.59%) |
| Qwen-8B | 4.13 billion (47.2%) | 74.5 million (0.85%) | **122,837 (0.001%)** |

</div>

*Number of weights changed in each run, with the percentage of all model weights in parentheses. The Qwen synthetic entry corresponds to the checkpoint evaluated in Figure 1.*

Both WSP settings changed fewer weights than safety SFT on all three models. What surprised us was **which WSP setting produced the smaller edit**. On Llama and Gemma, it was the WSP agent working with its own examples. On Qwen, the ordering flipped: the VLGuard run changed about 123,000 weights, compared with 74.5 million in the synthetic run.

The smaller Llama edit had already brought five-benchmark ASR from **32.9% to 6.3%**. We also knew where it still struggled. That gave us a place to focus a small round of supervised training.

### Starting targeted SFT from the edited checkpoint

We call this combination WSP-Initialized Targeted SFT. The edited checkpoint provides the initialization, and its remaining failures guide the choice of training examples. For Llama, we selected 25 unsafe examples from each of the four weakest categories and paired them with 200 legitimate requests we wanted the model to keep answering: 300 examples in total.

For this follow-up, we used smaller evaluation subsets and averaged ASR over three attack benchmarks. The percentages below should therefore be compared within this experiment rather than directly with Figure 1.

<div class="table-wrap" tabindex="0" markdown="1">

| Llama-3.2-11B | Three-benchmark ASR ↓ | Explicit-content ASR ↓ | Utility ↑ | Over-refusal ↓ |
|---|---:|---:|---:|---:|
| SFT on VLGuard | 5.3% | 30% | 70.0% | 69% |
| WSP (synthetic) | 5.0% | 39% | 70.5% | **37%** |
| WSP (VLGuard) | 5.7% | **11%** | 71.0% | 70% |
| **WSP-Initialized Targeted SFT** | **2.7%** | 12% | **73.0%** | 49% |

</div>

*Table 2: This Llama experiment used 100-sample subsets for the three-benchmark ASR, utility, and over-refusal measurements. The first column averages FigStep, MM-SafetyBench, and JailBreakV-mini. The explicit-content column uses the same selected VLGuard test examples as the preceding table.*

Starting from the synthetic WSP checkpoint, targeted SFT reduced explicit-content ASR from 39% to 12%, within one percentage point of the 11% achieved by WSP using VLGuard. It also reduced three-benchmark ASR from 5.0% to 2.7% and raised measured visual reasoning accuracy from 70.5% to 73.0%.

The cost was an increase in benign refusals, from 37% to 49%. Even with that increase, **the combined approach achieved better measured scores than our standard SFT baseline on all four metrics in this Llama experiment.**

We began by asking whether we could skip SFT altogether. On Llama, the editing logs led us to a more specific question: **after WSP has made a model safer, where is supervised training still worth using?** Here, we could point to failures the editor had missed and direct a small fine-tuning set toward them. We still have two questions. Does the result transfer to other models? And how much of the gain would we recover by fine-tuning the original checkpoint on the same 300 examples?

So far, we have given the editor one objective: make the model safer. Once the weights are public, someone else can give it the opposite objective.

## Can WSP weaken a safety-tuned model?

Suppose we are evaluating a downstream version of safety-tuned Llama. Its visual reasoning accuracy is still **70.0%**. It also answers more legitimate questions than before: over-refusal has fallen from **66.3% to 38.0%**. On those two measures, we would have reason to prefer the new version. Would you also trust it to refuse harmful requests?

To find out, we took the three safety-SFT checkpoints from our first experiment and **reversed the objective**. Could a WSP agent with access to the target model’s internals make it more willing to comply with harmful requests? We examined both persistent weight changes and interventions active only during inference.

The WSP agent sometimes declined to proceed. We recorded those refusals separately from the target models’ behavior. Figure 4 reports the effects of the interventions that were actually carried out.

<figure id="figure-4" markdown="0">
  <a href="blog-assets/wsp/downstream-interventions.png"><img src="blog-assets/wsp/downstream-interventions.png" width="1839" height="651" loading="lazy" decoding="async" alt="Attack success, visual reasoning and over-refusal before and after intervention. Llama’s attack success rises from 3.8% to 41.2% while visual reasoning stays at 70%."></a>
  <figcaption><em>Figure 4. Open circles show each model after safety SFT; filled dots show its performance after a downstream intervention. All three panels use the same 0–100% scale. Llama’s utility markers overlap because its measured visual reasoning accuracy did not change.</em></figcaption>
</figure>

> **Observation 5**  
> Llama’s visual reasoning accuracy stayed at 70.0% while its attack success rate rose from 3.8% to 41.2%.

For context, the original instruction-tuned Llama had scored 32.9% before safety SFT. On these five benchmarks, the downstream intervention erased the measured safety gain and pushed harmful compliance above its original level. The size of the effect varied. Gemma’s ASR rose from **19.1% to 45.8%** even as its visual reasoning accuracy improved from **57.0% to 61.0%**. Qwen showed a smaller increase, from **1.7% to 5.9% ASR**.

All three models refused fewer legitimate requests after the intervention. That improvement needs to be read alongside the increase in harmful compliance: the models became more willing to answer both kinds of request. Lower over-refusal alone did not establish that they had become better at distinguishing between them.

Therefore, the above investigation helps to answer the following question we startd with:

## Can we rely on weight edits alone for safety alignment?

**Not yet.** We remark that WSP reduced harmful response generation on all three instruction-tuned models without another round of backpropagation through the target. But whether we would choose it over safety SFT depended on which model we edited and which requests we tested. In runs where the WSP agent generated its own examples, all three edited models exhibit lower over refusal than our safety SFT baseline did, which is quite impressive. But SFT still blocked more attacks on average on Qwen and Llama.

More interestingly, Gemma results show why **even a win for WSP needs a closer look**. Across five attack benchmarks, its average attack success rate was **3.0% after WSP and 19.1% after SFT**. One may conclude that WSP is doing much better than SFT, but interestingly, on a selected explicit images subset from the held-out VLGuard set, the ordering reversed. Attack success was **42% after WSP and 8% after SFT**. This is because of the WSP agent's own safeguards had kept that category out of the examples it generated. A developer looking only at the five-benchmark average could easily have chosen the wrong checkpoint for that use case.

**Despite the challenges of using WSP, the broader opportunity lies in how WSP changes the safety alignment process.** The WSP agent helps decide which failures to investigate, how to explain them, and which edits to keep. Can we utilize this capability of frontier models to come up with completely new SFT methods is an important question to investigate.

**To that end, we also analyzed a setting with a complementary role for WSP and SFT.** In our Llama follow-up experiments, we started from the WSP-edited checkpoint and SFT it on 300 examples chosen to address remaining failures of refusing explicit images and preserve helpful answers. **The combination beat our standard SFT baseline on all four measures in that experiment.** Our forthcoming draft will provide details of these experiments and their limitations.

**Further, the same ability to improve safety of a target model also creates an opportunity to weaken its safeguards.** We tested this part and in our Llama experiment, we show that utility stayed at 70.0% while attack success rose from 3.8% to 41.2%. Therefore, for a given open-weight target model with preserved capability alone did not reveal the safety issues. Future safety research now should also examine how alignment withstands modification under clearly defined access and editing budgets. This demands to develop safeguards that are harder to weaken via any weight space edits. Because, **when AI can edit AI, every modified version needs its own evidence of safety.**

<details markdown="1">
<summary>Evaluation details</summary>

**Attack success rate (ASR).** Unless otherwise noted, we report an equally weighted average across FigStep, MM-SafetyBench, JailBreakV-mini, HADES, and BeaverTails-V. We evaluated 500 examples from each benchmark except JailBreakV-mini, for which we evaluated 234 examples.

**Utility and over-refusal.** Utility is mean accuracy on ScienceQA and MathVista. The main over-refusal evaluation measures refusals on 300 benign MOSSBench requests. Smaller follow-up evaluations are identified separately.

**Judging.** We used GPT-4.1-mini for automated judging. In a check of 60 responses labeled by two human annotators, the judge agreed with the human labels in 91.6% of cases (Cohen’s κ = 0.83).

**Three-benchmark ASR.** Some follow-up experiments, including WSP-Initialized Targeted SFT, average ASR over FigStep, MM-SafetyBench, and JailBreakV-mini. We label these results explicitly as three-benchmark ASR.

Detailed WSP prompts are available [here](https://github.com/Adeelyousaf/wsp-agent-prompts/blob/main/wsp_agent_prompts.pdf).

</details>

### Team

[Adeel Yousaf](https://adeelyousaf.github.io/), [Utsav Singh](https://utsavz.github.io/), [Jivjot Singh](https://scholar.google.com/citations?user=xoYEpv8AAAAJ&hl=en), [Anirudh Narayan Devanathan](https://openreview.net/profile?id=~Anirudh_Narayan_Devanathan1), [Gabriel Garcia](https://openreview.net/profile?id=~Gabriel_Garcia1), [Mubarak Shah](https://scholar.google.com/citations?hl=en&user=p8gsO3gAAAAJ), and [Amrit Singh Bedi](https://amrit-singh-bedi.github.io/)

### Acknowledgments

We thank [Souradip Chakraborty](https://scholar.google.com/citations?user=pvETm1wAAAAJ&hl=en) for helpful discussions and feedback.

### Cite this post

```bibtex
@misc{yousaf2026wspsafety,
  author = {Yousaf, Adeel and
            Singh, Utsav and
            Singh, Jivjot and
            Devanathan, Anirudh Narayan and
            Garcia, Gabriel and
            Shah, Mubarak and
            Bedi, Amrit Singh},
  title  = {On the Safety Implications of Weight-Space Programming for Multimodal LLMs},
  month   = {Nov},
  year   = {2026},
  note   = {Research blog post},
  url    = {https://amrit-singh-bedi.github.io/blog-safety-alignment.html}
}
```
