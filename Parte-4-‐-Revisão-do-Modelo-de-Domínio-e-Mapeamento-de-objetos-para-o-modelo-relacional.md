# 1) Diagrama de Classes de domínio revisado
As revisões/alterações foram feitas do modelo de domínio da atividade parte 2.
<br>Antes: https://github.com/R3nanHorochk/PS_REDE_-_SOCIAL/wiki/Parte-1-e-2#diagrama-de-classe-de-dom%C3%ADnio-para-caso-de-uso-solicita-afilia%C3%A7%C3%A3o   
## Caso uso 1: Solicita afiliação <br>
<img width="1079" height="711" alt="image" src="https://github.com/user-attachments/assets/d29a3b4e-f22b-455e-b206-55a9d3811a5b" /><br>


## Caso uso 2: Aprova afiliação <br>
<img width="1108" height="732" alt="image" src="https://github.com/user-attachments/assets/8300ae8b-b902-4416-8ed9-f055a1b4ecb2" />


# 2) Modelo entidade relacionamento originado do Mapeamento de Objetos para o Modelo Relacional

<img width="2326" height="1167" alt="MER_dominio" src="https://github.com/user-attachments/assets/b575fac9-90a9-4b48-9b1d-a6f7fedb8dd9" />


# 3) Script de Construção do Banco de dados correspondente ao MER
````
/* Lógico_1: */

CREATE TABLE perfil (
    nomeCompleto string,
    profissao string,
    nacionalidade string,
    idPerfil INT,
    idCandidato INT,
    fk_Entidade_idCandidato INT,
    PRIMARY KEY (idPerfil, idCandidato)
);

CREATE TABLE itemAceite (
    idItemAceite int PRIMARY KEY,
    descricao string,
    fk_AceiteTermo_idCandidato INT,
    fk_AceiteTermo_idAceite INT
);

CREATE TABLE habilidade (
    habilidade string,
    idCandidato INT,
    idHabilidade INT,
    fk_Entidade_idCandidato INT,
    PRIMARY KEY (idCandidato, idHabilidade)
);

CREATE TABLE interesse (
    Interesse string,
    idCandidato INT,
    idInteresse INT,
    fk_Entidade_idCandidato INT,
    PRIMARY KEY (idCandidato, idInteresse)
);

CREATE TABLE endereco (
    Local string,
    idCandidato INT,
    idEndereco INT,
    fk_Entidade_idCandidato INT,
    PRIMARY KEY (idCandidato, idEndereco)
);

CREATE TABLE Email (
    email string,
    idCandidato INT,
    idEmail INT,
    fk_Entidade_idCandidato INT,
    PRIMARY KEY (idCandidato, idEmail)
);

CREATE TABLE validacao (
    status boolean
);

CREATE TABLE mensagem_notificacao (
    dataHora date,
    Conteudo string,
    StatusEnvio boolean
);

CREATE TABLE Entidade (
    idCandidato INT PRIMARY KEY,
    Entidade_TIPO INT
);

CREATE TABLE AceiteTermo (
    idCandidato INT,
    idAceite INT,
    fk_Entidade_idCandidato INT,
    PRIMARY KEY (idCandidato, idAceite)
);

CREATE TABLE Termo (
    idTermo int PRIMARY KEY,
    fk_Entidade_idCandidato INT
);

CREATE TABLE ItemTermo (
    idItemTermo int PRIMARY KEY,
    descricao string,
    fk_Termo_idTermo int
);

CREATE TABLE Afiliacao (
    idAfiliacao int PRIMARY KEY,
    fk_Entidade_idCandidato INT,
    fk_AceiteTermo_idCandidato INT,
    fk_AceiteTermo_idAceite INT,
    fk_Termo_idTermo int
);

CREATE TABLE anexaCertidao (
    fk_Entidade_idCandidato INT
);

CREATE TABLE recebe (
    fk_Entidade_idCandidato INT
);

CREATE TABLE faz (
);

CREATE TABLE realiza (
    fk_Email_idCandidato INT,
    fk_Email_idEmail INT
);
 
ALTER TABLE perfil ADD CONSTRAINT FK_perfil_2
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE CASCADE;
 
ALTER TABLE itemAceite ADD CONSTRAINT FK_itemAceite_2
    FOREIGN KEY (fk_AceiteTermo_idCandidato, fk_AceiteTermo_idAceite)
    REFERENCES AceiteTermo (idCandidato, idAceite)
    ON DELETE SET NULL;
 
ALTER TABLE habilidade ADD CONSTRAINT FK_habilidade_2
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE CASCADE;
 
ALTER TABLE interesse ADD CONSTRAINT FK_interesse_2
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE CASCADE;
 
ALTER TABLE endereco ADD CONSTRAINT FK_endereco_2
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE RESTRICT;
 
ALTER TABLE Email ADD CONSTRAINT FK_Email_2
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE CASCADE;
 
ALTER TABLE AceiteTermo ADD CONSTRAINT FK_AceiteTermo_2
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE CASCADE;
 
ALTER TABLE Termo ADD CONSTRAINT FK_Termo_2
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE RESTRICT;
 
ALTER TABLE ItemTermo ADD CONSTRAINT FK_ItemTermo_2
    FOREIGN KEY (fk_Termo_idTermo)
    REFERENCES Termo (idTermo)
    ON DELETE SET NULL;
 
ALTER TABLE Afiliacao ADD CONSTRAINT FK_Afiliacao_2
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE CASCADE;
 
ALTER TABLE Afiliacao ADD CONSTRAINT FK_Afiliacao_3
    FOREIGN KEY (fk_AceiteTermo_idCandidato, fk_AceiteTermo_idAceite)
    REFERENCES AceiteTermo (idCandidato, idAceite)
    ON DELETE CASCADE;
 
ALTER TABLE Afiliacao ADD CONSTRAINT FK_Afiliacao_4
    FOREIGN KEY (fk_Termo_idTermo)
    REFERENCES Termo (idTermo)
    ON DELETE CASCADE;
 
ALTER TABLE anexaCertidao ADD CONSTRAINT FK_anexaCertidao_1
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE SET NULL;
 
ALTER TABLE recebe ADD CONSTRAINT FK_recebe_1
    FOREIGN KEY (fk_Entidade_idCandidato)
    REFERENCES Entidade (idCandidato)
    ON DELETE SET NULL;
 
ALTER TABLE realiza ADD CONSTRAINT FK_realiza_1
    FOREIGN KEY (fk_Email_idCandidato, fk_Email_idEmail)
    REFERENCES Email (idCandidato, idEmail)
    ON DELETE SET NULL;
````