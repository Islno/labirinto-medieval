# Labirinto Medieval — como gerar o app Android

O jogo inteiro é um único arquivo: `www/index.html`. Esta pasta transforma ele em um app Android (APK) usando o GitHub, de graça, sem instalar nada no seu computador.

## 1. Gerar o APK (uns 15 minutos na primeira vez)

1. Crie uma conta grátis em **github.com**.
2. Clique em **New repository**, dê o nome `labirinto-medieval`, marque **Public** e clique em **Create repository**. Em repositório público, o GitHub compila de graça.
3. Na página do repositório, clique em **uploading an existing file**. Descompacte este zip no computador e arraste para lá: a pasta `www`, a pasta `assets`, `package.json`, `capacitor.config.json` e este `LEIA-ME.md`. Clique em **Commit changes**.
4. A pasta `.github` costuma ficar oculta e não sobe arrastando. Crie ela à mão:
   - clique em **Add file → Create new file**;
   - no nome, digite exatamente `.github/workflows/gerar-apk.yml`;
   - abra o arquivo `automacao-gerar-apk.yml` (que veio no zip), copie tudo e cole na caixa de texto;
   - clique em **Commit changes**.
5. Vá na aba **Actions**. A tarefa **Gerar APK** começa sozinha e leva de 5 a 10 minutos. Quando ficar com o ✓ verde, clique nela e, lá embaixo em **Artifacts**, baixe **LabirintoMedieval**. Dentro do zip está o `LabirintoMedieval-teste.apk`.

## 2. Instalar nos celulares

Mande o APK por WhatsApp, Google Drive ou cabo USB. No celular, toque no arquivo e permita **"instalar apps desconhecidos"** para o app que abriu o arquivo. Se o Play Protect avisar, toque em **Mais detalhes → Instalar mesmo assim**.

**Atenção (Brasil):** desde 30/09/2026 o Google exige, nos celulares Android certificados, que os apps venham de desenvolvedores verificados. Na primeira fase, essa checagem é feita nas lojas de apps. A documentação não deixa claro se ela já vale para APKs abertos pelo WhatsApp ou pelo gerenciador de arquivos. Se o celular bloquear a instalação, você tem quatro caminhos:

- **Conta de distribuição limitada** no Android Developer Console: grátis, para estudantes e uso pessoal, até 20 aparelhos por convite. Exige a chave de assinatura (passo 4).
- **Conta completa:** taxa única de US$ 25 e verificação de identidade. Libera a instalação sem limite de aparelhos.
- **"Fluxo avançado" no celular:** Opções do desenvolvedor → autenticar → reiniciar → esperar 24 horas → permitir apps não verificados.
- **Usar o link do jogo no navegador**, que não passa por nada disso. No Chrome do celular, use "Adicionar à tela inicial" para ele virar um ícone.

## 3. Atualizar o jogo

Troque o arquivo `www/index.html` no GitHub (**Add file → Upload files**). Um APK novo é gerado sozinho.

O APK de **teste** sai com uma assinatura diferente a cada compilação. Para atualizar, o aluno precisa desinstalar a versão antiga antes, e o progresso salvo se perde. Com a chave do passo 4, a versão assinada instala por cima e mantém o progresso.

## 4. Opcional: chave de assinatura (Play Store, registro no Google e atualizações sem desinstalar)

No repositório, vá em **Settings → Secrets and variables → Actions → New repository secret** e crie estes 4 segredos, com os valores do arquivo `LEIA-ME-CHAVE.txt` (que foi entregue separado):

| Nome | Valor |
|---|---|
| `KEYSTORE_BASE64` | todo o conteúdo de `KEYSTORE_BASE64.txt` |
| `KEYSTORE_PASSWORD` | a senha |
| `KEY_ALIAS` | `labirinto` |
| `KEY_PASSWORD` | a mesma senha |

A partir daí, cada compilação também entrega o `LabirintoMedieval.apk` (assinado) e o `LabirintoMedieval.aab`, que é o formato que a Play Store pede.

**Guarde a chave em dois lugares seguros.** Sem ela, você não consegue mais atualizar o app na Play Store. Nunca coloque o arquivo `.jks` no repositório.

## 5. Nome e identificador do app

O identificador fica em `capacitor.config.json` (`"appId": "br.com.labirintomedieval.jogo"`). Troque-o por algo seu, como `br.com.seunome.labirinto`, **antes** de publicar na Play Store: depois de publicado, não dá para mudar.

## 6. Testar no computador

Abra `www/index.html` no Chrome.

- **Mover:** WASD ou setas
- **Ataque:** automático (F força o ataque)
- **Habilidade especial:** Espaço
- **Pausa:** P
