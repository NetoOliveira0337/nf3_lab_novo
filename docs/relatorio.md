
# Relatório NF3 


Equipe e contribuições: Nelson Rubens
Data, versão MySQL e commit:
---

## 1. Preparação do ambiente

Para realizar as atividades, foi utilizado o GitHub Codespaces como ambiente de desenvolvimento. Nele foram configurados Python, Docker e MySQL.

O banco de dados foi executado em um contêiner Docker, utilizando o MySQL com o mecanismo InnoDB.

Também foi criado um ambiente virtual Python para instalar e organizar as bibliotecas necessárias.

### 1.1 – Ferramentas utilizadas

- GitHub Codespaces: ambiente de desenvolvimento na nuvem.
- Docker: execução dos serviços em contêineres.
- MySQL: gerenciamento do banco de dados.
- Python: execução de testes e consultas.
- Git e GitHub: controle de versão e armazenamento dos arquivos.

### 1.2 – Inicialização do ambiente

Para iniciar o banco de dados, foi utilizado:

```bash
docker compose up -d --wait db
```

Esse comando inicia o serviço do MySQL e aguarda até que ele esteja pronto para uso.

Para acessar o banco pelo script do projeto:

```bash
bash scripts/mysql.sh --interativo loja_cerrado
```

### 1.3 – Ambiente Python

Foi criado um ambiente virtual com:

```bash
python3 -m venv .venv
```

Depois, ele foi ativado com:

```bash
source .venv/bin/activate
```

As dependências do projeto foram instaladas utilizando o arquivo `requirements.txt`.

### 1.4 – Organização dos dados

Durante a atividade, foram utilizados dados armazenados em tabelas relacionais. Essa organização facilita a consulta, a atualização e o relacionamento das informações.

### 1.5 – Comparação entre MySQL/InnoDB, PostgreSQL e SQLite

Os três são bancos de dados relacionais, mas possuem algumas diferenças.

| Critério | MySQL/InnoDB | PostgreSQL | SQLite |
|---|---|---|---|
| Arquitetura | Funciona com servidor. | Funciona com servidor. | Funciona dentro da aplicação. |
| Concorrência | Permite vários usuários ao mesmo tempo. | Também permite vários usuários simultaneamente. | Permite várias leituras, mas apenas uma escrita por vez. |
| Administração | Precisa de configuração e manutenção do servidor. | Também exige administração do servidor. | É mais simples, pois não precisa de servidor separado. |
| Uso | Sites, lojas e sistemas comerciais. | Sistemas maiores e mais complexos. | Aplicativos e programas locais. |

O MySQL e o PostgreSQL são boas opções para sistemas que precisam atender vários usuários. Já o SQLite é mais simples e funciona diretamente dentro do programa.

Mesmo armazenando os dados em um arquivo, o SQLite é um SGBD relacional, pois possui tabelas, relacionamentos e utiliza SQL. Portanto, não é apenas um arquivo CSV.

**Versão verificada:** MySQL 8.4.13, com InnoDB como mecanismo padrão.

---

## 2. Modelo relacional, chaves, cardinalidades e especialização

             CLIENTE
             PK: cid
                |
          1     |     N
                |
              PEDIDO
             PK: pid
             FK: cid
                |
          1     |     N
                |
               ITEM
        PK: pid + rid
        FK: pid, rid
        quantidade, preço
                |
          N     |     1
                |
             PRODUTO
             PK: rid

```
CLIENTE 1 -------- N ENDERECO_ENTREGA
                   PK: cid + seq
                   FK: cid


             CLIENTE
                |
          ______|______
         |             |
     CLIENTE_PF     CLIENTE_PJ
      PK/FK: cid    PK/FK: cid

## 2.1 - Estratégia transacional para totalidade, disjunção e validação de pedidos

A validação deve ser feita dentro de uma transação. Primeiro, cria-se o registro em CLIENTE e, em seguida, verifica-se qual subtipo será criado: CLIENTE_PF ou CLIENTE_PJ. Para garantir a disjunção, o sistema deve impedir que o mesmo cliente pertença aos dois subtipos. Para garantir a totalidade, todo cliente deve possuir obrigatoriamente um dos dois registros.

Para evitar problemas de concorrência, as operações devem bloquear o registro do cliente com SELECT ... FOR UPDATE antes de verificar e inserir o subtipo. Assim, duas sessões que tentarem criar subtipos diferentes para o mesmo cliente serão executadas de forma sincronizada. A segunda sessão aguardará a primeira e, depois, encontrará o subtipo já cadastrado, impedindo a criação incompatível. Ao final, a transação deve executar COMMIT se tudo estiver correto ou ROLLBACK em caso de erro.

As chaves estrangeiras garantem que um subtipo esteja associado a um cliente existente, mas não garantem que ele pertença a apenas um subtipo. Por isso, a regra de totalidade e disjunção precisa de validação adicional, por meio de transações, bloqueios e, quando necessário, triggers ou procedimentos armazenados.

No caso dos pedidos, a FK ITEM.pid → PEDIDO.pid garante apenas que o item esteja associado a um pedido existente. Ela não garante que um pedido com status CONCLUIDO tenha pelo menos um item. Para assegurar essa regra, a aplicação deve validar a existência de itens antes de alterar o status do pedido para CONCLUIDO, preferencialmente bloqueando o registro do pedido com SELECT ... FOR UPDATE. As operações de inclusão e exclusão de itens também devem respeitar esse bloqueio, evitando que outra sessão remova o último item durante a finalização.

Assim, as regras são verificadas de maneira consistente, mesmo quando várias sessões acessam o banco simultaneamente.


---

## 3. Normalização

A normalização ajuda a organizar as tabelas e evitar repetição desnecessária de informações.

### 3.1 – Primeira Forma Normal (1FN)

Uma tabela está na 1FN quando cada campo possui apenas um valor, sem listas ou conjuntos de informações dentro da mesma coluna.

### 3.2 – Segunda Forma Normal (2FN)

A 2FN exige que a tabela esteja na 1FN e que os atributos dependam da chave primária completa.

Isso é importante principalmente em tabelas que possuem chave primária composta.

### 3.3 – Terceira Forma Normal (3FN)

A 3FN procura evitar dependências entre atributos que não são chaves.

Dessa forma, cada informação fica armazenada no lugar mais adequado, diminuindo a repetição e facilitando futuras alterações.

### 3.4 – Importância da normalização

A normalização ajuda a evitar problemas como:

- Repetição desnecessária de informações.
- Dificuldade para atualizar dados.
- Inconsistência entre registros.
- Problemas ao inserir ou excluir informações.

Mesmo assim, a normalização precisa ser aplicada de acordo com as necessidades do sistema.

---

## 4. DDL, DML, filtros e ordenação

As consultas SQL foram utilizadas para buscar informações, relacionar tabelas e analisar os dados cadastrados.

### 4.1 –Comparação entre AND e OR

O operador AND retorna apenas os registros que atendem simultaneamente a todas as condições estabelecidas. Já o operador OR retorna os registros que atendem a pelo menos uma das condições.

Na consulta preco > 500 AND saldo > 0, somente o produto Monitor é retornado, pois possui preço acima de 500 e saldo disponível. Ao utilizar OR, outras linhas são incluídas, como produtos que possuem preço acima de 500, mas não possuem estoque, ou produtos com estoque disponível, mesmo com preço inferior a 500.

### 4.2 – UPDATE, SELECT e ROW_COUNT()

```
SELECT *
FROM ESTOQUE
WHERE preco > 500 AND saldo > 0;

UPDATE ESTOQUE
SET preco = preco * 1.10
WHERE preco > 500 AND saldo > 0;

SELECT ROW_COUNT();
```
O SELECT permite verificar previamente os registros que serão alterados. O UPDATE aumenta o preço em 10% dos produtos que atendem à condição estabelecida. Por fim, ROW_COUNT() retorna a quantidade de linhas efetivamente modificadas. Considerando os dados iniciais, o resultado esperado é 1.


### 4.3 – Diferença entre DELETE, TRUNCATE e DROP

DELETE: remove registros específicos de uma tabela, permitindo utilizar WHERE.

TRUNCATE: remove todos os registros da tabela, mantendo sua estrutura, sem permitir WHERE.

DROP: remove completamente a tabela, incluindo seus registros e sua estrutura.

Exemplos:
```
DELETE FROM ESTOQUE WHERE saldo = 0;

TRUNCATE TABLE ESTOQUE;

DROP TABLE ESTOQUE;
```

### 4.4 – Comparação entre os filtros SQL

Igualdade (=): seleciona registros com um valor específico.

IN: seleciona registros que correspondem a qualquer valor de uma lista.

BETWEEN: seleciona valores dentro de um intervalo, incluindo os limites.

LIKE: realiza buscas por padrões de texto, utilizando caracteres como %.

IS NULL: identifica registros que possuem campos sem valor definido.

O operador = NULL não deve ser utilizado para identificar valores nulos, pois a comparação correta deve ser realizada com IS NULL. Para identificar campos preenchidos, utiliza-se IS NOT NULL.



### 4.5 – Paginação com ORDER BY, LIMIT e OFFSET

```
SELECT *
FROM CLIENTE
ORDER BY cidade, cid
LIMIT 10 OFFSET 0;
```
```
SELECT *
FROM CLIENTE
ORDER BY cidade, cid
LIMIT 10 OFFSET 10;
```
A cláusula ORDER BY organiza os registros por cidade e pelo identificador do cliente (cid), garantindo um critério de desempate. LIMIT define a quantidade de registros exibidos, enquanto OFFSET determina a partir de qual registro a consulta será realizada.


## 5. JOINs, GROUP BY/HAVING e subconsultas

### Resultados de referência das consultas

Considerando a carga original do banco de dados, os resultados esperados das consultas são:

| Consulta | Resultado esperado |
|---|---|
| Clientes de Catalão | Ana, Carla e Eva |
| INNER JOIN cliente/pedido | 5 linhas; Ana aparece em dois pedidos |
| Todos os clientes com pedidos concluídos (filtro no ON) | Ana/101, Bruno/103, Carla/104, Diego/NULL e Eva/NULL |
| Mesmo filtro no WHERE | Apenas Ana/101, Bruno/103 e Carla/104 |
| Cliente sem qualquer pedido | Eva |
| Pedidos concluídos com total acima de 500 | Pedido 104 = R$ 1.130,00; pedido 103 = R$ 980,00 |
| Total dos pedidos concluídos | 3 pedidos, 7 linhas de itens e R$ 2.420,00 |
| Ticket médio dos pedidos concluídos | R$ 806,67 |

A consulta com RIGHT JOIN inverte a ordem das tabelas para preservar todos os registros de CLIENTE. Portanto, trocar apenas LEFT por RIGHT, mantendo a ordem das tabelas, não garante o mesmo resultado.

### 5.1. Acrescentar total zero para clientes sem pedido concluído

Para incluir todos os clientes, inclusive aqueles que não possuem pedidos concluídos, utiliza-se LEFT JOIN em conjunto com COALESCE, que substitui valores NULL por zero.

```sql
SELECT c.nome,
       COALESCE(SUM(p.total), 0) AS total_pedidos
FROM CLIENTE c
LEFT JOIN PEDIDO p
    ON c.cid = p.cid
    AND p.status = 'CONCLUIDO'
GROUP BY c.cid, c.nome;
```

O resultado apresenta todos os clientes, incluindo Diego e Eva com total zero, pois nenhum dos dois possui pedido concluído. Os demais clientes apresentam a soma dos valores de seus pedidos concluídos.

### 5.2. Produtos nunca vendidos em pedidos concluídos e produtos nunca presentes em ITEM

Para identificar produtos que nunca foram vendidos em pedidos concluídos, utiliza-se NOT EXISTS:

```sql
SELECT pr.*
FROM PRODUTO pr
WHERE NOT EXISTS (
    SELECT 1
    FROM ITEM i
    JOIN PEDIDO p ON p.pid = i.pid
    WHERE i.prid = pr.prid
      AND p.status = 'CONCLUIDO'
);
```

Para identificar produtos que nunca apareceram em nenhum registro da tabela ITEM:

```sql
SELECT pr.*
FROM PRODUTO pr
WHERE NOT EXISTS (
    SELECT 1
    FROM ITEM i
    WHERE i.prid = pr.prid
);
```

A primeira consulta considera somente pedidos concluídos, enquanto a segunda considera todos os pedidos, independentemente do status. Portanto, um produto pode nunca ter sido vendido em um pedido concluído, mas ainda estar presente em algum pedido não concluído.

### 5.3. Comparação entre EXISTS e IN e utilização de NOT EXISTS

O operador EXISTS verifica se uma subconsulta retorna pelo menos uma linha, enquanto IN verifica se um valor pertence ao conjunto de resultados de uma subconsulta.

Exemplo utilizando EXISTS:

```sql
SELECT c.*
FROM CLIENTE c
WHERE EXISTS (
    SELECT 1
    FROM PEDIDO p
    WHERE p.cid = c.cid
);
```

Exemplo utilizando IN:

```sql
SELECT *
FROM CLIENTE
WHERE cid IN (
    SELECT cid
    FROM PEDIDO
);
```

Para encontrar clientes que não possuem nenhum pedido, utiliza-se NOT EXISTS:

```sql
SELECT c.*
FROM CLIENTE c
WHERE NOT EXISTS (
    SELECT 1
    FROM PEDIDO p
    WHERE p.cid = c.cid
);
```

O resultado é a cliente Eva.

O NOT IN pode apresentar problemas quando a subconsulta retorna valores NULL, pois a comparação pode resultar em UNKNOWN, impedindo o retorno esperado dos registros. Por isso, NOT EXISTS é uma alternativa mais segura nesse cenário.

### 5.4. Comparação entre WHERE e HAVING

O WHERE filtra os registros antes do agrupamento realizado pelo GROUP BY. Já o HAVING filtra os grupos depois da aplicação das funções de agregação.

Exemplo utilizando WHERE:

```sql
SELECT status, COUNT(*) AS quantidade
FROM PEDIDO
WHERE status = 'CONCLUIDO'
GROUP BY status;
```

Exemplo utilizando HAVING:

```sql
SELECT status, COUNT(*) AS quantidade
FROM PEDIDO
GROUP BY status
HAVING COUNT(*) > 1;
```

Portanto, WHERE é utilizado para filtrar linhas individuais, enquanto HAVING permite filtrar resultados agrupados, inclusive com condições envolvendo funções como COUNT, SUM e AVG.

### 5.5. Cálculo do ticket médio por pedido

Para calcular corretamente o ticket médio, primeiro é necessário somar os valores dos itens de cada pedido e, posteriormente, calcular a média dos totais.

```sql
SELECT AVG(total_pedido) AS ticket_medio
FROM (
    SELECT p.pid,
           SUM(i.quantidade * i.preco_unitario) AS total_pedido
    FROM PEDIDO p
    JOIN ITEM i ON i.pid = p.pid
    WHERE p.status = 'CONCLUIDO'
    GROUP BY p.pid
) AS pedidos;
```

Considerando os dados iniciais, existem 3 pedidos concluídos, contendo 7 linhas de itens e totalizando R$ 2.420,00.

O ticket médio calculado é de **R$ 806,67**.

O cálculo é realizado sobre o valor total de cada pedido, evitando utilizar a média dos valores individuais dos itens, que não representa o ticket médio por pedido.

### 5.6. Subconsulta correlacionada para clientes com pedidos concluídos

```sql
SELECT c.*
FROM CLIENTE c
WHERE EXISTS (
    SELECT 1
    FROM PEDIDO p
    WHERE p.cid = c.cid
      AND p.status = 'CONCLUIDO'
);
```

A subconsulta é correlacionada porque utiliza o identificador do cliente da consulta externa. Dessa forma, são retornados somente os clientes que possuem pelo menos um pedido com status concluído.

Considerando os resultados de referência, são identificados os clientes Ana, Bruno e Carla.

### 5.7. Representação em álgebra relacional

A álgebra relacional utiliza operações como seleção, projeção, junção e diferença para representar consultas sobre relações.

**Consulta 1 – Clientes de Catalão:**

\[
\pi_{nome}(\sigma_{cidade='Catalão'}(CLIENTE))
\]

Nessa expressão, a seleção identifica os clientes cuja cidade é Catalão, enquanto a projeção retorna apenas seus nomes.

Resultado esperado: Ana, Carla e Eva.

**Consulta 2 – Clientes sem pedidos:**

\[
\pi_{cid,nome}(CLIENTE)
-
\pi_{cid,nome}(CLIENTE \bowtie PEDIDO)
\]

Nessa expressão, a junção identifica os clientes que possuem pedidos. Em seguida, a diferença remove esses clientes do conjunto original, retornando somente aqueles que não possuem pedidos.

Resultado : Eva.

Na álgebra relacional clássica, a projeção elimina duplicatas, pois utiliza a semântica de conjuntos. Já o SQL pode preservar registros duplicados, sendo necessário utilizar DISTINCT quando se deseja eliminar repetições.

## 6. Recursos complementares e SQL na aplicação

**6.1. Recursos SQL e funções de janela**

O script demonstra recursos como CTE, CASE, COALESCE, UNION e UNION ALL. A principal diferença entre GROUP BY e funções de janela é que GROUP BY agrupa registros, retornando uma linha por grupo, enquanto as funções de janela realizam cálculos preservando as linhas individuais.

**6.2. SQL na aplicação Python**

O comando `python scripts/sql_python.py --cidade Catalao` retorna os clientes Ana, Carla e Eva. Já o comando `python scripts/sql_python.py --cidade "' OR 1=1 -- "` demonstra a proteção contra SQL Injection, pois a entrada é tratada como um valor de texto, sem alterar a estrutura da consulta SQL.

**6.3. Filtro opcional e paginação no Python**

Para implementar filtros opcionais e paginação, podem ser utilizados parâmetros `%s`, juntamente com LIMIT e OFFSET:

```python
sql = "SELECT * FROM CLIENTE WHERE 1=1"
params = []

if cidade:
    sql += " AND cidade = %s"
    params.append(cidade)

sql += " ORDER BY cidade, cid LIMIT %s OFFSET %s"
params.extend([10, 0])

cursor.execute(sql, params)
```

A utilização de parâmetros evita SQL Injection. Caso seja permitida a escolha da coluna de ordenação, deve-se utilizar uma lista de colunas autorizadas, pois placeholders não substituem nomes de colunas ou tabelas.

**6.4. Procedimentos armazenados e DELIMITER**

Um procedimento armazenado é um conjunto de instruções SQL salvo no banco de dados e executado por meio do comando CALL. Já uma consulta enviada por driver é encaminhada pela aplicação ao banco de dados durante sua execução.

No exemplo, o procedimento `listar_saldo` recebe o parâmetro `minimo` e retorna os registros da tabela ESTOQUE cujo saldo seja maior ou igual ao valor informado, ordenados pelo identificador rid.

O comando DELIMITER altera temporariamente o delimitador utilizado pelo cliente MySQL durante a criação do procedimento, permitindo utilizar ponto e vírgula dentro do bloco BEGIN e END. Ele é interpretado pelo cliente administrativo, não sendo uma instrução SQL comum enviada ao servidor.

## 7. Views, triggers e privilégios

**7.1. Comparação entre UPDATE com COMMIT e UPDATE com ROLLBACK**

O UPDATE seguido de COMMIT confirma permanentemente a alteração do saldo e o respectivo registro de auditoria. Já o UPDATE seguido de ROLLBACK desfaz tanto a alteração quanto o registro de auditoria, pois ambos utilizam tabelas InnoDB e participam da mesma transação.

**7.2. Diferença entre CHECK, trigger e validação da aplicação**

CHECK estabelece restrições diretamente na tabela, garantindo que os dados atendam a determinadas condições. Trigger executa automaticamente ações em resposta a eventos como INSERT, UPDATE e DELETE. Já a validação da aplicação verifica os dados antes de enviá-los ao banco. Para regras simples, CHECK é preferível ao uso de triggers desnecessários.

**7.3. Auditoria transacional**

O trigger de auditoria não registra de forma permanente uma operação desfeita porque a atualização e o registro de auditoria participam da mesma transação. Portanto, quando ocorre ROLLBACK, ambos são cancelados.

**7.4. Diferença entre DEFINER e INVOKER**

DEFINER executa a view utilizando os privilégios da conta que a criou, enquanto INVOKER utiliza os privilégios do usuário que consulta a view. No projeto, a view utiliza SQL SECURITY DEFINER, permitindo acesso aos dados autorizados pelo definidor. Em produção, recomenda-se substituir o usuário root por uma conta dedicada com privilégios mínimos.

**7.5. Teste de privilégios e controle de acesso**

A conta `leitor_nf3` possui permissão para consultar a tabela PRODUTO e a view V_VENDAS_CONCLUIDAS, mas não possui autorização para acessar o CPF dos clientes. O teste demonstra que autenticação identifica o usuário, enquanto autorização determina quais recursos ele pode acessar.

Ao executar REVOKE, a permissão de consulta à view é removida e o acesso passa a ser negado. Com GRANT, a permissão é concedida novamente.

**7.6. Privilégios mínimos e segurança**

- Relatório: permissão somente de leitura nas tabelas e views necessárias.
- Operação de estoque: permissões específicas para consultar e atualizar os registros de estoque.
- Administração: permissões de gerenciamento do banco de dados, restritas aos responsáveis.

Também são recomendadas a rotação periódica de credenciais, proteção das conexões, separação de usuários por função, revisão periódica dos privilégios e armazenamento seguro das senhas, evitando sua exposição em repositórios.

## 8. ACID e controle de concorrência
  
| Cenário | Ordem A/B | Resultado observado | Causa | Correção |
|---|---|---|---|---|
| Leitura suja | A inicia e altera um dado sem COMMIT; B tenta ler; A executa ROLLBACK. | Com READ UNCOMMITTED, B consegue ler o valor não confirmado. Com READ COMMITTED, não consegue. | Leitura de alterações ainda não confirmadas. | Utilizar READ COMMITTED ou nível de isolamento superior. |
| Não repetível | A lê um registro; B altera e confirma; A lê novamente. | Em READ COMMITTED, A pode encontrar um valor diferente. Em REPEATABLE READ, mantém a mesma visão da linha em leituras consistentes. | Outra transação confirmou uma alteração entre as leituras. | Utilizar REPEATABLE READ quando for necessário manter uma leitura consistente. |
| Fantasma | A consulta registros; B insere e confirma um registro que atende ao filtro; A consulta novamente. | Em READ COMMITTED, a segunda consulta pode retornar uma linha adicional. Em REPEATABLE READ, leituras consistentes mantêm o snapshot da transação. | Inserção concorrente de registros que atendem à condição da consulta. | Utilizar REPEATABLE READ ou bloqueios de intervalo quando necessário. |
| Atualização perdida | A e B leem o mesmo valor; ambas calculam novos valores; A atualiza e confirma; B atualiza usando o cálculo antigo. | A atualização de B sobrescreve o resultado de A. | Cálculo realizado na aplicação com dados desatualizados. | Usar UPDATE atômico, bloqueio com SELECT FOR UPDATE ou controle de versão. |
| Bloqueio | A executa SELECT FOR UPDATE; B tenta acessar a mesma linha para atualização; A confirma a transação. | B fica aguardando o bloqueio e prossegue após a liberação por A. | Uma transação mantém um bloqueio sobre a linha utilizada pela outra. | Finalizar transações rapidamente e utilizar bloqueios somente quando necessário. |
| Deadlock | A bloqueia o registro 1; B bloqueia o registro 2; A solicita o registro 2; B solicita o registro 1. | O SGBD identifica o deadlock, escolhe uma transação como vítima e desfaz sua execução. | Transações aguardam recursos bloqueados umas pelas outras. | Manter uma ordem consistente de aquisição dos bloqueios e tratar erros com ROLLBACK e nova tentativa. |


## 9. Índices, plano físico e funcionamento interno

### 9.1 Comparação dos planos de execução

A tabela `PEDIDO_MASSA`, com 100.000 registros sintéticos, permite comparar o plano de execução antes e depois da criação do índice composto `(cid, status, criado_em, id)`.

Antes do índice, o MySQL pode precisar realizar uma varredura completa da tabela para localizar os registros que atendem aos filtros. Depois da criação do índice, consultas compatíveis com suas colunas podem utilizar acesso por índice, reduzindo a quantidade de registros examinados.

A comparação deve considerar o tipo de acesso, as linhas estimadas e reais, a necessidade de ordenação e o tempo informado pelo `EXPLAIN ANALYZE`. Os resultados numéricos devem ser preenchidos conforme a execução, pois o ganho depende da consulta, dos dados e das condições do servidor.

### 9.2 Seletividade e organização dos índices

A seletividade representa a capacidade de um índice de reduzir a quantidade de registros encontrados. Índices com maior seletividade geralmente são mais úteis para localizar registros específicos.

A ordem das colunas é importante. No índice `(cid, status, criado_em, id)`, a busca pode aproveitar o prefixo à esquerda, começando por `cid`, depois utilizando `status` e, conforme a consulta, `criado_em` e `id`.

O índice não é adequado para todas as consultas. Uma consulta que filtre somente por `criado_em`, por exemplo, não aproveita diretamente o prefixo desse índice, pois a primeira coluna é `cid`.

### 9.3 Custo de escrita e armazenamento

Os índices ocupam espaço em disco e memória. Além disso, operações de INSERT, UPDATE e DELETE precisam manter as estruturas de índices atualizadas, aumentando o custo de escrita.

Por isso, criar índices desnecessários pode prejudicar o desempenho das operações de alteração. É importante criar índices de acordo com as consultas mais frequentes e avaliar seus benefícios em relação ao custo de armazenamento e manutenção.

### 9.4 Filtro direto por data e aplicação de função

A condição:

`WHERE criado_em >= '2026-06-01' AND criado_em < '2026-07-01'`

permite delimitar o período diretamente na coluna e pode aproveitar um índice adequado iniciado por `criado_em`.

Já aplicar uma função sobre a coluna, como `DATE(criado_em)`, pode impedir ou dificultar o uso eficiente de um índice convencional, pois o banco precisa avaliar a expressão para os registros.

O índice `(cid, status, criado_em, id)` não substitui um índice específico para data quando a consulta não utiliza as colunas anteriores do índice composto.

### 9.5 Consultas quentes e frias

Consultas quentes são executadas quando os dados e índices já podem estar carregados no buffer pool. Consultas frias procuram avaliar o acesso quando esses dados ainda não estão disponíveis na memória.

A comparação deve ser feita com várias execuções e registro dos tempos obtidos. Abrir outro cliente MySQL não limpa o buffer pool, pois ele pertence ao servidor. Portanto, não é correto afirmar que uma consulta foi executada com cache frio apenas por utilizar outro terminal.

### 9.6 EXPLAIN e EXPLAIN ANALYZE

O `EXPLAIN` apresenta o plano que o MySQL pretende utilizar, incluindo informações sobre acesso e estimativas de linhas.

O `EXPLAIN ANALYZE` executa a consulta e apresenta informações reais de execução, como linhas processadas e tempo. Assim, permite comparar estimativas com resultados observados.

Os contadores globais do servidor podem incluir operações realizadas por outras sessões, por isso devem ser interpretados com cuidado.

### 9.7 Redo, Undo, WAL e Buffer Pool

Durante uma transação, o InnoDB modifica páginas de dados e índices no buffer pool. As informações necessárias para recuperação são registradas nos logs. Conforme a política de commit, o log necessário é sincronizado antes da confirmação da transação. As páginas modificadas podem ser gravadas no disco posteriormente.

- **Redo:** registra informações que permitem refazer alterações durante a recuperação.
- **Undo:** permite desfazer alterações e manter versões anteriores dos registros, sendo utilizado pelo MVCC.
- **Buffer Pool:** área de memória que armazena páginas de dados e índices. Algumas páginas podem estar modificadas e ainda não ter sido gravadas no disco.
- **Binlog:** registra eventos utilizados em replicação e recuperação até um ponto no tempo. É diferente do redo log, que atua na recuperação física do mecanismo.
- **Checkpoint:** representa o avanço da gravação das páginas modificadas e ajuda a limitar o trabalho necessário durante a recuperação.

O WAL (Write-Ahead Logging) determina que as informações de log necessárias sejam persistidas antes da gravação da página correspondente. Isso não significa que todas as páginas alteradas precisem ser gravadas no disco a cada COMMIT.

### 9.8 Shadow Paging e recuperação

Shadow Paging é uma estratégia alternativa de recuperação que preserva páginas originais e grava alterações em novas páginas. Após a conclusão da transação, uma referência é atualizada para apontar para a nova estrutura.

Essa técnica é apresentada como alternativa conceitual e não deve ser atribuída ao funcionamento padrão do InnoDB, que utiliza logs de redo e undo.

Uma reinicialização limpa do contêiner não comprova a recuperação após uma falha inesperada de energia. Portanto, a recuperação de falhas não deve ser considerada validada apenas porque o MySQL foi reiniciado.

---

## 10. Backup, recuperação e continuidade

### 10.1 Comparação entre as bases

O backup realizado pelo script contempla a base original `loja_cerrado`. A restauração é feita em uma nova base, sem apagar a origem.

A conferência deve comparar a quantidade de registros e os dados de cada tabela nas duas bases, utilizando as chaves primárias para verificar se as linhas correspondem.

Na carga original, os valores esperados são:

- Clientes: 5 registros.
- Itens: 9 registros.
- Soma geral de `SUM(qtd*preco)`: R$ 4.220,00, considerando todos os estados dos pedidos.

Esse valor não deve ser confundido com o faturamento dos pedidos concluídos, que corresponde a R$ 2.420,00.

O checksum do arquivo de backup permite verificar sua integridade, mas não comprova sozinho que todos os dados foram restaurados corretamente. Para isso, é necessário comparar as tabelas e seus registros.

### 10.2 Teste de restauração de backup antigo

O procedimento consiste em realizar um backup da origem e guardar o arquivo gerado. Em seguida, é inserido um registro de teste na base original, utilizando uma transação confirmada com COMMIT.

Depois, o backup anterior é restaurado em uma nova base. Como o arquivo foi gerado antes da inserção, o registro de teste não deve aparecer na cópia restaurada.

Por fim, o registro de teste é removido da origem de forma controlada, preservando os dados originais.

Esse experimento demonstra que a restauração recupera o estado existente no momento em que o backup foi produzido, e não alterações posteriores.

### 10.3 RPO e RTO

Para o laboratório, podem ser definidas as seguintes metas:

- **RPO de 24 horas:** tolerar a perda de até 24 horas de alterações, considerando a realização de um backup diário.
- **RTO de 1 hora:** estabelecer como meta recuperar e disponibilizar o banco em até uma hora após a identificação da falha.

O RPO representa a quantidade máxima de dados que se aceita perder, medida em tempo. O RTO representa o prazo desejado para recuperar o serviço.

O tempo apresentado pelos comandos SQL não representa necessariamente o RTO completo, pois a recuperação também envolve detecção da falha, preparação do ambiente, validação dos dados e retorno da aplicação.

### 10.4 Proteção e retenção dos backups

Os backups devem ser armazenados fora do ambiente de origem, preferencialmente em armazenamento externo ou isolado. Manter os arquivos apenas na pasta `backups/` do mesmo Codespace não protege contra a perda completa desse ambiente.

Também são recomendadas as seguintes medidas:

- Restringir o acesso aos arquivos de backup.
- Utilizar criptografia durante o armazenamento e a transferência.
- Definir uma política de retenção com backups diários, semanais e mensais.
- Realizar testes periódicos de restauração.
- Manter cópias em ambientes separados para reduzir o risco de perda simultânea.

### 10.5 Recuperação point-in-time (PITR)

A recuperação point-in-time permite restaurar o banco para um momento específico, utilizando um backup completo consistente e a sequência de binlogs gerados posteriormente.

O procedimento exige:

1. Criar e armazenar um backup base consistente.
2. Preservar os binlogs produzidos após esse backup.
3. Registrar a posição ou GTID correspondente ao backup.
4. Restaurar o backup base.
5. Reaplicar os eventos dos binlogs até o momento desejado.

É necessário manter os arquivos de log pelo período adequado para permitir a recuperação. O dump fornecido, sozinho, não configura recuperação point-in-time, pois não garante a disponibilidade e a sequência necessária dos binlogs.

### 10.6 Backup e restauração da nf3_lab

Caso seja necessário preservar os experimentos, a base `nf3_lab` também deve ser incluída no procedimento de backup e restauração.

Entretanto, não basta renomear o esquema no dump e presumir que a cópia funcionará de forma independente. A view existente em `nf3_lab` consulta dados da base `loja_cerrado` e possui um definidor, criando dependências entre os esquemas.

Devem ser verificadas e tratadas as seguintes dependências:

- Views e suas referências a tabelas de outros esquemas.
- Definidores e permissões utilizados pelas views.
- Rotinas e procedimentos armazenados.
- Triggers e tabelas relacionadas.
- Contas de usuários e privilégios concedidos.
- Referências entre as bases e objetos que dependem de nomes específicos.

Também é necessário exportar e recriar as contas e os GRANTs necessários, pois um dump de dados não substitui a exportação das permissões.

O parâmetro `--single-transaction` permite obter um snapshot consistente para tabelas transacionais, como InnoDB, sob as condições apropriadas. Durante o dump, deve-se evitar DDL concorrente para não comprometer a consistência. Por fim, a restauração precisa ser testada para verificar se os dados, objetos e permissões foram recuperados corretamente.
## 11. Redis

O Redis é um sistema de armazenamento de dados que trabalha principalmente com estruturas em memória.

Ele é bastante utilizado para cache, sessões e armazenamento rápido de informações.

Uma vantagem é a velocidade de acesso. Porém, sua utilização depende da necessidade do sistema e da configuração de persistência dos dados.

---

## ## 12. Projeto físico e administração integrada

### 12.1 Esquema lógico, dependências e integridade

O modelo da loja organiza os dados de clientes, pedidos, produtos e itens dos pedidos. Um cliente pode realizar vários pedidos, e um pedido pode conter vários produtos. A relação entre PEDIDO e PRODUTO é representada pela tabela ITEM.

A especialização de CLIENTE em pessoa física e pessoa jurídica exige uma regra de totalidade e disjunção: cada cliente deve pertencer a exatamente um subtipo. As chaves estrangeiras garantem que o registro do subtipo corresponda a um cliente existente, mas não garantem sozinhas que todo cliente pertença a um subtipo e que não pertença aos dois simultaneamente.

Outras regras de negócio, como impedir a finalização de pedidos sem itens, também precisam de validação transacional, pois não são garantidas apenas pelas chaves estrangeiras.

### 12.2 Tipos, integridade e índices

Os tipos de dados devem respeitar a natureza das informações: identificadores inteiros, valores monetários com precisão decimal, datas em tipos temporais e textos em tipos adequados ao tamanho dos dados.

O charset e a collation devem ser mantidos de forma consistente entre as tabelas, garantindo armazenamento correto de caracteres e comparação adequada de textos.

A integridade é garantida por chaves primárias, chaves estrangeiras, restrições UNIQUE, NOT NULL e CHECK quando aplicáveis. Regras que envolvem várias tabelas ou dependem de concorrência exigem validação adicional por transações ou triggers.

A estratégia de índices deve priorizar colunas utilizadas frequentemente em filtros, relacionamentos e ordenações. O índice composto `(cid, status, criado_em, id)` foi utilizado no experimento com PEDIDO_MASSA. Sua eficiência depende da consulta respeitar o prefixo à esquerda. Índices adicionais devem ser criados somente quando os planos de execução justificarem seu custo de armazenamento e manutenção.

### 12.3 Consultas e planos físicos

As consultas mais relevantes envolvem a associação entre CLIENTE, PEDIDO, ITEM e PRODUTO, além de filtros por status, agrupamentos, agregações e subconsultas.

Os JOINs permitem relacionar os dados das tabelas; GROUP BY e HAVING são utilizados em consultas de agregação; EXISTS e NOT EXISTS verificam a existência ou ausência de registros relacionados.

A escolha de índices deve ser justificada pelos planos de execução. O EXPLAIN apresenta o plano estimado, enquanto o EXPLAIN ANALYZE executa a consulta e permite observar linhas e tempos reais. A comparação antes e depois do índice deve utilizar os valores efetivamente registrados, sem presumir percentuais de ganho.

### 12.4 Permissões e interfaces de acesso

A administração deve seguir o princípio do menor privilégio. Usuários de consulta recebem somente permissões de leitura sobre as tabelas e views necessárias. Operações de estoque e pedidos devem receber permissões específicas, enquanto tarefas administrativas ficam restritas a contas autorizadas.

A view de vendas concluídas permite disponibilizar informações selecionadas sem expor diretamente dados pessoais desnecessários. O uso de SQL SECURITY DEFINER exige atenção às permissões do definidor e ao acesso concedido aos usuários.

As aplicações devem acessar o banco por meio de drivers utilizando consultas parametrizadas. Isso reduz o risco de injeção SQL e separa os dados fornecidos pelo usuário da instrução SQL.

### 12.5 Concorrência, falhas e recuperação

Operações que modificam saldo, estoque ou pedidos devem ser executadas em transações. A aplicação deve verificar se a atualização foi realizada, confirmar a operação com COMMIT e executar ROLLBACK em caso de falha.

Para evitar atualizações perdidas, podem ser utilizados UPDATEs condicionais e bloqueios com SELECT FOR UPDATE. A ordem de aquisição dos bloqueios deve ser consistente para reduzir deadlocks. Erros de concorrência devem ser tratados pela aplicação, com rollback e eventual nova tentativa.

Backups devem ser armazenados fora do ambiente de execução, protegidos por controle de acesso e criptografia. A recuperação deve incluir comparação de registros, validação dos objetos e teste de funcionamento da aplicação. Para recuperação point-in-time, é necessário preservar os binlogs e a posição ou GTID correspondente ao backup.

### 12.6 Desafio integrador: finalização de pedido com ao menos um item

A finalização deve ocorrer em uma única transação. Primeiro, a aplicação bloqueia o registro do pedido com SELECT FOR UPDATE. Em seguida, verifica a existência de itens. Se houver pelo menos um, atualiza o status para `CONCLUIDO` e confirma a transação. Caso contrário, desfaz a operação.

Exemplo de sequência SQL, com a decisão condicional realizada pela aplicação:

```sql
START TRANSACTION;

-- 1. Bloqueia o pedido.
SELECT pid
FROM loja_cerrado.PEDIDO
WHERE pid = ?
FOR UPDATE;

-- 2. Verifica a quantidade de itens.
SELECT COUNT(*) AS total_itens
FROM loja_cerrado.ITEM
WHERE pid = ?;

-- 3. Se total_itens > 0, a aplicação executa:
UPDATE loja_cerrado.PEDIDO
SET status = 'CONCLUIDO'
WHERE pid = ?;

-- 4. Se a atualização for válida:
COMMIT;

-- Se o pedido não existir, não tiver itens
-- ou ocorrer uma falha:
ROLLBACK;
```

O valor `CONCLUIDO` mantém o domínio de status utilizado nas consultas anteriores, sem introduzir um estado incompatível.

Para impedir que outra sessão remova os itens durante a validação, todas as operações que inserem ou removem itens devem seguir o mesmo protocolo: primeiro bloquear o registro correspondente em PEDIDO com SELECT FOR UPDATE e somente depois alterar ITEM.

Exemplo de remoção coordenada:

```sql
START TRANSACTION;

SELECT pid
FROM loja_cerrado.PEDIDO
WHERE pid = ?
FOR UPDATE;

DELETE FROM loja_cerrado.ITEM
WHERE pid = ? AND rid = ?;

COMMIT;
```

Assim, a finalização e a remoção dos itens não conseguem avançar simultaneamente para o mesmo pedido: uma operação aguarda a liberação do bloqueio da outra. A ordem de acesso é sempre PEDIDO primeiro e ITEM depois.

Essa garantia depende de todas as interfaces de escrita respeitarem o protocolo. Uma aplicação que remova itens sem bloquear previamente o pedido pode comprometer a regra. Por isso, o acesso de escrita deve ser centralizado em procedimentos ou rotinas que imponham essa ordem.

## 13. Autoria e conclusão

A atividade permitiu colocar em prática conceitos importantes de banco de dados, como modelagem, normalização, consultas SQL, integridade, transações e administração.

Também ajudou a entender melhor como funciona a utilização de um banco de dados em um ambiente de desenvolvimento com Docker, Python e MySQL.

Durante o desenvolvimento, foram realizadas consultas e testes para verificar o comportamento das restrições do banco e compreender como elas ajudam a manter os dados organizados e consistentes.

O trabalho foi desenvolvido pelos integrantes identificados no início deste relatório, com apoio das orientações e materiais disponibilizados na disciplina.

**Observação:** os resultados e as evidências devem corresponder às atividades realmente executadas. As partes que ainda não foram testadas precisam ser completadas antes da entrega.
