# Hi, I'm Sudhir Gupta

Tech Lead building **GenAI products** and **Python backends**. 9+ years in software, based in Noida, India.

### What I work on

- **AI products:** LLM assistants and agents with tool calling, hybrid RAG and evaluation, built on Claude and OpenAI models. I lead module work on XAVIA, an AI assistant for audio-visual system design.
- **CAD and diagramming:** X-DRAW, a browser-based diagramming platform, including AI-generated drawings and DWG/DXF import and export.
- **Leading engineers:** mentoring, code reviews, hiring and sprint planning.

### Open source

**[trustbutaudit](https://github.com/sudheerprince/trustbutaudit)**, my own project: a Python CLI that finds leaked secrets, vulnerable packages and customer data going into logs or AI prompts, before you ship. It wraps Gitleaks, Trivy and Bandit and adds its own privacy checks, with India's DPDP Act and the GDPR in mind. Released on [PyPI](https://pypi.org/project/trustbutaudit/), with outside contributors from launch week.

**[acadrust](https://github.com/hakanaktt/acadrust)**, a DXF/DWG library. I found that its DWG writer silently dropped large XDATA records:

- [#843](https://github.com/hakanaktt/acadrust/pull/843): regression tests that reproduced the data loss
- [#850](https://github.com/hakanaktt/acadrust/pull/850): tests and a fix for the same gap in non-entity objects

**[drawio-mcp](https://github.com/jgraph/drawio-mcp)**, draw.io's official MCP server (9 merged pull requests):

- [#157](https://github.com/jgraph/drawio-mcp/pull/157): stop `set_page` from writing broken XML into a user's diagram file
- [#155](https://github.com/jgraph/drawio-mcp/pull/155): fix shapes skipped by auto-layout when a label contains `>`
- [#167](https://github.com/jgraph/drawio-mcp/pull/167): stop words in a note or message from sending a PlantUML diagram to the wrong converter
- [#166](https://github.com/jgraph/drawio-mcp/pull/166), [#170](https://github.com/jgraph/drawio-mcp/pull/170): Mermaid import: no stray box for a link's properties, Font Awesome icon codes kept out of labels
- [#163](https://github.com/jgraph/drawio-mcp/pull/163), [#164](https://github.com/jgraph/drawio-mcp/pull/164): PlantUML import: arrow ends in sequence diagrams, stereotypes after an action
- [#158](https://github.com/jgraph/drawio-mcp/pull/158), [#159](https://github.com/jgraph/drawio-mcp/pull/159): page lookup by name, CSV import with a byte order mark

### Tech I use

| | |
|---|---|
| **Languages** | Python, JavaScript, SQL, Bash |
| **Backend** | Django, FastAPI, Flask, Celery, REST APIs |
| **GenAI** | Claude, OpenAI, LangChain, agents and tool calling, RAG, pgvector, LLM evaluation |
| **Data** | PostgreSQL, MySQL, Redis, Elasticsearch |
| **CAD** | DXF/DWG (ezdxf), mxGraph / draw.io, SVG |
| **Infra** | Docker, Nginx, AWS (EC2, S3, RDS), Linux |
| **Security** | Gitleaks, Trivy, Bandit, secure CI pipelines, DPDP and GDPR reviews |

### Get in touch

[LinkedIn](https://www.linkedin.com/in/shrisudhir)
