<h1> Uso do diagrama de componentes para representar módulos/componentes do sistema. </h1>
<img src="https://github.com/user-attachments/assets/ba99911f-09af-49cd-adb2-517c56280145" alt="Diagrama de Componentes">

<h3> 1. Módulo de Segurança </h3>
O Módulo de Segurança é responsável por proteger os dados financeiros da empresa contra acessos não autorizados e ataques cibernéticos. Ele implementa autenticação segura e criptografia para garantir que apenas usuários autorizados possam acessar informações sensíveis. A segurança é centralizada no Gerenciador de Componentes, que gerencia os protocolos de segurança, o controle de acesso e a proteção da comunicação entre os componentes do sistema. Dessa forma, o acesso aos dados financeiros é controlado de maneira centralizada e segura.

<h3> 2. Interface de Usuário (UI) </h3>
A Interface de Usuário (UI) é responsável pela interação do usuário com o sistema, exibindo informações financeiras de forma clara e intuitiva. A UI permite que o usuário insira dados, consulte informações ou personalize o sistema conforme suas necessidades. A comunicação entre a UI e o sistema é gerida pelo Gerenciador de Componentes, que busca e exibe as informações de maneira eficiente e segura, sem que os módulos acessem diretamente o banco de dados. A UI se adapta conforme as preferências e personalizações feitas pelo usuário.

<h3> 3. Módulo de Relatórios e Análise </h3>
O Módulo de Relatórios e Análise é responsável por gerar e exibir relatórios financeiros detalhados e gráficos analíticos com base nos dados do sistema. Ele permite que os usuários filtrem, organizem e visualizem os dados financeiros de maneira personalizada. O módulo recebe informações do Gerenciador de Componentes, que interage com o SGDB para garantir que os relatórios sejam sempre atualizados e consistentes, sem que o módulo de Relatórios e Análise acesse diretamente o banco de dados.

<h3> 4. Módulo de Personalização </h3>
O Módulo de Personalização permite que o usuário adapte o sistema conforme as necessidades da empresa. Isso inclui opções para personalizar a interface, configurar categorias de despesas e ajustar parâmetros do sistema. O módulo de personalização interage com o Gerenciador de Componentes para garantir que as alterações feitas pelo usuário sejam aplicadas corretamente no sistema. As preferências personalizadas são armazenadas de forma segura no SGDB, mas a interação direta com o banco de dados é feita apenas pelo Gerenciador de Componentes.

<h3> 5. Módulo de Integração </h3>
O Módulo de Integração é responsável por permitir que o FinanceLog se integre com outras ferramentas e sistemas financeiros que a empresa já utiliza. Ele facilita a importação e exportação de dados entre o FinanceLog e outras plataformas, garantindo a sincronização eficiente das informações. O módulo de integração se comunica diretamente com o Gerenciador de Componentes, que coordena o processamento e persistência desses dados no SGDB.

<h3> 6. Gerenciador de Componentes </h3>
O Gerenciador de Componentes é o módulo central que coordena todas as interações entre os outros módulos do sistema. Ele é responsável por orquestrar a comunicação entre a Interface de Usuário (UI), o Módulo de Relatórios e Análise, o Módulo de Segurança, o Módulo de Personalização e o Módulo de Integração. O Gerenciador de Componentes também gerencia a persistência dos dados, sendo o único módulo responsável por acessar o SGDB para garantir que todos os dados financeiros, relatórios e configurações sejam armazenados e recuperados de maneira segura e eficiente.

<h3> 7. SGDB (Sistema Gerenciador de Banco de Dados) </h3>
O SGDB é o sistema responsável por armazenar todos os dados essenciais do FinanceLog, como transações financeiras, relatórios e configurações personalizadas. O SGDB fornece funcionalidades para consulta e atualização dos dados, mas todo o acesso ao banco de dados é feito pelo Gerenciador de Componentes, que coordena as operações de leitura e gravação. Isso garante que o sistema funcione de forma eficiente e segura, sem exposição direta ao banco de dados pelos módulos.

<h3> 8. Backup SGDB </h3>
O Backup SGDB é responsável por realizar cópias regulares dos dados armazenados no SGDB. Essas cópias de segurança garantem a proteção e integridade dos dados financeiros em caso de falha do sistema. O Backup SGDB realiza backups automáticos em intervalos regulares, podendo também ser configurado para armazenar dados em nuvem, aumentando a segurança e a confiabilidade na recuperação de dados.

