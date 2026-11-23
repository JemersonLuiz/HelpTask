# Análise Técnica e Oportunidades de Melhoria — `HelpTask`

Análise realizada nos arquivos públicos da branch `main` e considerando o estado do **Pull Request #1** (`codex/revisao-interface-android`), ainda aberto no repositório.

## 1. Prioridade Crítica (Bloqueadores na branch `main`)

### 1.1. Módulo `:app` ausente na branch `main`
- **Arquivos:** `settings.gradle` (linha 18), `README.md` (linhas 74–104)
- **Problema:** `settings.gradle` declara `include ':app'` e o `README.md` documenta todo o aplicativo Android em `app/src/main/java/com/example/helpdesk/`, mas a pasta `app/` não foi enviada para a branch `main`. Quem clona o repositório atualmente não consegue compilar nem abrir o projeto funcional.
- **Melhoria sugerida:** Revisar e realizar o merge do **PR #1 (`codex/revisao-interface-android`)**, que já recupera o código-fonte do módulo `app/` e organiza os recursos Android.

### 1.2. Gradle Wrapper incompleto na `main`
- **Arquivos:** `gradlew`, `gradlew.bat`
- **Problema:** Os scripts de execução estão na raiz, porém a pasta `gradle/wrapper/` (`gradle-wrapper.jar` e `gradle-wrapper.properties`) está ausente na `main`, impossibilitando builds via `./gradlew`.
- **Melhoria sugerida:** Incluir a pasta `gradle/wrapper/` (já presente no PR #1) para garantir builds reproduzíveis em qualquer máquina.

### 1.3. `local.properties` versionado e ausência de `.gitignore` na `main`
- **Arquivos:** `local.properties`, `README.md` (linhas 21 e 25)
- **Problema:** `local.properties` contém um caminho absoluto da máquina local (`sdk.dir=C:/Users/User/AppData/Local/Android/Sdk`) e não há `.gitignore` na branch `main`. O `README.md` também cita diretórios locais (`C:\Users\User\OneDrive\Desktop\HelpDesk`).
- **Melhoria sugerida:** Remover `local.properties` do rastreamento do Git (`git rm --cached local.properties`), adicionar `.gitignore` padrão para projetos Android/Gradle e substituir caminhos locais no `README.md` por instruções genéricas de clone (`git clone ...`).

---

## 2. Prioridade Alta (Segurança e Integridade de Dados)

### 2.1. Armazenamento de senhas em texto puro
- **Referência:** `README.md` (linha 164) e `UsuarioDAO.java` / `DatabaseHelper.java` (no PR #1)
- **Problema:** As senhas são gravadas e comparadas em texto plano no SQLite (`WHERE email = ? AND senha = ?`).
- **Melhoria sugerida:** Mesmo em escopo acadêmico, aplicar hash seguro com salt usando APIs nativas do Java/Android (`PBKDF2WithHmacSHA256` via `SecretKeyFactory` + `SecureRandom`). Isso elimina má prática de segurança e fortalece o projeto no portfólio.

### 2.2. Código de autorização hardcoded (`HELPDESK2026`)
- **Referência:** `README.md` (linhas 35–41)
- **Problema:** O código para criação de contas `tecnico` e `admin` está fixo no código e exposto no `README.md`.
- **Melhoria sugerida:** Externalizar via `BuildConfig`/propriedade de build local em desenvolvimento e, em uma evolução com backend, validar permissões exclusivamente no servidor.

### 2.3. Normalização de e-mail no cadastro e login
- **Referência:** `UsuarioDAO.java` e `Validador.java` (no PR #1)
- **Problema:** Comparações e inserções de e-mail sem normalização de maiúsculas/minúsculas permitem inconsistências (ex.: `Joao@email.com` vs `joao@email.com`).
- **Melhoria sugerida:** Normalizar e-mails com `trim().toLowerCase(Locale.ROOT)` antes de persistir ou autenticar.

---

## 3. Prioridade Média (Arquitetura e Performance Android)

### 3.1. Desacoplamento da `MainActivity` monolítica
- **Referência:** `README.md` (linha 166) e `MainActivity.java` (no PR #1)
- **Problema:** Concentrar todas as telas (boas-vindas, login, cadastro, home, listagem, filtros, detalhes e histórico) em uma única `MainActivity` dificulta manutenção, testes e preservação de estado em rotação de tela.
- **Melhoria sugerida:** Refatorar gradualmente para **Fragments + Jetpack Navigation** (ou `Activities` separadas por fluxo) e adotar **ViewModel + LiveData/StateFlow** (MVVM).

### 3.2. Operações de SQLite na Main Thread e índices de consulta
- **Referência:** DAOs e `DatabaseHelper.java` (no PR #1)
- **Problema:** Consultas e escritas no SQLite executadas diretamente na UI thread podem causar travamentos conforme o histórico cresce; além disso, as tabelas `chamados` e `historico_chamados` não possuem índices explícitos nas chaves estrangeiras/colunas de filtro.
- **Melhoria sugerida:** Executar operações de banco fora da thread principal (`ExecutorService` ou migração futura para **Room**) e criar índices em `chamados(id_usuario)`, `chamados(status)` e `historico_chamados(id_chamado)`.

### 3.3. Anexo real de imagens
- **Referência:** `README.md` (linha 165)
- **Problema:** O campo `anexo_imagem` armazena apenas texto/caminho manual.
- **Melhoria sugerida:** Integrar o **Android Photo Picker** (`ActivityResultContracts.PickVisualMedia`) com cópia/armazenamento de URI seguro e exibição da miniatura na tela de detalhes do chamado.

---

## 4. Prioridade Baixa (Qualidade e Automação)

- **Testes automatizados:** Adicionar testes unitários (JUnit) para `Validador` e regras de transição de status/permissões (ex.: bloqueio de cancelamento fora do status `Aberto`), além de testes instrumentados para os DAOs.
- **CI no GitHub Actions:** Configurar pipeline executando `./gradlew testDebugUnitTest assembleDebug` para garantir que a branch `main` sempre compile após cada alteração.
- **Compatibilidade de ambiente:** Documentar no `README.md` a versão mínima do JDK e do Android Studio exigida pelo AGP `9.1.0` / `compileSdk 36.1`.
