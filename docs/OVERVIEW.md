# Visão Geral Conceitual — ArgonSys

O **ArgonSys** foi desenhado como um companheiro leve e local para Windows, unindo monitoramento contínuo de baixa sobrecarga, análise transparente de inicialização/armazenamento e manutenção reversível.

## Diagrama Conceitual de Alto Nível

```mermaid
flowchart LR
    OS["Windows (APIs nativas em modo usuário)"]
    Core["Motor Local de Leitura e Diagnóstico"]
    UI["Interface Desktop e Overlay Leve"]
    CLI["Fluxo Declarativo de Manutenção e Rollback"]
    AI["Integração Opcional Local (somente-leitura)"]

    OS -->|Métricas locais| Core
    Core --> UI
    Core --> AI
    Core -->|Proposta simulada| CLI
    CLI -.->|Confirmação explícita do usuário| OS
```

## Princípios de Produto

1. **Baixo consumo:** pensado para permanecer disponível durante o trabalho diário sem competir por memória ou GPU com o restante do sistema.
2. **Transparência:** quando uma métrica não está disponível no hardware ou sem elevação, o aplicativo sinaliza explicitamente a indisponibilidade em vez de exibir zeros fictícios.
3. **Controle humano:** nenhuma alteração no sistema acontece silenciosamente; o fluxo de manutenção exige simulação prévia e confirmação explícita do usuário.
4. **Privacidade local:** não há telemetria externa nem envio automático de relatórios.
