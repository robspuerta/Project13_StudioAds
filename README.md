# Studio Ads

An AI video-ad studio run by one person and two agents.

<p align="center">
  <img src="assets/studio-ads-reel.gif" width="270" alt="Clips from four AI-generated Christmas ads: three for TequePops and one for Parfait">
  <br>
  <sub>Spec ads made by the studio. Watch them with sound: <a href="https://robspuerta.github.io/reference-assets/">TequePops Christmas trilogy</a> · <a href="https://robspuerta.github.io/reference-assets/parfait/">Parfait Christmas spot</a></sub>
</p>


## Context
**It started with vertical dramas.** Short serialized fiction made for the phone is one of the fastest-growing formats in entertainment, and the new text-to-video models made it possible to produce it without a camera crew. That was my first bet. Fast iteration showed me what the models could and couldn't do, and those failures became the first rules of the pipeline.

**Then I pivoted to commercial video ads.** Each drama episode needed to be 90 seconds long, costing three times a 30-second commercial, and dramas are a consumer play, while ads are B2B with a clear buyer. Brands that invest in video ads spend $5,000 or more per production on actors, locations, lighting, sound, editing and much more. Those brands are the long-term target.

**To test the idea, I started small.** Before going after the bigger fish, I needed proof. Small and medium businesses are more open to giving feedback, so they were the place to iterate on real reactions and collect testimonials before scaling up.

## Two agents
1. **VideoToPrompt** studies successful video ads and reverse-engineers them into structured prompts, building a library of what works.
2. **PromptToVideo** researches a brand (fonts, colors, current ads, and whether the goal is awareness or conversion), finds its decision makers, applies the library to generate new ads, and publishes them to a review page for the brand.

```mermaid
flowchart LR
    subgraph R["Reverse engineer ads"]
        direction TB
        subgraph r1[" "]
            direction LR
            A[Successful ads] --> B(VideoToPrompt) --> C[(Library of<br>good practices)]
        end
        r1 <-. learning loop .-> G1[Evals and<br>acceptance criteria]
    end
    subgraph N["New ad generation"]
        direction TB
        subgraph r2[" "]
            direction LR
            D[Brand assets<br>and goals] --> E(PromptToVideo) --> F[Video Ads<br>for the Brand]
        end
        r2 <-. learning loop .-> G2[Evals and<br>acceptance criteria]
    end
    R -- good practices --> N

    classDef agent fill:#1f6feb,stroke:#0b3d91,stroke-width:2px,color:#fff,font-weight:bold
    classDef evals font-size:11px
    classDef section fill:none,stroke:#8b949e,stroke-width:1.5px,font-weight:bold
    class B,E agent
    class G1,G2 evals
    class R,N section
    style r1 fill:none,stroke:none
    style r2 fill:none,stroke:none
```

**Note:** For consistency, each agent had its own evals to define what "good" and "bad" results looked like. Each agent also had specific skills, for example, "post-prod-skill" to add voice-over, music, sound effects and the end card. I was the "human in the loop," making the decisions that matter: concept and image approvals, the final cut, and every message sent to a brand.

## My Role
- **Research and Pivoting.** Found new business cases in growing markets and defined their audiences and value propositions. Got hands-on early with rapid, purpose-driven experiments, iterating on the results.
- **Every error became an eval.** I logged each failure, turned it into an eval case, and added it as an acceptance criterion which the pipeline used to check its own output in the next round. **Knowledge compounded** instead of starting from zero.
- **Faster every round.** The rule was simple: each experiment had to beat the last one and teach me something new. The first ad took over a week with a bad result, then 3 days, and a few rounds later, a new concept went from idea to published in the same day with surprisingly good quality.
- **Real problems, real feedback.** Once a decent quality was achieved, the main goal was getting real feedback to iterate on.

## Going to the brands
I screened 19 local businesses and kept the ones actively running video ads. Then I made ads for them for free and shared them with their decision makers: show the value first, ask later. TequePops received a Christmas trilogy (dinner, night, and morning with the same family), and Parfait received a Christmas spot. The feedback on quality was positive.

## What I learned
There is real potential here, and it grows every month as cheaper and better models launch. Production is no longer the hard part. The core is choosing the right brand and the style that matches its audience and the AI production capacity.

One signal points the way. Realistic scenes still feel slightly off, while productions a camera can't shoot (a jump into a volcano, the bottom of the ocean, creatures that don't exist) land much better. AI fits expensive or impossible productions, not as a replacement for ordinary ones.

## Impact
- **5 finished ads**, from over a week to same-day per ad.
- **About $25 per finished 30-second ad**, against $5,000+ for a traditional production.
- **Spec ads shared with 2 brands**, with positive feedback on quality.

<table>
  <tr><th width="33%">Christmas dinner (TequePops)</th><th width="33%">Christmas night (TequePops)</th><th width="33%">Even aunt likes it (Parfait)</th></tr>
  <tr><td width="33%" valign="top"><video src="https://github.com/user-attachments/assets/881d5188-d04b-4da7-b12d-8a94ce1749f5" width="250" controls></video></td><td width="33%" valign="top"><video src="https://github.com/user-attachments/assets/badfbc53-6a61-445d-8fd9-1519187d7b59" width="250" controls></video></td><td width="33%" valign="top"><video src="https://github.com/user-attachments/assets/f86126e0-1cfd-4583-a9dc-0917e3a02d48" width="250" controls></video></td></tr>
</table>



https://github.com/user-attachments/assets/909f8626-59c1-4c79-83df-7d96a03d842a




https://github.com/user-attachments/assets/c85c414f-0179-4604-8e30-e10c7fac838d



https://github.com/user-attachments/assets/39e9d9ab-542e-44d7-bd33-17a722ab6e79




---
[Back to Robin's profile](https://github.com/robspuerta)
