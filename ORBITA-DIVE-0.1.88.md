# Órbita Dive 0.1.88 — release estável Windows x64

> [!IMPORTANT]
> **Para melhores resultados, configure o esforço de raciocínio da IA em Médio ou superior**, em **Modelo e conexão → Esforço**, quando disponível. Os testes de uso indicaram melhor interpretação em Médio; níveis maiores podem aumentar latência e consumo da API.

## Correções desde a pré-release 0.1.86
- Novo comando de voz independente interrompe a tarefa anterior, sem disputar o ponteiro; apenas o comando mais recente ainda válido é executado.
- Uma confirmação pendente de tarefa cancelada é recusada; preservadas as proteções de foco, privacidade e ações sensíveis.
- Seleção pela posição de postagens, publicações, posts, artigos e notícias, inclusive “2ª postagem”, sem confundir o ordinal com um nome literal.
- Contagem de cartões semânticos em vez dos links e botões internos; se a página não expõe os cartões, a busca usa a tela atual completa com revalidação.
- Uma única tentativa de acionamento por seleção, sem cliques repetidos; mantido o reconhecimento por nome de controles reais.

## Instalação e validação
- Windows 10/11 x64; feche o programa antes de instalar o MSI.
- **1.248 testes automatizados aprovados**, compilação Windows x64, MSI conferido e teste prático aprovado pelo mantenedor.
- Esta é a versão estável recomendada; todas as anteriores permanecem no histórico.
- O MSI não possui assinatura de código. Confira SHA-256; mantenha Defender e SmartScreen ativos.
- Linux em pausa. Sem atualizador automático via servidor nesta versão.
