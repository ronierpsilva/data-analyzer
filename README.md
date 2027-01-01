# 📊 Data Analyzer

    Analise dados de planilhas e gere relatórios visuais — sem instalar nada, direto no navegador.

## 💡 Sobre o projeto

O Data Analyzer é uma aplicação web de página única (single-file HTML) que transforma planilhas em gráficos, indicadores de status e relatórios prontos para imprimir.

Não precisa de backend, banco de dados, instalação ou login. Basta abrir o arquivo no navegador, importar um .csv ou .xlsx e pronto: cada coluna numérica vira um parâmetro analisado automaticamente, com classificação em 🟢 Normal, 🟡 Atenção ou 🔴 Crítico.

Foi pensado para ser genérico de propósito — a mesma ferramenta serve para notas de alunos, controle de estoque, indicadores financeiros, exames laboratoriais, métricas de produção e qualquer planilha que tenha números e faixas de tolerância.
## 📸 Screenshots

### Tela de parâmetros 
<img src="screenshots/dash.png" width="600" /> 

### Gráfico de linha 
<img src="screenshots/graficosdelinhas.png" width="600"/>

### Gráfico de barra e rosquinha 
<img src="screenshots/barraerosquinha.png" width="600" /> 

### Relatório em PDF 
<img src="screenshots/relatorio.png" width="600"/>

## ✨ Funcionalidades

📥 Importação de planilhas — aceita .csv (detecção automática de separador , ; ou tab), .xlsx e .xls. Entende decimais com vírgula ou ponto.

 🤖 Detecção automática de parâmetros — colunas numéricas viram parâmetros com estatísticas (N, média, mín, máx) e distribuição de status.

⚙️ Regras personalizáveis — cada parâmetro aceita condições do tipo menor que, maior que ou entre, avaliadas em ordem, com mensagem própria por regra.

📊 Gráficos interativos — três visualizações:

       Barras: média por parâmetro ou valores por linha (um aluno/produto por barra)

        Rosca: distribuição global de status

 📈 Evolução individual: uma linha por aluno, com pontos coloridos pelo status — ideal para ver progresso ao longo de bimestres/meses

 📄 Relatório completo — cards de estatísticas, destaques (maiores melhoras e alunos que precisam de atenção), tabela por parâmetro e tabela por aluno com média, evolução e status atual.

    🖨️ PDF minimalista — layout de impressão pensado para papel: sem menus, bordas finas, cores suaves de status, cabeçalho com data e rodapé discreto.

 🖍️ Pré-visualização colorida — as células da planilha aparecem coloridas conforme o status de cada valor.

  💾 Persistência local — tudo é salvo automaticamente no localStorage do navegador. Backup em JSON com um clique.

  🗂️ Múltiplos projetos — organize análises diferentes em projetos separados.

## 🚀 Como usar

1. Baixe o projeto <br>
bash <br>
git clone https://github.com/ronierpsilva/data-analyzer.git <br>
Ou simplesmente baixe o arquivo index.html. <br>

2. Abra no navegador <br>
Não precisa de servidor. Dê duplo clique em index.html ou arraste o arquivo para o navegador. <br>

3. Importe uma planilha <br>
Clique em ⬆️ Importar e selecione um .csv ou .xlsx. As colunas numéricas viram parâmetros automaticamente. <br>

4. Ajuste e analise <br>
Defina os limites Mín/Máx e, se quiser, crie regras específicas. Depois navegue entre as abas Parâmetros, Gráficos e Relatório. <br>
📚 Exemplos de uso
🎓 Notas de alunos

Planilha notas.csv:
csv

Aluno;Matemática;Português;Ciências;História <br>
Ana;8.5;7.0;9.0;8.0 <br>
Bruno;5.5;6.0;4.5;6.5 <br>
Carla;9.0;8.5;7.5;9.5 <br>
Diego;4.0;5.0;6.0;3.5 <br>
Elena;7.5;9.0;8.0;7.0 <br>

Configuração sugerida em cada matéria:

    Mínimo: 0 · Máximo: 10

    Regra 1: Menor que 5 → 🔴 Crítico — "Reprovado"

    Regra 2: Entre 5 e 7 → 🟡 Atenção — "Recuperação"

## 📈 Evolução ao longo do ano

Para ver a melhora de cada aluno, use uma coluna por período (bimestre, mês, etapa):
csv

Aluno;1º Bimestre;2º Bimestre;3º Bimestre;4º Bimestre <br>
Ana;6.0;7.0;8.0;9.0 <br>
Bruno;5.0;5.5;6.0;6.5 <br>
Carla;8.0;8.5;7.5;9.0 <br>
Diego;4.0;5.0;6.0;7.0 <br>

Com as regras 5/7 aplicadas em todos os períodos:

    O gráfico "Média por parâmetro" mostra a evolução da turma (barras por período).

    O gráfico "📈 Evolução Individual" mostra uma linha por aluno — os pontos ficam coloridos pelo status de cada período, então dá para ver o momento em que o aluno cruzou a faixa de aprovação.

    No Relatório, a tabela "Desempenho por aluno" traz notas por período, média, evolução (último − primeiro, com + em verde) e status atual.

    A seção "⭐ Destaques" lista as maiores melhoras e quem precisa de atenção.

    ⚠️ A primeira coluna deve ser o nome do aluno (texto). É ela que vira o rótulo dos gráficos e da tabela por aluno.

## 📦 Entrada e saída de produtos

Planilha estoque.csv:
csv

Produto;Entrada;Saída;Estoque <br>
Parafuso;100;80;20 <br>
Porca;50;45;5 <br>
Arruela;200;150;50 <br>

Configuração no parâmetro Estoque:

    Mínimo: 10 · Máximo: 100

    Regra: Menor que 10 → 🔴 Crítico — "Risco de ruptura"

## 🩺 Exames laboratoriais

Planilha com colunas como Paciente, Glicose, Colesterol, Hemoglobina. Basta ajustar os limites de referência de cada exame — o app já classifica automaticamente cada paciente.
## 🖥️ Tecnologias
Tecnologia	Uso
HTML5 + CSS (Tailwind via CDN)	Interface <b>
JavaScript vanilla	Toda a lógica da aplicação  <b>
Chart.js	Gráficos de barras, rosca e linhas  <b>
SheetJS (xlsx)	Leitura de arquivos .xlsx / .xls  <b>
localStorage	Persistência dos projetos  <b>

Nenhuma etapa de build. Um único arquivo .html e pronto.  <b>

## 🧠 Como funciona a lógica de status

Cada valor de um parâmetro é classificado assim:

    As regras personalizadas são avaliadas de cima para baixo. A primeira que casar define o status.

    Se nenhuma regra casar, o app usa Mín/Máx:

        dentro da faixa → 🟢 Normal

        abaixo do mínimo → 🔴 Crítico

        acima do máximo → 🔴 Crítico

No gráfico de barras "por parâmetro" e no badge do card, é exibido o pior status encontrado entre os valores (🔴 > 🟡 > 🟢).

No badge da tabela por aluno, por outro lado, vale o status do último período — é a situação atual do aluno. A seção Destaques usa o pior status histórico, para chamar atenção de quem já teve problema em algum momento.
## 💾 Backup e privacidade

    Os dados ficam apenas no seu navegador (localStorage). Nada é enviado para servidores.

    Use ⬇️ Exportar backup para salvar um .json com todos os projetos.

    Use ⬆️ Importar com um .json para restaurar o backup em outro navegador ou máquina.

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir uma issue com sugestões ou um pull request com melhorias.

Ideias de evolução:

    □

    Presets de configuração (ex.: "notas", "estoque", "exames") aplicam Mín/Máx e regras de uma vez
    □

    Exportar a tabela por aluno em CSV
    □

    Gráfico de barras empilhadas (quantos alunos em cada status por período)
    □

    Filtro/destaque de um aluno no gráfico de evolução
    □

    Fórmulas calculadas entre colunas (ex.: Estoque = Entrada − Saída)
    □

    Tema escuro

<p align="center"> Feito com 💙 para quem vive de planilha. </p>

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
