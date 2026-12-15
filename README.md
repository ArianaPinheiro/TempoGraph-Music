
# TempoGraph Music 

## Modelagem de Grafos para Análise Temporal e Atributos Sonoros da Música Brasileira e Internacional

O **TempoGraph Music** é um projeto de modelagem e análise de dados utilizando bancos de dados de grafos com **Neo4j Aura**.

A proposta é explorar a evolução musical por meio da conexão entre períodos históricos, gêneros musicais, artistas e características sonoras das faixas.

Diferentemente de abordagens tradicionais baseadas exclusivamente em metadados, o projeto utiliza relacionamentos entre entidades e atributos como **BPM (batidas por minuto)** e **Energy (energia)** para investigar padrões rítmicos, diferenças entre gêneros e tendências musicais ao longo do tempo.

## Objetivo

Demonstrar como bancos de dados de grafos podem ser aplicados à análise cultural e sonora, permitindo consultas sobre a relação entre ritmo, gênero musical, artistas e períodos de lançamento.

O foco está na exploração de padrões musicais e na utilização da linguagem Cypher para realizar consultas analíticas sobre dados interconectados.

## Tecnologias Utilizadas

- **Neo4j Aura:** Banco de dados de grafos em nuvem utilizado para armazenamento, modelagem e consulta dos dados.
- **Cypher:** Linguagem declarativa utilizada para criação de nós, relacionamentos e consultas analíticas.
- **Spotify Dataset:** Base de referência contendo métricas de áudio, como `tempo` e `energy`, além de metadados de faixas musicais.

##  Modelo do Grafo

O modelo foi construído manualmente utilizando scripts Cypher e possui quatro entidades principais:

- **Track:** Representa uma faixa musical, armazenando propriedades como nome, BPM e energia.
- **Artist:** Representa o artista, intérprete ou banda responsável pela música.
- **Genre:** Representa o gênero musical, permitindo agrupar e comparar diferentes estilos, como Salsa, Rock, Funk, MPB e Sertanejo.
- **Year:** Representa o ano de lançamento, possibilitando análises temporais e históricas.

### Visualização do Grafo

![Visualização do Grafo](images/grafo-visualizacao.png
)

## 🔍 Exemplos de Consultas (Cypher)

As consultas abaixo demonstram algumas possibilidades de exploração e análise dos dados utilizando Cypher.

### 1. Encontrar músicas de alto BPM por período

Identifica faixas com ritmo acelerado, considerando músicas lançadas a partir de 2018.

```cypher
MATCH (t:Track)-[:RELEASED_IN]->(y:Year)
WHERE y.value >= 2018 AND t.bpm > 130
RETURN
    t.name AS Musica,
    t.bpm AS BPM,
    y.value AS Ano
ORDER BY t.bpm DESC
LIMIT 10;
```

### 2. Analisar a energia média por gênero

Consulta agregada para identificar quais gêneros musicais apresentam maior energia média nas faixas cadastradas.

```cypher
MATCH (t:Track)-[:HAS_GENRE]->(g:Genre)
RETURN
    g.name AS Genero,
    ROUND(AVG(t.energy), 2) AS EnergiaMedia,
    COUNT(t) AS TotalFaixas
ORDER BY EnergiaMedia DESC;
```

## 📌 Considerações sobre o Projeto

O TempoGraph Music é um estudo prático sobre modelagem de dados em grafos, relacionamentos entre entidades e análise de atributos musicais.

O projeto explora como o Neo4j pode transformar dados musicais em estruturas conectadas, permitindo identificar padrões e realizar análises por meio de consultas declarativas.

---

**Desenvolvido por Ariana Pinheiro**  
*Estudo prático de Neo4j, Cypher e modelagem de grafos.*
