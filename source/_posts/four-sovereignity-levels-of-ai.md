---
title: Four sovereignity levels of AI
date: 2026-12-02 07:20:39
tags:
---

# Digital sovereignity & AI
First of all, when saying "AI", I'm primarily referring to LLMs for daily task assistance and "agentic work", like Claude, ChatGPT, and friends.
Most of the serious, state-of-the-art LLMs were developed and are run by one of the big US- and / or Chinese tech corporations. Not least because it takes insane amount of money to train and run them, smaller companies or public universities have basically no chance to compete today.

Even though those models work admittedly really well and and, most of the time, super useful for my daily work, the fact that morally questionable companies like OpenAI, Anthropic, xAI, etc. sit behind them is somewhat of a thorn in my side.
People who have been following my blog for a while can tell that I'm a big fan of keeping my data to my own, vs. sending it to cloud providers like Microsoft and Google. One reason is the [US CLOUD Act](https://en.wikipedia.org/wiki/CLOUD_Act), which essentially gives US authorities access to all my data when "needed". Chinese companies aren't any more trustworthy to be either.

Fortunately, there is growing public interest in moving away from "US big tech" and becoming less dependent in individual companies. [France](https://www.zdnet.com/article/france-leaves-windows-for-linux-desktop/), [Switzerland](https://itsfoss.com/news/switzerland-replace-microssoft-pilot/), the German federal state of [Schleswig-Holstein](https://www.heise.de/en/news/Goodbye-Microsoft-Schleswig-Holstein-relies-on-Open-Source-and-saves-millions-11105459.html) and the city of [Munich](https://www.heise.de/en/news/Munich-Open-Source-is-back-11484661.html) – just to name a few examples – haven recently undertaken significant efforts in that regard and I appreciate this trend. That's also why I co-founded [server.camp](https://server.camp) to support smaller organization to do just that. Besides that, it just feels super inefficient to me to send every byte (be it an LLM token or part of an Excel file) [across the Atlantic](https://www.submarinecablemap.com) and back.

Ditching Microsoft Office and Windows for self-hosted solutions is one thing. For AI inference, it's a different story though, mainly because running an LLM requires significant investments in (way overpriced, because of NVIDIA's quasi-monopoly) GPU servers.

# Levels of AI sovereignity
In the following, I present my own (definitely not at by any means "scientifically proper") classification scheme for the different options you have to use AI in a "digitally sovereign" manner.

## Level 1: Full local
This is the most "sovereign" and independent option you could have. It's what people at [/r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) discuss with great enthusiasm and basically about having a GPU server in your basement or a [SoC](https://de.wikipedia.org/wiki/System-on-a-Chip) machine like a Mac Mini or some [Ryzen AI](https://www.heise.de/en/news/Ryzen-AI-Max-AMD-competes-against-Apple-s-M4-Pro-with-a-thick-integrated-GPU-10228853.html)-powered PC with shared VRAM in your desk.

While the models developed by Anthropic, OpenAI & Co. are mostly proprietary and thus not available to self-host, fortunately, a collection of [open-weights](https://artificialanalysis.ai/?intelligence-category=open-weights-vs-proprietary) models exist today – including GLM (by z.AI), Qwen (by Alibaba) and DeepSeek – which are, according to [benchmarks](https://www.vals.ai/benchmarks/vibe-code) and my own anectodal evidence actually of comparable performance most of the time.

The idea is: you own the hardware and data ideally never physically leaves your room. The biggest challenge with this is the tremendous up front investment costs you'd have to take (not to speak of the running electricity costs during operation, which vary largely depending on where you're located). A decently sized consumer-grade GPU with ~32 GB of VRAM sells at beyond €3000 and is still way too small to run one of the 3-digits billion-scale frontier models. According to this great [LLM VRAM & GPU calculator](https://apxml.com/tools/vram-calculator), running DeepSeek V4.1-Flash, for example, needs ~256 GB VRAM, which is like eight [RTX 5090](https://www.idealo.de/preisvergleich/ProductCategory/16073F105524074.html)s, which cost ~ €7500 € on the German market.

So, while this is definitly the most desirable option to go about AI inference, it's hardly approachable though. For individuals, it's barely affordable and also not very much eonomically and ecologically efficient. For companies, it's a bit more interesting, because they'll usually have higher utilization and runnig a "mid-sized" model in the range of ~30 bn params at least don't require capex at the order of magnitude of a middle-class car. 

In fact, [Qwen3.8-27b](https://huggingface.co/Qwen/Qwen3.8-27B) and the like do very well for use cases like document chat (e.g. in [Paperless-ngx](https://docs.paperless-ngx.com/advanced_usage/#ai-features)), text understanding, automated transcriptions, customer support (e.g. when hooked up with a ticketing system like [Zammad](https://zammad.com/de/produkt/releases/7-3)) etc. For coding, any model that is at least remotely in the range of potentially being self-hostable is not sufficient though. As a software deveoper, you'll still definitely need one of the big frontier models today.

Btw., if you have a bias against NVIDIA (like I do), AMD chips nowadays do pretty well at inference too, as ROCm or Vulkan support among libraries like PyTorch, JAX, [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#hip) has become a lot better recently. So before purchasing hardware, check out AMD or Intel cards as well, as they are usually significantly cheaper still.
