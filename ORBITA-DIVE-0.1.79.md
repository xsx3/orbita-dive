# Órbita Dive 0.1.79 — pré-release Windows x64

> [!IMPORTANT]
> **Para melhores resultados, configure o esforço de raciocínio da IA em Médio ou superior.** Em **Modelo e conexão → Esforço**, selecione pelo menos **Médio**, se disponível no modelo/provedor escolhido. Nos testes de uso do projeto, mudar de Baixo para Médio melhorou significativamente a interpretação dos comandos. Baixo/Mínimo priorizam velocidade e podem errar mais; níveis maiores podem aumentar a latência e o consumo da API.

## Novidades desde a 0.1.71
- Deepgram como provedor opcional de transcrição, com modelos Nova-3 e opções multilíngues; chave configurada pelo usuário.
- Detecção mais precisa de campos sensíveis e prioridade de diálogos pequenos em primeiro plano.
- Seleção de controles por nome com leitura semântica ampliada e sondagem visual por regiões quando necessária.
- Ponteiro físico suave na investigação visual, com revalidação antes de agir.
- Seleção de abas por ordem, inclusive ordinais abreviados (1ª, 2ª, 3ª) e tentativa por título exato.
- Rolagem moderada, aproximadamente 30% da área visível quando a acessibilidade permite, em uma ação local sem repetição automática.

## Instalação
- Windows 10/11 x64; feche o Órbita Dive antes de instalar o MSI.
- 1.196 testes automatizados aprovados; compilação Windows x64 e uso testado pelo mantenedor.
- Esta é uma pré-release opcional. A 0.1.71 permanece a versão estável recomendada.
- A cobertura pode variar entre os aplicativos, páginas e modelos de IA; alguns controles continuam sem suporte. O MSI não está assinado.
- Preserve o Windows Defender e SmartScreen. Configure suas próprias chaves de API.
