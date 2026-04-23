# Agent AI Assignment 4 - KG Report

## KG Schema Design

This project uses a 3-layer knowledge graph:

- Regulation
- Article
- Rule

Relationships:

- `(:Regulation)-[:HAS_ARTICLE]->(:Article)`
- `(:Article)-[:CONTAINS_RULE]->(:Rule)`

Main properties:

- Regulation: `id`, `name`, `category`
- Article: `number`, `content`, `reg_name`, `category`
- Rule: `rule_id`, `type`, `action`, `result`, `art_ref`, `reg_name`

Indexes:

- `article_content_idx` on `Article.content`
- `rule_idx` on `Rule.action`, `Rule.result`

## Graph Screenshots

Put Neo4j screenshots in the `images/` folder.

### 1) Overall Graph

```cypher
MATCH (r:Regulation)-[:HAS_ARTICLE]->(a:Article)
OPTIONAL MATCH (a)-[:CONTAINS_RULE]->(ru:Rule)
RETURN r, a, ru
LIMIT 80
```

![Overall Graph](images/kg_overview.png)

### 2) One Regulation Detail

```cypher
MATCH (r:Regulation {name: "學生獎懲辦法"})-[:HAS_ARTICLE]->(a:Article)
OPTIONAL MATCH (a)-[:CONTAINS_RULE]->(ru:Rule)
RETURN r, a, ru
LIMIT 80
```

![Regulation Detail](images/regulation_detail.png)

### 3) Rule Properties

```cypher
MATCH (ru:Rule)
RETURN ru.rule_id, ru.type, ru.action, ru.result, ru.art_ref, ru.reg_name
LIMIT 20
```

![Rule Properties](images/rule_properties.png)
