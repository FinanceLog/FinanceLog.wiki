<h1> Modelo de Domínio </h1>
<h2> Modelagem de domínio do projeto </h2>

<a href="https://github.com/user-attachments/assets/a71f1636-7091-4390-9e5d-13663fb30f88">
  <img src="https://github.com/user-attachments/assets/a71f1636-7091-4390-9e5d-13663fb30f88" alt="Modelo Dominio" style="width: 300px; height: auto;"/>
</a>

<h2> Descrição de como a modelagem foi realizada </h2>

<p> A modelagem das classes de domínio foi definida com base na análise dos modelos de casos de uso e suas descrições resumidas, que foram criadas durante a etapa do TG1. </p>

<h1> Prototipação </h1>
<p>Link do protótipo de navegação (Consultor Financeiro) - 
  <a href="https://www.figma.com/proto/oYeldH27YSjgSI1D2r6MTj/Consultor-financeiro?node-id=1-249&node-type=canvas&t=mVlZCF8azj8TAo8h-0&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1" target="_blank">
    Acesse o link interativo do protótipo
  </a>
</p>

<p>Link do protótipo de navegação (Gestor Financeiro) - 
  <a href="https://www.figma.com/proto/YSTRPSDCtvGcLjfRfEGaAv/Gestor-Financeiro?t=8gtp1bNmICEXh1WJ-0&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&node-id=37-53&starting-point-node-id=37%3A53" target="_blank">
    Acesse o link interativo do protótipo
  </a>
</p>

<p>Link do protótipo de navegação (Funcionário Financeiro) - 
  <a href="https://www.figma.com/proto/0AXMNzB16eNxEGsrzXRdD7/Funcion%C3%A1rio-financeiro?node-id=1-249&node-type=canvas&t=yVIkseTVZxeJy2Hj-0&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1" target="_blank">
    Acesse o link interativo do protótipo
  </a>
</p>


<h3> Tela Inicial </h3>

<p> Após a empresa adquirir o serviço FinanceLog, todos os membros do time financeiro, incluindo consultores, gestores e funcionários, receberão um ID único, um e-mail (exemplo: id@financelog.com.br) e uma senha. Ao abrir o programa, haverá um prompt para que a pessoa insira essas credenciais e acesse os serviços. </p>

<a href="https://github.com/user-attachments/assets/ac96d366-030d-4014-8cc4-7615e9d301b8">
  <img src="https://github.com/user-attachments/assets/ac96d366-030d-4014-8cc4-7615e9d301b8" alt="Login" />
</a>

<h3> Tela de Autenticação Individual </h3>

<p> Esta tela representa a autenticação individual de cada usuário no sistema FinanceLog. Cada membro do time financeiro irá criar um PIN de 4 caracteres, que será utilizado para acessar seu perfil pessoal no sistema. Como parte de um software com um nível de segurança robusto, essa tela garante que cada acesso ao perfil seja protegido e exclusivo para cada usuário. </p>

<a href="https://github.com/user-attachments/assets/1f9e5985-4ef7-4612-bafd-b7145d8813b3">
  <img src="https://github.com/user-attachments/assets/1f9e5985-4ef7-4612-bafd-b7145d8813b3" alt="Tela Autenticação"/>
</a>

<h3> Menu Principal do Gestor </h3>

<p> Esta tela exibe o menu principal, mostrando a visão que um gestor financeiro de uma empresa X teria. O menu apresenta todas as ações disponíveis de maneira simples e fácil de visualizar, permitindo ao gestor acessar rapidamente as funções e ferramentas necessárias para a gestão financeira da empresa. </p>

<a href="https://github.com/user-attachments/assets/3dbeaf11-29f6-4abe-bec3-47e305ca3a6f">
  <img src="https://github.com/user-attachments/assets/3dbeaf11-29f6-4abe-bec3-47e305ca3a6f" alt="Menu Principal"/>
</a>

<h3> Análise de Gráficos e Relatórios Gerados </h3>

<p> Neste menu menor, serão exibidos os gráficos que os funcionários financeiros enviarão para análise dos gestores, que são os chefes de cada squad. Após a análise e o salvamento dos dados pelos gestores, o sistema gerará automaticamente um relatório baseado no gráfico analisado. Esse relatório será então armazenado na aba de gerenciamento de relatórios. </p>

<a href="https://github.com/user-attachments/assets/5338a228-6e7e-48d1-8489-941009aa321f">
  <img src="https://github.com/user-attachments/assets/5338a228-6e7e-48d1-8489-941009aa321f" alt="Relatório e Anotações"/>
</a>

<h3> Gráficos Pendentes </h3>

<p> Nesta tela, é exibido um exemplo de um gráfico gerado pelos funcionários e enviado para análise. O gestor pode adicionar anotações diretamente no gráfico e, em seguida, enviar o relatório para seu squad. O sistema gerará automaticamente um relatório com base na análise e nas anotações feitas pelo gestor. As anotações serão salvas automaticamente. Caso o gestor decida deletar a análise, ela continuará disponível para ser revisada e analisada em outro momento. </p>

<a href="https://github.com/user-attachments/assets/10a41195-7704-419e-b429-f545a2e6efe4">
  <img src="https://github.com/user-attachments/assets/10a41195-7704-419e-b429-f545a2e6efe4" alt="Relatório e Anotações"/>
</a>

<h3> Menu dos Orçamentos </h3>

<p> Nesta tela, o gestor visualiza os orçamentos preparados pelos consultores. O gestor pode observar o documento e, se necessário, fazer anotações sobre o orçamento, indicando como deseja controlar e melhorar a proposta. Essas anotações são específicas para o gestor e são salvas automaticamente. Durante uma reunião com os consultores para discutir alterações no orçamento, o gestor pode abrir o documento com suas anotações.

Quando um consultor cria um orçamento e faz anotações, essas anotações são automaticamente visíveis para outros gestores e consultores. Se o consultor decidir deletar o documento, a exclusão será aplicada para todos os usuários do sistema, não apenas para o consultor que realizou a ação. Caso o gestor exclua o documento, a alteração será restrita apenas ao seu próprio acesso. </p>

<a href="https://github.com/user-attachments/assets/fc13445e-7f0a-4466-a9f5-adef3c3d0fec">
  <img src="https://github.com/user-attachments/assets/fc13445e-7f0a-4466-a9f5-adef3c3d0fec" alt="WhatsApp Image 2024-09-12 at 16 21 12"/>
</a>

<h3> Visualização do Orçamento </h3>

<p> Após o gestor abrir o orçamento, ele pode adicionar anotações baseadas em suas interpretações. No entanto, o gestor tem apenas permissão para visualizar o documento e adicionar comentários; ele não pode alterar o conteúdo do orçamento. </P>

<a href="https://github.com/user-attachments/assets/4cc5b56f-7206-4984-9c16-4c25f5e89112">
  <img src="https://github.com/user-attachments/assets/4cc5b56f-7206-4984-9c16-4c25f5e89112" alt="Visualização do Orçamento"/>
</a>

<h3> Menu de Conversas </h3>

<p> Este menu no perfil do gestor financeiro inclui as conversas com seu squad, permitindo tanto conversas particulares quanto em grupos. Além disso, o gestor pode se comunicar com os consultores. Essa funcionalidade facilita a comunicação, permitindo que o gestor discuta melhorias com seu squad, proponha melhorias para os consultores ou forneça feedbacks. Assim, a comunicação é mais eficiente e direta, promovendo uma colaboração mais eficaz entre todos os envolvidos. </P>

<a href="https://github.com/user-attachments/assets/b51a8c56-f76a-4465-aa18-23f90387c6d3">
  <img src="https://github.com/user-attachments/assets/b51a8c56-f76a-4465-aa18-23f90387c6d3" alt="Menu Conversas"/>
</a>

<h3> Tela da Conversa </h3>

<p> Aqui temos um exemplo onde um gestor está informando seu squad sobre um treinamento agendado para a equipe, com o objetivo de melhorar a produtividade e a colaboração no time. Além de se comunicar com seu próprio squad, o gestor também pode conversar com outros gestores e consultores. Essa funcionalidade permite uma troca de informações mais ampla e eficaz, facilitando a coordenação de iniciativas e a implementação de melhorias tanto dentro do time quanto com outros consultores e equipes. </P>

<a href="https://github.com/user-attachments/assets/3ed3795b-c50a-46c4-876d-6fe956c7bfc7">
  <img src="https://github.com/user-attachments/assets/3ed3795b-c50a-46c4-876d-6fe956c7bfc7" alt="Conversas Abertas" />
</a>

<h3> Relatório e Transações Pendentes </h3>

<p> Nesta tela, são exibidos relatórios e transações pendentes que foram realizados pela sua equipe e enviados para sua aprovação. Você pode revisar cada relatório e transação e, com base na sua análise, aprovar ou recusar as transações. A imagem exemplifica uma situação onde um membro do seu squad enviou um relatório de uma transação financeira, que está aguardando a análise do seu gestor. Esta funcionalidade garante que você tenha controle sobre os documentos e transações antes de sua finalização, assegurando que todas as informações estejam corretas e de acordo com as políticas da empresa. </P>

<a href="https://github.com/user-attachments/assets/daeeb4f8-8193-4c10-8979-c21f1941f4a9">
  <img src="https://github.com/user-attachments/assets/daeeb4f8-8193-4c10-8979-c21f1941f4a9" alt="Relatórios e Transações Pendentes"/>
</a>

<h3> Exemplo de Transação solicitada </h3>

<p> Nesta tela, é exibida a visão do gestor ao abrir um relatório de transação. O documento inclui uma descrição indicando o membro que enviou a solicitação. O gestor tem a opção de revisar o relatório e decidir se aprova ou recusa a transação. Após a decisão, o gestor pode enviar a aprovação ou recusa de volta para quem solicitou a transação, garantindo que o processo de validação e controle financeiro seja eficaz e transparente. </P>

<a href="https://github.com/user-attachments/assets/f6415986-a2dc-4e70-8ab4-31900fbba18e">
  <img src="https://github.com/user-attachments/assets/f6415986-a2dc-4e70-8ab4-31900fbba18e" alt="Relatórios e Transações Pendentes"/>
</a>

<h3> Gerenciamento de Relatórios </h3>

<p> Nesta tela, o gestor pode gerenciar todos os relatórios que aprovou, bem como aqueles que foram automaticamente gerados pelo sistema a partir dos gráficos salvos. O gestor tem a opção de revisar, salvar ou excluir os relatórios conforme necessário.

No exemplo mostrado, um relatório geral da equipe foi enviado por outro gestor para sua aprovação. Como o relatório foi aprovado, ele agora está na aba de gerenciamento do gestor. O gestor pode acessar este documento para revisá-lo novamente, analisar o que foi considerado e decidir se há necessidade de mais ajustes ou ações. </P>

<a href="https://github.com/user-attachments/assets/804f6245-f94a-4252-baa4-33fae01a4f7e">
  <img src="https://github.com/user-attachments/assets/804f6245-f94a-4252-baa4-33fae01a4f7e" alt="Exemplo de Relatório de Transação"/>
</a>

<h3> Visualização do Documento </h3>

<p> Nesta tela, quando o gestor abre um documento do menu de gerenciamento, ele tem a capacidade de adicionar anotações diretamente no relatório. No exemplo mostrado, o gestor recebeu um relatório de outro gestor que identificou um problema em seu squad e está buscando uma solução. O gestor está fazendo uma análise detalhada do relatório e adicionou uma anotação sugerindo que talvez um treinamento seja uma solução interessante para o problema identificado.

Isso permite uma comunicação eficaz e a colaboração entre gestores, facilitando a troca de ideias e a resolução de problemas dentro da equipe. O gestor pode salvar suas anotações e revisar o relatório conforme necessário para garantir que a solução proposta seja a mais adequada.</p>

<a href="https://github.com/user-attachments/assets/3100cb51-7bc0-40d0-ac28-18a68c48307e">
  <img src="https://github.com/user-attachments/assets/3100cb51-7bc0-40d0-ac28-18a68c48307e" alt="Gerenciamento de Relatórios com Anotações"/>
</a>


