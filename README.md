# Órbita Dive

**Controle o Windows com a sua voz, em português do Brasil.**

Órbita Dive é uma ferramenta gratuita e de código aberto que combina reconhecimento de voz, interpretação de interfaces e automação acessível do computador. É um fork independente do [Benson v0.5.12](https://github.com/kenveroworks/benson/releases/tag/v0.5.12), adaptado por Pedro Henrique (XP Sky Studio) com colaboração técnica assistida por IA (Lume).

| Plataforma | Status |
|---|---|
| Windows 10/11 (x64) | Disponível — versão 0.1.61; motor testado no Windows 11 |
| Linux | Em desenvolvimento (planejamento; próxima plataforma) |
| macOS | Em desenvolvimento (planejamento; após Linux) |

## Baixar e começar

1. Baixe o instalador **Orbita-Dive-0.1.61-x64.msi** na página de [Releases](../../releases).
2. Instale, abra o Órbita Dive e vá a **Modelo e conexão**.
3. Para usar o motor de IA, configure um provedor de visão e, para usar voz, um transcritor em **Voz e privacidade**. Os comandos locais digitados não precisam de chave de API.
4. Pressione Alt + Espaço para digitar um comando, ou configure o microfone e diga **Órbita** seguido da ação.

Exemplos: “maximizar Brave”, “abrir nova aba”, “pesquisar Gmail”, “clique no primeiro link”, “volte à página anterior” e “pause o vídeo”.

### Selecionar controles pelo número (novo na 0.1.61)
 
1. Deixe o navegador em foco. No campo de comando, digite ou diga **mostrar números**.
2. Aparecem números sobre links e botões acionáveis visíveis. Diga **clique no número sete** ou digite o número que aparece no controle desejado.
3. Após selecionar um controle, a numeração é ocultada. Caso role a página, navegue ou troque de janela, números desatualizados perdem validade. Diga **mostrar números** novamente. Para sair do modo, diga **ocultar números**.

O modo usa a UI Automation do Windows, sem modelo de visão, sem extensão de navegador e sem cliques por aproximação de texto ou imagem. Aceita até 50 controles, evita marcas sobrepostas e contém proteções contra repetir um acionamento ou usar mapa desatualizado. A cobertura depende dos controles expostos pelo navegador; não é uma numeração de todos os textos ou de todos os aplicativos. O modo por voz continua usando o transcritor que você configurou. No primeiro uso do campo de comandos aparece uma dica discreta sobre a função, sem abrir modal.

### Importante: a ferramenta não inclui serviço de IA nem cotas de API

- **Visão e interpretação:** é necessária uma chave de API própria de um provedor compatível (OpenAI, Gemini, Cloudflare, Groq, etc., conforme o suporte do modelo a imagens), ou uma conta ChatGPT Plus ou outro plano elegível ao login oficial para aplicativos de código aberto. A disponibilidade desse acesso depende da conta e das regras do serviço.
- **Transcrição:** configure separadamente um serviço compatível, com sua própria credencial, ou escolha um modelo local compatível e faça o download quando solicitado. O login do ChatGPT não fornece transcrição de áudio. O projeto não vende nem fornece cotas de transcrição.
- **OpenCode:** se escolher a conexão local, instale e abra o [OpenCode Desktop](https://opencode.ai/) separadamente. As outras conexões não dependem dele. A disponibilidade, os modelos e as cotas são responsabilidade do provedor.
- Os serviços externos podem ter limites, custos e regras de privacidade próprios. Confira-os antes de enviar informações sensíveis.

## Recursos

- Interface nativa em PT-BR, barra de comandos arrastável no topo de qualquer monitor e botão de saída.
- Ações comuns executadas localmente, sem usar o modelo quando não necessário.
- Controle semântico com UI Automation, seleção de links, guias e vídeo, navegação com prevenção de repetição.
- Seleção independente de modelos de visão e transcrição, entradas por voz ou texto.
- Configurações de privacidade e confirmação de ações sensíveis; credenciais protegidas pelo Windows.

## Atualizar

Feche o Órbita Dive antes de executar o MSI mais recente. O instalador atualiza a pasta do programa por usuário e mantém dados, modelos e credenciais no perfil existente. Se for oferecido o atualizador EXE separado, ele aceita apenas os executáveis oficiais exatos da 0.1.59 ou da prévia 0.1.60, confere a integridade da carga e preserva uma cópia de segurança do executável anterior. O MSI é a opção indicada para instalações novas e para atualizar também o registro do Windows Installer.

## Compilar

Baixe e extraia o pacote de fonte completo **Orbita-Dive-0.1.61-publicacao.zip** na página de Releases (não o arquivo ZIP automático do repositório). Requisitos: .NET SDK 9 e PowerShell. A execução gráfica exige um desktop Windows interativo.

```powershell
cd windows
dotnet restore Benson.sln
dotnet test src/Benson.Tests/Benson.Tests.csproj -c Release
.\scripts\build.ps1 -Runtime win-x64 -Configuration Release -SkipTests
```

O resultado está em `windows/dist/OrbitaDive-win-x64/`. Preserve toda a pasta Resources e as licenças. Consulte a [documentação do MSI](windows/installer/README.md).

## Validação, privacidade e segurança

A versão 0.1.61 passou por 826 testes automatizados. O motor de números foi aprovado pelo responsável pelo projeto no Windows 11/Brave na versão de teste 0.1.60; a 0.1.61 acrescenta apenas a dica de descoberta no campo de comandos. A validação do instalador desta versão em uma instalação limpa de Windows ainda está pendente. Isso não garante compatibilidade com todos os aplicativos, computadores ou provedores. O instalador não possui assinatura de código. Não desative SmartScreen ou Defender para instalar. Confira o SHA-256 da release e relate alertas pelos Issues.

Não compartilhe chaves, logs com dados pessoais, configurações privadas ou gravações de tela ao relatar problemas. Alguns comandos usam serviços externos; verifique a política de privacidade pertinente.

## Créditos e licença

- Projeto e adaptação: Pedro Henrique / XP Sky Studio, com colaboração técnica assistida por IA (Lume).
- Fonte original: [Benson](https://github.com/kenveroworks/benson), copyright (c) 2026 Kenvero, [MIT](LICENSE).
- [Créditos e atribuições](CREDITOS-ORBITA-DIVE.md). Recursos de terceiros têm licenças próprias, preservadas nas pastas correspondentes.

O Órbita Dive é independente e não é um produto oficial do Benson, GitHub ou OpenAI.
