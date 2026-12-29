# Batch rollouts

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Cheap batch runs of many thousands of world-model rollouts on interruptible GPUs when nobody is waiting.

## Has anyone done it?
Nearly. Nearly all of it can be bought today: Nebius's free toolkit puts NVIDIA Cosmos on interruptible GPUs by default with job resume, and One Robot offers policy runs inside world models, but I found no single hosted service selling bulk, discounted, resumable world-model runs.

## What is still missing
A hosted service that takes a customer's policy, runs it many thousands of times inside a chosen world model, saves each run partway, reuses shared starting moments and charges per simulated hour. No customer complaining about the bill was found. I did not find batch prices for Cosmos at fal or DeepInfra, though I only scanned their pages, and driving-simulation companies were not checked.

## The simplest thing people would do instead
Run an open world model as an ordinary job on interruptible GPUs with a free job runner such as SkyPilot, or use a normal physics simulator with thousands of cheap copies.

## How it could be tested
Needs a rented GPU. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
