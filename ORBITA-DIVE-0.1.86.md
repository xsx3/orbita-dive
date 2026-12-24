# Órbita Dive 0.1.86 — pré-release Windows x64

> [!IMPORTANT]
> **Para melhores resultados, configure o esforço de raciocínio da IA em Médio ou superior**, em **Modelo e conexão → Esforço**, quando o provedor oferecer essa opção. Os testes de uso indicaram melhor interpretação em Médio; níveis maiores podem aumentar latência e consumo da API.

## Novidades desde 0.1.79
- Reconhecimento mais preciso de controles por nome, identificador acessível e tipos equivalentes.
- Busca hierárquica limitada, com revalidação do alvo e registro dos motivos de bloqueio.
- Reconhecimento de ordinais numéricos, como “2º vídeo”.
- Seleções simples encerram após uma única tentativa de acionamento, evitando novos cliques no mesmo comando.
- Proteção de hiperlinks por identidade, mesmo quando a posição muda.
- Comandos explícitos de volume relativo são tratados como tarefas separadas, sem misturar a seleção anterior.

## Instalação e validação
- Windows 10/11 x64; feche o aplicativo antes de instalar o MSI.
- 1.213 testes automatizados aprovados e compilação Windows x64. A correção contra repetição ainda precisa de confirmação em uso real.
- Pré-release opcional; a 0.1.71 continua estável recomendada.
- O MSI não possui assinatura de código. Confira SHA-256; mantenha Defender e SmartScreen ativos.
- Linux em pausa. Esta prévia contém apenas Windows.
