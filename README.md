# TempoGraph Music

Modelagem de grafos no Neo4j Aura para análise temporal e atributos sonoros (BPM/Energia) de músicas brasileiras e internacionais.

## Modelo do Grafo
Criado manualmente via Cypher com 4 entidades:
- **Track:** Música (bpm, energy)
- **Artist:** Intérprete
- **Genre:** Estilo musical
- **Year:** Ano de lançamento

![Visualização](images/Modelagem%20de%20Grafos%20(1).png)

## Consultas Exemplo
```cypher
// Músicas rápidas pós-2018
MATCH (t:Track)-[:RELEASED_IN]->(y:Year)
WHERE y.value >= 2018 AND t.bpm > 130
RETURN t.name, t.bpm ORDER BY t.bpm DESC;

// Energia média por gênero
MATCH (t:Track)-[:HAS_GENRE]->(g:Genre)
RETURN g.name, AVG(t.energy) AS Media ORDER BY Media DESC;
