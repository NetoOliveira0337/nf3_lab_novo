
# Relatório NF3

**Equipe e contribuições:** Nelson Rubens

**Data:** 04/12/2026  
**Versão MySQL:** 8.4.13  
**Commit:** `b77597d`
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
### 2.1 – Esquema lógico, cardinalidades e participação

```text
CLIENTE
PK: cid
   |
   | 1 : 0..N
   |
PEDIDO
PK: pid
FK: cid
   |
   | 1 : 0..N
   |
ITEM
PK: pid, rid
FK: pid, rid
qtd, preco
   |
   | N : 1
   |
PRODUTO
PK: rid


CLIENTE 1 : 0..N ENDERECO_ENTREGA
                         PK: cid, seq
                         FK: cid


             CLIENTE
                |
          ______|______
         |             |
     CLIENTE_PF     CLIENTE_PJ
      PK/FK: cid    PK/FK: cid
```

O relacionamento entre CLIENTE e PEDIDO é 1:N, pois um cliente pode não ter pedidos ou possuir vários, enquanto cada pedido pertence a um único cliente. PEDIDO e PRODUTO possuem relacionamento N:N, representado pela tabela ITEM. Cada item pertence a um pedido e referencia um produto.

A tabela ENDERECO_ENTREGA utiliza uma chave composta `(cid, seq)`, pois a sequência identifica o endereço dentro de cada cliente. Já CLIENTE_PF e CLIENTE_PJ utilizam a chave do supertipo CLIENTE como PK e FK.

### 2.2 – Totalidade, disjunção e concorrência

As chaves estrangeiras garantem que os registros de CLIENTE_PF e CLIENTE_PJ estejam associados a um cliente existente, mas não garantem que todo cliente pertença a um subtipo nem impedem que ele esteja nos dois ao mesmo tempo.

Para controlar essas regras, pode-se utilizar uma transação com `SELECT ... FOR UPDATE` para bloquear o registro do cliente, verificar se já existe um subtipo cadastrado e permitir somente a inclusão correta. Ao final, a operação é confirmada com `COMMIT` ou desfeita com `ROLLBACK`.

Esse bloqueio também ajuda a evitar conflitos entre duas sessões simultâneas, desde que todas as operações de cadastro e alteração dos subtipos sigam o mesmo procedimento.

### 2.3 – Validação de pedido concluído

A chave estrangeira entre ITEM e PEDIDO garante que o pedido exista, mas não garante que ele tenha pelo menos um item. Por isso, antes de alterar o status para `CONCLUIDO`, o sistema deve verificar se existe pelo menos um registro correspondente na tabela ITEM.

Essa verificação deve acontecer dentro de uma transação, com o pedido bloqueado durante a validação, evitando que outra sessão altere os dados ao mesmo tempo.

---

## 3. Normalização

A normalização é um processo utilizado para organizar as tabelas de um banco de dados, reduzindo repetições e evitando problemas durante inserções, atualizações e exclusões de informações.

Durante a modelagem do banco, foram consideradas as três primeiras formas normais.

### 3.1 – Primeira Forma Normal (1FN)

Uma tabela está na 1FN quando cada campo possui apenas um valor, sem listas ou conjuntos de informações dentro da mesma coluna.

Por exemplo, em vez de armazenar vários produtos em uma única coluna de um pedido, cada produto deve ocupar seu próprio registro na tabela `ITEM`.

Assim, cada linha representa um item individual do pedido.

### 3.2 – Segunda Forma Normal (2FN)

A 2FN exige que a tabela esteja na 1FN e que todos os atributos que não fazem parte da chave dependam da chave primária completa.

Essa regra é importante principalmente em tabelas que possuem chave primária composta.

No laboratório, a tabela `ITEM` utiliza uma chave composta por `pid` e `rid`, identificando o pedido e o produto. A quantidade e o preço do item estão relacionados à combinação dessas duas informações.

### 3.3 – Terceira Forma Normal (3FN)

A 3FN exige que a tabela esteja na 2FN e evita dependências transitivas entre atributos que não são chaves.

Um exemplo é separar os dados específicos de pessoas físicas e jurídicas nas tabelas `CLIENTE_PF` e `CLIENTE_PJ`, mantendo os dados comuns na tabela `CLIENTE`.

Dessa forma, cada tabela armazena informações relacionadas à sua própria finalidade, evitando repetições desnecessárias.

### 3.4 – Importância da normalização

A normalização ajuda a evitar problemas como:

- Repetição desnecessária de informações.
- Dificuldade para atualizar dados.
- Inconsistência entre registros.
- Problemas ao inserir ou excluir informações.

Durante a atividade, foi possível perceber que a organização das tabelas facilita a manutenção do banco e o relacionamento entre os registros.

Mesmo assim, a normalização precisa ser aplicada de acordo com as necessidades do sistema, considerando também o desempenho das consultas.
---

## 4. DDL, DML, filtros e ordenação

As consultas SQL foram utilizadas para buscar informações, relacionar tabelas e analisar os dados cadastrados.

### 4.1 –Comparação entre AND e OR

O operador AND retorna apenas os registros que atendem simultaneamente a todas as condições estabelecidas. Já o operador OR retorna os registros que atendem a pelo menos uma das condições.

Na consulta preco > 500 AND saldo > 0, somente o produto Monitor é retornado, pois possui preço acima de 500 e saldo disponível. Ao utilizar OR, outras linhas são incluídas, como produtos que possuem preço acima de 500, mas não possuem estoque, ou produtos com estoque disponível, mesmo com preço inferior a 500.

Com AND:

```sql
SELECT *
FROM ESTOQUE
WHERE preco > 500 AND saldo > 0;
```
Com OR:

```sql
SELECT *
FROM ESTOQUE
WHERE preco > 500 OR saldo > 0;
```

### 4.2 – UPDATE, SELECT e ROW_COUNT()


Primeiro, utilizei um SELECT para verificar quais produtos atendiam à condição `preco > 500 AND saldo > 0`. Apenas o Monitor apareceu no resultado.

```sql
SELECT *
FROM ESTOQUE
WHERE preco > 500 AND saldo > 0;
```

Em seguida, executei o UPDATE para aumentar o preço em 10% dos produtos que atendiam à condição.

```sql
UPDATE ESTOQUE
SET preco = preco * 1.10
WHERE preco > 500 AND saldo > 0;

SELECT ROW_COUNT() AS registros_alterados;
```

O resultado de `ROW_COUNT()` foi **1**, confirmando que um registro foi alterado.

Por fim, consultei novamente o Monitor:

```sql
SELECT *
FROM ESTOQUE
WHERE rid = 40;
```

O resultado mostrou que o preço passou de R$ 900,00 para R$ 990,00, enquanto o saldo permaneceu em 5 unidades.

Com isso, confirmei que a atualização foi realizada corretamente e que somente o produto que atendia aos critérios foi alterado.


### 4.3 – Diferença entre DELETE, TRUNCATE e DROP

DELETE: remove registros específicos de uma tabela, permitindo utilizar WHERE.

TRUNCATE: remove todos os registros da tabela, mantendo sua estrutura, sem permitir WHERE.

DROP: remove completamente a tabela, incluindo seus registros e sua estrutura.

Exemplos:
```sql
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

```sql
SELECT *
FROM CLIENTE
ORDER BY cidade, cid
LIMIT 10 OFFSET 0;
```
```sql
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

### 5.1 – Total zero para clientes sem pedidos concluídos

**Comando utilizado:**

```sql
SELECT
    c.cid,
    c.nome,
    COALESCE(SUM(i.qtd * i.preco), 0) AS total_concluido
FROM CLIENTE c
LEFT JOIN PEDIDO p
    ON p.cid = c.cid
    AND p.status = 'CONCLUIDO'
LEFT JOIN ITEM i
    ON i.pid = p.pid
GROUP BY c.cid, c.nome
ORDER BY c.cid;
```

Utilizei LEFT JOIN para manter todos os clientes na consulta, mesmo aqueles que não possuem pedidos concluídos. A função COALESCE substitui valores nulos por zero.

O resultado apresentou os seguintes resultados:

- Ana: R$ 310,00
- Bruno: R$ 980,00
- Carla: R$ 1.130,00
- Diego: R$ 0,00
- Eva: R$ 0,00

Dessa forma, todos os clientes aparecem no resultado, inclusive aqueles que não possuem pedidos concluídos.

### 5.2 – Produtos nunca vendidos em pedidos concluídos e produtos nunca presentes em ITEM

**Primeira consulta – Produtos que nunca apareceram em pedidos concluídos:**

```sql
SELECT
    pr.rid,
    pr.descricao
FROM PRODUTO pr
WHERE NOT EXISTS (
    SELECT 1
    FROM ITEM i
    INNER JOIN PEDIDO p ON p.pid = i.pid
    WHERE i.rid = pr.rid
      AND p.status = 'CONCLUIDO'
);
```

**Resultado:** Cadeira e Mesa.

**Segunda consulta – Produtos que nunca apareceram em nenhum pedido:**

```sql
SELECT
    pr.rid,
    pr.descricao
FROM PRODUTO pr
WHERE NOT EXISTS (
    SELECT 1
    FROM ITEM i
    WHERE i.rid = pr.rid
);
```

**Resultado:** Mesa.

A diferença é que a primeira consulta considera apenas pedidos concluídos, enquanto a segunda verifica todos os registros da tabela ITEM, independentemente do status do pedido. A Cadeira já apareceu em algum pedido, mas não em um pedido concluído. Já a Mesa nunca foi incluída em nenhum pedido.

As duas consultas utilizam NOT EXISTS para verificar a ausência de registros relacionados.

### 5.3 – Comparação entre EXISTS, IN e NOT IN

**Consulta utilizando EXISTS:**

```sql
SELECT
    c.cid,
    c.nome
FROM CLIENTE c
WHERE EXISTS (
    SELECT 1
    FROM PEDIDO p
    WHERE p.cid = c.cid
);
```

**Consulta utilizando IN:**

```sql
SELECT
    cid,
    nome
FROM CLIENTE
WHERE cid IN (
    SELECT cid
    FROM PEDIDO
);
```

As duas consultas retornaram os mesmos quatro clientes: Ana, Bruno, Carla e Diego. O EXISTS verifica se existe um registro relacionado, enquanto o IN verifica se o identificador está presente na lista retornada pela subconsulta.

**Consulta utilizando NOT EXISTS:**

```sql
SELECT
    c.cid,
    c.nome
FROM CLIENTE c
WHERE NOT EXISTS (
    SELECT 1
    FROM PEDIDO p
    WHERE p.cid = c.cid
);
```

**Resultado:** Eva.

O NOT EXISTS encontra clientes que não possuem pedidos. Já o NOT IN exige cuidado quando a subconsulta pode retornar valores NULL, pois isso pode fazer a comparação resultar em desconhecido e impedir que os registros esperados sejam retornados. Por isso, NOT EXISTS costuma ser uma alternativa mais segura nesse caso.

### 5.4. Comparação entre WHERE e HAVING

O WHERE filtra os registros antes do agrupamento realizado pelo GROUP BY. Já o HAVING filtra os grupos depois da aplicação das funções de agregação.

Consulta utilizando WHERE:

```sql
SELECT status, COUNT(*) AS quantidade
FROM PEDIDO
WHERE status = 'CONCLUIDO'
GROUP BY status;
```

Consulta utilizando HAVING:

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
###
SELECT AVG(total_pedido) AS ticket_medio
FROM (
    SELECT p.pid,
           SUM(i.qtd * i.preco) AS total_pedido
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

Na álgebra relacional, utilizei algumas operações para representar duas consultas feitas no banco.

**Consulta 1 – Clientes de Catalão:**

\[
\pi_{nome}(\sigma_{cidade='Catalão'}(CLIENTE))
\]

Essa expressão seleciona os clientes que moram em Catalão e mostra somente seus nomes.

**Resultado esperado:** Ana, Carla e Eva.

**Consulta 2 – Clientes sem pedidos:**

\[
\pi_{cid,nome}(CLIENTE)
-
\pi_{cid,nome}(CLIENTE \bowtie_{CLIENTE.cid=PEDIDO.cid} PEDIDO)
\]

Nessa consulta, primeiro faço a junção entre CLIENTE e PEDIDO para identificar quem já realizou algum pedido. Depois, utilizo a diferença para encontrar os clientes que não aparecem nessa junção.

**Resultado:** Eva.

Também observei que a álgebra relacional trabalha com conjuntos e não repete resultados. No SQL, isso pode acontecer, sendo necessário utilizar DISTINCT quando queremos eliminar duplicatas.

## 6. Recursos complementares e SQL na aplicação

### 6.1 – Recursos complementares de SQL

Executei o arquivo 04_complementos.sql e observei diferentes recursos do SQL.

O script utilizou CTE e funções de janela para organizar e classificar os pedidos. Também utilizou CASE para classificar os pedidos de acordo com suas condições e COALESCE para substituir valores nulos por outros valores.

Além disso, foram utilizadas as operações UNION e UNION ALL. A diferença observada é que UNION elimina resultados repetidos, enquanto UNION ALL mantém as repetições.

No arquivo 04_complementos.sql, foram utilizados alguns recursos adicionais do SQL:

- **CTE:** permite organizar uma consulta em etapas, facilitando a leitura.
- **Funções de janela:** permitem calcular informações, como a posição de cada pedido, sem juntar os registros em uma única linha.
- **GROUP BY:** agrupa registros para realizar cálculos, como contagens e somas.
- **CASE:** permite criar condições e retornar resultados diferentes conforme cada situação.
- **COALESCE:** substitui valores NULL por outro valor definido na consulta.
- **UNION:** combina resultados de consultas e remove registros duplicados.
- **UNION ALL:** combina os resultados mantendo possíveis duplicações.

Durante a atividade, observei que o GROUP BY reduz os resultados agrupando registros, enquanto as funções de janela mantêm as linhas originais e acrescentam os cálculos em cada uma delas.


### 6.2 – Consulta SQL utilizando Python

Executei o script sql_python.py utilizando o filtro de cidade Catalao. O resultado retornou três clientes: Ana, Carla e Eva.

**Comando utilizado:**

```bash
python scripts/sql_python.py --cidade Catalao
```

A consulta funcionou corretamente e mostrou que o Python conseguiu se conectar ao MySQL e buscar os dados utilizando o filtro informado.

### 6.3 – Teste de SQL Injection

Executei o script tentando inserir um comando SQL no filtro de cidade:

```bash
python scripts/sql_python.py --cidade "' OR 1=1 -- "
```

O programa não retornou nenhum cliente. Isso aconteceu porque o texto foi tratado como um valor comum de pesquisa, e não como um comando SQL. Com isso, o teste mostrou que a consulta utiliza parâmetros, ajudando a proteger o sistema contra SQL Injection.


### 6.4 – Filtro e paginação utilizando Python

Modifiquei o script sql_python.py para permitir filtrar os clientes por cidade, escolher a quantidade de registros por página e selecionar a coluna de ordenação.

Realizei os seguintes testes:

**Primeira página:**
```bash
python scripts/sql_python.py --limite 2 --pagina 1
```
Retornou Ana e Bruno.

**Segunda página:**
```bash
python scripts/sql_python.py --limite 2 --pagina 2
```
Retornou Carla e Diego.

**Filtro por cidade:**
```bash
python scripts/sql_python.py --cidade Catalao --limite 2 --pagina 1
```
Retornou Ana e Carla.

Os testes funcionaram corretamente. Também utilizei uma lista de colunas permitidas para a ordenação, evitando que o nome da coluna seja recebido livremente na consulta SQL.


### 6.5 – Procedimento armazenado (Stored Procedure)

Criei a procedure listar_saldo, que recebe um valor mínimo e consulta os produtos da tabela ESTOQUE que possuem saldo igual ou maior que esse valor.

Para testar, utilizei:

```sql
CALL listar_saldo(5);
```

O resultado apresentou três produtos: Teclado, Mouse e Monitor.

A procedure fica armazenada no banco de dados e pode ser chamada sempre que necessário. Diferentemente dela, uma consulta enviada pelo Python é executada por meio do driver de conexão.

O comando DELIMITER é utilizado para alterar temporariamente o delimitador no cliente MySQL, permitindo criar procedimentos com vários comandos internos.


## 7. Views, triggers e privilégios

### 7.1 – Testes com COMMIT e ROLLBACK

Realizei dois testes para verificar o funcionamento das transações e do trigger de auditoria.

No primeiro teste, alterei o saldo do produto rid = 10 para 12 e executei COMMIT. A alteração foi confirmada e registrada na tabela AUDITORIA_ESTOQUE.

No segundo teste, tentei alterar o saldo para 15, mas executei ROLLBACK. Após consultar as tabelas, confirmei que o saldo continuou em 12 e que não foi criado um novo registro de auditoria.

Isso demonstrou que a atualização e o registro feito pelo trigger participam da mesma transação. Por isso, quando a alteração é desfeita, o registro de auditoria também é desfeito.

### 7.2 – CHECK, trigger e validação da aplicação

O CHECK é utilizado para definir regras diretamente na tabela, como impedir que o saldo seja negativo.

O trigger executa ações automaticamente quando ocorre um evento no banco, como registrar alterações no estoque.

Já a validação da aplicação verifica os dados antes de enviá-los ao banco de dados, ajudando a evitar erros de preenchimento.

Cada recurso tem sua função. Para regras simples, como impedir valores negativos, o CHECK costuma ser suficiente, sem necessidade de criar um trigger.

### 7.3 – Testes de privilégios e acesso restrito

Realizei testes utilizando a conta `leitor_nf3`, que possui permissões limitadas.

Primeiro, consegui consultar a tabela `PRODUTO` e a view `V_VENDAS_CONCLUIDAS`. Porém, ao tentar consultar os CPFs da tabela `CLIENTE_PF`, o MySQL retornou o erro 1142, informando que o usuário não tinha permissão.

Depois, consultei os privilégios com `SHOW GRANTS` e verifiquei que a conta possuía acesso somente à tabela de produtos e à view de vendas.

Também utilizei `REVOKE` para retirar temporariamente o acesso à view. Ao tentar consultá-la novamente, recebi outro erro 1142. Em seguida, utilizei `GRANT` para devolver a permissão e confirmei que o acesso havia sido restaurado.

Esses testes mostraram a importância de conceder a cada usuário somente as permissões necessárias para suas atividades.

### 7.4 – Privilégios mínimos e segurança

Os privilégios devem ser definidos de acordo com a função de cada usuário:

- **Relatório:** permissão de leitura (`SELECT`) somente nas tabelas e views necessárias.
- **Operação de estoque:** permissões de consulta e alteração (`SELECT`, `INSERT` e `UPDATE`) nas tabelas relacionadas ao estoque.
- **Administração:** permissões administrativas para gerenciar tabelas, usuários e configurações do banco.

A cláusula `SQL SECURITY DEFINER` faz com que a view utilize as permissões de quem a criou. Já `SQL SECURITY INVOKER` utiliza as permissões do próprio usuário que consulta a view.

Em um ambiente de produção, o ideal é utilizar uma conta dedicada com poucos privilégios, em vez de utilizar o usuário `root`.

Também é importante trocar as credenciais periodicamente, proteger a conexão com o banco, evitar compartilhar senhas e revisar as permissões dos usuários regularmente.

## 8. Transações e concorrência

### 8.1. Testes de transações

Foram realizados testes de transações utilizando comandos START TRANSACTION, COMMIT e ROLLBACK. Também foi executado o script `reservar.py`, que verifica o estoque, atualiza o saldo e registra a reserva. Caso ocorra algum erro, a operação é desfeita.

### 8.2. Reserva utilizando Python

O script `reservar.py` foi executado com os parâmetros 10 e 1. O resultado foi uma reserva confirmada. O programa verifica se existe estoque disponível, realiza a atualização e registra a reserva no banco de dados.

### 8.3. Testes de concorrência

Os testes foram realizados utilizando duas sessões MySQL abertas no mesmo Codespace, permitindo observar o comportamento das transações simultâneas.

**Leitura suja (Dirty Read):**

Com o nível READ UNCOMMITTED, o Terminal B conseguiu visualizar o saldo 99 antes da confirmação da transação do Terminal A. Depois que foi executado ROLLBACK, o saldo voltou para 10.

Ao repetir o teste com READ COMMITTED, o Terminal B não conseguiu visualizar a alteração ainda não confirmada, mostrando o saldo 10.

**Leitura não repetível (Non-repeatable Read):**

Com READ COMMITTED, a primeira consulta retornou saldo 10 e a segunda retornou 15, depois que o Terminal B confirmou a alteração.

Com REPEATABLE READ, a primeira e a segunda consulta retornaram 15, mesmo após outra sessão alterar o saldo para 20.

**Leitura fantasma (Phantom Read):**

Com READ COMMITTED, a primeira consulta encontrou dois registros com preço acima de 500. Depois que o Terminal B inseriu o produto Extra, a segunda consulta encontrou três registros.

Com REPEATABLE READ, a consulta continuou retornando apenas os dois registros da primeira leitura, mesmo após a inserção confirmada pelo Terminal B.

**Atualização perdida (Lost Update):**

As duas sessões leram o saldo inicial 10 e realizaram atualizações baseadas nesse mesmo valor. O resultado final foi 9, quando deveria ser 8.

Depois, foi realizado outro teste utilizando `saldo = saldo - 1` diretamente no SQL. Dessa vez, as duas operações foram aplicadas corretamente e o saldo final ficou em 8.

**Bloqueio (Lock):**

Foi utilizado SELECT ... FOR UPDATE no Terminal A para bloquear a linha do estoque. O Terminal B tentou atualizar o mesmo registro e ficou aguardando.

Depois que o Terminal A realizou COMMIT, o Terminal B conseguiu executar a atualização. O ROW_COUNT() retornou 1, confirmando que uma linha foi alterada.

**Deadlock (Impasse):**

Foi realizado um teste em que cada terminal bloqueou um registro diferente do estoque e depois tentou acessar o registro bloqueado pela outra sessão.

O MySQL identificou o impasse e retornou o erro 1213 no Terminal B. A consulta SHOW ENGINE INNODB STATUS confirmou o ocorrido e mostrou que a transação 2 foi escolhida como vítima.

Para evitar esse problema, é recomendado acessar os registros sempre na mesma ordem e manter as transações curtas.

### 8.4. Tabela de resultados

| Experimento | Ordem A/B | Resultado observado | Causa | Correção |
|---|---|---|---|---|
| Leitura suja | A alterou o saldo para 99 sem confirmar. B leu esse valor. Depois A executou ROLLBACK. | B conseguiu visualizar um valor que depois foi desfeito. | O nível READ UNCOMMITTED permite ler dados ainda não confirmados. | Utilizar READ COMMITTED ou um nível de isolamento superior. |
| Leitura não repetível | A leu o saldo 10. B alterou para 15 e confirmou. A realizou outra leitura. | A encontrou 10 na primeira leitura e 15 na segunda. | Outra transação confirmou uma alteração entre as duas leituras. | Utilizar REPEATABLE READ ou bloqueios quando necessário. |
| Leitura fantasma | A consultou os registros. B inseriu um novo registro que atendia ao filtro e confirmou. A consultou novamente. | Em READ COMMITTED, A encontrou um registro adicional. Em REPEATABLE READ, a consulta manteve o resultado anterior. | Uma transação inseriu registros que passaram a atender à condição da consulta. | Utilizar REPEATABLE READ ou SERIALIZABLE, conforme a necessidade. |
| Atualização perdida | A e B leram o saldo 10. As duas calcularam 9 e realizaram a atualização. | O saldo terminou em 9, embora duas atualizações fossem esperadas. | As transações utilizaram o mesmo valor antigo para calcular a atualização. | Utilizar atualização atômica, como `saldo = saldo - 1`, com validação do saldo. |
| Bloqueio de linha | A bloqueou um registro com SELECT FOR UPDATE. B tentou atualizar o mesmo registro. | B ficou aguardando até A liberar o bloqueio. Depois conseguiu realizar a atualização. | A primeira transação manteve um bloqueio exclusivo sobre o registro. | Manter transações curtas e utilizar bloqueios de forma planejada. |
| Deadlock | A bloqueou o registro 10 e tentou acessar o 20. B bloqueou o 20 e tentou acessar o 10. | O MySQL identificou o deadlock e cancelou uma das transações. | Cada transação aguardava um bloqueio mantido pela outra. | Acessar registros sempre na mesma ordem e repetir a transação cancelada quando necessário. |



### 8.5. Starvation e MVCC

Starvation acontece quando uma transação fica esperando repetidamente e não consegue acessar determinado recurso. Para evitar esse problema, é importante manter as transações curtas e monitorar os tempos de espera.

O MVCC (Multiversion Concurrency Control) permite que o MySQL mantenha diferentes versões dos registros. Assim, consultas consistentes podem acessar versões anteriores dos dados enquanto outra transação realiza alterações.

Com esses testes, foi possível entender melhor como o banco de dados controla o acesso simultâneo, evita conflitos e mantém a consistência das informações.

## 9. Índices, plano físico e funcionamento interno

### 9.1. Criação e comparação dos índices

Foi criada a tabela PEDIDO_MASSA com 100.000 pedidos sintéticos, sem alterar a tabela PEDIDO original.

Antes da criação do índice, a consulta por cliente e status realizou uma varredura completa da tabela (Table Scan), percorrendo 100.000 registros e retornando 33 resultados. O tempo observado foi de aproximadamente 47,8 ms.

Depois da criação do índice composto `ix_cliente_status_data (cid, status, criado_em, id)`, o MySQL passou a utilizar um Covering Index Lookup, retornando os mesmos 33 registros em aproximadamente 0,028 ms.

Isso mostra que o índice ajudou bastante nessa consulta específica.

### 9.2. Seletividade e ordem das colunas

A seletividade indica o quanto um índice consegue reduzir a quantidade de registros que precisam ser analisados. Quanto mais específica for a busca, maior pode ser a utilidade do índice.

A ordem das colunas também importa. O índice criado começa por `cid`, depois `status`, `criado_em` e `id`. Isso segue o princípio do prefixo à esquerda: o índice é mais útil quando a consulta utiliza as primeiras colunas nessa ordem.

Por isso, um índice não melhora todas as consultas. A escolha depende dos filtros e da ordenação utilizados.

### 9.3. Consultas por data

Foram comparadas duas formas de consultar o mês de junho de 2026:

- `criado_em >= '2026-06-01' AND criado_em < '2026-07-01'`
- `DATE_FORMAT(criado_em,'%Y-%m') = '2026-06'`

Sem um índice específico para data, as duas consultas percorreram 100.000 registros e retornaram 9.990 resultados.

Depois foi criado o índice `ix_pedido_data (criado_em)`. A consulta utilizando intervalo passou a fazer um Index Range Scan, percorrendo os 9.990 registros encontrados, com tempo observado de aproximadamente 4,19 ms.

Já a consulta com DATE_FORMAT continuou percorrendo os 100.000 registros, com tempo de aproximadamente 23,4 ms.

Assim, foi possível observar que utilizar intervalos diretamente na coluna indexada permite um acesso mais eficiente.

### 9.4. Consultas repetidas

A consulta por intervalo de datas foi executada três vezes seguidas, utilizando o mesmo servidor.

Os tempos observados foram:

- Primeira execução: 7,86 ms.
- Segunda execução: 4,77 ms.
- Terceira execução: 2,67 ms.

A redução dos tempos é compatível com o aquecimento do cache. Não foi considerado um teste de cache frio, pois o buffer pool não foi limpo entre as execuções.

### 9.5. Custo de armazenamento e manutenção

A consulta ao information_schema mostrou os seguintes valores aproximados:

- Dados da tabela: 64,66 MB.
- Índices: 5,03 MB.
- Índice primário: 4.138 páginas.
- Índice composto: 225 páginas.
- Índice de data: 97 páginas.

Os índices ocupam espaço adicional e também aumentam o trabalho do banco nas operações de inserção, atualização e exclusão, pois precisam ser mantidos. Por isso, devem ser criados de acordo com a necessidade das consultas.

### 9.6. Funcionamento interno do InnoDB

O script `08_motor.sql` permitiu observar informações internas do MySQL.

O buffer pool estava configurado com 128 MiB e 8.192 páginas. No momento da coleta, havia 4.945 páginas de dados e nenhuma página suja.

Também foram observados os contadores de leitura do buffer pool: 454.765 solicitações de leitura e 1.089 leituras físicas.

**Redo:** registra informações necessárias para refazer alterações durante a recuperação do banco.

**Undo:** guarda informações que permitem desfazer alterações e recuperar versões anteriores dos registros, também sendo utilizado pelo MVCC.

**WAL:** significa Write-Ahead Logging. O log necessário precisa ser persistido antes que as páginas correspondentes sejam gravadas no disco. Isso não significa que todas as páginas sejam gravadas a cada COMMIT.

**Buffer pool:** é a área de memória utilizada pelo InnoDB para armazenar páginas de dados e índices, reduzindo a necessidade de acessar o disco.

**Binlog:** registra eventos do banco e pode ser utilizado em replicação e recuperação até determinado ponto no tempo. É diferente do redo log.

**Checkpoint:** indica o avanço da gravação das páginas modificadas e ajuda a controlar o trabalho necessário para recuperação do banco.

Os parâmetros observados foram `innodb_flush_log_at_trx_commit = 1` e `sync_binlog = 1`, indicando configurações de sincronização dos logs a cada confirmação de transação.

### 9.7. Shadow Paging

Shadow Paging é uma estratégia alternativa de recuperação de banco de dados. Ela trabalha com cópias das páginas modificadas, mantendo as páginas originais até que a nova versão esteja pronta.

Quando a operação é confirmada, a referência passa para a nova estrutura. Caso ocorra uma falha antes da confirmação, a estrutura original pode ser mantida.

Essa estratégia foi apresentada apenas como conceito, pois o InnoDB utiliza mecanismos baseados em logs, como redo e undo.

### 9.8. Conclusão

Com essa prática, foi possível entender como os índices influenciam o desempenho das consultas e como o MySQL escolhe os planos de execução.

Também foi possível observar que os índices trazem benefícios, mas possuem custos de armazenamento e manutenção. Por fim, a análise do InnoDB ajudou a compreender como o banco utiliza memória, logs e checkpoints para manter a consistência e permitir a recuperação dos dados.


## 10. Backup, recuperação e continuidade

### 10.1 – Criação do backup

Primeiro, executei o comando `bash scripts/backup.sh`, que criou uma cópia de segurança do banco `loja_cerrado`.

O arquivo gerado foi `backups/loja_20261203T181330Z.sql`.

Depois, utilizei o script de restauração para recuperar o backup em uma nova base de dados, sem alterar a original.

A restauração foi concluída com sucesso. Na conferência, foram encontrados:

- 5 clientes;
- 9 itens;
- Total de R$ 4.220,00.

### 10.2 – Comparação entre a base original e a restaurada

Comparei as tabelas das duas bases, verificando os registros por suas chaves primárias.

O resultado foi que todas as tabelas apresentaram zero registros faltando e zero registros extras na cópia restaurada.

Isso mostrou que os dados foram recuperados corretamente e estavam iguais aos da base original no momento em que o backup foi realizado.

Também é importante lembrar que o checksum confirma a integridade do arquivo, mas não garante sozinho que os dados foram restaurados corretamente. Por isso, fiz a comparação diretamente no banco.

### 10.3 – Teste de recuperação de dados

Para testar a restauração, inseri um cliente de teste na base original:

- ID: 6;
- Nome: Cliente Teste Backup;
- Cidade: Paracatu.

Depois, comparei as duas bases. O resultado foi:

| Base | Registros encontrados |
|---|---:|
| Original | 1 |
| Restaurada | 0 |

Isso aconteceu porque o backup foi feito antes da inserção do cliente. Portanto, a base restaurada não possuía essa alteração.

Após o teste, removi o cliente de teste da base original. O comando confirmou a remoção de um registro.

### 10.4 – Definição de RPO e RTO

Para o nosso laboratório, defini as seguintes metas:

- **RPO de 24 horas:** significa que, em caso de falha, aceitamos perder no máximo um dia de alterações. Por isso, o backup deve ser realizado diariamente.
- **RTO de 2 horas:** é o tempo máximo planejado para recuperar o banco de dados e deixar o ambiente funcionando novamente.

Esses valores são metas propostas para o projeto, não tempos medidos durante o teste. O tempo real também depende da identificação do problema, da restauração, da validação dos dados e da volta da aplicação.

### 10.5 – Proteção dos backups

Para melhorar a segurança dos arquivos de backup, algumas medidas podem ser adotadas:

- Manter uma cópia fora do ambiente do Codespace.
- Utilizar criptografia para proteger os arquivos.
- Permitir acesso somente a pessoas autorizadas.
- Manter cópias diárias por 7 dias e semanais por 4 semanas.
- Realizar testes de restauração periodicamente.

Guardar o backup somente dentro da pasta `backups/` do Codespace não é suficiente, pois uma perda do próprio ambiente também pode comprometer esses arquivos.

### 10.6 – Recuperação até um ponto no tempo (PITR)

O PITR permite recuperar o banco de dados até um momento específico. Para isso, é necessário ter um backup completo e consistente, além dos arquivos de log binário (binlogs) gerados depois dele.

Com esses arquivos, é possível reproduzir as alterações até o momento desejado, desde que as posições ou identificações dos logs sejam conhecidas e estejam disponíveis.

O backup realizado neste laboratório, sozinho, não configura o PITR. Também seria necessário manter os binlogs e testar o processo de recuperação.

### 10.7 – Backup do banco nf3_lab

O procedimento utilizado realiza o backup do banco `loja_cerrado`. Para preservar também o banco `nf3_lab`, seria necessário criar um backup separado, incluindo suas tabelas, dados, views, procedures e triggers.

Também seria necessário revisar as dependências entre os bancos. Um exemplo é a view `V_VENDAS_CONCLUIDAS`, que consulta informações de `loja_cerrado`. Ao restaurar em outro ambiente, essa referência precisaria ser ajustada.

Os usuários e as permissões também devem ser configurados separadamente, pois não basta restaurar apenas as tabelas e os dados para recuperar todo o ambiente.

### 10.8 – Conclusão

Com essa atividade, consegui realizar um backup, restaurá-lo em uma nova base e comparar os dados com a origem. Também fiz um teste inserindo um registro depois do backup para verificar se ele apareceria na restauração.

O teste mostrou a importância de manter cópias de segurança atualizadas e de verificar se a restauração realmente funciona. Além disso, entendi que a continuidade do banco depende não apenas do backup, mas também da segurança dos arquivos, dos logs e de um procedimento de recuperação bem definido.

## 11. Projeto físico e administração integrada

### 11.1 – Esquema lógico e regras do banco

O banco `loja_cerrado` possui as seguintes tabelas e relacionamentos:

- **CLIENTE:** armazena os dados dos clientes.
- **CLIENTE_PF:** armazena informações específicas de pessoas físicas.
- **CLIENTE_PJ:** armazena informações específicas de pessoas jurídicas.
- **ENDERECO_ENTREGA:** registra os endereços de entrega dos clientes.
- **PEDIDO:** registra os pedidos realizados pelos clientes.
- **ITEM:** relaciona os pedidos aos produtos, armazenando quantidade e preço.
- **PRODUTO:** armazena os produtos disponíveis.

As principais chaves e relacionamentos são:

- `CLIENTE.cid` é a chave primária.
- `CLIENTE_PF.cid` e `CLIENTE_PJ.cid` são chaves primárias e estrangeiras para `CLIENTE`.
- `ENDERECO_ENTREGA` possui chave primária composta por `(cid, seq)`.
- `PEDIDO.pid` é a chave primária e `PEDIDO.cid` referencia `CLIENTE`.
- `ITEM` possui chave primária composta por `(pid, rid)`, com referências para `PEDIDO` e `PRODUTO`.
- `PRODUTO.rid` é a chave primária.

As chaves estrangeiras garantem que os relacionamentos apontem para registros existentes. Porém, algumas regras de negócio não são totalmente garantidas pelas constraints atuais. Por exemplo, garantir que cada cliente pertença a exatamente um subtipo (PF ou PJ) e impedir a conclusão de um pedido sem itens exige validações adicionais.

### 11.2 – Tipos, charset, integridade e índices

O banco utiliza o mecanismo **InnoDB**, que oferece transações, bloqueios e suporte às chaves estrangeiras.

O charset utilizado é `utf8mb4`, com collation `utf8mb4_unicode_ci`, permitindo armazenar caracteres especiais e acentos.

Os tipos utilizados incluem:

- `INT` para identificadores e quantidades.
- `VARCHAR` para nomes, cidades, descrições e status.
- `DECIMAL(10,2)` para valores monetários.

O banco também utiliza diferentes mecanismos de integridade:

- Chaves primárias para evitar identificadores duplicados.
- Chaves estrangeiras para manter os relacionamentos.
- Restrições `CHECK` para validar quantidade, preço, sequência de endereço e status do pedido.

Os índices existentes nas chaves primárias e estrangeiras ajudam nas consultas e nos relacionamentos. Também foram realizados testes com índices compostos e índices de data na tabela de pedidos em massa utilizada no laboratório.

### 11.3 – Consultas e planos de execução

Durante os testes, comparei consultas com e sem índices utilizando o `EXPLAIN ANALYZE`.

Na tabela de pedidos em massa, uma consulta que filtrava pelo cliente e pelo status, ordenando pela data, inicialmente realizava uma varredura de aproximadamente 100 mil registros.

Depois da criação do índice composto `ix_cliente_status_data (cid, status, criado_em, id)`, a consulta passou a utilizar o índice e retornar somente os registros correspondentes.

Também comparei duas formas de filtrar datas. A condição utilizando intervalo de datas aproveitou o índice `ix_pedido_data (criado_em)`, enquanto a utilização de `DATE_FORMAT()` continuou realizando uma varredura completa.

Esses testes mostraram que índices bem escolhidos podem melhorar bastante o desempenho. Porém, também ocupam espaço e aumentam o custo das operações de escrita.

### 11.4 – Permissões e interfaces de acesso

Durante os testes de permissões, foi criado o usuário `leitor_nf3`, com acesso de leitura a objetos específicos.

Foi possível consultar a tabela `PRODUTO` de `loja_cerrado` e a view `V_VENDAS_CONCLUIDAS` de `nf3_lab`. Porém, uma tentativa de consultar diretamente `CLIENTE_PF` foi negada por falta de permissão.

Isso demonstrou a importância de conceder somente os acessos necessários para cada usuário.

Também foi utilizado Python com a biblioteca PyMySQL para acessar o banco. O script utiliza consultas parametrizadas, paginação e opções de ordenação permitidas, evitando montar consultas diretamente com valores recebidos do usuário.

As views também podem funcionar como uma interface de consulta, disponibilizando informações sem exigir acesso direto a todas as tabelas.

### 11.5 – Concorrência, falhas e recuperação

Nos testes de transações, foram observadas situações como leitura suja, leitura não repetível, leituras fantasmas, atualização perdida e deadlock.

Também foram utilizados mecanismos como `SELECT FOR UPDATE` e atualizações atômicas para evitar conflitos entre operações concorrentes.

Um exemplo foi a atualização de saldo com condição, utilizando uma operação do tipo `saldo = saldo - 1 WHERE saldo >= 1`, evitando que duas operações ultrapassassem o limite disponível.

Em caso de falhas, o uso de transações permite confirmar alterações com `COMMIT` ou desfazê-las com `ROLLBACK`.

Na parte de recuperação, foi criado um backup, restaurado em outra base e realizada uma comparação entre os registros. Também foi testada a recuperação de um estado anterior, demonstrando que alterações realizadas depois do backup não aparecem na cópia restaurada.

### 11.6 – Desafio integrador: finalizar pedido somente com itens

Para atender ao desafio, foi criada a procedure `finalizar_pedido_nf3`, que recebe o identificador de um pedido e somente permite sua finalização quando ele está pendente e possui pelo menos um item.

O código utilizado foi:

```sql
USE loja_cerrado;

DROP PROCEDURE IF EXISTS finalizar_pedido_nf3;

DELIMITER //

CREATE PROCEDURE finalizar_pedido_nf3(IN p_pid INT)
BEGIN
    DECLARE v_status VARCHAR(12);
    DECLARE v_itens INT DEFAULT 0;
    DECLARE v_encontrado BOOLEAN DEFAULT TRUE;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET v_encontrado = FALSE;

    START TRANSACTION;

    SELECT status INTO v_status
    FROM PEDIDO
    WHERE pid = p_pid
    FOR UPDATE;

    IF v_encontrado = FALSE THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Pedido nao encontrado';
    END IF;

    IF v_status <> 'PENDENTE' THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Pedido nao esta pendente';
    END IF;

    UPDATE ITEM
    SET qtd = qtd
    WHERE pid = p_pid;

    SELECT COUNT(*) INTO v_itens
    FROM ITEM
    WHERE pid = p_pid;

    IF v_itens = 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Pedido sem itens nao pode ser finalizado';
    END IF;

    UPDATE PEDIDO
    SET status = 'CONCLUIDO'
    WHERE pid = p_pid;

    COMMIT;

    SELECT p_pid AS pedido_finalizado,
           v_itens AS quantidade_itens,
           'CONCLUIDO' AS novo_status;
END//

DELIMITER ;
```

A procedure segue uma ordem de bloqueio: primeiro bloqueia o registro de `PEDIDO` com `SELECT FOR UPDATE` e depois bloqueia os itens existentes por meio de um `UPDATE` que mantém os valores de quantidade.

Essa ordem é importante porque impede que outra transação exclua os itens já encontrados durante a validação. Além disso, como existe uma chave estrangeira entre `ITEM` e `PEDIDO`, a inclusão de novos itens também precisa verificar o registro do pedido e aguarda a liberação do bloqueio.

Depois dos bloqueios, a procedure conta os itens e só altera o status para `CONCLUIDO` quando encontra pelo menos um. Se ocorrer algum erro ou não houver itens, a transação é desfeita com `ROLLBACK`.

**Testes realizados:**

1. O pedido `102` estava pendente e possuía um item. A procedure foi executada e alterou corretamente o status para `CONCLUIDO`.
2. Foi criado o pedido temporário `106`, sem itens. A procedure rejeitou a finalização e o pedido continuou como `PENDENTE`, confirmando o funcionamento do `ROLLBACK`.
3. Foi criado o pedido temporário `107`, com um item. Em duas sessões diferentes, a primeira bloqueou o pedido e o item. A segunda tentou excluir o item, mas ficou aguardando a liberação do bloqueio.
4. A primeira sessão contou o item, alterou o pedido para `CONCLUIDO` e executou `COMMIT`. A segunda conseguiu prosseguir e depois executou `ROLLBACK`, preservando o item.
5. Os pedidos temporários `106` e `107` foram removidos ao final dos testes.

### 11.7 – Conclusão

Com essa etapa, consegui reunir os principais conhecimentos trabalhados durante o laboratório, envolvendo estrutura lógica, organização física, índices, permissões, transações, concorrência e recuperação de dados.

O desafio integrador também mostrou, na prática, que não basta verificar se um pedido possui itens. É necessário utilizar transações e bloqueios para evitar que outra sessão altere os dados durante a validação.

Assim, a finalização ficou protegida por uma transação, respeitando as regras de status e impedindo a conclusão de pedidos sem itens.

---

## 12. Bancos distribuídos e modelos não convencionais

Nesta etapa foram estudadas diferentes formas de armazenar e organizar dados, incluindo particionamento, replicação, banco orientado a objetos, documentos JSON, grafos e chave-valor. As atividades ajudaram a entender as diferenças entre esses modelos e em quais situações cada um pode ser utilizado.

### 12.1 Particionamento horizontal e réplica assíncrona

Foi executado o script:

```bash
python labs/distribuido.py
```

O exemplo utiliza `cid % 2` como função de distribuição dos clientes entre duas partições. Dessa forma, os registros com identificadores ímpares ficam na partição 1 e os pares na partição 0.

A distribuição observada foi:

| Partição | Clientes |
|---|---|
| Partição 0 | Bruno (2) e Diego (4) |
| Partição 1 | Ana (1), Carla (3) e Eva (5) |

Os arquivos foram gerados em `evidencias/distribuido/`, contendo os primários e suas respectivas réplicas.

**Consulta dos clientes:**

- Para consultar o cliente `cid=1`, deve ser acessada a partição 1.
- Para consultar o cliente `cid=2`, deve ser acessada a partição 0.

O particionamento horizontal divide os registros em subconjuntos diferentes. Já a replicação mantém cópias dos mesmos dados dentro de cada partição, permitindo que outra cópia seja utilizada para leitura ou recuperação.

**Teste de replicação assíncrona:**

Durante a execução, o cliente Ana teve sua cidade alterada no primário para `Cidade corrigida`.

Antes da propagação, os resultados foram:

```text
Primario: Cidade corrigida
Replica antes da propagacao: Catalao
```

Depois de pressionar ENTER, a réplica recebeu a alteração:

```text
Replica depois: Cidade corrigida
```

Isso demonstrou que, na replicação assíncrona, a atualização pode demorar para chegar à réplica. Nesse intervalo, uma consulta feita diretamente nela pode retornar informações antigas.

Para evitar esse problema em operações que precisam enxergar imediatamente uma alteração realizada, uma alternativa é encaminhar a leitura ao primário até que a réplica esteja atualizada. Esse comportamento é conhecido como leitura após escrita.

**Indisponibilidade de uma partição:**

Também foi acrescentada ao script uma simulação de indisponibilidade da partição 0.

O resultado observado foi:

```text
Partição 0: INDISPONÍVEL
ATENÇÃO: RESULTADO PARCIAL!
Dados encontrados: Ana, Carla e Eva
Não representa o resultado global completo.
```

Com isso, o sistema conseguiu retornar os dados da partição disponível, mas deixou claro que o resultado era parcial e não representava todos os clientes.

**Co-localização dos dados:**

Em um sistema de vendas, uma boa estratégia seria manter os pedidos junto da partição do cliente ao qual pertencem. Os itens também poderiam ficar junto dos pedidos.

Isso facilitaria consultas que precisam buscar um cliente, seus pedidos e os respectivos itens, evitando acessar várias partições.

Os produtos podem ser utilizados por clientes de diferentes partições. Por isso, seu cadastro poderia ser replicado ou mantido em uma estrutura central, com referências para os pedidos.

**Total global de vendas:**

Para obter o total global de vendas, cada partição poderia calcular seu próprio subtotal. Depois, o sistema somaria os resultados de todas as partições.

A simulação realizada trabalha com clientes e não possui valores de vendas, portanto não foi calculado um total numérico. Se uma partição estiver indisponível, o total apresentado deve ser identificado como parcial.

**Transações entre partições:**

Quando uma operação envolve duas ou mais partições, uma transação local não garante que todas sejam confirmadas juntas.

Uma alternativa é o protocolo 2PC (Two-Phase Commit), que possui uma fase de preparação e outra de confirmação. Ele busca garantir a atomicidade global, mas pode aumentar o tempo de espera e depender da disponibilidade dos participantes e do coordenador.

Outra alternativa são as transações com compensação, nas quais uma ação é desfeita por outra operação caso alguma etapa falhe. Essa abordagem é utilizada em padrões como Saga, mas não oferece exatamente as mesmas garantias de atomicidade do 2PC.

**Particionamento interno e sharding:**

O particionamento interno divide uma tabela em partes dentro de um mesmo servidor de banco de dados. Já o sharding distribui os dados entre diferentes servidores ou nós.

Portanto, dividir uma tabela em partições dentro de um único MySQL não significa que o banco se tornou distribuído. Para isso, é necessário distribuir os dados e considerar comunicação, disponibilidade e coordenação entre os servidores.

É importante destacar que essa atividade foi uma simulação utilizando arquivos JSON locais, não uma implantação distribuída real.

### 12.2 Banco orientado a objetos de verdade

Nesta atividade foi utilizado o ZODB, um banco de dados orientado a objetos que permite armazenar objetos Python e manter suas referências.

Foram executados os comandos:

```bash
python labs/objetos.py
python labs/objetos.py
```

O exemplo utiliza as classes definidas em `labs/objetos_modelo.py`:

- `Cliente`: classe que possui os atributos de identificação e nome.
- `ClientePJ`: herda de `Cliente` e acrescenta o atributo de contato.
- `Pedido`: possui identificação e uma referência para o cliente.

Foi criado um cliente PJ chamado Eva e dois pedidos, identificados como 901 e 902, apontando para o mesmo objeto cliente.

**Teste de identidade e referência compartilhada:**

Na execução, foi apresentado:

```text
Classe: ClientePJ
Referencia compartilhada: True
```

O resultado `True` demonstra que os dois pedidos apontam para a mesma instância do cliente, e não apenas para dois objetos com atributos iguais.

A identidade de um objeto representa sua própria instância, enquanto a igualdade de atributos compara apenas os valores armazenados.

**Teste de persistência e commit:**

Foi acrescentado o atributo `limite_credito`, com valor de `10000.0`, ao cliente PJ.

Na primeira execução:

```text
Novo atributo salvo com commit!
Limite de credito: 10000.0
```

Na segunda execução:

```text
Classe: ClientePJ
Identidade persistente: 000000000000000d
Referencia compartilhada: True
Limite de credito: 10000.0
```

O identificador persistente permaneceu igual nas duas execuções e o atributo continuou disponível, sem precisar ser criado novamente. Isso confirmou a persistência do objeto e da alteração após o encerramento do programa.

**Teste de rollback:**

Também foi realizada uma alteração temporária no nome do cliente, seguida de `transaction.abort()`.

O resultado foi:

```text
Abort restaurou nome: True
```

Isso demonstrou que uma alteração não confirmada pode ser desfeita.

O ZODB trabalha com identidade persistente, objetos e referências. Diferentemente de um banco relacional tradicional, não depende de transformar cada objeto em uma tabela para representar suas relações.

O exemplo também demonstrou herança, pois `ClientePJ` herda os atributos e comportamentos de `Cliente`.

O armazenamento utilizado foi o arquivo local `objetos/loja.fs`. Portanto, trata-se de uma demonstração local, não de uma implantação distribuída. O arquivo deve ser aberto por apenas um processo por vez, conforme a orientação da atividade.

### 12.3 Documentos JSON e relações de grafo

Foi executado o script:

```bash
bash scripts/mysql.sh < sql/09_json_grafos.sql
```

A atividade utilizou o banco `nf3_lab` para demonstrar o armazenamento de documentos JSON e a consulta de relacionamentos por meio de CTE recursiva.

**Documento JSON:**

Foi inserido um documento com informações da cliente Ana, contendo identificador, nome e preferências.

O resultado da consulta apresentou:

```text
id  nome
1   Ana
```

Depois foi acrescentado o atributo cidade ao documento, utilizando `JSON_SET`.

O documento apresentado foi:

```json
{
  "cid": 1,
  "nome": "Ana",
  "cidade": "Catalao",
  "preferencias": [
    "Informatica",
    "Moveis"
  ]
}
```

O JSON permite armazenar atributos variáveis em uma estrutura flexível, sem precisar criar uma coluna específica para cada preferência.

**Relações de grafo:**

Também foi realizada uma travessia utilizando uma CTE recursiva sobre a tabela `ARESTA`.

O resultado foi:

| Origem | Destino | Profundidade |
|---|---|---|
| 1 | 2 | 1 |
| 1 | 4 | 1 |
| 1 | 3 | 2 |
| 1 | 5 | 2 |

A consulta começou no vértice 1 e percorreu as conexões, encontrando outros vértices em diferentes níveis de profundidade.

O exemplo utilizou um grafo inicialmente acíclico e limitou a profundidade da consulta a 5. Caso sejam adicionados ciclos, é necessário implementar também uma forma de controlar os vértices já visitados, evitando revisitas.

**Comparação entre os modelos:**

- **Relacional:** organiza os dados em tabelas, utilizando chaves e restrições para manter a integridade. É adequado para consultas estruturadas e relacionamentos entre tabelas.
- **Documental:** permite armazenar informações em documentos, sendo útil quando os registros possuem atributos variáveis.
- **Grafo:** representa os dados por vértices e arestas, facilitando consultas que percorrem muitos relacionamentos.

A atividade demonstrou que o MySQL consegue trabalhar com JSON e realizar travessias de relacionamentos por CTE recursiva. Porém, isso não transforma o MySQL em um banco documental ou de grafos nativo.

### 12.4 Chave-valor com Redis

Nesta atividade foi utilizado o Redis, um banco de dados que trabalha com pares de chave e valor.

Primeiro, o serviço foi iniciado pelo perfil `modelos`:

```bash
docker compose --profile modelos up -d redis
```

O contêiner foi iniciado corretamente.

**Teste de criação de chave:**

Foi criado um saldo inicial de 10 para o produto 10:

```bash
docker compose exec -T redis redis-cli SET produto:10:saldo 10
```

Resultado:

```text
OK
```

**Consulta do saldo:**

```bash
docker compose exec -T redis redis-cli GET produto:10:saldo
```

Resultado:

```text
10
```

**Redução do saldo:**

Foi utilizado `DECRBY` para diminuir duas unidades:

```bash
docker compose exec -T redis redis-cli DECRBY produto:10:saldo 2
```

Resultado:

```text
8
```

**Criação de sessão temporária:**

Também foi criada uma chave com validade de 60 segundos:

```bash
docker compose exec -T redis redis-cli SET sessao:ficticia ativo EX 60
```

Resultado:

```text
OK
```

Depois foi consultado o tempo restante:

```bash
docker compose exec -T redis redis-cli TTL sessao:ficticia
```

Resultado observado:

```text
19
```

O resultado indica que restavam 19 segundos para a chave expirar no momento da consulta.

O Redis é útil para situações que exigem acesso rápido por chave, armazenamento temporário, controle de sessões e operações simples sobre valores.

O contêiner foi configurado com AOF habilitado, mas isso não elimina a necessidade de definir uma política de persistência e backup.

Também é importante destacar que o saldo utilizado no Redis foi apenas didático e não atualizou o estoque do MySQL. Manter dois saldos como fontes de verdade diferentes poderia causar inconsistências caso não existisse uma estratégia de sincronização.

Não foi configurada uma porta pública para o Redis.

### Comparação final dos modelos

| Modelo | Unidade ou estrutura principal | Ponto de análise |
|---|---|---|
| Relacional | Tabelas, chaves e relacionamentos | Integridade e consultas entre tabelas |
| Orientado a objetos | Objetos, identidade e referências | Persistência de objetos e herança |
| Documental | Documentos com atributos variáveis | Flexibilidade e organização dos dados |
| Chave-valor | Chave e valor associado | Acesso rápido e expiração |
| Grafo | Vértices e arestas | Travessia de relacionamentos |
| Distribuído | Dados organizados entre diferentes nós | Particionamento, replicação e coordenação |

### Conclusão da seção 12

Com as atividades realizadas, foi possível conhecer diferentes modelos de banco de dados e entender suas principais diferenças.

O particionamento e a replicação mostraram como os dados podem ser divididos e copiados, além dos problemas que podem acontecer quando uma réplica está desatualizada ou uma partição fica indisponível.

O ZODB demonstrou como objetos Python podem ser armazenados com identidade persistente, referências compartilhadas e herança. Já o JSON e as CTEs recursivas mostraram outras formas de representar e consultar informações dentro do MySQL.

Por fim, o Redis apresentou o funcionamento do modelo chave-valor, incluindo operações de consulta, alteração e expiração de dados.

Concluímos que cada modelo possui características próprias e pode ser mais adequado dependendo da necessidade do sistema. Também ficou claro que utilizar recursos como JSON, classes Python ou Redis não significa que todos os dados estejam automaticamente integrados ou sincronizados. É necessário planejar a consistência e a responsabilidade de cada banco dentro da aplicação.

## 13. Registro dos experimentos

Durante o laboratório, os comandos, scripts e resultados foram registrados ao longo das atividades. Os experimentos foram realizados utilizando Python, MySQL, Docker, Redis e ZODB no ambiente GitHub Codespaces.

### 13.1 Ambiente utilizado

As versões verificadas ao final das atividades foram:

| Ferramenta | Versão |
|---|---|
| Python | 3.12.16 |
| Docker | 29.10.1-1 |
| Docker Compose | v2.40.3 |
| MySQL | 8.4.13 |
| Redis | 7.4.12 |

O ambiente Python utilizou um ambiente virtual `.venv`, e os bancos foram executados por meio de contêineres Docker.

### 13.2 Principais experimentos realizados

- **Modelagem e normalização:** foram analisadas as tabelas, chaves primárias, chaves estrangeiras e dependências entre os dados, buscando reduzir redundâncias e manter a integridade.
- **Consultas SQL e Python:** foram realizadas consultas com filtros, junções, agregações, subconsultas e parâmetros. Também foi testada a proteção contra SQL Injection por meio de consultas parametrizadas.
- **Índices:** foram comparados planos de execução antes e depois da criação de índices. A consulta por cliente e status passou de uma leitura completa da tabela para uma busca pelo índice, reduzindo o tempo observado.
- **Views e triggers:** foram testadas consultas por views, registros de auditoria por triggers e permissões de usuários.
- **Transações:** foram realizadas simulações com duas sessões, identificadas como A e B, para observar leituras sujas, leituras não repetíveis, phantom reads, atualizações perdidas, bloqueios e deadlocks.
- **Backup e restauração:** foi criado um backup da base, restaurado em outro banco e realizada uma comparação dos registros entre a origem e a cópia.
- **Persistência orientada a objetos:** foi utilizado ZODB para verificar identidade persistente, referências compartilhadas, herança, commit e rollback.
- **Documentos e grafos:** foram utilizados JSON e CTE recursiva no MySQL para armazenar atributos flexíveis e percorrer relacionamentos.
- **Chave-valor:** foi utilizado Redis para criar, consultar, alterar e definir expiração de chaves.

### 13.3 Organização das evidências

As saídas dos experimentos foram organizadas na pasta `evidencias/`, incluindo registros de backup, restauração, funcionamento do motor InnoDB e arquivos da simulação distribuída.

A pasta contém registros necessários para compreender e reproduzir os testes. Antes de compartilhar o projeto, é importante verificar se não existem senhas, credenciais ou informações pessoais nos arquivos.

A pasta `evidencias/` está ignorada pelo Git por padrão. Por isso, os arquivos locais não são enviados automaticamente ao repositório.

### 13.4 Diferenças entre os modelos de persistência

Durante as atividades, foi possível observar que cada modelo trabalha de uma maneira:

- **Relacional:** organiza os dados em tabelas e utiliza chaves e relacionamentos para manter a integridade.
- **Orientado a objetos:** mantém objetos, identidade persistente e referências entre eles.
- **Documental:** permite armazenar documentos com atributos variáveis, como os dados em JSON.
- **Chave-valor:** utiliza uma chave para acessar diretamente um valor, como foi demonstrado no Redis.
- **Grafo:** representa relacionamentos por vértices e arestas, facilitando percursos entre conexões.
- **Distribuído:** permite dividir e replicar dados entre diferentes partições ou servidores, exigindo cuidados com consistência e disponibilidade.

## 14. Encerramento e solução de problemas

Ao finalizar os experimentos, é possível parar os serviços sem excluir os volumes e preservar os dados armazenados.

Para encerrar os serviços do projeto:

```bash
docker compose --profile modelos down
```

Para iniciar novamente o banco MySQL:

```bash
docker compose up -d --wait db
```

Caso também seja necessário utilizar o Redis:

```bash
docker compose --profile modelos up -d redis
```

O Codespace pode ser encerrado pelo terminal pessoal utilizando:

```bash
gh codespace stop
```

Esse comando encerra o ambiente selecionado, sem excluir o projeto. Antes de encerrar, é importante salvar os arquivos e conferir se as alterações necessárias foram enviadas ao GitHub.

**Atenção ao reset destrutivo:**

```bash
docker compose --profile modelos down -v
```

Esse comando remove os volumes do MySQL e Redis deste projeto. Com isso, os dados armazenados nesses volumes podem ser perdidos. Por esse motivo, não foi utilizado durante o encerramento normal dos experimentos.

Também é importante evitar executar scripts SQL de inicialização sem verificar seu conteúdo, pois alguns deles podem conter comandos como `DROP DATABASE`, que apagam bancos existentes.

### 14.1 Problemas e soluções

| Problema | Verificação ou solução |
|---|---|
| Erro ao conectar ao MySQL | Verificar `docker compose ps` e `docker compose logs --tail=80 db`. |
| Porta 3307 ocupada | Ajustar o mapeamento da porta e a variável `DB_PORT`. |
| Alterações em arquivos SQL não aparecem | Aplicar uma migração, pois os scripts de inicialização não são executados novamente em volumes existentes. |
| ImportError no Python | Ativar o ambiente `.venv` e instalar as dependências. |
| Access denied no Python | Verificar o arquivo `.env`, usuário, senha e permissões GRANT. |
| Erro de FOREIGN KEY ou CHECK | Conferir os valores e as regras de integridade. |
| Sessão aparentemente travada | Investigar bloqueios e verificar se outra sessão mantém uma transação aberta. |
| Table exists ao repetir exercício | Preparar um reset apenas das tabelas utilizadas no exercício. |
| Erro esperado interrompe arquivo SQL | Realizar o teste interativamente, executando uma instrução por vez. |
| Serviço MySQL parado | Executar `docker compose up -d --wait db`. |
| Redis parado | Iniciar com `docker compose --profile modelos up -d redis`. |

## 15. Referências oficiais

Durante o desenvolvimento das atividades, foram utilizadas documentações oficiais para consultar comandos, conceitos e funcionamento das tecnologias.

- MySQL 8.4: https://dev.mysql.com/doc/refman/8.4/en/
- Isolamento de transações InnoDB: https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html
- Commits implícitos no MySQL: https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html
- Leituras bloqueantes no InnoDB: https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html
- ZODB: https://zodb.org/en/latest/introduction.html
- Objetos persistentes no ZODB: https://zodb.org/en/latest/guide/writing-persistent-objects.html
- GitHub Codespaces pelo CLI: https://docs.github.com/pt/codespaces/developing-in-a-codespace/using-github-codespaces-with-github-cli
- Docker Compose: https://docs.docker.com/compose/
- Redis: https://redis.io/docs/latest/

### Conclusão final

Com a conclusão das atividades, foi possível colocar em prática diferentes conceitos de banco de dados, desde a modelagem relacional até persistência de objetos, documentos, grafos, chave-valor e distribuição de dados.

Os experimentos também ajudaram a compreender melhor a importância das transações, integridade, segurança, índices, backup e recuperação.

O desenvolvimento no Codespaces permitiu executar os testes em um ambiente organizado, utilizando ferramentas próximas das que são encontradas em projetos reais. Dessa forma, o laboratório contribuiu para consolidar os conhecimentos estudados durante a disciplina.
