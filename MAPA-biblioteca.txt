#include <stdio.h>
#include <time.h>
#include <stdlib.h>
#include <string.h>
#include <stdbool.h>
#include <ctype.h>

#define MAX_LIVROS 100
#define MAX_USUARIOS 100
#define MAX_EMPRESTIMOS 100

struct CadastroDeLivro
{
  int codigo;
  char titulo[100];
  char autor[80];
  char editora[60];
  int anoDePublicacao;
  int numeroDeExemplaresDisponivel;
  char status[15];
};

struct CadastroDeLivro arrayLivros[MAX_LIVROS];
int totalLivros = 0;

struct CadastroDeUsuario
{
  int matricula;
  char nomeCompleto[100];
  char curso[50];
  char telefone[15];
  char dataDeCadastro[11];
};

struct CadastroDeUsuario arrayUsuarios[MAX_USUARIOS];
int totalUsuarios = 0;

struct SistemaDeEmprestimo
{
  int codigoDoEmprestimo;
  int matriculaDoUsuario;
  int codigoDoLivro;
  char dataDoEmprestimo[11];
  char dataDeDevolucao[11];
  char status[15];
};

struct SistemaDeEmprestimo emprestimos[MAX_EMPRESTIMOS];
int totalEmprestimos = 0;

struct Data
{
  int dia;
  int mes;
  int ano;
};

struct CadastroDeLivro pesquisarLivroPorCodigo(int codigo);
struct CadastroDeLivro pesquisarLivroPorTitulo(char *titulo);
struct CadastroDeLivro pesquisarLivrosPorAutor(char *autor);
void exibirBanner(void);
char *DiaMesAno();
void cadastrarLivro();
void cadastrarUsuario();
void realizarEmprestimo(void);
void realizarDevolucao(void);
bool pesquisarUsuario(int matricula);
bool validarUsuarioPorMatricula(int matricula);
void listarEmprestimosAtivos(void);
void maisEmprestados(void);
bool renovacaoDeEmprestimo(int codigoDoEmprestimo);
void menuPrincipal(void);
void limparBuffer();
void listarLivrosDisponiveis(void);
void salvarEmprestimo(int codigoDoLivro, int matriculaUsuario);
void atualizarStatusDoLivro(int codigoDoLivro, char *novoStatus);
void processarEmprestimo(struct CadastroDeLivro livro);
void atualizarStatusDoEmprestimo(int codigoDoEmprestimo, char *novoStatus);
bool codigoLivroExiste(int codigo);
bool tituloLivroExiste(char *titulo);
bool livroCompletoExiste(char *titulo, char *autor);
char *adicionarDias(char *dataInicial, int dias);
int calcularDiasAtraso(char *dataDevolucao);

// Função principal: exibe banner e inicia o menu principal do sistema
int main(void)
{
 
  exibirBanner();
  menuPrincipal();
}

// Calcula quantos dias de atraso um empréstimo tem (positivo = atrasado, negativo = dentro do prazo)
int calcularDiasAtraso(char *dataDevolucao)
{
  struct tm tmDevolucao = {0};
  struct tm tmAtual = {0};

  // Converter data de devolução prevista
  sscanf(dataDevolucao, "%d/%d/%d",
         &tmDevolucao.tm_mday,
         &tmDevolucao.tm_mon,
         &tmDevolucao.tm_year);
  tmDevolucao.tm_mon -= 1;
  tmDevolucao.tm_year -= 1900;
  tmDevolucao.tm_hour = 12;

  // Pegar data atual
  time_t agora = time(NULL);
  struct tm *atual = localtime(&agora);
  tmAtual = *atual;

  // Converter para time_t e calcular diferença
  time_t tempoDevolucao = mktime(&tmDevolucao);
  time_t tempoAtual = mktime(&tmAtual);

  // Diferença em segundos / 86400 = diferença em dias
  int diasDiferenca = (int)difftime(tempoAtual, tempoDevolucao) / 86400;

  return diasDiferenca; // Positivo = atrasado, negativo = ainda dentro do prazo
}

// Adiciona X dias a uma data e retorna a nova data no formato DD/MM/AAAA
char *adicionarDias(char *dataInicial, int dias)
{
  static char novaData[40];
  struct tm tm = {0};

  sscanf(dataInicial, "%d/%d/%d", &tm.tm_mday, &tm.tm_mon, &tm.tm_year);
  tm.tm_mon -= 1;
  tm.tm_year -= 1900;
  tm.tm_hour = 12;

  time_t tempo = mktime(&tm);

  tempo += dias * 86400;

  struct tm *novoTm = localtime(&tempo);

  snprintf(novaData, sizeof(novaData), "%02d/%02d/%d",
           novoTm->tm_mday,
           novoTm->tm_mon + 1,
           novoTm->tm_year + 1900);

  return novaData;
}

// Atualiza o status de um empréstimo no arquivo (ATIVO, DEVOLVIDO, RENOVADO)
void atualizarStatusDoEmprestimo(int codigoEmprestimo, char *novoStatus)
{
  FILE *arquivo, *temp;
  struct SistemaDeEmprestimo emprestimo;

  arquivo = fopen("emprestimos.txt", "r");
  temp = fopen("temp.txt", "w");

  if (arquivo == NULL || temp == NULL)
  {
    printf("Erro ao abrir o arquivo\n");
    if (arquivo)
      fclose(arquivo);
    if (temp)
      fclose(temp);
    return;
  }

  while (fscanf(arquivo, " [Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %10[^;]; [DataDevolucao] %10[^;]; [Status] %10[^\n]",
                &emprestimo.codigoDoEmprestimo,
                &emprestimo.matriculaDoUsuario,
                &emprestimo.codigoDoLivro,
                emprestimo.dataDoEmprestimo,
                emprestimo.dataDeDevolucao,
                emprestimo.status) == 6)
  {

    if (emprestimo.codigoDoEmprestimo == codigoEmprestimo)
    {
      strcpy(emprestimo.status, novoStatus);
      strcpy(emprestimo.dataDeDevolucao, DiaMesAno());
    }

    fprintf(temp, " [Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %s; [DataDevolucao] %s; [Status] %s\n",
            emprestimo.codigoDoEmprestimo,
            emprestimo.matriculaDoUsuario,
            emprestimo.codigoDoLivro,
            emprestimo.dataDoEmprestimo,
            emprestimo.dataDeDevolucao,
            emprestimo.status);
  }

  fclose(arquivo);
  fclose(temp);

  rename("emprestimos.txt", "emprestimos_backup.txt");

  if (rename("temp.txt", "emprestimos.txt") == 0)
  {
    remove("emprestimos_backup.txt");
  }
  else
  {
    printf("Erro ao atualizar emprestimo! Restaurando backup...\n");
    rename("emprestimos_backup.txt", "emprestimos.txt");
  }
}

// Registra um novo empréstimo no arquivo emprestimos.txt
void salvarEmprestimo(int codigoDoLivro, int matriculaUsuario)
{
  FILE *arquivo;
  struct SistemaDeEmprestimo emprestimo, temp;
  int maiorCodigo = 999;

  // Busca o maior código existente no arquivo
  arquivo = fopen("emprestimos.txt", "r");
  if (arquivo != NULL)
  {
    while (fscanf(arquivo, " [Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %10[^;]; [DataDevolucao] %10[^;]; [Status] %10[^\n]",
                  &temp.codigoDoEmprestimo,
                  &temp.matriculaDoUsuario,
                  &temp.codigoDoLivro,
                  temp.dataDoEmprestimo,
                  temp.dataDeDevolucao,
                  temp.status) == 6)
    {
      if (temp.codigoDoEmprestimo > maiorCodigo)
      {
        maiorCodigo = temp.codigoDoEmprestimo;
      }
    }
    fclose(arquivo);
  }

  emprestimo.codigoDoEmprestimo = maiorCodigo + 1;
  emprestimo.matriculaDoUsuario = matriculaUsuario;
  emprestimo.codigoDoLivro = codigoDoLivro;

  // Pega data atual
  strcpy(emprestimo.dataDoEmprestimo, DiaMesAno());

  // CALCULA data de devolução (data atual + 7 dias)
  strcpy(emprestimo.dataDeDevolucao, adicionarDias(emprestimo.dataDoEmprestimo, 7));

  strcpy(emprestimo.status, "ATIVO");

  arquivo = fopen("emprestimos.txt", "a");
  if (arquivo == NULL)
  {
    printf("Erro ao abrir o arquivo\n");
    return;
  }

  fprintf(arquivo, "[Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %s; [DataDevolucao] %s; [Status] %s\n",
          emprestimo.codigoDoEmprestimo,
          emprestimo.matriculaDoUsuario,
          emprestimo.codigoDoLivro,
          emprestimo.dataDoEmprestimo,
          emprestimo.dataDeDevolucao,
          emprestimo.status);

  fclose(arquivo);

  emprestimos[totalEmprestimos] = emprestimo;
  totalEmprestimos++;

  printf("\n EMPRESTIMO REALIZADO COM SUCESSO!\n");
  printf("[Codigo Emprestimo]  %d\n", emprestimo.codigoDoEmprestimo);
  printf("[Data Devolucao].....  %s\n", emprestimo.dataDeDevolucao);
}

// Atualiza a quantidade de exemplares disponíveis e o status do livro (EMPRESTAR ou DEVOLVER)
void atualizarStatusDoLivro(int codigoLivro, char *acao)
{
  FILE *arquivo, *temp;
  struct CadastroDeLivro livro;

  arquivo = fopen("livros.txt", "r");
  temp = fopen("temp.txt", "w");

  if (arquivo == NULL || temp == NULL)
  {
    printf("Erro ao abrir o arquivo\n");
    if (arquivo)
      fclose(arquivo);
    if (temp)
      fclose(temp);
    return;
  }

  while (fscanf(arquivo, " [Codigo] %d; [Titulo] %99[^;]; [Autor] %79[^;]; [Editora] %59[^;]; [AnoPublicacao] %d; [Exemplares] %d; [Status] %10[^\n]",
                &livro.codigo,
                livro.titulo,
                livro.autor,
                livro.editora,
                &livro.anoDePublicacao,
                &livro.numeroDeExemplaresDisponivel,
                livro.status) == 7)
  {

    if (livro.codigo == codigoLivro)
    {

      // AÇÃO: EMPRESTAR
      if (strcmp(acao, "EMPRESTAR") == 0)
      {

        if (livro.numeroDeExemplaresDisponivel > 0)
        {
          livro.numeroDeExemplaresDisponivel--;
        }
      }
      // AÇÃO: DEVOLVER
      else if (strcmp(acao, "DEVOLVER") == 0)
      {
        livro.numeroDeExemplaresDisponivel++;
      }

      if (livro.numeroDeExemplaresDisponivel == 0)
      {
        strcpy(livro.status, "INDISPONIVEL");
      }
      else
      {
        strcpy(livro.status, "DISPONIVEL");
      }
    }

    fprintf(temp, "[Codigo] %d; [Titulo] %s; [Autor] %s; [Editora] %s; [AnoPublicacao] %d; [Exemplares] %d; [Status] %s\n",
            livro.codigo,
            livro.titulo,
            livro.autor,
            livro.editora,
            livro.anoDePublicacao,
            livro.numeroDeExemplaresDisponivel,
            livro.status);
  }

  fclose(arquivo);
  fclose(temp);

  rename("livros.txt", "livros_backup.txt");

  if (rename("temp.txt", "livros.txt") == 0)
  {
    remove("livros_backup.txt");
    printf("Livro atualizado com sucesso!\n");
  }

  else
  {
    printf("Erro ao atualizar o arquivo! Restaurando backup...\n");
    rename("livros_backup.txt", "livros.txt");
  }
}

char *DiaMesAno()
{

  time_t t = time(NULL);
  struct tm *tm = localtime(&t);

  static char dataFormatada[40];
  sprintf(dataFormatada, "%02d/%02d/%d",
          tm->tm_mday,
          tm->tm_mon + 1,
          tm->tm_year + 1900);

  return dataFormatada;
}

// Cadastra novos livros no sistema, validando duplicatas e salvando em livros.txt
void cadastrarLivro()
{
  FILE *arquivo;
  struct CadastroDeLivro livro;
  int qtdLivros = 0;
  int livrosCadastrados = 0; // ← Contador real de livros cadastrados

  printf("\n+==========================================+\n");
  printf("|       CADASTRO DE LIVROS                 |\n");
  printf("+==========================================+\n");
  printf("Quantos livros deseja cadastrar? ");
  scanf("%d", &qtdLivros);
  limparBuffer();

  arquivo = fopen("livros.txt", "a");
  if (arquivo == NULL)
  {
    printf("[ERRO] Erro ao abrir o arquivo\n");
    return;
  }

  int i = 0;
  while (i < qtdLivros) // ← Mudou de for para while
  {
    printf("\n--- Livro %d/%d ---\n", i + 1, qtdLivros);

    // ✅ VALIDA CÓDIGO
    do
    {
      printf("Digite o codigo do livro: ");
      scanf("%d", &livro.codigo);
      limparBuffer();

      if (codigoLivroExiste(livro.codigo))
      {
        printf("[AVISO] Codigo %d ja existe! Digite outro codigo.\n", livro.codigo);
      }
      // ✅ Verifica também nos livros da SESSÃO ATUAL
      else
      {
        int duplicadoNaSessao = 0;
        for (int j = 0; j < livrosCadastrados; j++)
        {
          if (arrayLivros[j].codigo == livro.codigo)
          {
            printf("[AVISO] Codigo %d ja foi usado nesta sessao! Digite outro codigo.\n", livro.codigo);
            duplicadoNaSessao = 1;
            break;
          }
        }
        if (!duplicadoNaSessao)
        {
          break; // Código válido!
        }
      }
    } while (1);

    //  VALIDA TÍTULO
    do
    {
      printf("Digite o titulo do livro: ");
      scanf("%99[^\n]", livro.titulo);
      limparBuffer();

      if (tituloLivroExiste(livro.titulo))
      {
        printf("[AVISO] Livro '%s' ja esta cadastrado! Digite outro titulo.\n", livro.titulo);
      }
      //  Verifica também nos livros da SESSÃO ATUAL
      else
      {
        int duplicadoNaSessao = 0;
        for (int j = 0; j < livrosCadastrados; j++)
        {
          if (strcmp(arrayLivros[j].titulo, livro.titulo) == 0)
          {
            printf("[AVISO] Titulo '%s' ja foi usado nesta sessao! Digite outro titulo.\n", livro.titulo);
            duplicadoNaSessao = 1;
            break;
          }
        }
        if (!duplicadoNaSessao)
        {
          break; // Título válido!
        }
      }
    } while (1);

    //  LEITURA DO AUTOR
    printf("Digite o autor do livro: ");
    scanf("%79[^\n]", livro.autor);
    limparBuffer();

    //  VALIDA TÍTULO + AUTOR
    if (livroCompletoExiste(livro.titulo, livro.autor))
    {
      printf("[AVISO] Livro '%s' de '%s' ja esta cadastrado!\n", livro.titulo, livro.autor);
      printf("Deseja cadastrar mesmo assim? (1-Sim / 0-Nao): ");
      int confirma;
      scanf("%d", &confirma);
      limparBuffer();

      if (confirma == 0)
      {
        printf("[CANCELADO] Cadastro do livro %d cancelado.\n", i + 1);
        continue; // ← Volta ao início do while SEM incrementar i
      }
    }

    printf("Digite a editora do livro: ");
    scanf("%59[^\n]", livro.editora);
    limparBuffer();

    printf("Digite o ano de publicacao do livro: ");
    scanf("%d", &livro.anoDePublicacao);
    limparBuffer();

    printf("Digite o numero de exemplares disponiveis: ");
    scanf("%d", &livro.numeroDeExemplaresDisponivel);
    limparBuffer();

    strcpy(livro.status, "DISPONIVEL");

    //  Salva no array da sessão
    arrayLivros[livrosCadastrados] = livro;
    livrosCadastrados++; // ← Incrementa só quando REALMENTE cadastra
    totalLivros++;

    //  Salva no arquivo
    fprintf(arquivo, "[Codigo] %d; [Titulo] %s; [Autor] %s; [Editora] %s; [AnoPublicacao] %d; [Exemplares] %d; [Status] %s\n",
            livro.codigo,
            livro.titulo,
            livro.autor,
            livro.editora,
            livro.anoDePublicacao,
            livro.numeroDeExemplaresDisponivel,
            livro.status);

    printf("\n+=======================================+\n");
    printf("| LIVRO CADASTRADO COM SUCESSO!         |\n");
    printf("+=======================================+\n");
    i++; // ← Incrementa contador do loop
  }

  fclose(arquivo);
  printf("\n+==========================================+\n");
  printf("| TOTAL: %d livro(s) cadastrado(s)         |\n", livrosCadastrados);
  printf("+==========================================+\n");
}

// Verifica se já existe um livro com o código informado
bool codigoLivroExiste(int codigo)
{
  FILE *arquivo;
  struct CadastroDeLivro livro;

  arquivo = fopen("livros.txt", "r");
  if (arquivo == NULL)
  {
    return false; // Arquivo não existe, código não duplicado
  }

  while (fscanf(arquivo, " [Codigo] %d; [Titulo] %99[^;]; [Autor] %79[^;]; [Editora] %59[^;]; [AnoPublicacao] %d; [Exemplares] %d; [Status] %10[^\n]",
                &livro.codigo,
                livro.titulo,
                livro.autor,
                livro.editora,
                &livro.anoDePublicacao,
                &livro.numeroDeExemplaresDisponivel,
                livro.status) == 7)
  {

    if (livro.codigo == codigo)
    {
      fclose(arquivo);
      return true; // Código já existe
    }
  }

  fclose(arquivo);
  return false;
}
// Verifica se já existe um livro com o título informado
bool tituloLivroExiste(char *titulo)
{
  FILE *arquivo;
  struct CadastroDeLivro livro;

  arquivo = fopen("livros.txt", "r");
  if (arquivo == NULL)
  {
    return false;
  }

  while (fscanf(arquivo, " [Codigo] %d; [Titulo] %99[^;]; [Autor] %79[^;]; [Editora] %59[^;]; [AnoPublicacao] %d; [Exemplares] %d; [Status] %10[^\n]",
                &livro.codigo,
                livro.titulo,
                livro.autor,
                livro.editora,
                &livro.anoDePublicacao,
                &livro.numeroDeExemplaresDisponivel,
                livro.status) == 7)
  {

    if (strcmp(livro.titulo, titulo) == 0)
    {
      fclose(arquivo);
      return true; // Título já existe
    }
  }

  fclose(arquivo);
  return false;
}
// Verifica se já existe um livro com o mesmo título E autor
bool livroCompletoExiste(char *titulo, char *autor)
{
  FILE *arquivo;
  struct CadastroDeLivro livro;

  arquivo = fopen("livros.txt", "r");
  if (arquivo == NULL)
  {
    return false;
  }

  while (fscanf(arquivo, " [Codigo] %d; [Titulo] %99[^;]; [Autor] %79[^;]; [Editora] %59[^;]; [AnoPublicacao] %d; [Exemplares] %d; [Status] %10[^\n]",
                &livro.codigo,
                livro.titulo,
                livro.autor,
                livro.editora,
                &livro.anoDePublicacao,
                &livro.numeroDeExemplaresDisponivel,
                livro.status) == 7)
  {

    if (strcmp(livro.titulo, titulo) == 0 && strcmp(livro.autor, autor) == 0)
    {
      fclose(arquivo);
      return true; // Livro já existe (mesmo título + autor)
    }
  }

  fclose(arquivo);
  return false;
}

// Cadastra novos usuários no sistema e salva em usuarios.txt
void cadastrarUsuario()
{

  FILE *arquivo;
  struct CadastroDeUsuario usuario;
  int qtdUsuarios = 0;

  printf("\n Bem vindo ao cadastro de usuarios, \n");
  printf("quantos usuarios deseja cadastrar? ");
  scanf("%d", &qtdUsuarios);
  limparBuffer();

  arquivo = fopen("usuarios.txt", "a");
  if (arquivo == NULL)
  {
    printf("Erro ao abrir o arquivo\n");
    return;
  }

  for (int i = 0; i < qtdUsuarios; i++)
  {
    printf("\n+=======================================+\n");
    printf("|       USUARIO #%-2d                     |\n", i + 1);
    printf("+=======================================+\n");

    usuario.matricula = 1000 + totalUsuarios;
    printf("Matricula gerada: %d\n", usuario.matricula);

    printf("digite o nome completo: ");
    scanf("%99[^\n]", usuario.nomeCompleto);
    limparBuffer();

    printf("digite o curso: ");
    scanf("%49[^\n]", usuario.curso);
    limparBuffer();

    printf("Digite o telefone: ");
    scanf("%14[^\n]", usuario.telefone);
    limparBuffer();

    strcpy(usuario.dataDeCadastro, DiaMesAno());

    arrayUsuarios[totalUsuarios] = usuario;
    totalUsuarios++;

    fprintf(arquivo, "[Matricula] %d; [Nome] %s; [Curso] %s; [Telefone] %s; [DataCadastro] %s\n",
            usuario.matricula,
            usuario.nomeCompleto,
            usuario.curso,
            usuario.telefone,
            usuario.dataDeCadastro);
    printf("\n Usuario cadastrado com sucesso\n");
  }
  fclose(arquivo);
}

// Inicia o processo de empréstimo: busca livro por código e chama processarEmprestimo
void realizarEmprestimo(void)
{

  FILE *arquivo;
  struct CadastroDeLivro livro = {0};
  int opcao;
  int codigoDeBusca;
  char busca[100];
  int matricula;

  arquivo = fopen("livros.txt", "r");
  if (arquivo == NULL)
  {
    printf("Ainda nao foi cadastrado nenhum livro\n");
    menuPrincipal();
    return;
  }
  fclose(arquivo);

  printf("\n+==========================================+\n");
  printf("|  SISTEMA DE EMPRESTIMO DE LIVROS         |\n");
  printf("+==========================================+\n");
  printf("Realize a busca para emprestimo por autor, titulo ou codigo\n");
  printf("1 - Buscar por Autor\n");
  printf("2 - Buscar por Titulo\n");
  printf("3 - Buscar por Codigo\n");
  printf("4 - Listar livros disponiveis\n");
  printf("5 - Voltar ao menu principal\n");
  printf("Opcao: ");
  scanf("%d", &opcao);
  limparBuffer();

  switch (opcao)
  {
  case 1:
    printf("Digite o autor: ");
    scanf("%79[^\n]", busca);
    limparBuffer();

    livro = pesquisarLivrosPorAutor(busca);
    processarEmprestimo(livro);
    break;

  case 2:
    printf("Digite o titulo: ");
    scanf("%99[^\n]", busca);
    limparBuffer();
    livro = pesquisarLivroPorTitulo(busca);
    processarEmprestimo(livro);
    break;

  case 3:
    printf("Digite o codigo do livro: ");
    scanf("%d", &codigoDeBusca);
    limparBuffer();
    livro = pesquisarLivroPorCodigo(codigoDeBusca);
    processarEmprestimo(livro);
    break;

  case 4:
    listarLivrosDisponiveis();
    break;

  case 5:
    menuPrincipal();
    break;

  default:
    printf("Opcao invalida\n");
    break;
  }
}

// Valida disponibilidade do livro, solicita matrícula do usuário e registra o empréstimo
void processarEmprestimo(struct CadastroDeLivro livro)
{
  int matricula;

  if (livro.codigo == 0)
  {
    printf("\nLivro nao encontrado\n");
    return;
  }

  printf("\n LIVRO ENCONTRADO\n");
  printf("[Codigo]...........  %d\n", livro.codigo);
  printf("[Titulo]...........  %s\n", livro.titulo);
  printf("[Autor]............  %s\n", livro.autor);
  printf("[Ano Publicacao]...  %d\n", livro.anoDePublicacao);
  printf("[Exemplares].......  %d\n", livro.numeroDeExemplaresDisponivel);

  if (livro.numeroDeExemplaresDisponivel == 0)
  {
    printf("\nLivro indisponivel\n");
    return;
  }

  printf("Digite a matricula do aluno: ");
  scanf("%d", &matricula);
  limparBuffer();

  if (validarUsuarioPorMatricula(matricula))
  {
    salvarEmprestimo(livro.codigo, matricula);
    atualizarStatusDoLivro(livro.codigo, "EMPRESTAR");
    printf("\n Livro emprestado com sucesso\n");
  }
  else
  {
    printf("\nMatricula nao encontrada\n");
  }
}

// Processa a devolução de um livro pelo código de empréstimo
void realizarDevolucao(void)
{
  FILE *arquivo;
  struct SistemaDeEmprestimo emprestimo;
  int codigoEmprestimo;
  int encontrado = 0;
  char confirmacao[10];

  printf("\n+==========================================+\n");
  printf("|      SISTEMA DE DEVOLUCAO                |\n");
  printf("+==========================================+\n");
  printf("Digite o codigo do emprestimo: ");
  scanf("%d", &codigoEmprestimo);
  limparBuffer();

  arquivo = fopen("emprestimos.txt", "r");
  if (arquivo == NULL)
  {
    printf("[ERRO] Nenhum emprestimo registrado\n");
    return;
  }

  while (fscanf(arquivo, " [Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %10[^;]; [DataDevolucao] %10[^;]; [Status] %10[^\n]",
                &emprestimo.codigoDoEmprestimo,
                &emprestimo.matriculaDoUsuario,
                &emprestimo.codigoDoLivro,
                emprestimo.dataDoEmprestimo,
                emprestimo.dataDeDevolucao,
                emprestimo.status) == 6)
  {

    if (emprestimo.codigoDoEmprestimo == codigoEmprestimo)
    {
      encontrado = 1;
      break;
    }
  }
  fclose(arquivo);

  if (!encontrado)
  {
    printf("[ERRO] Emprestimo nao encontrado\n");
    return;
  }

  if (strcmp(emprestimo.status, "DEVOLVIDO") == 0)
  {
    printf("[AVISO] Este emprestimo ja foi devolvido\n");
    return;
  }

  struct CadastroDeLivro livro = pesquisarLivroPorCodigo(emprestimo.codigoDoLivro);

  printf("\n INFORMACOES DO EMPRESTIMO\n");
  printf("[Codigo Emprestimo]  %d\n", emprestimo.codigoDoEmprestimo);
  printf("[Livro]..............  %s\n", livro.titulo);
  printf("[Data Emprestimo]....  %s\n", emprestimo.dataDoEmprestimo);
  printf("[Data Devolucao].....  %s\n", emprestimo.dataDeDevolucao);
  printf("[Matricula Usuario]..  %d\n", emprestimo.matriculaDoUsuario);

  int diasAtraso = calcularDiasAtraso(emprestimo.dataDeDevolucao);
  if (diasAtraso > 0)
  {
    printf("\n[ATENCAO] Emprestimo com %d dia(s) de atraso!\n", diasAtraso);
  }
  else if (diasAtraso == 0)
  {
    printf("\n[AVISO] Ultimo dia para devolucao!\n");
  }
  else
  {
    printf("\n[OK] Devolucao dentro do prazo\n");
  }

  do
  {
    printf("\n Confirma a devolução ? (sim / nao): ");
    scanf("%9[^\n]", confirmacao);
    limparBuffer();

    for (int i = 0; confirmacao[i]; i++)
    {
      confirmacao[i] = tolower(confirmacao[i]);
    }

    if (strcmp(confirmacao, "sim") == 0)
    {
      atualizarStatusDoLivro(livro.codigo, "DEVOLVER");
      atualizarStatusDoEmprestimo(codigoEmprestimo, "DEVOLVIDO");
      printf("\n Livro devolvido com sucesso\n");
    }
    else if (strcmp(confirmacao, "nao") == 0)
    {
      printf("\n Devolucao cancelada\n");
    }

    else
    {
      printf("\n Opcao invalida\n");
    }

  } while (strcmp(confirmacao, "sim") != 0 && strcmp(confirmacao, "nao") != 0);
}

// Busca e exibe os dados de um usuário pela matrícula
bool pesquisarUsuario(int matricula)
{
  struct CadastroDeUsuario usuario = {0};
  FILE *arquivo;
  arquivo = fopen("usuarios.txt", "r");
  if (arquivo == NULL)
  {

    printf("Erro ao abrir o arquivo\n");
    return false;
  }
  while (fscanf(arquivo, " [Matricula] %d; [Nome] %99[^;]; [Curso] %49[^;]; [Telefone] %14[^;]; [DataCadastro] %10[^\n]",
                &usuario.matricula,
                usuario.nomeCompleto,
                usuario.curso,
                usuario.telefone,
                usuario.dataDeCadastro) == 5)
  {

    if (usuario.matricula == matricula)
    {

      printf("\n INFORMACOES DO USUARIO\n\n");
      printf("[Matricula]........  %d\n", usuario.matricula);
      printf("[Nome].............  %s\n", usuario.nomeCompleto);
      printf("[Curso]............  %s\n", usuario.curso);
      printf("[Telefone].........  %s\n", usuario.telefone);
      printf("[Data Cadastro]....  %s\n", usuario.dataDeCadastro);
      fclose(arquivo);
      return true;
    }
  }
  fclose(arquivo);
  printf("Nao foi possivel encontrar o usuario com a matricula %d\n", matricula);
  return false;
}

// Lista todos os empréstimos com status ATIVO
void listarEmprestimosAtivos(void)
{
  FILE *arquivo;
  struct SistemaDeEmprestimo emprestimo;
  int contador = 0;

  arquivo = fopen("emprestimos.txt", "r");
  if (arquivo == NULL)
  {
    printf("\n[AVISO] Nenhum emprestimo registrado no sistema\n");
    return;
  }

  printf("\n+====================================================+\n");
  printf("|         EMPRESTIMOS ATIVOS                         |\n");
  printf("+====================================================+\n");
  while (fscanf(arquivo, " [Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %10[^;]; [DataDevolucao] %10[^;]; [Status] %10[^\n]",
                &emprestimo.codigoDoEmprestimo,
                &emprestimo.matriculaDoUsuario,
                &emprestimo.codigoDoLivro,
                emprestimo.dataDoEmprestimo,
                emprestimo.dataDeDevolucao,
                emprestimo.status) == 6)
  {
    if (strcmp(emprestimo.status, "ATIVO") == 0)
    {
      contador++;

      struct CadastroDeLivro livro = pesquisarLivroPorCodigo(emprestimo.codigoDoLivro);

      printf("\n#%d\n", contador);
      printf("[Cod. Emprestimo].  %d\n", emprestimo.codigoDoEmprestimo);
      printf("[Livro]............  [%d] %s\n", livro.codigo, livro.titulo);
      printf("[Matricula]........  %d\n", emprestimo.matriculaDoUsuario);
      printf("[Data Emprestimo]..  %s\n", emprestimo.dataDoEmprestimo);
      printf("[Prev. Devolucao]..  %s\n\n", emprestimo.dataDeDevolucao);
    }
  }

  fclose(arquivo);

  if (contador == 0)
  {
    printf("\nNenhum emprestimo ativo no momento\n");
  }
  else
  {
    printf("\nTotal de emprestimos ativos: %d\n", contador);
  }
}

// Lista todos os livros disponíveis para empréstimo
void listarLivrosDisponiveis(void)
{
  int contador = 0;
  FILE *arquivo;
  struct CadastroDeLivro livro = {0};
  arquivo = fopen("livros.txt", "r");
  if (arquivo == NULL)
  {
    printf("Erro ao encontra o arquivo\n");
    return;
  }
  printf("\n+==================================================+\n");
  printf("|        LIVROS DISPONIVEIS                        |\n");
  printf("+==================================================+\n");

  while (fscanf(arquivo, " [Codigo] %d; [Titulo] %99[^;]; [Autor] %79[^;]; [Editora] %59[^;]; [AnoPublicacao] %d; [Exemplares] %d; [Status] %10[^\n]",
                &livro.codigo,
                livro.titulo,
                livro.autor,
                livro.editora,
                &livro.anoDePublicacao,
                &livro.numeroDeExemplaresDisponivel,
                livro.status) == 7)
  {
    if (strcmp(livro.status, "DISPONIVEL") == 0)
    {
      contador++;
      printf("\n %d. [Cod: %d] %s\n", contador, livro.codigo, livro.titulo);
      printf("    - Autor: %s\n", livro.autor);
      printf("    - Exemplares: %d disponiveis\n", livro.numeroDeExemplaresDisponivel);
    }
  }

  if (contador == 0)
  {
    printf("Nenhum livro disponivel para emprestimo\n");
  }
  fclose(arquivo);
}

// Exibe estatísticas dos livros mais emprestados
void maisEmprestados(void)
{
  FILE *arquivo;
  struct SistemaDeEmprestimo emprestimo;
  int contadores[MAX_LIVROS] = {0};
  int codigos[MAX_LIVROS] = {0};
  int totalLivros = 0;

  arquivo = fopen("emprestimos.txt", "r");
  if (arquivo == NULL)
  {
    printf("Nenhum emprestimo registrado\n");
    return;
  }

  while (fscanf(arquivo, " [Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %10[^;]; [DataDevolucao] %10[^;]; [Status] %10[^\n]",
                &emprestimo.codigoDoEmprestimo,
                &emprestimo.matriculaDoUsuario,
                &emprestimo.codigoDoLivro,
                emprestimo.dataDoEmprestimo,
                emprestimo.dataDeDevolucao,
                emprestimo.status) == 6)
  {

    int encontrado = 0;
    for (int i = 0; i < totalLivros; i++)
    {
      if (codigos[i] == emprestimo.codigoDoLivro)
      {
        contadores[i]++;
        encontrado = 1;
        break;
      }
    }

    if (!encontrado)
    {
      codigos[totalLivros] = emprestimo.codigoDoLivro;
      contadores[totalLivros] = 1;
      totalLivros++;
    }
  }

  fclose(arquivo);

  for (int i = 0; i < totalLivros - 1; i++)
  {
    for (int j = 0; j < totalLivros - i - 1; j++)
    {
      if (contadores[j] < contadores[j + 1])
      {
        int tempCount = contadores[j];
        contadores[j] = contadores[j + 1];
        contadores[j + 1] = tempCount;

        int tempCod = codigos[j];
        codigos[j] = codigos[j + 1];
        codigos[j + 1] = tempCod;
      }
    }
  }

  printf("\n+==================================================+\n");
  printf("|         LIVROS MAIS EMPRESTADOS                  |\n");
  printf("+==================================================+\n");

  for (int i = 0; i < totalLivros; i++)
  {
    struct CadastroDeLivro livro = pesquisarLivroPorCodigo(codigos[i]);
    printf("\n %d. [Cod: %d] %s\n", i + 1, codigos[i], livro.titulo);
    printf("    - Autor: %s\n", livro.autor);
    printf("    - Total de emprestimos: %d\n", contadores[i]);
  }
}

// Renova um empréstimo ativo, estendendo o prazo por mais 7 dias
bool renovacaoDeEmprestimo(int codigoDoEmprestimo)
{
  FILE *arquivo, *temp;
  struct SistemaDeEmprestimo emprestimo;
  int encontrado = 0;

  arquivo = fopen("emprestimos.txt", "r");
  if (arquivo == NULL)
  {
    printf("[ERRO] Nenhum emprestimo registrado\n");
    return false;
  }

  while (fscanf(arquivo, " [Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %10[^;]; [DataDevolucao] %10[^;]; [Status] %10[^\n]",
                &emprestimo.codigoDoEmprestimo,
                &emprestimo.matriculaDoUsuario,
                &emprestimo.codigoDoLivro,
                emprestimo.dataDoEmprestimo,
                emprestimo.dataDeDevolucao,
                emprestimo.status) == 6)
  {

    if (emprestimo.codigoDoEmprestimo == codigoDoEmprestimo)
    {
      encontrado = 1;
      break;
    }
  }
  fclose(arquivo);

  if (!encontrado)
  {
    printf("[ERRO] Emprestimo com o codigo %d nao encontrado\n", codigoDoEmprestimo);
    return false;
  }

  if (strcmp(emprestimo.status, "DEVOLVIDO") == 0)
  {
    printf("[AVISO] Este livro ja foi devolvido.\n");
    return false;
  }

  int diasAtraso = calcularDiasAtraso(emprestimo.dataDeDevolucao);
  if (diasAtraso > 0)
  {
    printf("[AVISO] Emprestimo esta com %d dia(s) de atraso!\n", diasAtraso);
    printf("Por favor, realize a devolucao e faça um novo emprestimo\n");
    return false;
  }

  struct CadastroDeLivro livro = pesquisarLivroPorCodigo(emprestimo.codigoDoLivro);

  printf("\n RENOVACAO DE EMPRESTIMO\n\n");
  printf("[Codigo].............  %d\n", emprestimo.codigoDoEmprestimo);
  printf("[Livro]..............  %s\n", livro.titulo);
  printf("[Matricula]..........  %d\n", emprestimo.matriculaDoUsuario);
  printf("[Data Emprestimo]....  %s\n", emprestimo.dataDoEmprestimo);
  printf("[Data Devolucao].....  %s\n", emprestimo.dataDeDevolucao);

  char *novaDataDevolucao = adicionarDias(emprestimo.dataDeDevolucao, 7);
  printf("\n NOVA DATA: %s\n", novaDataDevolucao);

  char confirmacao[10];
  do
  {
    printf("Confirma a renovacao? (sim / nao): ");
    scanf("%s", confirmacao);
    limparBuffer();
    for (int i = 0; confirmacao[i]; i++)
    {
      confirmacao[i] = tolower(confirmacao[i]);
    }

    if (strcmp(confirmacao, "nao") == 0)
    {
      printf("\n[CANCELADO] Renovacao cancelada\n");
      return false;
    }

    if (strcmp(confirmacao, "sim") != 0 && strcmp(confirmacao, "nao") != 0)
    {
      printf("\n[ERRO] Opcao invalida\n");
    }

  } while (strcmp(confirmacao, "sim") != 0);

  arquivo = fopen("emprestimos.txt", "r");
  temp = fopen("temp.txt", "w");

  if (arquivo == NULL || temp == NULL)
  {
    printf("[ERRO] Erro ao abrir o arquivo\n");
    if (arquivo)
      fclose(arquivo);
    if (temp)
      fclose(temp);
    return false;
  }
  while (fscanf(arquivo, " [Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %10[^;]; [DataDevolucao] %10[^;]; [Status] %10[^\n]",
                &emprestimo.codigoDoEmprestimo,
                &emprestimo.matriculaDoUsuario,
                &emprestimo.codigoDoLivro,
                emprestimo.dataDoEmprestimo,
                emprestimo.dataDeDevolucao,
                emprestimo.status) == 6)
  {

    if (emprestimo.codigoDoEmprestimo == codigoDoEmprestimo)
    {
      strcpy(emprestimo.dataDeDevolucao, novaDataDevolucao);
    }

    fprintf(temp, "[Cod.Emprestimo] %d; [Matricula] %d; [Cod.Livro] %d; [DataEmprestimo] %s; [DataDevolucao] %s; [Status] %s\n",
            emprestimo.codigoDoEmprestimo,
            emprestimo.matriculaDoUsuario,
            emprestimo.codigoDoLivro,
            emprestimo.dataDoEmprestimo,
            emprestimo.dataDeDevolucao,
            emprestimo.status);
  }

  fclose(arquivo);
  fclose(temp);

  rename("emprestimos.txt", "emprestimos_backup.txt");
  if (rename("temp.txt", "emprestimos.txt") == 0)
  {
    remove("emprestimos_backup.txt");
    return true;
  }
  else
  {
    printf("[ERRO] Erro ao atualizar o arquivo! Restaurando backup...\n");
    rename("emprestimos_backup.txt", "emprestimos.txt");
    return false;
  }
}

// Exibe o menu principal e processa as opções do usuário
void menuPrincipal(void)
{

  int opcao;

  do
  {
    printf("\n");
    printf("+================================================+\n");
    printf("|        SISTEMA DE BIBLIOTECA                   |\n");
    printf("+================================================+\n");
    printf("|  1  -> Cadastrar Livro                         |\n");
    printf("|  2  -> Cadastrar Usuario                       |\n");
    printf("|  3  -> Realizar Emprestimo                     |\n");
    printf("|  4  -> Realizar Devolucao                      |\n");
    printf("|  5  -> Listar Livros Disponiveis               |\n");
    printf("|  6  -> Listar Emprestimos Ativos               |\n");
    printf("|  7  -> Livros Mais Emprestados                 |\n");
    printf("|  8  -> Renovar Emprestimo                      |\n");
    printf("|  9  -> Pesquisar Livro por Codigo              |\n");
    printf("|  10 -> Pesquisar Livro por Titulo              |\n");
    printf("|  11 -> Pesquisar Livro por Autor               |\n");
    printf("|  12 -> Pesquisar Usuario por Matricula         |\n");
    printf("|  0  -> Sair                                    |\n");
    printf("+================================================+\n");
    printf("\nEscolha uma opcao: ");
    scanf("%d", &opcao);
    limparBuffer();

    switch (opcao)
    {
    case 1:
      cadastrarLivro();
      break;

    case 2:
      cadastrarUsuario();
      break;

    case 3:
      realizarEmprestimo();
      break;

    case 4:
      realizarDevolucao();
      break;

    case 5:
      listarLivrosDisponiveis();
      break;

    case 6:
      listarEmprestimosAtivos();
      break;

    case 7:
      maisEmprestados();
      break;

    case 8:
    {
      int codigo;
      printf("\nDigite o codigo do emprestimo: ");
      scanf("%d", &codigo);
      limparBuffer();

      if (renovacaoDeEmprestimo(codigo))
      {
        printf("\n[SUCESSO] Emprestimo renovado com sucesso!\n");
      }
      else
      {
        printf("\n[ERRO] Nao foi possivel renovar o emprestimo\n");
      }
      break;
    }

    case 9:
    {
      int codigo;
      printf("\nDigite o codigo do livro: ");
      scanf("%d", &codigo);
      limparBuffer();

      struct CadastroDeLivro livro = pesquisarLivroPorCodigo(codigo);
      if (livro.codigo != 0)
      {
        printf("\n=== Livro Encontrado ===\n");
        printf("Codigo: %d\n", livro.codigo);
        printf("Titulo: %s\n", livro.titulo);
        printf("Autor: %s\n", livro.autor);
        printf("Editora: %s\n", livro.editora);
        printf("Ano: %d\n", livro.anoDePublicacao);
        printf("Exemplares: %d\n", livro.numeroDeExemplaresDisponivel);
        printf("Status: %s\n", livro.status);
      }
      break;
    }

    case 10:
    {
      char titulo[100];
      printf("\nDigite o titulo do livro: ");
      scanf("%99[^\n]", titulo);
      limparBuffer();

      struct CadastroDeLivro livro = pesquisarLivroPorTitulo(titulo);
      if (livro.codigo != 0)
      {
        printf("\n=== Livro Encontrado ===\n");
        printf("Codigo: %d\n", livro.codigo);
        printf("Titulo: %s\n", livro.titulo);
        printf("Autor: %s\n", livro.autor);
        printf("Editora: %s\n", livro.editora);
        printf("Ano: %d\n", livro.anoDePublicacao);
        printf("Exemplares: %d\n", livro.numeroDeExemplaresDisponivel);
        printf("Status: %s\n", livro.status);
      }
      break;
    }

    case 11:
    {
      char autor[80];
      printf("\nDigite o autor do livro: ");
      scanf("%79[^\n]", autor);
      limparBuffer();

      struct CadastroDeLivro livro = pesquisarLivrosPorAutor(autor);
      if (livro.codigo != 0)
      {
        printf("\n=== Livro Encontrado ===\n");
        printf("Codigo: %d\n", livro.codigo);
        printf("Titulo: %s\n", livro.titulo);
        printf("Autor: %s\n", livro.autor);
        printf("Editora: %s\n", livro.editora);
        printf("Ano: %d\n", livro.anoDePublicacao);
        printf("Exemplares: %d\n", livro.numeroDeExemplaresDisponivel);
        printf("Status: %s\n", livro.status);
      }
      break;
    }

    case 12:
    {
      int matricula;
      printf("\nDigite a matricula do usuario: ");
      scanf("%d", &matricula);
      limparBuffer();

      if (!pesquisarUsuario(matricula))
      {
        printf("\n[ERRO] Usuario nao encontrado\n");
      }
      break;
    }

    case 0:
      printf("\n==========================================\n");
      printf("  Obrigado por usar o sistema!\n");
      printf("  Ate logo!\n");
      printf("==========================================\n");
      break;

    default:
      printf("\n[ERRO] Opcao invalida! Tente novamente.\n");
      break;
    }

    if (opcao != 0)
    {
      printf("\nPressione ENTER para voltar ao menu principal...");
      getchar();
    }
  } while (opcao != 0);
}

// Limpa o buffer de entrada do teclado
void limparBuffer()
{
  int c;
  while ((c = getchar()) != '\n' && c != EOF)
    ;
}

// Busca e retorna um livro pelo código
struct CadastroDeLivro pesquisarLivroPorCodigo(int codigo)
{
  FILE *arquivo;
  struct CadastroDeLivro livro = {0};

  arquivo = fopen("livros.txt", "r");
  if (arquivo == NULL)
  {
    printf("Erro ao abrir o arquivo\n");
    return livro;
  }

  while (fscanf(arquivo, " [Codigo] %d; [Titulo] %99[^;]; [Autor] %79[^;]; [Editora] %59[^;]; [AnoPublicacao] %d; [Exemplares] %d; [Status] %10[^\n]",
                &livro.codigo,
                livro.titulo,
                livro.autor,
                livro.editora,
                &livro.anoDePublicacao,
                &livro.numeroDeExemplaresDisponivel,
                livro.status) == 7)
  {

    if (livro.codigo == codigo)
    {
      fclose(arquivo);
      return livro;
    }
  }

  fclose(arquivo);
  printf("Nao foi possivel encontrar o livro com o codigo %d\n", codigo);

  memset(&livro, 0, sizeof(struct CadastroDeLivro));
  return livro;
}

// Busca e retorna um livro pelo título
struct CadastroDeLivro pesquisarLivroPorTitulo(char *titulo)
{

  FILE *arquivo;
  struct CadastroDeLivro livro = {0};

  arquivo = fopen("livros.txt", "r");
  if (arquivo == NULL)
  {
    printf("Erro ao abrir o arquivo\n");
    return livro;
  }

  while (fscanf(arquivo, " [Codigo] %d; [Titulo] %99[^;]; [Autor] %79[^;]; [Editora] %59[^;]; [AnoPublicacao] %d; [Exemplares] %d; [Status] %10[^\n]",
                &livro.codigo,
                livro.titulo,
                livro.autor,
                livro.editora,
                &livro.anoDePublicacao,
                &livro.numeroDeExemplaresDisponivel,
                livro.status) == 7)
  {

    if (strcmp(livro.titulo, titulo) == 0)
    {
      fclose(arquivo);
      return livro;
    }
  }

  fclose(arquivo);
  printf("Nao foi possivel encontrar o livro com o titulo %s\n", titulo);

  memset(&livro, 0, sizeof(struct CadastroDeLivro));
  return livro;
}

// Busca e retorna um livro pelo autor
struct CadastroDeLivro pesquisarLivrosPorAutor(char *autor)
{
  FILE *arquivo;
  struct CadastroDeLivro livro = {0};

  arquivo = fopen("livros.txt", "r");
  if (arquivo == NULL)
  {
    printf("Erro ao abrir o arquivo\n");
    return livro;
  }

  while (fscanf(arquivo, " [Codigo] %d; [Titulo] %99[^;]; [Autor] %79[^;]; [Editora] %59[^;]; [AnoPublicacao] %d; [Exemplares] %d; [Status] %10[^\n]",
                &livro.codigo,
                livro.titulo,
                livro.autor,
                livro.editora,
                &livro.anoDePublicacao,
                &livro.numeroDeExemplaresDisponivel,
                livro.status) == 7)
  {

    if (strcmp(livro.autor, autor) == 0)
    {
      fclose(arquivo);
      return livro;
    }
  }

  fclose(arquivo);
  printf("Nao foi possivel encontrar o livro com o autor %s\n", autor);

  memset(&livro, 0, sizeof(struct CadastroDeLivro));
  return livro;
}

// Valida se existe um usuário cadastrado com a matrícula informada
bool validarUsuarioPorMatricula(int matricula)
{
  struct CadastroDeUsuario usuario = {0};
  FILE *arquivo;
  arquivo = fopen("usuarios.txt", "r");
  if (arquivo == NULL)
  {
    printf("Erro ao abrir o arquivo\n");
    return false;
  }
  while (fscanf(arquivo, " [Matricula] %d; [Nome] %99[^;]; [Curso] %49[^;]; [Telefone] %14[^;]; [DataCadastro] %10[^\n]",
                &usuario.matricula,
                usuario.nomeCompleto,
                usuario.curso,
                usuario.telefone,
                usuario.dataDeCadastro) == 5)
  {
    if (usuario.matricula == matricula)
    {
      fclose(arquivo);
      return true;
    }
  }
  fclose(arquivo);
  printf("Nao foi possivel encontrar o usuario com a matricula %d\n", matricula);
  return false;
}

// Exibe o banner ASCII do sistema de biblioteca
void exibirBanner(void)
{
  printf("$$$$$$$\\  $$\\ $$\\       $$\\ $$\\            $$\\\n");
  printf("$$  __$$\\ \\__|$$ |      $$ |\\__|           $$ |\n");
  printf("$$ |  $$ |$$\\ $$$$$$$\\  $$ |$$\\  $$$$$$\\ $$$$$$\\    $$$$$$\\   $$$$$$$\\ $$$$$$\\\n");
  printf("$$$$$$$\\ |$$ |$$  __$$\\ $$ |$$ |$$  __$$\\\\_$$  _|  $$  __$$\\ $$  _____|\\_____$$\\\n");
  printf("$$  __$$\\ $$ |$$ |  $$ |$$ |$$ |$$ /  $$ | $$ |    $$$$$$$$ |$$ /      $$$$$$$ |\n");
  printf("$$ |  $$ |$$ |$$ |  $$ |$$ |$$ |$$ |  $$ | $$ |$$\\ $$   ____|$$ |     $$  __$$ |\n");
  printf("$$$$$$$  |$$ |$$$$$$$  |$$ |$$ |\\$$$$$$  | \\$$$$  |\\$$$$$$$\\ \\$$$$$$$\\$$$$$$$ |\n");
  printf("\\\\_______ / \\\\__|\\\\_______ / \\\\__|\\\\__| \\\\______/   \\\\____/  \\\\_______ | \\\\______ _|\\\\_______ |\n");
}