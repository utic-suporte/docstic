# **Boas práticas para desenvolvimento e execução de consultas** **T-SQL**
## **1. Objetivo**
Este documento tem como objetivo estabelecer orientações técnicas e boas práticas para o desenvolvimento, manutenção e execução de consultas SQL em ambientes Microsoft SQL Server, visando garantir:

- Melhor desempenho das consultas.

- Utilização eficiente dos recursos computacionais.

- Redução do consumo de CPU, memória e operações de entrada e saída (I/O).

- Redução do consumo excessivo de espaço na tempdb.

- Prevenção de bloqueios e indisponibilidade dos sistemas corporativos.

- Preservação da integridade e consistência dos dados.

- Padronização do desenvolvimento de consultas T-SQL.

- Maior estabilidade, segurança e disponibilidade do ambiente de banco de dados.

As orientações apresentadas são fundamentadas na documentação oficial da Microsoft e em boas práticas de administração de bancos de dados relacionais.
## **2. Abrangência**
Este documento destina-se a todos os profissionais que desenvolvem, mantêm ou executam consultas em ambientes SQL Server, incluindo:

- Desenvolvedores de sistemas.

- Analistas de sistemas.

- Analistas de dados.

- Administradores de banco de dados (DBAs).

- Equipes de infraestrutura.

- Equipes de Business Intelligence (BI).

- Fornecedores de soluções integradas aos bancos de dados corporativos.

As recomendações aplicam-se a consultas executadas diretamente no banco de dados, stored procedures, views, funções, integrações, relatórios, APIs e demais aplicações que utilizem o SQL Server.
## **3. Impactos de consultas mal elaboradas**
A execução de consultas sem a aplicação das boas práticas de desenvolvimento pode comprometer o desempenho de toda a instância do SQL Server, afetando inclusive sistemas que utilizam outras bases de dados hospedadas no mesmo servidor.

Entre os principais impactos, destacam-se:

- Consumo excessivo de CPU.

- Consumo excessivo de memória.

- Elevado número de leituras lógicas e físicas.

- Crescimento excessivo da tempdb.

- Crescimento excessivo dos arquivos de log.

- Bloqueios de sessões (blocking).

- Ocorrência de deadlocks.

- Aumento do tempo de resposta das aplicações.

- Esgotamento de recursos computacionais.

- Lentidão ou indisponibilidade dos sistemas corporativos.

Uma única consulta mal dimensionada pode comprometer a disponibilidade de diversos serviços que compartilham a mesma infraestrutura de banco de dados.
## **4. SARGabilidade (SARGability)**
O termo SARGability deriva da expressão Search ARGument ABLE e está relacionado à capacidade de um predicado de pesquisa permitir que o mecanismo do SQL Server utilize eficientemente os índices disponíveis.

Uma consulta SARGable favorece o acesso direcionado aos registros necessários, evitando, quando possível, a leitura desnecessária de grandes volumes de dados.

A utilização de funções, conversões de tipos e operações matemáticas diretamente sobre colunas utilizadas em condições de pesquisa pode prejudicar o aproveitamento dos índices.

Esse conceito deve ser considerado especialmente nas seguintes cláusulas:

- WHERE.

- JOIN.

- HAVING.

- GROUP BY.

- ORDER BY.
### **4.1. Index Seek e Index Scan**
**Index Seek**

Operação em que o SQL Server utiliza a estrutura de um índice para localizar diretamente uma chave ou um intervalo de valores.

Possíveis benefícios:

- Menor quantidade de páginas lidas.

- Menor consumo de CPU.

- Menor consumo de I/O.

- Redução do tempo de execução.

**Index Scan**

Operação em que o SQL Server percorre páginas de um índice para localizar ou processar os registros necessários.

Dependendo do volume de dados, essa operação pode ocasionar:

- Aumento das leituras lógicas.

- Maior consumo de CPU.

- Maior tempo de processamento.

Entretanto, nem todo Index Scan representa um problema de desempenho. Em determinadas situações, especialmente quando a consulta necessita de grande parte dos registros de uma tabela, uma operação de varredura pode ser a estratégia mais eficiente.

A avaliação deve considerar o plano de execução, a seletividade dos filtros, os índices existentes e o volume de dados processados.

![Exemplo de consulta SARGable](sargable.png)

 

 
## **5. Boas práticas na elaboração de consultas**
### **5.1. Evitar funções sobre colunas utilizadas no WHERE**
A aplicação de funções diretamente sobre colunas utilizadas em filtros pode impedir ou dificultar o aproveitamento dos índices existentes.

**Não recomendado:**

`SELECT` `     ID, ` `     NOME, ` `     DATA_CADASTRO ` `FROM CLIENTES` `WHERE YEAR(DATA_CADASTRO) = 2026;` 

**Recomendado:**

`SELECT` `     ID, ` `     NOME, ` `     DATA_CADASTRO ` `FROM CLIENTES` `WHERE DATA_CADASTRO >= '20260101'` `   AND DATA_CADASTRO <  '20270101'; ` 

A segunda abordagem permite que o SQL Server utilize um intervalo de pesquisa diretamente sobre a coluna, favorecendo o uso de índices adequados.

Deve-se avaliar especialmente a utilização das seguintes funções em predicados de pesquisa:

- YEAR()

- MONTH()

- DAY()

- SUBSTRING()

- LEFT()

- RIGHT()

- UPPER()

- LOWER()

- LTRIM()

- RTRIM()

- FORMAT()

- CAST()

- CONVERT()

- ISNULL()

- COALESCE()

Essas funções não são proibidas. A recomendação é evitar sua aplicação sobre colunas utilizadas em predicados quando existir uma alternativa mais eficiente e funcionalmente equivalente.
### **5.2. Evitar conversões desnecessárias de tipos de dados**
Os tipos de dados utilizados nas comparações devem ser compatíveis com os tipos definidos nas colunas das tabelas.

Considerando que a coluna ID seja do tipo INT:

**Não recomendado:**

`SELECT` `     ID, ` `     NOME, ` `     CPF ` `FROM CLIENTES` `WHERE CONVERT(VARCHAR(20), ID) = '123';` 

**Recomendado:**

`SELECT` `     ID, ` `     NOME, ` `     CPF ` `FROM CLIENTES` `WHERE ID = 123;` 

Também devem ser evitadas conversões implícitas que obriguem o SQL Server a converter os valores de uma coluna durante o processamento da consulta.

Os parâmetros recebidos pelas aplicações e stored procedures devem possuir tipos de dados compatíveis com as respectivas colunas.
### **5.3. Evitar operações matemáticas sobre colunas utilizadas em filtros**
Sempre que possível, as operações matemáticas devem ser realizadas sobre os valores de comparação, e não sobre as colunas pesquisadas.

**Não recomendado:**

`SELECT` `     ID, ` `     VALOR ` `FROM VENDAS` `WHERE VALOR * 2 > 1000;` 

**Recomendado:**

`SELECT` `     ID, ` `     VALOR ` `FROM VENDAS` `WHERE VALOR > 500;` 

A reescrita deve preservar a precisão numérica, as regras de arredondamento e os resultados esperados pela aplicação.
### **5.4. Evitar ISNULL e COALESCE em condições de pesquisa**
**Não recomendado:**

`SELECT` `     ID, ` `     NOME, ` `     STATUS ` `FROM CLIENTES` `WHERE ISNULL(STATUS, 0) = 0;` 

**Alternativa:**

`SELECT` `     ID, ` `     NOME, ` `     STATUS ` `FROM CLIENTES` `WHERE STATUS = 0` `    OR STATUS IS NULL; ` 

A segunda abordagem elimina a necessidade de aplicar uma função diretamente sobre a coluna pesquisada.

O plano de execução deve ser avaliado para confirmar o benefício da alteração.
### **5.5. Evitar LIKE com curinga no início da expressão**
A utilização do caractere curinga (%) no início de uma expressão LIKE geralmente impede uma busca direcionada por meio de índices convencionais.

**Pesquisa potencialmente onerosa:**

`SELECT` `     ID, ` `     NOME ` `FROM CLIENTES` `WHERE NOME LIKE '%SILVA%';` 

**Pesquisa mais favorável à utilização de índices:**

`SELECT` `     ID, ` `     NOME ` `FROM CLIENTES` `WHERE NOME LIKE 'SILVA%';` 

**Atenção:** as duas consultas possuem resultados diferentes.

A primeira pesquisa localiza ocorrências em qualquer posição do texto. A segunda localiza apenas registros iniciados pelo valor informado.

Quando houver necessidade de pesquisas textuais complexas, deve-se avaliar a utilização de Full-Text Search ou outras estratégias de pesquisa adequadas à regra de negócio.
### **5.6. Evitar funções e conversões nas condições de JOIN**
As colunas utilizadas nos relacionamentos entre tabelas devem possuir tipos de dados compatíveis.

**Não recomendado:**

`SELECT` `     A.ID, ` `     B.NOME ` `FROM PEDIDOS A` `INNER JOIN CLIENTES B` `     ON CONVERT(INT, A.IDCLIENTE) = B.ID; ` 

**Recomendado, considerando tipos compatíveis:**

`SELECT` `     A.ID, ` `     B.NOME ` `FROM PEDIDOS A` `INNER JOIN CLIENTES B` `     ON A.IDCLIENTE = B.ID; ` 

Quando necessário, deve-se avaliar a adequação dos tipos de dados no modelo da base ou a utilização de colunas computadas indexadas.

Alterações estruturais devem ser previamente avaliadas pelo DBA.
### **5.7. Evitar a utilização de SELECT ***
Devem ser selecionadas apenas as colunas necessárias para atender à finalidade da consulta.

**Não recomendado:**

`SELECT *` `FROM CLIENTES;` 

**Recomendado:**

`SELECT` `     ID, ` `     NOME, ` `     CPF ` `FROM CLIENTES;` 

Essa prática pode proporcionar:

- Redução do volume de dados trafegados pela rede.

- Redução do consumo de memória.

- Redução das operações de leitura.

- Melhor aproveitamento de índices de cobertura.

- Menor exposição de informações desnecessárias.
### **5.8. Evitar DISTINCT desnecessário**
A cláusula DISTINCT deve ser utilizada somente quando a eliminação de registros duplicados fizer parte da regra de negócio.

**Exemplo:**

`SELECT DISTINCT` `     ID, ` `     NOME ` `FROM CLIENTES;` 

A eliminação de duplicidades pode exigir operações adicionais de ordenação ou processamento por hash, aumentando o consumo de CPU, memória e, eventualmente, tempdb.

Quando uma consulta apresentar registros duplicados inesperadamente, deve-se investigar:

- Condições de JOIN incorretas.

- Relacionamentos entre tabelas.

- Ausência de filtros.

- Cardinalidade dos relacionamentos.

O DISTINCT não deve ser utilizado indiscriminadamente para mascarar problemas na construção de consultas.
### **5.9. Evitar ORDER BY desnecessário**
A ordenação dos resultados deve ser realizada somente quando necessária.

`SELECT` `     ID, ` `     NOME ` `FROM CLIENTES` `ORDER BY NOME;` 

Quando não houver um índice ou uma estratégia de acesso que forneça a ordenação necessária, o SQL Server poderá executar uma operação Sort.

Dependendo do volume de dados, essa operação poderá consumir memória e utilizar a tempdb.
### **5.10. Priorizar UNION ALL quando não houver necessidade de eliminar duplicidades**
A operação UNION elimina registros duplicados, podendo exigir processamento adicional.

**Quando a eliminação de duplicidades for necessária:**

`SELECT ID, NOME` `FROM CLIENTES_ATIVOS` ```UNION` ```SELECT ID, NOME` `FROM CLIENTES_INATIVOS;` 

**Quando a eliminação de duplicidades não for necessária:**

`SELECT ID, NOME` `FROM CLIENTES_ATIVOS` ```UNION ALL` ```SELECT ID, NOME` `FROM CLIENTES_INATIVOS;` 

A utilização de UNION ALL deve respeitar a regra de negócio da consulta.
### **5.11. Utilizar consultas parametrizadas**
As consultas executadas pelas aplicações devem, preferencialmente, utilizar parâmetros em vez da concatenação de valores diretamente no comando SQL.

**Exemplo:**

`DECLARE @IDCLIENTE INT = 123;` ```SELECT` `     ID, ` `     NOME ` `FROM CLIENTES` `WHERE ID = @IDCLIENTE;` 

A parametrização adequada contribui para:

- Prevenção de SQL Injection.

- Reutilização de planos de execução.

- Redução de compilações desnecessárias.

- Padronização dos tipos de dados.

Em aplicações, os parâmetros devem ser vinculados por meio dos recursos disponibilizados pelo driver ou pela biblioteca de acesso ao banco de dados.
### **5.12. Evitar cursores e processamento registro a registro**
Sempre que possível, devem ser utilizadas operações baseadas em conjuntos de registros (Set-Based Operations).

**Exemplo:**

`UPDATE CLIENTES` `SET STATUS = 1` `WHERE STATUS IS NULL;` 

Operações baseadas em conjuntos geralmente apresentam melhor escalabilidade do que estruturas que processam individualmente cada registro.

Entretanto, operações que alterem grandes volumes de dados devem ser avaliadas quanto ao impacto no log de transações, bloqueios e concorrência, podendo exigir processamento em lotes.
### **5.13. Evitar a utilização indiscriminada de NOLOCK**
A utilização de NOLOCK não deve ser considerada uma solução padrão para problemas de desempenho ou bloqueios.

`SELECT` `     ID, ` `     NOME ` `FROM CLIENTES WITH (NOLOCK);` 

Essa opção pode permitir:

- Leitura de dados ainda não confirmados.

- Leitura de informações inconsistentes.

- Ausência de registros no resultado.

- Retorno duplicado de registros em determinadas situações.

Além disso, NOLOCK não elimina todos os tipos de bloqueio.

Problemas de concorrência devem ser analisados considerando índices, transações, níveis de isolamento e características das aplicações.
### **5.14. Restringir o volume de registros retornados**
Consultas devem possuir filtros compatíveis com sua finalidade.

**Não recomendado para consultas exploratórias em tabelas de grande volume:**

`SELECT` `     ID, ` `     DATA_EMISSAO, ` `     VALOR ` `FROM MOVIMENTOS;` 

**Recomendado para uma consulta exploratória:**

`SELECT TOP (1000)` `     ID, ` `     DATA_EMISSAO, ` `     VALOR ` `FROM MOVIMENTOS` `WHERE DATA_EMISSAO >= '20261201'` `   AND DATA_EMISSAO <  '20270101' ` `ORDER BY DATA_EMISSAO DESC, ID DESC;` 

A utilização de TOP limita a quantidade de registros retornados, mas não garante, isoladamente, que o volume de dados processados internamente será pequeno.
### **5.15. Utilizar índices adequadamente**
Os índices devem ser planejados considerando as características das consultas executadas no ambiente.

Devem ser avaliadas principalmente as colunas utilizadas em:

- Condições de pesquisa.

- Relacionamentos entre tabelas.

- Ordenações.

- Agrupamentos.

A criação indiscriminada de índices também pode prejudicar o desempenho, especialmente em operações de INSERT, UPDATE e DELETE.

A criação, alteração ou exclusão de índices em produção deve ser previamente avaliada pelo DBA.
## **6. Utilização adequada da tempdb**
A tempdb é uma base de dados de sistema utilizada pelo SQL Server para armazenar objetos temporários e estruturas internas necessárias ao processamento de determinadas operações.

Entre as operações que podem utilizar a tempdb, destacam-se:

- Tabelas temporárias.

- Variáveis de tabela.

- Operações de ordenação.

- Operações de hash.

- Agrupamentos.

- Processamento intermediário de consultas.

- Armazenamento de versões de registros, conforme a configuração do ambiente.

- Operações de criação e manutenção de índices, em determinadas condições.

Consultas que processam grandes volumes de dados podem gerar consumo excessivo da tempdb, especialmente quando determinadas operações excedem a memória disponibilizada para sua execução.

O esgotamento do espaço disponível na tempdb pode comprometer diversas aplicações que compartilham a mesma instância do SQL Server.
### **6.1. Medidas preventivas**
- Evitar consultas sem filtros adequados.

- Evitar ordenações e agrupamentos desnecessários.

- Evitar a utilização desnecessária de DISTINCT.

- Evitar relacionamentos cartesianos não intencionais.

- Evitar tabelas temporárias com volume excessivo de dados.

- Selecionar apenas as colunas necessárias.

- Avaliar a cardinalidade dos relacionamentos.

- Analisar os planos de execução.

- Identificar operações de spill para a tempdb.

- Monitorar consultas de longa duração.

- Monitorar o consumo de espaço da tempdb.

- Submeter consultas de alto impacto à avaliação do DBA.
## **7. Análise de desempenho das consultas**
Antes da disponibilização de consultas críticas em produção, recomenda-se realizar testes de desempenho em ambiente de homologação.
### **7.1. Análise de leituras e tempo de processamento**
O SQL Server disponibiliza comandos para avaliar as operações de leitura e o tempo de processamento de uma consulta.

`SET STATISTICS IO ON;` `SET STATISTICS TIME ON;` ```-- Consulta a ser avaliada` ```SELECT num_proces`

`FROM fluig.dbo.TAR_PROCES`

`WHERE num_proces > 80000;`

`/*`

`SELECT num_proces`

`FROM fluig.dbo.TAR_PROCES`

`WHERE num_proces like '8%';` `*/`

```SET STATISTICS IO OFF;` `SET STATISTICS TIME OFF;` 

Os resultados serão apresentados na aba Messages (Mensagens) do SQL Server Management Studio.

Principais indicadores:

| **Indicador** | **Descrição** |
| :---: | :---: |
| Logical Reads | Quantidade de páginas acessadas no buffer cache |
| Physical Reads | Quantidade de páginas lidas fisicamente do armazenamento |
| Read-Ahead Reads | Páginas carregadas antecipadamente |
| CPU Time | Tempo de processamento de CPU |
| Elapsed Time | Tempo total decorrido durante a execução |
A comparação entre diferentes versões de uma consulta deve considerar condições equivalentes de execução, volume de dados, parâmetros e comportamento do cache.
### **7.2. Análise do plano de execução**
O plano de execução permite identificar as estratégias adotadas pelo otimizador do SQL Server.

No SQL Server Management Studio (SSMS), podem ser utilizados os seguintes atalhos:

| **Atalho** | **Funcionalidade** |
| :---: | :---: |
| Ctrl + L | Exibir plano de execução estimado |
| Ctrl + M | Habilitar a inclusão do plano de execução real |
Durante a análise, recomenda-se observar:

- Index Seek.

- Index Scan.

- Table Scan.

- Key Lookup.

- Sort.

- Hash Match.

- Nested Loops.

- Conversões implícitas.

- Estimativas incorretas de cardinalidade.

- Avisos de utilização da tempdb (spills).

- Sugestões de índices ausentes.

- Diferenças entre registros estimados e efetivamente processados.

A existência de um operador específico não caracteriza, isoladamente, um problema de desempenho. A avaliação deve considerar o contexto completo da consulta.

**Atenção:** a obtenção do plano de execução real exige que a consulta seja efetivamente executada. Consultas potencialmente críticas devem ser analisadas

 preferencialmente em homologação.

![Exemplo de planos de execução](planoexecucao.png)

### **7.3. Utilização do Query Store**
O Query Store é um recurso do SQL Server, disponível desde a versão 2016, que permite armazenar informações históricas relacionadas à execução de consultas.

Entre suas funcionalidades, destacam-se:

- Identificação de consultas com elevado consumo de recursos.

- Histórico dos planos de execução.

- Identificação de regressões de desempenho.

- Comparação do comportamento das consultas ao longo do tempo.

- Análise de duração, CPU e operações de leitura.

Sua habilitação e configuração devem ser avaliadas pelo DBA, considerando as características e os recursos disponíveis no ambiente.
## **8. Execução de consultas em ambiente de produção**
A execução de consultas diretamente em ambientes de produção deve observar critérios de segurança, desempenho e disponibilidade.

Recomenda-se:

1. Desenvolver e validar consultas em ambiente de desenvolvimento ou homologação.

2. Avaliar previamente o plano de execução de consultas críticas.

3. Verificar o volume estimado de registros processados.

4. Avaliar o consumo de CPU, memória, I/O e tempdb.

5. Evitar consultas exploratórias de grande volume em horários de maior utilização dos sistemas.

6. Submeter consultas potencialmente críticas à avaliação do DBA.

7. Evitar alterações estruturais sem autorização.

8. Utilizar transações controladas em operações de alteração de dados.

9. Validar os filtros de comandos UPDATE e DELETE antes da execução.

10. Manter transações abertas pelo menor tempo possível.

11. Monitorar operações de longa duração.

12. Comunicar previamente a execução de operações que possam afetar a disponibilidade dos sistemas.

Consultas que apresentem risco significativo à estabilidade do ambiente devem ser reavaliadas antes de sua execução em produção.
## **9. Checklist de validação de consultas SQL**
Antes de disponibilizar uma consulta para utilização em produção, recomenda-se verificar os seguintes itens:

- A consulta retorna apenas as colunas necessárias.

- Os filtros estão adequadamente definidos.

- Não existem funções desnecessárias sobre colunas utilizadas no WHERE.

- Não existem conversões de tipos que prejudiquem os índices.

- Os tipos dos parâmetros são compatíveis com os tipos das colunas.

- As condições de JOIN estão corretamente definidas.

- Não existem relacionamentos cartesianos não intencionais.

- A utilização de DISTINCT está justificada.

- A utilização de ORDER BY está justificada.

- A utilização de UNION ou UNION ALL respeita a regra de negócio.

- A utilização de LIKE com curinga inicial está justificada.

- A consulta utiliza parametrização adequada.

- A utilização de NOLOCK, caso existente, foi avaliada.

- O volume de registros processados foi avaliado.

- Os índices existentes foram considerados.

- O plano de execução foi analisado, quando aplicável.

- O consumo de CPU e as leituras lógicas foram avaliados.

- O impacto sobre a tempdb foi considerado.

- O impacto sobre bloqueios e concorrência foi considerado.

- A consulta foi validada em ambiente de homologação.

- Os resultados funcionais foram preservados após as otimizações.

- A avaliação do DBA foi solicitada, quando necessário.
## **10. Responsabilidades**
### **10.1. Desenvolvedores e analistas de sistemas**
- Aplicar as boas práticas de desenvolvimento SQL.

- Elaborar consultas eficientes e seguras.

- Validar consultas antes de sua disponibilização em produção.

- Avaliar o volume de dados processados.

- Corrigir consultas identificadas como causadoras de problemas de desempenho.

- Solicitar apoio do DBA quando necessário.
### **10.2. Administradores de banco de dados (DBAs)**
- Monitorar o desempenho do ambiente.

- Identificar consultas com consumo excessivo de recursos.

- Avaliar planos de execução.

- Orientar as equipes de desenvolvimento.

- Avaliar a necessidade de criação e manutenção de índices.

- Monitorar a utilização da tempdb.

- Definir mecanismos preventivos de proteção do ambiente.

- Atuar na prevenção e resolução de incidentes relacionados ao banco de dados.
### **10.3. Equipes de infraestrutura e gestão de TI**
- Disponibilizar recursos computacionais adequados.

- Apoiar as atividades de monitoramento.

- Apoiar a gestão de mudanças em produção.

- Promover a adoção das boas práticas pelas equipes técnicas.

- Apoiar ações preventivas destinadas à continuidade dos serviços corporativos.
## **11. Resumo das boas práticas**


| **Boa prática** | **Benefício esperado** |
| :---: | :---: |
| Evitar funções sobre colunas no WHERE | Melhor aproveitamento dos índices |
| Evitar SELECT * | Redução do volume de dados |
| Evitar conversões implícitas inadequadas | Melhor desempenho dos filtros e relacionamentos |
| Evitar LIKE com curinga inicial, quando possível | Redução de varreduras |
| Evitar DISTINCT desnecessário | Redução de processamento e consumo de memória |
| Evitar ORDER BY desnecessário | Redução de operações de ordenação |
| Utilizar UNION ALL quando aplicável | Redução de processamento |
| Utilizar consultas parametrizadas | Segurança e reutilização de planos |
| Priorizar operações baseadas em conjuntos | Melhor escalabilidade |
| Evitar NOLOCK indiscriminadamente | Preservação da consistência dos dados |
| Restringir o volume de registros | Redução do consumo de recursos |
| Analisar planos de execução | Identificação de gargalos |
| Monitorar a utilização da tempdb | Prevenção de indisponibilidade |
| Medir CPU e leituras lógicas | Validação das otimizações |
| Testar consultas em homologação | Redução de riscos operacionais |
| Usar mesma cardinalidade | Evitar converts implícitos |
##  ****
## **12. Referências oficiais da Microsoft**
### **12.1. Solucionar problemas de uso elevado de CPU no SQL Server**
Documentação que apresenta procedimentos de diagnóstico e otimização de consultas com elevado consumo de CPU.

Destaca-se a etapa 6, referente à investigação e resolução de problemas de SARGabilidade.

[https://learn.microsoft.com/pt-br/troubleshoot/sql/database-engine/performance/troubleshoot-high-cpu-usage-issues](https://learn.microsoft.com/pt-br/troubleshoot/sql/database-engine/performance/troubleshoot-high-cpu-usage-issues)
### **12.2. Guia de arquitetura e design de índices do SQL Server**
Apresenta conceitos relacionados ao planejamento, criação e utilização eficiente de índices.

[https://learn.microsoft.com/pt-br/sql/relational-databases/sql-server-index-design-guide?view=sql-server-ver15](https://learn.microsoft.com/pt-br/sql/relational-databases/sql-server-index-design-guide?view=sql-server-ver15)
### **12.3. Guia de arquitetura de processamento de consultas**
Apresenta conceitos relacionados ao processamento de consultas, funcionamento do otimizador e planos de execução.

[https://learn.microsoft.com/pt-br/sql/relational-databases/query-processing-architecture-guide?view=sql-server-ver15](https://learn.microsoft.com/pt-br/sql/relational-databases/query-processing-architecture-guide?view=sql-server-ver15)
### **12.4. Planos de execução**
Apresenta conceitos relacionados à análise das estratégias de execução adotadas pelo SQL Server.

[https://learn.microsoft.com/pt-br/sql/relational-databases/performance/execution-plans?view=sql-server-ver15](https://learn.microsoft.com/pt-br/sql/relational-databases/performance/execution-plans?view=sql-server-ver15)
### **12.5. Base de dados tempdb**
Apresenta informações sobre a arquitetura, utilização, configuração e gerenciamento da tempdb.

[https://learn.microsoft.com/pt-br/sql/relational-databases/databases/tempdb-database?view=sql-server-ver15](https://learn.microsoft.com/pt-br/sql/relational-databases/databases/tempdb-database?view=sql-server-ver15)
### **12.6. Monitoramento de desempenho utilizando o Query Store**
Apresenta os recursos de monitoramento histórico e análise de desempenho das consultas.

[https://learn.microsoft.com/pt-br/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store?view=sql-server-ver15](https://learn.microsoft.com/pt-br/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store?view=sql-server-ver15)
### **12.7. SET STATISTICS IO**
Documentação sobre a obtenção de informações referentes às operações de leitura realizadas pelas consultas.

[https://learn.microsoft.com/pt-br/sql/t-sql/statements/set-statistics-io-transact-sql?view=sql-server-ver15](https://learn.microsoft.com/pt-br/sql/t-sql/statements/set-statistics-io-transact-sql?view=sql-server-ver15)
### **12.8. SET STATISTICS TIME**
Documentação sobre a obtenção de informações referentes ao tempo de processamento das consultas.

[https://learn.microsoft.com/pt-br/sql/t-sql/statements/set-statistics-time-transact-sql?view=sql-server-ver15](https://learn.microsoft.com/pt-br/sql/t-sql/statements/set-statistics-time-transact-sql?view=sql-server-ver15)
## **13. Considerações finais**
A aplicação das boas práticas de desenvolvimento de consultas SQL constitui uma importante medida preventiva para garantir o desempenho, a estabilidade e a disponibilidade dos sistemas corporativos.

A responsabilidade pelo desempenho do ambiente de banco de dados deve ser compartilhada entre as equipes de desenvolvimento, administração de banco de dados e infraestrutura.

A elaboração de consultas eficientes deve fazer parte do processo de desenvolvimento de software, e não apenas das atividades corretivas realizadas após a ocorrência de incidentes.

As recomendações deste documento devem ser aplicadas considerando as características de cada base de dados, as regras de negócio, os índices existentes e os recursos computacionais disponíveis.

Toda otimização deve preservar a integridade dos dados e os resultados funcionais esperados pelas aplicações.

**Controle do documento**

- Versão: 1.0

- Data de elaboração: 10/12/2026

- Área responsável sugerida: Administração de Banco de Dados (DBA)


