# Aprenda+ | Cursos e matrículas

Atividade prática de Banco de Dados sobre o catálogo de cursos da plataforma Aprenda+. O projeto usa Python, PyMongo e MongoDB. No terminal, é possível consultar cursos, matricular alunos, registrar progresso e ver os relatórios da coordenação.

## Configuração

1. Abra a pasta do projeto no terminal com Python 3.10 ou superior e instale as dependências.

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Crie um arquivo `.env` na raiz do projeto, ao lado de `requirements.txt`. Adicione as duas linhas abaixo e preencha `MONGO_URI` com a URI da sua conexão. Use o nome de um banco vazio em `MONGO_DB`.

   ```dotenv
   MONGO_URI=sua_uri_do_mongodb
   MONGO_DB=aprenda_mais
   ```

   Use o Atlas ou um replica set, pois as operações de matrícula usam transações. No Atlas, autorize seu IP e use um usuário do banco com acesso de leitura e escrita. A atualização do validador de uma coleção antiga exige permissão para executar `collMod`.

3. Teste a conexão, carregue os dados e abra o menu.

   ```bash
   python -m mongo_cursos.conexao
   python -m mongo_cursos.seed
   python -m mongo_cursos.main
   ```

## Demonstração

- Na primeira carga, o script mostra que o banco rejeitou um curso com preço negativo. Em um banco vazio, são inseridos 30 cursos de 5 categorias, 10 alunos e 30 matrículas. Ao rodar a carga de novo imediatamente, os totais se mantêm.
- No menu, deixe os filtros em branco para listar todos os cursos. A busca aceita categoria, preço máximo e tag.
- Para matricular, escolha o aluno e o curso pelo número exibido na tela. O banco impede matrículas duplicadas e novas matrículas em cursos sem vaga.
- Para testar a avaliação, escolha uma matrícula, atualize o progresso para 100% e atribua uma nota de 1 a 5.
- A opção de relatórios mostra o total de cursos por categoria, o total de matrículas com progresso médio por curso e a média das avaliações por curso.

## Como os dados foram organizados

| Coleção | Decisão |
|---|---|
| `cursos` | Os módulos e o instrutor ficam dentro do curso porque a página de detalhes costuma mostrar tudo junto. Cada curso tem seu próprio conjunto de módulos, cujo tamanho precisa respeitar o limite de 16 MB por documento. A busca resumida omite os módulos por projeção. |
| `alunos` | Cada aluno tem um documento próprio. Isso permite localizar e atualizar seus dados uma única vez, mesmo quando ele participa de mais de um curso. O e-mail tem índice único. |
| `matriculas` | Cada matrícula guarda as referências `aluno_id` e `curso_id`. Progresso e nota são consultados e modificados diretamente nesse documento. Um índice único no par impede que o mesmo aluno se matricule duas vezes no mesmo curso. |

## Quando seria um erro guardar as matrículas no curso?

Em uma turma com muitas inscrições, o array cresceria junto com a quantidade de alunos e poderia atingir os 16 MB. Além disso, atualizar progresso e avaliações de vários alunos concentraria as escritas no mesmo documento de curso. Com uma coleção de matrículas, cada atualização atinge apenas a inscrição correspondente, e os relatórios podem agrupar os dados por curso ou aluno.

## Arquivos principais

- `conexao.py` abre a conexão a partir das variáveis de ambiente.
- `seed.py` configura as coleções e os índices, testa a validação e cria dados de demonstração.
- `repositorio.py` reúne as consultas, atualizações e agregações.
- `main.py` apresenta o menu e recebe as escolhas do usuário.
