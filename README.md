# 🎭 ARA 5468 · Guide · Kids Theater at Home

[![CI](https://github.com/allyxzs/ara5468/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5468/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5468/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5468/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5468/)

## About
A local-first, trilingual family agent for **Kids Theater at Home** in the **Guide** role. Record moments and build the retrospective.

- 🎭 Getting started with Kids Theater at Home
- 🎭 Kids Theater at Home routine
- 🎭 Common Kids Theater at Home mistakes
- 🎭 Kids Theater at Home review

## Screenshot
![ARA 5468 screenshot](docs/screenshot.png)

## Demo
![ARA 5468 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. No child data ever leaves this device; educational content following child-safety guidance.

## Development
Crystal is the primary language: the tested core lives in `src/ara5468.cr` with specs in `spec/ara5468_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
