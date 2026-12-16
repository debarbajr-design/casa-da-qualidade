# casa-da-qualidade
Casa da Qualidade — IFSul Sapucaia | Projeto de Produtos
Aplicação web interativa da Casa da Qualidade (QFD — Quality Function Deployment) desenvolvida como ferramenta de apoio didático para estudantes do 4º semestre de Engenharia Mecânica.

Funciona diretamente no navegador, sem necessidade de instalação ou servidor.

✨ Funcionalidades Principais

Matriz QFD Interativa (RC × RP):

Adição e remoção dinâmica de Requisitos do Cliente (RC) e Requisitos do Produto (RP).

Células de relacionamento com alternância por clique (Vazio → △ 1 → ○ 3 → ◉ 9) e limpeza com o botão direito.

Telhado da Casa da Qualidade (RP × RP): Malha diagonal em SVG com losangos completos alinhados às colunas dos RPs, suportando correlações ++, +, - e --.

Avaliação do Cliente (Importância 1–5 e Modelo Kano: L / O / E).

Benchmarking de Mercado (Nosso Produto + concorrentes dinâmicos).

Qualidade Planejada (Plano/Meta, Índice de Melhoria, Argumento de Vendas e Peso Relativo %).

Aba Gráficos & Análise de Decisão:

4 cartões executivos de KPI.

Gráfico de Pareto dos Requisitos do Produto (participação individual e % acumulado).

Gráfico de Benchmarking alternável entre Radar e Barras.

Ranking de Prioridade dos Requisitos do Produto.

Exportações:

Baixar PDF: Gera um relatório completo e diagramado em 3 páginas A4 Paisagem (Matriz QFD, KPIs + Gráficos lado a lado e Ranking Técnico).

Exportar para Google Docs: Copia a tabela resumida do ranking (Pos., Código, Requisito do Produto, Imp. Técnica e Participação %) pronta para colar no Google Docs (Ctrl + V) ou baixar como arquivo .doc.

Manual do Aluno Integrado:

Botão Manual do Aluno na barra superior com o passo a passo de preenchimento, escalas e fórmulas diretamente dentro do aplicativo.

Usabilidade:

Paleta de cores pastéis com alto contraste de leitura.

Salvamento automático em segundo plano via localStorage.

Inicia limpa por padrão, com botão Exemplo (para demonstração) e botão Limpar (com ícone de pincel).

🚀 Como Usar

Acesse o link publicado pelo GitHub Pages (ou abra o arquivo index.html diretamente no navegador).

Preencha os Requisitos do Cliente (RC) e do Produto (RP), ou clique em Exemplo na barra superior para ver uma matriz preenchida.

Consulte o botão Manual do Aluno sempre que tiver dúvidas sobre escalas, símbolos ou cálculos.

Ao finalizar, clique em Baixar PDF para gerar o relatório de entrega da disciplina.

🛠️ Tecnologias Utilizadas

HTML5 (aplicação em arquivo único: index.html)

Tailwind CSS (estilização em paleta pastel)

Lucide Icons (ícones da interface)

Chart.js (gráficos de Pareto e Benchmarking)

html2canvas + jsPDF (geração direta de PDF em A4 Paisagem)

localStorage (persistência local automática no navegador)

📁 Arquivos do Repositório

index.html — Aplicação web completa da Casa da Qualidade (QFD).

manual_qfd_engenharia_mecanica.md — Manual prático do aluno em formato Markdown.

README.md — Apresentação e documentação do projeto.
