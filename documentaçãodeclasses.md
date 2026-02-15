# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
<img width="2500" height="680" alt="Image" src="https://github.com/user-attachments/assets/66e76835-44b4-4cfd-8fa5-9fcdc2b8c20a" />

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome,Contato(podendo ser email,telefone etc),matricula|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|curso|
|Usuario|Uma Classe independente que tem associação com pessoa, por que uma Pessoa seria um usuário|Acesso(seria a matricula que o identifica o cargo do usuário),senha|
|Curso|Uma Classe independente que tem associação com Aluno|curso|
|Servidor|Subclasse de Pessoa herdando suas características|cargo|
|Cargo|Uma Classe independente que tem associação com Servidor|cargo,permissão(De acordo com o cargo dentro do sistema o usuário tem acessos diferentes|
|Responsavel|Subclasse que herda de pessoa suas características representando o responsável|contato|
|Assinatura|Classe independente onde representa as assinaturas dos usuários|dataAssinatura,assinatura|
|Infracao|Uma classe que guarda a ocorrência que o aluno fez|tipoInfracao,grauInfracao,dataInfracao,status|
|Penalidade|Uma Classe independente que guarda a penalidade que o aluno sofreu|dataPenalidade,ocorrência,prazo|
|Notificacao|Após finalizar o processo de assinatura gera uma notificação pro responsável e aluno.|idNotificacao|
# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

Pessoa | Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
nome | String | 100 | Nome completo da pessoa | Obrigatório
matricula | String | 50 | Identificador da pessoa no sistema | Obrigatório
dataNascimento | Date | — | Data de nascimento da pessoa | Obrigatório

Usuario | Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
acesso | String | 100 | Nome de usuário para acesso ao sistema | Obrigatório, Único
senha | String | 100 | Senha de autenticação do usuário | Obrigatório

Aluno| Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
matricula | String | 50 | Matrícula única do aluno | Obrigatório, Chave Primária
curso | Curso | — | Curso no qual o aluno está matriculado | Obrigatório

Curso | Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
nomeCurso | String | 100 | Nome que representa o curso | Obrigatório, Único

Servidor | Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
cargo | Cargo | — | Cargo exercido pelo servidor | Obrigatório

Cargo | Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
cargo | String | 50 | Nome do cargo do servidor | Obrigatório, Único
permissao | Boolean | — | Define se o cargo possui permissão administrativa | Obrigatório


Responsavel | Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
contato | String | 100 | Informações de contato do responsável | Obrigatório

Infracao | Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
tipoInfracao | String | 50 | Tipo de advertência aplicada | Obrigatório
grauInfracao | String | 30 | Grau da advertência (leve, média, grave) | Obrigatório
dataInfracao | String | 20 | Data em que a advertência foi aplicada | Obrigatótrio

Penalidade | Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
dataPenalidade | String | 20 | Data da penalidade aplicada | Obrigatório
ocorrencia | String | 50 | Descrição da ocorrência da penalidade | Obrigatório

Assinatura| Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
assinatura | String | 100 | Registro da assinatura realizada | Obrigatório, Único
dataAssinatura | DateTime | — | Data e hora da assinatura | Obrigatório

Notificacao| Tipo | Tamanho | Descrição | Regras / Restrições
-- | -- | -- | -- | --
idNotificacao | int | 100 | IdentificadorDaNotificacao | Obrigatório, Único
