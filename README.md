# Rodion Kazennov

**AI Solutions Architect · Forward Deployed Engineer**

I build AI tools for software teams and measure their impact. My current agent pipeline takes a ticket through design, implementation, review and testing. Engineers sign off on the spec and the QA results.

Previously, I led 12 engineers in Japan and Vietnam. I built a system that turns requirements into Cypress tests and a Slack assistant that cites the code behind its answers.

## Selected work

- **[stageload](https://github.com/nefayran/stageload)** loads PyTorch models one stage at a time on Apple Silicon. On a 48 GB Mac, my memory guard stopped the eager Pixal3D run at 44 GB. Both staged runs finished, peaking at 30 GB while the models were loaded.
- **[claude-code-token-bench](https://github.com/nefayran/claude-code-token-bench)** compares code graphs with Read and Grep across 252 Claude Code runs. On the large repository, Read and Grep cost less on 11 of 12 questions with Sonnet 5, at the same overall accuracy. [Methods and results](https://allkeep.org/en/lab/code-graph-vs-grep)
- **[agentic-frontend-team](https://github.com/nefayran/agentic-frontend-team)** takes a product brief through six Claude Code agents to a tested Next.js app. Each handoff has acceptance criteria. The repo includes 15 briefs to try.
- **[protocell-genesis](https://github.com/nefayran/protocell-genesis)** tests whether simulated molecules can form a closed membrane. They clustered, but never trapped water. [Explore the WebGPU simulation](https://nefayran.github.io/protocell-genesis/)

## Merged contributions

- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework/pull/9032) · Prevented concurrent edits from overwriting each other when agents share a file store.
- [Kaggle CLI](https://github.com/Kaggle/kaggle-cli/pull/1206) · Made notebook output downloads stream to disk and resume after a dropped connection.
- [Hugging Face leLab](https://github.com/huggingface/leLab/pull/137) · Fixed model imports on Japanese Windows by reading and writing job metadata as UTF-8.
- [GitHub Spec Kit](https://github.com/github/spec-kit/pull/4833) · Added JSON output for preset and extension details.

[All merged pull requests in other repositories](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Anefayran+-user%3Anefayran+is%3Apublic&type=pullrequests) · [AI contribution rules in 30 projects](https://github.com/nefayran/oss-ai-rules)

---

Claude Certified Architect – Foundations · [allkeep.org](https://allkeep.org) · [nefayran@gmail.com](mailto:nefayran@gmail.com)
