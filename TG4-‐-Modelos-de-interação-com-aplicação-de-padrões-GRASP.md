<h1> Diagrama de Sequência </h1>
<img src="https://github.com/user-attachments/assets/395f3f54-ac96-4a55-a837-b4fe1ee54a7d" alt="FinanceLog Sequence Diagram">

# Padrões GRASP Aplicados no Sistema FinanceLog

## 1. Criador
- **Aplicação**: O objeto `SistemaFinanceiro` é responsável por criar instâncias de objetos como `Relatório`, `Gráfico`, `Orçamento` e `Transação`.
- **Motivo**: Como `SistemaFinanceiro` centraliza as operações financeiras e possui o contexto necessário, ele é o mais adequado para instanciar objetos relacionados. Isso garante que a criação de objetos específicos ocorra de forma controlada e com as informações corretas, mantendo a consistência dos dados financeiros.

## 2. Especialista em Informação
- **Aplicação**: O padrão Information Expert foi aplicado ao `Relatório`, `Gráfico`, `Orçamento` e `SistemaFinanceiro`.
- **Motivo**: Atribuir responsabilidades aos objetos que detêm o conhecimento necessário para realizá-las facilita a organização e evita a duplicação de responsabilidades, o que reduz erros e complexidade no sistema.
    - O `Relatório` é responsável por coletar e exibir dados relevantes para análises financeiras.
    - O `Orçamento` é responsável por controlar e monitorar os dados de receitas e despesas.
    - O `SistemaFinanceiro` fornece as informações necessárias para que os módulos de `Relatório` e `Gráfico` possam gerar visualizações detalhadas.

## 3. Controlador
- **Aplicação**: O objeto `ControladorFinanceiro` age como intermediário entre a `InterfaceUsuario` e o sistema.
- **Motivo**: O `ControladorFinanceiro` permite uma separação clara entre a interface do usuário e a lógica de negócios, delegando responsabilidades de forma controlada. Esse padrão evita que a `InterfaceUsuario` tenha que lidar diretamente com a lógica complexa do sistema financeiro, promovendo uma arquitetura mais modular e facilitando futuras alterações.

## 4. Alta Coesão
- **Aplicação**: Este padrão foi aplicado ao `Relatório`, `Orçamento`, `Gráfico` e `SistemaFinanceiro`.
    - Cada objeto tem responsabilidades específicas e limitadas: `Relatório` se concentra na geração e exibição de dados financeiros; `Orçamento` controla e monitora dados de receitas e despesas; `Gráfico` visualiza dados financeiros em gráficos.
- **Motivo**: Manter cada objeto focado em uma responsabilidade específica aumenta a coesão, facilita a manutenção e melhora a legibilidade do código. Objetos coesos são menos propensos a erros e mais fáceis de modificar.

## 5. Baixo Acoplamento
- **Aplicação**: O padrão de baixo acoplamento foi aplicado ao `ControladorFinanceiro`, `SistemaFinanceiro`, `Relatório` e `Gráfico`.
- **Motivo**: Garantir que os módulos interajam de forma limitada e independente permite que eles sejam alterados ou substituídos sem impactar outros módulos. O `ControladorFinanceiro` atua como mediador, garantindo que as interações entre `InterfaceUsuario` e `SistemaFinanceiro` ocorram de forma indireta, mantendo baixo o acoplamento entre eles e facilitando a adaptação do sistema a novas funcionalidades ou alterações.

## 6. Polimorfismo
- **Aplicação**: Utilizado para permitir que `Relatório` e `Gráfico` implementem métodos específicos para diferentes tipos de relatórios e visualizações financeiras.
    - O sistema pode ter uma classe base `RelatorioBase` e subclasses como `RelatorioFinanceiro` e `RelatorioOrcamentario`, que implementam funcionalidades específicas para cada tipo de relatório.
- **Motivo**: O polimorfismo permite que diferentes tipos de relatórios e gráficos sejam gerados dinamicamente com base nas necessidades do usuário. Isso torna o sistema mais flexível e expansível, permitindo a adição de novos tipos de relatórios e gráficos sem modificar a estrutura principal do sistema.

## 7. Indireção
- **Aplicação**: A `InterfaceUsuario` e o `SistemaFinanceiro` interagem através do `ControladorFinanceiro`, que atua como intermediário.
- **Motivo**: O uso de um intermediário reduz o acoplamento entre a interface e o sistema principal, permitindo que ambos evoluam de forma independente. Isso é especialmente útil para separar a lógica de apresentação e de negócios, promovendo uma arquitetura que facilita a manutenção e o desenvolvimento futuro do sistema.

## 8. Variações Protegidas
- **Aplicação**: As interações com `Relatório`, `Gráfico` e `Orçamento` são protegidas por interfaces ou abstrações que encapsulam a funcionalidade e detalhes de implementação.
- **Motivo**: Utilizar variações protegidas ajuda a reduzir o impacto de mudanças no sistema. Por exemplo, se for necessário modificar a forma como os relatórios são gerados ou como os gráficos são visualizados, essas alterações podem ser feitas sem impactar o restante do sistema. Isso torna o sistema mais robusto a mudanças e facilita a adaptação a novos requisitos ou melhorias.

## Resumo da Aplicação dos Padrões GRASP

A aplicação dos padrões GRASP no projeto `FinanceLog` proporciona um design robusto, flexível e de fácil manutenção. Os padrões foram aplicados para resolver problemas específicos e atender às necessidades das pequenas e médias empresas que utilizam o sistema, garantindo:

- **Modularidade**: Cada componente do sistema tem uma responsabilidade clara e coesa, o que facilita a manutenção.
- **Flexibilidade e Extensibilidade**: Polimorfismo e variações protegidas permitem que o sistema seja facilmente adaptado a novos requisitos, como a adição de diferentes tipos de relatórios e gráficos.
- **Baixo Acoplamento e Alta Coesão**: A arquitetura minimiza as dependências entre os componentes, o que facilita a implementação de novas funcionalidades sem interferir nos módulos existentes.
- **Segurança e Confiabilidade**: O sistema centraliza a lógica de criação e controle financeiro no `SistemaFinanceiro`, garantindo que os dados sejam gerenciados e exibidos de forma consistente e segura.

A aplicação dos padrões GRASP contribui para que o `FinanceLog` seja uma solução acessível, personalizável e segura, atendendo de maneira eficaz às necessidades específicas das pequenas e médias empresas.
