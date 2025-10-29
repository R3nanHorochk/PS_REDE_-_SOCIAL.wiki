# 1) Diagrama de Classes de domínio revisado
As revisões/alterações foram feitas do modelo de domínio da atividade parte 2.
<br>Antes: https://github.com/R3nanHorochk/PS_REDE_-_SOCIAL/wiki/Parte-1-e-2#diagrama-de-classe-de-dom%C3%ADnio-para-caso-de-uso-solicita-afilia%C3%A7%C3%A3o   
## Caso uso 1: Solicita afiliação <br>
<img width="1079" height="711" alt="image" src="https://github.com/user-attachments/assets/d29a3b4e-f22b-455e-b206-55a9d3811a5b" /><br>


## Caso uso 2: Aprova afiliação <br>
<img width="1108" height="732" alt="image" src="https://github.com/user-attachments/assets/8300ae8b-b902-4416-8ed9-f055a1b4ecb2" />

## Diagramas de ambos casos unidos: <br>
![Fluxograma (1)](https://github.com/user-attachments/assets/c6e73d86-70b1-409f-a0e4-08dd9f71af3c)

# 2) Modelo entidade relacionamento originado do Mapeamento de Objetos para o Modelo Relacional

<img width="1860" height="845" alt="image" src="https://github.com/user-attachments/assets/685ecea6-ee79-4ded-92f8-ac417fb29507" />



# 3) Script de Construção do Banco de dados correspondente ao MER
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



