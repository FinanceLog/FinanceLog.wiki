<h1> Diagrama de pacotes representando a arquitetura do sistema do projeto. </h1>

<img src="https://github.com/user-attachments/assets/90935294-42ad-4053-9d01-7ca97c07aab7" alt="Imagem do WhatsApp" />

<h1> Descrição dos pacotes </h1>

<h2> Camada de Apresentação </h2>

<p><strong><u>Interface de Usuário (UI)</u></strong>: Responsável por exibir as informações e receber entradas do usuário. Este componente oferece uma interface visual que permite ao usuário interagir com o sistema, realizar ações como consultar dados, modificar configurações, visualizar relatórios, e personalizar a interface conforme as preferências individuais.</p>

<p>A Interface de Usuário (UI) também inclui o componente de Personalização, permitindo que o usuário altere a aparência do sistema, ajuste a disposição dos elementos, configure a visualização de relatórios, e defina outras preferências de uso.</p>

<p><strong>Exemplo de Funcionamento:</strong> O usuário entra na interface do sistema e escolhe personalizar o layout da página inicial, adicionando novos widgets de informações. A UI coleta essas configurações e as aplica em tempo real, permitindo que o usuário veja imediatamente as mudanças.</p>

<p><strong><u>Personalização</u></strong>: Permite ao usuário personalizar a aparência e as funcionalidades da interface conforme suas preferências, sem necessidade de alterar o código. O componente armazena as configurações personalizadas no banco de dados e aplica automaticamente as alterações sempre que o usuário acessar o sistema.</p>

<p><strong>Exemplo de Funcionamento:</strong> O usuário decide alterar o tema da interface para um tema escuro e adicionar gráficos personalizados ao painel de controle. A UI registra essas preferências e, sempre que o usuário acessar a aplicação, as configurações personalizadas são carregadas automaticamente, refletindo suas escolhas na interface.</p>

<h2> Camada de Negócios </h2>

<p><strong><u>Segurança do Sistema (SegurançaSistema)</u></strong>: Responsável por proteger o sistema contra acessos não autorizados e garantir a segurança dos dados. Ele emprega autenticação multifatorial, criptografia de ponta a ponta e monitoramento constante para garantir que os dados sensíveis estejam protegidos. Além disso, o <strong>SegurançaSistema</strong> não opera de forma isolada, sendo diretamente gerenciado pelo <strong>GerenciadorGeralSistema</strong>, que centraliza os protocolos de segurança. Com isso, a comunicação entre os componentes é controlada, minimizando os riscos de exposição a vulnerabilidades.</p>

<p><strong>Exemplo de Funcionamento:</strong> Quando um usuário tenta acessar o sistema, suas credenciais são verificadas por este componente, que também autentica as permissões associadas a seu perfil antes de liberar qualquer funcionalidade.</p>

<p><strong><u>Relatórios e Análise (RelatorioAnalise)</u></strong>: Este componente processa dados e os transforma em relatórios detalhados e análises visuais. Ele gera gráficos e relatórios com base nas informações extraídas do banco de dados, permitindo ao usuário personalizar e filtrar os dados conforme suas necessidades.</p>

<p>Os dados necessários para a análise são acessados de forma indireta, por meio do <strong>GerenciadorGeralSistema</strong>, garantindo consistência e segurança. Este componente nunca interage diretamente com o banco de dados.</p>

<p><strong>Exemplo de Funcionamento:</strong> O usuário solicita um relatório detalhado de despesas por categoria no último trimestre. O <strong>GerenciadorGeralSistema</strong> coleta os dados do SGDB e os encaminha ao <strong>RelatorioAnalise</strong>, que os organiza e exibe em um formato gráfico e tabular.</p>

<p><strong><u>Integração</u></strong>: Este componente garante que o sistema possa se comunicar com ferramentas financeiras externas, como ERPs, CRMs ou sistemas bancários. Ele simplifica a sincronização de dados, garantindo que as informações estejam sempre atualizadas entre os sistemas integrados.</p>

<p>A integração é feita com o suporte do <strong>GerenciadorGeralSistema</strong>, que coordena o tráfego de dados entre os sistemas externos e o banco de dados, além de assegurar que os protocolos de segurança sejam seguidos.</p>

<p><strong>Exemplo de Funcionamento:</strong> O componente de Integração importa dados de um sistema ERP externo. O <strong>GerenciadorGeralSistema</strong> valida e processa as informações, armazenando-as no SGDB para acesso posterior pelos outros componentes.</p>

<h2> Camada de Acesso a Dados </h2>

<p><strong><u>SGDB (Sistema Gerenciador de Banco de Dados)</u></strong>: O SGDB é o repositório central de dados, armazenando informações essenciais do sistema, como transações financeiras, relatórios e configurações personalizadas. Ele opera em segundo plano, garantindo alta disponibilidade e consistência dos dados.</p>

<p><strong>Exemplo de Funcionamento:</strong> Após uma transação financeira, o <strong>GerenciadorGeralSistema</strong> registra a operação no SGDB e aciona o Backup SGDB para salvar uma cópia atualizada dos dados.</p>

<p><strong><u>Backup SGDB</u></strong>: Este componente é responsável pela realização de backups regulares do SGDB, garantindo a segurança dos dados contra falhas ou perdas. Ele mantém cópias de segurança tanto locais quanto na nuvem, oferecendo maior proteção.</p>

<p><strong>Exemplo de Funcionamento:</strong> Após uma transação financeira importante, o <strong>GerenciadorGeralSistema</strong> aciona o Backup SGDB para salvar uma cópia do SGDB atualizado, protegendo contra falhas no sistema.</p>

