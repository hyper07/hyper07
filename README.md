# Kibaek Kim

**AI Engineer · Systems & Database Architecture · Founder of Dotori.ai · New York City**

I build production AI systems for enterprise search, document review, and regulatory research. I’m especially interested in **cost optimization and database architecture**. I like finding where a system spends the most time and money, then testing whether a different data model, query, or deployment strategy improves the result.

I’ve spent 15+ years building software and leading engineering teams. Today I’m the founder and principal engineer at Dotori.ai and a senior full-stack engineer focused on AI at the National Society of Leadership and Success (NSLS). I’m also conducting several research projects.

[LinkedIn](https://www.linkedin.com/in/kibaek-kim-2018/) · [Email](mailto:kk3789@columbia.edu) · [GitHub repositories](https://github.com/hyper07?tab=repositories)

## Production AI systems

**Enterprise search at NSLS**  
I built Open-NSLS so staff can search more than a decade of email, documents, and conversations. It combines keyword and vector search, reranks the retrieved passages, and cites the original records so staff can verify each answer.

**Document review at NSLS**  
I automated document intake and added an LLM review step. Turnaround fell from **61 hours to 3.7 hours**.

**Development and testing**  
I use custom skills to write code and unit tests. For QA, I use Playwright with an MCP server to run browser tests against real user workflows.

## Systems and database architecture

**Inference costs at Dotori.ai**  
I moved part of our inference workload to open models running on edge devices. This reduced AI operating costs by **40%** while maintaining answer quality.

**Data integrity at NSLS**  
I built a dashboard that combines live enrollment events with a **22-million-row database**. When the dashboard double-counted enrollments, I traced the duplicates to inconsistent identifiers and timestamps and corrected the counting logic.

**Analytics infrastructure at NSLS**  
I built Python pipelines on AWS Lambda to bring data from RDS, Redshift, PostHog, and HubSpot into Snowflake. The dbt models and Hex applications I built on that data eliminated **90% of manual reporting**.

## Selected projects

- **[CosReg](https://cosreg.dotori.ai)** helps teams check cosmetic formulas against regulations across the US, EU, and other markets. I built the multi-agent workflow and Python API around a catalog of **86,000+ ingredients**.
- **[Generative model experiments](https://github.com/hyper07/gen-ai)** — I use PyTorch to explore GANs, diffusion models, and language models through Jupyter notebooks and a FastAPI backend.

## Long-term engineering ownership

I value staying with a team long enough to see how my design decisions hold up in production. I spent **nine years at Kiss Products**, where I managed four engineers and helped build a real-time ordering system that improved order accuracy by 35%.

I’ve been with **NSLS since 2019**. I led the migration from a monolith to React applications and backend services, and I continue to operate the Python and Node.js APIs that serve **3M+ members across 700+ chapters**.

## Education

I earned an **M.S. in Applied Analytics** from Columbia University and a **Bachelor of Engineering** from The City College of New York. At Columbia’s SPS AI Lab, I studied how data sovereignty requirements influence the choice between open-weight models and hosted services.
