
# Relatório NF3 – Banco de Dados

**Aluno(s):** Nicolas e Fabricio  
**Curso:** Sistemas de Informação  
**Instituição:** UniAtenas – Paracatu  
**Disciplina:** Banco de Dados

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

## 2. Modelagem, relacionamentos e integridade

A modelagem do banco foi feita pensando na organização das informações e na ligação entre as tabelas.

### 2.1 – Esquema lógico

O esquema abaixo representa os principais relacionamentos utilizados na atividade:

```text
CLIENTE (1) ───────── (N) PEDIDO
  PK cid                    PK pid
  nome                      FK cid
  cidade                    status
    |
    | (1:N)
    |
ENDERECO_ENTREGA
  PK/FK cid
  PK seq
  logradouro

PEDIDO (1) ───────── (N) ITEM (N) ───────── (1) PRODUTO
                       PK/FK pid                PK codigo_produto
                       PK/FK codigo_produto
                       quantidade
                       preco

                 CLIENTE
                    |
              Especialização
                 /       \
                /         \
        CLIENTE_PF       CLIENTE_PJ
         PK/FK cid        PK/FK cid
```

### 2.2 – Chaves e relacionamentos

As chaves primárias identificam cada registro de forma única. Já as chaves estrangeiras fazem a ligação entre as tabelas e ajudam a manter a integridade dos dados.

No relacionamento entre PEDIDO e PRODUTO, a tabela ITEM funciona como uma tabela intermediária, pois um pedido pode possuir vários produtos e um produto pode aparecer em vários pedidos.

### 2.3 – Testes de integridade

Foram realizados testes para verificar se as regras do banco estavam funcionando.

Um pedido com um cliente inexistente foi rejeitado pelo banco, devido à restrição de chave estrangeira.

Também foi testada a inserção de um endereço com uma chave primária composta já existente. O MySQL retornou erro de chave duplicada.

Outro teste foi realizado com quantidade igual a zero na tabela ITEM. A operação foi rejeitada pela restrição CHECK `chk_item_qtd`.

Esses testes mostram como as restrições ajudam a impedir dados inválidos.

### 2.4 – Transações e especialização

Na especialização de CLIENTE em CLIENTE_PF e CLIENTE_PJ, é necessário garantir que um cliente não pertença aos dois subtipos ao mesmo tempo e que todos os clientes pertençam a algum subtipo, caso a regra seja de participação total.

As chaves estrangeiras garantem que o subtipo esteja ligado a um cliente existente, mas não garantem sozinhas a regra de exclusividade ou a participação total.

Uma forma de controlar isso é utilizar transações, validações e bloqueios, impedindo que duas sessões criem subtipos incompatíveis ao mesmo tempo.

Também é necessário verificar se um pedido possui pelo menos um item antes de permitir que seu status seja alterado para CONCLUIDO.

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

## 4. Consultas SQL

As consultas SQL foram utilizadas para buscar informações, relacionar tabelas e analisar os dados cadastrados.

### 4.1 – SELECT

O comando SELECT permite consultar informações armazenadas no banco.

Exemplo:

```sql
SELECT * FROM CLIENTE;
```

Esse comando retorna os registros cadastrados na tabela CLIENTE.

### 4.2 – INNER JOIN

O INNER JOIN permite combinar informações de duas ou mais tabelas quando existe correspondência entre elas.

Exemplo:

```sql
SELECT
    CLIENTE.nome,
    PEDIDO.pid,
    PEDIDO.status
FROM CLIENTE
INNER JOIN PEDIDO
    ON CLIENTE.cid = PEDIDO.cid;
```

Essa consulta mostra os clientes que possuem pedidos relacionados.

### 4.3 – WHERE

O WHERE permite filtrar os registros de acordo com uma condição.

Exemplo:

```sql
SELECT *
FROM PEDIDO
WHERE status = 'CONCLUIDO';
```

Nesse caso, são exibidos apenas os pedidos com status CONCLUIDO.

### 4.4 – Funções de agregação

Também podem ser utilizadas funções como COUNT, SUM, AVG, MIN e MAX para analisar os dados.

Exemplo:

```sql
SELECT COUNT(*) AS total_pedidos
FROM PEDIDO;
```

Essa consulta conta quantos pedidos estão cadastrados.

### 4.5 – Interpretação

As consultas permitem visualizar os dados de diferentes formas. Com os relacionamentos e filtros, é possível obter informações mais completas sem precisar armazenar os mesmos dados em várias tabelas.

---

## 5. Administração do banco de dados

A administração envolve ações para melhorar o desempenho, organizar o acesso e facilitar o uso do banco.

### 5.1 – Índices

Os índices ajudam a acelerar consultas que procuram informações em determinadas colunas.

Exemplo:

```sql
CREATE INDEX idx_pedido_cliente
ON PEDIDO(cid);
```

Esse índice pode ajudar nas consultas que procuram pedidos por cliente.

Por outro lado, muitos índices podem aumentar o espaço ocupado e deixar operações de inserção, atualização e exclusão mais lentas.

**Medição de desempenho:** preencher com os resultados reais da comparação antes e depois da criação do índice.

### 5.2 – Views

Uma VIEW é uma consulta salva no banco de dados. Ela permite visualizar informações sem precisar escrever a mesma consulta toda vez.

Exemplo:

```sql
CREATE VIEW pedidos_concluidos AS
SELECT *
FROM PEDIDO
WHERE status = 'CONCLUIDO';
```

Depois, a view pode ser consultada normalmente:

```sql
SELECT * FROM pedidos_concluidos;
```

### 5.3 – Triggers

Uma TRIGGER é uma ação executada automaticamente quando ocorre um evento em uma tabela, como INSERT, UPDATE ou DELETE.

Ela pode ser utilizada para registrar alterações ou aplicar regras específicas.

### 5.4 – Permissões

As permissões controlam o que cada usuário pode fazer no banco.

Por exemplo, um usuário pode ter permissão apenas para consultar dados, enquanto outro pode inserir, atualizar e excluir registros.

Isso ajuda a evitar alterações indevidas.

---

## 6. Transações e concorrência

As transações permitem executar um conjunto de operações como uma única unidade de trabalho.

### 6.1 – Propriedades ACID

As transações possuem quatro propriedades importantes:

| Propriedade | Significado |
|---|---|
| Atomicidade | Todas as operações são concluídas ou nenhuma é aplicada. |
| Consistência | Os dados devem continuar respeitando as regras do banco. |
| Isolamento | Uma transação não deve interferir indevidamente em outra. |
| Durabilidade | Depois do COMMIT, os dados permanecem salvos. |

### 6.2 – COMMIT e ROLLBACK

O COMMIT confirma as alterações realizadas:

```sql
COMMIT;
```

O ROLLBACK desfaz as alterações ainda não confirmadas:

```sql
ROLLBACK;
```

### 6.3 – Concorrência

A concorrência acontece quando duas ou mais sessões acessam ou modificam o banco ao mesmo tempo.

Isso pode causar problemas quando uma sessão altera dados que outra também está utilizando.

Uma forma de reduzir esses problemas é utilizar transações, bloqueios e níveis de isolamento adequados.

### 6.4 – Testes de transações

| Cenário | Resultado observado | Interpretação |
|---|---|---|
| Chave estrangeira inválida | Inserção rejeitada. | O banco impediu a referência a um cliente inexistente. |
| Chave primária duplicada | Inserção rejeitada. | A chave primária impede registros duplicados. |
| Quantidade igual a zero | Inserção rejeitada. | A restrição CHECK impediu um valor inválido. |
| COMMIT e ROLLBACK | Utilizados nos testes. | Permitem confirmar ou desfazer alterações. |

Os testes de concorrência entre duas sessões devem ser registrados separadamente, caso tenham sido executados.

---

## 7. Recuperação e backup

O backup é uma cópia de segurança dos dados. Ele é importante para evitar a perda de informações em caso de falhas ou exclusões acidentais.

### 7.1 – Importância do backup

Manter cópias de segurança permite recuperar o banco quando ocorre algum problema.

O backup deve ser armazenado em um local seguro e separado do ambiente principal.

### 7.2 – Restauração

A restauração consiste em utilizar um backup para recuperar os dados do banco.

Depois da restauração, é importante conferir se as tabelas e os registros estão presentes e se os dados continuam corretos.

### 7.3 – Verificação

Para comprovar a recuperação, devem ser registrados:

- Nome do arquivo de backup.
- Resultado do checksum, quando utilizado.
- Resultado da restauração.
- Quantidade de registros antes e depois.
- Tempo gasto no procedimento.

**Resultado do teste:** preencher com os dados reais da execução. Não considerar a restauração concluída sem realizar a verificação.

---

## 8. Modelos de dados e distribuição

Existem diferentes formas de organizar e distribuir informações, dependendo da necessidade do sistema.

### 8.1 – Particionamento

O particionamento divide uma tabela grande em partes menores, facilitando a organização e podendo melhorar determinadas consultas.

### 8.2 – Replicação

A replicação mantém cópias dos dados em outros servidores.

Ela pode ajudar na disponibilidade e na distribuição das consultas, mas exige atenção para evitar diferenças entre as cópias.

### 8.3 – Diferença entre particionamento e replicação

| Particionamento | Replicação |
|---|---|
| Divide os dados em partes. | Mantém cópias dos dados. |
| Cada parte armazena uma parcela das informações. | Os servidores possuem cópias das informações. |
| Pode ajudar na organização e no desempenho. | Pode ajudar na disponibilidade e nas consultas. |

### 8.4 – Consistência

Em sistemas distribuídos, pode existir um intervalo entre a atualização de um dado e sua atualização nas outras cópias.

Por isso, é necessário escolher uma estratégia de consistência de acordo com a necessidade da aplicação.

---

## 9. Outros modelos de armazenamento

Além dos bancos relacionais, existem outros modelos que podem ser utilizados dependendo do tipo de informação.

### 9.1 – JSON

O JSON permite armazenar informações em uma estrutura de chave e valor, sendo bastante utilizado na troca de dados entre aplicações.

Exemplo:

```json
{
  "nome": "Produto de exemplo",
  "quantidade": 10,
  "preco": 25.50
}
```

### 9.2 – Chave-valor

Nesse modelo, cada informação é armazenada associada a uma chave.

É um formato simples e pode ser utilizado em sistemas de cache e armazenamento rápido.

### 9.3 – Bancos orientados a grafos

Os bancos de grafos organizam os dados por meio de nós e relacionamentos.

São úteis quando as conexões entre as informações são muito importantes, como em redes sociais e sistemas de recomendação.

### 9.4 – Comparação

Cada modelo possui uma finalidade diferente. Bancos relacionais são bons para dados estruturados e relacionamentos com regras bem definidas. Já os modelos JSON, chave-valor e grafos atendem necessidades específicas.

---

## 10. ZODB e armazenamento de objetos

O ZODB é um banco de dados orientado a objetos utilizado com Python.

Diferente de um banco relacional tradicional, ele permite armazenar objetos Python diretamente, sem precisar organizar todas as informações em tabelas relacionais.

Esse tipo de armazenamento pode ser interessante em aplicações que trabalham bastante com objetos, mas não substitui automaticamente um banco relacional em todos os cenários.

---

## 11. Redis

O Redis é um sistema de armazenamento de dados que trabalha principalmente com estruturas em memória.

Ele é bastante utilizado para cache, sessões e armazenamento rápido de informações.

Uma vantagem é a velocidade de acesso. Porém, sua utilização depende da necessidade do sistema e da configuração de persistência dos dados.

---

## 12. Limitações e dificuldades encontradas

Durante a atividade, foi necessário configurar o ambiente, iniciar os serviços, acessar o MySQL e executar comandos SQL.

Algumas etapas exigiram atenção, principalmente na configuração do Docker, na conexão com o banco e na utilização das restrições de integridade.

Também foi possível perceber que nem todas as regras de negócio podem ser garantidas apenas com chaves estrangeiras. Algumas exigem validações adicionais, transações e controle de concorrência.

### 12.1 – Limitações dos testes

Os resultados apresentados devem ser diferenciados entre:

- **Teste realizado:** operação executada e resultado observado no ambiente.
- **Simulação:** situação utilizada para explicar como determinado recurso funciona.
- **Proposta:** solução sugerida, mas que não foi necessariamente implementada ou testada.

Medições de desempenho, concorrência e recuperação devem ser apresentadas somente quando forem realmente executadas.

---

## 13. Autoria e conclusão

A atividade permitiu colocar em prática conceitos importantes de banco de dados, como modelagem, normalização, consultas SQL, integridade, transações e administração.

Também ajudou a entender melhor como funciona a utilização de um banco de dados em um ambiente de desenvolvimento com Docker, Python e MySQL.

Durante o desenvolvimento, foram realizadas consultas e testes para verificar o comportamento das restrições do banco e compreender como elas ajudam a manter os dados organizados e consistentes.

O trabalho foi desenvolvido pelos integrantes identificados no início deste relatório, com apoio das orientações e materiais disponibilizados na disciplina.

**Observação:** os resultados e as evidências devem corresponder às atividades realmente executadas. As partes que ainda não foram testadas precisam ser completadas antes da entrega.
