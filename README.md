# Banco de Dados – LOJA (Triggers)

Este projeto define o banco de dados `LOJA` com foco em praticar **triggers** em SQL, usando tabelas de usuários, produtos e vendas.

## Estrutura básica

- **USUARIO**  
  Armazena usuários do sistema: `IDUSUARIO`, `NOME`, `LOGIN`, `SENHA`.

- **BKP_USUARIO**  
  Guarda backup de usuários excluídos: `IDBACKUP`, `IDUSUARIO`, `NOME`, `LOGIN`.

- **PRODUTO**  
  Cadastro de produtos com controle de estoque: `IDPRODUTO`, `DESCRICAO`, `ESTOQUE`.

- **VENDA**  
  Registra vendas de produtos: `IDVENDA`, `FKPRODUTO`, `QUANTIDADE`, com FK para `PRODUTO`.

## Triggers criadas

1. **`trg_backup_usuario` – AFTER DELETE ON USUARIO**  
   - Sempre que um usuário é apagado, os dados antigos (`OLD`) são inseridos na tabela `BKP_USUARIO`.  
   - Serve como histórico/backup de exclusões.

2. **`trg_credito_estoque` – AFTER INSERT ON VENDA**  
   - Ao inserir uma venda, diminui o campo `ESTOQUE` do produto correspondente (`ESTOQUE = ESTOQUE - NEW.QUANTIDADE`).

3. **`trg_debito_estoque` – AFTER DELETE ON VENDA**  
   - Ao excluir uma venda, devolve a quantidade ao estoque (`ESTOQUE = ESTOQUE + OLD.QUANTIDADE`).

## Dados de teste

Foram inseridos usuários e produtos de exemplo, executados deletes e inserts em `USUARIO` e `VENDA` para verificar:

- Preenchimento automático da tabela `BKP_USUARIO` após exclusão de usuário.  
- Atualização automática do estoque de produtos após criar ou excluir vendas.
