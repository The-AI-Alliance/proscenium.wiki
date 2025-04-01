## Documentation

- Summarize interfaces between the subsystems in terms of python method signatures.
- Code of conduct

## CI/CD, Development

- Build out unit tests
- Define containers for development and testing subsystems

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
