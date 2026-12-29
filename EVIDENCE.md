# What was found: Batch rollouts

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 1 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Volume exists in labs: GigaWorld-1 analysed over 324,000 simulated runs (https://arxiv.org/abs/2607.02642), and RoboWorld says slow inference limits large-scale throughput (https://arxiv.org/abs/2607.01060). But RoboWorld also reports that repeating a full 8-policy benchmark takes only 100 H100 GPU hours (https://arxiv.org/html/2607.01060v3). No one was found complaining about the bill.

## Who might pay
Robot-model teams that train or test policies inside large video world models; most found so far are research labs with their own GPUs.

## What the second check changed
The status stays, but the gap is smaller than the first answer said, so I lower promise from 2 to 1. (1) The first answer said Nebius's interruptible offer was not specific to world models. Its Physical AI Workbench documentation shows that Cosmos deployments on its machines use interruptible GPUs by default, that workflows can request them, and that interrupted runs can be resumed. It also includes a playbook for adding any world model. The customer still writes the rollout job, and saving in the middle of a stage is limited. (2) The first answer missed companies running policies inside world models: One Robot (Y Combinator Winter 2026) offers this on a model trained on the customer's data, and Runway ran 1,450 simulated trials across eight policies and invited access requests. Runway's policy-evaluation page now shows only its Praxis-1 robot policy, so I cannot confirm that service is still offered. (3) The first answer could not rule out bulk use at OpenRobotics. Its limits page can: 8 jobs queued or running per key, no bulk discount listed, and prices set at a base fee plus about three times the GPU time. The programming docs add a cap of 32 jobs per account. (4) Cumulus Labs already sells interruptible GPUs at $4.32 against $7.76 an hour and half-price batch runs for language models, so adding Cosmos would be easy. The saving on a 100-hour benchmark is only about $110 at Spheron's current prices (my arithmetic). Besides 4 web searches, I made 4 GitHub repository lookups for this idea, outside the shared pool.

## Closest matches
- [Nebius Physical AI Workbench: preemptible machines](https://github.com/nebius/nebius-physical-ai/blob/main/docs/workbench/preemptible-vms.md) (open source, near): Free toolkit for Nebius's paid cloud that deploys NVIDIA Cosmos and robot tools on interruptible GPUs by default and tells users to save progress to storage and rerun from the last checkpoint.
- [One Robot](https://www.onerobot.io/) (company, near): Trains a world model on a customer's robot data, runs the customer's policy inside it to find failures, and generates training data to fix them; no batch prices are shown.
- [Runway GWM-Robotics policy evaluation](https://runwayml.com/research/accelerating-robot-policy-evaluation) (company, near): Ran eight robot policies inside its video world model for 1,450 simulated trials, reported 0.95 correlation with real results, and offered access on request; its product page no longer describes this service.
- [OpenRobotics pricing and limits](https://www.openrobotics.dev/docs/limits.md) (company, near): Lists a limit of 8 queued or running jobs per key and per-call prices built from a base fee plus about three times the GPU time, with no bulk discount shown.
- [Cumulus Labs](https://www.cumuluslabs.io/pricing) (company, near): Rents interruptible B300 GPUs at $4.32 an hour against $7.76 on demand, sets a half-price target for batch language-model runs, and offers Cosmos 3 only as a dedicated setup by quote.
- [Prioritized Rollouts (U-GROW)](https://arxiv.org/abs/2609.22879) (paper, loose): Says training robot policies inside world models becomes computationally expensive as models grow, and cuts the waste by choosing better starting moments, not by using cheaper machines.
- [OpenRobotics](https://www.openrobotics.dev/) (company, near): Offers 47 world models through one interface as queued jobs billed once per successful clip, for example $0.02 for V-JEPA 2, $0.15 for Ctrl-World and $0.76 for Cosmos 3; no bulk discount or full policy-in-the-loop runs were seen.
- [Nebius](https://nebius.com/solutions/physical-ai-and-robotics) (company, near): Rents GPUs for robot simulation across thousands of parallel environments, advertises up to 75% lower prices on interruptible machines, and offers NVIDIA Cosmos for making synthetic video.
- [Spheron](https://www.spheron.network/blog/deploy-nvidia-cosmos-gpu-cloud-synthetic-data/) (company, near): Publishes a guide to running NVIDIA Cosmos in batches on its rented GPUs, estimating about $0.40 to $0.60 per 10-second clip on interruptible H100s; the customer writes the job script.
- [SkyPilot managed jobs](https://docs.skypilot.co/en/latest/examples/managed-jobs.html) (open source, near): Free tool that runs many jobs in parallel on interruptible GPUs, restarts them elsewhere after an interruption, and claims savings of about 70%; it works for any model.
- [Antioch](https://antioch.com) (company, near): Sells cloud simulation where one scenario is sent out as thousands of copies (its example shows 2,048 copies for an estimated $4.10), built on Isaac Sim-style simulation and not a video world model.
- [RLinf](https://github.com/RLinf/RLinf) (open source, loose): Open training system that already runs robot-policy practice inside the Wan and OpenSora video world models across several chip types; it is software to run yourself, not a cheap hosted service.

## Turned out not to match
- Spheron's $0.40 to $0.60 per clip rests on an April 2026 interruptible price of $0.80 an hour; the same page now gives $1.86, which makes it roughly $0.93 to $1.40 (my arithmetic). Its on-demand H100 price is now $2.96, not $2.86.
- OpenRobotics is not a bulk service: its limits of 8 jobs per key and 32 per account rule out many thousands of runs at once on a normal account.
- Antioch runs mainly on physics engines and uses world models only as one way to build scenes, so it shows the cheap alternative, not this idea.

## LLM companies it came from
Sail Research, Zibra Labs, Gelu AI, Union.ai
