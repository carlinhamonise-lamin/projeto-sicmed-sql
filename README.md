# SICMED — Sistema Integrado de Clínica Médica
Documentação técnica e guia de execução do banco de dados relacional do SICMED, normalizado até a Terceira Forma Normal (3FN).

## Ambiente utilizado
Como tive problemas técnicos para instalar o MySQL Workbench ou o pgAdmin no meu notebook, utilizei o DB Fiddle online no navegador com o SGBD MySQL v9 para criar as tabelas e testar os scripts SQL. Os códigos foram salvos localmente em arquivos `.sql`.
Para reproduzir os testes, basta acessar o DB Fiddle pelo navegador com internet e selecionar o MySQL v9.

## 1. Descrição do Minimundo
O conceito do projeto SICMED é uma plataforma de prontuário médico eletrônico, cujo público-alvo são médicos e secretárias de consultório médico. O principal propósito do sistema é manter o histórico clínico do paciente, facilitar o agendamento e oferecer alertas de interações medicamentosas durante a prescrição, preservando a integridade referencial e evitando redundâncias ou anomalias:

* Cadastros e catálogos base: `PACIENTE`, `MEDICO`, `SECRETARIA` e `MEDICAMENTO`.
* Atendimento e evolução clínica: `CONSULTA` registra o agendamento/atendimento e `PRONTUARIO` armazena o histórico clínico vinculado à consulta, evitando dependências transitivas.
* Prescrição e interação medicamentosa (eixo central): `PRESCRICAO` agrupa a receita a partir do prontuário, `ITEM_PRESCRICAO` trata o relacionamento N:M com `MEDICAMENTO` (posologia, alertas e justificativa) e `INTERACAO_MEDICAMENTOSA` sustenta os alertas entre pares de medicamentos (`id_medicamento_a` e `id_medicamento_b`) durante a prescrição.
* Regras de integridade: Chaves primárias (`PK`), chaves estrangeiras (`FK`), unicidade (`cpf`, `crm`, `login`) e obrigatoriedade (`NOT NULL`) impedem registros órfãos ou inconsistentes.

## 2. Ordem de Execução dos Scripts
Execute os blocos na sequência abaixo para respeitar as dependências entre tabelas pai e filhas:
1. Criação do esquema (DDL — `CREATE TABLE`): No painel esquerdo (`Schema SQL`) do DB Fiddle, crie as tabelas na ordem: `PACIENTE`, `MEDICO`, `SECRETARIA`, `CONSULTA`, `PRONTUARIO`, `MEDICAMENTO`, `PRESCRICAO`, `ITEM_PRESCRICAO` e `INTERACAO_MEDICAMENTOSA`. Clique em Run e confirme a criação sem erros.
2. Carga inicial de dados (DML — `INSERT`): No painel direito do DB Fiddle, popule primeiro as entidades independentes (`PACIENTE`, `MEDICO`, `SECRETARIA`, `MEDICAMENTO`) e, em seguida, as dependentes (`CONSULTA`, `PRONTUARIO`, `PRESCRICAO`, `ITEM_PRESCRICAO`, `INTERACAO_MEDICAMENTOSA`).
3. Consultas exploratórias (DML — `SELECT`): Execute os `SELECT` com `INNER JOIN`, `WHERE`, `ORDER BY` e `LIMIT` para validar agenda, prontuários/CID-10, itens prescritos com alerta e interações medicamentosas.
4. Atualizações condicionais (DML — `UPDATE`): Execute os comandos `UPDATE` sempre filtrando com `WHERE` (`id_consulta`, `crm` e `id_item_prescricao`) e confira os valores alterados via `SELECT`.

5. Exclusões controladas (DML — `DELETE`): Execute os comandos `DELETE` com `WHERE` preciso apenas em registros sem dependências filhas que causem órfãos (`INTERACAO_MEDICAMENTOSA`, `ITEM_PRESCRICAO` e `CONSULTA` elegível), verificando o resultado com `SELECT`.
