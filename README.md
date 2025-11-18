# trigger-contrato
Exemplo de triggers de insert, update e delete para contratos

Se o usuário administrador do banco (usuário) estiver fazendo a operação insert,update ou delete, descarta o log
Para outros, grava na tabela de log, mantendo o histórico dos contratos

```SQL
IF NOT EXISTS (SELECT 1 FROM sys.tables WHERE name = 'AlunoContratoLog' AND schema_id = SCHEMA_ID('dbo'))
BEGIN
    CREATE TABLE [dbo].[AlunoContratoLog] (
        [ID] INT IDENTITY(1,1) PRIMARY KEY,
        [Acao] VARCHAR(1), -- (I)NSERT, (U)PDATE, (D)ELETE
        [Data] DATETIME DEFAULT GETDATE(),
        [IDContratoAluno] INT,
        [LoginUsuario] VARCHAR(50),
        [IpAdress] VARCHAR(500),
        [IDCursosAluno] BIGINT,
        [Numero] VARCHAR(50),
        [DataEmissao] DATETIME,
        [DataAssinatura] DATETIME,
        [Situacao] VARCHAR(10),
        [IdCodigoFinanceiro] BIGINT,
        [Renovavel] TINYINT,
        [DataAceite] DATETIME,
        [Login] VARCHAR(50),
        [LocalSistema] INT
    );
END;
GO

CREATE OR ALTER TRIGGER trgInsertContratoCursosAluno
ON [dbo].[ContratoCursosAluno]
AFTER INSERT
AS
BEGIN
	IF (SELECT COUNT(1) FROM inserted where SYSTEM_USER <> 'usuario') > 0
	BEGIN
		INSERT INTO [dbo].[AlunoContratoLog] (
			IDContratoCursosAluno, Acao, LoginUsuario, IpAdress, idCursosAluno, Numero, DataEmissao,
			DataAssinatura, Situacao, IdCodigoFinanceiro, Renovavel,
			DataAceite, Login, LocalSistema
		)
		SELECT 
			IDContratoCursosAluno, 'I', LoginUsuario, IpAdress, idCursosAluno, Numero, DataEmissao,
			DataAssinatura, Situacao, IdCodigoFinanceiro, Renovavel,
			DataAceite, Login, LocalSistema
		FROM INSERTED
	END
END
GO

CREATE OR ALTER TRIGGER trgUpdateContratoCursosAluno
ON [dbo].[ContratoCursosAluno]
AFTER UPDATE
AS
BEGIN
	IF ((SELECT COUNT(1) FROM inserted where SYSTEM_USER <> 'usuario')+(SELECT COUNT(1) FROM deleted  where SYSTEM_USER <> 'usuario') ) > 0
	BEGIN
		INSERT INTO [dbo].[AlunoContratoLog] (
			IDContratoCursosAluno, Acao, LoginUsuario, IpAdress, idCursosAluno, Numero, DataEmissao,
			DataAssinatura, Situacao, IdCodigoFinanceiro, Renovavel,
			DataAceite, Login, LocalSistema
		)
		SELECT 
			IDContratoCursosAluno, 'U', LoginUsuario, IpAdress, idCursosAluno, Numero, DataEmissao,
			DataAssinatura, Situacao, IdCodigoFinanceiro, Renovavel,
			DataAceite, Login, LocalSistema
		FROM INSERTED
	END
END
GO

CREATE OR ALTER TRIGGER trgDeleteContratoCursosAluno
ON [dbo].[ContratoCursosAluno]
AFTER DELETE
AS
BEGIN
	IF (SELECT COUNT(1) FROM deleted where SYSTEM_USER <> 'usuario') > 0
	BEGIN
		INSERT INTO [dbo].[AlunoContratoLog] (
			IDContratoCursosAluno, Acao, LoginUsuario, IpAdress, idCursosAluno, Numero, DataEmissao,
			DataAssinatura, Situacao, IdCodigoFinanceiro, Renovavel,
			DataAceite, Login, LocalSistema
		)
		SELECT 
			IDContratoCursosAluno, 'D', LoginUsuario, IpAdress, idCursosAluno, Numero, DataEmissao,
			DataAssinatura, Situacao, IdCodigoFinanceiro, Renovavel,
			DataAceite, Login, LocalSistema
		FROM DELETED
	END
END
GO
