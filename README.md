# REDUÇÃO DOS CUSTOS EM FARMÁCIA COM AWS
# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 04/08/2025<br>
Empresa: Abstergo Industries<br>
Responsável: Thiago Freitas

## Introdução
Este relatório apresenta o processo de implementação de soluções AWS na Farmácia Vida Saudável, conduzido por Thiago Freitas. O principal objetivo foi selecionar três ferramentas da AWS com alto potencial de reduzir custos operacionais, automatizar tarefas manuais e garantir maior segurança e eficiência nas operações. A aplicação dessas soluções visa a modernização da infraestrutura da farmácia, contribuindo para maior agilidade nos serviços e melhor atendimento ao cliente.

## Descrição do Projeto
O projeto foi dividido em três etapas principais, cada uma correspondendo à implementação de um serviço AWS estratégico para otimização de recursos. A seguir, são descritas as etapas do projeto:

<b>Etapa 1:</b>
- Nome da ferramenta: AWS Lambda

- Foco da ferramenta: O AWS Lambda permite executar códigos em resposta a eventos sem necessidade de provisionar ou gerenciar servidores. Cobra apenas pelo tempo de execução, eliminando custos com infraestrutura ociosa.

- Descrição de caso de uso:
A farmácia implementou o AWS Lambda para automatizar o envio de alertas de medicamentos em estoque baixo. Quando um item atinge o limite mínimo cadastrado no banco de dados, um evento é disparado e o Lambda envia automaticamente uma notificação por e-mail para o setor de compras.
Além disso, o Lambda também é utilizado para gerar relatórios semanais de vendas e disponibilizá-los automaticamente em um bucket S3.
Essa automação elimina tarefas repetitivas, reduz custos com pessoal e aumenta a agilidade na tomada de decisões.

<b>Etapa 2:</b> 
- Nome da ferramenta: Amazon RDS (Relational Database Service)

- Foco da ferramenta: O Amazon RDS gerencia bancos de dados relacionais com alta disponibilidade, backups automáticos e escalabilidade sob demanda. Reduz custos operacionais e complexidade na manutenção de servidores de banco de dados.

- Descrição de caso de uso:
A farmácia migrou seu sistema de gestão de vendas e controle de estoque, anteriormente instalado localmente, para uma instância do Amazon RDS com banco de dados PostgreSQL.
O serviço fornece alta disponibilidade e backups automáticos, garantindo a integridade dos dados mesmo em caso de falhas.
Além disso, com escalabilidade vertical e horizontal, é possível ajustar o desempenho conforme o volume de dados, evitando gastos com infraestrutura superdimensionada.


- Nome da ferramenta: AWS Backup

- Foco da ferramenta: O AWS Backup automatiza e centraliza o backup de dados de diversos serviços da AWS, garantindo segurança, conformidade e economia, ao mesmo tempo em que reduz riscos de perda de dados.

- Descrição de caso de uso:
A farmácia adotou o AWS Backup para proteger os dados sensíveis de clientes, receitas e histórico de compras armazenados no Amazon RDS e em pastas críticas no Amazon S3.
Foi definida uma política de backup diário automático com retenção de 30 dias.
Com isso, eliminou-se a necessidade de gerenciamento manual de backups, e garantiu-se que os dados estivessem protegidos contra exclusões acidentais ou falhas técnicas.



## Conclusão
A implementação das ferramentas AWS na Farmácia Vida Saudável proporcionou ganhos diretos em eficiência operacional e redução de custos. A automação com Lambda eliminou tarefas manuais, o RDS garantiu estabilidade e escalabilidade no banco de dados, e o AWS Backup trouxe mais segurança com gestão automatizada de cópias de segurança.
Recomenda-se a continuidade no uso dessas soluções e a avaliação de novas tecnologias AWS, como monitoramento com Amazon CloudWatch e entrega de conteúdo com Amazon CloudFront, para futuras melhorias.


## Anexos
- Código da função Lambda de alerta de estoque
- Diagrama da arquitetura com RDS e sistema de vendas
- Política de backup e plano de recuperação com AWS Backup
<br>
Assinatura do Responsável pelo Projeto:

Thiago Freitas
