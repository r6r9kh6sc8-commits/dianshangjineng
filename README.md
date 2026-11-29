# E-commerce Codex skills

This repository contains reusable Codex skills for commerce workflows. Install only the skill folder you need into a Codex skills directory.

## TEMUshangjia

The repository root contains the TEMU semi-managed listing skill. Install the repository contents as `temu-shangjia`, then invoke `$temu-shangjia`. Follow its `SKILL.md` for required runtime secrets and safety constraints.

## 运去哪 API

The standalone `skills/yqn-api/` folder contains a skill for calling the shared 运去哪 HTTPS gateway for inventory, orders, outbound records, fees, products, and the guarded shipment routes.

Copy `skills/yqn-api/` into a Codex skills directory as `yqn-api`, then invoke `$yqn-api`. Configure the calling software's gateway Bearer credential as `YQN_GATEWAY_TOKEN` in its backend secret manager. Never commit credentials, production configuration, customer data, or raw API responses.
