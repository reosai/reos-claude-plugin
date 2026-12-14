# Reos for Claude Code

Connects Claude Code to your [Reos](https://www.reos.ai) user research over MCP, so the agent checks what your customers said and did before it builds a feature.

## Install

```bash
claude plugin marketplace add reosai/reos-claude-plugin
claude plugin install reos@reos
```

In a session, type `/mcp`, pick `reos` and choose Authenticate. Sign in to Reos and tick the organizations Claude Code may use.

## What you get

- The Reos MCP server (`https://www.reos.ai/api/mcp`): search interviews, survey answers, feedback and insights, read transcripts, start analyses and save documents, with your own permissions.
- Three skills:
  - `research-before-building`: before a feature is built, search the evidence, judge whether it settles the question, and propose one study when it does not.
  - `integrate-reos-sdk`: add the Reos SDK to a website or app so a study shows at the right moment, and check it with the test key.
  - `follow-study-results`: read a study's answers, say what they mean for the feature, and write the decision up in Reos.

Drafting studies, the SDK tools and study results work in every Reos organization, for members who may set up studies. Without that permission, the skills stop at the evidence and tell you what to set up in Reos.

Docs: https://www.reos.ai/docs/mcp-connector · Support: support@reos.ai
