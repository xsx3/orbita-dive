# Órbita Dive 0.1.71 — pré-release

Prévia de teste para Windows x64, acumulando as melhorias das versões 0.1.69 a 0.1.71. **A versão 0.1.68 permanece estável e recomendada.**

- **Captura de voz:** mantém o microfone selecionado, rejeita entradas conhecidas de mistura de reprodução e evita trocar silenciosamente de entrada. Filtragem de eco por correlação local com referência sonora de curta duração em RAM, antes da transcrição; sem gravar ou enviar a referência e sem silenciar automaticamente toda fala durante reprodução. Não constitui garantia de cancelamento universal de eco.
- **Numeração de páginas:** prioriza documentos e áreas reais de renderização do navegador, em vez de confundir o conteúdo com a barra do navegador. Consulta UI Automation e, quando necessário, MSAA, com revalidação de destino e acionamento semântico. Inclui campos de pesquisa/edição focalizáveis que não sejam senhas.
- **Flutter Web:** ao solicitar explicitamente “mostrar números”, identifica e aciona uma única vez o controle padrão invisível que habilita a semântica da página, quando presente e verificado. O aplicativo consulta novamente o conteúdo; não executa JavaScript, não abre porta de depuração nem inventa cliques. Referência: [documentação oficial Flutter](https://docs.flutter.dev/ui/accessibility/web-accessibility).
- Preserva os recursos anteriores de voz, janelas, monitores, rolagem e proteção contra ações repetidas.

**Validação:** 1.069 testes automatizados aprovados; executável compilado para Windows x64. Reconhecimento de controles de uma página Flutter foi confirmado em teste de uso no Brave/Windows 11. Aplicativos sem semântica acessível, configurações de áudio distintas e outras versões do Windows ainda podem apresentar limitações. Esta é uma pré-release, não uma versão estável.

Distribuição: instalador MSI por usuário e código-fonte completo separado. Licença MIT e atribuições de terceiros preservadas. O projeto não fornece cotas de IA; a interpretação usa credencial compatível ou conta ChatGPT elegível, e a transcrição é configurada separadamente. Linux e macOS seguem em desenvolvimento.

Feche o aplicativo antes de instalar. O MSI mantém seu perfil e credenciais. O instalador não possui assinatura de código: verifique o SHA-256 e não desative as proteções do Windows.
