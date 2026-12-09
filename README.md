# Museu Treze de Maio — Módulo de Notícias

Sistema desktop para cadastro, publicação e leitura de notícias do **Museu Treze de Maio**, instituição de Santa Maria (RS) dedicada à preservação e valorização da cultura afro-brasileira.

O módulo permite que a equipe do museu publique notícias sobre exposições, eventos, acervo, oficinas e atividades com a comunidade, e que os usuários cadastrados acompanhem essas publicações por meio de um feed.

Projeto desenvolvido como trabalho final da disciplina de **Laboratório de Desenvolvimento de Software**.

| | |
|---|---|
| **Instituição** | Universidade Franciscana (UFN) |
| **Curso** | Sistemas de Informação |
| **Disciplina** | Laboratório de Desenvolvimento de Software |
| **Professor** | Ricardo Frohlich |

---

## Vídeo de demonstração

[Assista ao vídeo de exemplo do sistema (Google Drive)](https://drive.google.com/drive/folders/1f9-5jv2wpwxEAjK2LoUj0o-wCyqbKte3)

---

## Tecnologias

- **Java 21** (compatível com qualquer JDK 21 ou superior)
- **JavaFX 21** com telas em FXML
- **Maven** (via Maven Wrapper, não precisa instalar)
- **MySQL 8** acessado via **JDBC** com `PreparedStatement`
- **BCrypt** (Spring Security Crypto) para o hash das senhas

---

## Organização do repositório

```text
museu-treze-de-maio/
├── README.md                              ← este arquivo
├── docs/
│   ├── requirements.md                    ← requisitos funcionais, não funcionais e regras de negócio
│   ├── ERS_RelatorioFinal_ModuloNoticias.pdf  ← relatório final (ERS, casos de uso, modelos do banco)
│   └── Museu_Treze_de_Maio_Apresentacao.pptx  ← slides da apresentação
├── diagramas/
│   ├── casos-de-uso.png                   ← diagrama de casos de uso
│   ├── modelo-conceitual.png              ← modelo conceitual (DER)
│   └── modelo-logico.png                  ← modelo lógico do banco de dados
└── feed-museu-treze-maio/                 ← código-fonte da aplicação (projeto Maven)
    ├── pom.xml
    ├── banco.sql                          ← criação do banco e das tabelas
    ├── dados_iniciais.sql                 ← carga inicial de dados
    └── src/
```

---

## Como executar

### 1. Pré-requisitos

- JDK 21 ou superior
- MySQL 8 ou superior
- Não é necessário instalar o Maven: o projeto usa o Maven Wrapper (`mvnw`)

### 2. Banco de dados

Os scripts ficam na pasta `feed-museu-treze-maio/` e devem ser executados **nesta ordem**, pelo MySQL Workbench ou pelo terminal.

**2.1. Criar a estrutura:** `banco.sql` cria o banco `bdaula01` e as tabelas `usuario`, `categoria` e `noticia`.

```bash
mysql -u root -p < banco.sql
```

**2.2. Inserir os dados iniciais:** `dados_iniciais.sql` insere 5 categorias, 3 usuários de teste (um de cada perfil) e 3 notícias de exemplo. As senhas estão armazenadas em hash BCrypt.

```bash
mysql -u root -p bdaula01 < dados_iniciais.sql
```

> **Importante:** execute o `dados_iniciais.sql` apenas uma vez, em um banco recém-criado. Executá-lo de novo causa conflito de chaves primárias.

### 3. Conexão com o banco

As credenciais do MySQL ficam fora do código-fonte. Copie o arquivo de exemplo:

```text
feed-museu-treze-maio/src/main/resources/db.properties.example
```

para:

```text
feed-museu-treze-maio/src/main/resources/db.properties
```

e preencha com os dados do seu MySQL:

| Propriedade | Descrição |
|---|---|
| `db.url` | Endereço JDBC do banco |
| `db.user` | Usuário do MySQL |
| `db.password` | Senha do MySQL |

O `db.properties` é ignorado pelo Git, então a senha não é enviada ao repositório. Nunca coloque a senha real no `db.properties.example`.

Opcionalmente, as variáveis de ambiente `DB_URL`, `DB_USER` e `DB_PASSWORD` sobrescrevem os valores do arquivo.

### 4. Executar a aplicação

Dentro da pasta `feed-museu-treze-maio/`:

**Windows (PowerShell):**

```powershell
.\mvnw.cmd clean javafx:run
```

**macOS / Linux:**

```bash
./mvnw clean javafx:run
```

**Pela IDE (IntelliJ):** abra a pasta `feed-museu-treze-maio/` (a que contém o `pom.xml`) e execute a classe **`Launcher`**, não a `MuseuApplication`. Executar diretamente a classe que estende `Application` gera o erro `JavaFX runtime components are missing`, porque o projeto não usa `module-info.java`.

### Problemas comuns

| Problema | Solução |
|---|---|
| `JAVA_HOME not found` ao rodar o `mvnw` | Defina a variável `JAVA_HOME` apontando para a pasta do JDK |
| `Communications link failure` | O serviço do MySQL está desligado. Inicie o serviço `MySQL80` |
| `Access denied for user 'root'` | A senha no `db.properties` está errada |
| Alterou o `db.properties`, mas continua usando a configuração antiga | No IntelliJ, use **Build > Rebuild Project**. A aplicação lê a cópia do arquivo em `target/classes/` |
| `Configuração ausente: DB_URL ou db.url` | O arquivo `db.properties` não foi criado (veja o passo 3) |
| Não aparece o botão de Run / aba Maven, ou o IntelliJ "esquece" o projeto depois de fechar e abrir | O módulo Maven não foi importado na IDE. Vá em **File > Project Structure (`Ctrl+Alt+Shift+S`) > Modules > `+` > Import Module**, selecione o `pom.xml` da pasta `feed-museu-treze-maio/`, escolha **Maven** e siga até **Finish**. Depois confira em **Project** e em **Modules > Dependencies** se o SDK está num JDK 21 ou mais novo |

---

## Usuários para demonstração

Criados pelo script `dados_iniciais.sql`:

| Perfil | E-mail | Senha | O que pode fazer |
|---|---|---|---|
| Administrador | `admin@museu.com` | `admin123` | Gerencia usuários, categorias e todas as notícias |
| Editor | `editor@museu.com` | `editor123` | Cadastra, edita, publica e arquiva as **próprias** notícias |
| Leitor | `leitor@museu.com` | `leitor123` | Acompanha o feed e edita os próprios dados |

Qualquer visitante pode criar uma conta pela opção **Cadastre-se**, na tela de login. A conta é criada sempre com o perfil **Leitor**, e só um administrador pode promovê-la a Editor ou Administrador.

Se a aplicação for iniciada com a tabela `usuario` vazia, ela cria automaticamente o administrador inicial (`admin@museu.com` / `admin123`).

> Credenciais de uso exclusivamente acadêmico, para demonstração.

---

## Funcionalidades

**Usuários e acesso**
- Login e logout, com senhas armazenadas em hash BCrypt
- Auto-cadastro de visitantes como Leitor
- Cadastro e edição de usuários de qualquer perfil pelo administrador
- Ativação e desativação de usuários
- Edição dos próprios dados
- Telas e operações restritas conforme o perfil

**Notícias e categorias**
- Cadastro de notícias com título, resumo, texto, imagem de capa, categoria, autor e data de publicação
- Situação da notícia: rascunho, publicada ou arquivada
- Marcação de notícias como destaque
- Editores gerenciam apenas as próprias notícias (verificação feita também no SQL)
- Cadastro de categorias (exclusão bloqueada quando há notícias vinculadas)

**Feed**
- Lista as notícias publicadas, da mais recente para a mais antiga
- Destaques no topo
- Filtro por categoria e busca por palavra-chave
- Visualização completa da notícia

---

## Arquitetura

A aplicação segue uma organização em camadas:

| Camada | Pacote | Responsabilidade |
|---|---|---|
| Modelo | `model` | Classes de domínio: `Usuario`, `Categoria`, `Noticia` |
| Visão | `resources/.../view` | Telas JavaFX em FXML |
| Controle | `controller` | Um controller por tela, com validações e regras de acesso |
| Acesso a dados | `dao` | Operações no banco via JDBC |

### Estrutura do código

```text
feed-museu-treze-maio/src/main/
├── java/com/example/firstapp/
│   ├── Launcher.java              ← ponto de entrada (execute este)
│   ├── MuseuApplication.java      ← inicia o JavaFX e abre a tela de login
│   ├── model/                     ← Entidade, Usuario, Categoria, Noticia
│   ├── controller/                ← um controller por tela
│   ├── dao/                       ← Dao<T>, UsuarioDAO, CategoriaDAO, NoticiaDAO
│   ├── db/                        ← Db (conexão com o MySQL)
│   └── util/                      ← Janela (abre telas) e Sessao (usuário logado)
└── resources/
    ├── db.properties.example      ← modelo da configuração do banco
    └── com/example/firstapp/view/ ← telas em FXML
```

### Orientação a objetos

- **Classe abstrata e herança:** `Entidade` concentra o `id` comum e é estendida por `Usuario`, `Categoria` e `Noticia`.
- **Polimorfismo:** cada entidade implementa `getDescricao()` do seu jeito.
- **Interface:** `Dao<T>` define as operações de CRUD, implementada por `UsuarioDAO`, `CategoriaDAO` e `NoticiaDAO`.
- **Encapsulamento:** atributos privados com métodos de acesso, incluindo a `Sessao`, que guarda o usuário logado.

---

## Documentação

- [Requisitos do sistema](docs/requirements.md): perfis, regras de negócio, requisitos funcionais e não funcionais
- [Relatório final (PDF)](docs/ERS_RelatorioFinal_ModuloNoticias.pdf): ERS completa, casos de uso, modelos do banco, atividades da equipe e conclusões
- [Apresentação (PowerPoint)](docs/Museu_Treze_de_Maio_Apresentacao.pptx): slides usados na apresentação do trabalho
- [Diagrama de casos de uso](diagramas/casos-de-uso.png)
- [Modelo conceitual do banco (DER)](diagramas/modelo-conceitual.png)
- [Modelo lógico do banco](diagramas/modelo-logico.png)
- [Script de criação do banco](feed-museu-treze-maio/banco.sql)
- [Script de carga inicial de dados](feed-museu-treze-maio/dados_iniciais.sql)

---

## Equipe

| Integrante | GitHub |
|---|---|
| Eduardo Ramires | [eduardo-ramires](https://github.com/eduardo-ramires) |
| Gabriel Saccol | [Gabrielzinho1518](https://github.com/Gabrielzinho1518) |
| João Pedro Toaldo | [Joaoptoaldo](https://github.com/Joaoptoaldo) |
| Vinicius Arruda | [ViniciusSavianDeArruda](https://github.com/ViniciusSavianDeArruda) |
