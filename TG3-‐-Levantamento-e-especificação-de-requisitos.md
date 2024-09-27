<h1> Especificação Suplementar </h1>
<h2> Histórico de revisões </h2>
<table style="width: 100%; border-collapse: collapse;">
    <tr>
        <th style="text-align: left;">Versões</th>
        <th style="text-align: left;">Data</th>
        <th style="text-align: left;">Descrição</th>
        <th style="text-align: left;">Autor</th>
    </tr>
    <tr>
        <td style="text-align: left;">Minuta da concepção</td>
        <td style="text-align: left;">18/09/2024</td>
        <td style="text-align: left;">Primeira minuta. A ser refinada, principalmente durante a elaboração.</td>
        <td style="text-align: left;">Beatriz</td>
    </tr>
</table>
<h3> Introdução </h3>
<p> Este documento é o repositório de todos os requisitos do FinanceLog não documentados nos casos de uso.</p>

<h2> Requisitos Funcionais </h2>

<ul>
    <li>
        <h3>Autenticação de Usuários:</h3>
        <p>O sistema deverá permitir que os usuários se registrem e façam login no sistema.</p>
    </li>
    <li>
        <h3>Personalização:</h3>
        <p>O sistema deve permitir que as pequenas e médias empresas personalizem campos e categorias de acordo com suas necessidades.</p>
    </li>
    <li>
        <h3>Relatórios Financeiros:</h3>
        <p>O sistema deve gerar relatórios financeiros detalhados com base nos dados inseridos e deve permitir a geração de gráficos para visualização de dados financeiros.</p>
    </li>
    <li>
        <h3>Configuração de Documentos:</h3>
        <p>O sistema deve permitir que os usuários criem, visualizem, editem e exportem documentos como orçamentos, gráficos e relatórios.</p>
    </li>
</ul>

<h2> Requisitos não Funcionais </h2>

<ul>
    <li>
        <h3>Desempenho:</h3>
        <p>O sistema deve ter tempos de resposta rápidos, garantindo que as operações, como geração de relatórios e análises, sejam realizadas em poucos segundos.</p>
    </li>
    <li>
        <h3>Segurança:</h3>
        <p>O sistema deve garantir a proteção dos dados financeiros através de criptografia e autenticação segura para todos os usuários.</p>
    </li>
    <li>
        <h3>Usabilidade:</h3>
        <p>A interface do sistema deve ser intuitiva e fácil de usar.</p>
    </li>
    <li>
        <h3>Compatibilidade:</h3>
        <p>O sistema deve ser compatível com múltiplos dispositivos, incluindo desktops e dispositivos móveis.</p>
    </li>
    <li>
        <h3>Conformidade:</h3>
        <p>O sistema deve estar em conformidade com todas as regulamentações financeiras e fiscais relevantes, assegurando operações legais e seguras.</p>
    </li>
    <li>
        <h3>Escalabilidade:</h3>
        <p>O sistema deve ser capaz de suportar um aumento no volume de dados e no número de usuários sem comprometer o desempenho.</p>
    </li>
</ul>

<h3> Regras de Negócio </h3>
<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>Regra</th>
            <th>Mutabilidade</th>
            <th>Fonte</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>Os usuários devem ter a capacidade de personalizar campos de acordo com suas necessidades específicas.</td>
            <td>Alta. Para atender diferentes tipos de empresas.</td>
            <td>Política de Personalização do Sistema</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Os analistas devem poder gerar relatórios financeiros detalhados que atendam às necessidades de gestão.</td>
            <td>Baixa. Requisito essencial para a funcionalidade.</td>
            <td>Requisitos Funcionais do FinanceLog</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Todos os acessos aos dados financeiros devem ser realizados mediante autenticação segura para proteger informações sensíveis.</td>
            <td>Baixa. Para garantir a segurança dos dados.</td>
            <td>Política de Segurança da Informação</td>
        </tr>
        <tr>
            <td>4</td>
            <td>O sistema deve atender exclusivamente pequenas e médias empresas, focando em suas necessidades específicas.</td>
            <td>Média. Para garantir foco nas necessidades do público-alvo.</td>
            <td>Diretrizes de Acesso do Sistema</td>
        </tr>
    </tbody>
</table>

