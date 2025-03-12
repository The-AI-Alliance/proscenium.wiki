## Documentation

- Summarize interfaces between the subsystems in terms of python method signatures.

## CI/CD, Development

- Unit tests
- Define containers for development and testing subsystems

## Entity Resolution

- Use Senzing's tool to introduce an entity resolution quality assessment step into the GraphRAG example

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
