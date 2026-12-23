---
layout: post
title: "Validity-Aware Assessment of LLM Value Orientation via Subset Item Response Theory"
authors: Qinlin Zhao, Xiaoyuan Yi, Jing Yao, Muhua Huang, Defu Lian, Xing Xie
paper_url: https://aclanthology.org/2026.emnlp-main.2578/
date: 2026-10-29
image: images/posts/validity_aware_value_assessment.jpg
coverImage: images/posts/validity_aware_value_assessment.jpg
tags: Evaluation Analysis
status: latest
permalink: /validity_aware_value_assessment
---
Measuring the value orientations of LLMs is helpful for diagnosing model risk and understanding their misalignment behavior. However, existing value benchmarks are often AI-generated and lack validity verification, leading to noisy and unreliable results. Inspired by Psychometrics, we propose a novel Subset Item Response Theory (S-IRT) model for assessing LLMs’ values under any value theories. S-IRT directly models the subset of values jointly expressed in each LLM response, rather than reducing responses to binary outcomes as in traditional IRT-based ability assessment. Meanwhile, it jointly estimates the LLM’s latent values and captures the relative priorities among them. Based on it, we further design a tailored information reward that estimates the information gain of each item in reducing uncertainty about the evaluated model’s value, and thus helps select a small set of high-quality items from existing benchmarks. Extensive experiments on 23 popular LLMs and three value systems (21 value dimensions) demonstrate S-IRT can be applied to multiple value systems simultaneously and improve evaluation reliability and validity. The information reward also helps reduce the number of questions to as few as 200 while preserving comparable evaluation effectiveness.
