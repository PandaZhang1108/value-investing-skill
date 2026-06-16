# Value Investing Skill

An AI assistant skill for value investing analysis, grounded in **Benjamin Graham's** principles from *The Intelligent Investor* and the broader value investing tradition (Buffett, Munger, Klarman).

## Overview

This skill transforms an AI agent (Claude Code, or any LLM with tool-use capabilities) into a structured value investing analyst. It guides the analysis through a systematic pipeline:

1. **Business Understanding** — What does the company do? Is it simple and understandable?
2. **Quantitative Screening** — Graham's 7 defensive investor criteria
3. **Financial Ratios** — P/E, P/B, ROE, ROIC, D/E, FCF Yield, Dividend Yield
4. **Intrinsic Value Estimation** — Graham's formula, simplified DCF, comparable valuation
5. **Qualitative Assessment** — Moat durability, management quality, capital allocation
6. **Risk Assessment** — Top 3-5 risks specific to the company
7. **Investment Thesis** — Structured BUY/HOLD/SELL/AVOID recommendation

## Usage

### As a Claude Code Skill

Place `value_investing.md` in your project's `.claude/skills/` directory, or reference it directly:

```
> I'd like to analyze Apple (AAPL) for value investing
```

The skill will automatically activate and run through the full analysis pipeline.

### As a Generic Agent Skill

Any LLM agent with file-reading capability can use `value_investing.md` as a system prompt or instruction template. The skill is written in pure Markdown with no platform-specific extensions.

## Philosophy

> *"The intelligent investor is a realist who sells to optimists and buys from pessimists."* — Benjamin Graham

This skill embodies the core tenets of value investing:
- **Margin of Safety**: Always buy with a buffer against being wrong
- **Mr. Market**: Price is what you pay, value is what you get
- **Circle of Competence**: Only analyze businesses you understand
- **Long-term Horizon**: Invest, don't speculate

## License

MIT
