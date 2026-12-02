Relatório NF3 – Loja Cerrado
Equipe: Nelson Rubens
Data: 02/12/2026
SGBD utilizado: MySQL 8.4.13 --- InnoDB
Commit: preencher com o hash do commit utilizado na entrega.
Sobre este relatório: organizei aqui o que foi estudado e realizado durante o laboratório. Nos pontos que dependem de testes ou medições no Codespace, deixei um aviso para completar com os resultados verdadeiros.

1. Preparação e arquitetura
1.1 Ambiente
Para fazer as atividades, usei o GitHub Codespaces com Docker Compose, MySQL 8.4.13 e Python 3.12. A maior parte dos exercícios foi feita no banco loja_cerrado, enquanto algumas atividades usam também a base nf3_lab.

O MySQL foi iniciado em um contêiner Docker e acessado pelo terminal do Codespace. Também preparei o ambiente Python usando um ambiente virtual (.venv) e instalei as dependências indicadas no requirements.txt.

Versões e evidências: MySQL 8.4.13, mecanismo padrão InnoDB. A
versão exata do Python e o arquivo evidencias/dependencias.txt devem
ser mantidos conforme a saída do ambiente.
1.2 CSV, SGBD e caminho de uma consulta
Um arquivo CSV é basicamente um arquivo de texto que guarda valores separados por vírgulas ou outro delimitador. Ele é útil para armazenar e trocar dados, mas sozinho não oferece recursos como chaves estrangeiras, transações, controle de concorrência e recuperação. No exemplo do
laboratório, os dados de Ana aparecem repetidos; quando a cidade é
alterada em apenas uma linha, as outras cópias podem continuar com o
valor antigo. Isso gera inconsistência.

Já um SGBD relacional organiza as informações em tabelas e possui recursos para ajudar a manter os dados corretos e relacionados. O SQLite também é um SGBD relacional, mesmo
armazenando o banco em um arquivo.

De forma resumida, quando uma consulta é enviada, o programa ou driver encaminha o comando ao servidor. O servidor verifica o acesso do usuário, interpreta o SQL, escolhe um plano de execução e então realiza a consulta. Durante a execução, pode buscar
páginas no buffer pool ou no armazenamento. Os logs ajudam a garantir
recuperação e durabilidade. O buffer pool guarda páginas de dados e
índices em memória; não é o resultado completo de cada consulta.
1.5 Comparação entre MySQL/InnoDB, PostgreSQL e SQLite
  Critério          MySQL/InnoDB      PostgreSQL        SQLite
  Arquitetura       Servidor de banco Servidor de banco Banco embutido na
de dados.         de dados.         aplicação.

  Concorrência      Atende várias     Atende várias     Permite várias
conexões; InnoDB  conexões e usa    leituras
usa MVCC e        MVCC.             concorrentes, mas
bloqueios.                          as gravações são
serializadas.

  Administração     Exige configurar  Exige administrar Mais simples; não
e manter o        o servidor.       precisa de
servidor.                           servidor
separado.
Uso comum         Sites, lojas e    Sistemas que      Aplicativos
sistemas com      precisam de       locais,
vários usuários.  recursos          dispositivos e
relacionais       programas
avançados.        embarcados.
Pelo que foi comparado, MySQL e PostgreSQL são boas opções para sistemas que recebem acessos de vários usuários. O SQLite é interessante quando o projeto precisa de algo mais simples e local. Então, não existe uma opção que seja sempre a melhor. A escolha depende do tamanho do sistema, da quantidade de usuários e dos recursos necessários.

Versão verificada: MySQL 8.4.13, com InnoDB como mecanismo padrão.
As características dos demais sistemas devem ser consultadas nas
respectivas documentações oficiais quando forem discutidos
comportamentos específicos.
2. Modelo relacional, chaves, cardinalidades e especialização
2.1 Esquema lógico
CLIENTE (1) ───────── (0..N) PEDIDO
  PK cid                         PK pid
  nome                           FK cid
  cidade                         status

CLIENTE (1) ───────── (0..N) ENDERECO_ENTREGA
                                  PK/FK cid
                                  PK seq
                                  logradouro

PEDIDO (1) ────────── (1..N*) ITEM (N..1) ───────── PRODUTO
                       PK/FK pid                   PK rid
                       PK/FK rid                   descricao
                       qtd                         categoria
                       preco

                  CLIENTE
                     |
              Especialização
                 /       \
                /         \
        CLIENTE_PF       CLIENTE_PJ
         PK/FK cid        PK/FK cid
         cpf              cnpj
* A participação mínima de ITEM em PEDIDO depende da regra de negócio;
o esquema com FK garante que cada item pertença a um pedido, mas não
obriga que todo pedido tenha item.
2.2 Cardinalidade e participação
- CLIENTE--PEDIDO: um cliente pode ter zero ou vários pedidos; cada
  pedido pertence a exatamente um cliente.
- PEDIDO--PRODUTO: é uma relação N:N, resolvida pela entidade
  associativa ITEM. Cada linha de ITEM liga um pedido a um produto e
  guarda qtd e preco.
- CLIENTE--ENDERECO_ENTREGA: um cliente pode ter zero ou vários
  endereços; cada endereço pertence a um cliente.
- ENDERECO_ENTREGA é uma entidade fraca: seq só identifica o
  endereço dentro do cliente, por isso a PK é (cid,seq).
- PEDIDO é uma entidade forte, pois possui sua própria PK pid; ter
  uma FK para CLIENTE não o torna entidade fraca.
2.3 Especialização CLIENTE_PF / CLIENTE_PJ
Neste exercício, a especialização é disjunta. Isso quer dizer que cada cliente deve ser cadastrado como pessoa física ou pessoa jurídica, sem ficar nos dois tipos ao mesmo tempo. As FKs das tabelas de subtipo garantem que o cliente exista no
supertipo; sozinhas, não garantem que todo cliente tenha subtipo nem que
ele esteja em apenas um subtipo.

Uma forma de evitar esse problema é fazer a verificação e o cadastro dentro da mesma transação. Podemos bloquear a linha do cliente com SELECT ... FOR UPDATE para que duas sessões não tentem classificá-lo ao mesmo tempo. Depois,
verificar se já existe registro em qualquer subtipo e inserir apenas o
subtipo permitido. O bloqueio serializa duas sessões que tentem
classificar o mesmo cliente. A regra de totalidade deve ser verificada
antes de confirmar a transação, por exemplo em uma rotina controlada de
cadastro; não basta confiar apenas nas FKs.

O roteiro também diferencia especialização sobreposta (a questão Q08 da
prova) da especialização disjunta exigida neste laboratório.
2.4 Pedido concluído com ao menos um item
A chave estrangeira ITEM.pid → PEDIDO.pid garante que um item esteja ligado a um pedido que existe. Porém, ela não obriga que todo pedido tenha pelo menos um item. Portanto,
antes de mudar o status para CONCLUIDO, o sistema deve verificar se
existe pelo menos um item e realizar a validação e a mudança de status
em uma única transação. Para impedir que outra sessão remova os itens
durante a validação, é necessário coordenar os bloqueios: bloquear o
pedido e garantir que operações de inclusão/remoção de itens respeitem a
mesma ordem de bloqueio.
2.5 Experimentos de integridade realizados
- Inserir pedido com cid=450 falhou por violação da FK, pois o
  cliente não existe.
- Inserir dois pedidos para cid=1 foi aceito, demonstrando que um
  cliente pode ter vários pedidos.
- Inserir endereço repetindo (cid,seq)=(1,1) falhou por duplicidade
  da chave primária composta.
- Inserir ITEM com quantidade zero falhou por violação do
  CHECK chk_item_qtd.
- As alterações experimentais foram desfeitas com ROLLBACK.
Especialização: os comandos de teste de sobreposição PF/PJ e de
cliente sem subtipo foram propostos no roteiro. Registrar aqui a saída
efetivamente observada antes de afirmar que ambos foram executados com
sucesso.
3. Normalização: 1FN, 2FN, 3FN e BCNF
3.1 Primeira Forma Normal (1FN)
Na relação VENDA_BRUTA(pid,cid,nome,cidade,produtos,quantidades),
campos como produtos='10,20' e quantidades='1,2' guardam listas em
uma única coluna. Isso dificulta filtrar, atualizar e relacionar cada
produto, além de permitir divergência entre as listas.

Para resolver isso, cada produto do pedido passa a ocupar uma linha própria na tabela associativa ITEM. Assim, os valores ficam separados e podem ser consultados com mais facilidade: pid, rid, qtd e preco.
Separar as listas em linhas resolve os grupos repetitivos; ainda é
necessário analisar as dependências para chegar às formas normais
seguintes.
3.2 Segunda Forma Normal (2FN)
Na relação
MATRICULA(matricula_aluno,codigo_curso,nome_aluno,nome_curso,situacao),
a chave candidata é (matricula_aluno,codigo_curso). Existem
dependências parciais: matricula_aluno → nome_aluno e
codigo_curso → nome_curso. Já situacao depende da combinação
completa.

A decomposição é: - EX_ALUNO(matricula_aluno PK, nome_aluno) -
EX_CURSO(codigo_curso PK, nome_curso) -
EX_MATRICULA(matricula_aluno FK, codigo_curso FK, situacao, PK(matricula_aluno,codigo_curso))

Com essa divisão, o nome do aluno fica na tabela de alunos, o nome do curso fica na tabela de cursos e a situação fica na tabela que relaciona os dois. A junção pelas chaves reconstrói os
dados sem repetir os nomes em cada matrícula.
3.3 Terceira Forma Normal (3FN)
Em PEDIDO_REDUNDANTE(pid,cid,nome,cidade,status), as dependências são
pid → cid,status e cid → nome,cidade. Logo, existe dependência
transitiva de pid para os dados do cliente por meio de cid.

Nesse caso, o melhor é deixar os dados do cliente em CLIENTE e os dados da compra em PEDIDO. Essa separação evita alguns problemas: - anomalia de
atualização: mudar o nome/cidade em vários pedidos; - anomalia de
inserção: não conseguir cadastrar um cliente sem pedido; - anomalia de
exclusão: apagar o último pedido e perder também os dados do cliente.
3.4 Boyce-Codd (BCNF)
Em ALOCACAO(aluno,disciplina,professor), as regras são
(aluno,disciplina) → professor e professor → disciplina. As chaves
candidatas são (aluno,disciplina) e (aluno,professor). Como todos os
atributos são primos, a relação atende à 3FN para essas dependências;
porém professor não é superchave, então professor → disciplina viola
BCNF.

A decomposição proposta é: -
EX_PROFESSOR_DISCIPLINA(professor,disciplina); -
EX_ALUNO_PROFESSOR(aluno,professor).

A interseção é professor, que determina a primeira relação, portanto a
decomposição é sem perda para instâncias válidas. Porém, a dependência
(aluno,disciplina) → professor não fica garantida apenas pelas
restrições locais: um aluno poderia ser associado a dois professores que
lecionam a mesma disciplina. É necessária validação adicional.
3.5 Projeto físico
Preços devem usar DECIMAL(10,2) para evitar imprecisão de ponto
flutuante. Chaves podem usar tipos inteiros compatíveis entre PK e FK.
Campos obrigatórios devem ser NOT NULL; charset e collation precisam
ser escolhidos de forma consistente para armazenar e comparar textos.
InnoDB foi utilizado por oferecer transações, FKs e bloqueios.
4. DDL, DML, filtros e ordenação
Durante as atividades, vimos que DDL é usado para criar ou modificar a estrutura do banco, com comandos como CREATE, ALTER e DROP. Já DML é usado para inserir, alterar e excluir registros, com INSERT, UPDATE e DELETE. SELECT é a consulta (muitas
vezes chamada didaticamente de DQL).
- AND exige que as duas condições sejam verdadeiras; OR aceita uma
  ou outra e normalmente retorna mais linhas.
- Antes de um UPDATE, é recomendado executar um SELECT com o mesmo
  WHERE para conferir quais linhas serão alteradas. Depois,
  ROW_COUNT() mostra quantas linhas foram afetadas.
- DELETE remove linhas; TRUNCATE esvazia a tabela; DROP remove a
  estrutura. TRUNCATE não aceita WHERE.
- IN compara com uma lista; BETWEEN verifica intervalo; LIKE
  procura padrões; IS NULL verifica ausência de valor. = NULL não
  substitui IS NULL.
- Para paginação estável, usar ORDER BY cidade,cid antes de
  LIMIT/OFFSET, pois cid desempata cidades iguais.
No MySQL, muitos comandos DDL provocam commit implícito. Portanto, não
se deve esperar que ROLLBACK recupere uma tabela removida por DROP.
5. JOINs, GROUP BY/HAVING e subconsultas
Considerando os dados iniciais do exercício, os resultados esperados são:
  Consulta                            Resultado esperado
  Clientes de Catalão                 Ana, Carla e Eva

  INNER JOIN cliente/pedido           5 linhas; Ana aparece em dois
pedidos

  Clientes com pedidos concluídos,    Ana/101, Bruno/103, Carla/104,
filtro no ON                        Diego/NULL e Eva/NULL

  Mesmo filtro no WHERE               Ana/101, Bruno/103 e Carla/104

  Cliente sem pedido                  Eva

  Pedidos concluídos com total acima  Pedido 104 = R$ 1.130,00; pedido
de 500                              103 = R$ 980,00

  Total dos pedidos concluídos        3 pedidos, 7 itens e R$ 2.420,00
Ticket médio dos concluídos         R$ 806,67
Na prática, o INNER JOIN mostra somente os registros que possuem correspondência nas duas tabelas. Já o LEFT JOIN mantém todos os registros da tabela da esquerda, mesmo quando não encontra uma correspondência na outra. Em
uma junção externa, colocar o filtro da tabela da direita no WHERE
pode eliminar as linhas sem correspondência; colocá-lo no ON preserva
essas linhas.

WHERE filtra linhas antes do agrupamento; HAVING filtra os grupos
depois do GROUP BY. EXISTS verifica se a subconsulta retorna alguma
linha; IN compara com os valores retornados. NOT EXISTS é uma opção
segura para procurar ausência de correspondência; NOT IN pode ter
resultado inesperado se a subconsulta retornar NULL.

Produtos nunca vendidos em pedidos concluídos:
SELECT p.rid, p.descricao
FROM PRODUTO AS p
WHERE NOT EXISTS (
    SELECT 1
    FROM ITEM AS i
    JOIN PEDIDO AS ped ON ped.pid = i.pid
    WHERE i.rid = p.rid
      AND ped.status = 'CONCLUIDO'
)
ORDER BY p.rid;
Essa consulta é diferente de procurar produtos que nunca aparecem em
qualquer ITEM, pois um produto pode ter sido vendido em pedido pendente
e ainda assim nunca ter aparecido em pedido concluído.

O ticket médio deve ser calculado totalizando primeiro os itens de cada
pedido e depois aplicando AVG aos totais dos pedidos. Fazer média
diretamente dos valores das linhas calcula outra medida.

Na álgebra relacional: seleção corresponde ao filtro (σ), projeção à
escolha de colunas (π), junção combina relações (⋈) e diferença
retorna elementos de uma relação que não aparecem na outra (−). A
álgebra clássica trabalha com conjuntos; SQL normalmente preserva
duplicatas, salvo uso de DISTINCT.
6. SQL na aplicação e recursos complementares
No código Python, os valores são enviados usando parâmetros do driver (%s), separados do comando SQL. Assim, uma entrada como "' OR 1=1 -- " é
tratada como texto, não como parte da instrução. Isso reduz o risco de
injeção SQL.

CTE organiza uma consulta em etapas nomeadas. CASE cria condições,
COALESCE substitui valores nulos, UNION combina resultados removendo
duplicatas e UNION ALL mantém duplicatas. Funções de janela calculam
valores relacionados a um conjunto de linhas sem reduzir tudo a uma
linha por grupo, diferentemente de um GROUP BY.

O programa consegue conversar com o banco por meio de uma API ou driver. Uma procedure é
uma rotina armazenada no banco, chamada pelo cliente. DELIMITER é uma
instrução do cliente MySQL para reconhecer o fim do bloco; não é uma
instrução SQL comum enviada ao servidor.

Filtros opcionais e paginação devem continuar usando parâmetros para
valores. Nomes de colunas não podem ser enviados como placeholders; se a
ordenação for dinâmica, deve ser escolhida de uma lista permitida.
7. Views, triggers e privilégios
A view V_VENDAS_CONCLUIDAS apresenta identificadores e totais dos
pedidos concluídos, sem expor CPF ou endereço. Uma view comum armazena a
definição da consulta, não uma cópia dos dados.

O trigger AFTER UPDATE registra alterações de saldo usando OLD e
NEW. Como a tabela de auditoria usa InnoDB, a auditoria participa da
mesma transação: se a atualização sofrer ROLLBACK, o registro de
auditoria também será desfeito. Por isso, essa auditoria não registra de
forma durável uma tentativa que foi cancelada.

CHECK é indicado para regras simples sobre valores; trigger permite
ações adicionais em resposta a eventos; validação na aplicação pode
tratar regras de negócio, mas precisa ser coordenada com transações e
bloqueios.

A view usa SQL SECURITY DEFINER: os privilégios do definidor autorizam
o acesso às tabelas subjacentes. Em produção, é melhor usar um definidor
dedicado com poucos privilégios. DEFINER usa os privilégios do criador
definido; INVOKER usa os privilégios do usuário que consulta.

A conta restrita deve ter apenas os acessos necessários: leitura de
produtos e da view, sem acesso direto a dados pessoais. Autenticação
identifica o usuário; autorização define o que ele pode fazer. Devem ser
aplicados privilégio mínimo, revisão periódica, proteção de conexão e
rotação de credenciais. Não publicar senhas nem o arquivo .env.

Resultado observado dos testes de permissões: preencher com a saída
real dos comandos de SHOW GRANTS, consulta à view e tentativa negada
de leitura do CPF.
8. ACID e controle de concorrência
No exercício de reserva de estoque, a ideia é atualizar a quantidade disponível e registrar a reserva como uma única operação. O script usa atualização condicional,
verifica ROW_COUNT(), insere a reserva e confirma com COMMIT; em
caso de falha, executa ROLLBACK.
- Atomicidade: saldo e reserva são confirmados juntos ou desfeitos
  juntos.
- Consistência: as regras declaradas e de negócio continuam
  válidas; ACID não cria regras que não foram implementadas.
- Isolamento: o nível de isolamento e os bloqueios controlam a
  interferência entre transações.
- Durabilidade: após COMMIT confirmado, os dados devem
  sobreviver conforme as garantias e configurações do mecanismo e do
  armazenamento.
O script de reserva não é idempotente: repetir uma chamada concluída
cria outra reserva. Idempotência exige uma chave ou regra adicional para
reconhecer repetição.
8.1 Experimentos de concorrência
Os cenários abaixo descrevem o comportamento esperado pelo roteiro.
Preencher a coluna de resultado observado com os valores e mensagens
realmente obtidos nas sessões A e B.
  Cenário           Comportamento esperado     Causa             Correção
  Leitura suja      Em READ UNCOMMITTED, B     Leitura de dado   Usar READ
pode ler 99 antes do       ainda não         COMMITTED ou nível
rollback de A; depois lê   confirmado.       mais restritivo.
10. Em READ COMMITTED, não
lê a alteração não
confirmada.                                  

  Não repetível     Em READ COMMITTED, A pode  Cada leitura pode Usar REPEATABLE
ler 10 e depois 15 após B  observar um       READ quando a
confirmar. Em REPEATABLE   estado confirmado operação exigir
READ, leituras             diferente.        snapshot estável.
consistentes comuns mantêm
o snapshot.                                  

  Fantasma          Em READ COMMITTED, uma     Nova linha passa  Snapshot
nova linha pode aparecer   a satisfazer o    consistente ou
na segunda consulta. Em    filtro.           bloqueio de
REPEATABLE READ, a leitura                   intervalo quando
consistente comum mantém o                   apropriado.
snapshot.                                    

  Atualização       Duas sessões leem 10 e     Cálculo feito     Atualização
perdida           ambas gravam 9; uma        pela aplicação    atômica, por
atualização se perde.      com leitura       exemplo
antiga.           saldo=saldo-1,
com condição de
saldo suficiente.

  Bloqueio          B aguarda enquanto A       A mantém bloqueio Transações curtas,
mantém                     exclusivo na      ordem consistente
SELECT ... FOR UPDATE;   linha.            de locks e
prossegue após A confirmar                   timeout/retry
ou desfazer.                                 controlado.
Deadlock          Cada sessão bloqueia uma   Ordem inversa de  Adquirir locks
linha e espera pela linha  aquisição dos     sempre na mesma
da outra; o InnoDB escolhe bloqueios.        ordem e repetir a
uma vítima.                                  transação vítima
com limite.
Starvation é o adiamento repetido de uma transação sem necessariamente
existir um ciclo de espera. Pode ser reduzido com limites de espera,
monitoramento e política de repetição. MVCC mantém versões dos registros
para que leituras consistentes usem snapshots; isso não significa que
toda consulta seja livre de bloqueios.

Para completar com os testes: registrar estado inicial, sequência A/B, valores
lidos, mensagens de espera/erro, vítima do deadlock e saída de
SHOW ENGINE INNODB STATUS. Não afirmar que um cenário foi observado
sem executar as duas sessões.
9. Índices e funcionamento interno
O roteiro cria 100.000 pedidos sintéticos em nf3_lab.PEDIDO_MASSA e
compara o plano antes e depois do índice composto
(cid,status,criado_em,id).

O índice pode deixar algumas consultas mais rápidas porque ajuda o MySQL a encontrar os registros sem precisar percorrer a tabela inteira. Por outro lado, ele ocupa espaço e também precisa ser atualizado quando fazemos INSERT, UPDATE ou DELETE. A ordem das colunas
importa: o índice composto é mais útil para consultas que filtram pelas
colunas iniciais, seguindo o prefixo à esquerda. Um índice não melhora
todas as consultas; em tabelas pequenas, uma varredura pode ser mais
barata.

EXPLAIN mostra o plano estimado; EXPLAIN ANALYZE executa a consulta
e apresenta medições reais. Consultas quentes e frias devem ser
comparadas com cuidado, pois abrir outro cliente não limpa o buffer pool
do servidor.

Comparação antes e depois do índice: preencher com o EXPLAIN ANALYZE real,
incluindo tipo de acesso, linhas estimadas/reais, ordenação e tempo. Não
inventar percentual de ganho.
9.1 Redo, undo, WAL, buffer pool e binlog
- Redo: permite refazer alterações necessárias durante a
  recuperação.
- Undo: permite desfazer alterações e manter versões anteriores
  usadas pelo MVCC.
- Buffer pool: mantém páginas de dados e índices em memória; pode
  conter páginas ainda não gravadas no disco.
- Binlog: registra eventos usados, entre outras funções, em
  replicação e recuperação até um ponto no tempo; não é o mesmo que
  redo.
- Checkpoint: acompanha o avanço da gravação de páginas e
  influencia o trabalho de recuperação.
WAL significa que o log necessário deve ser persistido antes da página
correspondente. Isso não significa gravar todas as páginas alteradas no
disco em cada COMMIT. Shadow paging é uma estratégia alternativa de
recuperação e não deve ser apresentada como o mecanismo padrão do
InnoDB.

Uma reinicialização limpa do contêiner não simula uma queda de energia.
Portanto, não declarar recuperação de falha abrupta validada apenas por
reiniciar o banco.
10. Backup, recuperação e continuidade
Nesta parte, o backup é feito do banco loja_cerrado. O arquivo gerado (dump) guarda os dados e a estrutura para permitir a restauração em outra base, sem precisar apagar o banco original.

Na carga original, a restauração deve conter 5 clientes, 9 itens e soma
geral SUM(qtd*preco) = 4220,00, considerando todos os estados. Esse
valor é diferente do faturamento dos pedidos concluídos, que é R$
2.420,00.

O checksum verifica a integridade do arquivo de backup, mas não prova
sozinho que todo o conteúdo restaurado é semanticamente igual à origem.
Para validar, comparar contagens, chaves e valores relevantes nas duas
bases.

O teste adicional consiste em fazer backup, inserir e confirmar um
registro de teste na origem, restaurar o backup anterior e verificar que
a cópia não contém o novo registro. Depois, remover o registro de teste
da origem de forma controlada.

RPO é a quantidade máxima de dados/tempo que se aceita perder; RTO é o
tempo desejado para recuperar o serviço. Para este laboratório, as metas
devem ser definidas pela equipe e identificadas como propostas, não como
medições.

Uma estratégia adequada inclui cópia externa ou isolada, controle de
acesso, criptografia, retenção e teste periódico de restauração. Para
recuperação point-in-time, é necessário um backup consistente e a
sequência de binlogs correspondente. O dump sozinho não configura PITR.

Resultado observado: preencher com nome do arquivo, checksum, nome
da base restaurada, contagens comparadas e tempo medido. Não afirmar
equivalência sem realizar a comparação.
11. Projeto físico e administração integrada
As decisões físicas principais são: tipos compatíveis entre PK e FK;
DECIMAL(10,2) para valores monetários; NOT NULL para campos
obrigatórios; charset/collation consistentes; InnoDB para transações e
integridade; índices escolhidos a partir das consultas frequentes e dos
planos observados.

A matriz de permissões deve separar: - consulta/relatório: acesso
somente às colunas e views necessárias; - operação de estoque: leitura e
atualização controlada do estoque; - administração: DDL, usuários,
permissões e manutenção.

Para finalizar um pedido, a validação de existência de pelo menos um
item e a mudança de status precisam ocorrer na mesma transação. A sessão
deve bloquear o pedido antes de validar os itens; operações que removem
ou alteram itens devem seguir a mesma ordem de bloqueio. Assim, evita-se
que outra sessão esvazie o pedido entre a verificação e a conclusão.

Código e locks do desafio integrador: registrar a implementação
realmente executada e a ordem de bloqueios adotada. A estratégia acima é
uma proposta de implementação, não uma medição.
12. Bancos distribuídos e modelos não convencionais
12.1 Particionamento e réplica assíncrona
O particionamento horizontal divide os registros em grupos. No exercício, usamos a regra cid % 2 para separar os clientes em partições diferentes. Replicação mantém cópias dos dados de uma partição.

Na réplica assíncrona, uma alteração pode aparecer primeiro no primário
e só depois na réplica. Por isso, uma leitura imediatamente após a
escrita pode retornar um valor antigo. Para leitura após escrita,
pode-se consultar o primário ou aguardar a confirmação de propagação.

Pedidos e itens podem ser colocados junto ao cliente para facilitar
consultas locais; produtos compartilhados podem exigir referência entre
partições ou cópias controladas. Um total global de vendas exige somar
resultados de todas as partições disponíveis. Se uma partição estiver
indisponível, o resultado deve ser identificado como parcial.

Uma transação local não garante atomicidade entre duas partições. Duas
fases (2PC) coordenam confirmação, mas têm custo e podem manter recursos
bloqueados; compensações são outra estratégia, com semântica diferente.
Particionamento interno de tabela em um servidor não é automaticamente
sharding entre servidores.

Limitação: labs/distribuido.py é uma simulação em arquivos locais.
Não mede rede, consenso, failover ou transações distribuídas reais.
12.2 Banco orientado a objetos
O ZODB persiste objetos Python com identidade e referências. O exemplo
cria um cliente PJ e dois pedidos que apontam para o mesmo objeto. Ao
executar novamente, é possível abrir o armazenamento e observar os
objetos persistidos. A segunda execução demonstra persistência entre
execuções; rollback desfaz alterações ainda não confirmadas.

Uma classe Python, um ORM ou um JSON serializado não transforma, por si
só, um banco relacional em banco orientado a objetos. O armazenamento
local do exercício também não é uma implantação distribuída e deve ser
aberto por um processo por vez.
12.3 Documentos JSON e grafos
O MySQL permite armazenar documentos em campos JSON e consultar relações
de grafo por CTE recursiva. Isso demonstra recursos de representação e
consulta, mas não transforma o MySQL em um banco documental ou de grafos
nativo.

Um catálogo com atributos variáveis pode ser representado como documento
JSON. Uma rede de recomendações pode ser representada por vértices e
arestas. Em ambos os casos, é preciso avaliar integridade, redundância,
consultas e evolução dos dados. Se o grafo tiver ciclos, a consulta deve
impedir revisitas, não depender apenas de limite de profundidade.
12.4 Chave-valor com Redis
Redis armazena valores associados a chaves e permite operações rápidas
por chave, decrementos e expiração. No exercício, SET, GET, DECRBY
e TTL demonstram essas operações. A chave de saldo do Redis é didática
e não atualiza o estoque do MySQL. Não se deve manter dois saldos como
fontes concorrentes da verdade sem uma estratégia de consistência.
12.5 Comparação dos modelos
  Modelo                  Estrutura principal     Ponto de análise
  Relacional              Tabelas, chaves e       Integridade e junções
relacionamentos         

  Orientado a objetos     Objetos persistentes e  Identidade e
referências             hierarquias

  Documental              Documentos com          Dados agregados e
atributos variáveis     evolução

  Chave-valor             Chave associada a um    Acesso direto e
valor                   expiração

  Grafo                   Vértices e arestas      Travessia de
relacionamentos
Distribuído             Dados/serviços em       Particionamento,
vários nós              réplica e coordenação
Distribuído não é uma categoria oposta a relacional ou documental:
diferentes modelos podem ser distribuídos. NoSQL também não significa
ausência de transações ou de esquema.
13. Limitações, evidências e autoria
Este relatório separa: - Medição: resultado obtido por comando ou
script no Codespace, com saída registrada. - Simulação:
comportamento demonstrado em arquivos locais ou ambiente didático. -
Proposta: estratégia sugerida, ainda não validada por execução.

Devem ser anexadas ou mantidas em evidencias/ as saídas necessárias:
versões, dependências, consultas, planos de execução, concorrência,
permissões e restauração. Antes de publicar, revisar os arquivos e
remover credenciais. Não anexar .env, senhas ou informações de acesso.

O que ainda falta conferir antes de entregar: preencher hash do commit;
confirmar os resultados dos testes de especialização; completar os
valores observados das seis experiências de concorrência; anexar os
planos antes/depois do índice; registrar checksum, comparação e tempo de
restauração; registrar as execuções de distribuição, ZODB, JSON/grafo e
Redis que foram efetivamente realizadas.
