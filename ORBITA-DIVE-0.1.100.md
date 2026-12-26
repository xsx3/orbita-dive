# Órbita Dive 0.1.100 — pré-release Windows x64

## Melhorias acumuladas desde a 0.1.89
- Captura visual e acessibilidade em paralelo quando o modelo exige imagem; OCR da própria captura e qualidade de imagem adaptativa para reduzir espera e inconsistências.
- Reconhecimento de nomes aproximados de aplicativos instalados, janelas abertas e rótulos acionáveis (ex.: “breve” → Brave), sem alterar ditados. Alvos ambíguos não são acionados.
- Nova ordem completa dirigida ao Órbita interrompe a tarefa anterior; opção ativada por padrão em Voz e privacidade.
- Busca visual de alvo por até cinco segundos, com rolagem progressiva em áreas novas, sem repetição sem progresso. Quando não há correspondência confiável, cancela.
- Pedidos pela última música de uma playlist tentam localizar o fim real da lista, sem confundir o último item visível com o último da playlist.
- Rolagem moderada preservada (cerca de 30% da área visível); “rolar muito” e “rolar mais para baixo/cima” fazem um movimento intenso (até uma área visível, ou 3× as unidades da roda), sem IA e sem repetição automática.

## Instalação e validação
- Windows 10/11 x64. Feche o Órbita Dive antes de executar o MSI; os dados e as credenciais do perfil existente são preservados.
- 1.327 testes automatizados aprovados; compilação autocontida x64, integridade dos 23 arquivos do MSI conferida e teste de uso aprovado pelo mantenedor.
- Pré-release para avaliação da comunidade; 0.1.88 permanece a versão estável recomendada. Reconhecimento e tempo de resposta dependem da interface, transcrição e modelo visual. O instalador não possui assinatura de código: confira SHA-256, mantenha Defender e SmartScreen ativos.
- Esta publicação é exclusiva para Windows. Linux e macOS não estão incluídos.
- Projeto XP Sky Studio, colaboração técnica assistida por IA (Lume), fork de Benson sob MIT. Créditos e licenças preservados.
