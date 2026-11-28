# base10computer
A base 10 computer, rather than binary ;)
# Multi-Level Memristor Decimal Computing (Working Title)

## Overview

This project investigates whether memristive devices, which can hold several distinguishable resistance levels without power, can support decimal (base-10) storage and computation. The goal is to establish feasibility through device characterisation, modelling and small-scale circuit prototyping.

## Motivation

- Binary is dominant because two-state signals are robust. A multi-level alternative could reduce representation overhead for numerically intensive, human-facing workloads, provided the reliability costs are acceptable.
- Multi-level cells can store more information per physical element, which may improve storage density.
- Memristive crossbar arrays can perform multiply-accumulate operations where the data is stored, which may reduce data movement.

## Objectives

1. Characterise a multi-level memristor: number of distinguishable levels, write and read margins, retention and endurance.
2. Develop a behavioural Verilog-A model, calibrated against measured data, and simulate it in ngspice (https://ngspice.sourceforge.net)
3. Design and simulate a single-cell read and write circuit with write-and-verify control.
4. Evaluate a decimal digit arithmetic element against a binary equivalent on energy, area and error rate, including converter costs.
5. Assess fabrication routes

## Phases

| Phase | Description | Dependency |
|---|---|---|
| 1. Device characterisation | Measure levels, retention and endurance on real devices | Device access via university or foundry partner |
| 2. Modelling | Calibrated behavioural model and circuit simulation | Phase 1 data |
| 3. Circuit prototype | Single-cell read and write circuit, tested on hardware or a shuttle | Phases 1 and 2 |
| 4. Feasibility report | Evaluation against binary baselines and a go or no-go decision on fabrication | Phases 1 to 3 |
