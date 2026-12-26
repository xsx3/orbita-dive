# Órbita Dive

**Controle o Windows com a sua voz, em português do Brasil.**

Órbita Dive é uma ferramenta gratuita e de código aberto que combina reconhecimento de voz, interpretação de interfaces e automação acessível do computador. É um fork independente do [Benson v0.5.12](https://github.com/kenveroworks/benson/releases/tag/v0.5.12), adaptado por Pedro Henrique (XP Sky Studio) com colaboração técnica assistida por IA (Lume).

| Plataforma | Status |
|---|---|
| Windows 10/11 (x64) | Estável 0.1.100 disponível |
| Linux | Desenvolvimento em pausa; sem lançamento público |
| macOS | Planejado; sem lançamento público |

## Demonstração em funcionamento

![Órbita Dive controlando o Windows e navegando até o YouTube](orbita-dive-demonstracao.gif)

## Versões disponíveis

- **Estável recomendada: 0.1.100** — [Release](https://github.com/xsx3/orbita-dive/releases/tag/v0.1.100) · [MSI x64](https://github.com/xsx3/orbita-dive/releases/download/v0.1.100/Orbita-Dive-0.1.100-x64.msi) · [Código-fonte completo](https://github.com/xsx3/orbita-dive/releases/download/v0.1.100/Orbita-Dive-0.1.100-publicacao.zip).
- **Pré-release 0.1.89** — [MSI x64](https://github.com/xsx3/orbita-dive/releases/download/v0.1.89/Orbita-Dive-0.1.89-x64.msi) · [código-fonte completo](https://github.com/xsx3/orbita-dive/releases/download/v0.1.89/Orbita-Dive-0.1.89-publicacao.zip) · [notas e correções](https://github.com/xsx3/orbita-dive/releases/tag/v0.1.89). Não substitui a estável.
- **Versões anteriores:** [0.1.88 estável anterior](https://github.com/xsx3/orbita-dive/releases/tag/v0.1.88) · [0.1.71 estável anterior](https://github.com/xsx3/orbita-dive/releases/tag/v0.1.71) · [0.1.86 pré-release anterior](https://github.com/xsx3/orbita-dive/releases/tag/v0.1.86) · [histórico completo](https://github.com/xsx3/orbita-dive/releases).

> [!IMPORTANT]
> **Para melhores resultados, configure o esforço de raciocínio da IA em Médio ou superior.** Abra **Modelo e conexão → Esforço** e escolha pelo menos **Médio**, quando o modelo/provedor oferecer essa opção. Nos testes de uso do projeto, elevar o esforço de Baixo para Médio melhorou significativamente a interpretação de comandos. Baixo e Mínimo priorizam velocidade e podem errar mais. Esforço maior pode aumentar o tempo de resposta e o consumo da API.

## Baixar e começar

1. Baixe o [instalador MSI x64](https://github.com/xsx3/orbita-dive/releases/download/v0.1.100/Orbita-Dive-0.1.100-x64.msi) na página da [versão 0.1.100](https://github.com/xsx3/orbita-dive/releases/tag/v0.1.100).
2. Instale, abra o Órbita Dive e vá a **Modelo e conexão**.
3. Para usar a IA, configure um provedor de visão; para usar voz, configure um transcritor em **Voz e privacidade**. Os comandos locais digitados não precisam de chave de API.
4. Pressione Alt + Espaço para digitar um comando, ou configure o microfone e diga **Órbita** seguido da ação.

Exemplos: “maximizar Brave”, “abrir nova aba”, “pesquisar Gmail”, “clique no primeiro link”, “volte à página anterior”, “pause o vídeo” e “rolar pra baixo”.

### Selecionar controles pelo número

1. Deixe o navegador ou a área de trabalho em foco. No campo de comando, digite ou diga **mostrar números**.
2. Aparecem números sobre controles acionáveis visíveis e, na área de trabalho, sobre ícones acessíveis. Diga **clique no número sete** ou digite o número desejado.
3. Após selecionar um controle, a numeração é ocultada. Se a página rolar ou mudar, ou a janela mudar, o mapa anterior perde validade. Diga **mostrar números** novamente. Para sair do modo, diga **ocultar números**.

O campo de comando mostra uma dica discreta sobre a função. O modo usa UI Automation do Windows, sem modelo de visão, extensão de navegador ou cliques por aproximação de texto. Os controles numerados dependem da acessibilidade exposta pelo aplicativo; não é uma numeração de todos os textos. As marcas são revalidadas antes de acionar o alvo. O modo por voz continua usando o transcritor configurado.

A partir da **versão 0.1.71**, a numeração prioriza o conteúdo real da página, consulta adicionalmente MSAA quando necessário, e pode focalizar campos de pesquisa/edição que não sejam senhas. Alguns aplicativos Flutter Web precisam habilitar a árvore semântica antes que tecnologias assistivas possam usá-la; ao pedir “mostrar números”, o Órbita detecta o controle de acessibilidade padrão documentado e o ativa uma única vez, com revalidação de página e sem clicar por coordenadas. A cobertura depende dos controles realmente expostos; páginas sem semântica acessível não são numeradas por adivinhação.

### Comandos locais

- **Janelas:** “fechar a janela”, “minimize Spotify”, “maximizar Brave”, “restaurar a janela”, “encaixe a janela à esquerda”, “mova a janela para o segundo monitor”. Um comando genérico sem monitor usa a janela elegível mais à frente no monitor principal; é possível indicar o monitor explicitamente. O fechamento não força o encerramento do processo nem confirma diálogos de salvar.
- **Windows:** “abra o menu iniciar”, “clique na bandeira do Windows” e “clique em Pesquisar no Windows” (os dois últimos na pré-release 0.1.89), “mostrar área de trabalho”, “abra configurações de som”, “abra Downloads” ou “abrir Este Computador”. A cobertura é de destinos conhecidos, não de todos os ajustes do sistema. 
- **Aplicativos:** “abra Spotify”; na área de trabalho ativa, o nome exato e único de um ícone também pode abrir o programa.
- **Teclado:** “enviar”, “Enter” ou “tecla Enter” no alvo confirmado. Ditado literal não é convertido em tecla.
- **Rolagem:** “rolar pra baixo/cima” executa uma única rolagem de cerca de 30% da área visível quando as métricas de rolagem estão disponíveis. Transcrições direcionais ambíguas não acionam rolagem; buscas explícitas por conteúdo podem usar uma sequência limitada e dependente de progresso. O aplicativo contém proteções contra reexecuções sem nova solicitação.

### Importante: a ferramenta não inclui serviço de IA nem cotas de API

- **Visão e interpretação:** é necessária uma chave de API própria de um provedor compatível (OpenAI, Gemini, Cloudflare, Groq, etc., conforme suporte do modelo a imagens), ou uma conta ChatGPT Plus ou outro plano elegível ao login oficial para aplicativos de código aberto. A disponibilidade depende da conta e das regras do serviço.
- **Transcrição:** configure separadamente um serviço compatível, com sua própria credencial, incluindo Deepgram Nova-3, ou escolha um modelo local compatível e faça o download quando solicitado. O login do ChatGPT não fornece transcrição de áudio. O projeto não vende nem fornece cotas de transcrição.
- **OpenCode:** se escolher a conexão local, instale e abra o [OpenCode Desktop](https://opencode.ai/) separadamente. As outras conexões não dependem dele.
- Os serviços externos podem ter limites, custos e regras de privacidade próprios. Confira-os antes de enviar informações sensíveis.

## Recursos

- Interface nativa em PT-BR, barra de comandos arrastável no topo de qualquer monitor e botão de saída.
- Ações comuns executadas localmente, sem usar o modelo quando não necessário.
- Controle semântico com UI Automation, seleção por ordem de links, guias, vídeos e postagens, com proteção contra cliques repetidos.
- Um novo comando independente interrompe o anterior; as ações não concorrem pelo ponteiro. Fragmentos de frase e pedidos de continuar preservam a possibilidade de complementar a tarefa.
- Seleção independente de modelos de visão e transcrição, entradas por voz ou texto.
- Configurações de privacidade e confirmação de ações sensíveis; credenciais protegidas pelo Windows.
- Filtro local de eco correlacionado antes do reconhecimento, com referência de reprodução curta em RAM; seleção explícita do microfone, sem troca silenciosa para outra entrada de áudio. O cancelamento depende da rota de áudio e da correlação efetivamente detectada.

## Atualizar

Feche o Órbita Dive antes de executar o MSI da versão escolhida. O instalador atualiza a pasta do programa por usuário e mantém dados, modelos e credenciais no perfil existente. O MSI é o único instalador distribuído. As prévias e versões antigas ficam no histórico; a versão estável mais recente é recomendada. O MSI impede instalar uma versão anterior sobre uma mais recente.

## Compilar

Baixe o pacote de fonte completo correspondente à versão escolhida: [0.1.100 estável](https://github.com/xsx3/orbita-dive/releases/download/v0.1.100/Orbita-Dive-0.1.100-publicacao.zip) ou outra versão no histórico de releases (não o arquivo ZIP automático gerado pelo GitHub). Requisitos: .NET SDK 9 e PowerShell. A execução gráfica exige um desktop Windows interativo.

```powershell
cd windows
dotnet restore Benson.sln
dotnet test src/Benson.Tests/Benson.Tests.csproj -c Release
.\scripts\build.ps1 -Runtime win-x64 -Configuration Release -SkipTests
```

O resultado está em `windows/dist/OrbitaDive-win-x64/`. Preserve toda a pasta Resources e as licenças. Consulte a [documentação do MSI](windows/installer/README.md).

## Validação, privacidade e segurança

A versão estável 0.1.100 passou por **1.327 testes automatizados**, compilação Windows x64, conferência da integridade do MSI e teste prático aprovado pelo mantenedor. Inclui reconhecimento aproximado, interrupção por nova ordem, busca de até cinco segundos e rolagem intensa. Consulte as [notas completas](https://github.com/xsx3/orbita-dive/releases/tag/v0.1.100).

A versão 0.1.88 passou por **1.248 testes automatizados**, compilação Windows x64, conferência do MSI e teste de uso aprovado pelo mantenedor. A pré-release 0.1.89 passou por **1.266 testes automatizados**, compilação Windows x64, conferência do MSI e teste de uso aprovado pelo mantenedor. A leitura semântica depende da acessibilidade do aplicativo, e o reconhecimento visual ainda pode não localizar ou acionar alguns controles. Isso não equivale a homologação universal de aplicativos, sites ou microfones. O instalador não possui assinatura de código; confira o SHA-256 e não desative SmartScreen ou Defender.

Encontrou um problema na pré-release? [Abra uma issue](https://github.com/xsx3/orbita-dive/issues) informando a versão, o comando utilizado, o aplicativo/navegador, o resultado esperado e o que ocorreu.

Não compartilhe chaves, logs com dados pessoais, configurações privadas ou gravações de tela ao relatar problemas. Alguns comandos usam serviços externos; verifique a política de privacidade pertinente.

## Créditos e licença

- Projeto e adaptação: Pedro Henrique / XP Sky Studio, com colaboração técnica assistida por IA (Lume).
- Fonte original: [Benson](https://github.com/kenveroworks/benson), copyright (c) 2026 Kenvero, [MIT](LICENSE).
- [Créditos e atribuições](CREDITOS-ORBITA-DIVE.md). Recursos de terceiros têm licenças próprias, preservadas nas pastas correspondentes.

O Órbita Dive é independente e não é um produto oficial do Benson, GitHub ou OpenAI.
