[![stars](https://img.shields.io/github/stars/docker/docker-agent)](https://github.com/docker/docker-agent)
[![Discord](https://img.shields.io/discord/1020180904129335379)](https://discord.gg/QEkCXAXYSe)
[![Twitter](https://img.shields.io/twitter/follow/collabnix?style=social)](https://twitter.com/collabnix)

# Awesome Docker Agent [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of Docker Agent (formerly cagent) resources - blogs, tutorials, videos, and sample projects, organized by integration category. This is a community effort to help people discover the best resources for Docker Agent in 2026 and beyond.

## What’s Docker Agent?

> **cagent is now Docker Agent.** The project moved to [docker/docker-agent](https://github.com/docker/docker-agent) and the CLI is now `docker agent` (a Docker CLI plugin, pre-installed with Docker Desktop 4.63+). Resources published before the rename still say “cagent”: their titles are kept as published.

Docker Agent is an open-source, multi-agent runtime designed to simplify the development and deployment of autonomous AI systems.

Unlike traditional chatbots, this tool allows developers to orchestrate specialized teams of agents that can plan, reason, and execute complex tasks through a declarative YAML configuration.

The curated list of links and resources in this page highlight its integration with the Model Context Protocol (MCP), which grants agents secure access to external tools, databases like Couchbase, and local filesystems. Users can run models from various providers, including OpenAI and Anthropic, or utilize the Docker Model Runner for local-first execution. The framework also supports agent distribution, allowing configurations to be shared and versioned as OCI artifacts via Docker Hub. Ultimately, Docker Agent aims to provide a standardized, “container-like” experience for the burgeoning era of agentic AI.

## Table of Contents

1. [Join our Community](#-join-our-community)
1. [Official Resources](#-official-resources)
1. [Docker Agent + MCP](#-docker-agent--mcp)
1. [Docker Agent + Docker Model Runner](#-docker-agent--docker-model-runner)
1. [Docker Agent + IDE (ACP)](#-docker-agent--ide-acp)
1. [Docker Agent + RAG](#-docker-agent--rag)
1. [General Resources](#-general-resources)
1. [GitHub Sample Projects](#-github-sample-projects)
1. [Featured Videos](#-featured-videos)

-----

## 📝 Join our Community

- Join 17K+ DevOps Engineers via [Community Slack](https://launchpass.com/collabnix)
- Join our [Discord Server](https://discord.gg/QEkCXAXYSe)
- Fork, Contribute & Share via [Awesome Docker Agent GitHub Repository](https://github.com/collabnix/awesome-docker-cagent)
- Follow us on Twitter [![Twitter URL](https://img.shields.io/twitter/url/https/twitter.com/fold_left.svg?style=social&label=Follow%20%40collabnix)](https://twitter.com/collabnix)

-----

## 📚 Official Resources

|Resource                                                                                    |Description                              |
|--------------------------------------------------------------------------------------------|-----------------------------------------|
|[Docker Agent Docs](https://docs.docker.com/ai/docker-agent/)                               |Official Docker documentation            |
|[Docker Agent GitHub Repository](https://github.com/docker/docker-agent)                    |Source code, examples, and issue tracking|
|[Configuration Reference](https://docs.docker.com/ai/docker-agent/configuration/overview/)  |YAML configuration options               |
|[Tools Reference](https://docs.docker.com/ai/docker-agent/configuration/tools/)             |Built-in and MCP tool integration        |
|[Quickstart](https://docs.docker.com/ai/docker-agent/getting-started/quickstart/)           |Official step-by-step first agent        |

-----

## 🔌 Docker Agent + MCP

*Model Context Protocol (MCP) integration enables agents to use external tools and services via containerized MCP servers.*

### Blogs & Articles

|Title                                                                                                                         |Source          |Description                                                     |
|------------------------------------------------------------------------------------------------------------------------------|----------------|----------------------------------------------------------------|
|[Using MCP Servers with Docker: Tools to Multi-Agent](https://www.docker.com/blog/mcp-servers-docker-toolkit-cagent-gateway/) |Docker Blog     |Comprehensive guide on MCP Toolkit, Catalog, Gateway with cagent|
|[Docker cagent Integration with MCP](https://collabnix.com/docs/docker-cagent/docker-cagent-integration-with-mcp/)            |Collabnix       |Detailed MCP integration patterns and examples                  |
|[Build and Distribute AI Agents with cagent](https://www.docker.com/blog/cagent-build-and-distribute-ai-agents-and-workflows/)|Docker Blog     |Using MCP for GitHub issues, Advocu integration                 |
|[Orchestrate AI agents with cagent for BC/AL](https://tobiasfenster.io/orchestrate-multiple-ai-agents-with-cagent-by-docker)  |tobiasfenster.io|Custom AL MCP Server integration                                |

### Documentation

|Resource                                                                                 |Description                               |
|-----------------------------------------------------------------------------------------|------------------------------------------|
|[MCP Tool Reference](https://docs.docker.com/ai/docker-agent/tools/mcp/)                 |Official MCP configuration docs           |

### Example Configurations

```yaml
# Basic MCP Integration with DuckDuckGo
agents:
  root:
    model: openai/gpt-5-mini
    description: A helpful AI assistant
    instruction: |
      You are a knowledgeable assistant with web search.
    toolsets:
      - type: mcp
        ref: docker:duckduckgo
```

### Projects

|Project                                                                 |Description                                   |
|------------------------------------------------------------------------|----------------------------------------------|
|[mcp-advocu](https://github.com/shelajev/mcp-advocu)                    |Custom MCP server for Docker Captains tracking|
|[GitHub Todo Agent](https://hub.docker.com/r/olegselajev241/github-todo)|Task tracking agent using GitHub MCP          |

-----

## 🖥️ Docker Agent + Docker Model Runner

*Run AI models locally without API keys using Docker Model Runner (DMR) for privacy-first, cost-effective inference.*

### Blogs & Articles

|Title                                                                                                         |Source       |Description                                |
|--------------------------------------------------------------------------------------------------------------|-------------|-------------------------------------------|
|[Docker Model Runner: Now Generally Available](https://www.docker.com/blog/announcing-docker-model-runner-ga/)|Docker Blog  |DMR GA announcement with cagent integration|
|[How to change context size for DMR](https://jgcarmona.com/change-dmr-context-size/)                          |jgcarmona.com|Advanced DMR configuration with cagent     |

### Documentation

|Resource                                                                                       |Description                           |
|-----------------------------------------------------------------------------------------------|--------------------------------------|
|[Docker Model Runner provider](https://docs.docker.com/ai/docker-agent/providers/dmr/)         |Official DMR + Docker Agent docs      |

### Example Configurations

```yaml
# Local Model with Docker Model Runner
agents:
  root:
    model: dmr/ai/qwen3
    instruction: You are a helpful assistant
    toolsets:
      - type: filesystem

# With custom model configuration
models:
  local-qwen:
    provider: dmr
    model: ai/qwen3:14B
    temperature: 0.7
    max_tokens: 8192

agents:
  root:
    model: local-qwen
    instruction: You are a helpful coding assistant
```

### Key Features

- **No API keys required** - Run models completely locally
- **OpenAI-compatible API** - Easy integration with existing tools
- **Automatic model pulling** - Docker Agent prompts to download models on first use
- **Privacy-first** - Your data never leaves your machine
- **Multiple engines** - llama.cpp, vLLM, Diffusers support

-----

## 💻 Docker Agent + IDE (ACP)

*Agent Client Protocol (ACP) enables Docker Agent agents to run directly in your IDE with file operations through the editor.*

### Blogs & Articles

|Title                                                                                                                                                           |Source     |Description                       |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|----------------------------------|
|[Cagent Comes to Docker Desktop with IDE Support through ACP](https://www.docker.com/blog/cagent-comes-to-docker-desktop-with-built-in-ide-support-through-acp/)|Docker Blog|ACP launch announcement for cagent|
|[Docker, JetBrains, and Zed: Building a Common Language](https://www.docker.com/blog/docker-jetbrains-and-zed-building-a-common-language-for-agents-and-ides/)  |Docker Blog|ACP ecosystem expansion           |
|[Zed ACP Progress Report](https://zed.dev/blog/acp-progress-report)                                                                                             |Zed Blog   |Community-driven ACP adoption     |
|[Intro to ACP: The Standard for AI Agent-Editor Integration](https://goose-docs.ai/blog/2025/10/24/intro-to-agent-client-protocol-acp/)                 |Goose Blog |ACP overview and setup            |
|[Zed debuts ACP to connect AI coding agents](https://tessl.io/blog/zed-debuts-agent-client-protocol-to-connect-ai-coding-agents-to-any-editor/)                 |Tessl.io   |ACP ecosystem analysis            |

### Documentation

|Resource                                                                     |Description                           |
|-----------------------------------------------------------------------------|--------------------------------------|
|[Docker Agent ACP](https://docs.docker.com/ai/docker-agent/features/acp/)    |Official `docker agent serve acp` docs|
|[Zed ACP Documentation](https://zed.dev/docs/ai/external-agents)             |External agents in Zed                |
|[Agent Client Protocol](https://zed.dev/acp)                                 |ACP specification and supported agents|

### Supported IDEs

|IDE          |Status              |Configuration         |
|-------------|--------------------|----------------------|
|**Zed**      |✅ Native support    |Built-in agent servers|
|**Neovim**   |✅ Via CodeCompanion |Plugin configuration  |
|**JetBrains**|🔜 Coming soon       |Full IDE ecosystem    |
|**VS Code**  |🔜 Community adapters|In development        |

### Example Configuration (Zed)

```json
// ~/.config/zed/settings.json
{
  "agent_servers": {
    "my-docker-agent": {
      "command": "docker",
      "args": ["agent", "serve", "acp", "./agent.yaml"]
    }
  }
}
```

### Example Configuration (Neovim with CodeCompanion)

```lua
require("codecompanion").setup({
  adapters = {
    acp = {
      cagent = function()
        return require("codecompanion.adapters").extend("cagent", {
          commands = {
            default = { "docker", "agent", "serve", "acp", "agent.yml" },
          },
        })
      end,
    },
  },
})
```

### Key Benefits

- **Synchronized view** - Agent sees what you see in your editor
- **Direct file operations** - Edit code right in your editor
- **No context switching** - Stay in your IDE workflow
- **Protocol standard** - Same agents work across editors

### IDE Plugins & Extensions

|Plugin         |IDE   |Description                                                        |Repository                                                                       |
|---------------|------|-------------------------------------------------------------------|---------------------------------------------------------------------------------|
|**nvim-cagent**|Neovim|ACP adapter for CodeCompanion.nvim enabling integration with Docker Agent|[slimslenderslacks/nvim-cagent](https://github.com/slimslenderslacks/nvim-cagent)|

-----

## 🔍 Docker Agent + RAG

*Retrieval-Augmented Generation (RAG) enables agents to access your documents with multiple retrieval strategies.*

### Documentation

|Resource                                                                                       |Description                           |
|-----------------------------------------------------------------------------------------------|--------------------------------------|
|[RAG Tool Reference](https://docs.docker.com/ai/docker-agent/tools/rag/)                       |Official RAG setup and strategies     |
|[Local Models with RAG](https://docs.docker.com/ai/docker-agent/providers/dmr/)                |Using DMR for embeddings and reranking|

### Supported Strategies

|Strategy               |Description                  |Use Case                  |
|-----------------------|-----------------------------|--------------------------|
|**BM25**               |Keyword-based retrieval      |Fast, no embeddings needed|
|**chunked-embeddings** |Semantic search with chunking|Best for large documents  |
|**semantic-embeddings**|LLM summary of each chunk    |Code search               |
|**Hybrid**             |Combine multiple strategies  |Production use            |

### Example Configurations

```yaml
# Basic RAG with OpenAI embeddings
rag:
  my_knowledge_base:
    docs: [./documents, ./pdfs]
    strategies:
      - type: chunked-embeddings
        embedding_model: openai/text-embedding-3-small
        vector_dimensions: 1536
        threshold: 0.5
        chunking:
          size: 1000
          overlap: 100
    results:
      limit: 5

agents:
  root:
    model: openai/gpt-4o
    instruction: |
      You are an assistant with access to an internal knowledge base.
    toolsets:
      - type: rag
        ref: my_knowledge_base
```

```yaml
# RAG with Local DMR Embeddings (No API keys!)
rag:
  codebase:
    docs: [./src]
    strategies:
      - type: chunked-embeddings
        embedding_model: dmr/ai/embeddinggemma
        database: ./code.db
```

```yaml
# Advanced RAG with Reranking
rag:
  knowledge_base:
    docs: [./documents]
    strategies:
      - type: chunked-embeddings
        embedding_model: openai/text-embedding-3-small
        vector_dimensions: 1536
        limit: 20  # Retrieve more candidates
    results:
      reranking:
        model: openai/gpt-4.1-mini
        threshold: 0.3
        criteria: |
          Prioritize recent documentation and practical examples.
      limit: 5  # Final results after reranking
```

### Key Features

- **Pluggable strategies** - BM25, chunked-embeddings, semantic-embeddings
- **Agent access** - Reference a knowledge base from an agent with a `type: rag` toolset
- **Hybrid retrieval** - Combine multiple strategies with result fusion
- **Reranking support** - DMR native /rerank or LLM-based
- **Local embeddings** - Use DMR for privacy-first RAG

-----

## 📖 General Resources

### Getting Started

|Title                                                                                                                               |Source     |Description                 |
|------------------------------------------------------------------------------------------------------------------------------------|-----------|----------------------------|
|[What is Docker cagent and what problem does it solve?](https://collabnix.com/what-is-docker-cagent-and-what-problem-does-it-solve/)|Collabnix  |Comprehensive introduction  |
|[Introduction to Docker Cagent](https://collabnix.com/docs/docker-cagent/introduction-to-docker-cagent/)                            |Collabnix  |Architecture overview       |
|[Getting Started with Cagent](https://collabnix.com/docs/docker-cagent/getting-started-with-cagent/)                                |Collabnix  |Installation and first agent|
|[How to Build a Multi-Agent AI System Fast](https://www.docker.com/blog/how-to-build-a-multi-agent-system/)                         |Docker Blog|Multi-agent fundamentals    |

### Advanced Topics

|Title                                                                                                                                                                     |Source          |Description                           |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|--------------------------------------|
|[Break Free From AI Lock-In: GitHub Models + cagent](https://www.docker.com/blog/configure-cagent-github-models/)                                                         |Docker Blog     |Vendor independence with GitHub Models|
|[Deterministic AI Testing with Session Recording](https://www.docker.com/blog/deterministic-ai-testing-with-session-recording-in-cagent/)                                 |Docker Blog     |VCR-style testing for agents          |
|[Building AI Agents Using cagent and GitHub Models](https://dzone.com/articles/building-ai-agents-using-docker-cagent-and-github)                                         |DZone           |Podcast generator tutorial            |
|[Building AI Agents Using Open-Source Docker cagent](https://cloudnativenow.com/contributed-content/building-ai-agents-using-open-source-docker-cagent-and-github-models/)|Cloud Native Now|Production deployment                 |

### Community Blogs

|Title                                                                                                                                                                               |Source          |Author             |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|-------------------|
|[Why You Should Care About Docker’s cagent](https://medium.com/@reddyfull/why-you-should-care-about-dockers-cagent-and-how-to-build-a-multi-agent-ai-toolchain-with-it-cd0f0a2e92d9)|Medium          |Srinivasa Tadipatri|
|[Orchestrate AI agents with cagent for BC/AL](https://tobiasfenster.io/orchestrate-multiple-ai-agents-with-cagent-by-docker)                                                        |tobiasfenster.io|Tobias Fenster     |

-----

## 💻 GitHub Sample Projects

### Official Examples

|Project                                                                                                                   |Description                             |
|--------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
|[Docker Agent Examples Directory](https://github.com/docker/docker-agent/tree/main/examples)                              |Official example agents from Docker     |
|[Podcast Generator (GitHub Models)](https://github.com/docker/docker-agent/blob/main/examples/podcastgenerator_githubmodel.yaml)|Multi-agent podcast generation          |
|[Golang Developer Agent](https://github.com/docker/docker-agent/blob/main/golang_developer.yaml)                          |The agent Docker uses to develop itself |
|[DMR Example](https://github.com/docker/docker-agent/blob/main/examples/dmr.yaml)                                         |Local model with Docker Model Runner    |
|[Pirate Agent](https://github.com/docker/docker-agent/blob/main/examples/pirate.yaml)                                     |Fun personality agent                   |
|[Docker Agent GitHub Action](https://github.com/docker/docker-agent-action)                                               |Run Docker Agent in GitHub workflows    |

### Community Projects

|Project                                                                                     |Description                                                                                                                 |Author          |
|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|----------------|
|[mcp-advocu](https://github.com/shelajev/mcp-advocu)                                        |MCP server for Docker Captains tracking                                                                                     |Oleg Šelajev    |
|[GitHub Todo Agent](https://hub.docker.com/r/olegselajev241/github-todo)                    |Task tracking with GitHub Issues                                                                                            |Oleg Šelajev    |
|[Research Agent](https://hub.docker.com/r/ajeetraina777/researchagent)                      |Web research with DuckDuckGo                                                                                                |Ajeet Raina     |
|[Docktor](https://github.com/hwclass/docktor)                                               |AI-native autoscaler for Docker Compose built with cagent + MCP + Model Runner                                              |hwclass         |
|[cagent-blogposter](https://github.com/mfranzon/cagent-blogposter)                          |AI agents for ghostwriting using Docker cagent                                                                              |mfranzon        |
|[cagent-compose](https://github.com/bjornhovd/cagent-compose)                               |Multi-agent AI system for meal planning, recipes, and wine pairing with MCP                                                 |bjornhovd       |
|[hackernews-sentiment-analysis](https://github.com/ajeetraina/hackernews-sentiment-analysis)|Sentiment analysis of Docker discussions from Hacker News using MCP                                                         |Ajeet Raina     |
|[bioCurator](https://github.com/sunitj/bioCurator)                                          |Memory-augmented multi-agent system for scientific literature curation                                                      |sunitj          |
|[simple-alfresco-agent-mesh](https://github.com/aborroy/simple-alfresco-agent-mesh)         |Alfresco MCP Server that routes prompts to specialized MCP servers                                                          |aborroy         |
|[cagent-demos](https://github.com/0GiS0/cagent-demos)                                       |Demos and experiments with cagent                                                                                           |0GiS0           |
|[jueves-de-quack-cagent-demos](https://github.com/0GiS0/jueves-de-quack-cagent-demos)       |Demos from Jueves de Quack event with cagent                                                                                |0GiS0           |
|[cagent-ai-agent-docker](https://github.com/0GiS0/cagent-ai-agent-docker)                   |Minimal example of running cagent with GitHub Models                                                                        |0GiS0           |
|[cagent-product-catalog](https://github.com/ajeetraina/cagent-product-catalog)              |Multi-agent catalog service implementation with specialized agents for vendor intake, market research, and customer matching|Ajeet Raina     |
|[docker-cagent-playground](https://github.com/tubone24/docker-cagent-playground)            |Web-based chat UI for interacting with cagent agents                                                                        |tubone24        |
|[Cagent](https://github.com/kashyaprpuranik/Cagent)                                         |Secure devbox to run AI workload with network allowlists and API proxies                                                    |kashyaprpuranik |
|[labspace-cagent](https://github.com/ajeetraina/labspace-cagent)                            |Labspace for Docker cagent workshops and learning                                                                           |Ajeet Raina     |
|[vscode-acp-provider](https://github.com/gayanper/vscode-acp-provider)                      |VS Code ACP client extension for cagent integration                                                                         |gayanper        |
|[klawdOS](https://github.com/ericcurtin/klawdOS)                                            |AI-native KDE-based OS with Docker Model Runner and cagent integration                                                      |ericcurtin      |
|[cagent-rag-demo](https://github.com/ajeetraina/cagent-rag-demo)                            |RAG (Retrieval-Augmented Generation) demo with cagent configurations                                                        |Ajeet Raina     |
|[docker-cagent-antakshari](https://github.com/ajeetraina/docker-cagent-antakshari)          |Social music network powered by AI agents - SoundCloud meets Antakshari with cagent                                         |Ajeet Raina     |
|[cagent-workshop](https://github.com/rumpl/cagent-workshop)                                 |Step-by-step workshop materials for learning cagent                                                                         |rumpl           |
|[labspace-docker-agent](https://github.com/dockersamples/labspace-docker-agent)             |Official Docker samples labspace for hands-on Docker Agent learning                                                         |dockersamples   |

-----

## 🎬 Featured Videos

*Coming soon - contributions welcome!*

-----

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### How to Contribute

1. Fork the repository
1. Create your feature branch (`git checkout -b feature/amazing-resource`)
1. Commit your changes (`git commit -m 'Add amazing resource'`)
1. Push to the branch (`git push origin feature/amazing-resource`)
1. Open a Pull Request

### Contribution Ideas

- Add new blogs, tutorials, or videos
- Share your Docker Agent configurations
- Create tutorials for specific use cases
- Translate resources to other languages

### Automated Tool Discovery

We provide a **GitHub scanner tool** to help discover new Docker Agent resources automatically:

```bash
# Install dependencies
pip install -r requirements.txt

# Set your GitHub token (for higher API rate limits)
export GITHUB_TOKEN=your_github_personal_access_token

# Run the scanner
python3 scan_github_tools.py

# Or use the convenience script for blog-focused scanning
./scan_blogs.sh
```

The scanner will:

- Search GitHub for new cagent tools and projects
- **Search for blog posts and articles about Docker Agent**
- Filter by quality (stars, recent activity, meaningful content)
- Automatically categorize findings (blogs, MCP servers, sample projects, etc.)
- Deduplicate against existing entries
- Generate formatted markdown ready to add to this README

See [SCANNER_USAGE.md](SCANNER_USAGE.md) for detailed documentation and [EXAMPLE_OUTPUT.md](EXAMPLE_OUTPUT.md) for sample output.

-----

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

-----

⭐ **Star this repo** if you find it helpful!

📢 **Share** with your network to help others discover Docker Agent resources!
