# Órbita Dive 0.1.68

Atualização acumulada de 0.1.61 para Windows x64:

- Numeração de controles acionáveis visíveis por UI Automation, com maior cobertura do navegador e dos ícones da área de trabalho, revalidação do alvo e dica persistente no campo de comando.
- Comando local Enviar/Enter, com alvo confirmado e execução única.
- Resolução compartilhada de janelas e monitores: fechar, maximizar, minimizar, restaurar, encaixar e mover; abertura de aplicativos, menu Iniciar, área de trabalho, destinos conhecidos em Configurações e Explorador.
- Rolagem curta por comando local, sem consulta ao modelo. Transcrição direcional ambígua pede nova ordem em vez de rolar. O planejador limita repetições de rolagem/teclas equivalentes e requer progresso para busca explícita.
- Identidade acústica por segmento, com commit e entrega únicos e invalidação ao parar ou trocar a entrada.

Validação: 1.037 testes automatizados aprovados, incluindo regressões de repetição de rolagem; executável Windows x64 e ajuste de rolagem validados em teste de uso no Windows 11. Cobertura depende das interfaces acessíveis dos aplicativos. Não houve homologação universal de todos os aplicativos, microfones e configurações Windows.

Distribuição: MSI por usuário e código-fonte completo separado, licença MIT e atribuições de terceiros. A ferramenta não inclui cotas de IA; para interpretação use credencial compatível ou conta ChatGPT elegível; transcrição é separada. Linux e macOS estão em desenvolvimento.

Feche o aplicativo e use o MSI para atualizar. O perfil e as credenciais existentes são preservados.
