## Demo

- Better question for graph rag example (use caseref properly)
- More narration (and links to domain config) in notebook
- links to `demo.domains.*` from `README.md` and individual notebooks

## Query Handling

- Store queries and their references in graph db
- Resolve entity references in queries


## Documentation

- Summarize interfaces between the subsystems in terms of python method signatures.
- Code of conduct

## CI/CD, Development

- Test notebooks (local initially, then as gh action)
- Give repo enough secrets to execute integration tests and notebooks
- Build out unit tests
- Define containers for development and testing subsystems

## Release python

- Factor dependencies into extras
- publish to pypi

## Document processing

- Demonstrate use of [Docling](https://github.com/docling-project/docling) for document processing

## Publish document enrichments

- Define and demonstrate pattern for publishing document enrichments derived from HF datasets

## Knowledge Graph

- Explore whether Pydantic's Graph class could be useful
- Graph visualization

## Entity Resolution

- Implement more sophisticated entity resoluion for Legal/GraphRAG example
- Use Senzing's tool to introduce an entity resolution quality assessment step into the GraphRAG example

## Application Integration Patterns

- Chat integrations: Slack, Discord, etc
- Document editor integrations
- IDE integrations

## Production

- Document and prove the path to production deployment

## Actors, etc

- Ray actors
- The actor layer is potentially the best point to integrate chat history maintenance

### Underlying Protocols and APIs

- Llama Stack
- MCP
- [Bee](https://github.com/i-am-bee/beeai)'s ACP


## More Implementations

- nltk chunker (would change Document)
- lucene
- sqlite

## Package names

- objects in names?: `remember_facts`, `parse_entities`, ...
- introduce new level
  - proscenium.vector.milvus
  - proscenium.chunk.langchain
  - proscenium.invoke.gofannon
  - proscenium.remember.ram
