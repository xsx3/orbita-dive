# Órbita Dive

**Controle o Windows com a sua voz, em português do Brasil.**

Órbita Dive é uma ferramenta gratuita e de código aberto que combina reconhecimento de voz, interpretação de interfaces e automação acessível do computador. É um fork independente do [Benson v0.5.12](https://github.com/kenveroworks/benson/releases/tag/v0.5.12), adaptado por Pedro Henrique (XP Sky Studio) com colaboração técnica assistida por IA (Lume).

| Plataforma | Status |
|---|---|
| Windows 10/11 (x64) | Disponível — versão 0.1.59; teste real em Windows 11 |
| Linux | Em desenvolvimento (planejamento; próxima plataforma) |
| macOS | Em desenvolvimento (planejamento; após Linux) |

## Baixar e começar

1. Baixe o instalador **Orbita-Dive-0.1.59-x64.msi** na página de [Releases](../../releases/tag/v0.1.59).
2. Instale, abra o Órbita Dive e vá a **Modelo e conexão**.
3. Configure seu provedor de visão e sua transcrição em **Voz e privacidade**.
4. Pressione Alt + Espaço para digitar um comando, ou configure o microfone e diga **Órbita** seguido da ação.

Exemplos: “maximizar Brave”, “abrir nova aba”, “pesquisar Gmail”, “clique no primeiro link”, “volte à página anterior” e “pause o vídeo”.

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

## Compilar

Baixe e extraia o [código-fonte completo (ZIP)](../../releases/download/v0.1.59/Orbita-Dive-0.1.59-publicacao.zip). O repositório disponibiliza o pacote-fonte completo para compilação. Requisitos: .NET SDK 9 e PowerShell. A execução gráfica exige um desktop Windows interativo.

```powershell
cd windows
dotnet restore Benson.sln
dotnet test src/Benson.Tests/Benson.Tests.csproj -c Release
.\scripts\build.ps1 -Runtime win-x64 -Configuration Release -SkipTests
```

O resultado está em `windows/dist/OrbitaDive-win-x64/`. Preserve toda a pasta Resources e as licenças. Consulte também `windows/installer/README.md` dentro do pacote de fontes.

## Validação, privacidade e segurança

A primeira publicação é a versão experimental 0.1.59: 797 testes automatizados passaram; Pedro aprovou o teste em seu Windows 11/Brave. Isso não garante compatibilidade com todos os aplicativos, computadores ou provedores. O MSI foi extraído e verificado, mas ainda não possui assinatura de código. Não desative SmartScreen ou Defender para instalar. Confira o SHA-256 da release e relate alertas pelos Issues.

Não compartilhe chaves, logs com dados pessoais, configurações privadas ou gravações de tela ao relatar problemas. Alguns comandos usam serviços externos; verifique a política de privacidade pertinente.

## Créditos e licença

- Projeto e adaptação: Pedro Henrique / XP Sky Studio, com colaboração técnica assistida por IA (Lume).
- Fonte original: [Benson](https://github.com/kenveroworks/benson), copyright (c) 2026 Kenvero, [MIT](LICENSE).
- [Créditos e atribuições](CREDITOS-ORBITA-DIVE.md). Recursos de terceiros têm licenças próprias, preservadas nas pastas correspondentes.

O Órbita Dive é independente e não é um produto oficial do Benson, GitHub ou OpenAI.
