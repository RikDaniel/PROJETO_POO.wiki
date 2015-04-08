## `1. Descrição do Projeto`

O sistema elaborado para um Pet Shop será desenvolvido na linguagem Java com várias funções para otimizar todo o processo de atendimento. De início, será realizado um cadastro do funcionário, do cliente e do animal. Sendo esses últimos diretamente relacionados e cliente sendo multivalorado, visto que um cliente pode ter mais de um animal. O cadastro do animal implicará na criação de uma ficha, que poderá ser clínica ou não.

A ficha clínica conterá a situação atual do animal, assim como todo o seu histórico, incluindo consultas anteriores, cirurgias realizadas, vacinas (tomadas e pendentes), sintomas e diagnósticos, podendo ser atualizado sempre que preciso for. Além das funções já citadas, o animal poderá também ter sua voltada já agendada, de forma que ele tenha sempre um acompanhamento dos diagnósticos.

A outra ficha será destinada para banho e tosa. Embora sejam processos diferentes, o animal submetido pode ser o mesmo, sendo assim os dados do cadastro inicial também estarão disponíveis para essa ficha. Um histórico será construído, conforme cada atendimento realizado. O cliente poderá escolher a função Entrega, onde uma vez concluído o processo, banho ou tosa por exemplo, o animal possa ser levado a sua residência. Esta função deve conter o horário de saída e de chegada, o tempo médio de entrega, o motorista responsável e os dados do próprio animal e do seu dono.

Além da parte de atendimentos, o Pet Shop terá um espaço loja, com utensílios para o animal e seu dono. Portanto, o sistema também terá uma parte genérica de vendas (Estoque, vendas, fornecedores, etc.).

##`2. Requisitos`


###2.1 Requisitos Funcionais
 
Os requisitos funcionais para um sistema descrevem a funcionalidade ou os serviços que se espera que o sistema forneça. Eles dependem do tipo de software que está sendo desenvolvido, dos usuários de software que se espera verificar e do tipo de sistema que está sendo desenvolvido. Quando expressos como requisitos de usuário, eles são normalmente descritos de um modo bastante geral, mas os requisitos funcionais de sistema descrevem a função do sistema detalhadamente, suas entradas e saídas, exceções etc. (SOMMERVILLE 2004).

* RF001: Cadastrar Funcionário
* RF002: Cadastrar Cliente
* RF003: Cadastrar Animal
* RF004: Cadastrar Ficha
* RF005: Cadastrar Cirurgia
* RF006: Cadastrar Produto
* RF007: Cadastrar Consulta
* RF008: Cadastrar Vacina
* RF009: Cadastrar Serviço
* RF010: Editar Cadastro de Funcionário
* RF011: Editar Cadastro de Cliente
* RF012: Editar Cadastro de Animal
* RF013: Editar Cadastro de Ficha
* RF014: Editar Cadastro de Cirurgia
* RF015: Editar Cadastro de Produto
* RF016: Editar Cadastro de Consulta
* RF017: Editar Cadastro de Vacina
* RF018: Editar Cadastro de Serviço
* RF019: Excluir Cadastro de Funcionário
* RF020: Excluir Cadastro de Cliente
* RF021: Excluir Cadastro de Animal
* RF022: Excluir Cadastro de Ficha
* RF023: Excluir Cadastro de Cirurgia
* RF024: Excluir Cadastro de Produto
* RF025: Excluir Cadastro de Consulta
* RF026: Excluir Cadastro de Vacina
* RF027: Excluir Cadastro de Serviço
* RF028: Listar Cadastro de Funcionário
* RF029: Listar Cadastro de Cliente
* RF030: Listar Cadastro de Animal
* RF031: Listar Cadastro de Ficha
* RF032: Listar Cadastro de Cirurgia
* RF033: Listar Cadastro de Produto
* RF034: Listar Cadastro de Consulta
* RF035: Listar Cadastro de Vacina
* RF036: Listar Cadastro de Serviço


###2.2 Requisitos Não-Funcionais

Os requisitos não funcionais, como o nome sugere, são aqueles que não dizem respeito diretamente às funções específicas fornecidas pelo sistema. Eles podem estar relacionados a propriedades de sistema emergentes, como confiabilidade, tempo de resposta e espaço em disco. Como alternativa, eles podem definir restrições para o sistema, como a capacidade dos dispositivos de E/S (entrada e saída) e as representações de dados utilizadas nas interfaces de sistema, (SOMMERVILLE 2004).

* RNF001 Desenvolvimento em Java
* RNF002 Utilização do SGBD Oracle
* RNF003 
* RNF004 
* RNF005 
* RNF006 