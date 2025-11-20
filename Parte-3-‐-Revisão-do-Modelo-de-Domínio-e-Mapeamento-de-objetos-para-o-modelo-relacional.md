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
Create DATABASE db2;
USE db2;

DROP TABLE IF EXISTS mensagem_valida;
DROP TABLE IF EXISTS mensagem_email;
DROP TABLE IF EXISTS mensagem_Cand;
DROP TABLE IF EXISTS mensagem_notificacao;

DROP TABLE IF EXISTS Sessao;

DROP TABLE IF EXISTS Identidade;
DROP TABLE IF EXISTS Email;

DROP TABLE IF EXISTS ItemAceite;
DROP TABLE IF EXISTS AceiteTermo;

DROP TABLE IF EXISTS Afiliacao;
DROP TABLE IF EXISTS ItemTermo;
DROP TABLE IF EXISTS Interesse;
DROP TABLE IF EXISTS Habilidade;

DROP TABLE IF EXISTS RepresentadoPor;
DROP TABLE IF EXISTS Certidao;

DROP TABLE IF EXISTS PessoaJuridica;
DROP TABLE IF EXISTS PessoaFisica;

DROP TABLE IF EXISTS Perfil;
DROP TABLE IF EXISTS Candidato;
DROP TABLE IF EXISTS Termo;

DROP TABLE IF EXISTS Endereco;

DROP TABLE IF EXISTS Entidade;



CREATE TABLE Entidade (
    idEntidade INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(150) NOT NULL
);

CREATE TABLE Endereco (
    idEndereco INT PRIMARY KEY AUTO_INCREMENT,
    idEntidade INT,
    local VARCHAR(150),
    FOREIGN KEY (idEntidade)
        REFERENCES Entidade(idEntidade)
        ON DELETE CASCADE
);

-- 2. Perfil


CREATE TABLE Termo (
    idTermo INT PRIMARY KEY AUTO_INCREMENT,
    nomeTermo VARCHAR(200)
);


CREATE TABLE Candidato (
    idCand INT PRIMARY KEY AUTO_INCREMENT,
    STATUS CHAR(100)
);

CREATE TABLE Perfil (
    idPerfil INT PRIMARY KEY AUTO_INCREMENT,
    descricao VARCHAR(200),
    idCand INT,
    FOREIGN KEY (idCand)
        REFERENCES Candidato(idCand)
        ON DELETE CASCADE
);


CREATE TABLE PessoaFisica (
    cpf CHAR(11) PRIMARY KEY,
    idEntidade INT UNIQUE,
    idCand INT,
    FOREIGN KEY (idEntidade)
        REFERENCES Entidade(idEntidade)
        ON DELETE CASCADE,
    FOREIGN KEY (idCand)
        REFERENCES Candidato(idCand) ON DELETE CASCADE
);


CREATE TABLE PessoaJuridica (
    cnpj CHAR(14) PRIMARY KEY,
    cpf_representante CHAR(11),
    idEntidade INT UNIQUE,
    FOREIGN KEY (idEntidade)
        REFERENCES Entidade(idEntidade)
        ON DELETE CASCADE,
     FOREIGN KEY (cpf_representante)
        REFERENCES PessoaFisica(cpf)
        ON DELETE CASCADE   
);


CREATE TABLE Certidao (
    idCertidao INT PRIMARY KEY AUTO_INCREMENT,
    cnpj CHAR(14),
    legalNome VARCHAR(120),
    registroEmpresa VARCHAR(120),
    anexadoCertidao DATE,
    FOREIGN KEY (cnpj)
        REFERENCES PessoaJuridica(cnpj)
        ON DELETE CASCADE
);

CREATE TABLE Habilidade (
    idHabi INT PRIMARY KEY AUTO_INCREMENT,
    idPerfil INT,
    descricao VARCHAR(200),
    FOREIGN KEY (idPerfil)
        REFERENCES Perfil(idPerfil) ON DELETE CASCADE
);


CREATE TABLE Interesse (
    idInte INT AUTO_INCREMENT PRIMARY KEY,
    idPerfil INT,
    descricao VARCHAR(200),
    FOREIGN KEY (idPerfil)
        REFERENCES Perfil(idPerfil) ON DELETE CASCADE
);


CREATE TABLE ItemTermo (
    idItemTermo INT PRIMARY KEY AUTO_INCREMENT,
    descricao VARCHAR(500),
    idTermo INT,
    FOREIGN KEY (idTermo)
        REFERENCES Termo(idTermo)
        ON DELETE CASCADE
);


CREATE TABLE Afiliacao (
    idAfiliacao INT PRIMARY KEY AUTO_INCREMENT,
    STATUS VARCHAR(100),
    idCand INT,
    FOREIGN KEY (idCand)
        REFERENCES Candidato(idCand)
        ON DELETE CASCADE
);


CREATE TABLE AceiteTermo (
    idAceite INT AUTO_INCREMENT,
    idAfiliacao INT,
    idTermo INT,
    PRIMARY KEY (idAceite, idAfiliacao, idTermo),
    FOREIGN KEY (idAfiliacao)
        REFERENCES Afiliacao(idAfiliacao)
        ON DELETE CASCADE,
    FOREIGN KEY (idTermo)
        REFERENCES Termo(idTermo)
        ON DELETE CASCADE
);


CREATE TABLE ItemAceite (
    idItemAceite INT AUTO_INCREMENT,
    idAceite INT,
    idItemTermo INT,
    descricao VARCHAR(500),
    PRIMARY KEY (idItemAceite, idAceite, idItemTermo),
    FOREIGN KEY (idAceite)
        REFERENCES AceiteTermo(idAceite)
        ON DELETE CASCADE,
    FOREIGN KEY (idItemTermo)
        REFERENCES ItemTermo(idItemTermo)
        ON DELETE CASCADE
);


CREATE TABLE Email (
    idEmail INT AUTO_INCREMENT,
    idEntidade INT,
    enderecoEmail VARCHAR(200) NOT NULL,
    PRIMARY KEY (idEmail, idEntidade),
    FOREIGN KEY (idEntidade)
        REFERENCES Entidade(idEntidade) ON DELETE CASCADE
);


CREATE TABLE Identidade (
    idIdenti INT PRIMARY KEY AUTO_INCREMENT,
    cpf CHAR(11),
    estadoCivil VARCHAR(150) NOT NULL,
    data_nascimento DATE NOT NULL,
    nacionalidade VARCHAR(150),
    profissao VARCHAR(150),
    sexo VARCHAR(1),
    FOREIGN KEY (cpf)
        REFERENCES PessoaFisica(cpf)
        ON DELETE CASCADE
);

INSERT INTO Termo (nomeTermo)
VALUES ('Termo de Uso e Afiliação da Plataforma');


SET @idTermo = LAST_INSERT_ID();

INSERT INTO ItemTermo (descricao, idTermo) VALUES
('Item 1 – Objeto: O presente Termo tem por objeto regular as condições de uso da Plataforma, bem como o processo de afiliação do Candidato, seja pessoa física ou jurídica, visando o acesso aos serviços e recursos disponibilizados.', @idTermo),
('Item 2 – Cadastro e Veracidade das Informações: O Candidato se compromete a fornecer informações verdadeiras, completas e atualizadas em seu perfil. A falsidade ou omissão de dados poderá acarretar na suspensão ou cancelamento da afiliação.', @idTermo),
('Item 3 – Responsabilidades do Candidato: O Candidato compromete-se a: Utilizar a Plataforma apenas para os fins propostos. Não compartilhar suas credenciais de acesso. Manter seu cadastro atualizado e válido. Cumprir todas as normas e políticas complementares da Plataforma.', @idTermo),
('Item 4 – Aceite de Termos Complementares: O Candidato poderá ser convidado a aceitar novos Termos ou atualizações, os quais entrarão em vigor no momento de sua aceitação eletrônica.', @idTermo),
('Item 5 – Tratamento de Dados Pessoais: Ao aceitar este Termo, o Candidato autoriza o tratamento de seus dados pessoais conforme a Lei Geral de Proteção de Dados (Lei nº 13.709/2018), exclusivamente para as finalidades operacionais da Plataforma.', @idTermo),
('Item 6 – Rescisão e Cancelamento: O vínculo de afiliação poderá ser encerrado: A pedido do Candidato, mediante solicitação formal. Pela Plataforma, em caso de violação das condições aqui descritas. O cancelamento não isenta o Candidato de eventuais responsabilidades anteriores.', @idTermo),
('Item 7 – Foro: Fica eleito o foro da Comarca de [Cidade/UF], para dirimir quaisquer dúvidas ou controvérsias decorrentes deste Termo.', @idTermo);


INSERT INTO Termo (nomeTermo)
VALUES ('Termos Opcionais da Plataforma');


SET @idTermoOpcional = LAST_INSERT_ID();

INSERT INTO ItemTermo (descricao, idTermo) VALUES
('Item 1 – Participação em Programas Promocionais: O Candidato poderá optar por participar de programas promocionais da Plataforma, que envolvem ofertas especiais e campanhas.', @idTermoOpcional);

INSERT INTO ItemTermo (descricao, idTermo) VALUES
('Item 2 – Recebimento de Newsletter: O Candidato poderá autorizar o envio de comunicados,novidades e informações promocionais por e-mail.', @idTermoOpcional);

INSERT INTO ItemTermo (descricao, idTermo) VALUES
('Item 3 – Aceite de Termos Complementares Opcionais: O Candidato poderá aceitar termos adicionais que não sejam obrigatórios para uso da Plataforma, mas que ofereçam funcionalidades extras.', @idTermoOpcional);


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

