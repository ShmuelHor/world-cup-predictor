# World Cup 2026 Predictor

A TypeScript service that predicts FIFA World Cup 2026 match results with the Claude API and delivers them to Telegram in Hebrew.

The code lives in [`world-cup-predictor/`](world-cup-predictor/). Setup and run instructions are in its [README](world-cup-predictor/README.md).

## How it works

1. Every morning it fetches the day's matches from football-data.org.
2. It enriches each match with FIFA rankings, recent form, rest days, venue info and weather (OpenWeatherMap).
3. It builds a prompt that also includes the model's own past predictions and their real results, so it can learn from its mistakes during the tournament.
4. Claude returns a JSON prediction (score, confidence, short reasoning in Hebrew), validated with Zod.
5. Predictions are stored in MongoDB, sent to Telegram, and checked against the final results after each match.

## Features

- Scheduled jobs with node-cron: morning predictions, a reminder before kickoff, result polling, a nightly summary and a weekly accuracy report
- Telegram commands: /next, /summary, /stats, /status
- Prompt caching for the system prompt, to cut cost when many matches run in one batch
- Retry with backoff for every external API, and a daily health check of all services
- Structured logging with Winston and daily log rotation
- Runs with Docker Compose

## Tech stack

TypeScript, Node.js, Anthropic SDK (Claude), MongoDB with Mongoose, Zod, node-cron, Axios, Winston, Docker Compose
