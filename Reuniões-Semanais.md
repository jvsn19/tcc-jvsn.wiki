## Roteiro apresentação TCC

1. Título - apresentação 1sl
2. Motivação - representação de sequências biológicas 1sl
3. Definição do problema: 2sl (1 p/ GdB + 1 p/operações)
Dado: sequência X
Construir GdB G(X) com suporte a:
- Inserção - explicar cada op
- Consulta
- travessia
4. Solução: 4sl 1p/c item abaixo
- Ideia básica: hashtable de chaves=vertices/kmers valores=arestas
- Representação dos vértices: kmer---(rolling hash)---> valor numerico ---(fib hashing)--->posição na tabela
- Representação das arestas: bitmasks 
- Colições: fingerprints + buffer
5. Resultados +- 3sl
- resumo dos resultados do Cap 4
- cada slide = descrição do experimento + tabela ou  gráfico
6. Conclusões e trabalhos futuros 1sl
- bullet list


## 13/10/2021 - P, J
- Desenvolver novo algoritmo para mapear as edges de um grafo de DeBruijn
  - O algoritmo leva em consideração que, para cada kmer, os próximos kmers só podem ir por 4 caminhos => A, C, G, T (1 byte é mais do que o suficiente)
  - O algoritmo consiste em uma hash table onde as chaves são k-1 mers e os valores são bitmasks de 4 bits no mínimo
  - A função de hashing deve ser implementada com a ideia de um rolling hash para eliminar a complexidade das funções de hash
  - O tamanho da estrutura deve ser customizável
  - Analisar: 
    - Necessidade de predefinir o tamanho máximo de kmers
    - Necessidade de adicionar alguma lógica de fingerprint
    - Número de colisões
- Escrever a proposta do TG
## 08/09/2021 - P, J
- [Pizza&Chili corpus DNA sequence](http://pizzachili.dcc.uchile.cl/texts/dna/)
- [CppCon 2015: Milian Wolff "Heaptrack: A Heap Memory Profiler for Linux"](https://www.youtube.com/watch?v=myDWLPBiHn0)


## 16/07/21 - P, J
TODO: 
- Estudar [9]
- Rever [4] para compreender espaço (tamanho FB fixo? se sim, pq reporta tamanho em fç do #kmers distintos?)


## 30/06/21 - P, J
- Estudar survey [10] (por cima) para mapear métodos de sumarização de grafos
- Estudar papers de sumarização de streams de grafos [7-9] para identificar possibilidade de aplicação a GdB
  - Pontos chave:
    - Uso de memória
    - Operações suportadas (se possível dizer, em que tempo)

## 09/06/21 - P, J
- Definir:
  - Representação de GdB
  - Operações
- Para começar levantamento bibliográfico, dar uma olhada em [Chikhi 2013](#bibliografia), [Salikhov 2014](#bibliografia)
- Começar a procurar literatura sobre Sketches para grafos 
  - No livro [Graham 2020](#bibliografia)
  - outras refs
- Cronograma de Atividades

| Mês | Jun | Jul | Ago | Set | Out | Nov | Dez |
|-----|-----|-----|-----|-----|-----|-----|-----|
| T1  | *   | *   |     |     |     |     |     |
| T2  |     | *   | *   | *   | *   |     |     |
| T3  |     |     |     | *   | *   |     |     |
| T4  |     |     |     |     | *   | *   | *   |

* **T1** Levantamento bibliográfico do estado da arte,com foco nos objetivos em repertoriar as principais técnicas de data sketching para grafos em geral e GdB em particular
* **T2** Desenvolvimento do projeto. Avaliar e propor alternativas e/ou extensões aos métodos identificados na Tarefa T1
* **T3** Análise experimental comparativa do desempenho dos métodos propostos e implementados relativamente a outras alternativas repertoriadas na Tarefa T1
* **T4** Documentação do projeto = escrita da monografia.

## 02/06/2021 - Paguso, João
- Reunião inicial para discutir o que será feito
  - [Grafos de De Bruijn](#bibliografia) é uma estrutura de dados cuja uma das aplicações é a representação de um genoma. 
  - Grafos de De Bruijn não são tão eficientes em complexidade de espaço, sendo um problema para realizar algumas consultas
  - A ideia geral do TCC é pesquisar e desenvolver uma estrutura de dados baseada em sketches, assim como [Filtro de Bloom](#bloom_filter_ref), para representar um Grafo de De Bruijn para ser possível realizar consultas no mesmo de forma eficiente

## Bibliografia
1. [Bloom Filter Wikipedia](https://en.wikipedia.org/wiki/Bloom_filter)

2. [De Bruijn Graph Wikipedia](https://en.wikipedia.org/wiki/De_Bruijn_graph#:~:text=In%20graph%20theory%2C%20an%20%2Ddimensional,multiple%20times%20in%20a%20sequence.)

3. [Space-efficient and exact de Bruijn graph representation based on a Bloom filter](https://almob.biomedcentral.com/articles/10.1186/1748-7188-8-22)

4. [Using cascading Bloom filters to improve the memory usage for de Bruijn graphs](https://almob.biomedcentral.com/articles/10.1186/1748-7188-9-2)

5. [Small summaries for big data](http://dimacs.rutgers.edu/~graham/ssbd.html)

6. [De Novo Assembly](https://thesequencingcenter.com/knowledge-base/de-novo-assembly/#:~:text=De%20novo%20assembly%20is%20a,or%20order%20of%20those%20fragments.)

7. [gSketch: On Query Estimation in Graph Streams](https://arxiv.org/abs/1111.7167)

8. [On Summarizing Graph Streams](https://arxiv.org/abs/1510.02219)

9. [Fast and Accurate Graph Stream Summarization](https://arxiv.org/abs/1809.01246)

10. [Graph Summarization Methods and Applications](https://arxiv.org/abs/1612.04883)

11. [Graph Stream Summarization: From Big Bang to Big Crunch](https://qingchen3.github.io/publications/tang2016graph.pdf)

12. [Why are de Bruijn graphs useful for genome assembly?](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5531759/)