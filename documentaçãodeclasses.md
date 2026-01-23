![alt](url)# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.
<img width="1200" height="500" alt="identificaçãoclaasesemetodos drawio" src="https://github.com/user-attachments/assets/95ff2bc3-b454-4c98-9733-a8384f3db827" />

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
|Advertencia|Uma classe que guarda a ocorrência que o aluno fez|tipoAdvertencia,grauAdvertencia,dataAdvertencia|
|Penalidade|Uma Classe independente que guarda a penalidade que o aluno sofreu|dataPenalidade,ocorrência|
# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||
|Curso|nomeCurso|string(100)|Nome que representa o curso|Obrigatório,Único|
||||||
|Cargo|cargo|string(50)|Guarda o nome do Cargo do servidor|Obrigatório,Único|
||||||
|Responsavel|contato|string(100)|Guarda os tipos de contatos do responsável|Obrigatório|
||||||
|Assinatura|assinatura|string(100)|Guarda assinaturas realizadas|Obrigatório,Único|
||||||
|Avertencia|dataAdvertencia|string(20)|Guarda datas de Advertência realizada pelo o aluno|Obrigatório|
||||||
|Penalidade|ocorrencia|string(50)|Guarda ocorrências feita pelo aluno|Obrigatório|