# Órbita Dive 0.1.61

## Novidade: seleção de controles por números

- Com o navegador em foco, diga ou digite **mostrar números**; os links e botões realmente acionáveis do documento recebem etiquetas numéricas, limitadas a 50.
- Diga **clique no número sete** (use o número exibido) ou digite o número. A seleção usa UI Automation, sem modelo de visão, sem injetar DOM ou clicar em posição aproximada. O alvo é revalidado e acionado somente uma vez.
- Mudanças da página, janela e rolagem invalidam o mapa. Para atualizar, use **mostrar números** novamente; **ocultar números** fecha o mapa.
- Uma dica discreta aparece no primeiro uso normal do campo de comandos: “Diga ‘mostrar números’ para selecionar com precisão.” A preferência é persistida no perfil existente; não abre uma janela adicional.
- A entrada por voz continua usando a transcrição escolhida pelo usuário. O modo digitado não exige API.

## Instalação e atualização

- Windows 10/11 x64. Para instalações novas e atualização completa, feche o app e execute o MSI. A família de atualização por usuário é a mesma das versões anteriores.
- O perfil, credenciais, modelos e atalhos são preservados. O atualizador EXE separado (quando fornecido) aceita somente os executáveis legítimos exatos da 0.1.59 e da prévia 0.1.60 e mantém um backup do binário anterior. O cadastro MSI não muda quando a atualização é efetuada somente pelo EXE.
- O projeto é um software open source, não inclui assinatura de IA ou cotas de API. Visão e voz possuem configurações distintas; OpenCode Desktop é necessário somente na opção de servidor local.
- Linux e macOS continuam em desenvolvimento; ainda não há instaladores para essas plataformas.

## Validação

826 testes automatizados aprovados. A versão experimental 0.1.60 foi testada no Windows 11/Brave pelo responsável pelo projeto; a 0.1.61 preserva o motor e acrescenta a dica contextual. A compilação é para Windows x64; teste de instalação limpa desta versão e cobertura de outros navegadores/versões do Windows continuam pendentes. Binários sem assinatura digital: não desative a proteção do Windows. Confira os hashes SHA-256 publicados na release.

Créditos e licenças originais do Benson/Kenvero e bibliotecas de terceiros mantidos. Órbita Dive é um fork independente por XP Sky Studio.
