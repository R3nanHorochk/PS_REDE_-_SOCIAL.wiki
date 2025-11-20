# 1) Diagrama de Classes de domínio revisado
As revisões/alterações foram feitas do modelo de domínio da atividade parte 2.
<br>Antes: https://github.com/R3nanHorochk/PS_REDE_-_SOCIAL/wiki/Parte-1-e-2#diagrama-de-classe-de-dom%C3%ADnio-para-caso-de-uso-solicita-afilia%C3%A7%C3%A3o   
## Caso uso 1: Solicita afiliação <br>

<img width="1178" height="928" alt="image" src="https://github.com/user-attachments/assets/dc1ba843-b39c-4aca-acf8-d71c1f319f61" />



## Caso uso 2: Aprova afiliação <br>
<img width="1192" height="881" alt="image" src="https://github.com/user-attachments/assets/8c939863-07fc-42c6-b18a-c6b4ef164313" />

## Diagramas de ambos casos unidos: <br>
<img width="1642" height="722" alt="image" src="https://github.com/user-attachments/assets/219dc402-1fc8-4175-9295-1742a1055dd2" />

# 2) Modelo entidade relacionamento originado do Mapeamento de Objetos para o Modelo Relacional

<h1>Caso de Solicita Afiliação</h1>

<img width="2387" height="1073" alt="adf" src="https://github.com/user-attachments/assets/9f2040b9-77ee-4f52-a17a-9a7bbf22efc2" />



<h1>Ambos Casos</h1>
<img width="1860" height="845" alt="image" src="https://github.com/user-attachments/assets/685ecea6-ee79-4ded-92f8-ac417fb29507" />



# 3) Script de Construção do Banco de dados correspondente ao MER

<h1>Caso de Solicita Afiliação</h1>

````


CREATE TABLE habilidade (
    idHabi INT,
    idPerfil INT,
    habilidade string,
    PRIMARY KEY (idHabi, idPerfil)
);

CREATE TABLE interesse (
    Interesse string,
    idInte INT,
    idPerfil INT,
    PRIMARY KEY (idInte, idPerfil)
);

CREATE TABLE endereco_perfil_Candidato (
    idEndereco INT,
    idCand INT,
    Local string,
    idEntidade INT,
    nome string,
    endereco_TIPO INT,
    CPNJ string,
    cpf string,
    pais string,
    idPerfil INT,
    profissao string,
    Nome string,
    sexo string,
    datanascimento date,
    nacionalidade string,
    IdEntidade INT,
    fk_endereco_perfil_Candidato_idEndereco INT,
    fk_endereco_perfil_Candidato_idCand INT,
    fk_endereco_perfil_Candidato_idEntidade INT,
    fk_endereco_perfil_Candidato_CPNJ string,
    fk_endereco_perfil_Candidato_cpf string,
    fk_endereco_perfil_Candidato_idPerfil INT,
    fk_endereco_perfil_Candidato_IdEntidade INT,
    PRIMARY KEY (idEndereco, idCand, idEntidade, CPNJ, cpf, idPerfil, IdEntidade)
);

CREATE TABLE Email (
    email string,
    idCand INT,
    idEmail INT,
    PRIMARY KEY (idCand, idEmail)
);

CREATE TABLE Afiliacao (
    idAfiliacao int PRIMARY KEY,
    fk_perfil_Candidato_idPerfil INT,
    fk_perfil_Candidato_idCand INT,
    fk_perfil_Candidato_IdEntidade INT,
    fk_AceiteTermo_idCand INT,
    fk_AceiteTermo_idAceite string,
    fk_Termo_idTermo int
);

CREATE TABLE mensagem_notificacao (
    Conteudo string,
    dataH date,
    StatusEnvio boolean,
    idMsg int PRIMARY KEY
);

CREATE TABLE validacao (
    status boolean
);

CREATE TABLE AceiteTermo (
    idCand INT,
    idAceite string,
    fk_perfil_Candidato_idPerfil INT,
    fk_perfil_Candidato_idCand INT,
    fk_perfil_Candidato_IdEntidade INT,
    PRIMARY KEY (idCand, idAceite)
);

CREATE TABLE Termo (
    idTermo int PRIMARY KEY,
    itens string,
    fk_perfil_Candidato_idPerfil INT,
    fk_perfil_Candidato_idCand INT,
    fk_perfil_Candidato_IdEntidade INT
);

CREATE TABLE Certidao (
    anexadoCertidao date,
    legalNome string,
    registroEmpresa string,
    idCeridao string,
    idJuridica string,
    fk_endereco_perfil_Candidato_idEndereco INT,
    fk_endereco_perfil_Candidato_idCand INT,
    fk_endereco_perfil_Candidato_idEntidade INT,
    fk_endereco_perfil_Candidato_CPNJ string,
    fk_endereco_perfil_Candidato_cpf string,
    PRIMARY KEY (idCeridao, idJuridica)
);

CREATE TABLE itemAceite (
    idItemAceite int,
    descricao string,
    idAceite INT,
    idItemTermo INT,
    fk_AceiteTermo_idCand INT,
    fk_AceiteTermo_idAceite string,
    PRIMARY KEY (idItemAceite, idAceite, idItemTermo)
);

CREATE TABLE ItemTermo (
    descricao string,
    idItemTermo int PRIMARY KEY,
    fk_Termo_idTermo int
);

CREATE TABLE recebe (
    fk_mensagem_notificacao_idMsg int,
    fk_perfil_Candidato_idPerfil INT,
    fk_perfil_Candidato_idCand INT,
    fk_perfil_Candidato_IdEntidade INT
);

CREATE TABLE Possui (
    fk_interesse_idInte INT,
    fk_interesse_idPerfil INT,
    fk_perfil_Candidato_idPerfil INT,
    fk_perfil_Candidato_idCand INT,
    fk_perfil_Candidato_IdEntidade INT
);

CREATE TABLE Possui (
    fk_habilidade_idHabi INT,
    fk_habilidade_idPerfil INT,
    fk_perfil_Candidato_idPerfil INT,
    fk_perfil_Candidato_idCand INT,
    fk_perfil_Candidato_IdEntidade INT
);

CREATE TABLE Notifica (
    fk_Email_idCand INT,
    fk_Email_idEmail INT,
    fk_mensagem_notificacao_idMsg int
);

CREATE TABLE aceita (
    fk_ItemTermo_idItemTermo int,
    fk_itemAceite_idItemAceite int,
    fk_itemAceite_idAceite INT,
    fk_itemAceite_idItemTermo INT
);
 
ALTER TABLE endereco_perfil_Candidato ADD CONSTRAINT FK_endereco_perfil_Candidato_1
    FOREIGN KEY (fk_endereco_perfil_Candidato_idEndereco, fk_endereco_perfil_Candidato_idCand, fk_endereco_perfil_Candidato_idEntidade, fk_endereco_perfil_Candidato_CPNJ, fk_endereco_perfil_Candidato_cpf, fk_endereco_perfil_Candidato_idPerfil, fk_endereco_perfil_Candidato_IdEntidade)
    REFERENCES endereco_perfil_Candidato (idEndereco, idCand, idEntidade, CPNJ, cpf, idPerfil, IdEntidade);
 
ALTER TABLE Afiliacao ADD CONSTRAINT FK_Afiliacao_2
    FOREIGN KEY (fk_perfil_Candidato_idPerfil, fk_perfil_Candidato_idCand, fk_perfil_Candidato_IdEntidade)
    REFERENCES ??? (???);
 
ALTER TABLE Afiliacao ADD CONSTRAINT FK_Afiliacao_3
    FOREIGN KEY (fk_AceiteTermo_idCand, fk_AceiteTermo_idAceite)
    REFERENCES AceiteTermo (idCand, idAceite)
    ON DELETE CASCADE;
 
ALTER TABLE Afiliacao ADD CONSTRAINT FK_Afiliacao_4
    FOREIGN KEY (fk_Termo_idTermo)
    REFERENCES Termo (idTermo)
    ON DELETE CASCADE;
 
ALTER TABLE AceiteTermo ADD CONSTRAINT FK_AceiteTermo_2
    FOREIGN KEY (fk_perfil_Candidato_idPerfil, fk_perfil_Candidato_idCand, fk_perfil_Candidato_IdEntidade)
    REFERENCES ??? (???);
 
ALTER TABLE Termo ADD CONSTRAINT FK_Termo_2
    FOREIGN KEY (fk_perfil_Candidato_idPerfil, fk_perfil_Candidato_idCand, fk_perfil_Candidato_IdEntidade)
    REFERENCES ??? (???);
 
ALTER TABLE Certidao ADD CONSTRAINT FK_Certidao_2
    FOREIGN KEY (fk_endereco_perfil_Candidato_idEndereco, fk_endereco_perfil_Candidato_idCand, fk_endereco_perfil_Candidato_idEntidade, fk_endereco_perfil_Candidato_CPNJ, fk_endereco_perfil_Candidato_cpf, ???)
    REFERENCES endereco_perfil_Candidato (idEndereco, idCand, idEntidade, CPNJ, cpf, ???)
    ON DELETE SET NULL;
 
ALTER TABLE itemAceite ADD CONSTRAINT FK_itemAceite_2
    FOREIGN KEY (fk_AceiteTermo_idCand, fk_AceiteTermo_idAceite)
    REFERENCES AceiteTermo (idCand, idAceite)
    ON DELETE SET NULL;
 
ALTER TABLE ItemTermo ADD CONSTRAINT FK_ItemTermo_2
    FOREIGN KEY (fk_Termo_idTermo)
    REFERENCES Termo (idTermo)
    ON DELETE SET NULL;
 
ALTER TABLE recebe ADD CONSTRAINT FK_recebe_1
    FOREIGN KEY (fk_mensagem_notificacao_idMsg)
    REFERENCES mensagem_notificacao (idMsg)
    ON DELETE SET NULL;
 
ALTER TABLE recebe ADD CONSTRAINT FK_recebe_2
    FOREIGN KEY (fk_perfil_Candidato_idPerfil, fk_perfil_Candidato_idCand, fk_perfil_Candidato_IdEntidade)
    REFERENCES ??? (???);
 
ALTER TABLE Possui ADD CONSTRAINT FK_Possui_1
    FOREIGN KEY (fk_interesse_idInte, fk_interesse_idPerfil)
    REFERENCES interesse (idInte, idPerfil)
    ON DELETE RESTRICT;
 
ALTER TABLE Possui ADD CONSTRAINT FK_Possui_2
    FOREIGN KEY (fk_perfil_Candidato_idPerfil, fk_perfil_Candidato_idCand, fk_perfil_Candidato_IdEntidade)
    REFERENCES ??? (???);
 
ALTER TABLE Possui ADD CONSTRAINT FK_Possui_1
    FOREIGN KEY (fk_habilidade_idHabi, fk_habilidade_idPerfil)
    REFERENCES habilidade (idHabi, idPerfil)
    ON DELETE RESTRICT;
 
ALTER TABLE Possui ADD CONSTRAINT FK_Possui_2
    FOREIGN KEY (fk_perfil_Candidato_idPerfil, fk_perfil_Candidato_idCand, fk_perfil_Candidato_IdEntidade)
    REFERENCES ??? (???);
 
ALTER TABLE Notifica ADD CONSTRAINT FK_Notifica_1
    FOREIGN KEY (fk_Email_idCand, fk_Email_idEmail)
    REFERENCES Email (idCand, idEmail)
    ON DELETE SET NULL;
 
ALTER TABLE Notifica ADD CONSTRAINT FK_Notifica_2
    FOREIGN KEY (fk_mensagem_notificacao_idMsg)
    REFERENCES mensagem_notificacao (idMsg)
    ON DELETE SET NULL;
 
ALTER TABLE aceita ADD CONSTRAINT FK_aceita_1
    FOREIGN KEY (fk_ItemTermo_idItemTermo)
    REFERENCES ItemTermo (idItemTermo)
    ON DELETE SET NULL;
 
ALTER TABLE aceita ADD CONSTRAINT FK_aceita_2
    FOREIGN KEY (fk_itemAceite_idItemAceite, fk_itemAceite_idAceite, fk_itemAceite_idItemTermo)
    REFERENCES itemAceite (idItemAceite, idAceite, idItemTermo)
    ON DELETE SET NULL;

````

---------------------------
<h1>Ambos Casos</h1>

````

CREATE TABLE Entidade (
    idCand INT PRIMARY KEY,
    Entidade_TIPO INT
);

CREATE TABLE perfil ( 
    idPerfil INT,
    idCand INT,
    nomeComp STRING,
    profissao STRING,
    pais STRING,
    PRIMARY KEY (idPerfil, idCand),
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE CASCADE
);

CREATE TABLE habilidade (
    idHabi INT,
    idCand INT,
    habilidade STRING,
    PRIMARY KEY (idCand, idHabi),
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE CASCADE
);

CREATE TABLE interesse (
    idInte INT,
    idCand INT,
    Interesse STRING,
    PRIMARY KEY (idCand, idInte),
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE CASCADE
);

CREATE TABLE endereco (
    idEndereco INT,
    idCand INT,
    Local STRING,
    PRIMARY KEY (idCand, idEndereco),
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE RESTRICT
);

CREATE TABLE Email (
    idEmail INT,
    idCand INT,
    idAfiliacao INT,
    email STRING,
    PRIMARY KEY (idCand, idEmail),
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE CASCADE,
    FOREIGN KEY (idAfiliacao) REFERENCES Entidade(idAfiliacao) ON DELETE CASCADE

);

CREATE TABLE AceiteTermo (
    idAceite INT,
    idCand INT,
    PRIMARY KEY (idCand, idAceite),
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE CASCADE
);

CREATE TABLE itemAceite (
    idItemAceite INT PRIMARY KEY,
    descricao STRING,
    idCand INT,
    idAceite INT,
    FOREIGN KEY (idCand, idAceite) REFERENCES AceiteTermo(idCand, idAceite) ON DELETE SET NULL
);

CREATE TABLE Termo (
    idTermo INT PRIMARY KEY,
    idCand INT,
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE RESTRICT
);

CREATE TABLE ItemTermo (
    idItemTermo INT PRIMARY KEY,
    descricao STRING,
    idTermo INT,
    FOREIGN KEY (idTermo) REFERENCES Termo(idTermo) ON DELETE SET NULL
);

CREATE TABLE Afiliacao (
    idAfiliacao INT PRIMARY KEY,
    idCand INT,
    idAceite INT,
    idTermo INT,
    idEmail INT, 
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE CASCADE,
    FOREIGN KEY (idCand, idAceite) REFERENCES AceiteTermo(idCand, idAceite) ON DELETE CASCADE,
    FOREIGN KEY (idTermo) REFERENCES Termo(idTermo) ON DELETE CASCADE,
    FOREIGN KEY (idCand, idEmail) REFERENCES Email(idCand, idEmail) ON DELETE SET NULL
);

CREATE TABLE anexaCertidao (
    idCand INT,
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE SET NULL
);

CREATE TABLE recebe (
    idCand INT,
    FOREIGN KEY (idCand) REFERENCES Entidade(idCand) ON DELETE SET NULL
);

CREATE TABLE realiza (
    idCand INT,
    idEmail INT,
    FOREIGN KEY (idCand, idEmail) REFERENCES Email(idCand, idEmail) ON DELETE SET NULL
);

CREATE TABLE ong (
    idOng INT PRIMARY KEY,
    endereco STRING,
    email STRING,
    telefone STRING,
    responsavel STRING
);

CREATE TABLE campanhas (
    IdCampanha INT PRIMARY KEY,
    Data DATE,
    Local STRING
);

CREATE TABLE Realizam (
    idCampanha INT,
    idOng INT,
    FOREIGN KEY (idCampanha) REFERENCES campanhas(IdCampanha) ON DELETE RESTRICT,
    FOREIGN KEY (idOng) REFERENCES ong(idOng) ON DELETE RESTRICT
);

CREATE TABLE vagas (
    idVaga INT PRIMARY KEY,
    Descricao STRING
);

CREATE TABLE perfilVaga (
    idVaga INT,
    idPerfilVaga INT,
    perfil STRING,
    PRIMARY KEY (idVaga, idPerfilVaga)
);

CREATE TABLE recomendados (
    idVaga INT,
    idPerfilVaga INT,
    FOREIGN KEY (idVaga, idPerfilVaga) REFERENCES perfilVaga(idVaga, idPerfilVaga) ON DELETE RESTRICT
);

CREATE TABLE geram (
    idCampanha INT,
    idVaga INT,
    FOREIGN KEY (idCampanha) REFERENCES campanhas(IdCampanha) ON DELETE RESTRICT,
    FOREIGN KEY (idVaga) REFERENCES vagas(idVaga) ON DELETE RESTRICT
);

CREATE TABLE possuem (
    idVaga INT,
    idPerfilVaga INT,
    FOREIGN KEY (idVaga, idPerfilVaga) REFERENCES perfilVaga(idVaga, idPerfilVaga) ON DELETE RESTRICT,
    FOREIGN KEY (idVaga) REFERENCES vagas(idVaga) ON DELETE RESTRICT
);

CREATE TABLE recomenda (
    idAfiliacao INT,
    FOREIGN KEY (idAfiliacao) REFERENCES Afiliacao(idAfiliacao) ON DELETE SET NULL
);

CREATE TABLE Aprova (
    idAfiliacao INT,
    FOREIGN KEY (idAfiliacao) REFERENCES Afiliacao(idAfiliacao) ON DELETE SET NULL
);

CREATE TABLE validacao (
    status BOOLEAN
);

CREATE TABLE mensagem_notificacao (
    dataH DATE,
    Conteudo STRING,
    StatusEnvio BOOLEAN
);

CREATE TABLE Recomendacoes ();
CREATE TABLE RepresentanteRS ();

````

